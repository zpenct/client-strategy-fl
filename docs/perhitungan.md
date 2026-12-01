# Transparansi Perhitungan: dari Hasil Mentah ke Hasil Analisis

Dokumen ini menelusuri cara nilai mentah di `results_system/` diolah sampai menjadi angka yang dilaporkan, misalnya **A1 = 73,14 ± 0,75** untuk CIFAR-10, α = 1,0, Random. Setiap metrik dihitung ulang secara manual dengan rumus yang sama persis dengan kode.

**Konfigurasi wakil.** Semua contoh memakai sel **CIFAR-10, α = 1,0, strategi Random**:

- perhitungan per eksperimen memakai *seed* 42 (`results_system/random_cifar10_a1.0_s42_n50/`);
- agregasi memakai kelima *seed* (42, 123, 456, 789, 1024).

Konfigurasi lain diproses dengan kode dan langkah yang sama.

**Konvensi.**
- Angka di teks memakai koma desimal, sesuai naskah skripsi.
- Angka di dalam blok kode memakai titik, sesuai output Python.
- Seluruh angka di dokumen ini dicetak ulang oleh skrip, bukan diketik dari ingatan. Skrip reproduksinya ada di Bagian 6.

---

## 0. Peta Alur Data

```
                       (selama simulasi, experiments/run_single.py)
Flower + model CNN ──► metrics_per_round.json   akurasi global & akurasi per klien tiap ronde
                   ──► participation_log.json   jumlah keterpilihan klien (kumulatif per ronde)
                   ──► device_profiles.json     kecepatan, bandwidth, durasi t_i tiap klien
                   ──► final_metrics.json       A1, A2, B1, B2, B3, waktu simulasi
                                │
         TAHAP 1 — metrik per eksperimen (1 run = 1 seed)
         src/metrics/evaluator.py + experiments/analyze_results.py
                                │  A1, A_auc, A2, T, T_total, B1, B1_lastK, B2, B3, B4q
                                ▼
         TAHAP 2 — agregasi per sel (5 seed): rata-rata ± simpangan baku, 95% CI
         analyze_results.py → results_system/analysis_n50/summary_table.csv
         analysis_extra.py  → notebooks/figures/results_system_n50/extra_descriptive_ci.csv
                                │
                                ▼
         TAHAP 3 — uji statistik & analisis lintas sel
         analysis_extra.py → extra_anova_two_way.csv, extra_kruskal_mannwhitney_holm.csv,
                             extra_rm2_spearman_A1_B1.csv, extra_rm3_*.csv
         analyze_results.py → pareto_data.csv, pareto_data_robust.csv
```

### 0.1 Isi file mentah

| File | Isi | Ditulis oleh |
|---|---|---|
| `config.json` | Konfigurasi run: strategi, dataset, α, *seed*, *N* = 50, *m* = 5, *T* = 100, *E* = 3, lr = 0,01 | `run_single.py` |
| `metrics_per_round.json` | Daftar 101 entri (ronde 0–100). Tiap entri berisi `global_accuracy` (%) dan `per_client_accuracies` (50 nilai, skala 0–1) | `evaluate_fn` dan `evaluate_metrics_aggregation_fn` di `run_single.py` |
| `participation_log.json` | `final_counts`: berapa kali tiap klien terpilih. `per_round_counts`: hitungan kumulatif setelah tiap ronde | `fit_metrics_aggregation_fn` di `run_single.py` |
| `device_profiles.json` | Untuk tiap klien: `compute_speed` (sampel/detik), `bandwidth` (MB/detik), `num_samples`, `duration` (*t_i*) | `DeviceModel.to_dict()` di `src/system/device_model.py` |
| `final_metrics.json` | A1, A2, B1, B2, B3, `accuracy_history` (100 nilai), `per_client_final`, `sim_round_durations`, `sim_cumulative_time`, `sim_total_time_seconds`, `A2_time_to_target_seconds` | `compute_all_metrics` dan `compute_simulated_time_metrics` |

Dua sumber nilai paling dasar adalah:

- **Akurasi global ronde *t*** = (jumlah gambar data uji yang diprediksi benar ÷ 10.000) × 100. Dihitung oleh `compute_global_accuracy` di `evaluator.py`.
- **Akurasi klien *i*** = jumlah sampel latih lokal klien *i* yang diprediksi benar ÷ |*D_i*|. Dihitung oleh `FLClient.evaluate` di `src/client/fl_client.py`, yang mengiterasi `self.trainloader`. Evaluasi ini dilakukan pada ke-50 klien setiap ronde.

Ronde 0, yaitu model awal sebelum pelatihan (akurasi 10,79%), **tidak** dipakai di metrik mana pun.

