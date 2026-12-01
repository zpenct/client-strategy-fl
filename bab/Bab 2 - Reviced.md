## **BAB II**

## **METODE PENELITIAN**

### **2.1 Tempat dan Waktu Penelitian**

Penelitian dilaksanakan di Departemen Teknik Informatika, Universitas Hasanuddin. Seluruh tahapan penelitian, mulai dari studi literatur, implementasi sistem simulasi, pelaksanaan eksperimen, hingga analisis data, dilakukan pada rentang waktu Mei 2026 hingga September 2026.

### **2.2 Instrumen Penelitian**

#### **2.2.1 Perangkat Keras**

Eksperimen utama dijalankan pada satu mesin komputer di Lab Ubicon dengan spesifikasi Komputer Personal (PC Desktop) MSI MS-7D96 dengan prosesor 13th Gen Intel(R) Core(TM) i9-13900K (~3.0GHz, 32 CPUs), RAM 32GB, serta Kartu Grafis NVIDIA RTX A2000 12GB VRAM dan Intel(R) UHD Graphics 770. Seluruh 90 eksperimen utama dijalankan pada mesin yang sama untuk meminimalkan variasi yang berasal dari perbedaan perangkat keras. Pelatihan model pada ke-90 eksperimen dijalankan pada CPU (konfigurasi `device: cpu`), sehingga kartu grafis tidak digunakan dalam eksperimen. Metrik waktu dalam penelitian ini dihitung dari model simulasi (Persamaan 2.2 dan 2.3), sehingga perangkat keras yang digunakan tidak memengaruhi nilai metrik waktu.

#### **2.2.2 Perangkat Lunak**

Perangkat lunak yang digunakan disajikan pada Tabel 2.1.

**Tabel 2.1** Perangkat lunak yang digunakan

| **Perangkat lunak**   | **Versi**       | **Fungsi**                                                       |
| --------------------- | --------------- | ---------------------------------------------------------------- |
| Python                | 3.12.3          | Bahasa pemrograman                                               |
| Flower (flwr)         | 1.32.0          | Kerangka kerja simulasi _federated learning_ (Beutel dkk., 2020) |
| Ray                   | 2.55.1          | Mesin eksekusi klien virtual pada simulasi Flower                |
| PyTorch / torchvision | 2.12.1 / 0.27.1 | Pelatihan model dan pemuatan dataset                             |
| NumPy; pandas         | 2.5.0; 3.0.3    | Pengolahan data hasil eksperimen                                 |
| SciPy; pingouin       | 1.18.0; 0.6.1   | Uji statistik (Vallat, 2018)                                     |
| matplotlib; seaborn   | 3.11.0; 0.13.2  | Visualisasi                                                      |

### **2.3 Rancangan Penelitian**

#### **2.3.1 Jenis Penelitian**

Penelitian ini merupakan penelitian kuantitatif dengan pendekatan eksperimen berbasis simulasi komputer \[ISI: rujukan buku metodologi penelitian yang digunakan sesuai pedoman program studi\]. Penelitian ini membandingkan tiga strategi _client selection_ (seleksi klien) pada algoritma _Federated Averaging_ (FedAvg) dalam lingkungan _federated learning_ (pembelajaran terfederasi) tersimulasi, dengan data yang mengalami _label distribution skew_ (ketimpangan distribusi label antarklien). Data penelitian berupa nilai metrik performa, efisiensi waktu, dan keadilan dari setiap eksperimen. Data tersebut kemudian dianalisis secara statistik untuk menjawab ketiga rumusan masalah.

#### **2.3.2 Desain Eksperimen**

Penelitian ini menggunakan desain faktorial lengkap 3 × 3 × 2, yaitu tiga strategi seleksi klien, tiga tingkat _label skew_, dan dua dataset. Setiap kombinasi direplikasi dengan lima _seed_ , yaitu 42, 123, 456, 789, dan 1024, sehingga diperoleh 90 eksperimen. Pada setiap kombinasi dataset, tingkat _label skew_, dan _seed_, ketiga strategi dijalankan dengan partisi data, inisialisasi model, dan profil perangkat yang identik. Dengan demikian, perbedaan hasil antarstrategi dapat diatribusikan pada cara seleksi klien. Unit observasi adalah satu eksperimen, sehingga setiap metrik memiliki 90 observasi, dengan lima observasi untuk setiap sel strategi × $\alpha$ × dataset.

Setiap eksperimen melibatkan $N=50$ klien. Pada setiap ronde, $m=5$ klien (10%) dipilih untuk berpartisipasi. Fraksi partisipasi yang kecil ini dipilih karena sesuai dengan kondisi yang menjadi dasar rancangan kedua algoritma pembanding, yaitu hanya sebagian kecil populasi klien yang dilibatkan pada setiap ronde. Oort dievaluasi dengan paling banyak 1.300 peserta per ronde dari populasi 14.477 hingga 1.660.820 klien (Lai dkk., 2021, §7.1 dan Tabel 1), sedangkan FairFedCS memilih 4 dari 40 klien pada setiap ronde, juga sebesar 10% (Shi dkk., 2023, §4.1). Pelatihan dilakukan selama $T=100$ ronde, sehingga setiap klien diharapkan terpilih rata-rata $T\cdot m/N=10$ kali.

#### **2.3.3 Variabel Penelitian dan Definisi Operasional**

Variabel penelitian, definisi operasional, dan indikatornya disajikan pada Tabel 2.2. Variabel terikat diukur melalui lima metrik utama dan dua metrik pendukung. Metrik utama adalah metrik yang dianalisis untuk menjawab rumusan masalah. Metrik pendukung dianalisis dengan uji yang sama untuk memeriksa kesimpulan metrik utama dari sudut lain. B4 memeriksa apakah kesimpulan berubah bila keadilan partisipasi diukur dengan metrik dari paper FairFedCS. T_total memeriksa efisiensi waktu pada kondisi ketika T tidak terdefinisi karena target akurasi tidak tercapai. Selain itu, tiga metrik pelengkap dilaporkan berdampingan dengan metrik utamanya, tetapi tidak dianalisis tersendiri. Cara perhitungan setiap metrik diuraikan pada Subbab 2.4.3.

**Tabel 2.2** Variabel penelitian, definisi operasional, dan indikator

