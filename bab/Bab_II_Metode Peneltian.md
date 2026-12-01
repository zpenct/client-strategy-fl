# Catatan Revisi Bab II (hapus bagian ini sebelum naskah dikumpulkan)

Sumber awal: `Bab 2 - Draft Hasil - Fayzul Haq.md` (tidak diubah). Bab ini tidak lagi merujuk lampiran selain kode sumber.

**Tabel R.2** Daftar perubahan (revisi 4 November 2026, penyederhanaan metrik dan analisis)

| No. | Perubahan | Alasan atau catatan |
|---|---|---|
| 1 | Metrik dibagi tiga peran: **utama** (A1, A_auc, T, B1, B3), **pendukung** (B4), dan **pelengkap** (A2 di samping T, B2 di samping B1, B1_lastK sebagai uji ketahanan). Lihat Tabel 2.2 | Setiap metrik utama langsung menjawab rumusan masalah. Metrik pelengkap tetap dilaporkan, tetapi tidak dianalisis tersendiri |
| 2 | Total waktu simulasi dihapus dari metrik | Efisiensi sudah diwakili T. Sel yang targetnya tidak tercapai diwakili A_auc |
| 3 | ANOVA dua arah hanya diterapkan pada A1, A_auc, B1, B3, dan B4. B1_lastK dianalisis hanya untuk memeriksa ketahanan efek pada B1 | Sebelumnya ANOVA diterapkan pada delapan metrik |
| 4 | Kendall τ dihapus. Konsistensi pengaruh α dinilai dari interaksi α × dataset pada ANOVA tiga arah, dan kesamaan urutan strategi dinilai dari tabel urutan | τ sembilan sel bias oleh tren α, sedangkan τ per α hanya membandingkan tiga strategi sehingga isinya sama dengan tabel urutan |
| 5 | *Pareto frontier* memakai A1 vs B1 (sebelumnya A1 vs B2) dan hanya menjadi analisis pendukung RM2. Pareto tidak lagi dipakai untuk RM3 | Konsisten dengan metrik utama. Hasilnya sama dengan versi B2, kecuali MNIST α = 1,0 (Oort ikut optimal karena selisihnya sangat kecil). **Tabel Pareto di Bab III perlu disesuaikan** |
| 6 | Korelasi Spearman jumlah partisipasi–kualitas klien dihapus dari rencana analisis | Bersifat penjelas perilaku FairFedCS. Bila perlu, cukup disebut deskriptif di pembahasan Bab III |
| 7 | Tabel perangkat lunak (Tabel 2.1), arsitektur CNN (Tabel 2.4), dan cakupan *unit test* dikembalikan ke badan bab. `LAMPIRAN_Bab_II.md` dihapus | Lampiran skripsi hanya berisi kode sumber |
| 8 | Penomoran tabel berubah: 2.1 perangkat lunak, 2.2 variabel, 2.3 partisi, 2.4 arsitektur CNN, 2.5 konfigurasi, 2.6 keterkaitan rumusan masalah | Akibat poin 7 |

**Tabel R.1** Daftar perubahan (revisi 1 November 2026, berdasarkan review kedua). Poin 6 dibatalkan oleh Tabel R.2 poin 7.

| No. | Masukan review | Tindakan | Alasan atau catatan |
|---|---|---|---|
| 1 | Uraian mekanisme Oort dan FairFedCS terlalu rinci | Mekanisme diringkas menjadi satu-dua kalimat per strategi. Yang diuraikan rinci hanya penyesuaian terhadap paper | Kalimat ringkas tetap diperlukan agar istilah dalam uraian penyesuaian (*pacer*, reputasi, *Shapley Value*) dapat dipahami |
| 2 | Terlalu banyak persamaan standar | Persamaan interval kepercayaan, η²p, Holm, dan akurasi (A1) dihapus dan diganti penyebutan dengan rujukan. Persamaan distribusi log-normal dipindah ke Tabel 2.3. Persamaan A_auc diganti definisi verbal. Persamaan berkurang dari 15 menjadi 9 | Prinsip yang dipakai konsisten: **persamaan hanya untuk perhitungan yang didefinisikan atau dimodifikasi dalam penelitian ini**, sedangkan uji dan rumus baku cukup dirujuk. Ketidakkonsistenan (Holm bernomor, Kruskal–Wallis tidak) hilang |
| 3 | Tabel 2.2, 2.6, dan 2.7 tumpang tindih | Tabel variabel dan tabel metrik digabung menjadi Tabel 2.1. Tabel keterkaitan rumusan masalah dipertahankan (sekarang Tabel 2.4) | Tabel 2.4 memiliki fungsi yang berbeda, yaitu rencana analisis per rumusan masalah. Kolom metriknya hanya merujuk kode metrik, tidak mengulang definisi |
| 4 | Interpretasi Tabel 2.3 bernuansa hasil | Dipangkas menjadi dua kalimat: partisi menghasilkan *label skew* sesuai rancangan dan tidak ada data yang hilang | Uraian rinci (proporsi kelas dominan, klien terkecil, dan seterusnya) **diusulkan masuk Bab III** bila diperlukan |
| 5 | *N*, *m*, *T* dan parameter Oort diulang di prosa dan tabel | *N*, *m*, *T* hanya di Subbab 2.3.2 (beserta alasannya). Tabel 2.3 hanya memuat parameter yang mengikuti paper atau ditetapkan tanpa perlu penjelasan. Parameter yang disesuaikan dari paper hanya diuraikan di prosa | Satu tempat utama untuk setiap nilai |
| 6 | Tabel perangkat lunak, arsitektur CNN, dan rincian validasi dipindah ke lampiran | Dipindah ke Lampiran A, B, dan C. Di badan teks hanya tersisa ringkasan satu kalimat | Ringkasan arsitektur dan jumlah parameter tetap dicantumkan karena dipakai untuk menghitung ukuran model *M* |
| 7 | Konsistensi jumlah parameter dan ukuran model | Ditambahkan kalimat cara menghitung *M*: jumlah parameter × 4 *byte* (*float32*) ÷ 10⁶ | Sudah dicek ke kode: 184.586 × 4 / 10⁶ = 0,74 MB dan 1.070.986 × 4 / 10⁶ = 4,28 MB |

**Tabel R.3** Daftar tangkapan layar kode (Gambar 2.2 dan 2.4–2.11 sudah dipasang di badan bab; yang bertanda "opsional" belum)

