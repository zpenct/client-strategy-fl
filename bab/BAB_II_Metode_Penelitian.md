# Catatan Revisi Bab II (hapus bagian ini sebelum naskah dikumpulkan)

Sumber: `Bab 2 - Draft Hasil - Fayzul Haq.md`. Draf tersebut tidak diubah dan disimpan sebagai bahan lampiran pemetaan rumus ke kode.

**Tabel R.1** Daftar perubahan

| No. | Bagian | Tindakan | Alasan |
|---|---|---|---|
| 1 | Sistematika bab | Disusun menjadi 2.1 Tempat dan Waktu, 2.2 Instrumen, 2.3 Rancangan Penelitian, dan 2.4 Tahapan Penelitian. Subbab 2.4 dibagi mengikuti empat blok alur sistem: data, eksperimen, perhitungan metrik, dan analisis | Pedoman membebaskan struktur sesuai karakter penelitian dan meminta metode ditulis dengan sekuen yang benar. Penelitian ini berupa *pipeline* eksperimen, sehingga urutan alur sistem adalah sekuen yang paling alami. Prosedur juga tidak lagi ditempatkan di akhir bab |
| 2 | Kotak **Bukti**, nomor baris, nama fungsi, berkas, perintah, *hash commit* | Dihapus dari badan teks dan diganti satu paragraf reproduksi yang merujuk ke lampiran | Bab II berisi metode, bukan dokumentasi kode |
| 3 | Rumus Oort, FairFedCS, dan FedAvg | Diringkas dan dirujuk ke landasan teori. Modifikasi terhadap paper dijelaskan rinci | Pedoman: metode yang sudah terpublikasi cukup dirujuk, sedangkan modifikasinya harus dijelaskan |
| 4 | Karakteristik partisi | **Dikembalikan ke Bab II** (Tabel 2.3 dan Gambar 2.2), dengan tambahan kolom data klien terbesar dan koefisien variasi. Semua angka dihitung ulang dari berkas partisi | Partisi adalah kondisi eksperimen yang dibangkitkan peneliti, bukan jawaban rumusan masalah. Pedoman meminta pembaca dapat memvalidasi cara data diperoleh, dan tabel ini menunjukkan bahwa *label skew* terbentuk sesuai rancangan |
| 5 | Hasil validasi implementasi | Disebut singkat di 2.4.2 (jumlah *unit test* yang lulus). Verifikasi JFI dihapus | Validasi instrumen merupakan bagian metode |
| 6 | Catatan revisi dari proposal, catatan internal penulis | Dihapus | Bukan bagian naskah |
| 7 | Batasan penelitian | Dipindah ke Bab I (`bab/BAB_I_Batasan_Penelitian.md`) | Sesuai sistematika program studi |
| 8 | Rujukan hasil | Diarahkan ke Bab III (Hasil dan Pembahasan) | Mengikuti pola bab pada pedoman |
| 9 | Daftar pustaka | Entri yang belum dicek ke sumber aslinya diberi tanda [PERLU VERIFIKASI] | Hanya Lai dkk. (2021) dan Shi dkk. (2023) yang sudah dicocokkan dengan PDF |

**Gambar 2.1 (`gambar/gambar_2_1_alur_sistem.png`) perlu diperbarui di draw.io** agar sesuai dengan isi bab ini:

1. Beri label empat blok: **Persiapan Data**, **Eksperimen**, **Perhitungan Metrik**, **Analisis**. Saat ini hanya dua blok yang berlabel ("54 Eksperimen" dan "Evaluasi").
2. Ganti "54 Eksperimen" menjadi "90 Eksperimen (3 strategi × 3 α × 2 dataset × 5 *seed*)".
3. Tambahkan kotak "Bangkitkan profil perangkat (simulasi heterogenitas)" di awal blok Eksperimen.
4. Ganti "Round ke-x?" menjadi "Ronde < 100?" dan tukar label panahnya: Ya kembali ke seleksi klien, Tidak keluar dari *loop*.
5. Pecah "Evaluasi global" menjadi dua kotak: "Evaluasi model global pada data uji" dan "Evaluasi per klien pada data latih lokal", lalu tambahkan "Catat partisipasi dan durasi simulasi ronde".
6. Ubah isi blok metrik menjadi: A1, A_auc, A2, T (performa dan waktu); B1, B2 (keadilan akurasi); B3, B4 (keadilan partisipasi).
7. Ubah isi blok analisis menjadi: statistik deskriptif; ANOVA dua arah + uji asumsi + Kruskal–Wallis/Mann–Whitney-Holm (RM1, RM2); Spearman dan *Pareto frontier* (RM2); ANOVA tiga arah, urutan strategi, dan Kendall τ (RM3). Hapus kode C1/C2 yang sudah tidak dipakai.
8. Perbaiki ejaan: "perfomance" → "performance-based", "fairnases-aware" → "fairness-aware", "client" → "klien".

**Gambar 2.2** disalin dari keluaran *notebook* analisis. Label sumbunya masih berbahasa Inggris ("Client", "Class Label", "% samples"). Sebaiknya diganti menjadi "Klien", "Kelas", dan "Persentase sampel (%)" sebelum naskah final.

Bagian yang masih memerlukan data atau keputusan penulis ditandai **[ISI: ...]**.

---

# BAB II
# METODE PENELITIAN

Bab ini menguraikan tempat dan waktu penelitian, instrumen yang digunakan, rancangan penelitian, serta tahapan penelitian. Tahapan penelitian disusun mengikuti alur sistem eksperimen, yaitu persiapan data, pelaksanaan eksperimen, perhitungan metrik, dan analisis data. Uraian dibuat cukup rinci agar prosedur yang digunakan untuk memperoleh data pada Bab III dapat divalidasi dan diulang.

## 2.1 Tempat dan Waktu Penelitian

Penelitian ini dilaksanakan di [ISI: nama lokasi penelitian, mis. Laboratorium ..., Departemen Teknik Informatika, Fakultas Teknik, Universitas Hasanuddin] pada [ISI: bulan dan tahun mulai] hingga [ISI: bulan dan tahun selesai].