| **Jenis** | **Variabel** | **Definisi operasional** | **Indikator (arah lebih baik)** | **Peran** |
| --- | --- | --- | --- | --- |
| Bebas | Strategi seleksi klien | Aturan yang digunakan server untuk memilih $m$ klien pada setiap ronde | _Random selection_; _performance-based selection_ (Oort); _fairness-aware selection_ (FairFedCS) | — |
| Bebas | Tingkat _label skew_ | Parameter konsentrasi α distribusi Dirichlet yang digunakan untuk membagi data latih ke klien. Semakin kecil α, semakin timpang distribusi label | 0,1 (berat); 0,5 (sedang); 1,0 (ringan) | — |
| Bebas | Dataset | Dataset klasifikasi citra yang digunakan. Pada rumusan masalah ketiga, dataset berperan sebagai faktor yang diuji konsistensinya | MNIST; CIFAR-10 | — |
| Terikat | Akurasi global | Persentase prediksi benar model global pada data uji | A1: akurasi setelah ronde terakhir (↑) | Utama |
| | | | A_auc: rata-rata akurasi sepanjang ronde (↑) | Utama |
| Terikat | Efisiensi waktu | Waktu simulasi kumulatif yang dibutuhkan pelatihan | T: waktu menuju target (↓) | Utama |
| | | | A2: ronde menuju target (↓) | Pelengkap T |
| | | | T_total: waktu simulasi seluruh 100 ronde (↓) | Pendukung |
| Terikat | Keadilan per-klien | Tingkat sebaran akurasi model global di antara klien | B1: simpangan baku akurasi antarklien (↓) | Utama |
| | | | B2: koefisien Gini akurasi (↓) | Pelengkap B1 |
| | | | B1_lastK: B1 rata-rata lima ronde terakhir (↓) | Uji ketahanan B1 |
| Terikat | Keadilan partisipasi | Tingkat sebaran jumlah keikutsertaan klien selama pelatihan | B3: simpangan baku jumlah partisipasi (↓) | Utama |
| | | | B4: _Jain's Fairness Index_ berbobot kualitas (↑) | Pendukung |
| Kontrol | Konfigurasi pelatihan | Hiperparameter pelatihan, arsitektur model, partisi data, dan profil perangkat | Identik untuk ketiga strategi | — |

### **2.4 Tahapan Penelitian**

Penelitian diawali dengan studi literatur mengenai _federated learning_ dan algoritma FedAvg (McMahan dkk., 2017), permasalahan data _non-independent and identically distributed_ (Non-IID) beserta cara simulasinya (Hsu dkk., 2019; Li dkk., 2022), strategi seleksi klien Oort (Lai dkk., 2021) dan FairFedCS (Shi dkk., 2023), serta metode statistik untuk desain faktorial. Hasil studi literatur tersebut menjadi dasar perancangan sistem eksperimen yang alurnya ditunjukkan pada Gambar 2.1.

**Gambar 2.1** Alur sistem penelitian \[ISI: gambar saat ini masih berupa alur penelitian umum (studi literatur hingga penulisan skripsi), sedangkan paragraf berikut menyebut empat tahap: persiapan data, eksperimen, perhitungan metrik, dan analisis data. Perbarui gambar agar sesuai\]

Alur sistem terdiri atas empat tahap yang berurutan, yaitu persiapan data (Subbab 2.4.1), eksperimen (Subbab 2.4.2), perhitungan metrik (Subbab 2.4.3), dan analisis data (Subbab 2.4.4). Hasil analisis digunakan untuk menarik kesimpulan.

#### **2.4.1 Tahap Persiapan Data**

**Dataset.** Penelitian memakai dua benchmark citra: MNIST (70.000 citra grayscale 28×28, 10 kelas digit) dan CIFAR-10 (60.000 citra RGB 32×32, 10 kelas objek). Kedua dataset berasal dari LeCun dkk. (1998) dan Krizhevsky (2009). Normalisasi per kanal dilakukan dengan nilai rata-rata dan simpangan baku masing-masing dataset. Augmentasi tidak digunakan. Contoh citra kedua dataset ditunjukkan pada Gambar 2.2.

\[GAMBAR 2.2: sisipkan contoh citra MNIST (kiri) dan CIFAR-10 (kanan) di sini\]

**Gambar 2.2** Contoh citra MNIST (kiri) dan CIFAR-10 (kanan) \[ISI: sumber gambar CIFAR-10 apabila diambil dari laman resmi dataset\]

**Pembagian data.** Mengikuti split standar: MNIST 60.000 latih dan 10.000 uji; CIFAR-10 50.000 latih dan 10.000 uji. Seluruh data latih dipartisi ke klien tanpa data validasi. Data uji tetap di server untuk mengevaluasi model global.

**Partisi Dirichlet.** _Label skew_ dibangkitkan dengan partisi Dirichlet (Hsu dkk., 2019) yang konsepnya diuraikan pada Subbab 1.2.2. Untuk setiap kelas $k$, vektor proporsi alokasi data kelas tersebut ke $N$ klien diambil dari distribusi Dirichlet simetris pada Persamaan (2.1).

$$
\mathbf{p}_k = (p_{k,1}, \dots, p_{k,N}) \sim \mathrm{Dir}(\alpha \cdot \mathbf{1}_N) \tag{2.1}
$$

Klien $i$ menerima $\lfloor p_{k,i} \cdot |D_k| \rfloor$ sampel kelas $k$, dengan $|D_k|$ jumlah data latih kelas $k$. Sisa sampel akibat pembulatan dibagikan secara bergiliran mulai dari klien pertama, sehingga seluruh data latih terdistribusi. Karena pengambilan dilakukan per kelas, partisi ini juga menimbulkan _quantity skew_, terutama pada α kecil. Partisi dibuat sekali untuk setiap kombinasi dataset, α, dan _seed_ (30 partisi), disimpan ke disk, dan dipakai bersama oleh ketiga strategi. Implementasinya ditunjukkan pada Gambar 2.3.

![Implementasi partisi Dirichlet](gambar/gambar_2_2_kode_partisi_dirichlet.png)

**Gambar 2.3** Implementasi partisi Dirichlet (src/data/partitioner.py, baris 221–235)

**Karakteristik partisi.** Hasil partisi diperiksa dengan tiga ukuran, yaitu proporsi kelas dominan per klien, jumlah kelas yang tidak dimiliki klien, dan koefisien variasi jumlah data antarklien. Ukuran pertama dan kedua menggambarkan tingkat _label skew_, sedangkan ukuran ketiga menggambarkan _quantity skew_. Hasil pemeriksaan ini disajikan pada Subbab 3.1.