| Gambar | Paragraf | File | Baris | Yang terlihat |
|---|---|---|---|---|
| 2.2 | 2.4.1 Partisi Dirichlet | `src/data/partitioner.py` | 221–235 | Sampel Dirichlet per kelas, pembulatan ke bawah, sisa dibagi bergiliran, potong indeks per klien (Pers. 2.1) |
| 2.4 | 2.4.2 Prosedur pelatihan (langkah 3) | `src/client/fl_client.py` | 169–196 | SGD *momentum* 0,9, loop *E* epoch, *forward–backward–step* |
| 2.5 | 2.4.2 Strategi: *random* | `src/strategies/random_strategy.py` | 79–95 | Seleksi acak seragam bawaan FedAvg dan pencatatan partisipasi |
| 2.6 | 2.4.2 Strategi: Oort | `src/strategies/performance_strategy.py` | 385–415 | Pembagian eksploitasi/eksplorasi, *pacer*, filter `max_participation` (dinonaktifkan) |
| 2.7 | 2.4.2 Strategi: FairFedCS | `src/strategies/fairness_strategy.py` | 171–189 | ε = *m*/*N*, CSI = σ·reputasi + antrean, top-*m*, pembaruan antrean |
| 2.8 | 2.4.2 Penyesuaian FairFedCS | `src/strategies/fairness_strategy.py` | 261–289 | Enumerasi 2⁵ subset, *f*(∅) = model global, Shapley eksak 1/*m*, pembaruan *a*ᵢ/*b*ᵢ |
| 2.9 | 2.4.2 Simulasi perangkat | `src/system/device_model.py` | 93–115 | Log-normal *s*ᵢ dan *b*ᵢ dengan *seed* terpisah, Pers. (2.2) dan (2.3) |
| 2.10 | 2.4.3 Efisiensi waktu | `experiments/run_single.py` | 540–557 | Rekonstruksi klien terpilih per ronde, τ_t, kumulatif, T (Pers. 2.4) |
| 2.11 | 2.4.3 Keadilan akurasi | `src/client/fl_client.py` | 244–268 | Evaluasi model global pada `self.trainloader` (data latih lokal) |
| opsional | 2.4.1 Normalisasi dataset | `src/data/partitioner.py` | 86–102 | Nilai normalisasi MNIST dan CIFAR-10 |
| opsional | 2.4.2 Pencatatan data | `experiments/run_single.py` | 504–515 | Penyimpanan `final_metrics.json`, `metrics_per_round.json`, `participation_log.json` |
| opsional | 2.4.4 Konsistensi lintas dataset | `experiments/analysis_extra.py` | 171–179 | *z-score*/peringkat per dataset dan ANOVA tiga arah (Pers. 2.9) |

Saran tangkapan layar:
- tampilkan nomor baris editor;
- gunakan tema terang dengan ukuran huruf yang sama di semua gambar;
- potong tepat pada rentang baris di atas, tanpa *docstring*;
- simpan ke `bab/gambar/` dengan nama yang dirujuk badan bab.

Jangan memotret `SEEDS` di `experiments/run_batch.py` baris 55: nilai bawaannya tiga *seed*, sedangkan eksperimen dijalankan dengan lima *seed* melalui argumen `--seeds`.

Catatan dari revisi sebelumnya yang masih berlaku:
- Gambar 2.1 (`gambar/gambar_2_1_alur_sistem.png`) perlu diperbarui di draw.io:
  - beri label empat blok: Persiapan Data, Eksperimen, Perhitungan Metrik, Analisis;
  - ganti "54 Eksperimen" menjadi "90 Eksperimen";
  - tambahkan kotak "Bangkitkan profil perangkat";
  - ganti "Round ke-x?" menjadi "Ronde < 100?", lalu tukar label panahnya (Ya → kembali ke seleksi klien);
  - pecah kotak evaluasi menjadi "Evaluasi model global pada data uji" dan "Evaluasi per klien pada data latih lokal", lalu tambahkan "Catat partisipasi dan durasi ronde";
  - ubah blok metrik menjadi A1, A_auc, T, B1, B3, B4 (A2 dan B2 boleh ditulis lebih kecil sebagai pelengkap);
  - ubah blok analisis menjadi deskriptif, ANOVA dua arah + uji non-parametrik, Spearman + Pareto, ANOVA tiga arah + urutan strategi;
  - perbaiki ejaan "perfomance" dan "fairnases-aware".
- Label sumbu Gambar 2.3 masih berbahasa Inggris.
- Bagian yang memerlukan data atau keputusan penulis ditandai [ISI: ...]. Rujukan yang belum dicek ke sumber aslinya ditandai [PERLU VERIFIKASI].

---

# BAB II
# METODE PENELITIAN

Bab ini menguraikan tempat dan waktu penelitian, instrumen, rancangan penelitian, serta tahapan penelitian. Tahapan penelitian disusun mengikuti alur sistem eksperimen, yaitu persiapan data, pelaksanaan eksperimen, perhitungan metrik, dan analisis data.

## 2.1 Tempat dan Waktu Penelitian

Penelitian ini dilaksanakan di [ISI: nama lokasi penelitian, mis. Laboratorium ..., Departemen Teknik Informatika, Fakultas Teknik, Universitas Hasanuddin] pada [ISI: bulan dan tahun mulai] hingga [ISI: bulan dan tahun selesai].

## 2.2 Instrumen Penelitian

### 2.2.1 Perangkat Keras

Eksperimen utama dijalankan pada satu komputer di [ISI: nama laboratorium] dengan spesifikasi [ISI: prosesor, jumlah inti, dan kapasitas RAM]. Pelatihan dilakukan sepenuhnya menggunakan CPU, dengan alokasi satu inti CPU untuk setiap klien virtual. Pengembangan program, pengujian kode, dan analisis data dilakukan pada komputer pribadi dengan prosesor Intel Core i9-11900H (16 *thread*) dan RAM 16 GB. Seluruh eksperimen utama dijalankan pada mesin yang sama untuk meminimalkan variasi akibat perbedaan perangkat keras.

### 2.2.2 Perangkat Lunak

Perangkat lunak yang digunakan disajikan pada Tabel 2.1.

**Tabel 2.1** Perangkat lunak yang digunakan

| Perangkat lunak | Versi | Fungsi |
|---|---|---|
| Python | 3.12.3 | Bahasa pemrograman |
| Flower (flwr) | 1.32.0 | Kerangka kerja simulasi *federated learning* (Beutel dkk., 2020) |
| Ray | 2.55.1 | Mesin eksekusi klien virtual pada simulasi Flower |
| PyTorch / torchvision | 2.12.1 / 0.27.1 | Pelatihan model dan pemuatan dataset |
| NumPy; pandas | 2.5.0; 3.0.3 | Pengolahan data hasil eksperimen |
| SciPy; pingouin | 1.18.0; 0.6.1 | Uji statistik (Vallat, 2018) |
| matplotlib; seaborn | 3.11.0; 0.13.2 | Visualisasi |

## 2.3 Rancangan Penelitian

### 2.3.1 Jenis Penelitian

Penelitian ini merupakan penelitian kuantitatif dengan pendekatan eksperimen berbasis simulasi komputer [ISI: rujukan buku metodologi penelitian yang digunakan sesuai pedoman program studi]. Penelitian ini membandingkan tiga strategi *client selection* (seleksi klien) pada algoritma *Federated Averaging* (FedAvg) dalam lingkungan *federated learning* (pembelajaran terfederasi) tersimulasi, dengan data yang mengalami *label distribution skew* (ketimpangan distribusi label antarklien). Data penelitian berupa nilai metrik performa, efisiensi waktu, dan keadilan dari setiap eksperimen. Data tersebut kemudian dianalisis secara statistik untuk menjawab ketiga rumusan masalah.

### 2.3.2 Desain Eksperimen