## 2.2 Instrumen Penelitian

### 2.2.1 Perangkat Keras

Eksperimen utama dijalankan pada satu komputer di [ISI: nama laboratorium] dengan spesifikasi [ISI: prosesor, jumlah inti, dan kapasitas RAM]. Pelatihan dilakukan sepenuhnya menggunakan CPU, dengan alokasi satu inti CPU untuk setiap klien virtual. Pengembangan program, pengujian kode, dan analisis data dilakukan pada komputer pribadi dengan prosesor Intel Core i9-11900H (16 *thread*) dan RAM 16 GB. Seluruh 90 eksperimen utama dijalankan pada mesin yang sama untuk meminimalkan variasi akibat perbedaan perangkat keras.

### 2.2.2 Perangkat Lunak

Perangkat lunak yang digunakan dalam penelitian ini disajikan pada Tabel 2.1.

**Tabel 2.1** Perangkat lunak yang digunakan

| Perangkat lunak | Versi | Fungsi |
|---|---|---|
| Python | 3.12.3 | Bahasa pemrograman |
| Flower (flwr) | 1.32.0 | Kerangka kerja simulasi *federated learning* (Beutel dkk., 2020) |
| Ray | 2.55.1 | Mesin eksekusi klien virtual pada simulasi Flower |
| PyTorch / torchvision | 2.12.1 / 0.27.1 | Pelatihan model dan pemuatan dataset |
| NumPy, pandas | 2.5.0; 3.0.3 | Pengolahan data hasil eksperimen |
| SciPy, pingouin | 1.18.0; 0.6.1 | Uji statistik (Vallat, 2018) |
| matplotlib, seaborn | 3.11.0; 0.13.2 | Visualisasi |

## 2.3 Rancangan Penelitian

### 2.3.1 Jenis Penelitian

Penelitian ini merupakan penelitian kuantitatif dengan pendekatan eksperimen berbasis simulasi komputer [ISI: rujukan buku metodologi penelitian yang digunakan sesuai pedoman program studi]. Penelitian ini membandingkan tiga strategi *client selection* (seleksi klien) pada algoritma *Federated Averaging* (FedAvg) dalam lingkungan *federated learning* (pembelajaran terfederasi) tersimulasi, dengan data yang mengalami *label distribution skew* (ketimpangan distribusi label antarklien). Data penelitian berupa nilai metrik performa, efisiensi waktu, dan keadilan yang diperoleh dari setiap eksperimen. Data tersebut kemudian dianalisis secara statistik untuk menjawab ketiga rumusan masalah.

### 2.3.2 Desain Eksperimen

Penelitian ini menggunakan desain faktorial lengkap 3 × 3 × 2, yaitu tiga strategi seleksi klien, tiga tingkat *label skew*, dan dua dataset. Setiap kombinasi direplikasi dengan lima *seed* (benih bilangan acak), yaitu 42, 123, 456, 789, dan 1024, sehingga diperoleh 90 eksperimen. Pada setiap kombinasi dataset, tingkat *label skew*, dan *seed*, ketiga strategi dijalankan dengan partisi data, inisialisasi model, dan profil perangkat yang identik. Dengan demikian, perbedaan hasil antarstrategi dapat diatribusikan pada cara seleksi klien.

Unit observasi dalam penelitian ini adalah satu eksperimen, yaitu satu kali pelatihan *federated learning* selama 100 ronde untuk satu kombinasi strategi, dataset, α, dan *seed*. Setiap eksperimen menghasilkan satu nilai untuk setiap metrik, sehingga setiap metrik memiliki 90 observasi, dengan lima observasi untuk setiap sel strategi × α × dataset.