#### **2.4.2 Tahap Eksperimen**

**Model.** Model yang digunakan adalah _Convolutional Neural Network_ (CNN, jaringan saraf konvolusional) dengan dua lapisan konvolusi dan dua lapisan _fully connected_, yang disesuaikan dengan masing-masing dataset, sebagaimana Tabel 2.3. Arsitektur dipilih berdasarkan kesesuaian dengan dataset, bukan untuk mengoptimalkan akurasi, karena fokus penelitian ini adalah perbandingan strategi seleksi klien. Ukuran model $M$, yang digunakan dalam simulasi waktu komunikasi, dihitung sebagai jumlah parameter × 4 _byte_ (_float32_) ÷ $10^6$.

**Tabel 2.3** Arsitektur CNN

| **Lapisan**         | **MNIST**             | **CIFAR-10**                                              |
| ------------------- | --------------------- | --------------------------------------------------------- |
| Masukan             | 1 × 28 × 28           | 3 × 32 × 32                                               |
| Konvolusi 1         | 32 filter 5 × 5, ReLU | 32 filter 3 × 3, _padding_ 1, _batch normalization_, ReLU |
| _Pooling_ 1         | _Max pooling_ 2 × 2   | _Max pooling_ 2 × 2                                       |
| Konvolusi 2         | 64 filter 5 × 5, ReLU | 64 filter 3 × 3, _padding_ 1, _batch normalization_, ReLU |
| _Pooling_ 2         | _Max pooling_ 2 × 2   | _Max pooling_ 2 × 2                                       |
| _Fully connected_ 1 | 1.024 → 128, ReLU     | 4.096 → 256, ReLU, _dropout_ ($p=0,5$)                    |
| Keluaran            | 128 → 10              | 256 → 10                                                  |

**Prosedur pelatihan.** Pelatihan _federated learning_ mengikuti algoritma FedAvg (McMahan dkk., 2017), yang konsepnya telah diuraikan pada Subbab 1.2.1. Sebelum ronde pertama, model global diinisialisasi dan profil perangkat setiap klien dibangkitkan. Setiap ronde kemudian terdiri atas lima langkah:

1. server memilih $m$ klien dengan strategi yang diuji;
2. server mengirimkan model global kepada klien terpilih;
3. setiap klien terpilih melatih model pada data lokalnya dengan _stochastic gradient descent_ (SGD);
4. server mengagregasi parameter lokal dengan rata-rata berbobot jumlah data latih setiap klien (Persamaan 1.2);
5. model global hasil agregasi dievaluasi pada data uji terpusat dan pada data latih lokal seluruh klien.

Ketiga strategi menggunakan prosedur yang identik, sehingga perbedaannya hanya terletak pada langkah pertama. Implementasi pelatihan lokal pada langkah ketiga ditunjukkan pada Gambar 2.4.

\[GAMBAR 2.4: sisipkan gambar/gambar_2_4_kode_pelatihan_lokal.png di sini\]

**Gambar 2.4** Implementasi pelatihan lokal klien (src/client/fl_client.py, baris 169–196)

**Strategi seleksi klien.** Tiga strategi yang dibandingkan adalah _random selection_ sebagai pembanding dasar (_baseline_) (McMahan dkk., 2017), Oort sebagai wakil _performance-based selection_ (Lai dkk., 2021), dan FairFedCS sebagai wakil _fairness-aware selection_ (Shi dkk., 2023). Konsep dan rumus ketiganya diuraikan pada Subbab 1.2.3. Oort memilih klien berdasarkan utilitas pada Persamaan (1.3), sedangkan FairFedCS memilih $m$ klien dengan _Client Suitability Index_ (CSI) tertinggi pada Persamaan (1.7). Implementasi langkah seleksi ketiga strategi ditunjukkan pada Gambar 2.5 hingga Gambar 2.7.

\[GAMBAR 2.5: sisipkan gambar/gambar_2_5_kode_seleksi_random.png di sini\]

**Gambar 2.5** Implementasi seleksi klien _random selection_ (src/strategies/random_strategy.py, baris 79–95)

\[GAMBAR 2.6: sisipkan gambar/gambar_2_6_kode_seleksi_oort.png di sini\]

**Gambar 2.6** Implementasi seleksi klien Oort (src/strategies/performance_strategy.py, baris 385–415)

\[GAMBAR 2.7: sisipkan gambar kode seleksi FairFedCS (src/strategies/fairness_strategy.py, baris 171–189) di sini\]

**Gambar 2.7** Implementasi seleksi klien FairFedCS (src/strategies/fairness_strategy.py, baris 171–189)

Implementasi Oort dalam penelitian ini memiliki enam penyesuaian terhadap paper. Sebagian besar penyesuaian diperlukan karena paper Oort dirancang dan dievaluasi pada populasi yang jauh lebih besar, yaitu 14.477 hingga 1.660.820 klien dengan paling banyak 1.300 peserta per ronde (Lai dkk., 2021, §7.1 dan Tabel 1). Penelitian ini memakai 50 klien dengan 5 peserta per ronde, sehingga beberapa aturan paper berperilaku berbeda bila diterapkan apa adanya.

Pertama, utilitas statistik (suku pertama Persamaan 1.3) dirata-ratakan atas paling banyak 10 laporan _loss_ terakhir untuk meredam fluktuasi.

Kedua, durasi ronde yang diinginkan $T$ pada Persamaan (1.3) ditetapkan sebagai persentil ke-30 dari durasi seluruh klien, lalu dinaikkan 5 poin persentil setiap kali _pacer_ mendeteksi penurunan total utilitas statistik. Pada paper, kenaikan $\Delta$ ditetapkan agar $T$ mencakup durasi $W \times K$ klien berikutnya dalam urutan durasi klien yang telah dieksplorasi, dengan $W$ jendela _pacer_ dan $K$ jumlah peserta per ronde (Lai dkk., 2021, §7.1). Dengan $W=5$ dan $K=5$, aturan tersebut menaikkan $T$ sejauh 25 klien, yaitu separuh populasi, pada setiap langkah. Akibatnya, setelah satu atau dua langkah hampir tidak ada klien yang dikenai penalti, sehingga utilitas sistem tidak lagi berfungsi. Kenaikan 5 poin persentil setara dengan sekitar 2–3 klien per langkah, sehingga pelonggaran $T$ tetap bertahap sesuai maksud _pacer_ pada paper. Titik awal persentil ke-30 berarti sekitar 15 klien tercepat, atau tiga kali jumlah peserta per ronde, tidak dikenai penalti pada awal pelatihan, sehingga eksploitasi tidak terbatas pada segelintir klien tercepat. Kedua nilai ini merupakan pilihan rancangan penelitian ini, bukan nilai yang dinyatakan dalam paper.