Penelitian ini menggunakan desain faktorial lengkap 3 × 3 × 2, yaitu tiga strategi seleksi klien, tiga tingkat *label skew*, dan dua dataset. Setiap kombinasi direplikasi dengan lima *seed* (benih bilangan acak), yaitu 42, 123, 456, 789, dan 1024, sehingga diperoleh 90 eksperimen. Pada setiap kombinasi dataset, tingkat *label skew*, dan *seed*, ketiga strategi dijalankan dengan partisi data, inisialisasi model, dan profil perangkat yang identik. Dengan demikian, perbedaan hasil antarstrategi dapat diatribusikan pada cara seleksi klien. Unit observasi adalah satu eksperimen, sehingga setiap metrik memiliki 90 observasi, dengan lima observasi untuk setiap sel strategi × α × dataset.

Setiap eksperimen melibatkan *N* = 50 klien. Pada setiap ronde, *m* = 5 klien (10%) dipilih untuk berpartisipasi. Fraksi partisipasi yang kecil ini dipilih karena sesuai dengan kondisi yang menjadi dasar rancangan kedua algoritma pembanding, yaitu hanya sebagian kecil populasi klien yang dilibatkan pada setiap ronde [PERLU VERIFIKASI: rujukan pada Lai dkk. (2021) dan Shi dkk. (2023) yang menyatakan kondisi tersebut]. Pelatihan dilakukan selama *T* = 100 ronde, sehingga setiap klien diharapkan terpilih rata-rata *T*·*m*/*N* = 10 kali.

### 2.3.3 Variabel Penelitian dan Definisi Operasional

Variabel penelitian, definisi operasional, dan indikatornya disajikan pada Tabel 2.2. Variabel terikat diukur melalui lima metrik utama dan satu metrik pendukung. Metrik utama adalah metrik yang dianalisis untuk menjawab rumusan masalah. Metrik pendukung digunakan untuk memeriksa apakah kesimpulan berubah bila keadilan partisipasi diukur dengan metrik dari paper FairFedCS. Selain itu, tiga metrik pelengkap dilaporkan berdampingan dengan metrik utamanya, tetapi tidak dianalisis tersendiri. Cara perhitungan setiap metrik diuraikan pada Subbab 2.4.3.

**Tabel 2.2** Variabel penelitian, definisi operasional, dan indikator

| Jenis | Variabel | Definisi operasional | Indikator (arah lebih baik) | Peran |
|---|---|---|---|---|
| Bebas | Strategi seleksi klien | Aturan yang digunakan server untuk memilih *m* klien pada setiap ronde | *Random selection*; *performance-based selection* (Oort); *fairness-aware selection* (FairFedCS) | — |
| Bebas | Tingkat *label skew* | Parameter konsentrasi α distribusi Dirichlet yang digunakan untuk membagi data latih ke klien. Semakin kecil α, semakin timpang distribusi label | 0,1 (berat); 0,5 (sedang); 1,0 (ringan) | — |
| Bebas | Dataset | Dataset klasifikasi citra yang digunakan. Pada rumusan masalah ketiga, dataset berperan sebagai faktor yang diuji konsistensinya | MNIST; CIFAR-10 | — |
| Terikat | Akurasi global | Persentase prediksi benar model global pada data uji | A1: akurasi setelah ronde terakhir (↑) | Utama |
| | | | A_auc: rata-rata akurasi sepanjang ronde (↑) | Utama |
| Terikat | Efisiensi waktu | Waktu simulasi kumulatif hingga akurasi global mencapai target | T: waktu menuju target (↓) | Utama |
| | | | A2: ronde menuju target (↓) | Pelengkap T |
| Terikat | Keadilan per-klien | Tingkat sebaran akurasi model global di antara klien | B1: simpangan baku akurasi antarklien (↓) | Utama |
| | | | B2: koefisien Gini akurasi (↓) | Pelengkap B1 |
| | | | B1_lastK: B1 rata-rata lima ronde terakhir (↓) | Uji ketahanan B1 |
| Terikat | Keadilan partisipasi | Tingkat sebaran jumlah keikutsertaan klien selama pelatihan | B3: simpangan baku jumlah partisipasi (↓) | Utama |
| | | | B4: *Jain's Fairness Index* berbobot kualitas (↑) | Pendukung |
| Kontrol | Konfigurasi pelatihan | Hiperparameter pelatihan, arsitektur model, partisi data, dan profil perangkat | Identik untuk ketiga strategi | — |

## 2.4 Tahapan Penelitian

Penelitian diawali dengan studi literatur mengenai *federated learning* dan algoritma FedAvg (McMahan dkk., 2017), permasalahan data *non-independent and identically distributed* (Non-IID) beserta cara simulasinya (Hsu dkk., 2019; Li dkk., 2022), strategi seleksi klien Oort (Lai dkk., 2021) dan FairFedCS (Shi dkk., 2023), serta metode statistik untuk desain faktorial. Hasil studi literatur tersebut menjadi dasar perancangan sistem eksperimen yang alurnya ditunjukkan pada Gambar 2.1.

![Alur sistem penelitian](gambar/gambar_2_1_alur_sistem.png)

**Gambar 2.1** Alur sistem penelitian [ISI: perbarui gambar sesuai catatan revisi]

Alur sistem terdiri atas empat tahap yang berurutan, yaitu persiapan data (Subbab 2.4.1), eksperimen (Subbab 2.4.2), perhitungan metrik (Subbab 2.4.3), dan analisis data (Subbab 2.4.4). Hasil analisis digunakan untuk menarik kesimpulan.

### 2.4.1 Tahap Persiapan Data

**Dataset.** Penelitian ini menggunakan dua dataset *benchmark* klasifikasi citra dengan tingkat kompleksitas yang berbeda. Dataset pertama adalah MNIST (LeCun dkk., 1998), yang terdiri atas 70.000 citra *grayscale* (skala keabuan) digit tulisan tangan berukuran 28 × 28 piksel dalam 10 kelas. Dataset kedua adalah CIFAR-10 (Krizhevsky, 2009), yang terdiri atas 60.000 citra RGB berukuran 32 × 32 piksel dalam 10 kelas objek. Citra dikonversi menjadi tensor dan dinormalisasi per kanal. Untuk MNIST digunakan rata-rata 0,1307 dan simpangan baku 0,3081, sedangkan untuk CIFAR-10 digunakan rata-rata (0,4914; 0,4822; 0,4465) dan simpangan baku (0,2023; 0,1994; 0,2010). Augmentasi data tidak dilakukan.

**Pembagian data latih dan data uji.** Pembagian data latih dan data uji mengikuti pembagian standar yang disediakan oleh masing-masing dataset, yaitu 60.000 data latih dan 10.000 data uji untuk MNIST, serta 50.000 data latih dan 10.000 data uji untuk CIFAR-10. Seluruh data latih dipartisi ke klien tanpa menyisihkan data validasi. Data uji tidak dibagikan ke klien, tetapi disimpan secara terpusat di server untuk mengevaluasi model global.

**Partisi Dirichlet.** Kondisi *label skew* dibangkitkan dengan partisi Dirichlet (Hsu dkk., 2019), yang digunakan sebagai standar *benchmark* data Non-IID oleh Li dkk. (2022). Untuk setiap kelas *k*, vektor proporsi alokasi data kelas tersebut ke *N* klien diambil dari distribusi Dirichlet simetris pada Persamaan (2.1).

$$
\mathbf{p}_k = (p_{k,1}, \dots, p_{k,N}) \sim \mathrm{Dir}(\alpha \cdot \mathbf{1}_N) \tag{2.1}
$$

Klien *i* menerima $\lfloor p_{k,i} \cdot |D_k| \rfloor$ sampel kelas *k*, dengan $|D_k|$ jumlah data latih kelas *k*. Sisa sampel akibat pembulatan dibagikan secara bergiliran mulai dari klien pertama, sehingga seluruh data latih terdistribusi. Karena proporsi diambil secara independen untuk setiap kelas, partisi Dirichlet juga menimbulkan ketimpangan jumlah data antarklien (*quantity skew*), terutama pada nilai α yang kecil (Li dkk., 2022). Partisi dibangkitkan satu kali untuk setiap kombinasi dataset, α, dan *seed*, sehingga terdapat 30 partisi. Setiap partisi disimpan ke penyimpanan lokal, lalu digunakan bersama oleh ketiga strategi. Implementasi partisi Dirichlet ditunjukkan pada Gambar 2.2.

![Implementasi partisi Dirichlet](gambar/gambar_2_2_kode_partisi_dirichlet.png)

**Gambar 2.2** Implementasi partisi Dirichlet (`src/data/partitioner.py`, baris 221–235)

**Karakteristik partisi.** Karakteristik partisi diukur dengan proporsi kelas dominan, yaitu persentase sampel dari kelas terbanyak pada seorang klien. Ukuran kedua adalah jumlah kelas yang tidak dimiliki, yaitu banyaknya kelas yang sama sekali tidak terdapat pada data klien. Ukuran ketiga adalah koefisien variasi jumlah data, yaitu simpangan baku jumlah data antarklien dibagi rata-ratanya. Nilai ketiganya disajikan pada Tabel 2.3, sedangkan contoh sebaran label per klien ditunjukkan pada Gambar 2.3.

**Tabel 2.3** Karakteristik partisi data (*N* = 50, lima *seed*)

| Dataset | α | Proporsi kelas dominan per klien (rata-rata) | Kelas tidak dimiliki per klien (rata-rata) | Data klien terkecil | Data klien terbesar | Koefisien variasi jumlah data (rata-rata) |
|---|---|---|---|---|---|---|
| MNIST | 0,1 | 64,9% | 3,57 | 16 | 4.792 | 0,83 |
| MNIST | 0,5 | 37,0% | 0,37 | 122 | 3.755 | 0,46 |
| MNIST | 1,0 | 29,2% | 0,04 | 582 | 2.422 | 0,29 |
| CIFAR-10 | 0,1 | 65,3% | 3,80 | 2 | 4.869 | 0,94 |
| CIFAR-10 | 0,5 | 36,6% | 0,38 | 87 | 2.578 | 0,43 |
| CIFAR-10 | 1,0 | 28,2% | 0,07 | 341 | 1.917 | 0,30 |

*Sumber: hasil partisi dalam penelitian ini. Data klien terkecil dan terbesar adalah nilai ekstrem dari kelima seed; kolom lainnya adalah rata-rata seluruh klien dan seed.*

Ketiga ukuran pada Tabel 2.3 berubah secara monoton terhadap α pada kedua dataset, sehingga partisi telah menghasilkan tiga tingkat *label skew* sesuai rancangan. Jumlah total sampel pada setiap partisi sama dengan jumlah data latih, sehingga tidak ada data yang hilang dalam proses partisi.

![Proporsi label per klien pada MNIST](gambar/gambar_2_3_partisi_heatmap_mnist.png)

**Gambar 2.3** Proporsi label per klien pada MNIST (*N* = 50, *seed* 42) untuk α = 0,1 (kiri), 0,5 (tengah), dan 1,0 (kanan). Warna yang lebih gelap menunjukkan persentase sampel yang lebih besar.

### 2.4.2 Tahap Eksperimen

**Model.** Model yang digunakan adalah *Convolutional Neural Network* (CNN, jaringan saraf konvolusional) dengan dua lapisan konvolusi dan dua lapisan *fully connected*, yang disesuaikan dengan masing-masing dataset, sebagaimana Tabel 2.4. Arsitektur dipilih berdasarkan kesesuaian dengan dataset, bukan untuk mengoptimalkan akurasi, karena fokus penelitian ini adalah perbandingan strategi seleksi klien. Ukuran model *M*, yang digunakan dalam simulasi waktu komunikasi, dihitung sebagai jumlah parameter × 4 *byte* (*float32*) ÷ 10⁶.

**Tabel 2.4** Arsitektur CNN

| Lapisan | MNIST | CIFAR-10 |
|---|---|---|
| Masukan | 1 × 28 × 28 | 3 × 32 × 32 |
| Konvolusi 1 | 32 filter 5 × 5, ReLU | 32 filter 3 × 3, *padding* 1, *batch normalization*, ReLU |
| *Pooling* 1 | *Max pooling* 2 × 2 | *Max pooling* 2 × 2 |
| Konvolusi 2 | 64 filter 5 × 5, ReLU | 64 filter 3 × 3, *padding* 1, *batch normalization*, ReLU |
| *Pooling* 2 | *Max pooling* 2 × 2 | *Max pooling* 2 × 2 |
| *Fully connected* 1 | 1.024 → 128, ReLU | 4.096 → 256, ReLU, *dropout* (*p* = 0,5) |
| Keluaran | 128 → 10 | 256 → 10 |
| Jumlah parameter | 184.586 | 1.070.986 |
| Ukuran model *M* | 0,74 MB | 4,28 MB |

**Prosedur pelatihan.** Pelatihan *federated learning* mengikuti algoritma FedAvg (McMahan dkk., 2017), yang konsepnya telah diuraikan pada [ISI: nomor subbab landasan teori tentang FedAvg]. Sebelum ronde pertama, model global diinisialisasi dan profil perangkat setiap klien dibangkitkan. Setiap ronde kemudian terdiri atas lima langkah:

1. server memilih *m* klien dengan strategi yang diuji;
2. server mengirimkan model global kepada klien terpilih;
3. setiap klien terpilih melatih model pada data lokalnya dengan *stochastic gradient descent* (SGD);
4. server mengagregasi parameter lokal dengan rata-rata berbobot jumlah data latih setiap klien;
5. model global hasil agregasi dievaluasi pada data uji terpusat dan pada data latih lokal seluruh klien.

Ketiga strategi menggunakan prosedur yang identik, sehingga perbedaannya hanya terletak pada langkah pertama. Implementasi pelatihan lokal pada langkah ketiga ditunjukkan pada Gambar 2.4.

![Implementasi pelatihan lokal klien](gambar/gambar_2_4_kode_pelatihan_lokal.png)

**Gambar 2.4** Implementasi pelatihan lokal klien (`src/client/fl_client.py`, baris 169–196)

**Strategi seleksi klien.** Strategi *random selection* memilih klien secara acak seragam tanpa pengembalian dan berperan sebagai pembanding dasar (*baseline*) (McMahan dkk., 2017). Strategi *performance-based selection* diwakili oleh Oort (Lai dkk., 2021), yang memprioritaskan klien dengan utilitas statistik (berbasis *loss* pelatihan) terbesar per satuan waktu, dengan durasi ronde yang diinginkan diatur oleh mekanisme *pacer*. Strategi *fairness-aware selection* diwakili oleh FairFedCS (Shi dkk., 2023), yang memilih klien berdasarkan gabungan reputasi dan antrean ketidakadilan. Reputasi tersebut diperbarui dari kontribusi klien yang diukur dengan *Shapley Value* (Shapley, 1953). Konsep dan rumus kedua strategi diuraikan pada [ISI: nomor subbab landasan teori tentang Oort dan FairFedCS]. Implementasi langkah seleksi ketiga strategi ditunjukkan pada Gambar 2.5 hingga Gambar 2.7.

![Implementasi random selection](gambar/gambar_2_5_kode_seleksi_random.png)

**Gambar 2.5** Implementasi seleksi klien *random selection* (`src/strategies/random_strategy.py`, baris 79–95)

![Implementasi seleksi Oort](gambar/gambar_2_6_kode_seleksi_oort.png)

**Gambar 2.6** Implementasi seleksi klien Oort (`src/strategies/performance_strategy.py`, baris 385–415)

![Implementasi seleksi FairFedCS](gambar/gambar_2_7_kode_seleksi_fairfedcs.png)

**Gambar 2.7** Implementasi seleksi klien FairFedCS (`src/strategies/fairness_strategy.py`, baris 171–189)

Implementasi Oort dalam penelitian ini memiliki empat penyesuaian terhadap paper. Pertama, utilitas statistik dirata-ratakan atas paling banyak 10 laporan *loss* terakhir untuk meredam fluktuasi. Kedua, durasi ronde yang diinginkan ditetapkan sebagai persentil ke-30 dari durasi seluruh klien, lalu dinaikkan 5 poin persentil apabila total utilitas statistik menurun, mengikuti implementasi resmi Oort pada FedScale (Lai dkk., 2022). Ketiga, jendela evaluasi *pacer* ditetapkan 5 ronde, lebih pendek daripada 20 ronde pada paper Oort, karena jumlah ronde dalam penelitian ini hanya 100. Keempat, mekanisme pembatasan partisipasi pada paper, yaitu mengeluarkan klien dari daftar eksploitasi setelah terpilih lebih dari 10 kali, tidak diaktifkan.

Implementasi FairFedCS dalam penelitian ini memiliki tiga penyesuaian terhadap paper. Pertama, *Shapley Value* dihitung secara eksak dengan enumerasi seluruh 2⁵ = 32 subset klien terpilih pada setiap ronde, menggantikan aproksimasi GTG-*Shapley* (Liu dkk., 2022) yang digunakan pada paper. Model setiap subset diperoleh dengan mengagregasi parameter lokal anggota subset menggunakan rata-rata berbobot FedAvg, sedangkan model untuk subset kosong adalah model global sebelum pelatihan pada ronde tersebut. Faktor normalisasinya menggunakan bentuk baku 1/*m* yang memenuhi aksioma efisiensi. Fungsi nilai yang digunakan adalah akurasi model subset pada data uji terpusat, yaitu data uji yang sama dengan yang digunakan untuk mengevaluasi akurasi global. Kedua, parameter reputasi *Beta Reputation System* (Jøsang & Ismail, 2002) diinisialisasi dengan *a*ᵢ = *b*ᵢ = 1, sedangkan paper menggunakan *a*ᵢ = *b*ᵢ = 0. Kedua inisialisasi menghasilkan reputasi awal 0,5, tetapi inisialisasi dalam penelitian ini membuat reputasi berubah lebih lambat. Ketiga, skenario klien dengan label rusak (*label noise*) pada paper tidak direproduksi. Implementasi perhitungan *Shapley Value* eksak dan pembaruan reputasi ditunjukkan pada Gambar 2.8.

![Implementasi Shapley Value eksak](gambar/gambar_2_8_kode_shapley.png)

**Gambar 2.8** Implementasi *Shapley Value* eksak dan pembaruan reputasi FairFedCS (`src/strategies/fairness_strategy.py`, baris 261–289)

**Simulasi heterogenitas perangkat.** Seluruh klien dijalankan pada satu mesin, sehingga perbedaan kemampuan perangkat antarklien disimulasikan. Pendekatan ini mengikuti metodologi evaluasi Lai dkk. (2021, §7.1), yang mengemulasikan waktu eksekusi perangkat alih-alih mengukurnya pada perangkat fisik. Setiap klien *i* diberi profil tetap berupa kecepatan komputasi $s_i$ (sampel/detik) dan *bandwidth* $b_i$ (MB/detik). Keduanya dibangkitkan dari distribusi log-normal dengan parameter pada Tabel 2.5. Pemilihan distribusi log-normal beserta parameternya merupakan asumsi simulasi dalam penelitian ini, dengan sebaran kecepatan sekitar satu orde besaran yang mengacu pada Lai dkk. (2021, Gambar 2). Durasi satu ronde bagi klien *i* dihitung dengan Persamaan (2.2),

$$
t_i = \frac{|D_i| \cdot E}{s_i} + \frac{2M}{b_i} \tag{2.2}
$$

dengan $|D_i|$ jumlah data latih klien *i*, *E* jumlah *local epoch*, dan *M* ukuran model. Suku pertama adalah waktu komputasi, sedangkan suku kedua adalah waktu unduh dan unggah model. Karena FedAvg bersifat sinkron, durasi ronde *t* ditentukan oleh klien terpilih yang paling lambat, sebagaimana Persamaan (2.3).

$$
\tau_t = \max_{i \in S_t} t_i \tag{2.3}
$$

Profil perangkat dibangkitkan dari aliran bilangan acak yang terpisah dari partisi data, sehingga kecepatan perangkat tidak berkorelasi dengan distribusi label. Hanya Oort yang menggunakan informasi $t_i$ dalam seleksi klien. Waktu simulasi ketiga strategi dicatat dengan cara yang sama agar dapat dibandingkan. Waktu simulasi tidak mencakup biaya komputasi di sisi server. Implementasi pembangkitan profil perangkat serta Persamaan (2.2) dan (2.3) ditunjukkan pada Gambar 2.9.

![Implementasi simulasi perangkat](gambar/gambar_2_9_kode_simulasi_perangkat.png)

**Gambar 2.9** Implementasi simulasi heterogenitas perangkat (`src/system/device_model.py`, baris 93–115)

**Konfigurasi eksperimen.** Parameter pelatihan, parameter strategi yang mengikuti paper, dan parameter simulasi perangkat disajikan pada Tabel 2.5. Parameter yang disesuaikan dari paper telah diuraikan pada bagian strategi seleksi klien di atas.

**Tabel 2.5** Konfigurasi eksperimen

| Kategori | Parameter | Nilai | Rujukan |
|---|---|---|---|
| Pelatihan lokal | *Local epoch* (*E*) | 3 | McMahan dkk. (2017) |
| | *Optimizer* | SGD, *momentum* 0,9 | — |
| | *Learning rate* | 0,01 | — |
| | *Batch size* | 32 | — |
| Oort | ε awal / laju penurunan / batas bawah | 0,9 / 0,98 per ronde / 0,2 | Lai dkk. (2021), §7.1 |
| | Faktor penalti klien lambat (*straggler*) | 2 | Lai dkk. (2021), §7.1 |
| | Pembatasan utilitas (*clipping*) / ambang kandidat (*cut-off*) | persentil ke-95 / 0,95 | Lai dkk. (2021), §4.2 |
| FairFedCS | σ | 0,6 | Shi dkk. (2023), §4.1 |
| | ε | *m*/*N* = 0,1 | Shi dkk. (2023), §3.2 |
| Perangkat | Kecepatan komputasi $s_i$ | LogNormal(ln 200, 1) sampel/detik | Asumsi simulasi |
| | *Bandwidth* $b_i$ | LogNormal(ln 5, 1) MB/detik | Asumsi simulasi |
| Target | Akurasi MNIST / CIFAR-10 | 85% / 70% | [ISI: dasar penetapan target akurasi] |

