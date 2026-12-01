# BAB II
# METODE PENELITIAN

> **Cara membaca bukti.** Setiap rumus dan keputusan teknis disertai kotak **Bukti** berisi dua hal:
> 1. **Kode**: letak implementasinya (`file:baris`, nama fungsi atau kelas), sehingga dapat dicek langsung bahwa rumus yang ditulis sama dengan yang dijalankan.
> 2. **Referensi**: sumber teorinya (jurnal/buku, nomor persamaan atau bagian).
>
> Nomor baris mengacu pada *commit* `917f66d`, ditambah berkas baru `experiments/analysis_extra.py` (belum di-*commit* saat bab ini direvisi). Kotak bukti sebaiknya **dihapus atau dipindahkan ke lampiran** pada naskah akhir skripsi; yang dipertahankan di badan teks hanya sitasinya.

---

## 2.1 Tempat dan Waktu Penelitian

Penelitian dilaksanakan di [NAMA LOKASI PENELITIAN, mis. Laboratorium ... Departemen Teknik Informatika, Fakultas Teknik, Universitas Hasanuddin] pada rentang waktu [BULAN TAHUN] hingga [BULAN TAHUN].

---

## 2.2 Instrumen Penelitian

### 2.2.1 Perangkat Keras

Eksperimen utama dijalankan pada satu komputer di [NAMA LABORATORIUM] dengan spesifikasi [CPU, jumlah inti, RAM; isi sesuai komputer lab]. Pelatihan dilakukan sepenuhnya menggunakan CPU. Pengembangan, pengujian kode, dan analisis data dilakukan pada komputer pribadi dengan prosesor Intel Core i9-11900H (16 *thread*) dan RAM 16 GB. Seluruh 90 eksperimen utama dijalankan pada mesin yang sama untuk meminimalkan variasi akibat perbedaan perangkat keras.

> **Bukti.** Kode: pelatihan berjalan di CPU dengan alokasi 1 CPU per klien virtual, `experiments/run_single.py:461` (`client_resources={"num_cpus": 1, "num_gpus": 0.0}`). Spesifikasi laptop diambil dari `lscpu` dan `free -g`. Spesifikasi komputer lab perlu diisi manual.

### 2.2.2 Perangkat Lunak

**Tabel 2.1** Perangkat lunak yang digunakan

| Perangkat lunak | Versi | Fungsi |
|---|---|---|
| Python | 3.12.3 | Bahasa pemrograman |
| Flower (flwr) | 1.32.0 | Kerangka kerja simulasi Federated Learning (Beutel dkk., 2020) |
| Ray | 2.55.1 | Mesin eksekusi klien virtual pada simulasi Flower |
| PyTorch / torchvision | 2.12.1 / 0.27.1 | Pelatihan model dan pemuatan dataset |
| NumPy, pandas | 2.5.0, 3.0.3 | Pengolahan data hasil eksperimen |
| SciPy, pingouin | 1.18.0, 0.6.1 | Uji statistik (Vallat, 2018) |
| matplotlib, seaborn | 3.11.0, 0.13.2 | Visualisasi |

> **Bukti.** Versi diambil langsung dari *virtual environment* proyek (`venv/`) dengan perintah `python -c "import flwr; print(flwr.__version__)"` dan sejenisnya. Daftar dependensi ada di `requirements.txt`.

### 2.2.3 Dataset

Penelitian menggunakan dua dataset *benchmark* klasifikasi citra dengan kompleksitas berbeda:

1. **MNIST** (LeCun dkk., 1998): 70.000 citra *grayscale* digit tulisan tangan berukuran 28×28 piksel dalam 10 kelas (60.000 data latih, 10.000 data uji).
2. **CIFAR-10** (Krizhevsky, 2009): 60.000 citra RGB berukuran 32×32 piksel dalam 10 kelas objek (50.000 data latih, 10.000 data uji).

Citra dikonversi menjadi tensor dan dinormalisasi per kanal (MNIST: rata-rata 0,1307, simpangan baku 0,3081; CIFAR-10: rata-rata (0,4914; 0,4822; 0,4465), simpangan baku (0,2023; 0,1994; 0,2010)). Tidak dilakukan augmentasi data.

> **Bukti.** Kode: `src/data/partitioner.py:73` (`_load_raw_dataset`), normalisasi di baris 89 (MNIST) dan 97 (CIFAR-10). Referensi: LeCun dkk. (1998); Krizhevsky (2009).

### 2.2.4 Model

Model yang digunakan adalah *Convolutional Neural Network* (CNN) yang disesuaikan dengan masing-masing dataset (Tabel 2.2). Arsitektur dipilih berdasarkan kesesuaian dengan dataset, bukan untuk optimasi akurasi.

**Tabel 2.2** Arsitektur CNN

| Lapisan | MNIST | CIFAR-10 |
|---|---|---|
| Masukan | 1×28×28 | 3×32×32 |
| Konvolusi 1 | 32 filter 5×5, ReLU | 32 filter 3×3, *padding* 1, *Batch Normalization*, ReLU |
| *Pooling* 1 | *Max pooling* 2×2 | *Max pooling* 2×2 |
| Konvolusi 2 | 64 filter 5×5, ReLU | 64 filter 3×3, *padding* 1, *Batch Normalization*, ReLU |
| *Pooling* 2 | *Max pooling* 2×2 | *Max pooling* 2×2 |
| *Fully connected* 1 | 1.024 → 128, ReLU | 4.096 → 256, ReLU, *Dropout* (*p* = 0,5) |
| Keluaran | 128 → 10 | 256 → 10 |
| Jumlah parameter | 184.586 | 1.070.986 |

> **Bukti.** Kode: kelas `SimpleCNN` di `src/models/mnist_cnn.py` dan kelas `CIFARCNN` di `src/models/cifar_cnn.py` (lapisan di baris 52–66, `forward` di baris 68). Jumlah parameter dihitung dengan `sum(p.numel() for p in model.parameters())`.

---

## 2.3 Tahapan Penelitian

Penelitian dilaksanakan dalam enam tahap yang saling berurutan, sebagaimana diilustrasikan pada Gambar 2.1.

```
[1] Studi literatur ──► [2] Perancangan eksperimen ──► [3] Implementasi & validasi
                                                               │
[6] Penarikan kesimpulan ◄── [5] Analisis & evaluasi ◄── [4] Pelaksanaan eksperimen
```

**Gambar 2.1** Tahapan penelitian

### Tahap 1 — Studi Literatur

Studi literatur dilakukan untuk memahami tiga hal: (a) konsep Federated Learning dan algoritma FedAvg (McMahan dkk., 2017); (b) permasalahan data Non-IID, khususnya *label distribution skew*, beserta cara simulasinya (Hsu dkk., 2019; Li dkk., 2022); dan (c) strategi seleksi klien yang akan dibandingkan, yaitu Oort sebagai wakil *performance-based selection* (Lai dkk., 2021) dan FairFedCS sebagai wakil *fairness-aware selection* (Shi dkk., 2023). Studi literatur juga mencakup metode statistik untuk desain faktorial (ANOVA, uji non-parametrik, dan uji konsistensi antar kelompok). Hasil tahap ini adalah pemahaman formulasi matematis setiap strategi, yang menjadi acuan implementasi pada Tahap 3, serta rancangan teknik analisis untuk menjawab ketiga rumusan masalah.

### Tahap 2 — Perancangan Eksperimen

Pada tahap ini ditetapkan variabel penelitian, rancangan faktorial, dan konfigurasi eksperimen.

**a. Variabel penelitian.**

| Jenis variabel | Variabel | Level |
|---|---|---|
| Bebas | Strategi seleksi klien | Random, Oort, FairFedCS |
| Bebas | Tingkat *label skew* (konsentrasi Dirichlet α) | 0,1 (berat); 0,5 (sedang); 1,0 (ringan) |
| Bebas | Dataset | MNIST, CIFAR-10 (pada RM3 berperan sebagai faktor yang diuji konsistensinya) |
| Terikat | Akurasi global (A1, A_auc, A2), efisiensi waktu (T), *fairness* per-klien (B1, B2), *fairness* partisipasi (B3, B4) | Lihat Subbab 2.4.1 |
| Kontrol | Hiperparameter pelatihan, arsitektur model, partisi data, profil perangkat | Identik untuk ketiga strategi |