Ketiga, jendela evaluasi _pacer_ ditetapkan 5 ronde, lebih pendek daripada 20 ronde pada paper Oort. Karena _pacer_ membandingkan total utilitas dua jendela berturut-turut, jendela 20 ronde dalam pelatihan 100 ronde hanya menghasilkan 3 kali evaluasi _pacer_, sedangkan jendela 5 ronde menghasilkan 18 kali evaluasi. Dengan 3 evaluasi, $T$ hampir tidak pernah disesuaikan, sehingga mekanisme _pacer_ praktis tidak teruji.

Keempat, mekanisme pembatasan partisipasi pada paper, yaitu mengeluarkan klien dari daftar eksploitasi setelah terpilih lebih dari 10 kali, tidak diaktifkan. Pada penelitian ini terdapat 500 slot seleksi untuk 50 klien, sehingga rata-rata partisipasi setiap klien tepat 10 kali. Batas 10 kali akan memaksa partisipasi mendekati merata pada akhir pelatihan dan menghilangkan perbedaan perilaku antara Oort dan strategi lain yang justru menjadi objek perbandingan. Pada populasi paper, batas tersebut jarang tercapai karena jumlah klien jauh melebihi jumlah slot.

Kelima, kumpulan kandidat eksploitasi ditetapkan sebanyak $\lceil k/0{,}95 \rceil$ klien dengan utilitas tertinggi, dengan $k$ jumlah slot eksploitasi pada ronde tersebut. Untuk $k \le 5$, ukuran ini selalu $k+1$ klien. Pada paper, kumpulan kandidat berisi semua klien yang utilitasnya paling sedikit 95% dari utilitas klien peringkat ke-$k$, lalu $k$ klien diambil secara acak dengan peluang sebanding utilitas (Lai dkk., 2021, §4.2). Dalam penelitian ini, slot eksploitasi hanya berjumlah satu hingga empat per ronde. Utilitas klien juga dapat berdekatan, karena _loss_ yang mulai konvergen dan pemotongan utilitas pada persentil ke-95 membuat beberapa utilitas teratas bernilai sama. Dalam kondisi tersebut, ambang berbasis rasio dapat memasukkan sebagian besar dari 50 klien ke dalam kumpulan kandidat, sehingga eksploitasi mendekati pengambilan acak dan tidak lagi mencerminkan prioritas utilitas yang menjadi ciri Oort. Ukuran kumpulan yang tetap mempertahankan toleransi 5% pada paper sebagai perluasan kumpulan di atas $k$, sambil menjaga eksploitasi tetap berfokus pada klien berutilitas tertinggi. Konsekuensinya, eksploitasi dalam penelitian ini lebih terkonsentrasi daripada pada paper.

Keenam, karena populasi hanya 50 klien, seluruh klien telah pernah terpilih pada ronde ke-13. Pada ronde tersebut, fraksi eksplorasi ε masih sekitar 0,71, dan baru mencapai batas bawah 0,2 pada ronde ke-76. Paper tidak mengatur kondisi ketika klien yang belum pernah dicoba telah habis, karena kondisi tersebut tidak terjadi pada populasi ribuan hingga jutaan klien. Terdapat tiga alternatif untuk mengisi slot eksplorasi yang tersisa: (a) mengalihkannya ke eksploitasi, (b) mengisinya secara acak seragam, atau (c) mengisinya dengan aturan eksplorasi Oort sendiri, yaitu pengambilan acak berbobot kecepatan perangkat (Lai dkk., 2021, Algoritma 1), dari klien yang telah pernah terpilih. Alternatif (a) mengubah Oort menjadi eksploitasi murni dan mengabaikan jadwal ε pada paper. Alternatif (b) menghilangkan pertimbangan kemampuan perangkat yang menjadi bagian dari rancangan Oort. Penelitian ini memakai alternatif (c), karena hanya alternatif ini yang mempertahankan proporsi eksplorasi–eksploitasi sekaligus aturan pengambilan eksplorasi pada paper. Mekanisme ini mengisi 149 dari 500 slot seleksi Oort pada setiap eksperimen. Jumlah ini sama pada semua eksperimen karena hanya ditentukan oleh jadwal ε dan jumlah klien.

Penyesuaian kelima dan keenam membuat seleksi Oort dalam penelitian ini lebih terkonsentrasi pada klien berutilitas tinggi dan klien berperangkat cepat dibandingkan paper. Hal ini diperhitungkan dalam penafsiran hasil Oort.

Implementasi FairFedCS dalam penelitian ini memiliki tiga penyesuaian terhadap paper. Pertama, _Shapley Value_ (Persamaan 1.5) dihitung secara eksak dengan enumerasi seluruh $2^5=32$ subset dari $m=5$ klien terpilih pada setiap ronde, menggantikan aproksimasi GTG-_Shapley_ (Liu dkk., 2022) yang digunakan pada paper. Model setiap subset diperoleh dengan mengagregasi parameter lokal anggota subset menggunakan rata-rata berbobot FedAvg, sedangkan model untuk subset kosong adalah model global sebelum pelatihan pada ronde tersebut. Faktor normalisasinya menggunakan bentuk baku $1/m$ yang memenuhi aksioma efisiensi. Fungsi nilai yang digunakan adalah akurasi model subset pada data uji terpusat, yaitu data uji yang sama dengan yang digunakan untuk mengevaluasi akurasi global. Kedua, parameter reputasi pada Persamaan (1.4) diinisialisasi dengan $a_i=b_i=1$, sedangkan paper menggunakan $a_i=b_i=0$. Kedua inisialisasi menghasilkan reputasi awal 0,5, tetapi inisialisasi dalam penelitian ini membuat reputasi berubah lebih lambat. Ketiga, skenario klien dengan proporsi data berderau (_noisy data_) yang berbeda-beda pada paper (Shi dkk., 2023, §4.1) tidak direproduksi, karena faktor yang diteliti adalah _label skew_. Dengan demikian, perbedaan kualitas data antarklien dalam penelitian ini hanya berasal dari partisi Dirichlet. Implementasi perhitungan _Shapley Value_ eksak dan pembaruan reputasi ditunjukkan pada Gambar 2.8.

