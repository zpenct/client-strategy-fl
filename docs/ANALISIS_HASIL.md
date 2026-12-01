# Analisis Hasil Eksperimen — Seleksi Klien pada FedAvg di Bawah Label Skew

**Grid final:** 90 eksperimen di `results_system/` (N = 50 klien, m = 5 per ronde, 100 ronde, heterogenitas perangkat tersimulasi).
**Sumber angka:** semua angka di dokumen ini berasal dari file hasil eksperimen dan dihitung ulang dengan `experiments/analysis_extra.py` (dijalankan 2026-10-21). Keluarannya tersimpan sebagai CSV berawalan `extra_` di `notebooks/figures/results_system_n50/`. Angka lain diambil dari `results_system/analysis_n50/` dan CSV notebook; sumbernya disebutkan di setiap bagian.
**Rumusan masalah** yang dipakai adalah versi final, termasuk RM3 baru tentang konsistensi lintas dataset.

---

## 1. Ringkasan Eksperimen dan Temuan Utama

### 1.1 Setting (terverifikasi dari 90 `config.json`)

| Komponen | Nilai |
|---|---|
| Strategi | Random, Oort (*performance-based*), FairFedCS (*fairness-aware*) |
| Klien / per ronde / ronde | 50 / 5 (10%) / 100 |
| Pelatihan lokal | 3 epoch, SGD momentum 0,9, lr 0,01, batch 32 |
| Dataset | MNIST, CIFAR-10 |
| Label skew (α Dirichlet) | 0,1 (berat) · 0,5 (sedang) · 1,0 (ringan) |
| Replikasi | 5 seed (42, 123, 456, 789, 1024), tepat 5 per sel |
| Total | 3 × 3 × 2 × 5 = 90 eksperimen (18 sel × 5 seed) |

**Catatan kelengkapan data.** `config.json` pada `results_system/fairness_cifar10_a0.1_s1024_n50/` sempat terhapus pada 2026-10-21 lalu ditambahkan kembali oleh peneliti. Isinya konsisten dengan `final_metrics.json` run tersebut. File hasil lain dari run itu tidak berubah (dibuat 2026-10-07), dan kode analisis membaca `final_metrics.json`, bukan `config.json`.

### 1.2 Temuan utama

1. **Strategi tidak memengaruhi akurasi akhir secara signifikan.** Di MNIST, F(2, 36) = 0,89; p = 0,419; η²p = 0,047. Di CIFAR-10, F(2, 36) = 0,20; p = 0,820; η²p = 0,011. Kruskal–Wallis juga tidak signifikan di keenam kombinasi dataset × α.
2. **Tingkat label skew adalah faktor paling dominan.** α menjelaskan 91% variasi akurasi CIFAR-10 (η²p = 0,913) dan 94% variasi fairness per-klien (B1, η²p = 0,943). Dari α = 1,0 ke 0,1, akurasi CIFAR-10 turun sekitar 17–21 poin.
3. **Oort paling efisien secara waktu.** Waktu simulasi menuju target 1,3–3,2 kali lebih cepat dibanding Random (1,5–3,7 kali dibanding FairFedCS), dan signifikan setelah koreksi Holm pada 4 dari 5 sel yang dapat diuji. Total waktu 100 ronde Oort 38–64% lebih singkat. Ini **bersyarat pada asumsi heterogenitas perangkat**.
4. **Strategi sangat memengaruhi pemerataan partisipasi**, dengan urutan yang identik di semua kondisi: Random paling merata, lalu FairFedCS, lalu Oort (B3, η²p = 0,74 MNIST; 0,91 CIFAR-10). Urutan ini tetap sama dengan metrik versi paper FairFedCS (B4q).
5. **Fairness per-klien (B1) dipengaruhi strategi hanya secara kondisional dan belum kokoh.** Di CIFAR-10 terdapat interaksi strategi × α (p = 0,0014), tetapi interaksi itu tidak signifikan lagi bila B1 dirata-rata lima ronde terakhir (p = 0,125).
6. **Tidak ada trade-off antara akurasi dan fairness per-klien.** Keduanya bergerak bersama: korelasi Spearman A1–B1 −0,90 di CIFAR-10 dan −0,76 di MNIST. Trade-off yang nyata hanya muncul antara akurasi dan pemerataan partisipasi.
7. **RM3: pola akurasi dan fairness per-klien tidak menunjukkan inkonsistensi yang signifikan antar dataset**, tetapi urutan strategi di MNIST dan CIFAR-10 hanya sesekali sama. Hal ini lebih mencerminkan selisih antarstrategi yang kecil (noise) daripada pola yang benar-benar berbeda. Sebaliknya, pola **fairness partisipasi konsisten sempurna** di kedua dataset.

---

## 2. Glosarium

Definisi dan rumus diambil dari Bab 2 (`Bab 2 - Draft Hasil - Fayzul Haq.md`). Letak kodenya disebutkan untuk setiap metrik.

### 2.1 Istilah Federated Learning

| Istilah | Penjelasan |
|---|---|
| **Federated Learning (FL)** | Cara melatih model bersama di banyak perangkat (klien) tanpa mengirim data mentah ke server; yang dikirim hanya parameter model. |
| **FedAvg** | Algoritma FL standar (McMahan dkk., 2017). Server menggabungkan model lokal dengan rata-rata berbobot jumlah data. Kode: `flwr.server.strategy.aggregate.aggregate`. |
| **Ronde** | Satu siklus: pilih klien → kirim model → latih lokal → gabungkan. Eksperimen ini 100 ronde. |
| **Client selection** | Cara server memilih klien yang ikut di setiap ronde (di sini 5 dari 50). |
| **Non-IID** | Kondisi ketika data antarklien tidak berdistribusi sama. |
| **Label skew** | Jenis Non-IID: proporsi kelas setiap klien berbeda dari distribusi global. Misalnya satu klien hampir hanya berisi angka 4. |
| **α Dirichlet** | Parameter pengatur tingkat label skew. Semakin kecil α, semakin timpang distribusi labelnya. Kode: `src/data/partitioner.py:224`. |
| **Quantity skew** | Ketimpangan jumlah data antarklien. Partisi Dirichlet juga menghasilkan ini, terutama pada α kecil. |
| **Random** | Memilih 5 klien secara acak seragam. Baseline FedAvg. Kode: `src/strategies/random_strategy.py`. |
| **Oort** | Memilih klien dengan utilitas tinggi: *loss* besar (data belum dikuasai model) dan perangkat cepat. Klien lambat diberi penalti (Lai dkk., 2021). Kode: `src/strategies/performance_strategy.py`. |
| **FairFedCS** | Memilih klien berdasarkan reputasi (dari Shapley Value) ditambah "utang keadilan" (*virtual queue*). Keadilannya **sebanding dengan reputasi**, bukan merata mutlak (Shi dkk., 2023). Kode: `src/strategies/fairness_strategy.py`. |