**Validasi implementasi.** Sebelum eksperimen utama dijalankan, implementasi diverifikasi dengan tiga cara. Pertama, *unit testing* (pengujian unit) dilakukan terhadap komponen yang rumusnya diimplementasikan sendiri, dengan total 52 *unit test* yang seluruhnya lulus. Sebanyak 9 *test* memeriksa FairFedCS, yaitu reputasi, seleksi, antrean virtual, dan *Shapley Value* termasuk aksioma efisiensinya. Sebanyak 22 *test* memeriksa Oort, yaitu pembaruan dan perhitungan utilitas, eksploitasi, eksplorasi, serta penurunan ε. Sebanyak 21 *test* memeriksa simulasi perangkat, *pacer*, waktu simulasi, dan *Jain's Fairness Index*. Kedua, satu ronde pelatihan dijalankan untuk setiap strategi guna memastikan tidak terjadi galat dan nilai metrik berada pada rentang yang valid. Ketiga, nilai B3 pada *random selection* dibandingkan dengan nilai teoretis distribusi Binomial (Subbab 2.4.3).

**Pelaksanaan eksperimen dan pencatatan data.** Seluruh 90 eksperimen dijalankan dengan konfigurasi di atas. Pada setiap ronde dicatat akurasi dan *loss* model global pada data uji, akurasi model global pada data latih lokal setiap klien, daftar klien terpilih, serta durasi simulasi ronde. Setiap eksperimen menyimpan konfigurasi, metrik per ronde, catatan partisipasi klien, profil perangkat, metrik akhir, dan catatan (*log*) pelatihan, sehingga dapat direproduksi dan dianalisis ulang tanpa menjalankan ulang pelatihan. Kode sumber program disajikan pada Lampiran [ISI: nomor lampiran kode sumber].