**b. Rancangan faktorial.** Digunakan desain faktorial lengkap 3 (strategi) × 3 (α) × 2 (dataset) dengan lima *seed* replikasi (42, 123, 456, 789, 1024), sehingga diperoleh **90 eksperimen**. Pada setiap kombinasi dataset, α, dan *seed*, ketiga strategi dijalankan pada partisi data, inisialisasi model, dan profil perangkat yang identik, sehingga perbedaan hasil dapat diatribusikan pada strategi seleksi.

> **Bukti.** Kode: grid eksperimen disusun di `experiments/run_batch.py` (fungsi `build_experiment_grid`); *seed* diterapkan ke Python, NumPy, dan PyTorch di `experiments/run_single.py:86` (`set_all_seeds`).

**c. Konfigurasi eksperimen** ditetapkan sebagaimana Tabel 2.3.

**Tabel 2.3** Konfigurasi eksperimen

| Kategori | Parameter | Nilai | Bukti kode | Referensi |
|---|---|---|---|---|
| Simulasi | Jumlah klien (*N*) | 50 | argumen `--num_clients` `experiments/run_batch.py` | — |
| | Klien per ronde (*m*) | 5 (10%) | argumen `--clients_per_round` | — |
| | Jumlah ronde (*T*) | 100 | argumen `--rounds` | — |
| Pelatihan lokal | *Local epoch* (*E*) | 3 | argumen `--local_epochs` | McMahan dkk. (2017) |
| | *Optimizer* | SGD, *momentum* 0,9 | `src/client/fl_client.py:172–175` | — |
| | *Learning rate* | 0,01 | argumen `--lr` | — |
| | *Batch size* | 32 | `src/client/fl_client.py:90` | — |
| Oort | ε awal / *decay* / batas bawah | 0,9 / 0,98 / 0,2 | `src/strategies/performance_strategy.py:93–95` | Lai dkk. (2021), §7.1 |
| | Penalti *straggler* (α_s) | 2 | `performance_strategy.py:101` | Lai dkk. (2021), §7.1 |
| | *Clipping* utilitas / *cut-off* | persentil 95 / 0,95 | `performance_strategy.py:96–97` | Lai dkk. (2021), §4.2 |
| | *Pacer*: persentil *T* awal / Δ / *W* | 30 / 5 / 5 ronde | `performance_strategy.py:103–104`; `run_single.py:81` | FedScale (Lai dkk., 2022); *W* disesuaikan |
| | Riwayat *loss* | 10 laporan terakhir | `performance_strategy.py:92` | Penyesuaian peneliti |
| FairFedCS | σ | 0,6 | `src/strategies/fairness_strategy.py:90`; `run_single.py:168` | Shi dkk. (2023), §4.1 |
| | ε | *m*/*N* = 0,1 | `fairness_strategy.py:173` | Shi dkk. (2023), §3.2 |
| Perangkat | Kecepatan komputasi | LogNormal(ln 200, 1) sampel/detik | `src/system/device_model.py:44–45, 97` | Asumsi simulasi; sebaran mengacu Lai dkk. (2021), Fig. 2 |
| | *Bandwidth* | LogNormal(ln 5, 1) MB/detik | `device_model.py:46–47, 98` | Idem |
| Target | Akurasi MNIST / CIFAR-10 | 85% / 70% | `src/metrics/evaluator.py:467` | Proposal penelitian |

**d. Revisi dari rancangan awal.** Rancangan awal pada proposal menggunakan 10 klien dengan 5 klien per ronde (50%), 20 ronde, dan 3 *seed* (54 eksperimen). Uji pendahuluan dengan konfigurasi tersebut menunjukkan bahwa ketika separuh populasi klien dilibatkan setiap ronde, cara pemilihan klien hampir tidak memengaruhi hasil, dan fase eksplorasi Oort selesai dalam dua ronde. Karena itu konfigurasi direvisi menjadi 50 klien dengan fraksi partisipasi 10%, yang lebih sesuai dengan kondisi rancangan kedua algoritma. Jumlah ronde dinaikkan menjadi 100 agar setiap klien tetap terpilih rata-rata *T*·*m*/*N* = 10 kali, dan *seed* ditambah menjadi 5 untuk meningkatkan daya uji statistik.

### Tahap 3 — Implementasi dan Validasi

Pada tahap ini dibangun lingkungan simulasi FL beserta ketiga strategi seleksi, lalu diverifikasi kebenarannya.

#### 3.1 Partisi data Non-IID

*Label skew* dibangkitkan dengan partisi Dirichlet (Hsu dkk., 2019). Untuk setiap kelas *k*, vektor proporsi alokasi data kelas tersebut ke *N* klien diambil dari distribusi Dirichlet simetris:

$$
\mathbf{p}_k = (p_{k,1}, \dots, p_{k,N}) \sim \mathrm{Dir}(\alpha \cdot \mathbf{1}_N) \tag{2.1}
$$

Klien *i* menerima $\lfloor p_{k,i} \cdot |D_k| \rfloor$ sampel kelas *k*, dan sisa sampel akibat pembulatan dibagikan secara bergiliran agar seluruh data latih terdistribusi.

> **Bukti.** Kode: `src/data/partitioner.py:145` (`create_dirichlet_partition`). Pengacakan data per kelas di baris 223, sampling Dirichlet `np.random.dirichlet(np.repeat(alpha, num_clients))` di baris 224, pembulatan ke bawah di baris 226, pembagian sisa bergiliran di baris 230. Referensi: Hsu dkk. (2019), §3; diadopsi sebagai standar *benchmark* oleh Li dkk. (2022), §IV-A.

Karakteristik partisi yang dihasilkan disajikan pada Tabel 2.4. Karena proporsi diambil secara independen untuk setiap kelas, partisi Dirichlet juga menghasilkan ketimpangan jumlah data antarklien (*quantity skew*), terutama pada α kecil (Li dkk., 2022).

**Tabel 2.4** Karakteristik partisi data (rata-rata 5 *seed*, *N* = 50)

| Dataset | α | Proporsi kelas dominan per klien | Rata-rata kelas tidak dimiliki per klien | Jumlah data klien terkecil |
|---|---|---|---|---|
| MNIST | 0,1 | 64,9% | 3,57 | 16 |
| MNIST | 0,5 | 37,1% | 0,37 | 122 |
| MNIST | 1,0 | 29,2% | 0,04 | 582 |
| CIFAR-10 | 0,1 | 65,3% | 3,80 | 2 |
| CIFAR-10 | 0,5 | 36,6% | 0,38 | 87 |
| CIFAR-10 | 1,0 | 28,2% | 0,07 | 341 |

> **Bukti.** Dihitung dari `data/partitions/<dataset>/alpha*_seed*_n50/partition_info.json` (field `dominant_class_pct`, `missing_classes`, `total_samples`) pada `notebooks/analysis.ipynb`, cell **1C — Statistik ringkas partisi**.

#### 3.2 Prosedur pelatihan FedAvg

Setiap ronde *t* = 1, …, *T* terdiri atas: (1) server memilih *m* klien $S_t$ dengan strategi yang diuji; (2) server mengirim model global $w_t$ ke klien terpilih; (3) setiap klien melatih model pada data lokalnya selama *E* epoch dengan SGD; (4) server mengagregasi parameter lokal dengan rata-rata berbobot jumlah data:

$$
w_{t+1} = \sum_{i \in S_t} \frac{n_i}{\sum_{j \in S_t} n_j} \, w_{t+1}^{i} \tag{2.2}
$$

dengan $n_i$ jumlah data latih klien *i*; (5) model global dievaluasi pada data uji terpusat, dan dikirim ke seluruh klien untuk mengukur akurasi pada data lokalnya.