### 2.2 Metrik

| Kode | Arti | Rumus singkat | Arah baik | Letak kode |
|---|---|---|---|---|
| **A1** | Akurasi global model akhir pada data uji | % prediksi benar setelah ronde 100 | ↑ | `src/metrics/evaluator.py`, `compute_global_accuracy` |
| **A_auc** | Rata-rata akurasi sepanjang 100 ronde (kecepatan konvergensi per ronde) | (1/T)·ΣAcc(w_t) | ↑ | `experiments/analyze_results.py`, `compute_robust_metrics` |
| **A2** | Ronde pertama akurasi ≥ target (MNIST 85%, CIFAR-10 70%) | — | ↓ | `src/metrics/evaluator.py`, `compute_rounds_to_target` |
| **T** | Waktu simulasi kumulatif sampai target | Σ durasi ronde sampai A2 | ↓ | `experiments/run_single.py`, `compute_simulated_time_metrics` |
| **T_total** | Total waktu simulasi 100 ronde | Σ durasi ronde | ↓ | idem |
| **B1** | Simpangan baku akurasi model global di data **latih lokal** ke-50 klien, ronde terakhir | √((1/N)Σ(aᵢ − ā)²) | ↓ | `src/metrics/evaluator.py`, `compute_accuracy_variance` (namanya *variance*, isinya simpangan baku) |
| **B2** | Koefisien Gini akurasi antarklien | Pers. 2.17 Bab 2 | ↓ | `src/metrics/evaluator.py`, `compute_gini_coefficient` |
| **B1_lastK** | B1 dirata-rata lima ronde terakhir (uji ketahanan) | — | ↓ | `experiments/analyze_results.py`, `compute_robust_metrics` |
| **B3** | Simpangan baku jumlah kali tiap klien terpilih | √((1/N)Σ(yᵢ − ȳ)²), ȳ = 10 | ↓ | `src/metrics/evaluator.py`, `compute_participation_fairness` |
| **B4q** | *Jain's Fairness Index* berbobot kualitas (metrik paper FairFedCS) | (Σyᵢ/zᵢ)² / (N·Σ(yᵢ/zᵢ)²), zᵢ = jumlah kelas klien | ↑ | `src/metrics/evaluator.py`, `compute_jain_fairness_index` |

Dalam dokumen ini, **fairness per-klien** berarti B1 (didukung B2 dan B1_lastK), sedangkan **fairness partisipasi** berarti B3 dan B4q.

### 2.3 Istilah statistik

| Istilah | Penjelasan |
|---|---|
| **ANOVA dua arah** | Menguji pengaruh dua faktor (strategi dan α) sekaligus, termasuk interaksinya, terhadap satu metrik. Dijalankan terpisah untuk setiap dataset. |
| **ANOVA tiga arah** | Sama, dengan tambahan faktor dataset. Dipakai untuk RM3. |
| **Efek utama** | Pengaruh satu faktor secara rata-rata, misalnya "apakah strategi berpengaruh secara umum". |
| **Interaksi** | Apakah pengaruh satu faktor **bergantung** faktor lain. Contoh: strategi × α signifikan berarti strategi terbaik berbeda di setiap α. |
| **F(df1, df2)** | Rasio variasi antar kelompok terhadap variasi dalam kelompok (noise). F ≈ 1 berarti perbedaannya seukuran noise. df = derajat bebas. |
| **p-value** | Peluang mendapat perbedaan sebesar ini bila sebenarnya tidak ada efek. p < 0,05 disebut signifikan. |
| **η²p** | *Partial eta squared*, ukuran besar efek: 0,01 kecil, 0,06 sedang, ≥ 0,14 besar (Cohen, 1988). |
| **95% CI** | Rentang yang memuat rata-rata sebenarnya dengan tingkat kepercayaan 95%. Dengan n = 5, CI dihitung dengan distribusi t (df = 4, t = 2,776) dan relatif lebar. |
| **z-score** | Nilai yang dikurangi rata-rata lalu dibagi simpangan baku. Dipakai agar MNIST (±99%) dan CIFAR-10 (±52–73%) berada pada skala yang sama. |
| **Shapiro–Wilk / Levene** | Uji asumsi ANOVA: normalitas residual dan kesamaan varians antar kelompok. p < 0,05 berarti asumsi dilanggar. |
| **Kruskal–Wallis (H)** | Versi non-parametrik dari ANOVA satu arah, berbasis peringkat, sehingga tidak memerlukan asumsi normalitas. |
| **Mann–Whitney U** | Uji non-parametrik untuk dua kelompok. Dengan n = 5, p terkecil yang mungkin adalah 0,0079. |
| **Koreksi Holm** | Penyesuaian p-value saat melakukan beberapa uji sekaligus (di sini 3 pasangan strategi), agar tidak mudah muncul "signifikan" palsu. |
| **Kendall τ** | Korelasi peringkat: seberapa mirip urutan dua daftar. τ = 1 berarti urutannya identik. |
| **Pareto frontier** | Kumpulan strategi yang tidak kalah sekaligus di kedua kriteria (akurasi dan fairness) dari strategi lain. |

---

## 3. Analisis per Kelompok Figure

Semua figure ada di `notebooks/figures/results_system_n50/`.

### Kelompok A — Validasi label skew (Fig. 01, 02) · konteks semua RM

**Yang ditampilkan.** Fig. 01 menunjukkan histogram jumlah sampel per kelas untuk 10 dari 50 klien MNIST (seed 42) pada tiga nilai α. Fig. 02 berupa heatmap proporsi kelas (kolom 0–9) untuk ke-50 klien (baris).

**Yang terbaca.** Pada α = 0,1, sebagian besar klien didominasi satu atau dua kelas. Proporsi kelas dominan rata-rata 64,9% (MNIST) dan 65,3% (CIFAR-10), dan setiap klien rata-rata tidak memiliki 3,6–3,8 kelas. Pada α = 1,0, proporsi kelas dominan turun menjadi 28–29%, dan hampir semua klien memiliki seluruh kelas. Klien terkecil pada CIFAR-10 α = 0,1 hanya memiliki 2 sampel. (Sumber: notebook cell 1C.)

**Interpretasi.** Manipulasi label skew berjalan sesuai rancangan (Hsu dkk., 2019). Partisi Dirichlet juga menimbulkan *quantity skew*, sehingga efek "label skew" dalam penelitian ini adalah efek gabungan keduanya.