### 2.4.3 Tahap Perhitungan Metrik

Metrik pada Tabel 2.2 dihitung dari data yang dicatat pada setiap eksperimen.

**Metrik performa.** Akurasi global (A1) adalah persentase prediksi benar model global pada data uji terpusat setelah ronde terakhir. A_auc adalah rata-rata akurasi global dari ronde pertama hingga ronde terakhir. A_auc mencerminkan kecepatan konvergensi per ronde dan tetap terdefinisi walaupun target akurasi tidak tercapai, sehingga melengkapi T pada kondisi yang targetnya tidak tercapai.

**Metrik efisiensi waktu.** Ronde menuju target (A2) adalah ronde pertama ketika akurasi global mencapai atau melampaui target pada Tabel 2.5. Waktu menuju target (T) adalah jumlah durasi ronde berdasarkan Persamaan (2.3), dari ronde pertama hingga ronde A2, sebagaimana Persamaan (2.4). Metrik *time-to-accuracy* ini merupakan metrik evaluasi utama pada Lai dkk. (2021, §2.2 dan §7). A2 dilaporkan berdampingan dengan T untuk menunjukkan apakah perbedaan waktu berasal dari jumlah ronde atau dari durasi setiap ronde. Kedua metrik tidak terdefinisi apabila target tidak tercapai.