> **Bukti.** Kode: pelatihan lokal di `src/client/fl_client.py:151` (`FLClient.fit`), *optimizer* SGD di baris 172–175. Agregasi berbobot (Pers. 2.2) memakai fungsi bawaan Flower `aggregate()` di `venv/lib/python3.12/site-packages/flwr/server/strategy/aggregate.py:28`, yang dipanggil melalui `FedAvg.aggregate_fit` untuk Random dan Oort (`src/strategies/performance_strategy.py:469`) serta secara langsung pada FairFedCS (`src/strategies/fairness_strategy.py:232`). Evaluasi ke seluruh klien diatur `fraction_evaluate=1.0` di `experiments/run_single.py:139`. Referensi: McMahan dkk. (2017), Algoritma 1.

#### 3.3 Strategi seleksi klien

Ketiga strategi memilih jumlah klien yang sama (*m* = 5 dari *N* = 50) dan menggunakan prosedur pelatihan serta agregasi yang identik; perbedaannya hanya pada cara memilih $S_t$.

**(a) Random selection.** Klien dipilih secara seragam tanpa pengembalian, sehingga setiap klien memiliki peluang terpilih yang sama:

$$
P(i \in S_t) = \frac{m}{N} \tag{2.3}
$$

> **Bukti.** Kode: kelas `RandomStrategy` di `src/strategies/random_strategy.py:25`; seleksi didelegasikan ke mekanisme bawaan FedAvg Flower melalui `super().configure_fit(...)` di baris 83. Referensi: McMahan dkk. (2017).

**(b) Performance-based selection (Oort).** Oort memprioritaskan klien yang memberikan manfaat statistik terbesar per satuan waktu (Lai dkk., 2021).

*Utilitas statistik.* Manfaat klien *i* diukur dari besarnya *loss* pelatihan pada data lokalnya:

$$
U(i) = |B_i| \sqrt{\frac{1}{|B_i|} \sum_{k \in B_i} \mathrm{Loss}(k)^2} \tag{2.4}
$$

dengan $|B_i|$ jumlah data lokal klien *i* dan $\mathrm{Loss}(k)$ nilai *cross-entropy* per sampel. Akar rata-rata kuadrat *loss* dihitung klien selama pelatihan lokal, lalu dirata-ratakan server atas maksimal 10 laporan terakhir.

> **Bukti.** Kode: *loss* per sampel `nn.CrossEntropyLoss(reduction="none")` di `src/client/fl_client.py:180`, akumulasi kuadrat di baris 200, akar rata-rata di baris 208. Utilitas di `src/strategies/performance_strategy.py:180` (`compute_statistical_utility`); riwayat 10 laporan di baris 161 (`update_client_utility`). Referensi: Lai dkk. (2021), Pers. (1), suku *statistical utility*. Perata-rataan 10 laporan merupakan penyesuaian peneliti untuk meredam fluktuasi.

*Ketidakpastian temporal.* Klien yang lama tidak dipilih mendapat tambahan utilitas:

$$
U'(i) = U(i) + \sqrt{\frac{0{,}1 \, \log R}{L(i)}} \tag{2.5}
$$

dengan *R* ronde saat ini dan *L(i)* ronde terakhir klien *i* dipilih.

> **Bukti.** Kode: `src/strategies/performance_strategy.py:208` (`compute_temporal_uncertainty`). Referensi: Lai dkk. (2021), Algoritma 1 baris 10.

*Utilitas sistem.* Klien yang durasi pelatihannya melebihi durasi ronde yang diinginkan *T* diberi penalti:

$$
\mathrm{Util}(i) = U'(i) \times \left(\frac{T}{t_i}\right)^{\mathbb{1}(T < t_i) \times \alpha_s} \tag{2.6}
$$

dengan $t_i$ durasi ronde klien *i* (Pers. 2.12) dan $\alpha_s$ = 2 faktor penalti *straggler* (notasi dibedakan dari α Dirichlet).

> **Bukti.** Kode: penalti di `src/strategies/performance_strategy.py:229` (`compute_system_penalty`); utilitas gabungan $(U(i) + \text{temporal}) \times \text{penalti}$ di baris 241 (`compute_client_utility`). Referensi: Lai dkk. (2021), Pers. (1) dan Algoritma 1 baris 10–12.

*Pacer.* *T* ditetapkan sebagai persentil ke-30 dari durasi seluruh klien. Setiap *W* = 5 ronde, jika total utilitas statistik *W* ronde terakhir lebih kecil daripada *W* ronde sebelumnya, persentil *T* dinaikkan 5 poin (maksimal 100).

> **Bukti.** Kode: `src/strategies/performance_strategy.py:255` (`update_pacer`) dan baris 251 (`_refresh_preferred_duration`); total utilitas per ronde dicatat di baris 466; *W* = 5 di `experiments/run_single.py:81` (`OORT_PACER_WINDOW`). Referensi: Lai dkk. (2021), Algoritma 1 baris 7–8. Penyajian *T* sebagai persentil durasi (30, Δ = 5) mengikuti implementasi resmi Oort pada FedScale (Lai dkk., 2022), *repository* `SymbioticLab/FedScale`, berkas `thirdparty/oort/oort.py`. Paper Oort memakai *W* = 20 untuk ratusan ronde; *W* = 5 adalah penyesuaian peneliti terhadap 100 ronde.

*Eksplorasi–eksploitasi.* Setiap ronde, $(1-\varepsilon)m$ klien dipilih melalui eksploitasi dan $\varepsilon m$ melalui eksplorasi:
- *Eksploitasi*: utilitas klien yang pernah dipilih dibatasi pada persentil ke-95, diurutkan, lalu dari kumpulan kandidat teratas dipilih secara acak dengan peluang sebanding utilitasnya.
- *Eksplorasi*: klien yang belum pernah dipilih diambil acak dengan peluang sebanding kecepatannya ($1/t_i$).
- ε dimulai dari 0,9, dikalikan 0,98 setiap ronde, dengan batas bawah 0,2.

> **Bukti.** Kode: eksploitasi di `src/strategies/performance_strategy.py:276` (`_select_exploitation`): *clipping* baris 296, pengurutan baris 299, kumpulan kandidat baris 303, peluang sebanding utilitas baris 310. Eksplorasi berbobot kecepatan di baris 318 (`_select_exploration`). Alur dan *decay* ε di baris 348 (`configure_fit`). Referensi: Lai dkk. (2021), Algoritma 1 baris 13–16; nilai ε 0,9/0,98/0,2 di §7.1; *clipping* dan *cut-off* 95% di §4.2.

> **Penyimpangan dari paper (dinyatakan terbuka).** Paper Oort mengeluarkan klien dari daftar eksploitasi setelah terpilih lebih dari 10 kali (Lai dkk., 2021, §4.2 dan §7.1). Mekanisme ini tersedia di kode (`performance_strategy.py:105`, `max_participation`) tetapi **tidak diaktifkan** (nilai `None`) pada seluruh eksperimen.

**(c) Fairness-aware selection (FairFedCS).** FairFedCS menyeimbangkan kinerja model dan keadilan seleksi melalui optimasi Lyapunov (Shi dkk., 2023).

*Kontribusi klien (Shapley Value).* Kontribusi klien *i* terhadap koalisi klien terpilih $S_t$ dihitung dengan *Shapley Value* (Shapley, 1953):

$$
\phi_i = \frac{1}{m} \sum_{S \subseteq S_t \setminus \{i\}} \binom{m-1}{|S|}^{-1} \left[ f(w_{S \cup \{i\}}) - f(w_S) \right] \tag{2.7}
$$

