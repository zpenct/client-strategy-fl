# Baca ini
- Tolong cek proposalku di Skripsi.md, jadikan itu sebagai baseline, tapi tolong kamu sesuakna dengan kondisi currentnya, sebab ada beberapa perubahan dari proposalnya.
- Isi dari Bab 1 Pendahuluan adalah, Latar belakang, Landasan Teori, Rumusan masalah, Tujuan, Manfaaat, dan Lingkup Peneltian(Batasan masalah)
- Hal2 yg sudah terimpementasikan pada sistem tapi belum terupdate di Prosola(skripsi.md), tolog sekalian kamu sesuakna di Bab 1 ini.
- Pastikan menggunakna sumber yg kredibel dan dapat dipastikan keberadaannya(prioritaskan 5 tahun terakhir untuk claim2 utama), buatkan daftar pustakanya

---

# Catatan Penyusunan Bab I (hapus bagian ini sebelum naskah dikumpulkan)

Sumber awal: `skripsi.md` (proposal, tidak diubah). Bab ini disesuaikan dengan kondisi penelitian saat ini (`current.md`, `docs/current-context.md`, dan `bab/Bab_II_Metode Peneltian.md`).

**Tabel C.1** Perubahan dari proposal

| Aspek | Proposal | Bab I ini | Keterangan |
|---|---|---|---|
| Jumlah klien / klien per ronde | 10 / 5 (50%) | 50 / 5 (10%) | Sesuai eksperimen akhir |
| Jumlah ronde | 20 | 100 | Sesuai eksperimen akhir |
| Replikasi | 3 *seed* (54 eksperimen) | 5 *seed* (90 eksperimen) | Sesuai eksperimen akhir |
| Heterogenitas perangkat | Tidak ada | Disimulasikan (log-normal), Oort memakai utilitas sistem dan *pacer* | Diterapkan sejak 3 Oktober 2026 |
| Metrik | A1, A2, B1, B2, B3 | Ditambah A_auc, T, B4, dan B1_lastK, dengan peran utama/pendukung/pelengkap | Mengikuti Tabel 2.2 Bab II |
| Teknik analisis | ANOVA dua arah dan *Pareto frontier* | Ditambah Kruskal–Wallis, Mann–Whitney + Holm, Spearman, dan ANOVA tiga arah *z-score* | Mengikuti Tabel 2.6 Bab II |
| Rumusan masalah ketiga | Mencari nilai α saat *fairness-aware selection* optimal | Menguji konsistensi pola lintas dataset | RM3 versi final di `current.md` |
| Tujuan ketiga | Mengidentifikasi kondisi optimal tiap strategi | Menguji konsistensi pola lintas dataset | Menyesuaikan RM3 |
| Landasan teori | Belum ada | Subbab 1.2 baru | Permintaan struktur bab |
| Penelitian terkait | Tabel di proposal | Tabel 1.1, hanya klaim yang sudah dicek ke sumber | Lihat Tabel C.2 |

**Tabel C.2** Klaim proposal yang diubah atau dihapus

| Klaim di proposal | Tindakan | Alasan |
|---|---|---|
| FedAvg menurunkan akurasi hingga 26% pada klien minoritas (Zhang dkk., 2022) | Dihapus | Angka ini tidak ditemukan pada abstrak maupun ringkasan FedLC. Yang dipakai hanya klaim kualitatifnya |
| Power-of-Choice memperbesar *accuracy variance* hingga 2× (Cho dkk., 2022) | Dihapus | Tidak ditemukan pada sumber. Yang dipakai adalah klaim terverifikasi: konvergensi hingga 3× lebih cepat dan akurasi hingga 10% lebih tinggi, dengan *trade-off* terhadap bias solusi |
| Kairouz dkk. menyatakan interaksi *fairness* seleksi klien dan Non-IID sebagai *open problem* utama | Diperlunak | Daftar isi sumber hanya memastikan adanya bab keadilan dan sumber bias (Bab 6) serta pembahasan data Non-IID. Kalimat yang lebih spesifik tidak dapat dipastikan |
| *Label skew* adalah bentuk Non-IID yang paling sering dijumpai | Diperlunak | Tidak ditemukan sumber yang menyatakannya. Yang terverifikasi: Li dkk. (2022) menemukan *label skew* lebih menantang daripada *quantity skew* |
| Oort cenderung memilih klien yang sama berulang kali | Dihapus dari Tabel 1.1 | Bukan pernyataan paper Oort. Paper Oort hanya menyatakan bahwa metode seleksi sebelumnya tidak mendukung keadilan |
| Fu dkk. (2023): penulis "Fu, Zhang, Geng, Zhang, & Li" | Diperbaiki | Penulis yang benar: Fu, Zhang, Gao, Zhang, dan Liu |
| Diao dkk. (2023) | Diperbaiki menjadi 2024 | Terbit di AAAI-24 |
| Shi dkk. (2022) di tabel penelitian terkait | Diperbaiki menjadi 2023 | Terbit di ICME 2023 |

Hal yang perlu ditindaklanjuti:
- **Bab II** masih memuat [ISI: nomor subbab landasan teori ...]. Isi dengan **Subbab 1.2.1** (FedAvg) dan **Subbab 1.2.3** (Oort dan FairFedCS).
- Gambar 1.1 diambil dari proposal (Gambar 1). Simpan ke `bab/gambar/gambar_1_1_alur_fedavg.png`.
- Rujukan bertanda [PERLU VERIFIKASI] belum dapat dipastikan rinciannya (nomor terbitan atau halaman). Keberadaan sumbernya sudah dicek.
- Daftar pustaka Bab I dan Bab II nantinya digabung menjadi satu daftar pustaka skripsi.

---

# BAB I
# PENDAHULUAN