$$
\mathrm{T} = \sum_{u=1}^{\mathrm{A2}} \tau_u \tag{2.4}
$$

Klien terpilih pada setiap ronde direkonstruksi dari catatan partisipasi kumulatif, lalu durasi ronde dan waktu kumulatifnya dihitung sebagaimana ditunjukkan pada Gambar 2.10.

![Implementasi perhitungan waktu simulasi](gambar/gambar_2_10_kode_waktu_simulasi.png)

**Gambar 2.10** Implementasi perhitungan waktu simulasi dan T (`experiments/run_single.py`, baris 540–557)

**Metrik keadilan akurasi.** Akurasi per klien $a_i$ diperoleh dengan mengevaluasi model global setelah ronde terakhir pada data latih lokal setiap klien. Karena itu, $a_i$ menggambarkan tingkat kesesuaian model global terhadap data milik setiap klien, bukan kemampuan generalisasi model pada data baru. Keadilan akurasi diukur dengan simpangan baku akurasi antarklien (B1) pada Persamaan (2.5), yang lazim digunakan dalam kajian keadilan *federated learning* (Li dkk., 2020).

$$
\mathrm{B1} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(a_i - \bar{a})^2} \tag{2.5}
$$

Sebagai pelengkap, koefisien Gini akurasi (B2) (Gini, 1912) pada Persamaan (2.6) dilaporkan berdampingan dengan B1, dengan $a_{(1)} \le \dots \le a_{(N)}$ sebagai akurasi yang telah diurutkan.

$$
\mathrm{B2} = \frac{2\sum_{i=1}^{N} i \, a_{(i)} - (N+1)\sum_{i=1}^{N} a_{(i)}}{N \sum_{i=1}^{N} a_{(i)}} \tag{2.6}
$$

Karena B1 diambil dari satu ronde, nilainya dapat berfluktuasi antarronde. Oleh karena itu, B1 juga dihitung sebagai rata-rata lima ronde terakhir (B1_lastK). B1_lastK hanya digunakan untuk memeriksa apakah efek strategi pada B1 tetap ada bila fluktuasi tersebut diredam. Implementasi evaluasi akurasi per klien $a_i$ pada data latih lokal ditunjukkan pada Gambar 2.11.

![Implementasi evaluasi akurasi per klien](gambar/gambar_2_11_kode_evaluasi_klien.png)

**Gambar 2.11** Implementasi evaluasi akurasi model global pada data latih lokal klien (`src/client/fl_client.py`, baris 244–268)

**Metrik keadilan partisipasi.** Misalkan $y_i$ adalah jumlah ronde klien *i* terpilih selama *T* ronde, dengan rata-rata $\bar{y} = Tm/N = 10$. Keadilan partisipasi diukur dengan simpangan baku jumlah partisipasi (B3) pada Persamaan (2.7). Klien yang tidak pernah terpilih tetap dihitung dengan $y_i = 0$. Sebagai acuan teoretis, seleksi acak seragam menghasilkan $y_i \sim \mathrm{Binomial}(T, m/N)$ dengan simpangan baku $\sqrt{100 \times 0{,}1 \times 0{,}9} = 3{,}0$.