dengan $w_S$ model hasil agregasi FedAvg dari subset *S*, $w_\emptyset$ model global sebelum pelatihan ronde tersebut, dan $f(\cdot)$ akurasi pada data uji. Paper FairFedCS menulis faktor normalisasi sebagai konstanta *C*; pada penelitian ini digunakan *C* = 1/*m*, yaitu bentuk baku *Shapley Value* yang memenuhi aksioma efisiensi $\sum_i \phi_i = f(w_{S_t}) - f(w_\emptyset)$.

> **Bukti.** Kode: `src/strategies/fairness_strategy.py:246` (`_update_reputation_via_shapley`): *f* untuk subset kosong di baris 263, agregasi tiap subset di baris 268, bobot $\binom{m-1}{|S|}^{-1}$ di baris 277, faktor 1/*m* di baris 283. Model pengevaluasi terpisah di `experiments/run_single.py:182` (`make_shapley_eval_fn`). Aksioma efisiensi diverifikasi oleh `tests/test_fairness_strategy.py:175` (`test_efficiency_axiom_all_positive`). Referensi: Shi dkk. (2023), Pers. (2); Shapley (1953).
>
> **Penyimpangan dari paper.** Paper FairFedCS mengaproksimasi *Shapley Value* dengan GTG-Shapley (Liu dkk., 2022). Karena *m* = 5, penelitian ini menghitungnya **secara eksak** dengan enumerasi seluruh 2⁵ = 32 subset per ronde.

*Reputasi.* Reputasi klien dihitung dengan *Beta Reputation System* (Jøsang & Ismail, 2002):

$$
r_i = \frac{a_i + 1}{a_i + b_i + 2} \tag{2.8}
$$

Setelah setiap ronde, klien terpilih dengan $\phi_i \ge 0$ memperoleh $a_i \leftarrow a_i + 1$, sedangkan klien dengan $\phi_i < 0$ memperoleh $b_i \leftarrow b_i + 1$.

> **Bukti.** Kode: Pers. 2.8 di `src/strategies/fairness_strategy.py:131–135` (`reputation_of`); pembaruan berdasarkan tanda $\phi_i$ di baris 285–289. Referensi: Shi dkk. (2023), Pers. (1) dan §3.1; Jøsang & Ismail (2002).
>
> **Catatan ketidaksesuaian kecil (perlu diketahui penulis).** Paper menginisialisasi $a_i = b_i = 0$ sehingga $r_i = 0{,}5$. Kode menginisialisasi $a_i = b_i = 1$ (`fairness_strategy.py:111–112`), sehingga reputasi awal juga 0,5, tetapi reputasi berubah sedikit lebih lambat. Contohnya, setelah satu kontribusi positif reputasi menjadi 0,60 (kode), bukan 0,67 (paper). Arah dan urutan reputasi antarklien tidak berubah; hanya laju perubahannya yang lebih lambat. Ini perlu dicantumkan sebagai penyimpangan, atau kodenya diubah lalu eksperimen FairFedCS dijalankan ulang.

*Antrean virtual.* Ketidakadilan yang terakumulasi pada klien *i* dicatat dalam antrean virtual:

$$
Q_i(t+1) = \max\left[0,\; Q_i(t) + c_i(t) - x_i(t)\right], \qquad c_i(t) = \epsilon \, r_i(t) \, \mathbb{1}[x_i(t) = 0], \qquad \epsilon = \frac{m}{N} \tag{2.9}
$$

dengan $x_i(t) \in \{0,1\}$ status terpilihnya klien *i*. Antrean bertambah saat klien tidak terpilih, dengan laju sebanding reputasinya, dan berkurang saat terpilih.

> **Bukti.** Kode: `src/strategies/fairness_strategy.py:141` (`configure_fit`): ε di baris 173, $c_i(t)$ di baris 188, pembaruan $Q_i$ di baris 189. Referensi: Shi dkk. (2023), Pers. (3) dan (4), §3.2.

*Client Suitability Index.* Klien diurutkan berdasarkan:

$$
\Psi_i(t) = \sigma \, r_i(t) + Q_i(t) \tag{2.10}
$$

dan *m* klien dengan nilai tertinggi dipilih (σ = 0,6).

> **Bukti.** Kode: perhitungan CSI di `src/strategies/fairness_strategy.py:177`, pemilihan top-*m* di baris 181. Referensi: Shi dkk. (2023), Pers. (13), hasil penyederhanaan fungsi objektif *utility – drift* Pers. (10)–(12); σ = 0,6 di §4.1.

Perlu ditekankan bahwa keadilan yang dikejar FairFedCS adalah **keadilan seleksi yang sebanding dengan reputasi klien**, bukan pemerataan partisipasi mutlak. Shi dkk. (2023, §2) secara eksplisit menyatakan bahwa seleksi yang sepenuhnya merata dapat dianggap tidak adil oleh klien yang berkontribusi besar.

#### 3.4 Simulasi heterogenitas perangkat

Karena seluruh klien dijalankan pada satu mesin, perbedaan kemampuan perangkat disimulasikan. Setiap klien *i* diberi profil tetap berupa kecepatan komputasi $s_i$ (sampel/detik) dan *bandwidth* $b_i$ (MB/detik):

$$
s_i \sim \mathrm{LogNormal}(\ln 200,\; 1), \qquad b_i \sim \mathrm{LogNormal}(\ln 5,\; 1) \tag{2.11}
$$

Durasi satu ronde klien *i* adalah waktu komputasi ditambah waktu unduh dan unggah model:

$$
t_i = \frac{|D_i| \cdot E}{s_i} + \frac{2M}{b_i} \tag{2.12}
$$

dengan *M* ukuran parameter model dalam MB (0,74 MB untuk MNIST; 4,28 MB untuk CIFAR-10). Karena FedAvg bersifat sinkron, durasi satu ronde ditentukan klien terpilih yang paling lambat:

$$
\tau_t = \max_{i \in S_t} t_i \tag{2.13}
$$

Profil perangkat dibangkitkan dari aliran bilangan acak terpisah dari partisi data, sehingga kecepatan perangkat tidak berkorelasi dengan distribusi label. Hanya Oort yang menggunakan informasi $t_i$ untuk seleksi; waktu simulasi Random dan FairFedCS tetap dicatat dengan cara yang sama agar dapat dibandingkan. Waktu simulasi tidak mencakup biaya komputasi di sisi server.

> **Bukti.** Kode: kelas `DeviceModel` di `src/system/device_model.py:57`. Parameter log-normal di baris 44–47, sampling di baris 97–98, aliran acak terpisah (`seed + 10000`) di baris 39 dan 93. Pers. 2.12 di baris 104–110 (`client_duration`), Pers. 2.13 di baris 112–115 (`round_duration`). Ukuran model dihitung di `experiments/run_single.py:404`. Pengujian: `tests/test_system_heterogeneity.py` (kelas `TestDeviceModel`). Referensi: pendekatan emulasi perangkat mengikuti metodologi evaluasi Lai dkk. (2021, §7.1), yang mengemulasikan *runtime* perangkat alih-alih mengukurnya pada perangkat fisik; sebaran sekitar satu orde besaran mengacu Lai dkk. (2021), Gambar 2. **Pilihan distribusi log-normal beserta parameternya adalah asumsi peneliti**, bukan nilai dari paper.

#### 3.5 Validasi implementasi

Sebelum eksperimen utama, kebenaran implementasi diverifikasi melalui:

1. **52 *unit test***, mencakup rumus utilitas Oort, *pacer*, eksplorasi berbobot kecepatan, reputasi dan antrean FairFedCS, aksioma efisiensi *Shapley Value*, model perangkat, dan metrik JFI.
2. **Uji *pipeline*** satu ronde untuk setiap strategi, untuk memastikan tidak ada galat dan nilai metrik berada pada rentang valid.
3. **Validasi terhadap teori**: nilai B3 seleksi acak dibandingkan dengan simpangan baku teoretis distribusi Binomial (Subbab 2.4.1).

> **Bukti.** Kode: `tests/test_performance_strategy.py`, `tests/test_fairness_strategy.py`, `tests/test_system_heterogeneity.py`; dijalankan dengan `python -m pytest tests` (hasil: 52 *passed*). Uji *pipeline*: `experiments/validate.py` (Level 4, fungsi `check_pipeline`).

### Tahap 4 — Pelaksanaan Eksperimen

Seluruh 90 eksperimen dijalankan dengan perintah `experiments/run_batch.py --num_clients 50 --clients_per_round 5 --rounds 100 --seeds 42 123 456 789 1024 --system_hetero`. Setiap eksperimen menyimpan konfigurasi, metrik per ronde, catatan partisipasi klien, profil perangkat, dan *log* pelatihan, sehingga setiap run dapat direproduksi dan dianalisis ulang tanpa menjalankan ulang eksperimen.

> **Bukti.** Kode: `experiments/run_batch.py` (`run_batch`) memanggil `experiments/run_single.py:294` (`run_experiment`). Berkas keluaran per eksperimen di `results_system/<strategi>_<dataset>_a<α>_s<seed>_n50/`: `config.json`, `metrics_per_round.json`, `participation_log.json`, `device_profiles.json`, `final_metrics.json`.

### Tahap 5 — Analisis dan Evaluasi

Hasil eksperimen dievaluasi menggunakan metrik pada Subbab 2.4.1 dan dianalisis dengan teknik pada Subbab 2.4.2. Analisis RM1 dan RM2 dilakukan per dataset, sedangkan analisis RM3 menggabungkan kedua dataset untuk menguji konsistensi pola.

### Tahap 6 — Penarikan Kesimpulan

Hasil analisis digunakan untuk menjawab ketiga rumusan masalah (keterkaitannya disajikan pada Tabel 2.6): pengaruh strategi seleksi (RM1), pengaruh tingkat *label skew* terhadap *trade-off* akurasi–*fairness* (RM2), dan konsistensi pola tersebut antara MNIST dan CIFAR-10 (RM3). Kesimpulan dirumuskan beserta keterbatasan dan saran penelitian lanjutan.

---

## 2.4 Tahapan Evaluasi dan Analisis

### 2.4.1 Metrik Evaluasi

Metrik dikelompokkan ke dalam tiga dimensi: performa model, efisiensi waktu, dan keadilan (*fairness*). Keadilan dibedakan menjadi keadilan akurasi dan keadilan partisipasi karena keduanya mengukur aspek berbeda.

**Tabel 2.5** Ringkasan metrik evaluasi

| Kode | Metrik | Dimensi | Arah lebih baik | Peran |
|---|---|---|---|---|
| A1 | Akurasi global | Performa | ↑ | Utama |
| A_auc | Rata-rata akurasi sepanjang ronde | Performa | ↑ | Pendukung |
| A2 | Ronde menuju target | Performa | ↓ | Deskriptif |
| T | Waktu menuju target (simulasi) | Efisiensi waktu | ↓ | Utama |
| B1 | Simpangan baku akurasi antarklien | Keadilan akurasi | ↓ | Utama |
| B2 | Koefisien Gini akurasi antarklien | Keadilan akurasi | ↓ | Konfirmasi B1 |
| B3 | Simpangan baku partisipasi | Keadilan partisipasi | ↓ | Utama |
| B4 | *Jain's Fairness Index* berbobot kualitas | Keadilan seleksi | ↑ | Utama |

#### A. Metrik performa

**A1 — Akurasi global.** Akurasi model global pada data uji terpusat setelah ronde terakhir:

$$
\mathrm{A1} = \frac{1}{|D_{uji}|} \sum_{(x,y) \in D_{uji}} \mathbb{1}\left[\hat{y}(x; w_T) = y\right] \times 100\% \tag{2.14}
$$

> **Bukti.** Kode: `src/metrics/evaluator.py:36` (`compute_global_accuracy`), perbandingan prediksi di baris 67; dipanggil di baris 471 (`compute_all_metrics`). Referensi: definisi akurasi klasifikasi standar.

**A_auc — Rata-rata akurasi sepanjang ronde.** $\frac{1}{T}\sum_{t=1}^{T}\mathrm{Acc}(w_t)$; mencerminkan kecepatan konvergensi per ronde dan tetap terdefinisi walau target tidak tercapai.

> **Bukti.** Kode: `experiments/analyze_results.py:147` (`compute_robust_metrics`), baris 165. Referensi: metrik pendukung yang diusulkan peneliti; tidak berasal dari paper rujukan.

**A2 — Ronde menuju target.** Ronde pertama ketika akurasi global ≥ target (MNIST 85%, CIFAR-10 70%). Tidak terdefinisi bila target tidak tercapai, sehingga hanya dilaporkan deskriptif.

> **Bukti.** Kode: `src/metrics/evaluator.py:73` (`compute_rounds_to_target`); target di baris 467. Referensi: proposal penelitian.

#### B. Metrik efisiensi waktu

**T — Waktu menuju target.** Waktu simulasi kumulatif (Pers. 2.13) hingga akurasi pertama kali mencapai target:

$$
\mathrm{T} = \sum_{u=1}^{\mathrm{A2}} \tau_u \tag{2.15}
$$

Sebagai pelengkap dilaporkan juga total waktu simulasi seluruh *T* ronde.

> **Bukti.** Kode: `experiments/run_single.py:522` (`compute_simulated_time_metrics`): durasi per ronde di baris 544, kumulatif di baris 547, waktu menuju target di baris 551. Disimpan sebagai `A2_time_to_target_seconds` dan `sim_total_time_seconds` di `final_metrics.json`. Referensi: *time-to-accuracy*, metrik evaluasi utama Oort (Lai dkk., 2021, §2.2 dan §7).

#### C. Metrik keadilan akurasi

Akurasi per klien $a_i$ diperoleh dengan mengevaluasi model global setelah ronde terakhir pada **data latih lokal** setiap klien, untuk seluruh 50 klien.

> **Bukti.** Kode: `src/client/fl_client.py:226` (`FLClient.evaluate`) mengevaluasi `self.trainloader` (baris 253), yaitu data latih lokal. Diterapkan ke seluruh klien melalui `fraction_evaluate=1.0` (`experiments/run_single.py:139`). Partisi tidak menyediakan data uji lokal terpisah; ini dicatat sebagai batasan (Subbab 2.5).

**B1 — Simpangan baku akurasi antarklien:**

$$
\mathrm{B1} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(a_i - \bar{a})^2} \tag{2.16}
$$

> **Bukti.** Kode: `src/metrics/evaluator.py:102` (`compute_accuracy_variance`), baris 124 `np.std(...)` (simpangan baku populasi). Catatan: nama fungsinya *variance*, tetapi yang dihitung adalah **simpangan baku**, bukan varians. Referensi: metrik dispersi akurasi antarklien yang lazim pada fairness FL (Li dkk., 2020).

**B2 — Koefisien Gini akurasi.** Dengan $a_{(1)} \le \dots \le a_{(N)}$ akurasi terurut:

$$
\mathrm{B2} = \frac{2\sum_{i=1}^{N} i \, a_{(i)} - (N+1)\sum_{i=1}^{N} a_{(i)}}{N \sum_{i=1}^{N} a_{(i)}} \tag{2.17}
$$

> **Bukti.** Kode: `src/metrics/evaluator.py:127` (`compute_gini_coefficient`), baris 161. Referensi: koefisien Gini (Gini, 1912), bentuk terurut yang setara dengan rata-rata selisih absolut. Contoh di *docstring*: `[0,0,0,1]` → 0,75.

B1 dan B2 juga dihitung sebagai rata-rata lima ronde terakhir sebagai uji ketahanan.

> **Bukti.** Kode: `experiments/analyze_results.py:147` (`compute_robust_metrics`), `LAST_K_ROUNDS = 5` di baris 65.

#### D. Metrik keadilan partisipasi

Misalkan $y_i$ jumlah ronde klien *i* terpilih selama *T* ronde, dengan rata-rata $\bar{y} = Tm/N = 10$.

**B3 — Simpangan baku partisipasi:**

$$
\mathrm{B3} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i - \bar{y})^2} \tag{2.18}
$$

Sebagai acuan, seleksi acak seragam menghasilkan $y_i \sim \mathrm{Binomial}(T, m/N)$ dengan simpangan baku teoretis $\sqrt{100 \times 0{,}1 \times 0{,}9} = 3{,}0$.

> **Bukti.** Kode: `src/metrics/evaluator.py:165` (`compute_participation_fairness`), baris 189. Klien yang tidak pernah terpilih tetap dihitung dengan nilai 0 (`experiments/run_single.py`, `final_participation.setdefault(str(i), 0)`). Referensi: varians distribusi Binomial *np*(1 − *p*).

**B4 — *Jain's Fairness Index* berbobot kualitas.** Karena FairFedCS mengejar keadilan relatif terhadap kualitas klien, digunakan pula metrik evaluasi pada paper FairFedCS:

$$
\mathrm{B4} = \frac{\left(\sum_{i=1}^{N} y_i/z_i\right)^2}{N\sum_{i=1}^{N}(y_i/z_i)^2} \tag{2.19}
$$

dengan $z_i = n_{class,i} \times (1 - p_{noisy,i})$ yang dinormalisasi *min-max* ke [0,5; 1]. Karena tidak ada *label noise* ($p_{noisy,i} = 0$), kualitas klien direpresentasikan oleh jumlah kelas yang dimilikinya. B4 bernilai antara 1/*N* dan 1; semakin tinggi semakin adil. Sebagai pendukung dihitung korelasi Spearman antara $y_i$ dan $n_{class,i}$.

> **Bukti.** Kode: `src/metrics/evaluator.py:192` (`compute_jain_fairness_index`), pembobotan $y_i/z_i$ di baris 239, Pers. 2.19 di baris 243. Kualitas klien di baris 246 (`client_quality_from_partition`), normalisasi di baris 269. Agregasi per run di `experiments/analyze_results.py:177` (`compute_jfi_metrics`). Korelasi Spearman di `notebooks/analysis.ipynb`, cell **12B**. Pengujian: `tests/test_system_heterogeneity.py` (kelas `TestJainFairnessIndex`). Referensi: Jain dkk. (1984); bentuk berbobot dan protokol kualitas dari Shi dkk. (2023), Pers. (15) dan §4.3. Penggunaan jumlah kelas sebagai proksi kualitas tanpa *noise* adalah **adaptasi peneliti**.
>
> *Catatan:* JFI tanpa bobot tidak dilaporkan terpisah karena dengan $\bar{y}$ konstan nilainya hanya transformasi dari B3, yaitu $1/(1 + (\mathrm{B3}/\bar{y})^2)$. Hal ini terverifikasi pada 90 hasil eksperimen (selisih < 10⁻⁷).

### 2.4.2 Teknik Analisis Data

Analisis dilakukan dalam enam langkah yang disusun mengikuti ketiga rumusan masalah. Langkah 1–4 menjawab RM1 dan RM2 dengan menganalisis setiap dataset secara terpisah. Langkah 5 menjawab RM3 dengan menggabungkan kedua dataset. Langkah 6 merupakan analisis pendukung. Tingkat signifikansi yang digunakan pada seluruh uji adalah 0,05.

**Langkah 1 — Statistik deskriptif.** Setiap metrik dilaporkan sebagai rata-rata ± simpangan baku dari lima *seed* untuk setiap kombinasi strategi, α, dan dataset, disertai interval kepercayaan 95% berbasis distribusi *t*:

$$
\bar{x} \pm t_{0{,}975;\,n-1} \frac{s}{\sqrt{n}}, \qquad n = 5,\; t_{0{,}975;\,4} = 2{,}776 \tag{2.20}
$$

dengan $\bar{x}$ rata-rata dan *s* simpangan baku antar-*seed*. Hasil juga divisualisasikan dalam bentuk kurva akurasi per ronde, kurva akurasi terhadap waktu simulasi, dan sebaran hasil antar-*seed*.

> **Bukti.** Kode: rata-rata ± simpangan baku di `experiments/analyze_results.py:209` (`build_summary_table`), keluaran `results_system/analysis_n50/summary_table.csv`. Interval kepercayaan di `experiments/analysis_extra.py:103` (`descriptive`), keluaran `notebooks/figures/results_system_n50/extra_descriptive_ci.csv`. Visualisasi di `notebooks/analysis.ipynb`. Referensi: interval kepercayaan berbasis distribusi *t* (Student, 1908).

**Langkah 2 — ANOVA dua arah per dataset (RM1, RM2).** Pengaruh strategi, α, dan interaksinya diuji dengan *two-way* ANOVA (Fisher, 1925) secara terpisah untuk setiap dataset, dengan strategi dan α sebagai faktor antar-subjek. Dengan 3 × 3 sel dan 5 replikasi, derajat bebasnya adalah F(2, 36) untuk efek strategi dan α serta F(4, 36) untuk interaksi. Efek utama strategi menjawab RM1; efek utama α dan interaksi strategi × α menjawab RM2. Apabila interaksi signifikan, efek utama strategi tidak ditafsirkan secara terpisah, melainkan dianalisis lebih lanjut per nilai α pada Langkah 4. Besar efek dilaporkan dengan *partial eta squared*:

$$
\eta_p^2 = \frac{SS_{efek}}{SS_{efek} + SS_{galat}} \tag{2.21}
$$

dengan interpretasi 0,01 (kecil), 0,06 (sedang), dan 0,14 (besar) (Cohen, 1988). Uji diterapkan pada A1, A_auc, B1, B2, B1_lastK, B3, B4, dan total waktu simulasi. A2 dan T tidak diuji dengan ANOVA karena tidak terdefinisi pada run yang tidak mencapai target.

> **Bukti.** Kode: `src/metrics/evaluator.py:329` (`run_two_way_anova`), memanggil `pingouin.anova(..., between=["strategy","alpha"], detailed=True)` di baris 377; diterapkan per dataset di `experiments/analyze_results.py:289` (`run_all_anovas`). Versi lengkap beserta derajat bebas dan uji asumsi di `experiments/analysis_extra.py:120` (`anova_two_way`), keluaran `extra_anova_two_way.csv`. η²p berasal dari kolom `np2` keluaran pingouin. Referensi: Fisher (1925); Cohen (1988); Vallat (2018).

**Langkah 3 — Uji asumsi ANOVA.** Normalitas diuji dengan Shapiro–Wilk (Shapiro & Wilk, 1965) pada **residual** ANOVA, yaitu selisih setiap observasi dengan rata-rata selnya, bukan pada data mentah. Homogenitas varians antar sel diuji dengan Levene (Levene, 1960). Karena replikasi per sel kecil (*n* = 5), apabila salah satu asumsi dilanggar, kesimpulan ANOVA wajib dikonfirmasi dengan uji non-parametrik pada Langkah 4.

> **Bukti.** Kode: `experiments/analysis_extra.py:120` (`anova_two_way`): residual dihitung sebagai `metric − rata-rata sel`, lalu `scipy.stats.shapiro` dan `scipy.stats.levene`; keluaran kolom `shapiro_resid_p` dan `levene_cells_p` di `extra_anova_two_way.csv`. Versi di notebook: `notebooks/analysis.ipynb`, cell ANOVA section 9. Referensi: Shapiro & Wilk (1965); Levene (1960).

**Langkah 4 — Uji non-parametrik per sel dan uji lanjut (RM1).** Untuk setiap kombinasi dataset dan α, pengaruh strategi diuji dengan Kruskal–Wallis (Kruskal & Wallis, 1952), yaitu H(2). Apabila signifikan, dilakukan uji pasangan Mann–Whitney *U* dua sisi (Mann & Whitney, 1947) untuk ketiga pasangan strategi (Random–Oort, Random–FairFedCS, Oort–FairFedCS). Untuk mengendalikan peluang kesalahan tipe I akibat tiga perbandingan, nilai *p* disesuaikan dengan koreksi Holm (Holm, 1979):

$$
p^{Holm}_{(k)} = \max_{j \le k} \left\{ \min\left[1,\; (K - j + 1)\, p_{(j)}\right] \right\} \tag{2.22}
$$

dengan $p_{(1)} \le \dots \le p_{(K)}$ nilai *p* terurut dan *K* = 3 jumlah perbandingan. Uji yang sama diterapkan pada metrik T (waktu menuju target); sel yang targetnya tidak tercapai oleh strategi mana pun dilaporkan sebagai "tidak tercapai" dan tidak diuji. Dengan *n* = 5 per kelompok, nilai *p* dua sisi terkecil yang mungkin pada uji Mann–Whitney adalah 0,0079.

> **Bukti.** Kode: `experiments/analysis_extra.py:141` (`kruskal_posthoc`) dengan `scipy.stats.kruskal` dan `scipy.stats.mannwhitneyu(..., alternative="two-sided")`; koreksi Holm di baris 78 (`holm`). Keluaran `extra_kruskal_mannwhitney_holm.csv` dan `extra_time_to_target_mannwhitney_holm.csv`. Kruskal–Wallis juga tersedia di `notebooks/analysis.ipynb` (keluaran `kruskal_wallis.csv`). Referensi: Kruskal & Wallis (1952); Mann & Whitney (1947); Holm (1979).

**Langkah 5 — Uji konsistensi lintas dataset (RM3).** RM3 menanyakan apakah **pola** akurasi global dan *fairness* per-klien pada ketiga strategi sepanjang α sama antara MNIST dan CIFAR-10, bukan apakah nilai absolutnya sama. Akurasi global diwakili A1 (pendukung: A_auc) dan *fairness* per-klien diwakili B1 (pendukung: B1_lastK). B3 dan B4 disertakan sebagai pembanding *fairness* partisipasi. Konsistensi dinilai dengan tiga analisis yang saling melengkapi.

*(a) ANOVA tiga arah.* Data kedua dataset (90 run) digabung dan dianalisis dengan ANOVA tiga arah, dengan faktor strategi × α × dataset. Karena skala akurasi kedua dataset sangat berbeda (MNIST ±99%, CIFAR-10 ±52–73%), setiap metrik terlebih dahulu distandarkan per dataset dengan *z-score*:

$$
z = \frac{x - \bar{x}_{dataset}}{s_{dataset}} \tag{2.23}
$$

Tanpa standardisasi, efek dataset akan mendominasi dan interaksi dengan dataset akan mencerminkan perbedaan skala, bukan perbedaan pola. Akibat standardisasi, efek utama dataset bernilai nol dan tidak ditafsirkan. Konsistensi dinilai dari tiga interaksi:
- **strategi × dataset**, F(2, 72): apakah pengaruh strategi berbeda antar dataset;
- **strategi × α × dataset**, F(4, 72): apakah pola strategi sepanjang α berbeda antar dataset;
- **α × dataset**, F(2, 72): apakah pengaruh *label skew* berbeda antar dataset.

Interaksi yang tidak signifikan dengan η²p kecil (< 0,06) ditafsirkan sebagai **tidak ada bukti perbedaan pola**, bukan sebagai bukti bahwa pola identik. Sebagai uji ketahanan terhadap pelanggaran asumsi normalitas, analisis diulang dengan transformasi peringkat (*rank*) per dataset sebagai pengganti *z-score* (Conover & Iman, 1981).

*(b) Kesamaan urutan strategi.* Untuk setiap nilai α, urutan ketiga strategi berdasarkan rata-rata metrik dibandingkan antara MNIST dan CIFAR-10, lalu dihitung berapa dari tiga nilai α yang urutannya sama. Urutan yang berbeda pada metrik yang perbedaan antarstrateginya tidak signifikan (Langkah 4) ditafsirkan sebagai variasi acak, bukan inkonsistensi.

*(c) Korelasi peringkat Kendall.* Kesamaan pola dikuantifikasi dengan koefisien Kendall τ (Kendall, 1938) antara sembilan rata-rata sel (strategi × α) MNIST dan sembilan sel CIFAR-10. Karena τ pada sembilan sel dapat bernilai tinggi hanya karena pengaruh α yang kuat dan searah di kedua dataset, dihitung pula τ di dalam setiap nilai α (antara tiga strategi), yang hanya mengukur kesamaan urutan strategi.

> **Bukti.** Kode: (a) `experiments/analysis_extra.py:171` (`three_way`), dengan *z-score* atau *rank* per dataset lalu `pingouin.anova(..., between=["strategy","alpha","dataset"])`, keluaran `extra_rm3_three_way_anova.csv`. (b) baris 188 (`ordering`), keluaran `extra_rm3_strategy_ordering.csv`. (c) baris 202 (`kendall`), memakai `scipy.stats.kendalltau`, keluaran `extra_rm3_kendall_tau.csv`. Referensi: ANOVA faktorial (Fisher, 1925); *rank transformation* (Conover & Iman, 1981); Kendall (1938).

**Langkah 6 — Analisis pendukung.** Dua analisis pendukung dilakukan untuk memperjelas interpretasi.

*(a) Korelasi akurasi–keadilan (RM2).* Ada atau tidaknya *trade-off* antara akurasi global dan *fairness* per-klien diuji dengan korelasi Spearman (Spearman, 1904) antara A1 dan B1 pada seluruh run setiap dataset. Korelasi negatif berarti akurasi tinggi disertai ketimpangan rendah, sehingga **tidak** terjadi *trade-off*. Korelasi Spearman antara jumlah partisipasi dan kualitas klien juga digunakan untuk menjelaskan perilaku FairFedCS (Subbab 2.4.1, metrik B4).

*(b) *Pareto frontier* (RM2, pendukung RM3).* Keseimbangan akurasi–keadilan setiap strategi dianalisis dengan *Pareto frontier* per kombinasi dataset dan α, berdasarkan nilai rata-rata. Strategi *A* mendominasi *B* bila A1 milik *A* ≥ A1 milik *B* dan nilai keadilan *A* ≤ *B* (B2 sebagai acuan utama; B1 dan B3 sebagai pembanding), dengan minimal satu perbandingan strik. Strategi yang tidak didominasi berada pada *Pareto frontier*. Kesamaan strategi Pareto-optimal pada setiap α antara kedua dataset digunakan sebagai bukti pendukung RM3. Karena dihitung dari rata-rata tanpa memperhitungkan variasi antar-*seed*, dominasi dengan selisih yang lebih kecil daripada simpangan baku antar-*seed* tidak ditafsirkan secara kuat.

> **Bukti.** Kode: (a) korelasi A1–B1 di `experiments/analysis_extra.py:222` (`accuracy_fairness_correlation`) dengan `scipy.stats.spearmanr`, keluaran `extra_rm2_spearman_A1_B1.csv`; korelasi partisipasi–kualitas di `notebooks/analysis.ipynb`, cell 12B, keluaran `spearman_participation_quality.csv`. (b) `experiments/analyze_results.py:236` (`build_pareto_frontier`): pengelompokan per (dataset, α) di baris 269, uji dominasi di baris 275; keluaran `pareto_data.csv`, `pareto_data_robust.csv`, `fairness_threshold_summary*.csv`. Varian multi-metrik di `notebooks/analysis.ipynb`, section 10. Referensi: Spearman (1904); optimalitas Pareto (Pareto, 1906).

**Catatan daya uji.** Dengan *n* = 5 per sel, daya uji untuk mendeteksi efek kecil, terutama interaksi, terbatas. Koreksi Holm hanya diterapkan pada perbandingan pasangan di dalam setiap sel, bukan lintas metrik dan sel, sehingga hasil dengan *p* di sekitar 0,05 dibaca sebagai indikasi, bukan bukti kuat. Selain itu, ketiga strategi pada *seed* yang sama memakai partisi data yang identik, tetapi analisis memperlakukan observasi sebagai independen. Hal ini membuat uji sedikit lebih konservatif.

> **Reproduksi.** Seluruh uji pada Langkah 1–6 dapat diulang dengan `python experiments/analyze_results.py` dan `python experiments/analysis_extra.py`, lalu menjalankan `notebooks/analysis.ipynb`.

**Tabel 2.6** Keterkaitan rumusan masalah, metrik, dan teknik analisis

| Rumusan masalah | Metrik | Teknik analisis |
|---|---|---|
| **RM1**: Pengaruh strategi seleksi terhadap akurasi global dan *fairness* antarklien pada berbagai tingkat *label skew* | A1, A_auc, T, B1, B3, B4 | ANOVA dua arah (efek strategi) + η²p; uji asumsi; Kruskal–Wallis per sel; Mann–Whitney + koreksi Holm (termasuk T) |
| **RM2**: Pengaruh tingkat *label skew* terhadap *trade-off* akurasi–*fairness* per-klien dan signifikansinya | A1, B1, B2, B1_lastK, B3 terhadap α | ANOVA dua arah (efek α dan interaksi strategi × α) + η²p; korelasi Spearman A1–B1; *Pareto frontier* |
| **RM3**: Konsistensi pola akurasi global dan *fairness* per-klien pada ketiga strategi lintas MNIST dan CIFAR-10 sepanjang α | A1, B1 (utama); A_auc, B1_lastK (pendukung); B3, B4 (pembanding) | ANOVA tiga arah (strategi × α × dataset) dengan *z-score* dan *rank*; kesamaan urutan strategi per α; Kendall τ; *Pareto frontier* (pendukung) |

---

## 2.5 Batasan Metode

1. Heterogenitas perangkat dan waktu pelatihan merupakan **hasil simulasi** dengan asumsi distribusi log-normal; waktu simulasi tidak mencakup biaya komputasi server.
2. Akurasi per klien (B1, B2) diukur pada **data latih lokal**.
3. Pembatasan partisipasi Oort (maksimal 10 kali) **tidak diaktifkan**.
4. Inisialisasi reputasi FairFedCS $a_i = b_i = 1$, sedangkan paper menggunakan $a_i = b_i = 0$.
5. Tidak ada **label noise**, sehingga skenario klien berkualitas rendah yang menjadi fokus evaluasi FairFedCS tidak diuji; kualitas klien pada B4 diproksikan oleh jumlah kelas.
6. Partisi Dirichlet menghasilkan *label skew* sekaligus *quantity skew*.
7. Lima *seed* per kombinasi membatasi daya uji untuk efek kecil.
8. Satu konfigurasi skala (*N* = 50, *m* = 5).
9. Asumsi normalitas ANOVA tidak terpenuhi untuk sebagian metrik, sehingga kesimpulan dikonfirmasi dengan uji non-parametrik. Koreksi perbandingan ganda (Holm) hanya diterapkan di dalam setiap sel.
10. Ketiga strategi pada *seed* yang sama memakai partisi data identik, tetapi analisis memperlakukan observasi sebagai independen, sehingga uji sedikit lebih konservatif.
11. Konsistensi lintas dataset (RM3) hanya diuji pada dua dataset. Kesimpulan "tidak ada bukti perbedaan pola" tidak setara dengan bukti bahwa pola identik.

---

## Daftar Pustaka (referensi Bab II)

Beutel, D. J., Topal, T., Mathur, A., Qiu, X., Fernandez-Marques, J., Gao, Y., Sani, L., Li, K. H., Parcollet, T., de Gusmão, P. P. B., & Lane, N. D. (2020). Flower: A friendly federated learning research framework. *arXiv:2007.14390*.

Cohen, J. (1988). *Statistical power analysis for the behavioral sciences* (2nd ed.). Lawrence Erlbaum Associates.

Conover, W. J., & Iman, R. L. (1981). Rank transformations as a bridge between parametric and nonparametric statistics. *The American Statistician, 35*(3), 124–129.

Fisher, R. A. (1925). *Statistical methods for research workers*. Oliver and Boyd.

Gini, C. (1912). *Variabilità e mutabilità*. Tipografia di Paolo Cuppini.

Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics, 6*(2), 65–70.

Hsu, T. M. H., Qi, H., & Brown, M. (2019). Measuring the effects of non-identical data distribution for federated visual classification. *arXiv:1909.06335*.

Jain, R., Chiu, D.-M., & Hawe, W. R. (1984). *A quantitative measure of fairness and discrimination for resource allocation in shared computer systems* (DEC-TR-301). Digital Equipment Corporation.

Jøsang, A., & Ismail, R. (2002). The beta reputation system. *Proceedings of the 15th Bled Electronic Commerce Conference*.

Kendall, M. G. (1938). A new measure of rank correlation. *Biometrika, 30*(1–2), 81–93.

Krizhevsky, A. (2009). *Learning multiple layers of features from tiny images* (Technical Report). University of Toronto.

Kruskal, W. H., & Wallis, W. A. (1952). Use of ranks in one-criterion variance analysis. *Journal of the American Statistical Association, 47*(260), 583–621.

Lai, F., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2021). Oort: Efficient federated learning via guided participant selection. *Proceedings of the 15th USENIX Symposium on Operating Systems Design and Implementation (OSDI)*, 19–35.

Lai, F., Dai, Y., Singapuram, S. S., Liu, J., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2022). FedScale: Benchmarking model and system performance of federated learning at scale. *Proceedings of the 39th International Conference on Machine Learning (ICML)*.

LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. *Proceedings of the IEEE, 86*(11), 2278–2324.

Levene, H. (1960). Robust tests for equality of variances. Dalam I. Olkin (Ed.), *Contributions to Probability and Statistics* (hlm. 278–292). Stanford University Press.

Li, Q., Diao, Y., Chen, Q., & He, B. (2022). Federated learning on non-IID data silos: An experimental study. *Proceedings of the 38th IEEE International Conference on Data Engineering (ICDE)*, 965–978.

Li, T., Sanjabi, M., Beirami, A., & Smith, V. (2020). Fair resource allocation in federated learning. *International Conference on Learning Representations (ICLR)*.

Liu, Z., Chen, Y., Yu, H., Liu, Y., & Cui, L. (2022). GTG-Shapley: Efficient and accurate participant contribution evaluation in federated learning. *ACM Transactions on Intelligent Systems and Technology, 13*(4).

Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is stochastically larger than the other. *The Annals of Mathematical Statistics, 18*(1), 50–60.

McMahan, B., Moore, E., Ramage, D., Hampson, S., & y Arcas, B. A. (2017). Communication-efficient learning of deep networks from decentralized data. *Proceedings of the 20th International Conference on Artificial Intelligence and Statistics (AISTATS)*, 1273–1282.

Pareto, V. (1906). *Manuale di economia politica*. Società Editrice Libraria.

Shapiro, S. S., & Wilk, M. B. (1965). An analysis of variance test for normality (complete samples). *Biometrika, 52*(3–4), 591–611.

Shapley, L. S. (1953). A value for n-person games. Dalam H. W. Kuhn & A. W. Tucker (Ed.), *Contributions to the Theory of Games II* (hlm. 307–317). Princeton University Press.

Shi, Y., Liu, Z., Shi, Z., & Yu, H. (2023). Fairness-aware client selection for federated learning. *2023 IEEE International Conference on Multimedia and Expo (ICME)*.

Spearman, C. (1904). The proof and measurement of association between two things. *The American Journal of Psychology, 15*(1), 72–101.

Student. (1908). The probable error of a mean. *Biometrika, 6*(1), 1–25.

Vallat, R. (2018). Pingouin: Statistics in Python. *Journal of Open Source Software, 3*(31), 1026.

---

> **Catatan untuk penulis (hapus sebelum dikumpulkan):**
> 1. Lengkapi bagian bertanda [ ... ] di 2.1 dan 2.2.1.
> 2. **Rumus dan nomor persamaan pada Lai dkk. (2021) dan Shi dkk. (2023) sudah dicocokkan langsung dengan PDF paper** yang ada di folder proyek. Detail bibliografi lain (penulis lengkap, nomor halaman) ditulis dari ingatan dan **perlu dicek ulang** ke sumber aslinya, terutama Beutel dkk. (2020), Lai dkk. (2022), Liu dkk. (2022), Li dkk. (2020), Jøsang & Ismail (2002), Levene (1960), dan Gini (1912).
> 3. Tentukan sikap terhadap ketidaksesuaian inisialisasi reputasi FairFedCS (Batasan no. 4): cukup dicantumkan sebagai batasan, atau kode diperbaiki lalu 30 eksperimen FairFedCS dijalankan ulang.
> 4. Rumusan masalah di Bab I (`skripsi.md`, RM3 dan Tujuan 3) perlu diganti dengan RM3 baru agar sesuai dengan Subbab 2.4.2 Langkah 5 dan Tabel 2.6.
> 5. Nomor baris mengacu pada *commit* `917f66d` dan `experiments/analysis_extra.py`; perbarui bila kode berubah. Commit `experiments/analysis_extra.py` agar buktinya dapat ditelusuri.
> 6. Detail bibliografi metode statistik yang baru ditambahkan (Conover & Iman, 1981; Holm, 1979; Kendall, 1938; Spearman, 1904; Student, 1908) ditulis dari ingatan dan perlu dicek ulang ke sumber aslinya.