**Kalimat kunci.** *"Semakin kecil α, data tiap klien semakin terpusat pada sedikit kelas; pada α = 0,1, klien rata-rata hanya memiliki 6 dari 10 kelas."*

### Kelompok B — Akurasi global (Fig. 03, 04, 06) · RM1, RM2

**Yang ditampilkan.** Fig. 03: heatmap rata-rata A1 per strategi × α. Fig. 04: boxplot A1 dari 5 seed. Fig. 06: kurva akurasi per ronde (MNIST, seed 42).

**Yang terbaca (rata-rata ± simpangan baku [95% CI]).**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| CIFAR-10 α = 0,1 | 52,32 ± 3,43 [48,06; 56,59] | 55,64 ± 1,63 [53,61; 57,66] | 54,72 ± 7,14 [45,86; 63,59] |
| CIFAR-10 α = 0,5 | 70,57 ± 1,05 | 70,05 ± 0,65 | 69,75 ± 1,55 |
| CIFAR-10 α = 1,0 | 73,14 ± 0,75 | 72,29 ± 0,97 | 72,61 ± 0,55 |
| MNIST α = 0,1 | 98,27 ± 1,19 | 98,47 ± 0,22 | 98,83 ± 0,21 |
| MNIST α = 0,5 | 99,19 ± 0,05 | 99,14 ± 0,07 | 99,16 ± 0,11 |
| MNIST α = 1,0 | 99,18 ± 0,08 | 99,22 ± 0,05 | 99,24 ± 0,05 |

**Interpretasi.**
- Dalam satu baris, CI ketiga strategi saling tumpang tindih, sehingga perbedaan antarstrategi tidak dapat dibedakan dari variasi antar-seed.
- Penurunan akurasi saat α mengecil jauh lebih besar daripada perbedaan antarstrategi. Ini sesuai mekanisme *client drift*: model lokal yang dilatih pada data sangat berbeda menarik model global ke arah yang berlainan (Wang dkk., 2020).
- MNIST mengalami **efek plafon** (98–99%), sehingga hampir tidak ada ruang untuk membedakan strategi.
- Pada CIFAR-10 α = 0,1, sebaran FairFedCS paling lebar (46,9–65,7%), sedangkan Oort paling stabil (simpangan baku 1,63).

**Kalimat kunci.** *"Akurasi akhir ketiga strategi tidak berbeda bermakna; yang menentukan akurasi adalah tingkat label skew."*

### Kelompok C — Kecepatan dan efisiensi waktu (Fig. 05, 14, 13) · RM1

**Yang ditampilkan.** Fig. 05: rata-rata ronde menuju target (A2). Fig. 14: rata-rata durasi ronde simulasi. Fig. 13: kurva akurasi terhadap waktu simulasi kumulatif.

**Yang terbaca.**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| A2 CIFAR-10 α = 0,5 (ronde) | 65,8 ± 9,3 | **74,6 ± 12,0** | 60,0 ± 7,1 |
| A2 CIFAR-10 α = 1,0 (ronde) | 43,0 ± 3,1 | **54,4 ± 3,4** | 46,2 ± 2,5 |
| T MNIST α = 0,1 (detik) | 556 ± 165 | **174 ± 74** | 647 ± 501 |
| T MNIST α = 0,5 | 118 ± 78 | **44 ± 9** | 111 ± 58 |
| T MNIST α = 1,0 | 41 ± 13 | **32 ± 15** | 63 ± 33 |
| T CIFAR-10 α = 0,5 | 3.983 ± 1.430 | **2.507 ± 272** | 3.713 ± 861 |
| T CIFAR-10 α = 1,0 | 2.485 ± 415 | **1.699 ± 141** | 2.818 ± 549 |
| T_total CIFAR-10 α = 0,1 | 8.902 ± 2.745 | **3.167 ± 295** | 8.600 ± 2.243 |

Pada CIFAR-10 α = 0,1, tidak ada strategi yang mencapai target 70% (A2 dan T tidak terdefinisi untuk ketiganya).

**Interpretasi.** Diukur dalam **ronde**, Oort justru paling lambat di CIFAR-10. Diukur dalam **waktu**, Oort paling cepat. Penjelasannya ada pada *system utility* Oort (Bab 2, Pers. 2.6): klien yang lebih lambat dari durasi target diberi penalti, sehingga setiap ronde Oort jauh lebih singkat. Konsekuensinya, Oort kadang melewatkan klien lambat yang datanya informatif, sehingga butuh lebih banyak ronde. Paper Oort menyebut hal ini sebagai trade-off efisiensi statistik dan efisiensi sistem.

**Kalimat kunci.** *"Oort butuh lebih banyak ronde, tetapi setiap rondenya jauh lebih singkat, sehingga mencapai target hingga 3,2 kali lebih cepat secara waktu."*

### Kelompok D — Fairness per-klien (Fig. 07) · RM1, RM2

**Yang ditampilkan.** B1 dan B2 terhadap α untuk setiap strategi, kedua dataset.

**Yang terbaca (B1).**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| CIFAR-10 α = 0,1 | 0,216 ± 0,023 | **0,179** ± 0,017 | 0,188 ± 0,025 |
| CIFAR-10 α = 0,5 | **0,074** ± 0,014 | 0,081 ± 0,003 | 0,092 ± 0,021 |
| CIFAR-10 α = 1,0 | **0,055** ± 0,005 | 0,075 ± 0,007 | 0,072 ± 0,006 |
| MNIST α = 0,1 | 0,015 ± 0,012 | 0,011 ± 0,003 | **0,010** ± 0,003 |
| MNIST α = 0,5 / 1,0 | ±0,002–0,004 untuk ketiganya (selisih < 0,0005) | | |

**Interpretasi.** B1 meningkat tajam saat α mengecil di kedua dataset. Di CIFAR-10 terjadi persilangan: Random paling merata pada α ≥ 0,5 tetapi paling timpang pada α = 0,1. Salah satu kemungkinan penjelasan adalah Oort memprioritaskan klien dengan *loss* tinggi, sehingga pada skew berat klien minoritas lebih sering terwakili. Namun temuan ini **tidak kokoh** (lihat 4.5).

**Kalimat kunci.** *"Ketimpangan akurasi antarklien terutama ditentukan tingkat skew; perbedaan antarstrategi kecil dan belum konsisten."*

### Kelompok E — Fairness partisipasi (Fig. 08, 09, 16) · RM1 (pembanding)

**Yang ditampilkan.** Fig. 08: B3 terhadap α. Fig. 09: jumlah kali setiap klien terpilih (MNIST α = 0,1, seed 42). Fig. 16: B4q, JFI berbobot kualitas.