## 1.1 Latar Belakang

*Federated learning* (FL, pembelajaran terfederasi) merupakan paradigma pembelajaran mesin terdistribusi yang memungkinkan sejumlah klien melatih model bersama tanpa mengirimkan data mentahnya ke server pusat (McMahan dkk., 2017). Setiap klien melatih model pada data lokalnya, lalu server hanya menerima dan menggabungkan pembaruan parameter model. Pendekatan ini relevan untuk domain yang datanya sensitif dan sulit dikumpulkan secara terpusat, seperti layanan kesehatan (Nguyen dkk., 2022) dan perangkat bergerak (Kairouz dkk., 2021).

Salah satu tantangan mendasar FL adalah heterogenitas data antarklien, yaitu kondisi data yang tidak *independent and identically distributed* (Non-IID) (Kairouz dkk., 2021; Zhu dkk., 2021). Data setiap klien mencerminkan pola penggunaan pemiliknya, sehingga distribusinya dapat berbeda jauh dari distribusi populasi (McMahan dkk., 2017). Salah satu bentuknya adalah *label distribution skew* (selanjutnya disebut *label skew*), yaitu kondisi ketika proporsi kelas pada setiap klien berbeda dari proporsi kelas secara keseluruhan. Sebagai ilustrasi, dalam sistem FL untuk diagnosis medis yang melibatkan beberapa rumah sakit, satu rumah sakit dapat didominasi kasus penyakit kardiovaskular, sedangkan rumah sakit lain didominasi kasus penyakit pernapasan. Studi *benchmark* menunjukkan bahwa akurasi FedAvg menurun seiring meningkatnya tingkat *label skew* (Hsu dkk., 2019), dan bahwa *label skew* lebih menantang daripada ketimpangan jumlah data (*quantity skew*) (Li dkk., 2022). Secara teoretis, heterogenitas data juga memperlambat konvergensi FedAvg (Li dkk., 2020b).

Dampak *label skew* tidak hanya berupa turunnya akurasi model global. Model global dapat bekerja baik pada sebagian klien tetapi buruk pada klien lain yang distribusi datanya berbeda. Ketimpangan kinerja antarklien ini melahirkan persoalan keadilan (*fairness*) dalam FL, yang mendorong pengembangan metode untuk membuat kinerja model lebih merata di antara klien (Li dkk., 2020a; Shi dkk., 2024). Kairouz dkk. (2021) juga menempatkan keadilan dan sumber bias sebagai salah satu kelompok masalah terbuka dalam FL.

Sejumlah penelitian mengatasi *label skew* dari sisi pelatihan dan agregasi model. FedLC mengoreksi *logit* pada fungsi *loss* lokal berdasarkan frekuensi setiap kelas (Zhang dkk., 2022). FedConcat mengganti rata-rata berbobot dengan penggabungan (*concatenation*) model lokal, dan pada versi pracetaknya melaporkan peningkatan akurasi rata-rata sekitar 4% pada CIFAR-10 dan 8% pada CIFAR-100 dibandingkan metode pembanding (Diao dkk., 2024). Pendekatan semacam ini mengubah cara model dilatih atau digabungkan, tetapi tidak mengatur klien mana yang dilibatkan pada setiap ronde. Padahal, distribusi data yang membentuk model global juga ditentukan oleh klien yang terpilih untuk berpartisipasi.

Pada setiap ronde FL, server umumnya hanya melibatkan sebagian klien, karena tidak semua perangkat tersedia dan jumlah klien yang berkomunikasi perlu dibatasi (Fu dkk., 2023; Németh dkk., 2022). Selain datanya, klien juga berbeda dalam kecepatan komputasi dan *bandwidth*-nya (Lai dkk., 2021; Ye dkk., 2023). Karena FedAvg bersifat sinkron, klien yang lambat dapat memperpanjang durasi setiap ronde. Oleh karena itu, strategi seleksi klien memengaruhi akurasi model, waktu pelatihan, dan keadilan perlakuan terhadap klien.

Strategi seleksi klien yang dikaji dalam literatur dapat dikelompokkan ke dalam tiga pendekatan. Pertama, *random selection* memilih klien secara acak seragam dan merupakan mekanisme dasar FedAvg (McMahan dkk., 2017). Kedua, *performance-based selection* memprioritaskan klien yang diperkirakan paling bermanfaat bagi pelatihan. Oort, misalnya, menggabungkan utilitas statistik berbasis *loss* pelatihan dengan utilitas sistem berbasis kecepatan perangkat, dan melaporkan peningkatan *time-to-accuracy* sebesar 1,2×–14,1× serta akurasi akhir 1,3%–9,8% (Lai dkk., 2021). Power-of-Choice, yang memilih klien dengan *loss* lokal tinggi, dapat konvergen hingga 3× lebih cepat dengan akurasi hingga 10% lebih tinggi daripada *random selection*, tetapi dengan konsekuensi bias pada solusi yang dicapai (Cho dkk., 2022). Ketiga, *fairness-aware selection* memasukkan keadilan ke dalam aturan seleksi. RBCS-F menjamin tingkat keterpilihan jangka panjang setiap klien (Huang dkk., 2021), sedangkan FairFedCS menyeimbangkan reputasi klien dengan antrean ketidakadilan melalui optimasi Lyapunov. FairFedCS melaporkan keadilan seleksi 19,6% lebih tinggi dan akurasi 0,73% lebih tinggi dibandingkan pembanding terbaiknya (Shi dkk., 2023). Shi dkk. (2023) juga menyatakan bahwa keseimbangan antara pertimbangan kinerja dan keadilan dalam seleksi klien masih merupakan masalah terbuka.

