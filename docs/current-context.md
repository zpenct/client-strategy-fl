# Konteks Proyek Skripsi — Seleksi Klien pada FedAvg di Bawah Label Skew

> **Fungsi dokumen:** pengingat lengkap kondisi proyek per **2026-10-23** (status pekerjaan diperbarui 2026-12-01): definisi, rencana, rumus, alur, hal teknis, keputusan desain, dan hasil eksperimen. Baca ini dulu sebelum melanjutkan pekerjaan.
>
> **Dokumen terkait:**
> - `docs/ANALISIS_HASIL.md`: analisis statistik lengkap, sumber angka hasil
> - `bab/`: naskah skripsi terbaru (`Bab 1 - Reviced.md`, `Bab 2 - Reviced.md`, `Bab 3 - Draft.md`, `Bab 4 - Draft.md`, `referensi.md`, `pertanyaan_sidang.md`)
> - `docs/perhitungan.md`: penelusuran perhitungan dari hasil mentah ke angka yang dilaporkan
> - `Bab 2 - Draft Hasil - Fayzul Haq.md`: metode penelitian resmi, dengan letak kode dan referensi untuk setiap rumus
> - `docs/power_point.md`: panduan slide
> - `current.md`: log perubahan (*refactor log*) dan prompt analisis
> - `skripsi.md`: proposal (**RM3 di dalamnya masih versi lama**)

---

## Daftar Isi