**Yang terbaca.** B3 Random konstan di sekitar 3,16–3,19 di semua kondisi, mendekati nilai teoretis seleksi acak (simpangan baku Binomial(100; 0,1) = 3,0). FairFedCS berada di 4,42–4,82, sedangkan Oort 4,43–8,35 dan paling buruk pada α = 0,1 (CIFAR-10: 8,35). B4q menunjukkan urutan yang sama: Random 0,849–0,888, FairFedCS 0,829–0,845, Oort 0,569–0,829. Pada Fig. 09, satu klien Oort terpilih 34 kali, sedangkan rata-ratanya 10.

**Interpretasi.**
- Random paling merata karena tidak memiliki preferensi apa pun.
- FairFedCS lebih timpang karena memang tidak mengejar pemerataan mutlak: antreannya tumbuh sebanding reputasi (Bab 2, Pers. 2.9).
- Oort paling timpang karena mengeksploitasi klien berutilitas tinggi, dan batas partisipasi 10× dari paper Oort tidak diaktifkan.

**Kalimat kunci.** *"Dalam pemerataan partisipasi, urutannya selalu Random > FairFedCS > Oort, bahkan bila diukur dengan metrik paper FairFedCS."*

### Kelompok F — Trade-off akurasi dan fairness (Fig. 10, 11) · RM2

**Yang ditampilkan.** Scatter per eksperimen: A1 terhadap B1 (Fig. 10) dan A1 terhadap B3 (Fig. 11). Warna menunjukkan strategi, bentuk menunjukkan α.

**Yang terbaca.** Pada Fig. 10, titik-titik mengelompok berdasarkan **α**, bukan strategi, dan membentuk pola menurun: semakin tinggi A1, semakin rendah B1. Korelasi Spearman A1–B1 = −0,90 (CIFAR-10) dan −0,76 (MNIST), keduanya p < 10⁻⁸. Pada Fig. 11, titik-titik berlapis secara vertikal berdasarkan **strategi**: Random di bawah, Oort di atas.

**Interpretasi.** Akurasi dan fairness per-klien tidak saling dikorbankan; keduanya memburuk bersama saat skew berat. Ketimpangan akurasi antarklien merupakan gejala model global yang buruk, bukan akibat strategi yang mengejar akurasi. Trade-off yang sebenarnya hanya terlihat antara akurasi dan pemerataan partisipasi.

**Kalimat kunci.** *"Tidak ada trade-off akurasi–fairness per-klien; keduanya digerakkan oleh tingkat skew."*

### Kelompok G — Konsistensi lintas dataset (Fig. 12, 15 + uji tambahan) · RM3

**Yang ditampilkan.** Fig. 12: perbandingan rata-rata A1 per strategi antara MNIST dan CIFAR-10 per α. Fig. 15: Pareto frontier (A1 terhadap B1 dan A1 terhadap B3). Uji tambahan dibahas di 4.6.

**Yang terbaca.** Pada Fig. 12, batang dalam satu dataset hampir sama tinggi. Fig. 12 kurang informatif karena sumbu-y dimulai dari 0, sehingga selisih kurang dari 3 poin tidak terlihat. Strategi Pareto-optimal (A1 terhadap B2) berbeda antar dataset pada α = 0,1 (CIFAR-10: Oort; MNIST: FairFedCS) dan sama pada α = 0,5 (Random di keduanya).

**Kalimat kunci.** Lihat jawaban RM3 di Bagian 5.

---

## 4. Analisis Statistik

### 4.1 Deskriptif dan 95% CI

Tabel lengkap untuk semua metrik dan sel ada di `extra_descriptive_ci.csv`. Dengan n = 5, CI relatif lebar. Contohnya, A1 FairFedCS di CIFAR-10 α = 0,1 memiliki CI [45,86; 63,59], selebar hampir 18 poin. Karena itu, perbedaan rata-rata di bawah sekitar 2 poin pada CIFAR-10 umumnya berada dalam ketidakpastian.

### 4.2 ANOVA dua arah per dataset (RM1, RM2)

Derajat bebas sesuai rancangan, yaitu F(2, 36) dan F(4, 36), yang menandakan tidak ada data hilang. Sumber: `extra_anova_two_way.csv`.

| Dataset | Metrik | Strategi | α | Strategi × α |
|---|---|---|---|---|
| MNIST | A1 | F = 0,89; p = 0,419; η²p = 0,047 | F = 13,07; **p < 0,001**; η²p = 0,421 | F = 0,75; p = 0,564 |
| MNIST | A_auc | F = 6,10; **p = 0,005**; η²p = 0,253 | F = 335,4; **p < 0,001**; η²p = 0,949 | F = 4,21; **p = 0,007**; η²p = 0,319 |
| MNIST | B1 | F = 0,59; p = 0,559; η²p = 0,032 | F = 23,03; **p < 0,001**; η²p = 0,561 | F = 0,83; p = 0,512 |
| MNIST | B1_lastK | F = 0,21; p = 0,808 | F = 114,9; **p < 0,001**; η²p = 0,865 | F = 0,16; p = 0,957 |
| MNIST | B3 | F = 50,87; **p < 0,001**; η²p = 0,739 | F = 4,56; **p = 0,017**; η²p = 0,202 | F = 3,68; **p = 0,013**; η²p = 0,290 |
| MNIST | B4q | F = 41,25; **p < 0,001**; η²p = 0,696 | F = 11,04; **p < 0,001**; η²p = 0,380 | F = 7,02; **p < 0,001**; η²p = 0,438 |
| MNIST | T_total | F = 45,53; **p < 0,001**; η²p = 0,717 | F = 5,59; **p = 0,008** | F = 1,23; p = 0,316 |
| CIFAR-10 | A1 | F = 0,20; p = 0,820; η²p = 0,011 | F = 189,6; **p < 0,001**; η²p = 0,913 | F = 0,94; p = 0,453 |
| CIFAR-10 | A_auc | F = 1,96; p = 0,156; η²p = 0,098 | F = 864,1; **p < 0,001**; η²p = 0,980 | F = 0,65; p = 0,632 |
| CIFAR-10 | B1 | F = 0,55; p = 0,580; η²p = 0,030 | F = 298,0; **p < 0,001**; η²p = 0,943 | F = 5,56; **p = 0,001**; η²p = 0,382 |
| CIFAR-10 | B1_lastK | F = 1,65; p = 0,207; η²p = 0,084 | F = 574,6; **p < 0,001**; η²p = 0,970 | F = 1,94; p = 0,125; η²p = 0,177 |
| CIFAR-10 | B3 | F = 182,4; **p < 0,001**; η²p = 0,910 | F = 12,92; **p < 0,001**; η²p = 0,418 | F = 11,59; **p < 0,001**; η²p = 0,563 |
| CIFAR-10 | B4q | F = 85,91; **p < 0,001**; η²p = 0,827 | F = 7,05; **p = 0,003**; η²p = 0,282 | F = 6,13; **p < 0,001**; η²p = 0,405 |
| CIFAR-10 | T_total | F = 28,65; **p < 0,001**; η²p = 0,614 | F = 5,42; **p = 0,009** | F = 2,44; p = 0,064 |