Ketiga pendekatan tersebut umumnya dievaluasi pada skenario yang berbeda. Oort dievaluasi pada dataset dengan partisi alami dan berfokus pada *time-to-accuracy* (Lai dkk., 2021). FairFedCS dievaluasi pada skenario klien dengan label rusak dan dibandingkan dengan *random*, *greedy*, RBFF, dan RBCS-F, tetapi tidak dengan Oort (Shi dkk., 2023). Sementara itu, studi yang memvariasikan tingkat *label skew* secara terkontrol melalui partisi Dirichlet berfokus pada algoritma pelatihan dan agregasi, bukan pada strategi seleksi klien (Hsu dkk., 2019; Li dkk., 2022). Sejauh penelusuran penulis, perbandingan ketiga pendekatan seleksi dalam satu kerangka eksperimen yang sama masih terbatas. Perbandingan yang dimaksud mencakup berbagai tingkat *label skew*; akurasi, efisiensi waktu, dan keadilan antarklien sekaligus; serta pengujian konsistensi pola pada lebih dari satu dataset.

Penelitian ini berupaya mengisi kesenjangan tersebut dengan membandingkan *random selection*, Oort, dan FairFedCS pada algoritma FedAvg secara empiris dalam simulasi menggunakan kerangka kerja Flower (Beutel dkk., 2020). Tingkat *label skew* dikontrol dengan parameter Dirichlet α ∈ {0,1; 0,5; 1,0} pada dua dataset dengan kompleksitas berbeda, yaitu MNIST dan CIFAR-10. Heterogenitas perangkat juga disimulasikan, sehingga keunggulan Oort dalam *time-to-accuracy* dapat dievaluasi. Hasilnya dianalisis secara statistik untuk mengetahui pengaruh strategi seleksi dan tingkat *label skew* terhadap akurasi dan keadilan, serta konsistensi pola tersebut antara kedua dataset.

## 1.2 Landasan Teori

### 1.2.1 *Federated Learning* dan *Federated Averaging*

Dalam FL, terdapat *N* klien, dan klien *k* memiliki data lokal $D_k$ berukuran $n_k$, dengan $n = \sum_k n_k$. Tujuan pelatihan adalah memperoleh parameter model *w* yang meminimalkan *loss* rata-rata berbobot seluruh klien, sebagaimana Persamaan (1.1) (McMahan dkk., 2017),

$$
\min_{w} F(w) = \sum_{k=1}^{N} \frac{n_k}{n} F_k(w) \tag{1.1}
$$

dengan $F_k(w)$ rata-rata *loss* model pada data klien *k*. Karena data tidak dapat dikumpulkan, $F(w)$ tidak dapat diminimalkan secara langsung oleh server.

*Federated Averaging* (FedAvg) menyelesaikan masalah tersebut secara bertahap dalam sejumlah ronde komunikasi (McMahan dkk., 2017). Pada ronde *t*, server memilih himpunan klien $S_t$ dan mengirimkan model global $w^t$. Setiap klien terpilih melatih model tersebut pada data lokalnya dengan *stochastic gradient descent* (SGD) selama *E* *epoch*, lalu mengirimkan parameter hasil pelatihannya $w_k^{t+1}$. Server kemudian menggabungkan parameter tersebut dengan rata-rata berbobot jumlah data, sebagaimana Persamaan (1.2).

$$
w^{t+1} = \sum_{k \in S_t} \frac{n_k}{\sum_{j \in S_t} n_j} \, w_k^{t+1} \tag{1.2}
$$

Alur satu ronde FedAvg ditunjukkan pada Gambar 1.1. Dengan beberapa *epoch* pelatihan lokal per ronde, FedAvg dapat mengurangi jumlah ronde komunikasi secara signifikan dibandingkan pembaruan gradien per langkah (McMahan dkk., 2017).

![Alur federated averaging](gambar/gambar_1_1_alur_fedavg.png)

**Gambar 1.1** Alur satu ronde *federated averaging* [ISI: gambar dari proposal, beserta sumbernya]

### 1.2.2 Data Non-IID dan *Label Skew*

Data Non-IID dalam FL dapat berupa beberapa bentuk ketimpangan, antara lain ketimpangan distribusi fitur (*feature distribution skew*), ketimpangan distribusi label (*label distribution skew*), dan ketimpangan jumlah data (*quantity skew*) (Kairouz dkk., 2021; Zhu dkk., 2021). Pada *label skew*, distribusi marginal label $P_k(y)$ berbeda antarklien, walaupun hubungan antara fitur dan label pada setiap kelas dapat sama.

Pada kondisi *label skew*, model lokal setiap klien cenderung menyesuaikan diri dengan kelas yang dominan pada data lokalnya. Akibatnya, arah pembaruan parameter antarklien berbeda dan rata-ratanya dapat menyimpang dari arah optimal untuk distribusi global (Zhu dkk., 2021). Penyimpangan ini menyebabkan konvergensi yang lebih lambat dan akurasi model global yang lebih rendah (Hsu dkk., 2019; Li dkk., 2020b).

Dalam penelitian, *label skew* umumnya disimulasikan dengan partisi Dirichlet (Hsu dkk., 2019). Untuk setiap kelas, proporsi data kelas tersebut yang diterima setiap klien diambil dari distribusi Dirichlet dengan parameter konsentrasi α. Nilai α yang kecil menghasilkan proporsi yang sangat timpang, sehingga setiap klien hanya memiliki sedikit kelas dominan. Sebaliknya, nilai α yang besar menghasilkan distribusi yang mendekati IID. Partisi ini digunakan sebagai salah satu strategi standar pada *benchmark* data Non-IID (Li dkk., 2022). Karena proporsi diambil secara terpisah untuk setiap kelas, partisi Dirichlet juga menimbulkan perbedaan jumlah data antarklien. Rumus dan implementasi partisi dalam penelitian ini diuraikan pada Subbab 2.4.1.