---

## 1. Tahap 1 — Metrik per Eksperimen (*seed* 42)

### 1.1 A1 — Akurasi global akhir

**Kode.** `compute_global_accuracy(model, test_loader)` dijalankan pada model global setelah ronde 100.

**Rumus.** A1 = (jumlah prediksi benar pada data uji ÷ 10.000) × 100.

**Data mentah.** Nilai `metrics_per_round.json`, entri `round = 100`, adalah `global_accuracy = 73.59`.

**Perhitungan.** 73,59% berarti 7.359 dari 10.000 gambar uji CIFAR-10 diklasifikasikan benar. Nilai ini sama dengan elemen terakhir `accuracy_history` dan nilai `A1_global_accuracy` di `final_metrics.json`.

> **A1 (seed 42) = 73,59**

### 1.2 A_auc — Rata-rata akurasi sepanjang ronde

**Kode.** `compute_robust_metrics` di `analyze_results.py`:

```python
"A_auc_accuracy": sum(r["global_accuracy"] for r in rounds) / len(rounds)   # rounds = ronde 1..100
```

**Rumus.** A_auc = (1/100) · Σₜ₌₁¹⁰⁰ Acc(*t*).

**Data mentah.** `accuracy_history` berisi 100 nilai:

```
ronde 1–5   : 30.11, 28.89, 32.28, 39.29, 42.66
...
ronde 96–100: 71.12, 72.18, 73.28, 72.78, 73.59
```

**Perhitungan.**
Σ Acc(*t*) = 6.592,70
A_auc = 6.592,70 ÷ 100 = **65,927**

### 1.3 A2 — Ronde menuju target

**Kode.** `compute_rounds_to_target(accuracy_history, target=70.0)` mengembalikan ronde pertama dengan akurasi ≥ target. Targetnya 85% untuk MNIST dan 70% untuk CIFAR-10.

**Data mentah** di sekitar ambang:

| Ronde | 36 | 37 | 38 | 39 | **40** | 41 |
|---|---|---|---|---|---|---|
| Akurasi (%) | 67,64 | 68,63 | 68,58 | 66,56 | **70,28** | 69,04 |

**Perhitungan.** Ronde 40 adalah ronde pertama dengan akurasi ≥ 70. Akurasi ronde 41 turun lagi di bawah 70, tetapi itu tidak memengaruhi A2.

> **A2 (seed 42) = 40 ronde**

### 1.4 T dan T_total — Waktu simulasi

**Kode.**
- `DeviceModel.client_duration` dan `DeviceModel.round_duration` di `src/system/device_model.py`;
- `compute_simulated_time_metrics` di `run_single.py`.

**Rumus.**

```
M     = Σ(numel × 4 byte) / 10⁶      = 1.070.986 × 4 / 10⁶ = 4,283944 MB   (CNN CIFAR-10)
t_i   = |D_i| · E / s_i  +  2M / b_i                                        (E = 3)
τ_t   = max_{i ∈ P_t} t_i                                                   (ronde sinkron)
C_t   = Σ_{k=1..t} τ_k                                                      (waktu kumulatif)
T     = C_{A2}               (waktu simulasi saat target pertama tercapai)
T_total = C_100
```

**Langkah 1: siapa yang terpilih di tiap ronde.** Log partisipasi bersifat kumulatif. Klien yang terpilih di ronde *t* adalah klien yang hitungannya naik dibanding ronde *t* − 1. Untuk ronde 1, semua klien naik dari 0 ke 1, sehingga P₁ = {7, 24, 29, 34, 46}.

**Langkah 2: menghitung *t_i***. Contoh klien 34, dengan data dari `device_profiles.json`:

| Besaran | Nilai |
|---|---|
| |*D*₃₄| | 777 sampel |
| *s*₃₄ | 53,785 sampel/detik |
| *b*₃₄ | 37,805 MB/detik |
| Waktu komputasi = 777 × 3 ÷ 53,785 | 43,3392 detik |
| Waktu komunikasi = 2 × 4,283944 ÷ 37,805 | 0,2266 detik |
| ***t*₃₄** | **43,5659 detik** |

**Langkah 3: durasi ronde = klien terlambat.**

| Ronde | Klien terpilih → *t_i* (detik) | τ_t (maks) | Kumulatif *C_t* |
|---|---|---|---|
| 1 | 7 → 12,85; 24 → 27,07; 29 → 4,66; **34 → 43,57**; 46 → 39,50 | 43,566 | 43,566 |
| 2 | 13 → 21,70; **20 → 88,65**; 36 → 22,35; 41 → 26,53; 45 → 14,73 | 88,650 | 132,215 |
| 3 | 6 → 27,37; 11 → 37,25; 32 → 4,23; 40 → 4,63; **48 → 173,82** | 173,818 | 306,033 |
| … | … | … | … |
| 39 | | | 2.593,840 |
| 40 | (termasuk klien 48) | 173,818 | **2.767,658** |
| … | … | … | … |
| 100 | | | **6.922,911** |