Setiap eksperimen melibatkan *N* = 50 klien. Pada setiap ronde, *m* = 5 klien (10%) dipilih untuk berpartisipasi. Fraksi partisipasi yang kecil ini dipilih karena sesuai dengan kondisi yang menjadi dasar rancangan kedua algoritma pembanding, yaitu hanya sebagian kecil populasi klien yang dilibatkan pada setiap ronde [PERLU VERIFIKASI: rujukan pada Lai dkk. (2021) dan Shi dkk. (2023) yang menyatakan kondisi tersebut]. Jumlah ronde ditetapkan *T* = 100 sehingga setiap klien diharapkan terpilih rata-rata *T*·*m*/*N* = 10 kali.

### 2.3.3 Variabel Penelitian dan Definisi Operasional

Variabel penelitian beserta definisi operasionalnya disajikan pada Tabel 2.2. Rumus setiap metrik variabel terikat diuraikan pada Subbab 2.4.3.

**Tabel 2.2** Variabel penelitian dan definisi operasional

| Jenis | Variabel | Definisi operasional | Level atau indikator |
|---|---|---|---|
| Bebas | Strategi seleksi klien | Aturan yang digunakan server untuk memilih *m* klien pada setiap ronde | *Random selection*; *performance-based selection* (Oort); *fairness-aware selection* (FairFedCS) |
| Bebas | Tingkat *label skew* | Parameter konsentrasi α distribusi Dirichlet yang digunakan untuk membagi data latih ke klien. Semakin kecil α, semakin timpang distribusi label | 0,1 (berat); 0,5 (sedang); 1,0 (ringan) |
| Bebas | Dataset | Dataset klasifikasi citra yang digunakan. Pada rumusan masalah ketiga, dataset berperan sebagai faktor yang diuji konsistensinya | MNIST; CIFAR-10 |
| Terikat | Akurasi global | Persentase prediksi benar model global pada data uji | A1, A_auc, A2 |
| Terikat | Efisiensi waktu | Waktu simulasi kumulatif hingga akurasi global mencapai target | T, total waktu simulasi |
| Terikat | Keadilan per-klien (keadilan akurasi) | Tingkat sebaran akurasi model global di antara klien | B1, B2 |
| Terikat | Keadilan partisipasi | Tingkat sebaran jumlah keikutsertaan klien selama pelatihan | B3, B4 |
| Kontrol | Konfigurasi pelatihan | Hiperparameter pelatihan, arsitektur model, partisi data, dan profil perangkat | Identik untuk ketiga strategi |

## 2.4 Tahapan Penelitian

Penelitian diawali dengan studi literatur mengenai *federated learning* dan algoritma FedAvg (McMahan dkk., 2017), permasalahan data *non-independent and identically distributed* (Non-IID) beserta cara simulasinya (Hsu dkk., 2019; Li dkk., 2022), strategi seleksi klien Oort (Lai dkk., 2021) dan FairFedCS (Shi dkk., 2023), serta metode statistik untuk desain faktorial. Hasil studi literatur tersebut menjadi dasar perancangan sistem eksperimen yang alurnya ditunjukkan pada Gambar 2.1.

![Alur sistem penelitian](gambar/gambar_2_1_alur_sistem.png)

**Gambar 2.1** Alur sistem penelitian [ISI: perbarui gambar sesuai catatan revisi]

Alur sistem terdiri atas empat tahap yang berurutan. Tahap pertama adalah persiapan data, yaitu memuat dataset dan mempartisinya ke klien (Subbab 2.4.1). Tahap kedua adalah eksperimen, yaitu menjalankan pelatihan *federated learning* dengan setiap strategi seleksi klien (Subbab 2.4.2). Tahap ketiga adalah perhitungan metrik dari data yang dicatat selama eksperimen (Subbab 2.4.3). Tahap keempat adalah analisis statistik untuk menjawab rumusan masalah (Subbab 2.4.4). Hasil analisis kemudian digunakan untuk menarik kesimpulan.

### 2.4.1 Tahap Persiapan Data

**Dataset.** Penelitian ini menggunakan dua dataset *benchmark* klasifikasi citra dengan tingkat kompleksitas yang berbeda. Dataset pertama adalah MNIST (LeCun dkk., 1998), yang terdiri atas 70.000 citra *grayscale* (skala keabuan) digit tulisan tangan berukuran 28 × 28 piksel dalam 10 kelas. Dataset kedua adalah CIFAR-10 (Krizhevsky, 2009), yang terdiri atas 60.000 citra RGB berukuran 32 × 32 piksel dalam 10 kelas objek. Citra dikonversi menjadi tensor dan dinormalisasi per kanal. Untuk MNIST digunakan rata-rata 0,1307 dan simpangan baku 0,3081, sedangkan untuk CIFAR-10 digunakan rata-rata (0,4914; 0,4822; 0,4465) dan simpangan baku (0,2023; 0,1994; 0,2010). Augmentasi data tidak dilakukan.

**Pembagian data latih dan data uji.** Pembagian data latih dan data uji mengikuti pembagian standar yang disediakan oleh masing-masing dataset, yaitu 60.000 data latih dan 10.000 data uji untuk MNIST, serta 50.000 data latih dan 10.000 data uji untuk CIFAR-10. Seluruh data latih dipartisi ke 50 klien tanpa menyisihkan data validasi. Data uji tidak dibagikan ke klien, tetapi disimpan secara terpusat di server untuk mengevaluasi model global.

**Partisi Dirichlet.** Kondisi *label skew* dibangkitkan dengan partisi Dirichlet (Hsu dkk., 2019), yang digunakan sebagai standar *benchmark* data Non-IID oleh Li dkk. (2022). Untuk setiap kelas *k*, vektor proporsi alokasi data kelas tersebut ke *N* klien diambil dari distribusi Dirichlet simetris pada Persamaan (2.1).

$$
\mathbf{p}_k = (p_{k,1}, \dots, p_{k,N}) \sim \mathrm{Dir}(\alpha \cdot \mathbf{1}_N) \tag{2.1}
$$

Klien *i* menerima $\lfloor p_{k,i} \cdot |D_k| \rfloor$ sampel kelas *k*, dengan $|D_k|$ jumlah data latih kelas *k*. Sisa sampel akibat pembulatan dibagikan secara bergiliran mulai dari klien pertama, sehingga seluruh data latih terdistribusi. Karena proporsi diambil secara independen untuk setiap kelas, partisi Dirichlet juga menimbulkan ketimpangan jumlah data antarklien (*quantity skew*), terutama pada nilai α yang kecil (Li dkk., 2022). Partisi dibangkitkan satu kali untuk setiap kombinasi dataset, α, dan *seed*, sehingga terdapat 2 × 3 × 5 = 30 partisi. Setiap partisi disimpan ke penyimpanan lokal, lalu digunakan bersama oleh ketiga strategi.

**Karakteristik partisi yang dihasilkan.** Karakteristik ketiga puluh partisi disajikan pada Tabel 2.3. Ada tiga ukuran yang digunakan. Proporsi kelas dominan adalah persentase sampel dari kelas terbanyak pada seorang klien. Jumlah kelas yang tidak dimiliki adalah banyaknya kelas yang sama sekali tidak terdapat pada data klien. Koefisien variasi jumlah data adalah simpangan baku jumlah data antarklien dibagi rata-ratanya.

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

Tabel 2.3 menunjukkan bahwa ketiga nilai α menghasilkan tingkat *label skew* yang berbeda secara jelas dan konsisten pada kedua dataset. Pada α = 0,1, rata-rata sekitar 65% data seorang klien berasal dari satu kelas, dan setiap klien rata-rata tidak memiliki 3,6–3,8 dari 10 kelas. Pada α = 1,0, proporsi kelas dominan turun menjadi sekitar 28–29%, mendekati 10% pada distribusi seragam, dan hampir semua klien memiliki seluruh kelas. Ketimpangan jumlah data juga paling besar pada α = 0,1. Pada CIFAR-10, klien terkecil hanya memiliki 2 sampel, sementara klien terbesar memiliki 4.869 sampel. Jumlah total sampel pada setiap partisi sama dengan jumlah data latih (60.000 untuk MNIST dan 50.000 untuk CIFAR-10), yang menunjukkan bahwa tidak ada data yang hilang dalam proses partisi.

Gambar 2.2 memperlihatkan proporsi label pada setiap klien untuk MNIST dengan *seed* 42. Pada α = 0,1, sebagian besar klien didominasi oleh satu atau dua kelas, terlihat dari sel berwarna gelap yang terpusat. Pada α = 1,0, warna tersebar merata di seluruh kelas.

![Proporsi label per klien pada MNIST](gambar/gambar_2_2_partisi_heatmap_mnist.png)

**Gambar 2.2** Proporsi label per klien pada MNIST (*N* = 50, *seed* 42) untuk α = 0,1 (kiri), 0,5 (tengah), dan 1,0 (kanan). Warna yang lebih gelap menunjukkan persentase sampel yang lebih besar.

### 2.4.2 Tahap Eksperimen

**Model.** Model yang digunakan adalah *Convolutional Neural Network* (CNN, jaringan saraf konvolusional) yang disesuaikan dengan masing-masing dataset. Arsitekturnya disajikan pada Tabel 2.4. Arsitektur dipilih berdasarkan kesesuaian dengan dataset, bukan untuk mengoptimalkan akurasi, karena fokus penelitian ini adalah perbandingan strategi seleksi klien. Ukuran parameter model adalah 0,74 MB untuk MNIST dan 4,28 MB untuk CIFAR-10. Nilai ini digunakan dalam simulasi waktu komunikasi.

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

**Prosedur pelatihan.** Pelatihan *federated learning* mengikuti algoritma FedAvg (McMahan dkk., 2017), yang konsepnya telah diuraikan pada [ISI: nomor subbab landasan teori tentang FedAvg]. Sebelum ronde pertama, model global diinisialisasi dan profil perangkat setiap klien dibangkitkan. Setiap ronde kemudian terdiri atas lima langkah. Pertama, server memilih *m* klien dengan strategi yang diuji. Kedua, server mengirimkan model global kepada klien terpilih. Ketiga, setiap klien terpilih melatih model pada data lokalnya selama *E* *epoch* dengan *stochastic gradient descent* (SGD). Keempat, server mengagregasi parameter lokal dengan rata-rata berbobot jumlah data latih setiap klien. Kelima, model global hasil agregasi dievaluasi pada data uji terpusat dan pada data latih lokal seluruh 50 klien. Langkah tersebut diulang hingga ronde ke-100. Ketiga strategi menggunakan prosedur pelatihan dan agregasi yang identik, sehingga perbedaannya hanya terletak pada langkah pertama.

**Strategi *random selection*.** Strategi ini memilih *m* klien secara acak seragam tanpa pengembalian, sehingga setiap klien memiliki peluang terpilih yang sama, yaitu *m*/*N*, pada setiap ronde (McMahan dkk., 2017). Strategi ini berperan sebagai pembanding dasar (*baseline*).