### 1.2.3 Seleksi Klien

Seleksi klien adalah proses penentuan himpunan klien $S_t$ yang dilibatkan pada setiap ronde (Fu dkk., 2023; Németh dkk., 2022). Seleksi klien diperlukan karena jumlah klien yang berkomunikasi pada setiap ronde perlu dibatasi, dan karena klien berbeda dalam data maupun kemampuan perangkatnya.

**Heterogenitas sistem dan *time-to-accuracy*.** Perangkat klien berbeda dalam kecepatan komputasi dan *bandwidth* jaringan (Lai dkk., 2021; Ye dkk., 2023). Pada FedAvg yang sinkron, server menunggu seluruh klien terpilih sebelum melakukan agregasi, sehingga durasi ronde ditentukan oleh klien terpilih yang paling lambat (*straggler*). Oleh karena itu, jumlah ronde tidak cukup untuk menggambarkan efisiensi pelatihan. Lai dkk. (2021) menggunakan *time-to-accuracy*, yaitu waktu yang dibutuhkan model global untuk mencapai akurasi target, sebagai metrik efisiensi utama.

***Random selection*.** Pada FedAvg, server memilih sejumlah klien secara acak seragam tanpa pengembalian pada setiap ronde (McMahan dkk., 2017). Setiap klien memiliki peluang terpilih yang sama, sehingga dalam jangka panjang partisipasi klien merata secara harapan. Namun, strategi ini tidak memanfaatkan informasi apa pun mengenai data maupun perangkat klien. Dalam penelitian ini, *random selection* berperan sebagai pembanding dasar (*baseline*).

***Performance-based selection*: Oort.** Oort memilih klien yang diperkirakan memberikan kemajuan pelatihan terbesar per satuan waktu (Lai dkk., 2021). Utilitas klien *i* didefinisikan pada Persamaan (1.3),

$$
\mathrm{Util}(i) = |B_i| \sqrt{\frac{1}{|B_i|}\sum_{k \in B_i} \mathrm{Loss}(k)^2} \times \left(\frac{T}{t_i}\right)^{\mathbb{1}(T < t_i) \times \alpha} \tag{1.3}
$$

dengan $B_i$ himpunan sampel klien *i*, $\mathrm{Loss}(k)$ *loss* pelatihan sampel *k* pada partisipasi terakhir klien tersebut, $t_i$ durasi ronde klien, *T* durasi ronde yang diinginkan, dan α faktor penalti bagi klien yang lebih lambat dari *T*. Suku pertama adalah utilitas statistik: klien dengan *loss* besar dianggap memiliki data yang masih banyak memberikan informasi bagi model. Suku kedua adalah utilitas sistem yang menurunkan prioritas klien lambat. Agar klien dengan *loss* tinggi tetapi lambat tidak terus-menerus tersingkir, mekanisme *pacer* menaikkan *T* apabila total utilitas statistik dalam beberapa ronde terakhir menurun.

Karena utilitas klien baru diketahui setelah klien tersebut berpartisipasi, Oort memodelkan seleksi sebagai masalah *multi-armed bandit*. Sebagian slot seleksi (*exploitation*) diberikan kepada klien yang pernah dipilih dan memiliki utilitas tinggi, dengan tambahan bonus bagi klien yang lama tidak dipilih. Sisa slot (*exploration*) diberikan kepada klien yang belum pernah dicoba, dengan prioritas pada perangkat yang lebih cepat. Fraksi eksplorasi dimulai dari nilai besar dan berkurang seiring berjalannya pelatihan. Paper Oort juga menyatakan bahwa metode seleksi sebelumnya tidak mendukung keadilan, dan keadilan hanya dapat ditambahkan secara opsional dengan mencampurkan suatu fungsi keadilan ke dalam utilitas (Lai dkk., 2021).

***Fairness-aware selection*: FairFedCS.** FairFedCS (Shi dkk., 2023) memilih klien dengan mempertimbangkan dua hal, yaitu reputasi klien dan ketidakadilan yang telah dialaminya. Reputasi dihitung dengan *Beta Reputation System* (Jøsang & Ismail, 2002) pada Persamaan (1.4),

$$
r_i = \frac{a_i + 1}{a_i + b_i + 2} \tag{1.4}
$$

dengan $a_i$ dan $b_i$ jumlah kontribusi positif dan negatif klien *i*. Tanpa informasi awal, reputasi diasumsikan berdistribusi seragam, Beta(1, 1). Kontribusi klien pada setiap ronde dinilai dengan *Shapley Value* (Shapley, 1953) pada Persamaan (1.5),

$$
\phi_i = C \sum_{S \subseteq \mathcal{N} \setminus \{i\}} \frac{f(w_{S \cup \{i\}}) - f(w_S)}{\binom{n-1}{|S|}} \tag{1.5}
$$

dengan $\mathcal{N}$ himpunan klien dalam koalisi, *n* jumlah anggotanya, $w_S$ model hasil gabungan pembaruan klien dalam subset *S*, $f(\cdot)$ akurasi model pada data uji, dan *C* suatu konstanta. *Shapley Value* adalah rata-rata kontribusi marginal klien *i* terhadap semua subset klien lain. Apabila $\phi_i \ge 0$, kontribusi klien *i* dianggap positif dan $a_i$ bertambah satu. Sebaliknya, $b_i$ bertambah satu. Karena perhitungan eksak *Shapley Value* tumbuh secara eksponensial terhadap jumlah klien, paper FairFedCS menggunakan aproksimasi GTG-Shapley (Liu dkk., 2022).

Ketidakadilan yang terakumulasi pada klien *i* direpresentasikan oleh antrean virtual $Q_i$ dengan dinamika pada Persamaan (1.6),