B2 memberi kesimpulan yang sama dengan B1: MNIST strategi p = 0,530; CIFAR-10 strategi p = 0,437, interaksi p = 0,019.

**Makna.**
- Pada A1, B1, dan B2, efek strategi kecil (η²p ≤ 0,05) dan tidak signifikan, sedangkan efek α besar.
- Pada B3, B4q, dan T_total, efek strategi sangat besar (η²p 0,61–0,91).
- A_auc MNIST adalah pengecualian: efek strategi signifikan (p = 0,005) dengan interaksi (p = 0,007). Selisih praktisnya kecil, misalnya pada α = 0,1, FairFedCS 95,61% vs Oort 94,06%.
- Interaksi yang signifikan pada B1 CIFAR-10, B3, dan B4q berarti efek strategi berbeda menurut α, sehingga dianalisis per α pada 4.4.

### 4.3 Uji asumsi

Sumber: `extra_anova_two_way.csv`, kolom `shapiro_resid_p` dan `levene_cells_p`.

| Metrik | Normalitas residual (Shapiro, MNIST / CIFAR-10) | Homogenitas varians (Levene, MNIST / CIFAR-10) |
|---|---|---|
| A1 | p < 0,001 / < 0,001 → **dilanggar** | 0,180 / 0,007 |
| A_auc | < 0,001 / < 0,001 → **dilanggar** | 0,006 / 0,021 |
| B1 | < 0,001 / 0,028 → **dilanggar** | 0,098 / 0,242 |
| B1_lastK | < 0,001 / 0,409 | 0,058 / 0,020 |
| B3 | 0,550 / 0,095 → terpenuhi | 0,438 / 0,457 → terpenuhi |
| B4q | 0,131 / 0,036 | 0,606 / 0,620 |
| T_total | 0,441 / 0,005 | 0,607 / 0,196 |

Normalitas dilanggar untuk sebagian besar metrik akurasi dan fairness per-klien. Karena itu, kesimpulan ANOVA dikonfirmasi dengan uji non-parametrik pada 4.4. **Hasilnya: kesimpulan utamanya sama.** A1 tidak signifikan di semua sel, B3 signifikan di semua sel. Perbedaannya hanya pada B1 (lihat 4.5).

### 4.4 Uji per sel: Kruskal–Wallis dan Mann–Whitney dengan koreksi Holm

Sumber: `extra_kruskal_mannwhitney_holm.csv` dan `extra_time_to_target_mannwhitney_holm.csv`. Nilai p ditulis sebagai p Kruskal–Wallis; pasangan yang signifikan setelah koreksi Holm (p_Holm < 0,05) dicantumkan.

| Dataset, α | A1 | B1 | B3 | T (waktu ke target) |
|---|---|---|---|---|
| MNIST 0,1 | p = 0,150 — | p = 0,677 — | p = 0,003: semua pasangan berbeda | p = 0,009: Oort < Random, Oort < FairFedCS |
| MNIST 0,5 | p = 0,652 — | p = 0,811 — | p = 0,011: Random < Oort, Random < FairFedCS | p = 0,013: Oort < Random, Oort < FairFedCS |
| MNIST 1,0 | p = 0,482 — | p = 0,174 — | p = 0,012: Random < Oort, Random < FairFedCS | p = 0,060 — (tidak signifikan) |
| CIFAR-10 0,1 | p = 0,330 — | p = 0,048; Oort < Random (p_Holm = 0,048) | p = 0,002: semua pasangan berbeda | tidak dapat diuji (target tidak tercapai) |
| CIFAR-10 0,5 | p = 0,832 — | p = 0,326 — | p = 0,002: semua pasangan berbeda | p = 0,019: Oort < Random, Oort < FairFedCS |
| CIFAR-10 1,0 | p = 0,265 — | p = 0,009: Random < Oort, Random < FairFedCS | p = 0,003: semua pasangan berbeda | p = 0,009: Oort < Random, Oort < FairFedCS |

Keterangan: "—" berarti Kruskal–Wallis tidak signifikan, sehingga uji pasangan tidak ditafsirkan. Pada B3, "semua pasangan berbeda" berarti Random < FairFedCS < Oort.

**Makna.**
- **Akurasi:** tidak ada kondisi dengan perbedaan antarstrategi yang signifikan.
- **Waktu:** Oort lebih cepat daripada kedua strategi lain di 4 dari 5 sel yang dapat diuji. Random dan FairFedCS tidak berbeda di sel mana pun (p_Holm ≥ 0,29).
- **Partisipasi:** Random paling merata di semua sel. FairFedCS dan Oort berbeda signifikan di CIFAR-10, tetapi tidak di MNIST α ≥ 0,5.
- **B1:** perbedaan signifikan hanya di CIFAR-10, yaitu di α = 1,0 (Random terbaik) dan, secara marginal, di α = 0,1 (Oort lebih baik dari Random).

### 4.5 Uji ketahanan B1 (ronde terakhir vs rata-rata 5 ronde terakhir)

| | B1 (ronde terakhir) | B1_lastK (5 ronde terakhir) |
|---|---|---|
| Interaksi CIFAR-10 (ANOVA) | F(4, 36) = 5,56; **p = 0,001** | F(4, 36) = 1,94; p = 0,125 |
| CIFAR-10 α = 0,1 (Kruskal–Wallis) | p = 0,048 (Oort < Random) | p = 0,811 |
| CIFAR-10 α = 1,0 (Kruskal–Wallis) | p = 0,009 (Random terbaik) | **p = 0,016** (Random terbaik) |

**Kesimpulan:** temuan B1 **belum kokoh**. Keunggulan Oort di CIFAR-10 α = 0,1 hilang ketika diukur lebih stabil, sehingga kemungkinan berasal dari fluktuasi ronde terakhir. Satu-satunya temuan B1 yang bertahan adalah **Random paling merata pada CIFAR-10 α = 1,0**.

### 4.6 Uji konsistensi lintas dataset (RM3)

**(a) ANOVA tiga arah (strategi × α × dataset).** Data 90 run di-z-score per dataset. Derajat bebas F(2, 72) dan F(4, 72). Efek utama dataset otomatis bernilai 0 akibat z-score, sehingga tidak ditafsirkan. Pemeriksaan ketahanan memakai transformasi peringkat (*rank*). Sumber: `extra_rm3_three_way_anova.csv`.