**Langkah 4: ambil nilainya.** A2 = 40, sehingga T = *C*₄₀ = 2.593,840 + 173,818 = **2.767,66 detik**. T_total adalah jumlah ke-100 durasi ronde, yaitu **6.922,91 detik**.

### 1.5 B1 — Simpangan baku akurasi per klien

**Kode.** `compute_accuracy_variance` mengembalikan `np.std(per_client_accuracies)`. Fungsi ini menggunakan **simpangan baku populasi** (pembagi *N*, `ddof = 0`). Nama fungsinya *variance*, tetapi isinya simpangan baku.

**Rumus.** B1 = √[(1/*N*) Σᵢ (*a_i* − ā)²], dengan *N* = 50.

**Data mentah.** `per_client_final` berisi 50 akurasi klien pada ronde 100, skala 0–1. Nilai terkecil adalah 0,7375, 0,7525, 0,7558; nilai terbesar 0,9332, 0,9393, 0,9682.

**Perhitungan.**

| Langkah | Nilai |
|---|---|
| Σ *a_i* | 42,032511 |
| ā = 42,032511 ÷ 50 | 0,840650 |
| Σ (*a_i* − ā)² | 0,141967 |
| Varians = 0,141967 ÷ 50 | 0,00283933 |
| **B1** = √0,00283933 | **0,053285** |

Interpretasinya: akurasi model global pada data latih tiap klien rata-rata 84,07%, dengan simpangan sekitar 5,3 poin persen antarklien.

> Catatan: daftar akurasi per klien tidak membawa identitas klien, karena *callback* Flower tidak menyediakannya. Hal ini tidak menjadi masalah untuk B1 dan B2, karena simpangan baku dan Gini tidak bergantung pada urutan nilai.

### 1.6 B1_lastK — B1 dirata-rata 5 ronde terakhir

**Kode.** `compute_robust_metrics` di `analyze_results.py`, dengan K = 5.

**Perhitungan.** Untuk setiap ronde, B1 dihitung dengan rumus 1.5, lalu kelima nilainya dirata-rata.

| Ronde | 96 | 97 | 98 | 99 | 100 |
|---|---|---|---|---|---|
| B1 ronde tersebut | 0,064460 | 0,053734 | 0,051359 | 0,058251 | 0,053285 |

B1_lastK = (0,064460 + 0,053734 + 0,051359 + 0,058251 + 0,053285) ÷ 5 = **0,056218**

### 1.7 B2 — Koefisien Gini akurasi per klien

**Kode.** `compute_gini_coefficient`:

```python
values = np.sort(values); n = len(values); indices = np.arange(1, n + 1)
gini = (2 * np.sum(indices * values) - (n + 1) * values.sum()) / (n * values.sum())
```

**Rumus.** Untuk *x*₍₁₎ ≤ … ≤ *x*₍ₙ₎ yang sudah diurutkan naik:
G = [2 Σᵢ *i*·*x*₍ᵢ₎ − (*n* + 1) Σ *x*] ÷ (*n* · Σ *x*)

**Perhitungan.** Datanya sama dengan B1, yaitu 50 akurasi ronde 100.

| Langkah | Nilai |
|---|---|
| Urutkan naik | *x*₍₁₎ = 0,7375; *x*₍₂₎ = 0,7525; … ; *x*₍₅₀₎ = 0,9682 |
| Σ *x* | 42,032511 |
| Σ *i*·*x*₍ᵢ₎ | 1.109,772631 |
| Pembilang = 2 × 1.109,772631 − 51 × 42,032511 = 2.219,545262 − 2.143,658067 | 75,887195 |
| Penyebut = 50 × 42,032511 | 2.101,625556 |
| **B2** = 75,887195 ÷ 2.101,625556 | **0,036109** |

### 1.8 B3 — Simpangan baku jumlah partisipasi

**Kode.** `compute_participation_fairness` mengembalikan `np.std(counts)`, simpangan baku populasi dengan pembagi *N*. Klien yang tidak pernah terpilih diisi 0 (`setdefault(str(i), 0)` di `run_single.py`).

**Data mentah.** `final_counts` berisi jumlah keterpilihan *y_i* tiap klien. Sebarannya:

| Jumlah terpilih *y* | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Banyak klien | 1 | 2 | 3 | 3 | 5 | 8 | 9 | 4 | 6 | 2 | 4 | 1 | 2 |

**Perhitungan.**

| Langkah | Nilai |
|---|---|
| Σ *y_i* = 100 ronde × 5 klien | 500 |
| ȳ = 500 ÷ 50 | 10 |
| Σ (*y_i* − 10)² | 396 |
| Varians = 396 ÷ 50 | 7,92 |
| **B3** = √7,92 | **2,8142** |

Pembanding teoretisnya adalah seleksi acak murni. Di sana *y_i* ~ Binomial(100; 0,1), dengan simpangan baku √(100 × 0,1 × 0,9) = 3,0.

### 1.9 B4q — *Jain's Fairness Index* berbobot kualitas

**Kode.**
- `client_quality_from_partition` dan `compute_jain_fairness_index` di `evaluator.py`;
- `compute_jfi_metrics` di `analyze_results.py`.

**Rumus.**

```
n_class_i = 10 − |missing_classes_i|                    (dari partition_info.json)
z_i       = 0,5 + 0,5 · (n_class_i − min) / (max − min) (min-max ke [0,5; 1])
JFI       = (Σ y_i/z_i)² / (N · Σ (y_i/z_i)²)
```

**Langkah 1: kualitas klien.** Data diambil dari `data/partitions/cifar10/alpha10_seed42_n50/partition_info.json`.
- 48 klien memiliki 10 kelas, jadi *z* = 1,0.
- 2 klien kehilangan satu kelas, jadi *z* = 0,5:
  - klien 32 tidak memiliki kelas 4, dan terpilih 9 kali;
  - klien 34 tidak memiliki kelas 3, dan terpilih 6 kali.

Hasilnya min = 9 dan maks = 10.

**Langkah 2: bobot *y_i*/*z_i*.**
- Klien 32: 9 ÷ 0,5 = 18.
- Klien 34: 6 ÷ 0,5 = 12.
- Klien lain: *y_i* ÷ 1 = *y_i*.

| Langkah | Nilai |
|---|---|
| Σ *y_i*/*z_i* = 500 − 9 − 6 + 18 + 12 | 515 |
| Σ (*y_i*/*z_i*)² = 5.396 − 81 − 36 + 324 + 144 (dengan Σ *y_i*² = 5.396) | 5.747 |
| **B4q** = 515² ÷ (50 × 5.747) = 265.225 ÷ 287.350 | **0,92300** |

Versi tanpa bobot (B4) = 500² ÷ (50 × 5.396) = 250.000 ÷ 269.800 = 0,92661.

### 1.10 Ringkasan Tahap 1 (*seed* 42)

| A1 | A_auc | A2 | T (detik) | T_total (detik) | B1 | B1_lastK | B2 | B3 | B4q |
|---|---|---|---|---|---|---|---|---|---|
| 73,59 | 65,927 | 40 | 2.767,66 | 6.922,91 | 0,053285 | 0,056218 | 0,036109 | 2,8142 | 0,92300 |

---

## 2. Tahap 2 — Agregasi 5 *Seed*: Rata-rata ± Simpangan Baku

**Kode.**
- `build_summary_table` di `analyze_results.py` menggunakan `group[col].mean()` dan `group[col].std()`;
- `descriptive` di `analysis_extra.py` juga menghitung 95% CI.

Penting: `pandas.Series.std()` memakai **simpangan baku sampel** (pembagi *n* − 1, `ddof = 1`). Ini berbeda dengan B1 dan B3 di Tahap 1, yang memakai pembagi *N*. Alasannya:

- di Tahap 1, ke-50 klien adalah seluruh populasi run itu;
- di Tahap 2, kelima *seed* adalah sampel dari replikasi yang mungkin.

### 2.1 Langkah 1: kumpulkan nilai Tahap 1 dari kelima *seed*

Setiap baris dihitung dengan langkah yang sama seperti Bagian 1.

| *Seed* | A1 | A_auc | A2 | T | T_total | B1 | B1_lastK | B2 | B3 | B4q |
|---|---|---|---|---|---|---|---|---|---|---|
| 42 | 73,59 | 65,9270 | 40 | 2.767,66 | 6.922,91 | 0,053285 | 0,056218 | 0,036109 | 2,8142 | 0,9230 |
| 123 | 72,17 | 66,0635 | 43 | 2.551,35 | 6.708,12 | 0,061369 | 0,055988 | 0,041658 | 3,0984 | 0,8477 |
| 456 | 72,57 | 65,8790 | 48 | 2.868,26 | 5.830,98 | 0,057839 | 0,066362 | 0,039195 | 3,3645 | 0,8828 |
| 789 | 73,40 | 65,4123 | 43 | 1.810,55 | 4.324,41 | 0,056115 | 0,057134 | 0,037675 | 2,9120 | 0,9170 |
| 1024 | 73,97 | 65,5543 | 41 | 2.429,53 | 6.152,24 | 0,047579 | 0,054055 | 0,032177 | 3,7789 | 0,8673 |

### 2.2 Langkah 2: contoh lengkap A1 → 73,14 ± 0,75

**Rata-rata.**
x̄ = (73,59 + 72,17 + 72,57 + 73,40 + 73,97) ÷ 5 = 365,70 ÷ 5 = **73,14**

**Simpangan baku sampel.**

| *Seed* | *x* | *x* − x̄ | (*x* − x̄)² |
|---|---|---|---|
| 42 | 73,59 | +0,45 | 0,2025 |
| 123 | 72,17 | −0,97 | 0,9409 |
| 456 | 72,57 | −0,57 | 0,3249 |
| 789 | 73,40 | +0,26 | 0,0676 |
| 1024 | 73,97 | +0,83 | 0,6889 |
| **Σ** | | | **2,2248** |

*s* = √[2,2248 ÷ (5 − 1)] = √0,5562 = 0,7458 ≈ **0,75**

> **A1 (CIFAR-10, α = 1,0, Random) = 73,14 ± 0,75**
> Nilai ini sama dengan `summary_table.csv` (`A1_global_accuracy_mean = 73.14`, `_std = 0.745788`) dan tabel di `docs/ANALISIS_HASIL.md`.

**95% *confidence interval*.** Ini rumus pada `descriptive()` di `analysis_extra.py`.

| Langkah | Nilai |
|---|---|
| *t*₀,₉₇₅; ₄ (`stats.t.ppf(0.975, 4)`) | 2,7764 |
| Galat baku = *s* ÷ √*n* = 0,7458 ÷ √5 | 0,3335 |
| Setengah lebar = 2,7764 × 0,3335 | 0,9260 |
| **CI** = 73,14 ± 0,926 | **[72,21; 74,07]** |

### 2.3 Hasil agregasi seluruh metrik untuk sel ini

Setiap baris dihitung dengan langkah 2.2: jumlahkan, bagi 5, hitung Σ(*x* − x̄)², bagi 4, lalu akarkan.

| Metrik | Σ *x* | Rata-rata | Σ(*x* − x̄)² | *s* | 95% CI |
|---|---|---|---|---|---|
| A1 | 365,70 | **73,14** | 2,2248 | **0,75** | [72,21; 74,07] |
| A_auc | 328,8361 | **65,77** | 0,2971 | **0,27** | [65,43; 66,11] |
| A2 | 215 | **43,0** | 38 | **3,08** | [39,17; 46,83] |
| T (detik) | 12.427,34 | **2.485,47** | 689.149,6 | **415,08** | [1.970,08; 3.000,85] |
| T_total (detik) | 29.938,66 | **5.987,73** | 4.211.784 | **1.026,13** | [4.713,62; 7.261,84] |
| B1 | 0,276187 | **0,0552** | 0,00010760 | **0,0052** | [0,0488; 0,0617] |
| B1_lastK | 0,289758 | **0,0580** | 0,00009345 | **0,0048** | [0,0519; 0,0640] |
| B2 | 0,186814 | **0,0374** | 0,00005037 | **0,0035** | [0,0330; 0,0418] |
| B3 | 15,96809 | **3,19** | 0,6040 | **0,39** | [2,71; 3,68] |
| B4q | 4,437819 | **0,888** | 0,004143 | **0,032** | [0,848; 0,928] |

Semua nilai ini sama dengan `summary_table.csv` dan `extra_descriptive_ci.csv`. Nilai B1 = 0,055 ± 0,005 juga cocok dengan tabel B1 di `ANALISIS_HASIL.md`.

---

## 3. Tahap 3 — Uji Statistik (contoh: A1, CIFAR-10)

Tahap ini membandingkan antarsel. Satu sel saja tidak cukup, jadi contohnya memakai ketiga strategi pada CIFAR-10. Nilai per *seed* masing-masing strategi dihitung dengan langkah Bagian 1–2:

| *Seed* | 42 | 123 | 456 | 789 | 1024 | Rata-rata ± *s* |
|---|---|---|---|---|---|---|
| Random | 73,59 | 72,17 | 72,57 | 73,40 | 73,97 | 73,14 ± 0,75 |
| Oort (`performance`) | 71,35 | 71,56 | 73,25 | 73,41 | 71,89 | 72,29 ± 0,97 |
| FairFedCS (`fairness`) | 71,78 | 72,37 | 73,17 | 72,90 | 72,84 | 72,61 ± 0,55 |

### 3.1 Kruskal–Wallis (dalam satu sel dataset × α)

**Kode.** `kruskal_posthoc` di `analysis_extra.py` memanggil `scipy.stats.kruskal`.

**Langkah 1.** Gabungkan ke-15 nilai, lalu beri peringkat 1–15. Tidak ada nilai kembar.

| | 42 | 123 | 456 | 789 | 1024 | Σ peringkat *R_j* |
|---|---|---|---|---|---|---|
| Random | 14 | 5 | 7 | 12 | 15 | **53** |
| Oort | 1 | 2 | 11 | 13 | 4 | **31** |
| FairFedCS | 3 | 6 | 10 | 9 | 8 | **36** |

**Langkah 2.** Hitung H dengan *N* = 15 dan *n_j* = 5:

```
H = 12 / (N(N+1)) · Σ R_j² / n_j  −  3(N+1)
  = 12/240 · (53² + 31² + 36²)/5 − 48
  = 0,05 · (2809 + 961 + 1296)/5 − 48
  = 0,05 · 1013,2 − 48 = 2,66
```

**Langkah 3.** Nilai p = P(χ²₂ ≥ 2,66) = **0,264**. Artinya, tidak ada bukti perbedaan A1 antarstrategi pada CIFAR-10 α = 1,0.

### 3.2 Mann–Whitney berpasangan + koreksi Holm

**Kode.**
- `scipy.stats.mannwhitneyu(..., alternative="two-sided")`. Untuk *n* = 5 tanpa nilai kembar, p dihitung secara eksak.
- Fungsi `holm()` di `analysis_extra.py`.

**Statistik U.** U = banyaknya pasangan (*a*, *b*) dengan *a* dari grup pertama lebih besar dari *b* dari grup kedua, dari 5 × 5 = 25 pasangan. Contoh Random vs Oort: dari 25 pasangan, 20 dimenangkan Random, sehingga U = 20.

**Koreksi Holm.** Urutkan p mentah dari kecil ke besar, kalikan dengan (*k* − peringkat + 1), lalu paksa agar hasilnya tidak menurun.

| Pasangan | U | p mentah | Urutan | Pengali | p Holm |
|---|---|---|---|---|---|
| Random vs Oort | 20 | 0,1508 | 1 | × 3 | 0,4524 |
| Random vs FairFedCS | 18 | 0,3095 | 2 | × 2 | max(0,4524; 0,6190) = 0,6190 |
| Oort vs FairFedCS | 11 | 0,8413 | 3 | × 1 | max(0,6190; 0,8413) = 0,8413 |

Dengan *n* = 5 per grup, p eksak terkecil yang mungkin adalah 2/252 = 0,0079. Ini terjadi ketika kelima nilai satu grup semuanya lebih besar dari grup lain.

### 3.3 ANOVA dua arah (strategi × α) per dataset

**Kode.** `anova_two_way` di `analysis_extra.py` memanggil `pingouin.anova(between=["strategy", "alpha"])`. Datanya 45 run CIFAR-10: 3 strategi × 3 α × 5 *seed*.

**Langkah 1: rata-rata sel, rata-rata marginal, dan rata-rata total.**

| | α = 0,1 | α = 0,5 | α = 1,0 | Marginal strategi |
|---|---|---|---|---|
| FairFedCS | 54,724 | 69,752 | 72,612 | 65,6960 |
| Oort | 55,636 | 70,050 | 72,292 | 65,9927 |
| Random | 52,322 | 70,572 | 73,140 | 65,3447 |
| **Marginal α** | 54,2273 | 70,1247 | 72,6813 | **ȳ = 65,6778** |

**Langkah 2: jumlah kuadrat.** Desainnya seimbang: 15 observasi per level strategi, 15 per level α, dan 5 per sel.

```
SS_strategi = 15 · Σ(ȳ_s − ȳ)² = 15 · (0,0182² + 0,3149² + (−0,3331)²)       =     3,157
SS_α        = 15 · Σ(ȳ_a − ȳ)² = 15 · ((−11,4504)² + 4,4469² + 7,0036²)       = 2.999,059
SS_sel      =  5 · Σ(ȳ_sel − ȳ)²                                              = 3.031,922
SS_interaksi = SS_sel − SS_strategi − SS_α                                    =    29,706
SS_galat    = Σ(y − ȳ_sel)²  (penyimpangan tiap run dari rata-rata selnya)    =   284,712
SS_total    = Σ(y − ȳ)²                                                       = 3.316,635  (= jumlah keempat SS di atas)
```

**Langkah 3: F, p, dan η²p.**
- MS = SS ÷ df.
- F = MS_efek ÷ MS_galat, dengan MS_galat = 284,712 ÷ 36 = 7,9087.
- η²p = SS_efek ÷ (SS_efek + SS_galat).

| Efek | SS | df | MS | F | p | η²p |
|---|---|---|---|---|---|---|
| Strategi | 3,157 | 2 | 1,578 | 0,1996 | 0,820 | 3,157/287,869 = **0,011** |
| α | 2.999,059 | 2 | 1.499,530 | 189,61 | 7,7 × 10⁻²⁰ | 2.999,059/3.283,771 = **0,913** |
| Strategi × α | 29,706 | 4 | 7,427 | 0,939 | 0,453 | 29,706/314,418 = **0,094** |
| Galat | 284,712 | 36 | 7,909 | | | |

Hasil ini sama dengan `extra_anova_two_way.csv`. Angka "α menjelaskan 91% variasi akurasi CIFAR-10 (η²p = 0,913)" di `ANALISIS_HASIL.md` berasal dari baris α di atas.

**Uji asumsi** pada baris yang sama di CSV:
- Shapiro–Wilk dilakukan pada residual *y* − ȳ_sel, dengan p = 8,8 × 10⁻⁷;
- Levene antar-9 sel menghasilkan p = 0,0069.

Kedua asumsi dilanggar, dan karena itulah Kruskal–Wallis (3.1) dipakai sebagai pendamping.

### 3.4 Korelasi Spearman A1–B1 (RM2)

**Kode.** `accuracy_fairness_correlation` memanggil `scipy.stats.spearmanr` atas 45 run CIFAR-10.

**Cara hitung.** Ubah A1 dan B1 masing-masing menjadi peringkat 1–45, lalu hitung korelasi Pearson antara kedua peringkat itu. Run *seed* 42 di sel ini memiliki A1 = 73,59, peringkat 44 dari 45 (tertinggi kedua), dan B1 = 0,0533, salah satu yang terkecil.

Hasilnya ρ = **−0,899** dengan p = 5,6 × 10⁻¹⁷. Perhitungan ulang dengan Pearson pada peringkat memberikan angka yang sama. Tanda negatif berarti akurasi tinggi berjalan bersama ketimpangan rendah, sehingga tidak ada *trade-off*.

### 3.5 RM3 — Konsistensi lintas dataset

**(a) Transformasi z-score per dataset.** `three_way(df, "zscore")` menghitung z = (*x* − rata-rata dataset) ÷ *s* dataset, memakai 45 run per dataset dan `ddof = 1`.

| Dataset | Rata-rata A1 (45 run) | *s* |
|---|---|---|
| MNIST | 98,967 | 0,509 |
| CIFAR-10 | 65,678 | 8,682 |

Contoh *seed* 42: z = (73,59 − 65,678) ÷ 8,682 = **0,911**.

Setelah transformasi, ANOVA tiga arah (strategi × α × dataset) dijalankan dengan df galat = 90 − 18 = 72. Untuk A1:
- strategi: F(2,72) = 0,90, p = 0,410;
- strategi × dataset: F(2,72) = 0,69, p = 0,505;
- efek utama dataset: F ≈ 0, p = 1. Ini konsekuensi transformasi, karena rata-rata tiap dataset dipaksa menjadi 0. Efek ini **bukan** temuan.

Versi peringkat (`three_way(df, "rank")`) mengganti z dengan peringkat 1–45 per dataset.

**(b) Urutan strategi dan Kendall τ dalam satu α.** Datanya rata-rata sel A1 untuk α = 1,0.

| | FairFedCS | Oort | Random | Urutan |
|---|---|---|---|---|
| MNIST | 99,240 | 99,218 | 99,184 | FairFedCS > Oort > Random |
| CIFAR-10 | 72,612 | 72,292 | 73,140 | Random > FairFedCS > Oort |

Kendall τ dihitung dari 3 pasangan:
- (FairFedCS, Oort): searah di kedua dataset → konkordan.
- (FairFedCS, Random): berlawanan → diskordan.
- (Oort, Random): berlawanan → diskordan.

τ = (1 − 2) ÷ 3 = **−0,333**. Nilai ini sama dengan `tau_within_a1.0` di `extra_rm3_kendall_tau.csv`.

τ untuk 9 sel sekaligus (0,722; p = 0,006) jauh lebih tinggi karena ikut menangkap tren α yang sama di kedua dataset. Karena itu yang dipakai untuk menilai strategi adalah τ di dalam setiap α.

### 3.6 *Pareto frontier* (dalam satu dataset × α)

**Kode.** `build_pareto_frontier` di `analyze_results.py`.

**Aturan dominasi.** Titik *i* terdominasi bila ada strategi lain dengan A1 ≥ dan Gini ≤, dengan minimal satu dari keduanya lebih baik secara tegas.

| CIFAR-10, α = 1,0 | Rata-rata A1 | Rata-rata B2 | Terdominasi oleh | Pareto-optimal |
|---|---|---|---|---|
| Random | 73,140 | 0,0374 | — | **Ya** |
| FairFedCS | 72,612 | 0,0488 | Random (A1 lebih tinggi **dan** Gini lebih rendah) | Tidak |
| Oort | 72,292 | 0,0514 | Random | Tidak |

Versi *robust* (`pareto_data_robust.csv`) memakai rata-rata 5 ronde terakhir:

| | A1_lastK | B2_lastK | Pareto-optimal |
|---|---|---|---|
| FairFedCS | 72,575 | 0,0483 | **Ya**: A1 tertinggi |
| Random | 72,405 | 0,0395 | **Ya**: Gini terendah |
| Oort | 71,982 | 0,0507 | Tidak (terdominasi oleh keduanya) |

---

## 4. Ringkasan Jejak Satu Angka

```
gambar uji benar / 10.000 × 100  ──►  73,59 (seed 42, ronde 100)        [Tahap 1, evaluator.py]
73,59; 72,17; 72,57; 73,40; 73,97 ──►  rata-rata 73,14; s(n−1) 0,746     [Tahap 2, summary_table.csv]
                                  ──►  dilaporkan "73,14 ± 0,75"         [ANALISIS_HASIL.md]
15 nilai (3 strategi × 5 seed)    ──►  H = 2,66; p = 0,264               [Tahap 3, Kruskal–Wallis]
45 nilai CIFAR-10                 ──►  F_α = 189,6; η²p = 0,913           [Tahap 3, ANOVA]
```

## 5. Catatan Penting tentang Pembagi Simpangan Baku

| Dipakai di | Pembagi | Alasan |
|---|---|---|
| B1, B3 (antar-50 klien dalam satu run) | *N* (`np.std`, `ddof = 0`) | Ke-50 klien adalah seluruh populasi run tersebut |
| ± pada tabel hasil (antar-5 *seed*) | *n* − 1 (`pandas .std()`, `ddof = 1`) | Lima *seed* adalah sampel dari replikasi yang mungkin |
| z-score RM3 (antar-45 run per dataset) | *n* − 1 (`pandas .std()`) | Idem |

Kalau B1 dihitung dengan pembagi 49, hasilnya akan sedikit lebih besar: 0,053285 × √(50/49) = 0,053826. Angka yang dilaporkan memakai pembagi 50, sesuai kode.

## 6. Skrip Reproduksi

Semua angka di atas bisa dicetak ulang dari *root* proyek dengan `venv/bin/python`:

```python
import json, sys, numpy as np
sys.path.insert(0, ".")
from src.metrics.evaluator import (compute_rounds_to_target, compute_accuracy_variance,
    compute_gini_coefficient, compute_participation_fairness,
    compute_jain_fairness_index, client_quality_from_partition)
from src.data.partitioner import load_partition_info

d = "results_system/random_cifar10_a1.0_s42_n50"
fm = json.load(open(f"{d}/final_metrics.json"))
pr = json.load(open(f"{d}/metrics_per_round.json"))
pl = json.load(open(f"{d}/participation_log.json"))
h, pc = fm["accuracy_history"], fm["per_client_final"]
counts = {str(i): int(pl["final_counts"].get(str(i), 0)) for i in range(50)}
q = client_quality_from_partition(load_partition_info("cifar10", 1.0, 42, 50))

print("A1      ", h[-1])
print("A_auc   ", sum(h) / len(h))
print("A2      ", compute_rounds_to_target(h, 70.0))
print("T       ", fm["A2_time_to_target_seconds"], "T_total", fm["sim_total_time_seconds"])
print("B1      ", compute_accuracy_variance(pc))
print("B1_lastK", np.mean([compute_accuracy_variance(r["per_client_accuracies"]) for r in pr[-5:]]))
print("B2      ", compute_gini_coefficient(pc))
print("B3      ", compute_participation_fairness(counts))
print("B4q     ", compute_jain_fairness_index(counts, q))

# Tahap 2 dan 3 untuk seluruh grid:
#   venv/bin/python experiments/analyze_results.py   -> results_system/analysis_n50/
#   venv/bin/python experiments/analysis_extra.py    -> notebooks/figures/results_system_n50/extra_*.csv
```