\[GAMBAR 2.8: sisipkan gambar/gambar_2_8_kode_shapley.png di sini\]

**Gambar 2.8** Implementasi _Shapley Value_ eksak dan pembaruan reputasi FairFedCS (src/strategies/fairness_strategy.py, baris 261–289)

**Simulasi heterogenitas perangkat.** Seluruh klien dijalankan pada satu mesin, sehingga perbedaan kemampuan perangkat antarklien disimulasikan. Pendekatan ini mengikuti metodologi evaluasi Lai dkk. (2021, §7.1), yang mengemulasikan waktu eksekusi perangkat alih-alih mengukurnya pada perangkat fisik. Setiap klien $i$ diberi profil tetap berupa kecepatan komputasi $s_i$ (sampel/detik) dan _bandwidth_ $b_i$ (MB/detik). Keduanya dibangkitkan dari distribusi log-normal dengan parameter pada Tabel 2.4. Pemilihan distribusi log-normal beserta parameternya merupakan asumsi simulasi dalam penelitian ini, dengan sebaran kecepatan sekitar satu orde besaran yang mengacu pada Lai dkk. (2021, Gambar 2). Durasi satu ronde bagi klien $i$ dihitung dengan Persamaan (2.2),

$$
t_i = \frac{|D_i| \cdot E}{s_i} + \frac{2M}{b_i} \tag{2.2}
$$

dengan $\vert D_i\vert$ jumlah data latih klien $i$, $E$ jumlah _local epoch_, dan $M$ ukuran model. Suku pertama adalah waktu komputasi, sedangkan suku kedua adalah waktu unduh dan unggah model. Karena FedAvg bersifat sinkron, durasi ronde $\tau_t$ ditentukan oleh klien terpilih yang paling lambat, sebagaimana Persamaan (2.3).

$$
\tau_t = \max_{i \in S_t} t_i \tag{2.3}
$$

Profil perangkat dibangkitkan dari aliran bilangan acak yang terpisah dari partisi data, sehingga kecepatan perangkat tidak berkorelasi dengan distribusi label. Hanya Oort yang menggunakan informasi $t_i$ dalam seleksi klien. Waktu simulasi ketiga strategi dicatat dengan cara yang sama agar dapat dibandingkan. Waktu simulasi tidak mencakup biaya komputasi di sisi server. Implementasi pembangkitan profil perangkat serta Persamaan (2.2) dan (2.3) ditunjukkan pada Gambar 2.9.

\[GAMBAR 2.9: sisipkan gambar/gambar_2_9_kode_simulasi_perangkat.png di sini\]

**Gambar 2.9** Implementasi simulasi heterogenitas perangkat (src/system/device_model.py, baris 93–115)

**Konfigurasi eksperimen.** Parameter pelatihan, parameter strategi yang mengikuti paper, parameter simulasi perangkat, dan target akurasi disajikan pada Tabel 2.4. Parameter yang disesuaikan dari paper telah diuraikan pada bagian strategi seleksi klien di atas.

**Tabel 2.4** Konfigurasi eksperimen

| **Kategori** | **Parameter** | **Nilai** | **Rujukan** |
| --- | --- | --- | --- |
| Pelatihan lokal | _Local epoch_ ($E$) | 3 | McMahan dkk. (2017) |
| | _Optimizer_ | SGD, _momentum_ 0,9 | — |
| | _Learning rate_ | 0,01 | — |
| | _Batch size_ | 32 | — |
| Oort | ε awal / laju penurunan / batas bawah | 0,9 / 0,98 per ronde / 0,2 | Lai dkk. (2021), §7.1 |
| | Faktor penalti klien lambat (_straggler_) | 2 | Lai dkk. (2021), §7.1 |
| | Pembatasan utilitas (_clipping_) / ambang kandidat (_cut-off_) | persentil ke-95 / 0,95 | Lai dkk. (2021), §4.2; penerapan _cut-off_ disesuaikan (penyesuaian kelima) |
| FairFedCS | σ | 0,6 | Shi dkk. (2023), §4.1 |
| | ε | $m/N$ = 0,1 | Shi dkk. (2023), §3.2 |
| Perangkat | Kecepatan komputasi $s_i$ | LogNormal(ln 200, 1) sampel/detik | Asumsi simulasi |
| | _Bandwidth_ $b_i$ | LogNormal(ln 5, 1) MB/detik | Asumsi simulasi |
| Target | Akurasi MNIST / CIFAR-10 | 85% / 70% | \[ISI: dasar penetapan target akurasi\] |

**Pelaksanaan eksperimen dan pencatatan data.** Seluruh 90 eksperimen dijalankan dengan konfigurasi di atas. Pada setiap ronde dicatat akurasi dan _loss_ model global pada data uji, akurasi model global pada data latih lokal setiap klien, daftar klien terpilih, serta durasi simulasi ronde. Setiap eksperimen menyimpan konfigurasi, metrik per ronde, catatan partisipasi klien, profil perangkat, metrik akhir, dan catatan (_log_) pelatihan, sehingga dapat direproduksi dan dianalisis ulang tanpa menjalankan ulang pelatihan. Kode sumber program disajikan pada Lampiran 1.

#### **2.4.3 Tahap Perhitungan Metrik**

Metrik pada Tabel 2.2 dihitung dari data yang dicatat pada setiap eksperimen.

**Metrik performa.** Akurasi global (A1) adalah persentase prediksi benar model global pada data uji terpusat setelah ronde terakhir. A_auc adalah rata-rata akurasi global dari ronde pertama hingga ronde terakhir. A_auc mencerminkan kecepatan konvergensi per ronde dan tetap terdefinisi walaupun target akurasi tidak tercapai, sehingga melengkapi T pada kondisi yang targetnya tidak tercapai.