$$
Q_i(t+1) = \max\left[0,\; Q_i(t) + \varepsilon\, r_i(t)\, \mathbb{1}[x_i(t) = 0] - x_i(t)\right] \tag{1.6}
$$

dengan $x_i(t) \in \{0, 1\}$ penanda apakah klien *i* terpilih pada ronde *t*, dan ε = *m*/*N*. Antrean bertambah apabila klien tidak terpilih, dengan laju yang sebanding dengan reputasinya, dan berkurang apabila klien terpilih. Dengan optimasi Lyapunov, Shi dkk. (2023) menurunkan aturan seleksi berupa pemilihan *m* klien dengan *Client Suitability Index* (CSI) tertinggi pada Persamaan (1.7),

$$
\Psi_i(t) = \sigma\, r_i(t) + Q_i(t) \tag{1.7}
$$

dengan σ parameter yang mengatur bobot antara kinerja (reputasi) dan keadilan (antrean). Berbeda dengan pendekatan berbasis ambang reputasi, FairFedCS tidak pernah mengeluarkan klien secara permanen, sehingga klien dengan reputasi rendah tetap memiliki kesempatan untuk terpilih dan memperbaiki reputasinya (Shi dkk., 2023).

Penyesuaian implementasi Oort dan FairFedCS dalam penelitian ini terhadap paper aslinya diuraikan pada Subbab 2.4.2.

### 1.2.4 Keadilan dalam *Federated Learning*

Keadilan dalam FL tidak memiliki satu definisi tunggal (Shi dkk., 2024). Penelitian ini menggunakan dua pengertian keadilan yang berkaitan langsung dengan seleksi klien.

Pertama, **keadilan kinerja antarklien** (*performance fairness*), yaitu sejauh mana kinerja model global merata di antara klien. Li dkk. (2020a) mendefinisikan model yang lebih adil sebagai model yang distribusi akurasinya antarklien lebih seragam, yang diukur antara lain dengan varians atau simpangan baku akurasi. Ukuran ketimpangan lain yang lazim digunakan adalah koefisien Gini (Gini, 1912), yang bernilai 0 bila seluruh nilai sama.

Kedua, **keadilan seleksi** atau keadilan partisipasi (*selection fairness*), yaitu sejauh mana kesempatan berpartisipasi terbagi di antara klien (Huang dkk., 2021; Shi dkk., 2023). Ukuran yang umum digunakan adalah *Jain's Fairness Index* (Jain dkk., 1984), yang bernilai 1 apabila seluruh klien memperoleh alokasi yang sama. Shi dkk. (2023) berargumen bahwa seleksi yang benar-benar merata tidak selalu adil, karena klien yang berkontribusi lebih besar akan diperlakukan sama dengan klien yang berkontribusi kecil. Oleh karena itu, FairFedCS mengukur keadilan seleksi relatif terhadap kualitas klien.

Kedua pengertian keadilan tersebut tidak selalu sejalan. Strategi yang memilih klien secara merata belum tentu menghasilkan akurasi yang merata, dan sebaliknya. Karena itu, penelitian ini mengukur keduanya secara terpisah. Rumus metrik yang digunakan diuraikan pada Subbab 2.4.3.

### 1.2.5 *Trade-off* Akurasi dan Keadilan

Strategi seleksi klien dapat menghadapi *trade-off* antara akurasi global dan keadilan. Memprioritaskan klien yang paling bermanfaat dapat mempercepat pelatihan, tetapi pemilihan berlebih (*oversampling*) terhadap kelompok klien tertentu dapat membuat model global bias terhadap data klien tersebut (Shi dkk., 2023). Sebaliknya, pemerataan kesempatan dapat melibatkan klien yang kontribusinya kecil.

*Trade-off* di antara dua tujuan dapat dianalisis dengan konsep optimalitas Pareto (Pareto, 1906). Suatu alternatif dikatakan mendominasi alternatif lain apabila alternatif tersebut tidak lebih buruk pada semua tujuan dan lebih baik pada sedikitnya satu tujuan. Himpunan alternatif yang tidak didominasi oleh alternatif lain disebut *Pareto frontier*. Dalam penelitian ini, alternatif yang dibandingkan adalah strategi seleksi klien, sedangkan tujuannya adalah akurasi global yang tinggi dan ketimpangan akurasi antarklien yang rendah.

### 1.2.6 Kerangka Kerja Flower

Flower adalah kerangka kerja *open-source* untuk penelitian dan penerapan FL (Beutel dkk., 2020). Flower memisahkan logika server dan klien. Di sisi server, aturan seleksi klien dan agregasi didefinisikan dalam suatu *strategy*, sehingga strategi seleksi baru dapat diimplementasikan dengan memperluas strategi FedAvg bawaannya. Flower juga menyediakan mode simulasi yang menjalankan banyak klien virtual pada satu mesin. Dengan demikian, ketiga strategi dapat dibandingkan dengan prosedur pelatihan yang identik.

### 1.2.7 Penelitian Terkait

Penelitian terdahulu yang menjadi dasar penelitian ini dirangkum pada Tabel 1.1.

**Tabel 1.1** Penelitian terkait

| No. | Penulis (tahun) | Fokus dan metode | Hasil utama | Keterkaitan dengan penelitian ini |
|---|---|---|---|---|
| 1 | McMahan dkk. (2017) | Mengusulkan FedAvg dengan seleksi acak sebagian klien dan pelatihan lokal beberapa *epoch* | Jumlah ronde komunikasi berkurang signifikan dibandingkan pembaruan gradien per langkah | Algoritma agregasi dan dasar *random selection* |
| 2 | Hsu dkk. (2019) | Mengukur pengaruh data Non-IID pada FedAvg dengan partisi Dirichlet | Akurasi FedAvg menurun seiring mengecilnya α | Dasar partisi Dirichlet dan pemilihan α |
| 3 | Li dkk. (2022) | Membangun NIID-Bench dengan enam strategi partisi Non-IID dan membandingkan FedAvg, FedProx, SCAFFOLD, dan FedNova | *Label skew* lebih menantang daripada *quantity skew*. Strategi seleksi klien tidak dijadikan variabel | Standar partisi *label skew*; kesenjangan yang diisi |
| 4 | Lai dkk. (2021) | Mengusulkan Oort, seleksi berbasis utilitas statistik dan sistem dengan *exploration–exploitation* | *Time-to-accuracy* meningkat 1,2×–14,1× dan akurasi akhir 1,3%–9,8% | Wakil *performance-based selection* |
| 5 | Cho dkk. (2022) | Menganalisis seleksi klien yang bias ke klien ber-*loss* tinggi dan mengusulkan Power-of-Choice | Konvergensi hingga 3× lebih cepat dan akurasi hingga 10% lebih tinggi daripada *random selection*, dengan *trade-off* terhadap bias solusi | Dasar bahwa seleksi berbasis *loss* menimbulkan bias |
| 6 | Huang dkk. (2021) | Mengusulkan RBCS-F, seleksi dengan jaminan tingkat keterpilihan jangka panjang berbasis optimasi Lyapunov | Efisiensi pelatihan dan keadilan seleksi dipertimbangkan bersama | Pembanding FairFedCS; definisi keadilan seleksi |
| 7 | Shi dkk. (2023) | Mengusulkan FairFedCS: reputasi BRS berbasis *Shapley Value*, antrean virtual, dan CSI | Keadilan seleksi 19,6% lebih tinggi dan akurasi 0,73% lebih tinggi daripada pembanding terbaik pada Fashion-MNIST dan CIFAR-10 dengan label rusak | Wakil *fairness-aware selection* |
| 8 | Zhang dkk. (2022) | Mengusulkan FedLC, kalibrasi *logit* untuk *label skew* | Model global lebih akurat dibandingkan metode pembanding | Pendekatan sisi pelatihan untuk *label skew* |
| 9 | Diao dkk. (2024) | Mengusulkan FedConcat, agregasi dengan penggabungan model | Akurasi rata-rata sekitar 4% lebih tinggi pada CIFAR-10 dan 8% pada CIFAR-100 (versi pracetak) | Pendekatan sisi agregasi untuk *label skew* |

## 1.3 Rumusan Masalah

Berdasarkan latar belakang tersebut, rumusan masalah penelitian ini adalah sebagai berikut.

1. Bagaimana pengaruh tiga strategi seleksi klien, yaitu *random selection*, *performance-based selection*, dan *fairness-aware selection*, terhadap akurasi global dan *fairness* antarklien pada berbagai tingkat *label skew*?
2. Sejauh mana tingkat keparahan *label skew* memengaruhi *trade-off* antara akurasi global dan *per-client fairness* untuk masing-masing strategi, dan apakah pengaruh tersebut signifikan secara statistik?
3. Apakah pola akurasi global dan *per-client fairness* pada strategi seleksi klien (*fairness-aware*, *performance-based*, dan *random*) bersifat konsisten lintas dataset MNIST dan CIFAR-10 sepanjang rentang *label skew* (α)?

## 1.4 Tujuan Penelitian

Tujuan penelitian ini adalah sebagai berikut.

1. Mengimplementasikan *random selection*, Oort, dan FairFedCS pada algoritma FedAvg dalam simulasi *federated learning* menggunakan kerangka kerja Flower, lalu menganalisis pengaruh ketiganya terhadap akurasi global, efisiensi waktu mencapai akurasi target, keadilan akurasi antarklien, dan keadilan partisipasi pada MNIST dan CIFAR-10 dengan *label skew* yang dikontrol melalui parameter Dirichlet α.
2. Menganalisis pengaruh tingkat keparahan *label skew* terhadap *trade-off* antara akurasi global dan keadilan akurasi antarklien pada setiap strategi, serta menguji signifikansinya dengan ANOVA dua arah, korelasi Spearman, dan *Pareto frontier*.
3. Menguji konsistensi pola akurasi global dan keadilan antarklien ketiga strategi sepanjang rentang α antara MNIST dan CIFAR-10, dengan ANOVA tiga arah pada data yang distandarkan per dataset dan perbandingan urutan strategi.

## 1.5 Manfaat Penelitian

**Manfaat teoretis.** Penelitian ini menyediakan bukti empiris mengenai perilaku tiga pendekatan seleksi klien pada berbagai tingkat *label skew* dalam satu kerangka eksperimen yang sama. Bukti ini mencakup akurasi, efisiensi waktu, dan dua pengertian keadilan, serta disertai replikasi dan uji statistik. Pengujian pada dua dataset menunjukkan sejauh mana pola yang ditemukan bergantung pada dataset. Selain itu, rancangan eksperimen dan kode sumbernya dapat digunakan kembali oleh penelitian lanjutan yang mengkaji seleksi klien pada kondisi Non-IID lainnya.

**Manfaat praktis.** Hasil penelitian ini dapat menjadi bahan pertimbangan bagi pengembang sistem FL dalam memilih strategi seleksi klien berdasarkan tingkat *label skew* dan prioritas sistemnya, yaitu akurasi, waktu pelatihan, atau keadilan antarklien. Hasil ini juga menunjukkan konsekuensi masing-masing strategi terhadap metrik yang tidak diprioritaskannya. Karena diperoleh dari simulasi, penerapannya pada sistem nyata perlu mempertimbangkan batasan pada Subbab 1.6.

## 1.6 Lingkup Penelitian

Agar pembahasan terarah, penelitian ini dibatasi pada hal-hal berikut.

1. Penelitian dilakukan sepenuhnya dalam lingkungan simulasi menggunakan kerangka kerja Flower pada satu mesin dengan 50 klien virtual, dan 5 klien (10%) dipilih pada setiap ronde selama 100 ronde. Penelitian ini tidak melibatkan perangkat fisik terdistribusi maupun skenario penerapan (*deployment*) nyata, dan hanya menggunakan satu konfigurasi skala tersebut.

2. Heterogenitas perangkat antarklien disimulasikan dengan asumsi distribusi log-normal untuk kecepatan komputasi dan *bandwidth*. Oleh karena itu, metrik efisiensi waktu merupakan waktu simulasi, bukan hasil pengukuran pada perangkat fisik, dan tidak mencakup biaya komputasi di sisi server.

3. Dataset yang digunakan adalah MNIST dan CIFAR-10 dengan pembagian data latih dan data uji standar dari masing-masing dataset. Data latih dipartisi ke klien menggunakan distribusi Dirichlet dengan α ∈ {0,1; 0,5; 1,0}, mengikuti pendekatan Hsu dkk. (2019) yang diadopsi sebagai standar *benchmark* oleh Li dkk. (2022). Dataset di luar kedua *benchmark* tersebut tidak digunakan. Partisi Dirichlet menghasilkan *label skew* yang disertai *quantity skew*, sehingga pengaruh keduanya tidak dipisahkan. Penelitian ini juga tidak mencakup skenario *label noise*, sehingga kondisi klien berkualitas rendah yang menjadi fokus evaluasi FairFedCS tidak diuji.

4. Model yang digunakan adalah CNN yang disesuaikan dengan karakteristik masing-masing dataset, dengan konfigurasi pelatihan yang identik untuk seluruh strategi. Penelitian ini tidak berfokus pada optimasi arsitektur model maupun peningkatan akurasi secara spesifik.

5. Algoritma agregasi yang digunakan adalah FedAvg (McMahan dkk., 2017). Perbandingan dengan algoritma agregasi alternatif berada di luar cakupan penelitian ini.

6. Strategi yang dibandingkan adalah *random selection*, Oort sebagai wakil *performance-based selection* (Lai dkk., 2021), dan FairFedCS sebagai wakil *fairness-aware selection* (Shi dkk., 2023). Kedua strategi terakhir diimplementasikan dengan beberapa penyesuaian sebagaimana diuraikan pada Subbab 2.4.2. Pada Oort, mekanisme pembatasan partisipasi tidak diaktifkan dan jendela *pacer* disesuaikan dengan jumlah ronde. Pada FairFedCS, parameter reputasi diinisialisasi dengan *a*ᵢ = *b*ᵢ = 1 (paper menggunakan *a*ᵢ = *b*ᵢ = 0), dan *Shapley Value* dihitung secara eksak. Oleh karena itu, hasil penelitian ini menggambarkan kinerja kedua strategi sesuai implementasi tersebut.

7. Evaluasi mencakup metrik akurasi global (A1, A_auc, A2), efisiensi waktu (T), keadilan per-klien (B1, B2), dan keadilan partisipasi (B3, B4). Akurasi per klien (B1, B2) diukur pada data latih lokal karena partisi tidak menyediakan data uji lokal yang terpisah. Dengan demikian, kedua metrik tersebut mencerminkan kesesuaian model global terhadap data setiap klien, bukan kemampuan generalisasinya. Selain itu, *Shapley Value* pada FairFedCS dihitung pada data uji yang sama dengan data evaluasi akurasi global, sehingga keputusan seleksi FairFedCS memanfaatkan informasi dari data uji.

8. Analisis statistik menggunakan ANOVA dua arah dan tiga arah, uji non-parametrik Kruskal–Wallis dan Mann–Whitney dengan koreksi Holm, korelasi Spearman, serta *Pareto frontier*, dengan lima replikasi (*seed*) per kombinasi. Jumlah replikasi tersebut membatasi daya uji untuk mendeteksi efek kecil, terutama efek interaksi. Koreksi perbandingan ganda hanya diterapkan pada perbandingan berpasangan di dalam setiap kombinasi dataset dan α. Ketiga strategi pada *seed* yang sama menggunakan partisi data yang identik, tetapi analisis memperlakukan observasi sebagai independen, sehingga uji yang digunakan sedikit lebih konservatif. Konsistensi lintas dataset hanya diuji pada dua dataset, sehingga kesimpulan berupa tidak adanya bukti perbedaan pola tidak setara dengan bukti bahwa pola kedua dataset identik.

---

## Daftar Pustaka

Beutel, D. J., Topal, T., Mathur, A., Qiu, X., Fernandez-Marques, J., Gao, Y., Sani, L., Li, K. H., Parcollet, T., de Gusmão, P. P. B., & Lane, N. D. (2020). Flower: A friendly federated learning research framework. *arXiv:2007.14390*. https://arxiv.org/abs/2007.14390

Cho, Y. J., Wang, J., & Joshi, G. (2022). Towards understanding biased client selection in federated learning. Dalam *Proceedings of the 25th International Conference on Artificial Intelligence and Statistics (AISTATS)*, PMLR 151 (hlm. 10351–10375). https://proceedings.mlr.press/v151/jee-cho22a.html

Diao, Y., Li, Q., & He, B. (2024). Exploiting label skews in federated learning with model concatenation. Dalam *Proceedings of the AAAI Conference on Artificial Intelligence, 38*(10) (hlm. 11784–11792). https://ojs.aaai.org/index.php/AAAI/article/view/29063

Fu, L., Zhang, H., Gao, G., Zhang, M., & Liu, X. (2023). Client selection in federated learning: Principles, challenges, and opportunities. *IEEE Internet of Things Journal, 10*(24), 21811–21819. https://doi.org/10.1109/JIOT.2023.3299573 [PERLU VERIFIKASI: nomor terbitan dan halaman akhir]

Gini, C. (1912). *Variabilità e mutabilità*. Tipografia di Paolo Cuppini. [PERLU VERIFIKASI]

Hsu, T. M. H., Qi, H., & Brown, M. (2019). Measuring the effects of non-identical data distribution for federated visual classification. *arXiv:1909.06335*. https://arxiv.org/abs/1909.06335

Huang, T., Lin, W., Wu, W., He, L., Li, K., & Zomaya, A. Y. (2021). An efficiency-boosting client selection scheme for federated learning with fairness guarantee. *IEEE Transactions on Parallel and Distributed Systems, 32*(7), 1552–1564. https://doi.org/10.1109/TPDS.2020.3040887

Jain, R., Chiu, D.-M., & Hawe, W. R. (1984). *A quantitative measure of fairness and discrimination for resource allocation in shared computer systems* (DEC-TR-301). Digital Equipment Corporation.

Jøsang, A., & Ismail, R. (2002). The beta reputation system. Dalam *Proceedings of the 15th Bled Electronic Commerce Conference*. Bled, Slovenia. [PERLU VERIFIKASI: halaman]

Kairouz, P., McMahan, H. B., Avent, B., Bellet, A., Bennis, M., Bhagoji, A. N., Bonawitz, K., Charles, Z., Cormode, G., Cummings, R., dkk. (2021). Advances and open problems in federated learning. *Foundations and Trends® in Machine Learning, 14*(1–2), 1–210. https://doi.org/10.1561/2200000083

Lai, F., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2021). Oort: Efficient federated learning via guided participant selection. Dalam *Proceedings of the 15th USENIX Symposium on Operating Systems Design and Implementation (OSDI)* (hlm. 19–35). https://arxiv.org/abs/2010.06081

Li, Q., Diao, Y., Chen, Q., & He, B. (2022). Federated learning on non-IID data silos: An experimental study. Dalam *Proceedings of the 38th IEEE International Conference on Data Engineering (ICDE)* (hlm. 965–978). https://arxiv.org/abs/2102.02079

Li, T., Sanjabi, M., Beirami, A., & Smith, V. (2020a). Fair resource allocation in federated learning. Dalam *International Conference on Learning Representations (ICLR)*. https://arxiv.org/abs/1905.10497

Li, X., Huang, K., Yang, W., Wang, S., & Zhang, Z. (2020b). On the convergence of FedAvg on non-IID data. Dalam *International Conference on Learning Representations (ICLR)*. https://arxiv.org/abs/1907.02189

Liu, Z., Chen, Y., Yu, H., Liu, Y., & Cui, L. (2022). GTG-Shapley: Efficient and accurate participant contribution evaluation in federated learning. *ACM Transactions on Intelligent Systems and Technology, 13*(4), Artikel 60. https://doi.org/10.1145/3501811

McMahan, B., Moore, E., Ramage, D., Hampson, S., & y Arcas, B. A. (2017). Communication-efficient learning of deep networks from decentralized data. Dalam *Proceedings of the 20th International Conference on Artificial Intelligence and Statistics (AISTATS)* (hlm. 1273–1282). https://arxiv.org/abs/1602.05629

Németh, G. D., Lozano, M. Á., Quadrianto, N., & Oliver, N. (2022). A snapshot of the frontiers of client selection in federated learning. *Transactions on Machine Learning Research*. https://openreview.net/forum?id=vw0KBldzFu

Nguyen, D. C., Pham, Q.-V., Pathirana, P. N., Ding, M., Seneviratne, A., Lin, Z., Dobre, O., & Hwang, W.-J. (2022). Federated learning for smart healthcare: A survey. *ACM Computing Surveys, 55*(3), 1–37. https://doi.org/10.1145/3501296 [PERLU VERIFIKASI: nama penulis lengkap]

Pareto, V. (1906). *Manuale di economia politica*. Società Editrice Libraria.

Shapley, L. S. (1953). A value for n-person games. Dalam H. W. Kuhn & A. W. Tucker (Ed.), *Contributions to the theory of games II* (hlm. 307–317). Princeton University Press.

Shi, Y., Liu, Z., Shi, Z., & Yu, H. (2023). Fairness-aware client selection for federated learning. Dalam *2023 IEEE International Conference on Multimedia and Expo (ICME)*. https://arxiv.org/abs/2307.10738

Shi, Y., Yu, H., & Leung, C. (2024). Towards fairness-aware federated learning. *IEEE Transactions on Neural Networks and Learning Systems, 35*(9), 11922–11938. https://doi.org/10.1109/TNNLS.2023.3263594 [PERLU VERIFIKASI: volume dan halaman dari OpenAlex]

Ye, M., Fang, X., Du, B., Yuen, P. C., & Tao, D. (2023). Heterogeneous federated learning: State-of-the-art and research challenges. *ACM Computing Surveys, 56*(3), Artikel 79, 1–44. https://doi.org/10.1145/3625558

Zhang, J., Li, Z., Li, B., Xu, J., Wu, S., Ding, S., & Wu, C. (2022). Federated learning with label distribution skew via logits calibration. Dalam *Proceedings of the 39th International Conference on Machine Learning (ICML)*, PMLR 162 (hlm. 26311–26329). https://proceedings.mlr.press/v162/zhang22p.html

Zhu, H., Xu, J., Liu, S., & Jin, Y. (2021). Federated learning on non-IID data: A survey. *Neurocomputing, 465*, 371–390. https://doi.org/10.1016/j.neucom.2021.07.098