1. [Identitas dan Tujuan Penelitian](#1-identitas-dan-tujuan-penelitian)
2. [Definisi dan Istilah](#2-definisi-dan-istilah)
3. [Rancangan Eksperimen (Final)](#3-rancangan-eksperimen-final)
4. [Strategi Seleksi Klien dan Rumusnya](#4-strategi-seleksi-klien-dan-rumusnya)
5. [Simulasi Heterogenitas Perangkat](#5-simulasi-heterogenitas-perangkat)
6. [Metrik Evaluasi](#6-metrik-evaluasi)
7. [Teknik Analisis Statistik](#7-teknik-analisis-statistik)
8. [Struktur Kode dan Alur Teknis](#8-struktur-kode-dan-alur-teknis)
9. [Cara Menjalankan](#9-cara-menjalankan)
10. [Hasil Eksperimen (Detail)](#10-hasil-eksperimen-detail)
11. [Penyimpangan dari Paper dan Batasan](#11-penyimpangan-dari-paper-dan-batasan)
12. [Riwayat Keputusan Penting](#12-riwayat-keputusan-penting)
13. [Status Pekerjaan dan To-Do](#13-status-pekerjaan-dan-to-do)

---

## 1. Identitas dan Tujuan Penelitian

| Item | Isi |
|---|---|
| Judul | Analisis Perbandingan Strategi Seleksi Klien pada Algoritma FedAvg dalam Sistem Federated Learning dengan Data Label-Skewed |
| Peneliti | Muhammad Fayzul Haq (D121221003), Teknik Informatika Unhas |
| Pembimbing | Dr. Muhammad Abdillah Rahmat, S.T., M.T. |
| Jenis | Eksperimental kuantitatif komparatif, berbasis simulasi |
| Framework | Flower (flwr) 1.32.0 + PyTorch, simulasi 1 mesin |
| Branch kerja | `feat/stats-analysis` (commit terakhir `917f66d`) |

### Rumusan masalah (versi FINAL)

- **RM1:** Bagaimana pengaruh tiga strategi seleksi klien (random, performance-based, fairness-aware) terhadap akurasi global dan fairness antarklien pada berbagai tingkat label skew?
- **RM2:** Sejauh mana tingkat keparahan label skew memengaruhi trade-off antara akurasi global dan per-client fairness untuk masing-masing strategi, dan apakah pengaruh tersebut signifikan secara statistik?
- **RM3 (baru):** Apakah pola akurasi global dan fairness per-klien pada strategi seleksi klien (fairness-aware, performance-based, dan random) bersifat konsisten lintas dataset MNIST dan CIFAR-10 sepanjang rentang label skew (α)?

> RM3 lama ("pada α berapa fairness-aware menjadi optimal…") **sudah tidak dipakai**. Fokus RM3 bergeser dari mencari strategi optimal ke menguji konsistensi pola, sehingga Pareto turun menjadi analisis pendukung dan ANOVA tiga arah menjadi uji utama.

---

## 2. Definisi dan Istilah

### 2.1 Federated Learning

| Istilah | Definisi |
|---|---|
| Federated Learning (FL) | Pelatihan model bersama di banyak klien tanpa mengirim data mentah; yang dikirim hanya parameter model. |
| FedAvg | Agregasi rata-rata parameter berbobot jumlah data (McMahan dkk., 2017). |
| Ronde | Satu siklus: seleksi → kirim model → latih lokal → agregasi → evaluasi. |
| Client selection | Pemilihan *m* dari *N* klien setiap ronde. |
| Non-IID | Data antarklien tidak berdistribusi identik. |
| Label skew | Distribusi kelas setiap klien menyimpang dari distribusi global. |
| α Dirichlet | Konsentrasi partisi; α kecil berarti skew berat (0,1 berat · 0,5 sedang · 1,0 ringan). |
| Quantity skew | Ketimpangan jumlah data antarklien. Ikut muncul pada partisi Dirichlet. |
| Straggler | Klien lambat yang menahan selesainya ronde sinkron. |
| Client drift | Model lokal menyimpang arah karena data lokal berbeda (Wang dkk., 2020). |

### 2.2 Tiga jenis fairness (penting, sering tertukar)

| Jenis | Metrik | Yang diukur | Strategi yang "unggul" |
|---|---|---|---|
| **Fairness per-klien (akurasi)** | B1, B2 | Apakah akurasi model global merata di semua klien | Tidak ada yang konsisten |
| **Fairness partisipasi mutlak** | B3 | Apakah semua klien dipilih sama sering | Random |
| **Fairness seleksi relatif kualitas** (definisi paper FairFedCS) | B4q | Apakah frekuensi seleksi sebanding kualitas data | Random ≥ FairFedCS |

FairFedCS **tidak** mengejar pemerataan mutlak. Paper-nya (Shi dkk., 2023, §2) justru menyatakan seleksi sama rata bisa dianggap tidak adil oleh klien yang berkontribusi besar (*free-rider*).

### 2.3 Simbol statistik

| Simbol | Arti |
|---|---|
| n | Ulangan per sel = 5 seed |
| N | Jumlah klien = 50 (bukan simbol statistik) |
| F(df1, df2) | Rasio variasi antar kelompok / dalam kelompok |
| p | Peluang mendapat hasil sebesar itu bila tidak ada efek; signifikan bila p < 0,05 |
| η²p | Besar efek: 0,01 kecil · 0,06 sedang · ≥ 0,14 besar (Cohen, 1988) |
| H | Statistik Kruskal–Wallis |
| U | Statistik Mann–Whitney |
| τ | Kendall tau (kesamaan urutan) |
| ρ | Spearman rho |
| CI 95% | x̄ ± t₀,₉₇₅;₄ · s/√5, dengan t = 2,776 |

Penjelasan lengkapnya ada di `current.md`, bagian "Glosarium simbol statistik".

---

## 3. Rancangan Eksperimen (Final)

### 3.1 Konfigurasi

| Kategori | Parameter | Nilai |
|---|---|---|
| Simulasi | N klien / m per ronde / T ronde | **50 / 5 (10%) / 100** |
| Pelatihan lokal | Epoch / optimizer / lr / batch | 3 / SGD momentum 0,9 / 0,01 / 32 |
| Dataset | | MNIST (60k latih, 10k uji), CIFAR-10 (50k latih, 10k uji) |
| Label skew | α | 0,1 · 0,5 · 1,0 |
| Replikasi | Seed | 42, 123, 456, 789, 1024 |
| Desain | Faktorial | 3 strategi × 3 α × 2 dataset × 5 seed = **90 eksperimen** |
| Heterogenitas | Kecepatan perangkat | Disimulasikan (`--system_hetero`) |
| Target akurasi | MNIST / CIFAR-10 | 85% / 70% |

Rata-rata keterpilihan per klien adalah T·m/N = 100·5/50 = **10 kali**.

### 3.2 Model

| | MNIST (`SimpleCNN`) | CIFAR-10 (`CIFARCNN`) |
|---|---|---|
| Konv 1 | 32 filter 5×5, ReLU, maxpool 2 | 32 filter 3×3 pad 1, BatchNorm, ReLU, maxpool 2 |
| Konv 2 | 64 filter 5×5, ReLU, maxpool 2 | 64 filter 3×3 pad 1, BatchNorm, ReLU, maxpool 2 |
| FC | 1024→128 → 10 | 4096→256, Dropout 0,5 → 10 |
| Parameter | 184.586 (0,74 MB) | 1.070.986 (4,28 MB) |

Normalisasi: MNIST (0,1307; 0,3081); CIFAR-10 mean (0,4914; 0,4822; 0,4465), std (0,2023; 0,1994; 0,2010). Tanpa augmentasi.

### 3.3 Partisi Dirichlet

$$\mathbf{p}_k \sim \mathrm{Dir}(\alpha \cdot \mathbf{1}_N), \quad \text{klien } i \text{ menerima } \lfloor p_{k,i}|D_k| \rfloor \text{ sampel kelas } k$$

Sisa pembulatan dibagi bergiliran. Partisi disimpan dan dipakai ulang oleh ketiga strategi, sehingga perbandingannya adil.

| Dataset | α | Kelas dominan/klien | Kelas hilang/klien | Klien terkecil |
|---|---|---|---|---|
| MNIST | 0,1 / 0,5 / 1,0 | 64,9% / 37,1% / 29,2% | 3,57 / 0,37 / 0,04 | 16 / 122 / 582 |
| CIFAR-10 | 0,1 / 0,5 / 1,0 | 65,3% / 36,6% / 28,2% | 3,80 / 0,38 / 0,07 | **2** / 87 / 341 |

### 3.4 Prosedur satu ronde FedAvg

1. Server memilih $S_t$ (5 klien) dengan strategi yang diuji.
2. Server mengirim $w_t$ ke klien terpilih.
3. Setiap klien melatih 3 epoch dengan SGD pada data lokal dan menghitung `loss_rms`.
4. Agregasi: $w_{t+1} = \sum_{i \in S_t} \frac{n_i}{\sum_j n_j} w^i_{t+1}$.
5. Model global dievaluasi pada test set terpusat (akurasi global) dan di data latih **semua 50 klien** (akurasi per-klien, `fraction_evaluate=1.0`).

---

## 4. Strategi Seleksi Klien dan Rumusnya

### 4.1 Random — `src/strategies/random_strategy.py`

$P(i \in S_t) = m/N = 0{,}1$. Seleksi bawaan FedAvg Flower, tanpa informasi data maupun perangkat.

### 4.2 Oort (performance-based) — `src/strategies/performance_strategy.py`

Mengikuti Lai dkk. (2021).

| Komponen | Rumus | Fungsi kode |
|---|---|---|
| Utilitas statistik | $U(i) = \lvert B_i \rvert \sqrt{\tfrac{1}{\lvert B_i \rvert}\sum_{k} \mathrm{Loss}(k)^2}$ | `compute_statistical_utility` (rata-rata 10 laporan `loss_rms` terakhir) |
| Ketidakpastian temporal | $U'(i) = U(i) + \sqrt{0{,}1 \log R / L(i)}$ | `compute_temporal_uncertainty` |
| Utilitas sistem | $\mathrm{Util}(i) = U'(i) \cdot (T/t_i)^{\mathbb{1}(T<t_i)\cdot 2}$ | `compute_system_penalty`, `compute_client_utility` |
| Pacer | T = persentil ke-30 durasi klien; setiap W = 5 ronde, jika utilitas W ronde terakhir < W ronde sebelumnya, persentil +5 | `update_pacer` |
| Eksploitasi | Utilitas di-*clip* pada persentil 95, kandidat teratas, sampling ∝ utilitas | `_select_exploitation` |
| Eksplorasi | Klien belum pernah dipilih, sampling ∝ 1/tᵢ (perangkat cepat diutamakan) | `_select_exploration` |
| ε | 0,9 → ×0,98 per ronde → batas bawah 0,2 | `configure_fit` |

Inti mekanismenya: Oort memilih klien dengan *loss* tinggi dan perangkat cepat. Akibatnya setiap ronde singkat, tetapi kadang melewatkan klien lambat yang informatif.

### 4.3 FairFedCS (fairness-aware) — `src/strategies/fairness_strategy.py`

Mengikuti Shi dkk. (2023).

| Komponen | Rumus | Fungsi kode |
|---|---|---|
| Shapley Value (eksak) | $\phi_i = \frac{1}{m}\sum_{S \subseteq S_t\setminus\{i\}} \binom{m-1}{\lvert S \rvert}^{-1}[f(w_{S\cup\{i\}}) - f(w_S)]$ | `_update_reputation_via_shapley` (32 subset per ronde) |
| Reputasi (Beta) | $r_i = \frac{a_i+1}{a_i+b_i+2}$; φ ≥ 0 → aᵢ+1, φ < 0 → bᵢ+1 | `reputation_of` |
| Antrean virtual | $Q_i(t+1) = \max[0, Q_i(t) + c_i(t) - x_i(t)]$, $c_i = \epsilon r_i \mathbb{1}[x_i=0]$, ε = m/N | `configure_fit` |
| CSI | $\Psi_i = \sigma r_i + Q_i$, σ = 0,6; pilih top-5 | `configure_fit` |

$w_\emptyset$ adalah model global sebelum ronde tersebut, dan *f* adalah akurasi pada test set. Evaluasi subset memakai model terpisah (`make_shapley_eval_fn` di `run_single.py`). Antrean tumbuh **sebanding reputasi**, sehingga klien bereputasi tinggi lebih cepat dipilih lagi.

---

## 5. Simulasi Heterogenitas Perangkat

File: `src/system/device_model.py` (`DeviceModel`).

$$s_i \sim \mathrm{LogNormal}(\ln 200, 1)\ \text{sampel/detik}, \qquad b_i \sim \mathrm{LogNormal}(\ln 5, 1)\ \text{MB/detik}$$

$$t_i = \frac{\lvert D_i \rvert \cdot E}{s_i} + \frac{2M}{b_i}, \qquad \tau_t = \max_{i\in S_t} t_i \quad (\text{FedAvg sinkron})$$

- RNG memakai `seed + 10000`, terpisah dari partisi, sehingga kecepatan **tidak berkorelasi** dengan label.
- Hanya Oort yang memakai tᵢ untuk seleksi. Waktu Random dan FairFedCS tetap dicatat dengan cara yang sama.
- Waktu simulasi **tidak** mencakup biaya server (Shapley FairFedCS).
- Distribusi log-normal adalah **asumsi peneliti**. Sebaran ±1 orde besaran mengacu Lai dkk. (2021), Gambar 2.

---

## 6. Metrik Evaluasi

| Kode | Definisi | Arah | Peran | Fungsi kode |
|---|---|---|---|---|
| **A1** | Akurasi global test set setelah ronde 100 | ↑ | Utama | `evaluator.compute_global_accuracy` |
| A_auc | Rata-rata akurasi ronde 1–100 | ↑ | Pendukung | `analyze_results.compute_robust_metrics` |
| A2 | Ronde pertama akurasi ≥ target | ↓ | **Deskriptif saja** (kosong bila target tidak tercapai) | `evaluator.compute_rounds_to_target` |
| **T** | Waktu simulasi kumulatif sampai target | ↓ | Utama (efisiensi) | `run_single.compute_simulated_time_metrics` |
| T_total | Total waktu simulasi 100 ronde | ↓ | Pendukung | idem |
| **B1** | √((1/N)Σ(aᵢ−ā)²), akurasi model global di **data latih lokal** ke-50 klien, ronde terakhir | ↓ | Utama | `evaluator.compute_accuracy_variance` (nama *variance*, isinya **std**) |
| B2 | Gini akurasi antarklien | ↓ | Konfirmasi B1 (ρ ≈ 0,99) | `evaluator.compute_gini_coefficient` |
| B1_lastK | B1 dirata-rata 5 ronde terakhir | ↓ | Uji ketahanan | `analyze_results.compute_robust_metrics` |
| **B3** | √((1/N)Σ(yᵢ−10)²), yᵢ = jumlah terpilih | ↓ | Utama | `evaluator.compute_participation_fairness` |
| **B4q** | JFI berbobot: (Σyᵢ/zᵢ)² / (N·Σ(yᵢ/zᵢ)²), zᵢ = jumlah kelas klien, *min-max* ke [0,5; 1] | ↑ | Utama (definisi paper FairFedCS) | `evaluator.compute_jain_fairness_index`, `client_quality_from_partition` |
| JFI tanpa bobot | — | — | **Tidak dilaporkan**: = 1/(1+(B3/10)²) persis | — |

Acuan teoretis B3 untuk Random: yᵢ ~ Binomial(100; 0,1), dengan std = √(100·0,1·0,9) = **3,0**. Hasil Random 3,16–3,19, yang memvalidasi implementasinya.

---

## 7. Teknik Analisis Statistik

Mengikuti Bab 2, Subbab 2.4.2. Tingkat signifikansi 0,05.

| Langkah | Teknik | RM | Kode / keluaran |
|---|---|---|---|
| 1 | Deskriptif: rata-rata ± std + **95% CI** (t, df = 4) | Semua | `analysis_extra.descriptive` → `extra_descriptive_ci.csv` |
| 2 | **ANOVA dua arah per dataset** (strategi × α), F(2,36) dan F(4,36), η²p | RM1, RM2 | `analysis_extra.anova_two_way` → `extra_anova_two_way.csv` |
| 3 | Uji asumsi: Shapiro–Wilk pada **residual**, Levene antar sel | — | kolom `shapiro_resid_p`, `levene_cells_p` |
| 4 | **Kruskal–Wallis** per (dataset, α) + **Mann–Whitney** 3 pasangan dengan **koreksi Holm**, termasuk untuk T | RM1 | `analysis_extra.kruskal_posthoc` → `extra_kruskal_mannwhitney_holm.csv`, `extra_time_to_target_mannwhitney_holm.csv` |
| 5a | **ANOVA tiga arah** (strategi × α × dataset) setelah **z-score per dataset**, ditambah versi **rank**; F(2,72) dan F(4,72) | RM3 | `analysis_extra.three_way` → `extra_rm3_three_way_anova.csv` |
| 5b | Kesamaan urutan strategi per α | RM3 | `analysis_extra.ordering` → `extra_rm3_strategy_ordering.csv` |
| 5c | Kendall τ (9 sel dan di dalam α) | RM3 | `analysis_extra.kendall` → `extra_rm3_kendall_tau.csv` |
| 6a | Spearman A1–B1 (ada/tidaknya trade-off) | RM2 | `analysis_extra.accuracy_fairness_correlation` → `extra_rm2_spearman_A1_B1.csv` |
| 6b | Pareto frontier (A1 vs B2 utama; B1, B3 pembanding) | RM2, pendukung RM3 | `analyze_results.build_pareto_frontier` → `pareto_data*.csv`, `fairness_threshold_summary*.csv` |

Aturan tafsir:
- Jika interaksi signifikan, efek utama strategi tidak ditafsirkan sendiri; lihat per α (langkah 4).
- Jika asumsi dilanggar, kesimpulan **wajib** dikonfirmasi uji non-parametrik.
- "Tidak signifikan" berarti **tidak ada bukti perbedaan**, bukan bukti tidak ada perbedaan.
- Pada z-score, efek utama dataset otomatis 0 dan tidak ditafsirkan; yang menjawab RM3 adalah **interaksi dengan dataset**.
- p terkecil Mann–Whitney dengan n = 5 adalah 0,0079.

---

## 8. Struktur Kode dan Alur Teknis

### 8.1 Peta file

```
src/
  data/partitioner.py      # Partisi Dirichlet (logika TIDAK diubah); folder _n<N> untuk N≠10
  data/loader.py           # DataLoader per klien & test set
  models/mnist_cnn.py      # SimpleCNN
  models/cifar_cnn.py      # CIFARCNN
  client/fl_client.py      # FLClient: fit (loss_rms), evaluate (data latih lokal)
  strategies/random_strategy.py
  strategies/performance_strategy.py   # Oort
  strategies/fairness_strategy.py      # FairFedCS
  strategies/client_ids.py # Peta ClientProxy.cid → partition_id (fix bug)
  system/device_model.py   # Heterogenitas perangkat
  metrics/evaluator.py     # Semua metrik + ANOVA dua arah + JFI
experiments/
  prepare_data.py          # Generate partisi
  validate.py              # Validasi level 1–4
  run_single.py            # 1 eksperimen; make_experiment_id, waktu simulasi
  run_batch.py             # Grid eksperimen
  analyze_results.py       # Summary, Pareto, ANOVA, JFI, metrik robust
  analysis_extra.py        # Uji tambahan (CI, Holm, ANOVA 3 arah, Kendall, Spearman)  [BELUM DI-COMMIT]
notebooks/analysis.ipynb   # Visualisasi + analisis (section 0–12)
tests/                     # 52 unit test
```

### 8.2 Lokasi data dan hasil

| Item | Lokasi |
|---|---|
| Partisi 50 klien | `data/partitions/<dataset>/alpha<α>_seed<s>_n50/` (`client_*.pt`, `partition_info.json`) |
| Partisi 10 klien (lama) | `data/partitions/<dataset>/alpha<α>_seed<s>/` |
| **Hasil final** | `results_system/<strategi>_<dataset>_a<α>_s<seed>_n50/` (`config.json`, `final_metrics.json`, `metrics_per_round.json`, `participation_log.json`, `device_profiles.json`) |
| Analisis lintas eksperimen | `results_system/analysis_n50/` |
| Figure dan CSV | `notebooks/figures/results_system_n50/` (figure 01–16, CSV notebook, CSV `extra_*`) |
| `results/` | **Tidak dipakai lagi** (54 hasil 10 klien lama tersimpan di git `68e6d60`) |

### 8.3 Alur data

```
prepare_data.py ─► data/partitions/*_n50
        │
run_batch.py --system_hetero ─► run_single.run_experiment()
        │      ├─ DeviceModel (profil perangkat)
        │      ├─ build_strategy (Random / Oort / FairFedCS)
        │      └─ fl.simulation.start_simulation (Flower + Ray)
        ▼
results_system/*_n50/*.json
        │
        ├─► analyze_results.py ─► results_system/analysis_n50/*.csv|json
        ├─► analysis_extra.py  ─► notebooks/figures/results_system_n50/extra_*.csv
        └─► notebooks/analysis.ipynb ─► figure 01–16 + CSV notebook
```

### 8.4 Catatan teknis penting

- **Bug ID klien (sudah diperbaiki):** di Flower 1.32, `ClientProxy.cid` adalah node id acak, bukan nomor partisi. Pemetaan sekarang lewat `proxy.partition_id` (`client_ids.py`). Bug ini dulu membuat Oort memakai |Bᵢ| milik klien lain pada grid 10 klien lama.
- **Callback Flower** `fit/evaluate_metrics_aggregation_fn` hanya menerima `(num_examples, metrics)` tanpa identitas klien, jadi pencatatan per klien dilakukan di `aggregate_fit` setiap strategi.
- **pingouin 0.6.1** memakai kolom `p_unc`, bukan `p-unc`; kode menangani kedua ejaan.
- **Jupyter** dijalankan dengan `./venv/bin/python3 -m nbconvert` (*shebang* `jupyter` di venv rusak).
- Notebook: saklar `RESULTS_SUBDIR = 'results_system'` dan `NUM_CLIENTS = 50` (default). Seed dan ronde terdeteksi otomatis.
- `analyze_results.py` default `--results_dir results_system --num_clients 50`, dan menolak folder yang mencampur skala klien.
- Disk laptop hampir penuh (±2–3 GB sisa). Eksperimen berat dijalankan di **komputer lab**.

---

## 9. Cara Menjalankan

```bash
source venv/bin/activate

# Partisi (sekali)
python experiments/prepare_data.py --num_clients 50 --datasets cifar10 mnist --seeds 42 123 456 789 1024

# Validasi
python experiments/validate.py --datasets cifar10 mnist --num_clients 50 --clients_per_round 5 --seeds 42 123 456 789 1024
python -m pytest tests -q            # harus 52 passed

# Eksperimen (±4 hari di komputer lab; FairFedCS ±105–126 menit/run)
python experiments/run_batch.py --num_clients 50 --clients_per_round 5 --rounds 100 \
    --seeds 42 123 456 789 1024 --system_hetero --skip_existing

# Analisis (tidak perlu flag)
python experiments/analyze_results.py
python experiments/analysis_extra.py
cd notebooks && ../venv/bin/python3 -m nbconvert --to notebook --execute --inplace analysis.ipynb --ExecutePreprocessor.timeout=1200
```

Rata-rata waktu nyata per eksperimen (menit, MNIST / CIFAR-10): Random 10,2 / 24,7 · Oort 14,5 / 19,2 · FairFedCS 104,6 / 125,8.

---

## 10. Hasil Eksperimen (Detail)

Sumber: 90 eksperimen `results_system/*_n50`, dihitung dengan `analyze_results.py` dan `analysis_extra.py` (2026-10-21). Angka berupa rata-rata ± std dari 5 seed.

### 10.1 Akurasi global (A1, %)

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 | 98,27 ± 1,19 | 98,47 ± 0,22 | 98,83 ± 0,21 |
| MNIST α = 0,5 | 99,19 ± 0,05 | 99,14 ± 0,07 | 99,16 ± 0,11 |
| MNIST α = 1,0 | 99,18 ± 0,08 | 99,22 ± 0,05 | 99,24 ± 0,05 |
| CIFAR-10 α = 0,1 | 52,32 ± 3,43 | 55,64 ± 1,63 | 54,72 ± **7,14** |
| CIFAR-10 α = 0,5 | 70,57 ± 1,05 | 70,05 ± 0,65 | 69,75 ± 1,55 |
| CIFAR-10 α = 1,0 | 73,14 ± 0,75 | 72,29 ± 0,97 | 72,61 ± 0,55 |

- ANOVA strategi: MNIST F(2,36) = 0,89; p = 0,419; η²p = 0,047 · CIFAR-10 F(2,36) = 0,20; p = 0,820; η²p = 0,011 → **tidak signifikan**.
- ANOVA α: MNIST F = 13,07; η²p = 0,421 · CIFAR-10 F = 189,6; η²p = **0,913** → sangat signifikan.
- Kruskal–Wallis A1: tidak signifikan di keenam sel (p 0,15–0,83).
- CIFAR-10 turun 16,7–20,8 poin dari α = 1,0 ke 0,1. MNIST mengalami efek plafon (selisih antarstrategi 0,05–0,56 poin).
- Sebaran CIFAR-10 α = 0,1: Oort 53,6–57,3% (paling stabil), FairFedCS 46,9–65,7% (paling bervariasi). Seed 123 terendah untuk Random (47,19) dan FairFedCS (46,85).

### 10.2 Rata-rata akurasi sepanjang ronde (A_auc, %)

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 / 0,5 / 1,0 | 95,02 / 98,49 / 98,80 | 94,06 / 98,49 / 98,78 | **95,61 / 98,61 / 98,87** |
| CIFAR-10 α = 0,1 / 0,5 / 1,0 | 41,18 / 62,65 / 65,77 | 42,09 / 61,97 / 65,17 | **43,49 / 62,97 / 66,09** |

MNIST: efek strategi signifikan (F = 6,10; p = 0,005; η²p = 0,253) dengan interaksi (p = 0,007), tetapi selisihnya kecil secara praktis. CIFAR-10: tidak signifikan (p = 0,156).

### 10.3 Kecepatan dan efisiensi waktu

**Ronde menuju target (A2):**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 / 0,5 / 1,0 | 6,4 / 1,8 / 1,0 | 7,2 / 2,0 / 1,2 | 5,8 / 2,0 / 1,2 |
| CIFAR-10 α = 0,5 | 65,8 | **74,6** | 60,0 |
| CIFAR-10 α = 1,0 | 43,0 | **54,4** | 46,2 |
| CIFAR-10 α = 0,1 | tidak tercapai (0/5) | 0/5 | 0/5 |

**Waktu simulasi menuju target (T, detik):**

| | Random | Oort | FairFedCS | Oort vs Random | Uji (Holm) |
|---|---|---|---|---|---|
| MNIST α = 0,1 | 556 ± 165 | **174 ± 74** | 647 ± 501 | 3,19× | signifikan vs R & F |
| MNIST α = 0,5 | 118 ± 78 | **44 ± 9** | 111 ± 58 | 2,71× | signifikan vs R & F |
| MNIST α = 1,0 | 41 ± 13 | **32 ± 15** | 63 ± 33 | 1,28× | **tidak signifikan** (KW p = 0,060) |
| CIFAR-10 α = 0,5 | 3.983 ± 1.430 | **2.507 ± 272** | 3.713 ± 861 | 1,59× | signifikan vs R & F |
| CIFAR-10 α = 1,0 | 2.485 ± 415 | **1.699 ± 141** | 2.818 ± 549 | 1,46× | signifikan vs R & F |

**Total waktu 100 ronde (T_total, detik):**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 / 0,5 / 1,0 | 9.165 / 7.262 / 6.842 | **4.117 / 4.019 / 3.926** | 8.238 / 7.045 / 6.670 |
| CIFAR-10 α = 0,1 / 0,5 / 1,0 | 8.902 / 6.181 / 5.988 | **3.167 / 3.635 / 3.707** | 8.600 / 6.358 / 6.237 |

- Total waktu Oort **38–64% lebih rendah**. ANOVA strategi: η²p 0,717 (MNIST), 0,614 (CIFAR-10).
- Random dan FairFedCS **tidak berbeda** dalam waktu (Holm p ≥ 0,29), sesuai teori karena keduanya tidak memakai info kecepatan.
- Durasi ronde Random dan FairFedCS lebih panjang pada α = 0,1, akibat *quantity skew* (ada klien dengan data besar).
- Kesimpulan: Oort butuh **lebih banyak ronde**, tetapi rondenya jauh lebih singkat. Percepatan **1,3–3,2× vs Random** (1,5–3,7× vs FairFedCS), sesuai klaim paper Oort (1,2–14,1×).

### 10.4 Fairness per-klien (B1)

| | Random | Oort | FairFedCS |
|---|---|---|---|
| CIFAR-10 α = 0,1 | 0,216 ± 0,023 | **0,179** ± 0,017 | 0,188 ± 0,025 |
| CIFAR-10 α = 0,5 | **0,074** ± 0,014 | 0,081 ± 0,003 | 0,092 ± 0,021 |
| CIFAR-10 α = 1,0 | **0,055** ± 0,005 | 0,075 ± 0,007 | 0,072 ± 0,006 |
| MNIST α = 0,1 | 0,015 ± 0,012 | 0,011 ± 0,003 | **0,010** ± 0,003 |
| MNIST α = 0,5 / 1,0 | 0,0034 / 0,0023 | 0,0034 / 0,0026 | 0,0037 / 0,0026 |

- Efek strategi: tidak signifikan (MNIST p = 0,559; CIFAR-10 p = 0,580).
- Efek α: η²p 0,561 (MNIST), **0,943** (CIFAR-10). B1 naik 2,4–3,9× dari α = 1,0 ke 0,1.
- Interaksi CIFAR-10 signifikan (F(4,36) = 5,56; p = 0,001) → persilangan: Random terbaik di α ≥ 0,5, terburuk di α = 0,1.
- **Uji ketahanan (B1_lastK):** interaksi hilang (p = 0,125); keunggulan Oort di α = 0,1 hilang (KW p = 0,811). Yang bertahan hanya **Random paling merata di CIFAR-10 α = 1,0** (KW p = 0,016). Jadi temuan B1 **belum kokoh**.
- B2 memberi kesimpulan sama (ρ dengan B1 ≈ 0,99).

### 10.5 Fairness partisipasi (B3) dan JFI berbobot (B4q)

**B3 (std partisipasi, ↓):**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 / 0,5 / 1,0 | **3,19 / 3,17 / 3,16** | 5,84 / 4,60 / 4,43 | 4,49 / 4,42 / 4,43 |
| CIFAR-10 α = 0,1 / 0,5 / 1,0 | **3,19 / 3,17 / 3,19** | 8,35 / 6,16 / 5,80 | 4,70 / 4,82 / 4,49 |

**B4q (JFI berbobot kualitas, ↑):**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 / 0,5 / 1,0 | **0,873 / 0,882 / 0,887** | 0,700 / 0,806 / 0,829 | 0,836 / 0,845 / 0,842 |
| CIFAR-10 α = 0,1 / 0,5 / 1,0 | **0,875 / 0,849 / 0,888** | 0,569 / 0,707 / 0,728 | 0,829 / 0,832 / 0,842 |

- B3: efek strategi η²p **0,739** (MNIST), **0,910** (CIFAR-10); interaksi signifikan (Oort memburuk saat skew berat).
- Urutan **selalu Random > FairFedCS > Oort** di semua sel, baik untuk B3 maupun B4q.
- Holm: Random lebih merata dari keduanya di semua sel. FairFedCS vs Oort berbeda di CIFAR-10, tetapi tidak di MNIST α ≥ 0,5.
- Spearman partisipasi vs kualitas klien: **FairFedCS +0,25 s/d +0,37** (satu-satunya positif); Random dan Oort ≈ 0. Jadi mekanisme reputasi FairFedCS bekerja, tetapi tidak cukup proporsional untuk mengungguli Random.
- Contoh ekstrem (MNIST α = 0,1, seed 42): satu klien Oort terpilih **34 kali** (rata-rata 10). Pada CIFAR-10 α = 0,1, maksimum per klien Oort 29–43 kali, Random 16–19, FairFedCS 19–23.

### 10.6 Trade-off akurasi–fairness (RM2)

- Spearman A1–B1: **−0,90** (CIFAR-10), **−0,76** (MNIST), p < 10⁻⁸ → akurasi tinggi disertai ketimpangan rendah, jadi **tidak ada trade-off**.
- Titik scatter mengelompok menurut α, bukan strategi. Skew berat menurunkan akurasi sekaligus menaikkan ketimpangan (*client drift*).
- Trade-off yang nyata hanya antara akurasi dan **pemerataan partisipasi** (Pareto A1 vs B3 di CIFAR-10 α = 0,1: ketiga strategi berada di frontier).

### 10.7 Konsistensi lintas dataset (RM3)

**ANOVA tiga arah (z-score; nilai rank dalam kurung):**

| Metrik | Strategi × dataset | Strategi × α × dataset | α × dataset |
|---|---|---|---|
| A1 | p = 0,505; η²p = 0,019 (0,418) | p = 0,799; η²p = 0,022 (0,391) | p = **0,049**; η²p = 0,080 (**0,038**) |
| A_auc | p = 0,129 (0,959) | p = **0,020**; η²p = 0,148 (0,128) | p = 0,333 (0,992) |
| B1 | p = 0,530; η²p = 0,018 (0,584) | p = 0,968; η²p = 0,008 (0,312) | p = 0,153 (0,593) |
| B1_lastK | p = 0,812 (0,312) | p = 0,648 (0,224) | p = 0,744 (0,441) |
| B3 | p = **0,008**; η²p = 0,127 (**0,009**) | p = 0,995 (0,812) | p = 0,944 (0,612) |
| B4q | p = 0,097 (0,050) | p = 0,801 (0,457) | p = 0,378 (0,300) |

**Urutan strategi sama di kedua dataset:** A1 0/3 α · A_auc 2/3 · B1 1/3 · B1_lastK 0/3 · **B3 3/3 · B4q 3/3**.

**Kendall τ (9 sel / rata-rata di dalam α):** A1 0,72 / 0,11 · A_auc 0,94 / 0,78 · B1 0,83 / 0,56 · B1_lastK 0,78 / 0,11 · B3 0,76 / 1,00 · B4q 0,89 / 1,00.

**Pareto A1 vs B2:**

| α | MNIST | CIFAR-10 |
|---|---|---|
| 0,1 | FairFedCS (robust: + Random) | Oort |
| 0,5 | Random | Random |
| 1,0 | FairFedCS, Random | Random (robust: + FairFedCS) |

**Jawaban RM3:**
1. **Pengaruh label skew: konsisten** (τ 9 sel tinggi). Interaksi α × dataset pada A1 marginal (p = 0,049), karena besarnya berbeda (efek plafon MNIST), bukan arahnya.
2. **Akurasi (A1):** tidak ada bukti inkonsistensi (interaksi p ≥ 0,5; η²p ≤ 0,02), tetapi urutan strategi tidak pernah sama. Itu karena efek strategi pada A1 memang tidak signifikan, sehingga urutannya noise. Yang konsisten adalah *ketiadaan efek strategi*.
3. **Fairness per-klien (B1): tidak dapat disimpulkan.** Interaksi tidak signifikan, tetapi urutan jarang sama dan efek strateginya hanya muncul di CIFAR-10.
4. **Fairness partisipasi (B3, B4q): konsisten sempurna** dalam urutan. Interaksi strategi × dataset pada B3 (p = 0,008) mencerminkan jarak yang lebih lebar di CIFAR-10, bukan urutan yang berbeda.

### 10.8 Uji asumsi

Normalitas residual dilanggar untuk A1, A_auc, dan B1 (Shapiro p < 0,03), serta sebagian B2. B3 terpenuhi (MNIST p = 0,550; CIFAR-10 p = 0,095). Levene dilanggar untuk A1 CIFAR-10 (0,007) dan A_auc. Semua kesimpulan utama **sama** dengan uji non-parametrik, kecuali B1 yang memang tidak kokoh.

### 10.9 Ringkasan jawaban

| RM | Jawaban |
|---|---|
| **RM1** | Strategi **tidak** memengaruhi akurasi. Oort tercepat secara waktu (1,3–3,2×). Random paling merata partisipasinya; urutannya Random > FairFedCS > Oort, juga pada metrik paper FairFedCS. Efek pada fairness per-klien kecil dan belum kokoh. |
| **RM2** | Label skew adalah faktor dominan (η²p hingga 0,94). Tidak ada trade-off akurasi–fairness per-klien; keduanya memburuk bersama. Trade-off hanya dengan pemerataan partisipasi. |
| **RM3** | Pola pengaruh skew dan pola partisipasi **konsisten**. Akurasi dan fairness per-klien: tidak ada bukti inkonsistensi, tetapi karena efek strateginya kecil, tidak ada pola strategi yang kuat untuk dibandingkan. |

Kesimpulan umum: tingkat label skew menentukan akurasi dan fairness per-klien jauh lebih kuat daripada strategi. Strategi hanya membedakan efisiensi waktu (Oort) dan pemerataan partisipasi (Random). FairFedCS memilih klien berkualitas lebih sering, tetapi tanpa *label noise* keunggulannya tidak terlihat.

### 10.10 Anomali yang sudah dijelaskan

| Anomali | Penjelasan | Status |
|---|---|---|
| Oort ronde terbanyak tapi tercepat | *System utility* menghindari klien lambat | Terbukti |
| FairFedCS tidak paling merata | Fairness proporsional reputasi (`c_i = ε·r_i`) | Terbukti |
| FairFedCS kalah bahkan pada B4q | Tanpa *label noise*, kualitas klien mirip | Hipotesis |
| B3 Oort sangat tinggi | Batas partisipasi 10× tidak aktif | Terbukti |
| Varians A1 FairFedCS besar (CIFAR-10 α = 0,1) | Seleksi deterministik, *path-dependent* | Hipotesis |
| Urutan A1 tidak konsisten antar dataset | Efek strategi tidak signifikan + plafon MNIST | Terbukti sebagian |
| Keunggulan B1 Oort hilang pada B1_lastK | Fluktuasi ronde terakhir | Terbukti |
| Durasi ronde lebih lama pada α = 0,1 | *Quantity skew* | Hipotesis kuat |

---

## 11. Penyimpangan dari Paper dan Batasan

| # | Hal | Paper | Implementasi | Dampak |
|---|---|---|---|---|
| 1 | Batas partisipasi Oort | Klien dikeluarkan dari eksploitasi setelah >10× | **Tidak aktif** (`max_participation=None`) | B3/B4q Oort lebih buruk |
| 2 | Pacer window Oort | W = 20 | W = 5 (`OORT_PACER_WINDOW`) | Disesuaikan 100 ronde |
| 3 | Representasi T Oort | Durasi + Δ | Persentil durasi (30, Δ = +5), mengikuti FedScale | — |
| 4 | Shapley FairFedCS | Aproksimasi GTG-Shapley | **Eksak** (32 subset) | Lebih presisi |
| 5 | Inisialisasi reputasi | aᵢ = bᵢ = 0 | **aᵢ = bᵢ = 1** (`fairness_strategy.py:111–112`) | Reputasi berubah lebih lambat (0,60 vs 0,67 setelah 1 kontribusi positif) |
| 6 | Label noise | Ada (skenario utama paper) | **Tidak ada** | Skenario unggulan FairFedCS tidak diuji |
| 7 | Waktu | Trace perangkat nyata | Simulasi log-normal | Hasil bersyarat asumsi |
| 8 | Data evaluasi Shapley | [belum dicek di PDF paper] | **Data uji terpusat yang sama dengan A1** (`run_single.make_shapley_eval_fn`) | Kebocoran data uji ke keputusan seleksi FairFedCS; tidak mengubah kesimpulan karena FairFedCS tidak unggul di A1 |

Batasan lain:
- B1/B2 diukur di **data latih lokal** dan snapshot ronde terakhir → mengukur kecocokan, bukan generalisasi; cenderung optimis.
- Split latih/uji = split standar dataset (MNIST 60.000/10.000, CIFAR-10 50.000/10.000). Seluruh data latih dipartisi ke klien, **tanpa data validasi**, dan data uji tetap terpusat di server.
- Partisi Dirichlet juga menimbulkan *quantity skew*.
- n = 5 per sel; asumsi ANOVA sebagian dilanggar.
- Koreksi Holm hanya di dalam sel.
- Data sebenarnya berpasangan per seed, tetapi dianalisis independen (uji sedikit konservatif).
- Hanya satu konfigurasi skala (N = 50, m = 5).
- Konsistensi hanya diuji pada dua dataset.

---

## 12. Riwayat Keputusan Penting

| Tanggal | Keputusan |
|---|---|
| 2026-09-22 | Strategi dirombak sesuai paper; Oort awalnya tanpa *system utility*; FairFedCS dengan Shapley eksak |
| 2026-09-28 | Grid 10 klien (54 run) selesai. Bug analisis diperbaiki (Pareto per dataset × α, kolom pingouin) |
| 2026-09-29 | Anomali diidentifikasi (Oort tidak tercepat, Random paling adil). Opsi A: metrik robust (A_auc, lastK) |
| 2026-10-03 | Opsi C: simulasi heterogenitas perangkat + Oort *system utility* + pacer. **Bug ID klien Flower** diperbaiki |
| 2026-10-05 | Dukungan skala N≠10 (folder `_n<N>`). Opsi B: up-scaling ke 50 klien, 100 ronde, 5 seed |
| 2026-10-08 | 90 eksperimen N = 50 selesai di lab. Grid final = `results_system/`; `results/` tidak dipakai |
| 2026-10-12 | Tambah metrik B4 (JFI, metrik paper FairFedCS) |
| 2026-10-13 | Review metrik final: A2 deskriptif saja, B4 tanpa bobot redundan dengan B3, B2 hanya konfirmasi |
| 2026-10-15 | Bab 2 ditulis dengan bukti kode dan referensi per rumus |
| 2026-10-21 | **RM3 diganti** menjadi uji konsistensi lintas dataset. `analysis_extra.py` dibuat. `docs/ANALISIS_HASIL.md` ditulis |
| 2026-10-21 | `config.json` run `fairness_cifar10_a0.1_s1024_n50` sempat terhapus lalu dipulihkan peneliti |
| 2026-10-23 | Bab 2 direvisi sesuai RM3 baru; `docs/power_point.md` dibuat |

---

## 13. Status Pekerjaan dan To-Do

### Selesai

- [x] Implementasi tiga strategi sesuai paper, dengan 52 unit test lulus
- [x] 90 eksperimen final (`results_system/`, lengkap 18 sel × 5 seed)
- [x] Analisis lengkap (`docs/ANALISIS_HASIL.md`)
- [x] Bab 2 dengan bukti kode dan referensi, sudah sesuai RM3 baru
- [x] Panduan slide (`docs/power_point.md`)
- [x] Bab II versi naskah formal (`bab/BAB_II_Metode_Penelitian.md`, 2026-10-27): tanpa kotak bukti, struktur 2.1–2.4 mengikuti alur sistem (data, eksperimen, metrik, analisis); revisi 2026-11-01: 9 persamaan (hanya yang spesifik penelitian), 4 tabel, 2 gambar; tabel software, CNN, dan validasi dipindah ke `bab/LAMPIRAN_Bab_II.md`. Batasan dipindah ke Bab I (`bab/BAB_I_Batasan_Penelitian.md`, pengganti bagian VI `skripsi.md`), termasuk kebocoran Shapley dan B1 di data latih

- [x] Naskah terbaru di `bab/` (2026-11-16 s.d. 2026-12-01): Bab 1 dan Bab 2 revisi, Bab 3 (hasil dan pembahasan, disusun bertahap dari partisi → data mentah → deskriptif → uji statistik), Bab 4 (kesimpulan dan saran), referensi 39 entri, dan daftar pertanyaan sidang
- [x] Commit hasil 90 eksperimen, analisis, dokumen, dan naskah (2026-12-01)

### Belum

- [ ] Ganti **RM3 dan Tujuan 3 di `skripsi.md`** (baris ±103 dan ±119)
- [ ] Perbarui dokumen yang masih memakai RM3 lama: `docs/penjelasan_figure_n50.md` (bagian 16) dan `current.md` (bagian "Metrik final…" B dan C)
- [ ] Bab II (`bab/BAB_II_Metode_Penelitian.md`): isi semua [ISI: ...] (lokasi, waktu, komputer lab, rujukan metodologi, nomor subbab landasan teori, dasar target akurasi, nomor lampiran) dan cek semua [PERLU VERIFIKASI]
- [ ] Perbarui diagram draw.io Gambar 2.1 (daftar koreksi ada di catatan revisi Bab II); ganti label sumbu Gambar 2.2 ke bahasa Indonesia
- [ ] Susun lampiran pemetaan rumus → kode dari kotak Bukti di `Bab 2 - Draft Hasil - Fayzul Haq.md`
- [ ] Putuskan sikap terhadap inisialisasi reputasi FairFedCS: cukup jadi batasan, atau perbaiki dan jalankan ulang 30 run FairFedCS
- [ ] Sisipkan gambar ke Bab 2–3 (penanda `[GAMBAR x.y]`) dan isi sisa penanda `[ISI]`, termasuk dasar target akurasi
- [ ] Verifikasi entri Kendall (1938) di `bab/referensi.md` (status B)
- [ ] Rapikan atau hapus berkas Bab lama (`bab/BAB_I_Pendahuluan.md`, `bab/BAB_II_Metode_Penelitian.md`, `bab/Bab_II_Metode Peneltian.md`)
- [ ] (Opsional) Ganti Fig. 12 dengan *dot plot* ± CI; tambah uji Mann–Whitney/Holm dan ANOVA tiga arah ke notebook
- [ ] (Opsional, perlu re-run) aktifkan batas partisipasi Oort; skenario *label noise*; ukur akurasi per-klien di data uji lokal