**Strategi *performance-based selection* (Oort).** Oort (Lai dkk., 2021), yang konsep dan rumusnya diuraikan pada [ISI: nomor subbab landasan teori tentang Oort], memprioritaskan klien dengan manfaat statistik terbesar per satuan waktu. Utilitas setiap klien disusun dari tiga komponen. Komponen pertama adalah utilitas statistik, yang dihitung dari besarnya *loss* pelatihan pada data lokal. Komponen kedua adalah ketidakpastian temporal, yang menaikkan utilitas klien yang lama tidak terpilih. Komponen ketiga adalah utilitas sistem, yang memberi penalti pada klien dengan durasi pelatihan melebihi durasi ronde yang diinginkan. Durasi ronde yang diinginkan diatur oleh mekanisme *pacer*. Seleksi dilakukan dengan kombinasi eksploitasi terhadap klien berutilitas tinggi dan eksplorasi terhadap klien yang belum pernah dipilih, dengan peluang eksplorasi yang lebih besar bagi klien yang lebih cepat.

Implementasi Oort dalam penelitian ini memiliki empat penyesuaian terhadap paper. Pertama, utilitas statistik dirata-ratakan atas paling banyak 10 laporan *loss* terakhir untuk meredam fluktuasi. Kedua, durasi ronde yang diinginkan ditetapkan sebagai persentil ke-30 dari durasi seluruh klien, lalu dinaikkan 5 poin persentil apabila total utilitas statistik menurun, mengikuti implementasi resmi Oort pada FedScale (Lai dkk., 2022). Ketiga, jendela evaluasi *pacer* ditetapkan *W* = 5 ronde, lebih pendek daripada *W* = 20 pada paper Oort, karena jumlah ronde dalam penelitian ini hanya 100. Keempat, mekanisme pembatasan partisipasi pada paper Oort, yaitu mengeluarkan klien dari daftar eksploitasi setelah terpilih lebih dari 10 kali, tidak diaktifkan.

**Strategi *fairness-aware selection* (FairFedCS).** FairFedCS (Shi dkk., 2023), yang konsep dan rumusnya diuraikan pada [ISI: nomor subbab landasan teori tentang FairFedCS], menyeimbangkan kinerja model dan keadilan seleksi melalui optimasi Lyapunov. Kontribusi setiap klien terpilih diukur dengan *Shapley Value* (Shapley, 1953). Setelah setiap ronde, klien terpilih dengan *Shapley Value* tidak negatif memperoleh penambahan satu pada parameter reputasi *a*ᵢ, sedangkan klien dengan *Shapley Value* negatif memperoleh penambahan satu pada parameter *b*ᵢ. Reputasi kemudian dihitung dengan *Beta Reputation System* (Jøsang & Ismail, 2002). Ketidakadilan yang terakumulasi pada klien yang tidak terpilih dicatat dalam antrean virtual (*virtual queue*), dengan laju sebanding reputasinya. Klien kemudian diurutkan berdasarkan *Client Suitability Index* (CSI), yaitu jumlah reputasi yang diberi bobot σ dan panjang antreannya, lalu *m* klien dengan nilai tertinggi dipilih. Keadilan yang dikejar FairFedCS adalah keadilan seleksi yang sebanding dengan reputasi klien, bukan pemerataan partisipasi mutlak (Shi dkk., 2023, §2).