**Metrik efisiensi waktu.** Ronde menuju target (A2) adalah ronde pertama ketika akurasi global mencapai atau melampaui target pada Tabel 2.4. Waktu menuju target (T) adalah jumlah durasi ronde berdasarkan Persamaan (2.3), dari ronde pertama hingga ronde A2, sebagaimana Persamaan (2.4). Metrik _time-to-accuracy_ ini merupakan metrik evaluasi utama pada Lai dkk. (2021, §2.2 dan §7). A2 dilaporkan berdampingan dengan T untuk menunjukkan apakah perbedaan waktu berasal dari jumlah ronde atau dari durasi setiap ronde. Kedua metrik tidak terdefinisi apabila target tidak tercapai.

$$
\mathrm{T} = \sum_{u=1}^{\mathrm{A2}} \tau_u \tag{2.4}
$$

Sebagai metrik pendukung, waktu simulasi seluruh pelatihan (T_total) dihitung sebagai jumlah durasi ke-100 ronde, sebagaimana Persamaan (2.5). Berbeda dengan T, T_total selalu terdefinisi, sehingga efisiensi waktu tetap dapat dibandingkan pada kondisi yang targetnya tidak tercapai oleh strategi mana pun. T_total juga menunjukkan apakah perbedaan durasi ronde antarstrategi bertahan sepanjang pelatihan, bukan hanya hingga target tercapai.

$$
\mathrm{T\_total} = \sum_{u=1}^{T} \tau_u, \quad T = 100 \tag{2.5}
$$

Klien terpilih pada setiap ronde direkonstruksi dari catatan partisipasi kumulatif, lalu durasi ronde dan waktu kumulatifnya dihitung sebagaimana ditunjukkan pada Gambar 2.10.

\[GAMBAR 2.10: sisipkan gambar/gambar_2_10_kode_waktu_simulasi.png di sini\]

**Gambar 2.10** Implementasi perhitungan waktu simulasi dan T (experiments/run_single.py, baris 540–557)

**Metrik keadilan akurasi.** Akurasi per klien $a_i$ diperoleh dengan mengevaluasi model global setelah ronde terakhir pada data latih lokal setiap klien. Karena itu, $a_i$ menggambarkan tingkat kesesuaian model global terhadap data milik setiap klien, bukan kemampuan generalisasi model pada data baru. Sesuai pengertian keadilan kinerja pada Subbab 1.2.4, keadilan akurasi diukur dengan simpangan baku akurasi antarklien (B1) pada Persamaan (2.6) (Li dkk., 2020a).

$$
\mathrm{B1} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(a_i - \bar{a})^2} \tag{2.6}
$$

Sebagai pelengkap, koefisien Gini akurasi (B2) (Gini, 1912) pada Persamaan (2.7) dilaporkan berdampingan dengan B1, dengan $a_{(1)} \le \dots \le a_{(N)}$ sebagai akurasi yang telah diurutkan.

$$
\mathrm{B2} = \frac{2\sum_{i=1}^{N} i \, a_{(i)} - (N+1)\sum_{i=1}^{N} a_{(i)}}{N \sum_{i=1}^{N} a_{(i)}} \tag{2.7}
$$

Karena B1 diambil dari satu ronde, nilainya dapat berfluktuasi antarronde. Oleh karena itu, B1 juga dihitung sebagai rata-rata lima ronde terakhir (B1_lastK). B1_lastK hanya digunakan untuk memeriksa apakah efek strategi pada B1 tetap ada bila fluktuasi tersebut diredam. Implementasi evaluasi akurasi per klien $a_i$ pada data latih lokal ditunjukkan pada Gambar 2.11.

\[GAMBAR 2.11: sisipkan gambar/gambar_2_11_kode_evaluasi_klien.png di sini\]

**Gambar 2.11** Implementasi evaluasi akurasi model global pada data latih lokal klien (src/client/fl_client.py, baris 244–268)

**Metrik keadilan partisipasi.** Misalkan $y_i$ adalah jumlah ronde klien $i$ terpilih selama $T$ ronde, dengan rata-rata $\bar{y}=Tm/N=10$. Keadilan partisipasi diukur dengan simpangan baku jumlah partisipasi (B3) pada Persamaan (2.8). Klien yang tidak pernah terpilih tetap dihitung dengan $y_i=0$. Sebagai acuan teoretis, seleksi acak seragam menghasilkan $y_i\sim \mathrm{Binomial}(T,m/N)$ dengan simpangan baku $\sqrt{100\times 0,1\times 0,9}=3,0$.

$$
\mathrm{B3} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i - \bar{y})^2} \tag{2.8}
$$

Karena FairFedCS mengejar keadilan yang relatif terhadap kualitas klien, digunakan pula metrik pendukung dari paper FairFedCS, yaitu _Jain's Fairness Index_ berbobot kualitas (B4) (Jain dkk., 1984; Shi dkk., 2023, Pers. (15)), sebagaimana Persamaan (2.9).

$$
\mathrm{B4} = \frac{\left(\sum_{i=1}^{N} y_i/z_i\right)^2}{N\sum_{i=1}^{N}(y_i/z_i)^2} \tag{2.9}
$$

Pada paper FairFedCS, kualitas klien didefinisikan sebagai $z_i = n_{\mathrm{class},i} \times (1 - p_{\mathrm{noisy},i})$, yaitu jumlah kelas yang dimiliki klien dikalikan dengan proporsi data yang tidak berderau, lalu dinormalisasi _min-max_ (Shi dkk., 2023, §4.3). Paper menuliskan normalisasi tersebut sebagai "_from [0.5, 1] to [0, 1]_" tanpa menyatakan arah pemetaannya secara tegas. Penelitian ini memetakan $z_i$ ke rentang $[0,5; 1]$. Alasannya, $z_i$ menjadi penyebut pada Persamaan (2.9), sehingga rentang yang memuat nol akan membuat B4 tidak terdefinisi untuk klien dengan kualitas terendah. Karena penelitian ini tidak menggunakan data berderau ($p_{\mathrm{noisy},i} = 0$), kualitas klien direpresentasikan oleh jumlah kelas yang dimilikinya. B4 bernilai antara $1/N$ dan $1$; semakin tinggi nilainya, semakin adil seleksinya. _Jain's Fairness Index_ tanpa bobot tidak dilaporkan secara terpisah karena, dengan $\bar{y}$ yang konstan, nilainya hanya merupakan transformasi dari B3 (Subbab 1.2.4), yaitu $1/\left(1+(\mathrm{B3}/\bar{y})^2\right)$.

#### **2.4.4 Tahap Analisis Data**