$$
\mathrm{B3} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i - \bar{y})^2} \tag{2.7}
$$

Karena FairFedCS mengejar keadilan yang relatif terhadap kualitas klien, digunakan pula metrik pendukung dari paper FairFedCS, yaitu *Jain's Fairness Index* berbobot kualitas (B4) (Jain dkk., 1984; Shi dkk., 2023, Pers. (15)), sebagaimana Persamaan (2.8).

$$
\mathrm{B4} = \frac{\left(\sum_{i=1}^{N} y_i/z_i\right)^2}{N\sum_{i=1}^{N}(y_i/z_i)^2} \tag{2.8}
$$

Pada paper FairFedCS, kualitas klien $z_i$ didefinisikan sebagai jumlah kelas yang dimiliki klien dikalikan dengan proporsi label yang benar, lalu dinormalisasi *min-max* ke rentang [0,5; 1] (Shi dkk., 2023, §4.3). Karena penelitian ini tidak menggunakan *label noise*, kualitas klien direpresentasikan oleh jumlah kelas yang dimilikinya. B4 bernilai antara 1/*N* dan 1; semakin tinggi nilainya, semakin adil seleksinya. *Jain's Fairness Index* tanpa bobot tidak dilaporkan secara terpisah. Alasannya, dengan $\bar{y}$ yang konstan, nilainya hanya merupakan transformasi dari B3, yaitu $1/(1 + (\mathrm{B3}/\bar{y})^2)$.

### 2.4.4 Tahap Analisis Data

Analisis data dilakukan dalam tiga bagian, yaitu statistik deskriptif, analisis pengaruh strategi dan tingkat *label skew* (rumusan masalah pertama dan kedua), serta analisis konsistensi lintas dataset (rumusan masalah ketiga). Seluruh uji menggunakan tingkat signifikansi 0,05. Keterkaitan antara rumusan masalah, metrik, dan teknik analisis dirangkum pada Tabel 2.6.

**Tabel 2.6** Keterkaitan rumusan masalah, metrik, dan teknik analisis

| Rumusan masalah | Metrik | Teknik analisis |
|---|---|---|
| Pertama: pengaruh strategi seleksi terhadap akurasi global dan keadilan antarklien pada berbagai tingkat *label skew* | A1, A_auc, T, B1, B3 (utama); B4 (pendukung) | ANOVA dua arah (efek strategi) dan η²p; Kruskal–Wallis dan Mann–Whitney dengan koreksi Holm per kombinasi dataset dan α (satu-satunya uji untuk T) |
| Kedua: pengaruh tingkat *label skew* terhadap *trade-off* akurasi dan keadilan per-klien serta signifikansinya | A1, B1 | ANOVA dua arah (efek α dan interaksi strategi × α) dan η²p; korelasi Spearman A1–B1; *Pareto frontier* A1–B1 (pendukung) |
| Ketiga: konsistensi pola akurasi global dan keadilan per-klien pada ketiga strategi lintas MNIST dan CIFAR-10 sepanjang α | A1, A_auc, B1, B3 (utama); B4 (pendukung) | ANOVA tiga arah setelah standardisasi *z-score* per dataset; perbandingan urutan strategi per α |

**Statistik deskriptif.** Setiap metrik pada Tabel 2.2, termasuk metrik pelengkap, dilaporkan sebagai rata-rata ± simpangan baku dari lima *seed* untuk setiap kombinasi strategi, α, dan dataset. Statistik ini disertai interval kepercayaan 95% berbasis distribusi *t* (Student, 1908). Hasil juga divisualisasikan dalam bentuk kurva akurasi per ronde, kurva akurasi terhadap waktu simulasi, dan sebaran hasil antar-*seed*.

**Analisis pengaruh strategi dan tingkat *label skew*.** Rumusan masalah pertama dan kedua dijawab dengan menganalisis setiap dataset secara terpisah menggunakan ANOVA dua arah (Fisher, 1925), dengan strategi dan α sebagai faktor antar-subjek. Derajat bebasnya adalah F(2, 36) untuk efek strategi dan efek α, serta F(4, 36) untuk interaksi. Efek utama strategi menjawab rumusan masalah pertama, sedangkan efek utama α dan interaksi strategi × α menjawab rumusan masalah kedua. Apabila interaksi signifikan, efek utama strategi tidak ditafsirkan secara terpisah, tetapi dianalisis lebih lanjut pada setiap nilai α. Besar efek dilaporkan dengan *partial eta squared* (η²p), dengan batas interpretasi 0,01 (kecil), 0,06 (sedang), dan 0,14 (besar) (Cohen, 1988). ANOVA diterapkan pada metrik utama dan pendukung yang terdefinisi pada seluruh eksperimen, yaitu A1, A_auc, B1, B3, dan B4. T tidak diuji dengan ANOVA karena tidak terdefinisi pada eksperimen yang tidak mencapai target. Apabila efek strategi atau interaksi pada B1 signifikan, ANOVA yang sama diterapkan pada B1_lastK untuk memeriksa apakah efek tersebut bertahan.

Asumsi normalitas diuji dengan uji Shapiro–Wilk (Shapiro & Wilk, 1965) pada residual ANOVA, sedangkan asumsi homogenitas varians diuji dengan uji Levene (Levene, 1960). Karena jumlah replikasi per sel kecil, kesimpulan ANOVA dikonfirmasi dengan uji non-parametrik apabila salah satu asumsi tidak terpenuhi. Uji non-parametrik dilakukan pada setiap kombinasi dataset dan α dengan uji Kruskal–Wallis (Kruskal & Wallis, 1952). Apabila hasilnya signifikan, uji ini dilanjutkan dengan uji Mann–Whitney *U* dua sisi (Mann & Whitney, 1947) untuk ketiga pasangan strategi, dengan nilai *p* yang disesuaikan menggunakan koreksi Holm (Holm, 1979). Uji yang sama diterapkan pada metrik T. Sel yang targetnya tidak tercapai oleh strategi mana pun dilaporkan sebagai "tidak tercapai" dan tidak diuji. Dengan lima observasi per kelompok, nilai *p* dua sisi terkecil yang mungkin dihasilkan uji Mann–Whitney adalah 0,0079.

Ada atau tidaknya *trade-off* antara akurasi global dan keadilan per-klien diuji dengan korelasi Spearman (Spearman, 1904) antara A1 dan B1 pada seluruh eksperimen di setiap dataset. Korelasi negatif menunjukkan bahwa akurasi yang tinggi disertai ketimpangan yang rendah, sehingga tidak terjadi *trade-off*. Sebagai analisis pendukung, keseimbangan A1 dan B1 pada setiap strategi divisualisasikan dengan *Pareto frontier* (Pareto, 1906) pada setiap kombinasi dataset dan α, berdasarkan nilai rata-rata. Strategi *A* dinyatakan mendominasi strategi *B* apabila A1 strategi *A* tidak lebih rendah dan B1-nya tidak lebih tinggi, dengan sedikitnya satu perbandingan yang lebih baik secara tegas. Dominasi dengan selisih yang lebih kecil daripada simpangan baku antar-*seed* tidak ditafsirkan secara kuat.

**Analisis konsistensi lintas dataset.** Rumusan masalah ketiga menanyakan apakah pola akurasi global dan keadilan per-klien pada ketiga strategi sepanjang rentang α sama antara MNIST dan CIFAR-10. Yang dibandingkan adalah pola, bukan nilai absolutnya. Konsistensi dinilai melalui dua analisis yang saling melengkapi.

Analisis pertama adalah ANOVA tiga arah dengan faktor strategi × α × dataset pada gabungan 90 eksperimen. Karena skala akurasi kedua dataset sangat berbeda, setiap metrik terlebih dahulu distandarkan per dataset dengan *z-score* pada Persamaan (2.9).

$$
z = \frac{x - \bar{x}_{dataset}}{s_{dataset}} \tag{2.9}
$$

Tanpa standardisasi, interaksi dengan dataset akan mencerminkan perbedaan skala, bukan perbedaan pola. Akibat standardisasi, efek utama dataset bernilai nol dan tidak ditafsirkan. Konsistensi dinilai dari interaksi strategi × dataset, F(2, 72); interaksi strategi × α × dataset, F(4, 72); dan interaksi α × dataset, F(2, 72). Ketiganya berturut-turut menilai apakah pengaruh strategi, pola strategi sepanjang α, dan pengaruh *label skew* berbeda antardataset. Interaksi yang tidak signifikan dengan η²p kecil (< 0,06) ditafsirkan sebagai tidak adanya bukti perbedaan pola, bukan sebagai bukti bahwa pola kedua dataset identik. Karena asumsi normalitas dapat tidak terpenuhi, nilai *p* dari analisis yang diulang dengan transformasi peringkat (*rank transformation*) per dataset dilaporkan berdampingan dengan hasil *z-score* (Conover & Iman, 1981).

Analisis kedua adalah perbandingan urutan strategi. Pada setiap nilai α, urutan ketiga strategi berdasarkan rata-rata metrik dibandingkan antara MNIST dan CIFAR-10, lalu dihitung berapa dari tiga nilai α yang menghasilkan urutan yang sama. Perbedaan urutan pada metrik yang selisih antarstrateginya tidak signifikan ditafsirkan sebagai variasi acak, bukan inkonsistensi.

Hasil ketiga bagian analisis tersebut digunakan untuk menjawab rumusan masalah sesuai keterkaitan pada Tabel 2.6. Kesimpulan kemudian dirumuskan beserta saran penelitian lanjutan.

---

## Daftar Pustaka

Beutel, D. J., Topal, T., Mathur, A., Qiu, X., Fernandez-Marques, J., Gao, Y., Sani, L., Li, K. H., Parcollet, T., de Gusmão, P. P. B., & Lane, N. D. (2020). Flower: A friendly federated learning research framework. *arXiv:2007.14390*. [PERLU VERIFIKASI]

Cohen, J. (1988). *Statistical power analysis for the behavioral sciences* (2nd ed.). Lawrence Erlbaum Associates.

Conover, W. J., & Iman, R. L. (1981). Rank transformations as a bridge between parametric and nonparametric statistics. *The American Statistician, 35*(3), 124–129. [PERLU VERIFIKASI]

Fisher, R. A. (1925). *Statistical methods for research workers*. Oliver and Boyd.

Gini, C. (1912). *Variabilità e mutabilità*. Tipografia di Paolo Cuppini. [PERLU VERIFIKASI]

Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics, 6*(2), 65–70. [PERLU VERIFIKASI]

Hsu, T. M. H., Qi, H., & Brown, M. (2019). Measuring the effects of non-identical data distribution for federated visual classification. *arXiv:1909.06335*.

Jain, R., Chiu, D.-M., & Hawe, W. R. (1984). *A quantitative measure of fairness and discrimination for resource allocation in shared computer systems* (DEC-TR-301). Digital Equipment Corporation.

Jøsang, A., & Ismail, R. (2002). The beta reputation system. Dalam *Proceedings of the 15th Bled Electronic Commerce Conference*. [PERLU VERIFIKASI]

Krizhevsky, A. (2009). *Learning multiple layers of features from tiny images* (Technical Report). University of Toronto.

Kruskal, W. H., & Wallis, W. A. (1952). Use of ranks in one-criterion variance analysis. *Journal of the American Statistical Association, 47*(260), 583–621.

Lai, F., Dai, Y., Singapuram, S. S., Liu, J., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2022). FedScale: Benchmarking model and system performance of federated learning at scale. Dalam *Proceedings of the 39th International Conference on Machine Learning (ICML)*. [PERLU VERIFIKASI]

Lai, F., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2021). Oort: Efficient federated learning via guided participant selection. Dalam *Proceedings of the 15th USENIX Symposium on Operating Systems Design and Implementation (OSDI)* (hlm. 19–35).

LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. *Proceedings of the IEEE, 86*(11), 2278–2324.

Levene, H. (1960). Robust tests for equality of variances. Dalam I. Olkin (Ed.), *Contributions to probability and statistics* (hlm. 278–292). Stanford University Press. [PERLU VERIFIKASI]

Li, Q., Diao, Y., Chen, Q., & He, B. (2022). Federated learning on non-IID data silos: An experimental study. Dalam *Proceedings of the 38th IEEE International Conference on Data Engineering (ICDE)* (hlm. 965–978).

Li, T., Sanjabi, M., Beirami, A., & Smith, V. (2020). Fair resource allocation in federated learning. Dalam *International Conference on Learning Representations (ICLR)*. [PERLU VERIFIKASI]

Liu, Z., Chen, Y., Yu, H., Liu, Y., & Cui, L. (2022). GTG-Shapley: Efficient and accurate participant contribution evaluation in federated learning. *ACM Transactions on Intelligent Systems and Technology, 13*(4). [PERLU VERIFIKASI]

Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is stochastically larger than the other. *The Annals of Mathematical Statistics, 18*(1), 50–60.

McMahan, B., Moore, E., Ramage, D., Hampson, S., & y Arcas, B. A. (2017). Communication-efficient learning of deep networks from decentralized data. Dalam *Proceedings of the 20th International Conference on Artificial Intelligence and Statistics (AISTATS)* (hlm. 1273–1282).

Pareto, V. (1906). *Manuale di economia politica*. Società Editrice Libraria.

Shapiro, S. S., & Wilk, M. B. (1965). An analysis of variance test for normality (complete samples). *Biometrika, 52*(3–4), 591–611.

Shapley, L. S. (1953). A value for n-person games. Dalam H. W. Kuhn & A. W. Tucker (Ed.), *Contributions to the theory of games II* (hlm. 307–317). Princeton University Press.

Shi, Y., Liu, Z., Shi, Z., & Yu, H. (2023). Fairness-aware client selection for federated learning. Dalam *2023 IEEE International Conference on Multimedia and Expo (ICME)*.

Spearman, C. (1904). The proof and measurement of association between two things. *The American Journal of Psychology, 15*(1), 72–101. [PERLU VERIFIKASI]

Student. (1908). The probable error of a mean. *Biometrika, 6*(1), 1–25. [PERLU VERIFIKASI]

Vallat, R. (2018). Pingouin: Statistics in Python. *Journal of Open Source Software, 3*(31), 1026.