| Metrik | Strategi × dataset | Strategi × α × dataset | α × dataset |
|---|---|---|---|
| **A1** | p = 0,505; η²p = 0,019 (rank: 0,418) | p = 0,799; η²p = 0,022 (rank: 0,391) | p = **0,049**; η²p = 0,080 (rank: **0,038**) |
| A_auc | p = 0,129 (rank: 0,959) | p = **0,020**; η²p = 0,148 (rank: 0,128) | p = 0,333 (rank: 0,992) |
| **B1** | p = 0,530; η²p = 0,018 (rank: 0,584) | p = 0,968; η²p = 0,008 (rank: 0,312) | p = 0,153 (rank: 0,593) |
| B1_lastK | p = 0,812 (rank: 0,312) | p = 0,648 (rank: 0,224) | p = 0,744 (rank: 0,441) |
| B3 | p = **0,008**; η²p = 0,127 (rank: **0,009**) | p = 0,995 (rank: 0,812) | p = 0,944 (rank: 0,612) |
| B4q | p = 0,097 (rank: 0,050) | p = 0,801 (rank: 0,457) | p = 0,378 (rank: 0,300) |

**(b) Kesamaan urutan strategi per α** (`extra_rm3_strategy_ordering.csv`).

| Metrik | α yang urutannya sama di kedua dataset |
|---|---|
| A1 | 0 dari 3 |
| A_auc | 2 dari 3 (α = 0,5 dan 1,0: FairFedCS > Random > Oort) |
| B1 | 1 dari 3 (α = 0,5: Random > Oort > FairFedCS) |
| B1_lastK | 0 dari 3 |
| B3 | **3 dari 3** (Random > FairFedCS > Oort) |
| B4q | **3 dari 3** (Random > FairFedCS > Oort) |

**(c) Kendall τ** (`extra_rm3_kendall_tau.csv`). Kolom "9 sel" mengukur kesamaan seluruh pola (strategi dan α), sedangkan "dalam α" hanya mengukur urutan strategi di setiap α (rata-rata 3 nilai α).

| Metrik | τ 9 sel (p) | τ dalam α (rata-rata) |
|---|---|---|
| A1 | 0,72 (p = 0,006) | 0,11 |
| A_auc | 0,94 (p < 0,001) | 0,78 |
| B1 | 0,83 (p = 0,001) | 0,56 |
| B1_lastK | 0,78 (p = 0,002) | 0,11 |
| B3 | 0,76 (p = 0,005) | 1,00 |
| B4q | 0,89 (p < 0,001) | 1,00 |

**Makna.** τ 9 sel tinggi untuk semua metrik, tetapi itu terutama karena **pengaruh α sama** di kedua dataset. Ketika hanya urutan strategi dalam setiap α yang dilihat, A1 dan B1_lastK hampir tidak sejalan (τ = 0,11), sedangkan B3 dan B4q sejalan sempurna (τ = 1,00).

**(d) Pareto frontier (pendukung).** Sumber: `results_system/analysis_n50/fairness_threshold_summary*.csv`, A1 terhadap B2.

| α | MNIST | CIFAR-10 | Sama? |
|---|---|---|---|
| 0,1 | FairFedCS (robust: FairFedCS, Random) | Oort (robust: Oort) | Tidak |
| 0,5 | Random | Random | **Ya** |
| 1,0 | FairFedCS, Random | Random (robust: FairFedCS, Random) | Sebagian (Random ada di keduanya) |

Pada MNIST, selisih A1 antarstrategi (0,05–0,56 poin) lebih kecil daripada simpangan baku antar-seed, sehingga dominasi Pareto di MNIST berada dalam noise.

### 4.7 Tabel ringkas

| Pertanyaan | Hasil | Makna untuk presentasi |
|---|---|---|
| Apakah strategi memengaruhi akurasi akhir? | Tidak (p ≥ 0,42; η²p ≤ 0,05; semua sel KW tidak signifikan) | "Pilihan strategi tidak membuat model lebih akurat." |
| Apakah label skew memengaruhi akurasi? | Ya, sangat (η²p 0,42–0,91) | "Skew berat menurunkan akurasi hingga ±20 poin di CIFAR-10." |
| Strategi mana paling cepat? | Oort, 1,3–3,2× vs Random (4 dari 5 sel signifikan) | "Oort mencapai target paling cepat bila perangkat beragam." |
| Strategi mana paling merata partisipasinya? | Random, di semua sel | "Random memberi kesempatan paling merata." |
| Apakah strategi memengaruhi fairness per-klien? | Bersyarat, belum kokoh | "Pengaruhnya kecil dan tidak konsisten." |
| Ada trade-off akurasi–fairness per-klien? | Tidak (Spearman −0,76 dan −0,90) | "Akurasi dan fairness per-klien memburuk bersamaan." |
| Polanya konsisten antar dataset? | Fairness partisipasi: ya. Akurasi dan fairness per-klien: tidak ada bukti inkonsistensi, tetapi urutan strategi jarang sama | Lihat RM3. |

Catatan: "tidak signifikan" berarti **tidak ada bukti perbedaan**, bukan bukti bahwa tidak ada perbedaan sama sekali. Dengan n = 5 per sel, efek kecil sulit terdeteksi.

---

## 5. Jawaban Rumusan Masalah

### RM1 — Pengaruh strategi terhadap akurasi global dan fairness antarklien

**Akurasi global tidak dipengaruhi strategi.** ANOVA dua arah tidak signifikan di kedua dataset (MNIST F(2, 36) = 0,89; p = 0,419; η²p = 0,047 · CIFAR-10 F(2, 36) = 0,20; p = 0,820; η²p = 0,011), dan Kruskal–Wallis tidak signifikan di keenam sel. Satu-satunya pengecualian adalah rata-rata akurasi sepanjang ronde (A_auc) di MNIST, yang berbeda signifikan tetapi kecil secara praktis.

**Fairness per-klien hanya dipengaruhi secara bersyarat.** Efek utama strategi tidak signifikan (B1 p = 0,559 dan 0,580). Interaksi di CIFAR-10 (p = 0,001) tidak bertahan pada uji ketahanan; yang tersisa hanya Random paling merata pada CIFAR-10 α = 1,0.

**Fairness partisipasi sangat dipengaruhi strategi** (B3 η²p 0,74 dan 0,91), dengan urutan Random > FairFedCS > Oort di semua kondisi, termasuk dengan metrik paper FairFedCS (B4q).