Implementasi FairFedCS dalam penelitian ini memiliki tiga penyesuaian terhadap paper. Pertama, *Shapley Value* dihitung secara eksak dengan enumerasi seluruh 2⁵ = 32 subset klien terpilih pada setiap ronde, menggantikan aproksimasi GTG-*Shapley* (Liu dkk., 2022) yang digunakan pada paper. Model setiap subset diperoleh dengan mengagregasi parameter lokal anggota subset tersebut menggunakan rata-rata berbobot FedAvg, sedangkan model untuk subset kosong adalah model global sebelum pelatihan pada ronde tersebut. Faktor normalisasinya menggunakan bentuk baku 1/*m* yang memenuhi aksioma efisiensi. Fungsi nilai yang digunakan adalah akurasi model subset pada data uji terpusat, yaitu data uji yang sama dengan yang digunakan untuk mengevaluasi akurasi global. Kedua, parameter reputasi diinisialisasi dengan *a*ᵢ = *b*ᵢ = 1, sedangkan paper menggunakan *a*ᵢ = *b*ᵢ = 0. Kedua inisialisasi menghasilkan reputasi awal 0,5, tetapi inisialisasi dalam penelitian ini membuat reputasi berubah lebih lambat. Ketiga, karena penelitian ini tidak menggunakan *label noise*, skenario klien dengan label rusak pada paper tidak direproduksi.

**Simulasi heterogenitas perangkat.** Seluruh klien dijalankan pada satu mesin, sehingga perbedaan kemampuan perangkat antarklien disimulasikan. Pendekatan ini mengikuti metodologi evaluasi Lai dkk. (2021, §7.1), yang mengemulasikan waktu eksekusi perangkat alih-alih mengukurnya pada perangkat fisik. Setiap klien *i* diberi profil tetap berupa kecepatan komputasi $s_i$ (sampel/detik) dan *bandwidth* $b_i$ (MB/detik) yang dibangkitkan dari distribusi log-normal pada Persamaan (2.2).

$$
s_i \sim \mathrm{LogNormal}(\ln 200,\; 1), \qquad b_i \sim \mathrm{LogNormal}(\ln 5,\; 1) \tag{2.2}
$$

Pemilihan distribusi log-normal beserta parameternya merupakan asumsi simulasi dalam penelitian ini. Sebaran kecepatan sekitar satu orde besaran mengacu pada Lai dkk. (2021, Gambar 2). Durasi satu ronde bagi klien *i* adalah jumlah waktu komputasi serta waktu unduh dan unggah model, sebagaimana Persamaan (2.3),

$$
t_i = \frac{|D_i| \cdot E}{s_i} + \frac{2M}{b_i} \tag{2.3}
$$

dengan $|D_i|$ jumlah data latih klien *i*, *E* jumlah *local epoch*, dan *M* ukuran parameter model dalam MB. Karena FedAvg bersifat sinkron, durasi ronde *t* ditentukan oleh klien terpilih yang paling lambat, sebagaimana Persamaan (2.4).

$$
\tau_t = \max_{i \in S_t} t_i \tag{2.4}
$$

Profil perangkat dibangkitkan dari aliran bilangan acak yang terpisah dari partisi data, sehingga kecepatan perangkat tidak berkorelasi dengan distribusi label. Hanya Oort yang menggunakan informasi $t_i$ dalam seleksi klien. Waktu simulasi strategi *random selection* dan FairFedCS tetap dicatat dengan cara yang sama agar ketiganya dapat dibandingkan. Waktu simulasi tidak mencakup biaya komputasi di sisi server.

**Konfigurasi eksperimen.** Nilai parameter pelatihan, parameter setiap strategi, dan parameter simulasi perangkat disajikan pada Tabel 2.5.

**Tabel 2.5** Konfigurasi eksperimen

| Kategori | Parameter | Nilai | Rujukan |
|---|---|---|---|
| Simulasi | Jumlah klien (*N*) | 50 | — |
| | Klien per ronde (*m*) | 5 (10%) | — |
| | Jumlah ronde (*T*) | 100 | — |
| Pelatihan lokal | *Local epoch* (*E*) | 3 | McMahan dkk. (2017) |
| | *Optimizer* | SGD, *momentum* 0,9 | — |
| | *Learning rate* | 0,01 | — |
| | *Batch size* | 32 | — |
| Oort | ε awal / laju penurunan / batas bawah | 0,9 / 0,98 per ronde / 0,2 | Lai dkk. (2021), §7.1 |
| | Faktor penalti klien lambat (*straggler*) | 2 | Lai dkk. (2021), §7.1 |
| | Pembatasan utilitas (*clipping*) / ambang kandidat (*cut-off*) | persentil ke-95 / 0,95 | Lai dkk. (2021), §4.2 |
| | *Pacer*: persentil awal / kenaikan / jendela *W* | 30 / 5 / 5 ronde | Lai dkk. (2022) |
| | Riwayat *loss* | 10 laporan terakhir | — |
| | Pembatasan partisipasi | Tidak diaktifkan | — |
| FairFedCS | σ | 0,6 | Shi dkk. (2023), §4.1 |
| | ε | *m*/*N* = 0,1 | Shi dkk. (2023), §3.2 |
| | Inisialisasi reputasi | *a*ᵢ = *b*ᵢ = 1 | — |
| Perangkat | Kecepatan komputasi | LogNormal(ln 200, 1) sampel/detik | Lai dkk. (2021), Gambar 2 (sebaran) |
| | *Bandwidth* | LogNormal(ln 5, 1) MB/detik | Lai dkk. (2021), Gambar 2 (sebaran) |
| Target | Akurasi MNIST / CIFAR-10 | 85% / 70% | [ISI: dasar penetapan target akurasi] |