Analisis data terdiri atas statistik deskriptif, analisis pengaruh strategi dan tingkat label skew (rumusan masalah pertama dan kedua), serta analisis konsistensi lintas dataset (rumusan masalah ketiga). Seluruh uji menggunakan taraf signifikansi 0,05. Alur analisis ditunjukkan pada Gambar 2.12 dan keterkaitannya dengan rumusan masalah pada Tabel 2.5.

**Tabel 2.5** Keterkaitan rumusan masalah, metrik, dan teknik analisis

| **RM**                                                          | **Metrik**                                   | **Teknik analisis**                                                                                                     |
| --------------------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 1\. Pengaruh strategi terhadap akurasi global dan keadilan      | A1, A_auc, T, B1, B3 (utama); B4, T_total (pendukung) | ANOVA dua arah dan η²p; Kruskal–Wallis dan Mann–Whitney dengan koreksi Holm per dataset dan α (satu-satunya uji untuk T) |
| 2\. Pengaruh label skew terhadap trade-off akurasi dan keadilan | A1, B1                                       | ANOVA dua arah (efek α, interaksi strategi × α) dan η²p; Spearman A1–B1; Pareto frontier (pendukung)                     |
| 3\. Konsistensi pola lintas dataset                             | A1, A_auc, B1, B3 (utama); B4 (pendukung)    | ANOVA tiga arah (z-score) dan rank transform; perbandingan urutan strategi per α; Kendall τ                             |

\[GAMBAR 2.12: sisipkan diagram alur analisis data di sini\]

**Gambar 2.12** Alur analisis data

**Statistik deskriptif.** Setiap metrik dilaporkan sebagai rata-rata ± simpangan baku dari lima seed per kombinasi strategi, α, dan dataset, dengan interval kepercayaan 95% berbasis distribusi t (Student, 1908). Hasilnya divisualisasikan sebagai kurva akurasi per ronde, kurva akurasi terhadap waktu simulasi, dan sebaran antar-seed.

**Pengaruh strategi dan label skew (RM 1 dan 2).** Setiap dataset dianalisis terpisah dengan ANOVA dua arah (Fisher, 1925), dengan strategi dan α sebagai faktor antar-subjek: F(2,36) untuk efek strategi dan α, dan F(4,36) untuk interaksi. Jika interaksi signifikan, efek strategi dianalisis per nilai α. Besar efek dilaporkan dengan _partial eta squared_ (η²p), dengan batas 0,01 (kecil), 0,06 (sedang), dan 0,14 (besar) (Cohen, 1988). ANOVA diterapkan pada A1, A_auc, B1, B3, B4, dan T_total. T tidak diuji dengan ANOVA karena tidak terdefinisi pada eksperimen yang tidak mencapai target. Jika efek strategi atau interaksi pada B1 signifikan, ANOVA yang sama diulang pada B1_lastK untuk memeriksa apakah efeknya bertahan.

**Uji asumsi dan konfirmasi non-parametrik.** Normalitas residual diuji dengan uji Shapiro–Wilk (Shapiro & Wilk, 1965) dan homogenitas varians dengan uji Levene (Levene, 1960). Karena replikasi per sel kecil, kesimpulan ANOVA dikonfirmasi dengan uji non-parametrik jika salah satu asumsi tidak terpenuhi. Uji ini menggunakan uji Kruskal–Wallis (Kruskal & Wallis, 1952) per kombinasi dataset dan α, dilanjutkan uji Mann–Whitney _U_ dua sisi (Mann & Whitney, 1947) untuk tiga pasangan strategi dengan koreksi Holm (Holm, 1979). Uji yang sama dipakai untuk T. Sel yang targetnya tidak tercapai oleh strategi mana pun dilaporkan "tidak tercapai" dan tidak diuji. Dengan lima observasi per kelompok, nilai _p_ dua sisi terkecil yang mungkin dihasilkan uji Mann–Whitney adalah 0,0079, sehingga daya uji ini terbatas dan hasil yang tidak signifikan tidak ditafsirkan sebagai bukti tidak adanya perbedaan.

**Trade-off akurasi dan keadilan (RM 2).** Korelasi Spearman (Spearman, 1904) antara A1 dan B1 dihitung pada seluruh eksperimen per dataset. Korelasi negatif berarti akurasi tinggi disertai ketimpangan rendah, sehingga tidak ada trade-off. Secara pendukung, Pareto frontier (Pareto, 1906) dibuat per kombinasi dataset dan α dari nilai rata-rata. Dominasi ditentukan sesuai definisi pada Subbab 1.2.5, dengan A1 sebagai tujuan yang dimaksimalkan dan B1 sebagai tujuan yang diminimalkan. Dominasi dengan selisih lebih kecil dari simpangan baku antar-seed tidak ditafsirkan secara kuat.

**Konsistensi lintas dataset (RM 3).** Yang dibandingkan adalah pola, bukan nilai absolut. Karena skala akurasi kedua dataset berbeda, setiap metrik terlebih dahulu distandarkan per dataset dengan _z-score_ pada Persamaan (2.10),

$$
z = \frac{x - \bar{x}_{\mathrm{dataset}}}{s_{\mathrm{dataset}}} \tag{2.10}
$$

dengan $x$ nilai metrik suatu eksperimen, serta $\bar{x}_{\mathrm{dataset}}$ dan $s_{\mathrm{dataset}}$ rata-rata dan simpangan baku metrik tersebut pada seluruh eksperimen dataset yang sama. Konsistensi kemudian dinilai melalui tiga analisis:

1. **ANOVA tiga arah** (strategi × α × dataset, 90 eksperimen) pada data hasil Persamaan (2.10), agar interaksi mencerminkan perbedaan pola dan bukan skala. Efek utama dataset menjadi nol dan tidak ditafsirkan. Konsistensi dinilai dari interaksi strategi × dataset F(2,72), strategi × α × dataset F(4,72), dan α × dataset F(2,72). Interaksi tidak signifikan dengan η²p < 0,06 ditafsirkan sebagai tidak ada bukti perbedaan pola, bukan bukti pola identik. Nilai p dari analisis dengan rank transformation (Conover & Iman, 1981) dilaporkan berdampingan.
2. **Perbandingan urutan strategi**: pada tiap α, urutan tiga strategi dibandingkan antara MNIST dan CIFAR-10, lalu dihitung berapa dari tiga α yang urutannya sama. Perbedaan urutan pada selisih yang tidak signifikan dianggap variasi acak.
3. **Koefisien korelasi peringkat Kendall τ** (Kendall, 1938) antara nilai rata-rata sel di MNIST dan di CIFAR-10. Untuk dua daftar yang dibandingkan, τ adalah selisih antara jumlah pasangan yang urutannya searah dan jumlah pasangan yang urutannya berlawanan, dibagi jumlah seluruh pasangan, sebagaimana Persamaan (2.11). Nilai τ = 1 berarti urutan identik, τ = 0 berarti tidak ada hubungan urutan, dan τ = −1 berarti urutan terbalik. Digunakan versi τ_b yang mengoreksi nilai kembar. τ dihitung dalam dua bentuk. Bentuk pertama membandingkan kesembilan sel strategi × α sekaligus, sehingga mencerminkan kesamaan pola gabungan strategi dan α. Bentuk kedua membandingkan urutan tiga strategi pada setiap α, lalu dirata-ratakan atas tiga nilai α. Bentuk kedua inilah yang mengukur konsistensi pola strategi, karena tidak dipengaruhi efek α yang sama di kedua dataset. Dengan hanya tiga strategi, τ dalam α hanya dapat bernilai −1, −1/3, 1/3, atau 1, sehingga dilaporkan secara deskriptif tanpa nilai _p_.

$$
\tau = \frac{n_c - n_d}{n_c + n_d} \tag{2.11}
$$

dengan $n_c$ jumlah pasangan yang urutannya searah dan $n_d$ jumlah pasangan yang urutannya berlawanan. Persamaan (2.11) adalah bentuk tanpa nilai kembar; τ_b menyesuaikan penyebutnya bila terdapat nilai kembar.

### **Daftar Pustaka**

Beutel, D. J., Topal, T., Mathur, A., Qiu, X., Fernandez-Marques, J., Gao, Y., Sani, L., Li, K. H., Parcollet, T., de Gusmão, P. P. B., & Lane, N. D. (2020). Flower: A friendly federated learning research framework. _arXiv:2007.14390_. <https://arxiv.org/abs/2007.14390>

Cohen, J. (1988). _Statistical power analysis for the behavioral sciences_ (2nd ed.). Lawrence Erlbaum Associates.

Conover, W. J., & Iman, R. L. (1981). Rank transformations as a bridge between parametric and nonparametric statistics. _The American Statistician, 35_(3), 124–129. <https://doi.org/10.1080/00031305.1981.10479327>

Fisher, R. A. (1925). _Statistical methods for research workers_. Oliver and Boyd.

Gini, C. (1912). _Variabilità e mutabilità: Contributo allo studio delle distribuzioni e delle relazioni statistiche_. C. Cuppini.

Holm, S. (1979). A simple sequentially rejective multiple test procedure. _Scandinavian Journal of Statistics, 6_(2), 65–70.

Hsu, T. M. H., Qi, H., & Brown, M. (2019). Measuring the effects of non-identical data distribution for federated visual classification. _arXiv:1909.06335_. <https://arxiv.org/abs/1909.06335>

Jain, R., Chiu, D.-M., & Hawe, W. R. (1984). _A quantitative measure of fairness and discrimination for resource allocation in shared computer systems_ (DEC-TR-301). Digital Equipment Corporation.

Krizhevsky, A. (2009). _Learning multiple layers of features from tiny images_ (Technical Report). University of Toronto.

Kendall, M. G. (1938). A new measure of rank correlation. _Biometrika, 30_(1–2), 81–93. <https://doi.org/10.1093/biomet/30.1-2.81>

Kruskal, W. H., & Wallis, W. A. (1952). Use of ranks in one-criterion variance analysis. _Journal of the American Statistical Association, 47_(260), 583–621.

Lai, F., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2021). Oort: Efficient federated learning via guided participant selection. Dalam _Proceedings of the 15th USENIX Symposium on Operating Systems Design and Implementation (OSDI)_ (hlm. 19–35). <https://www.usenix.org/conference/osdi21/presentation/lai>

LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. _Proceedings of the IEEE, 86_(11), 2278–2324.

Levene, H. (1960). Robust tests for equality of variances. Dalam I. Olkin (Ed.), _Contributions to probability and statistics_ (hlm. 278–292). Stanford University Press.

Li, Q., Diao, Y., Chen, Q., & He, B. (2022). Federated learning on non-IID data silos: An experimental study. Dalam _Proceedings of the 38th IEEE International Conference on Data Engineering (ICDE)_ (hlm. 965–978).

Li, T., Sanjabi, M., Beirami, A., & Smith, V. (2020a). Fair resource allocation in federated learning. Dalam _International Conference on Learning Representations (ICLR)_. <https://arxiv.org/abs/1905.10497>

Liu, Z., Chen, Y., Yu, H., Liu, Y., & Cui, L. (2022). GTG-Shapley: Efficient and accurate participant contribution evaluation in federated learning. _ACM Transactions on Intelligent Systems and Technology, 13_(4), Artikel 60. <https://doi.org/10.1145/3501811>

Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is stochastically larger than the other. _The Annals of Mathematical Statistics, 18_(1), 50–60.

McMahan, B., Moore, E., Ramage, D., Hampson, S., & y Arcas, B. A. (2017). Communication-efficient learning of deep networks from decentralized data. Dalam _Proceedings of the 20th International Conference on Artificial Intelligence and Statistics (AISTATS)_ (hlm. 1273–1282). <https://arxiv.org/abs/1602.05629>

Pareto, V. (1906). _Manuale di economia politica_. Società Editrice Libraria.

Shapiro, S. S., & Wilk, M. B. (1965). An analysis of variance test for normality (complete samples). _Biometrika, 52_(3–4), 591–611.

Shi, Y., Liu, Z., Shi, Z., & Yu, H. (2023). Fairness-aware client selection for federated learning. Dalam _2023 IEEE International Conference on Multimedia and Expo (ICME)_ (hlm. 324–329). <https://doi.org/10.1109/ICME55011.2023.00063>

Spearman, C. (1904). The proof and measurement of association between two things. _The American Journal of Psychology, 15_(1), 72–101. <https://doi.org/10.2307/1412159>

Student. (1908). The probable error of a mean. _Biometrika, 6_(1), 1–25. <https://doi.org/10.2307/2331554>

Vallat, R. (2018). Pingouin: Statistics in Python. _Journal of Open Source Software, 3_(31), 1026.