**Efisiensi waktu:** Oort mencapai target 1,3–3,2 kali lebih cepat daripada Random (signifikan di 4 dari 5 sel yang dapat diuji; tidak signifikan di MNIST α = 1,0, dengan percepatan 1,3 kali), bersyarat pada simulasi heterogenitas perangkat.

### RM2 — Pengaruh tingkat label skew terhadap trade-off dan signifikansinya

**α adalah faktor paling berpengaruh dan signifikan** pada akurasi (η²p 0,42 MNIST; 0,91 CIFAR-10) dan fairness per-klien (B1 η²p 0,56; 0,94), semua p < 0,001. Saat α turun dari 1,0 ke 0,1, akurasi CIFAR-10 turun sekitar 17–21 poin dan B1 meningkat 2,4–3,9 kali lipat (0,055–0,075 menjadi 0,18–0,22).

**Trade-off akurasi–fairness per-klien tidak terjadi.** Keduanya berkorelasi kuat ke arah yang sama (Spearman −0,90 CIFAR-10; −0,76 MNIST): skew berat sekaligus menurunkan akurasi dan meningkatkan ketimpangan. Trade-off yang nyata hanya terjadi antara akurasi dan pemerataan partisipasi, dan ketimpangan partisipasi Oort memburuk seiring skew (interaksi strategi × α pada B3 signifikan, p ≤ 0,013).

### RM3 — Konsistensi pola lintas MNIST dan CIFAR-10 sepanjang α

Jawaban dibedakan menurut jenis pola.

**1. Pengaruh label skew: konsisten.** Kedua dataset menunjukkan pola yang sama: α kecil menurunkan akurasi dan meningkatkan ketimpangan (Kendall τ 9 sel 0,72–0,94, semua p ≤ 0,006). Interaksi α × dataset untuk A1 marginal signifikan (p = 0,049; rank 0,038; η²p = 0,08). Ini mencerminkan **besar** penurunannya yang berbeda, yaitu jauh lebih besar di CIFAR-10 karena MNIST mengalami efek plafon, bukan **arahnya**.

**2. Pengaruh strategi terhadap akurasi global (A1): tidak ada bukti inkonsistensi, tetapi tidak ada pola strategi yang dapat dibandingkan.** Interaksi strategi × dataset (p = 0,505) dan strategi × α × dataset (p = 0,799) tidak signifikan dan kecil (η²p ≤ 0,02), dengan hasil yang sama pada transformasi peringkat. Namun urutan strategi tidak pernah sama di ketiga α (0 dari 3; τ dalam α = 0,11). Hal ini wajar karena strategi memang tidak berpengaruh signifikan terhadap A1 di kedua dataset, sehingga urutannya hanya mencerminkan noise. Jadi yang konsisten adalah **ketiadaan efek strategi**, bukan urutan strateginya.

**3. Pengaruh strategi terhadap fairness per-klien (B1): tidak dapat disimpulkan konsisten.** Interaksi dataset tidak signifikan (p = 0,530 dan 0,968), tetapi urutan strategi hanya sama di 1 dari 3 nilai α, dan pada B1_lastK di 0 dari 3. Selain itu, efek strategi pada B1 memang hanya muncul di CIFAR-10 (α = 1,0) dan tidak di MNIST. Dengan n = 5, data tidak cukup untuk menyatakan polanya sama maupun berbeda.

**4. Fairness partisipasi (B3, B4q), sebagai pembanding: konsisten sempurna.** Urutan Random > FairFedCS > Oort identik di semua α pada kedua dataset (τ dalam α = 1,00). Interaksi strategi × dataset pada B3 signifikan (p = 0,008; η²p = 0,127), tetapi itu mencerminkan **besar** jarak antarstrategi yang lebih lebar di CIFAR-10 (Oort 5,8–8,4 vs 4,4–5,8 di MNIST), bukan urutan yang berbeda.

**Ringkasan RM3:** *Pola pengaruh label skew dan pola fairness partisipasi konsisten di kedua dataset. Untuk akurasi global dan fairness per-klien, tidak ditemukan inkonsistensi yang signifikan, tetapi hal itu terutama karena perbedaan antarstrategi pada kedua metrik ini memang kecil, sehingga tidak ada pola strategi yang kuat untuk dibandingkan.*

---

## 6. Anomali dan Kemungkinan Penyebab

| # | Anomali | Penyebab | Status bukti | Cara verifikasi |
|---|---|---|---|---|
| 1 | Oort butuh ronde paling banyak (A2) padahal diklaim paling cepat | *System utility* menghindari klien lambat, sehingga ronde singkat tetapi kurang informatif | **Terbukti** dari kode (`compute_system_penalty`) dan data (total waktu 100 ronde Oort 38–64% lebih singkat) | — |
| 2 | FairFedCS tidak paling merata partisipasinya (B3) | Antrean tumbuh sebanding reputasi, sehingga fairness FairFedCS relatif terhadap kontribusi, bukan mutlak | **Terbukti** dari rumus (Bab 2, Pers. 2.9) dan paper (Shi dkk., 2023, §2) | — |
| 3 | FairFedCS juga tidak unggul pada metrik paper-nya sendiri (B4q) | Tidak ada *label noise*, sehingga perbedaan kualitas antarklien kecil | **Hipotesis** | Jalankan ulang FairFedCS dengan sebagian klien diberi label rusak |
| 4 | B3 Oort sangat tinggi (satu klien terpilih 34 kali) | Batas partisipasi 10× dari paper Oort tidak diaktifkan | **Terbukti** dari kode (`max_participation=None`) | Aktifkan batas, jalankan ulang 30 run Oort |
| 5 | Sebaran A1 FairFedCS sangat besar di CIFAR-10 α = 0,1 (46,9–65,7%) | Seleksi top-m deterministik dan reputasi kumulatif, sehingga lintasannya *path-dependent* | **Hipotesis** | Bandingkan himpunan klien terpilih antar-seed |
| 6 | Seed 123 terendah untuk Random (47,19%) dan FairFedCS (46,85%) di CIFAR-10 α = 0,1 | Partisi seed tersebut lebih sulit | **Hipotesis** | Cek statistik partisi seed 123 (kelas hilang, klien terkecil) |
| 7 | Urutan strategi A1 tidak pernah sama di MNIST dan CIFAR-10 | Efek plafon MNIST dan efek strategi yang tidak signifikan, sehingga urutannya noise | **Terbukti sebagian**: selisih MNIST < simpangan baku antar-seed | — |
| 8 | Keunggulan Oort di B1 CIFAR-10 α = 0,1 hilang pada B1_lastK | Fluktuasi ronde terakhir | **Terbukti** dari 4.5 | — |
| 9 | Durasi ronde Random dan FairFedCS lebih lama pada α = 0,1 | *Quantity skew*: ada klien dengan data sangat besar, sehingga lebih lambat | **Hipotesis kuat** (durasi sebanding jumlah data, Pers. 2.12) | Korelasikan durasi klien dengan jumlah data |
| 10 | Inisialisasi reputasi FairFedCS a = b = 1, sedangkan paper a = b = 0 | Keputusan implementasi | **Terbukti** dari kode (`fairness_strategy.py:111–112`) | Ubah ke 0 lalu bandingkan B3 dan B4q |