**Validasi implementasi.** Sebelum eksperimen utama dijalankan, kebenaran implementasi diverifikasi melalui tiga cara. Cara pertama adalah *unit testing* (pengujian unit) terhadap komponen utama, yaitu rumus utilitas Oort, *pacer*, eksplorasi berbobot kecepatan, reputasi dan antrean FairFedCS, aksioma efisiensi *Shapley Value*, model perangkat, dan metrik B4. Seluruh 52 *unit test* yang disusun dinyatakan lulus. Cara kedua adalah uji *pipeline* satu ronde untuk setiap strategi, guna memastikan tidak terjadi galat dan nilai metrik berada pada rentang yang valid. Cara ketiga adalah pembandingan nilai B3 pada *random selection* dengan nilai teoretis distribusi Binomial (Subbab 2.4.3).

**Pelaksanaan eksperimen dan pencatatan data.** Seluruh 90 eksperimen dijalankan dengan konfigurasi pada Tabel 2.5. Pada setiap ronde dicatat akurasi dan *loss* model global pada data uji, akurasi model global pada data latih lokal setiap klien, daftar klien terpilih, serta durasi simulasi ronde. Setiap eksperimen menyimpan konfigurasi, metrik per ronde, catatan partisipasi klien, profil perangkat, metrik akhir, dan catatan (*log*) pelatihan. Dengan demikian, setiap eksperimen dapat direproduksi dan dianalisis ulang tanpa menjalankan ulang pelatihan. Kode sumber, perintah eksekusi eksperimen dan analisis, serta pemetaan setiap persamaan pada bab ini ke bagian kode yang mengimplementasikannya disajikan pada [ISI: nomor lampiran].

### 2.4.3 Tahap Perhitungan Metrik

Metrik evaluasi dihitung dari data yang dicatat pada setiap eksperimen. Metrik dikelompokkan ke dalam tiga dimensi, yaitu performa model, efisiensi waktu, dan keadilan (*fairness*). Keadilan dibedakan menjadi keadilan akurasi dan keadilan partisipasi karena keduanya mengukur aspek yang berbeda. Ringkasan metrik disajikan pada Tabel 2.6.

**Tabel 2.6** Ringkasan metrik evaluasi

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

**Metrik performa.** Akurasi global (A1) adalah akurasi model global $w_T$ pada data uji terpusat $D_{uji}$ setelah ronde terakhir, sebagaimana Persamaan (2.5).

$$
\mathrm{A1} = \frac{1}{|D_{uji}|} \sum_{(x,y) \in D_{uji}} \mathbb{1}\left[\hat{y}(x; w_T) = y\right] \times 100\% \tag{2.5}
$$

Sebagai metrik pendukung, digunakan rata-rata akurasi global sepanjang ronde (A_auc) pada Persamaan (2.6). Metrik ini mencerminkan kecepatan konvergensi per ronde dan tetap terdefinisi walaupun target akurasi tidak tercapai.

$$
\mathrm{A\_auc} = \frac{1}{T} \sum_{t=1}^{T} \mathrm{Acc}(w_t) \tag{2.6}
$$

Ronde menuju target (A2) adalah ronde pertama ketika akurasi global mencapai atau melampaui target (MNIST 85%, CIFAR-10 70%). Karena A2 tidak terdefinisi apabila target tidak tercapai, metrik ini hanya dilaporkan secara deskriptif.

**Metrik efisiensi waktu.** Waktu menuju target (T) adalah waktu simulasi kumulatif berdasarkan Persamaan (2.4) hingga akurasi global pertama kali mencapai target, sebagaimana Persamaan (2.7). Metrik *time-to-accuracy* ini merupakan metrik evaluasi utama pada Lai dkk. (2021, §2.2 dan §7). Sebagai pelengkap, dilaporkan pula total waktu simulasi seluruh *T* ronde.

$$
\mathrm{T} = \sum_{u=1}^{\mathrm{A2}} \tau_u \tag{2.7}
$$

**Metrik keadilan akurasi.** Akurasi per klien $a_i$ diperoleh dengan mengevaluasi model global setelah ronde terakhir pada data latih lokal setiap klien, untuk seluruh *N* klien. Karena itu, $a_i$ menggambarkan tingkat kesesuaian model global terhadap data milik setiap klien, bukan kemampuan generalisasi model pada data baru di setiap klien. Keadilan akurasi diukur dengan simpangan baku akurasi antarklien (B1) pada Persamaan (2.8), yang lazim digunakan dalam kajian keadilan *federated learning* (Li dkk., 2020).

$$
\mathrm{B1} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(a_i - \bar{a})^2} \tag{2.8}
$$

Sebagai konfirmasi, digunakan koefisien Gini akurasi (B2) (Gini, 1912) pada Persamaan (2.9), dengan $a_{(1)} \le \dots \le a_{(N)}$ sebagai akurasi yang telah diurutkan.

$$
\mathrm{B2} = \frac{2\sum_{i=1}^{N} i \, a_{(i)} - (N+1)\sum_{i=1}^{N} a_{(i)}}{N \sum_{i=1}^{N} a_{(i)}} \tag{2.9}
$$

Sebagai uji ketahanan, B1 dan B2 juga dihitung sebagai rata-rata lima ronde terakhir. Versi B1 ini disebut B1_lastK.

**Metrik keadilan partisipasi.** Misalkan $y_i$ adalah jumlah ronde klien *i* terpilih selama *T* ronde, dengan rata-rata $\bar{y} = Tm/N = 10$. Keadilan partisipasi diukur dengan simpangan baku jumlah partisipasi (B3) pada Persamaan (2.10). Klien yang tidak pernah terpilih tetap dihitung dengan $y_i = 0$.

$$
\mathrm{B3} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i - \bar{y})^2} \tag{2.10}
$$

Sebagai acuan teoretis, seleksi acak seragam menghasilkan $y_i \sim \mathrm{Binomial}(T, m/N)$ dengan simpangan baku $\sqrt{100 \times 0{,}1 \times 0{,}9} = 3{,}0$.

Karena FairFedCS mengejar keadilan yang relatif terhadap kualitas klien, digunakan pula metrik evaluasi dari paper FairFedCS, yaitu *Jain's Fairness Index* berbobot kualitas (B4) (Jain dkk., 1984; Shi dkk., 2023, Pers. (15)), sebagaimana Persamaan (2.11).

$$
\mathrm{B4} = \frac{\left(\sum_{i=1}^{N} y_i/z_i\right)^2}{N\sum_{i=1}^{N}(y_i/z_i)^2} \tag{2.11}
$$

Pada paper FairFedCS, kualitas klien didefinisikan sebagai $z_i = n_{class,i} \times (1 - p_{noisy,i})$, lalu dinormalisasi *min-max* ke rentang [0,5; 1] (Shi dkk., 2023, §4.3). Karena penelitian ini tidak menggunakan *label noise* ($p_{noisy,i} = 0$), kualitas klien direpresentasikan oleh jumlah kelas yang dimiliki klien tersebut. B4 bernilai antara 1/*N* dan 1; semakin tinggi nilainya, semakin adil seleksinya. *Jain's Fairness Index* tanpa bobot tidak dilaporkan secara terpisah. Hal ini karena dengan $\bar{y}$ yang konstan, nilainya hanya merupakan transformasi dari B3, yaitu $1/(1 + (\mathrm{B3}/\bar{y})^2)$.

### 2.4.4 Tahap Analisis Data

Analisis data dilakukan dalam tiga bagian. Bagian pertama adalah statistik deskriptif. Bagian kedua adalah analisis pengaruh strategi dan tingkat *label skew* untuk menjawab rumusan masalah pertama dan kedua. Bagian ketiga adalah analisis konsistensi lintas dataset untuk menjawab rumusan masalah ketiga. Seluruh uji menggunakan tingkat signifikansi 0,05. Keterkaitan antara rumusan masalah, metrik, dan teknik analisis dirangkum pada Tabel 2.7.

**Tabel 2.7** Keterkaitan rumusan masalah, metrik, dan teknik analisis

| Rumusan masalah | Metrik | Teknik analisis |
|---|---|---|
| Pertama: pengaruh strategi seleksi terhadap akurasi global dan keadilan antarklien pada berbagai tingkat *label skew* | A1, A_auc, T, B1, B3, B4 | ANOVA dua arah (efek strategi) dan η²p; uji asumsi; Kruskal–Wallis per sel; Mann–Whitney dengan koreksi Holm (termasuk T) |
| Kedua: pengaruh tingkat *label skew* terhadap *trade-off* akurasi dan keadilan per-klien serta signifikansinya | A1, B1, B2, B1_lastK, B3 | ANOVA dua arah (efek α dan interaksi strategi × α) dan η²p; korelasi Spearman A1–B1; *Pareto frontier* |
| Ketiga: konsistensi pola akurasi global dan keadilan per-klien pada ketiga strategi lintas MNIST dan CIFAR-10 sepanjang α | A1, B1 (utama); A_auc, B1_lastK (pendukung); B3, B4 (pembanding) | ANOVA tiga arah dengan *z-score* dan *rank*; kesamaan urutan strategi per α; Kendall τ; *Pareto frontier* (pendukung) |

**Statistik deskriptif.** Setiap metrik dilaporkan sebagai rata-rata ± simpangan baku dari lima *seed* untuk setiap kombinasi strategi, α, dan dataset. Statistik ini disertai interval kepercayaan 95% berbasis distribusi *t* (Student, 1908) pada Persamaan (2.12),

$$
\bar{x} \pm t_{0{,}975;\,n-1} \frac{s}{\sqrt{n}}, \qquad n = 5,\; t_{0{,}975;\,4} = 2{,}776 \tag{2.12}
$$

dengan $\bar{x}$ rata-rata dan *s* simpangan baku antar-*seed*. Hasil juga divisualisasikan dalam bentuk kurva akurasi per ronde, kurva akurasi terhadap waktu simulasi, dan sebaran hasil antar-*seed*.

**Analisis pengaruh strategi dan tingkat *label skew*.** Rumusan masalah pertama dan kedua dijawab dengan menganalisis setiap dataset secara terpisah. Pengaruh strategi, α, dan interaksi keduanya diuji dengan *two-way analysis of variance* (ANOVA dua arah) (Fisher, 1925), dengan strategi dan α sebagai faktor antar-subjek. Dengan 3 × 3 sel dan lima replikasi, derajat bebasnya adalah F(2, 36) untuk efek strategi dan efek α, serta F(4, 36) untuk interaksi. Efek utama strategi menjawab rumusan masalah pertama, sedangkan efek utama α dan interaksi strategi × α menjawab rumusan masalah kedua. Apabila interaksi signifikan, efek utama strategi tidak ditafsirkan secara terpisah, tetapi dianalisis lebih lanjut pada setiap nilai α. Besar efek dilaporkan dengan *partial eta squared* pada Persamaan (2.13), dengan interpretasi 0,01 (kecil), 0,06 (sedang), dan 0,14 (besar) (Cohen, 1988).

$$
\eta_p^2 = \frac{SS_{efek}}{SS_{efek} + SS_{galat}} \tag{2.13}
$$

ANOVA diterapkan pada A1, A_auc, B1, B2, B1_lastK, B3, B4, dan total waktu simulasi. A2 dan T tidak diuji dengan ANOVA karena tidak terdefinisi pada eksperimen yang tidak mencapai target. Asumsi normalitas diuji dengan uji Shapiro–Wilk (Shapiro & Wilk, 1965) pada residual ANOVA, yaitu selisih setiap observasi dengan rata-rata selnya. Asumsi homogenitas varians antarsel diuji dengan uji Levene (Levene, 1960). Karena jumlah replikasi per sel kecil (*n* = 5), kesimpulan ANOVA dikonfirmasi dengan uji non-parametrik apabila salah satu asumsi tidak terpenuhi.

Uji non-parametrik dilakukan pada setiap kombinasi dataset dan α. Pengaruh strategi diuji dengan uji Kruskal–Wallis (Kruskal & Wallis, 1952). Apabila hasilnya signifikan, dilakukan uji lanjut Mann–Whitney *U* dua sisi (Mann & Whitney, 1947) untuk ketiga pasangan strategi. Untuk mengendalikan peluang kesalahan tipe I akibat tiga perbandingan, nilai *p* disesuaikan dengan koreksi Holm (Holm, 1979) pada Persamaan (2.14),

$$
p^{Holm}_{(k)} = \max_{j \le k} \left\{ \min\left[1,\; (K - j + 1)\, p_{(j)}\right] \right\} \tag{2.14}
$$

dengan $p_{(1)} \le \dots \le p_{(K)}$ nilai *p* yang telah diurutkan dan *K* = 3 jumlah perbandingan. Uji yang sama diterapkan pada metrik T. Sel yang targetnya tidak tercapai oleh strategi mana pun dilaporkan sebagai "tidak tercapai" dan tidak diuji. Dengan lima observasi per kelompok, nilai *p* dua sisi terkecil yang mungkin dihasilkan uji Mann–Whitney adalah 0,0079.

Ada atau tidaknya *trade-off* antara akurasi global dan keadilan per-klien (rumusan masalah kedua) diuji dengan korelasi Spearman (Spearman, 1904) antara A1 dan B1 pada seluruh eksperimen di setiap dataset. Korelasi negatif menunjukkan bahwa akurasi yang tinggi disertai ketimpangan yang rendah, sehingga tidak terjadi *trade-off*. Korelasi Spearman antara jumlah partisipasi dan kualitas klien juga dihitung untuk menjelaskan perilaku FairFedCS.

Sebagai analisis pendukung, keseimbangan akurasi dan keadilan setiap strategi dianalisis dengan *Pareto frontier* (Pareto, 1906) pada setiap kombinasi dataset dan α, berdasarkan nilai rata-rata. Strategi *A* dinyatakan mendominasi strategi *B* apabila A1 strategi *A* tidak lebih rendah dan nilai keadilannya tidak lebih buruk daripada strategi *B*, dengan sedikitnya satu perbandingan yang lebih baik secara tegas. B2 digunakan sebagai acuan utama keadilan, sedangkan B1 dan B3 sebagai pembanding. Karena analisis ini didasarkan pada rata-rata tanpa memperhitungkan variasi antar-*seed*, dominasi dengan selisih yang lebih kecil daripada simpangan baku antar-*seed* tidak ditafsirkan secara kuat.

**Analisis konsistensi lintas dataset.** Rumusan masalah ketiga menanyakan apakah pola akurasi global dan keadilan per-klien pada ketiga strategi sepanjang rentang α sama antara MNIST dan CIFAR-10. Yang dibandingkan adalah pola, bukan nilai absolutnya. Akurasi global diwakili oleh A1 dengan A_auc sebagai pendukung, sedangkan keadilan per-klien diwakili oleh B1 dengan B1_lastK sebagai pendukung. B3 dan B4 disertakan sebagai pembanding keadilan partisipasi. Konsistensi dinilai melalui tiga analisis yang saling melengkapi.

Analisis pertama adalah ANOVA tiga arah dengan faktor strategi × α × dataset pada gabungan 90 eksperimen. Karena skala akurasi kedua dataset sangat berbeda, setiap metrik terlebih dahulu distandarkan per dataset dengan *z-score* pada Persamaan (2.15).

$$
z = \frac{x - \bar{x}_{dataset}}{s_{dataset}} \tag{2.15}
$$

Tanpa standardisasi, efek dataset akan mendominasi, dan interaksi dengan dataset akan mencerminkan perbedaan skala, bukan perbedaan pola. Akibat standardisasi, efek utama dataset bernilai nol dan tidak ditafsirkan. Konsistensi dinilai dari tiga interaksi berikut:

1. strategi × dataset, F(2, 72), untuk menilai apakah pengaruh strategi berbeda antardataset;
2. strategi × α × dataset, F(4, 72), untuk menilai apakah pola strategi sepanjang α berbeda antardataset;
3. α × dataset, F(2, 72), untuk menilai apakah pengaruh *label skew* berbeda antardataset.

Interaksi yang tidak signifikan dengan η²p kecil (< 0,06) ditafsirkan sebagai tidak adanya bukti perbedaan pola, bukan sebagai bukti bahwa pola kedua dataset identik. Sebagai uji ketahanan terhadap pelanggaran asumsi normalitas, analisis diulang dengan transformasi peringkat (*rank transformation*) per dataset sebagai pengganti *z-score* (Conover & Iman, 1981).

Analisis kedua adalah perbandingan urutan strategi. Pada setiap nilai α, urutan ketiga strategi berdasarkan rata-rata metrik dibandingkan antara MNIST dan CIFAR-10, lalu dihitung berapa dari tiga nilai α yang menghasilkan urutan yang sama. Perbedaan urutan pada metrik yang selisih antarstrateginya tidak signifikan ditafsirkan sebagai variasi acak, bukan inkonsistensi.

Analisis ketiga adalah koefisien korelasi peringkat Kendall τ (Kendall, 1938) antara sembilan rata-rata sel strategi × α pada MNIST dan sembilan sel pada CIFAR-10. Nilai τ pada sembilan sel dapat tinggi hanya karena pengaruh α yang kuat dan searah pada kedua dataset. Oleh karena itu, τ juga dihitung di dalam setiap nilai α (antara tiga strategi), yang hanya mengukur kesamaan urutan strategi. Kesamaan strategi yang berada pada *Pareto frontier* pada setiap α antara kedua dataset digunakan sebagai bukti pendukung.

Hasil ketiga bagian analisis tersebut digunakan untuk menjawab rumusan masalah sesuai keterkaitan pada Tabel 2.7. Kesimpulan kemudian dirumuskan beserta saran penelitian lanjutan.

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

Kendall, M. G. (1938). A new measure of rank correlation. *Biometrika, 30*(1–2), 81–93. [PERLU VERIFIKASI]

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