---

## 7. Keterbatasan Penelitian

1. **Waktu adalah simulasi** dengan asumsi distribusi log-normal kecepatan perangkat, dan tidak mencakup biaya komputasi server. Dalam waktu nyata, FairFedCS paling berat karena 32 evaluasi Shapley per ronde.
2. **B1 dan B2 diukur pada data latih lokal**, bukan data uji lokal, dan pada snapshot ronde terakhir. Artinya B1 mengukur kecocokan model global terhadap data tiap klien, bukan generalisasi, dan nilainya cenderung optimis.
2b. **Shapley Value FairFedCS dihitung pada data uji yang sama dengan evaluasi A1.** Keputusan seleksi FairFedCS jadi memanfaatkan informasi data uji (*test-set leakage*). Karena FairFedCS tidak unggul pada A1 (strategi tidak signifikan: MNIST p = 0,419; CIFAR-10 p = 0,820), kebocoran ini tidak mengubah kesimpulan, tetapi wajib dicantumkan.
3. **Batas partisipasi Oort tidak aktif**, dan **inisialisasi reputasi FairFedCS berbeda dari paper**.
4. **Tidak ada label noise**, sehingga skenario unggulan FairFedCS tidak diuji.
5. **Partisi Dirichlet menghasilkan quantity skew** bersamaan dengan label skew.
6. **n = 5 per sel**: daya uji rendah untuk efek kecil, terutama interaksi. CI lebar.
7. **Asumsi normalitas ANOVA dilanggar** untuk sebagian metrik; hal ini dikompensasi dengan uji non-parametrik.
8. **Banyak uji dilakukan.** Koreksi Holm hanya diterapkan pada perbandingan pasangan di dalam setiap sel, bukan lintas metrik dan sel. Hasil dengan p di sekitar 0,05 dibaca sebagai indikasi.
9. **Desain berpasangan per seed tidak dimanfaatkan.** Ketiga strategi memakai partisi yang sama untuk setiap seed, tetapi ANOVA memperlakukan data sebagai independen, sehingga uji sedikit lebih konservatif.
10. **Satu konfigurasi skala** (N = 50, m = 5).

---

## 8. Kesimpulan dan Kalimat Kunci untuk Slide

Dalam setting penelitian ini, **tingkat label skew menentukan akurasi dan fairness per-klien jauh lebih kuat daripada pilihan strategi seleksi**. Strategi seleksi tidak membuat model lebih akurat, tetapi membedakan dua hal: **efisiensi waktu**, dengan Oort tercepat bila perangkat heterogen, dan **pemerataan partisipasi**, dengan Random paling merata dan Oort paling terkonsentrasi. FairFedCS memilih klien sesuai reputasinya, tetapi tanpa *label noise* keunggulannya tidak terlihat. Pola-pola ini, khususnya pengaruh label skew dan urutan pemerataan partisipasi, konsisten antara MNIST dan CIFAR-10.

**Kalimat kunci:**
1. *"Akurasi akhir ketiga strategi tidak berbeda bermakna; yang menentukan adalah tingkat label skew."*
2. *"Oort butuh lebih banyak ronde, tetapi mencapai target hingga 3,2 kali lebih cepat secara waktu karena menghindari perangkat lambat."*
3. *"Random memberi kesempatan berpartisipasi paling merata; FairFedCS di tengah; Oort paling timpang."*
4. *"Akurasi dan fairness per-klien tidak saling dikorbankan; keduanya memburuk bersama saat skew berat."*
5. *"Pola pengaruh skew dan pola pemerataan partisipasi konsisten di MNIST dan CIFAR-10."*

---

## 9. Saran Perbaikan Metode dan Dokumen yang Perlu Disesuaikan

### 9.1 Saran perbaikan metode (opsional)

1. **Tambahkan uji pasangan Mann–Whitney + Holm dan ANOVA tiga arah ke Bab 2** (Subbab 2.4.2), karena keduanya kini dipakai untuk menjawab RM1 dan RM3.
2. Pertimbangkan **ANOVA berpasangan atau model campuran** dengan seed sebagai blok, karena data sebenarnya berpasangan per seed. Ini akan meningkatkan daya uji.
3. Ganti **Fig. 12** dengan *dot plot* rata-rata ± CI per dataset (sumbu-y tidak dimulai dari 0), atau dengan figure urutan strategi untuk RM3.
4. Bila waktu memungkinkan: aktifkan batas partisipasi Oort, samakan inisialisasi reputasi FairFedCS dengan paper, dan tambahkan skenario *label noise*.

### 9.2 Dokumen yang masih memakai RM3 lama

| Dokumen | Bagian | Yang perlu diubah |
|---|---|---|
| `skripsi.md` | Baris 103 (Rumusan Masalah 3) | Ganti dengan RM3 baru |
| `skripsi.md` | Baris 119 (Tujuan 3) | Sesuaikan dengan pertanyaan konsistensi lintas dataset |
| `Bab 2 - Draft Hasil - Fayzul Haq.md` | Tabel 2.6, baris RM3 (±baris 467) | Ganti metrik dan teknik: ANOVA tiga arah (interaksi dataset), urutan strategi, Kendall τ; Pareto sebagai pendukung |
| `Bab 2 - Draft Hasil - Fayzul Haq.md` | Subbab 2.4.2 Langkah 4 (±baris 457) | Pareto tidak lagi menjadi teknik utama RM3; tambahkan uji konsistensi |
| `current.md` | Bagian "Metrik final…" B dan C | Sudah ditandai usang; perlu ditulis ulang |
| `docs/penjelasan_figure_n50.md` | Bagian 16 (Sintesis RM3) | Masih menjawab RM3 lama |

### 9.3 Reproduksi

Semua uji tambahan dapat diulang dengan:

```bash
python experiments/analysis_extra.py
```

Keluarannya ada di `notebooks/figures/results_system_n50/`: `extra_descriptive_ci.csv`, `extra_anova_two_way.csv`, `extra_kruskal_mannwhitney_holm.csv`, `extra_time_to_target_mannwhitney_holm.csv`, `extra_rm3_three_way_anova.csv`, `extra_rm3_strategy_ordering.csv`, dan `extra_rm3_kendall_tau.csv`.
