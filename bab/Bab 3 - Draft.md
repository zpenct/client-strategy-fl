## **BAB III**

## **HASIL DAN PEMBAHASAN**

Bab ini menyajikan hasil penelitian secara berurutan sesuai tahapan pada Subbab 2.4, kemudian membahasnya. Subbab 3.1 menyajikan hasil partisi data. Subbab 3.2 menyajikan hasil pelaksanaan 90 eksperimen beserta nilai metrik mentah setiap _run_. Subbab 3.3 merangkum nilai metrik tersebut dalam statistik deskriptif dan visualisasi. Subbab 3.4 menyajikan hasil analisis statistik untuk menjawab ketiga rumusan masalah. Subbab 3.5 membahas mekanisme yang menjelaskan hasil tersebut dan membandingkannya dengan literatur, sedangkan Subbab 3.6 menguraikan keterbatasan penelitian.

Seluruh angka pada bab ini dihitung dari berkas hasil eksperimen. Kecuali disebutkan lain, nilai ringkasan disajikan sebagai rata-rata ± simpangan baku dari lima _seed_, dan interval kepercayaan 95% ditulis dalam kurung siku apabila dilaporkan.

### **3.1 Hasil Partisi Data**

Partisi Dirichlet (Subbab 2.4.1) menghasilkan 30 partisi, yaitu 2 dataset × 3 nilai α × 5 _seed_, masing-masing untuk 50 klien. Karakteristik partisi tersebut disajikan pada Tabel 3.1.

**Tabel 3.1** Karakteristik partisi data ($N=50$, lima _seed_)

| **Dataset** | **α** | **Proporsi kelas dominan per klien (rata-rata)** | **Kelas tidak dimiliki per klien (rata-rata)** | **Data klien terkecil** | **Data klien terbesar** | **Koefisien variasi jumlah data (rata-rata)** |
| --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | 64,9% | 3,57 | 16 | 4.792 | 0,83 |
| MNIST | 0,5 | 37,0% | 0,37 | 122 | 3.755 | 0,46 |
| MNIST | 1,0 | 29,2% | 0,04 | 582 | 2.422 | 0,29 |
| CIFAR-10 | 0,1 | 65,3% | 3,80 | 2 | 4.869 | 0,94 |
| CIFAR-10 | 0,5 | 36,6% | 0,38 | 87 | 2.578 | 0,43 |
| CIFAR-10 | 1,0 | 28,2% | 0,07 | 341 | 1.917 | 0,30 |

_Keterangan: data klien terkecil dan terbesar adalah nilai ekstrem dari kelima seed; kolom lainnya adalah rata-rata seluruh klien dan seed._

Ketiga ukuran berubah monoton terhadap α di kedua dataset. Pada α = 0,1, kelas dominan rata-rata mencakup 64,9% (MNIST) dan 65,3% (CIFAR-10) data klien, dan setiap klien rata-rata tidak memiliki 3,6–3,8 dari 10 kelas. Pada α = 1,0, proporsi kelas dominan turun menjadi 29,2% dan 28,2%, dan hampir semua klien memiliki seluruh kelas. Tingkat _label skew_ pada kedua dataset juga hampir sama untuk nilai α yang sama, sehingga perbandingan antardataset pada Subbab 3.4.4 dilakukan pada tingkat _label skew_ yang setara.

Partisi juga menimbulkan _quantity skew_. Koefisien variasi jumlah data antarklien turun dari 0,83–0,94 pada α = 0,1 menjadi 0,29–0,30 pada α = 1,0. Pada CIFAR-10 α = 0,1, klien terkecil hanya memiliki 2 sampel, sedangkan klien terbesar memiliki 4.869 sampel. Seluruh data latih terbagi habis kepada 50 klien pada setiap partisi, sehingga tidak ada sampel yang hilang.

Contoh distribusi label per klien ditunjukkan pada Gambar 3.1 dan Gambar 3.2.

\[GAMBAR 3.1: sisipkan notebooks/figures/results_system_n50/01_partition_per_alpha.png di sini\]

**Gambar 3.1** Distribusi label 10 dari 50 klien pada MNIST (_seed_ 42) untuk α = 0,1 (atas), 0,5 (tengah), dan 1,0 (bawah). Judul setiap panel menunjukkan jumlah data klien (n) dan kelas dominan beserta proporsinya.

\[GAMBAR 3.2: sisipkan notebooks/figures/results_system_n50/02_partition_heatmap.png di sini\]

**Gambar 3.2** Proporsi label per klien pada MNIST ($N=50$, _seed_ 42) untuk α = 0,1 (kiri), 0,5 (tengah), dan 1,0 (kanan). Warna yang lebih gelap menunjukkan persentase sampel yang lebih besar.

Pada α = 0,1 (Gambar 3.1, baris atas), sebagian klien hampir hanya memiliki satu kelas. Contohnya, 99% data klien C2 berasal dari kelas 4, dan 81% data klien C1 berasal dari kelas 3. Jumlah data kesepuluh klien tersebut juga sangat beragam, yaitu 67 hingga 2.994 sampel. Pada α = 1,0 (baris bawah), sebagian besar klien memiliki seluruh kelas, dan proporsi kelas dominan berkisar 20–54%. Pola yang sama terlihat pada seluruh 50 klien di Gambar 3.2. Peta panas pada α = 0,1 didominasi beberapa sel gelap per baris, sedangkan pada α = 1,0 warnanya lebih merata.

Dengan demikian, partisi menghasilkan tiga tingkat _label skew_ yang berbeda dengan jelas, sesuai rancangan. Partisi yang sama dipakai oleh ketiga strategi pada setiap kombinasi dataset, α, dan _seed_, sehingga perbedaan hasil antarstrategi tidak berasal dari perbedaan data.

### **3.2 Hasil Pelaksanaan Eksperimen**

#### **3.2.1 Kelengkapan dan Keluaran Eksperimen**

Seluruh 90 eksperimen, yaitu 3 strategi × 2 dataset × 3 α × 5 _seed_, selesai dijalankan sampai ronde ke-100 tanpa ada _run_ yang gagal atau diulang sebagian. Setiap sel strategi × α × dataset berisi tepat lima _seed_. Setiap _run_ menghasilkan lima berkas keluaran, seperti pada Tabel 3.2. Seluruh metrik pada bab ini dihitung dari berkas-berkas tersebut.

**Tabel 3.2** Berkas keluaran setiap _run_ eksperimen

| **Berkas** | **Isi** |
| --- | --- |
| config.json | Konfigurasi _run_: strategi, dataset, α, _seed_, jumlah ronde, jumlah klien, klien per ronde, _epoch_ lokal, _learning rate_ |
| device_profiles.json | Profil simulasi setiap klien: kecepatan komputasi $s_i$, _bandwidth_ $b_i$, jumlah data $\|D_i\|$, dan durasi ronde $t_i$ (Persamaan 2.2) |
| metrics_per_round.json | Untuk ronde 0–100: akurasi global, serta akurasi dan _loss_ model global pada data setiap klien |
| participation_log.json | Jumlah keterpilihan kumulatif setiap klien per ronde dan pada akhir pelatihan |
| final_metrics.json | Nilai akhir A1, A2, T, T_total, B1, B2, B3, riwayat akurasi, durasi simulasi setiap ronde, dan waktu nyata eksekusi |

Seluruh eksperimen dijalankan pada CPU dengan total waktu nyata (_wall-clock_) sekitar 74,8 jam. Rata-rata waktu nyata per _run_ disajikan pada Tabel 3.3.

**Tabel 3.3** Rata-rata waktu nyata eksekusi per _run_

| **Strategi** | **MNIST (menit/run)** | **CIFAR-10 (menit/run)** |
| --- | --- | --- |
| Random | 10,2 | 24,7 |
| Oort | 14,5 | 19,2 |
| FairFedCS | 104,6 | 125,8 |

_Keterangan: waktu nyata dipengaruhi beban mesin saat eksperimen berjalan dan tidak digunakan sebagai metrik penelitian. Metrik efisiensi waktu menggunakan waktu simulasi (Subbab 2.4.3)._

Satu _run_ FairFedCS membutuhkan waktu nyata sekitar 5–10 kali lebih lama daripada Random dan Oort. Perbedaan ini konsisten dengan perhitungan _Shapley Value_ di sisi server pada setiap ronde, yang tidak dilakukan oleh kedua strategi lain. Biaya ini tidak tercakup dalam waktu simulasi, karena waktu simulasi hanya mencakup komputasi dan komunikasi klien.

#### **3.2.2 Profil Perangkat Simulasi**

Profil perangkat dibangkitkan sekali untuk setiap _seed_. Untuk _seed_ yang sama, kecepatan komputasi $s_i$ dan _bandwidth_ $b_i$ setiap klien identik pada ketiga strategi, ketiga nilai α, dan kedua dataset. Dengan demikian, ketiga strategi dibandingkan pada populasi perangkat yang sama. Durasi ronde $t_i$ tetap berbeda antarpartisi karena bergantung pada jumlah data klien $|D_i|$. Ringkasan profil disajikan pada Tabel 3.4.

**Tabel 3.4** Ringkasan profil perangkat simulasi per _seed_ ($s_i$ dalam sampel/detik, $b_i$ dalam MB/detik)

| **Seed** | **$s_i$ minimum** | **$s_i$ median** | **$s_i$ maksimum** | **Rasio persentil ke-90/ke-10** | **$b_i$ minimum** | **$b_i$ median** | **$b_i$ maksimum** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 42 | 13 | 177 | 1.885 | 14,5 | 0,89 | 4,42 | 37,80 |
| 123 | 30 | 194 | 1.694 | 10,2 | 0,74 | 4,95 | 50,81 |
| 456 | 23 | 209 | 3.126 | 9,4 | 0,37 | 5,53 | 28,28 |
| 789 | 35 | 177 | 1.630 | 5,3 | 0,62 | 5,17 | 37,27 |
| 1024 | 26 | 172 | 1.546 | 13,9 | 0,73 | 5,00 | 31,52 |

Kecepatan komputasi klien median berkisar 172–209 sampel/detik. Rasio antara persentil ke-90 dan ke-10 berkisar 5,3–14,5 kali, sehingga sebaran kecepatan berada sekitar satu orde besaran, sesuai rancangan pada Subbab 2.4.2. Karena kecepatan dan jumlah data sama-sama beragam, durasi ronde antarklien sangat bervariasi. Pada MNIST α = 0,1 dengan _seed_ 42, $t_i$ berkisar 0,39 hingga 284 detik dengan median 12,8 detik.

#### **3.2.3 Contoh Keluaran Satu _Run_**

Sebagai gambaran data mentah, Tabel 3.5 menyajikan sebagian keluaran _run_ CIFAR-10 α = 0,5 dengan _seed_ 42 untuk ketiga strategi.

**Tabel 3.5** Contoh keluaran _run_ CIFAR-10, α = 0,5, _seed_ 42: akurasi global (%) pada ronde tertentu, A2, rata-rata durasi ronde, dan T_total

| **Strategi** | **Ronde 1** | **Ronde 10** | **Ronde 25** | **Ronde 50** | **Ronde 75** | **Ronde 100 (A1)** | **A2** | **Rata-rata durasi ronde (detik)** | **T_total (detik)** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Random | 19,52 | 47,29 | 59,21 | 62,39 | 65,93 | 69,43 | 81 | 78,1 | 7.807 |
| Oort | 22,63 | 43,69 | 60,40 | 66,26 | 65,33 | 69,28 | 64 | 41,0 | 4.105 |
| FairFedCS | 19,73 | 42,77 | 54,20 | 67,63 | 69,54 | 70,89 | 62 | 85,2 | 8.524 |

Pada _run_ ini, ketiga strategi mencapai akurasi akhir yang berdekatan, yaitu 69,28–70,89%. Perbedaan yang mencolok terdapat pada durasi ronde. Rata-rata durasi ronde Oort sekitar setengah dari Random dan FairFedCS, sehingga T_total Oort juga sekitar setengahnya. Durasi ronde terpanjang ketiga strategi sama, yaitu 261,6 detik. Nilai ini sama dengan durasi $t_i$ klien paling lambat pada partisi tersebut. Artinya, klien paling lambat pernah terpilih setidaknya sekali oleh setiap strategi, termasuk oleh Oort pada tahap eksplorasinya.

Jumlah keterpilihan setiap klien diambil dari participation_log.json. Rentangnya pada α = 0,1 dengan _seed_ 42 disajikan pada Tabel 3.6.

**Tabel 3.6** Rentang jumlah keterpilihan klien selama 100 ronde, α = 0,1, _seed_ 42 (rata-rata 10 kali per klien)

| **Strategi** | **MNIST: min–maks** | **MNIST: klien ≤ 5 kali** | **MNIST: klien ≥ 20 kali** | **CIFAR-10: min–maks** | **CIFAR-10: klien ≤ 5 kali** | **CIFAR-10: klien ≥ 20 kali** |
| --- | --- | --- | --- | --- | --- | --- |
| Random | 4–16 | 3 | 0 | 4–16 | 3 | 0 |
| Oort | 1–34 | 11 | 2 | 1–43 | 24 | 7 |
| FairFedCS | 4–20 | 10 | 1 | 5–21 | 7 | 2 |

Seluruh 50 klien pernah terpilih minimal sekali pada setiap strategi. Pada Random, jumlah keterpilihan berkisar 4–16 kali pada kedua dataset. Pada Oort, sebagian klien terpilih jauh lebih sering, hingga 34 kali (MNIST) dan 43 kali (CIFAR-10). Sebaliknya, 11 klien (MNIST) dan 24 klien (CIFAR-10) hanya terpilih paling banyak 5 kali. FairFedCS berada di antara keduanya, dengan maksimum 20–21 kali.

#### **3.2.4 Nilai Metrik per _Run_**

Nilai metrik utama setiap _run_ disajikan pada Tabel 3.7 hingga Tabel 3.11. Setiap baris berisi lima nilai dari lima _seed_ pada satu sel strategi × α × dataset. Nilai-nilai inilah yang menjadi data masukan untuk statistik deskriptif (Subbab 3.3) dan uji statistik (Subbab 3.4).

**Tabel 3.7** Akurasi global akhir A1 (%) per _run_

| **Dataset** | **α** | **Strategi** | **42** | **123** | **456** | **789** | **1024** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | Random | 96,19 | 98,41 | 98,77 | 98,89 | 99,08 |
| MNIST | 0,1 | Oort | 98,36 | 98,27 | 98,84 | 98,41 | 98,49 |
| MNIST | 0,1 | FairFedCS | 98,96 | 98,80 | 98,47 | 99,00 | 98,91 |
| MNIST | 0,5 | Random | 99,14 | 99,16 | 99,26 | 99,22 | 99,16 |
| MNIST | 0,5 | Oort | 99,09 | 99,10 | 99,26 | 99,16 | 99,10 |
| MNIST | 0,5 | FairFedCS | 99,07 | 99,28 | 99,24 | 99,03 | 99,20 |
| MNIST | 1,0 | Random | 99,21 | 99,12 | 99,20 | 99,10 | 99,29 |
| MNIST | 1,0 | Oort | 99,20 | 99,15 | 99,27 | 99,20 | 99,27 |
| MNIST | 1,0 | FairFedCS | 99,22 | 99,21 | 99,19 | 99,26 | 99,32 |
| CIFAR-10 | 0,1 | Random | 56,43 | 47,19 | 51,59 | 54,17 | 52,23 |
| CIFAR-10 | 0,1 | Oort | 55,24 | 57,32 | 54,72 | 53,62 | 57,28 |
| CIFAR-10 | 0,1 | FairFedCS | 54,78 | 46,85 | 50,23 | 56,08 | 65,68 |
| CIFAR-10 | 0,5 | Random | 69,43 | 72,30 | 70,53 | 70,30 | 70,30 |
| CIFAR-10 | 0,5 | Oort | 69,28 | 69,77 | 70,89 | 69,78 | 70,53 |
| CIFAR-10 | 0,5 | FairFedCS | 70,89 | 70,37 | 67,03 | 70,34 | 70,13 |
| CIFAR-10 | 1,0 | Random | 73,59 | 72,17 | 72,57 | 73,40 | 73,97 |
| CIFAR-10 | 1,0 | Oort | 71,35 | 71,56 | 73,25 | 73,41 | 71,89 |
| CIFAR-10 | 1,0 | FairFedCS | 71,78 | 72,37 | 73,17 | 72,90 | 72,84 |

**Tabel 3.8** Simpangan baku akurasi antarklien B1 per _run_

| **Dataset** | **α** | **Strategi** | **42** | **123** | **456** | **789** | **1024** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | Random | 0,0357 | 0,0120 | 0,0074 | 0,0121 | 0,0079 |
| MNIST | 0,1 | Oort | 0,0107 | 0,0119 | 0,0084 | 0,0157 | 0,0094 |
| MNIST | 0,1 | FairFedCS | 0,0073 | 0,0057 | 0,0130 | 0,0119 | 0,0098 |
| MNIST | 0,5 | Random | 0,0032 | 0,0034 | 0,0032 | 0,0031 | 0,0042 |
| MNIST | 0,5 | Oort | 0,0035 | 0,0032 | 0,0043 | 0,0024 | 0,0039 |
| MNIST | 0,5 | FairFedCS | 0,0048 | 0,0036 | 0,0032 | 0,0028 | 0,0042 |
| MNIST | 1,0 | Random | 0,0022 | 0,0027 | 0,0020 | 0,0024 | 0,0020 |
| MNIST | 1,0 | Oort | 0,0025 | 0,0027 | 0,0032 | 0,0023 | 0,0022 |
| MNIST | 1,0 | FairFedCS | 0,0028 | 0,0027 | 0,0025 | 0,0027 | 0,0023 |
| CIFAR-10 | 0,1 | Random | 0,2308 | 0,2470 | 0,2024 | 0,2093 | 0,1909 |
| CIFAR-10 | 0,1 | Oort | 0,1536 | 0,1816 | 0,1864 | 0,1720 | 0,2002 |
| CIFAR-10 | 0,1 | FairFedCS | 0,1761 | 0,1982 | 0,2280 | 0,1714 | 0,1675 |
| CIFAR-10 | 0,5 | Random | 0,0631 | 0,0585 | 0,0785 | 0,0753 | 0,0938 |
| CIFAR-10 | 0,5 | Oort | 0,0791 | 0,0817 | 0,0858 | 0,0783 | 0,0783 |
| CIFAR-10 | 0,5 | FairFedCS | 0,0763 | 0,0768 | 0,1267 | 0,0936 | 0,0848 |
| CIFAR-10 | 1,0 | Random | 0,0533 | 0,0614 | 0,0578 | 0,0561 | 0,0476 |
| CIFAR-10 | 1,0 | Oort | 0,0798 | 0,0826 | 0,0719 | 0,0649 | 0,0743 |
| CIFAR-10 | 1,0 | FairFedCS | 0,0747 | 0,0630 | 0,0746 | 0,0768 | 0,0707 |

**Tabel 3.9** Simpangan baku jumlah partisipasi B3 per _run_

| **Dataset** | **α** | **Strategi** | **42** | **123** | **456** | **789** | **1024** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | Random | 2,81 | 3,10 | 3,36 | 2,91 | 3,78 |
| MNIST | 0,1 | Oort | 5,88 | 5,90 | 6,24 | 6,29 | 4,91 |
| MNIST | 0,1 | FairFedCS | 4,40 | 4,21 | 4,36 | 5,11 | 4,38 |
| MNIST | 0,5 | Random | 2,81 | 3,10 | 3,36 | 2,79 | 3,78 |
| MNIST | 0,5 | Oort | 4,77 | 4,30 | 5,44 | 3,71 | 4,80 |
| MNIST | 0,5 | FairFedCS | 4,73 | 4,61 | 4,19 | 4,21 | 4,34 |
| MNIST | 1,0 | Random | 2,79 | 3,10 | 3,36 | 2,79 | 3,78 |
| MNIST | 1,0 | Oort | 5,18 | 3,53 | 5,56 | 3,87 | 4,01 |
| MNIST | 1,0 | FairFedCS | 4,22 | 4,24 | 4,45 | 4,48 | 4,73 |
| CIFAR-10 | 0,1 | Random | 2,81 | 3,10 | 3,36 | 2,91 | 3,78 |
| CIFAR-10 | 0,1 | Oort | 9,76 | 8,47 | 8,11 | 6,87 | 8,53 |
| CIFAR-10 | 0,1 | FairFedCS | 4,30 | 4,54 | 5,18 | 4,55 | 4,91 |
| CIFAR-10 | 0,5 | Random | 2,81 | 3,10 | 3,36 | 2,79 | 3,78 |
| CIFAR-10 | 0,5 | Oort | 6,08 | 6,33 | 6,20 | 6,04 | 6,15 |
| CIFAR-10 | 0,5 | FairFedCS | 4,49 | 5,48 | 4,69 | 4,80 | 4,64 |
| CIFAR-10 | 1,0 | Random | 2,81 | 3,10 | 3,36 | 2,91 | 3,78 |
| CIFAR-10 | 1,0 | Oort | 5,56 | 6,11 | 5,95 | 5,15 | 6,24 |
| CIFAR-10 | 1,0 | FairFedCS | 4,72 | 3,95 | 4,75 | 5,24 | 3,76 |

**Tabel 3.10** Ronde menuju target A2 per _run_, dengan waktu simulasi menuju target T (detik) dalam kurung

| **Dataset** | **α** | **Strategi** | **42** | **123** | **456** | **789** | **1024** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | Random | 5 (742) | 5 (387) | 10 (510) | 5 (424) | 7 (717) |
| MNIST | 0,1 | Oort | 9 (269) | 8 (130) | 7 (206) | 6 (76) | 6 (190) |
| MNIST | 0,1 | FairFedCS | 5 (358) | 4 (384) | 5 (521) | 6 (436) | 9 (1.537) |
| MNIST | 0,5 | Random | 2 (245) | 1 (51) | 2 (56) | 2 (116) | 2 (122) |
| MNIST | 0,5 | Oort | 2 (29) | 2 (51) | 2 (40) | 2 (51) | 2 (46) |
| MNIST | 0,5 | FairFedCS | 2 (67) | 2 (117) | 2 (89) | 2 (75) | 2 (209) |
| MNIST | 1,0 | Random | 1 (62) | 1 (33) | 1 (42) | 1 (35) | 1 (32) |
| MNIST | 1,0 | Oort | 1 (24) | 1 (19) | 1 (26) | 2 (58) | 1 (32) |
| MNIST | 1,0 | FairFedCS | 2 (48) | 1 (53) | 1 (45) | 1 (48) | 1 (122) |
| CIFAR-10 | 0,1 | Random | — | — | — | — | — |
| CIFAR-10 | 0,1 | Oort | — | — | — | — | — |
| CIFAR-10 | 0,1 | FairFedCS | — | — | — | — | — |
| CIFAR-10 | 0,5 | Random | 81 (6.416) | 60 (3.774) | 58 (3.330) | 62 (2.672) | 68 (3.723) |
| CIFAR-10 | 0,5 | Oort | 64 (2.430) | 78 (2.621) | 85 (2.825) | 86 (2.565) | 60 (2.092) |
| CIFAR-10 | 0,5 | FairFedCS | 62 (5.059) | 58 (3.666) | 63 (3.802) | 68 (3.317) | 49 (2.719) |
| CIFAR-10 | 1,0 | Random | 40 (2.768) | 43 (2.551) | 48 (2.868) | 43 (1.811) | 41 (2.430) |
| CIFAR-10 | 1,0 | Oort | 51 (1.693) | 59 (1.740) | 57 (1.811) | 52 (1.460) | 53 (1.790) |
| CIFAR-10 | 1,0 | FairFedCS | 48 (3.434) | 46 (2.828) | 42 (2.666) | 48 (1.993) | 47 (3.170) |

_Keterangan: tanda "—" berarti target akurasi tidak tercapai sampai ronde ke-100, sehingga A2 dan T tidak terdefinisi._

**Tabel 3.11** Waktu simulasi seluruh pelatihan T_total (detik) per _run_

| **Dataset** | **α** | **Strategi** | **42** | **123** | **456** | **789** | **1024** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | Random | 9.170 | 8.172 | 10.095 | 7.559 | 10.830 |
| MNIST | 0,1 | Oort | 4.928 | 3.073 | 4.687 | 2.910 | 4.987 |
| MNIST | 0,1 | FairFedCS | 9.249 | 8.545 | 7.631 | 6.213 | 9.552 |
| MNIST | 0,5 | Random | 8.107 | 9.885 | 6.765 | 5.442 | 6.112 |
| MNIST | 0,5 | Oort | 4.397 | 3.876 | 3.375 | 4.351 | 4.094 |
| MNIST | 0,5 | FairFedCS | 8.427 | 8.775 | 6.200 | 5.534 | 6.290 |
| MNIST | 1,0 | Random | 7.442 | 6.032 | 7.603 | 5.744 | 7.386 |
| MNIST | 1,0 | Oort | 4.008 | 4.363 | 3.501 | 3.329 | 4.427 |
| MNIST | 1,0 | FairFedCS | 7.602 | 5.600 | 7.591 | 5.339 | 7.219 |
| CIFAR-10 | 0,1 | Random | 8.989 | 5.525 | 8.911 | 7.961 | 13.126 |
| CIFAR-10 | 0,1 | Oort | 3.426 | 3.016 | 2.862 | 3.536 | 2.995 |
| CIFAR-10 | 0,1 | FairFedCS | 8.494 | 5.519 | 9.715 | 7.736 | 11.537 |
| CIFAR-10 | 0,5 | Random | 7.807 | 6.656 | 6.382 | 4.437 | 5.625 |
| CIFAR-10 | 0,5 | Oort | 4.105 | 3.598 | 3.515 | 3.277 | 3.681 |
| CIFAR-10 | 0,5 | FairFedCS | 8.524 | 6.561 | 6.282 | 5.005 | 5.416 |
| CIFAR-10 | 1,0 | Random | 6.923 | 6.708 | 5.831 | 4.324 | 6.152 |
| CIFAR-10 | 1,0 | Oort | 3.582 | 3.136 | 4.679 | 3.339 | 3.799 |
| CIFAR-10 | 1,0 | FairFedCS | 8.218 | 6.063 | 6.403 | 4.124 | 6.375 |

Beberapa pola sudah terlihat dari data mentah ini sebelum dirangkum.

1. **Nilai ekstrem menentukan sebagian besar simpangan baku.** Pada MNIST α = 0,1, A1 Random dengan _seed_ 42 hanya 96,19%, sedangkan empat _seed_ lainnya 98,41–99,08%. _Run_ yang sama juga memiliki B1 tertinggi pada sel tersebut (0,0357). Nilai ini terjadi karena akurasi Random turun pada ronde terakhir _run_ tersebut (Gambar 3.5). Pada CIFAR-10 α = 0,1, A1 FairFedCS berkisar 46,85–65,68%, dengan _seed_ 1024 jauh lebih tinggi daripada empat _seed_ lainnya.
2. **B3 Random hampir sama di semua kondisi untuk _seed_ yang sama**, misalnya 3,78 untuk _seed_ 1024 di keenam kondisi. Hal ini sesuai dengan sifat seleksi acak yang tidak bergantung pada data maupun perangkat klien. Rata-rata B3 Random, yaitu 3,16–3,19, juga dekat dengan nilai teoretis 3,0 untuk $y_i \sim \mathrm{Binomial}(100;\ 0{,}1)$ (Subbab 2.4.3), sehingga implementasi Random berperilaku sesuai definisinya. B3 Oort pada CIFAR-10 α = 0,1 (6,87–9,76) lebih tinggi daripada seluruh nilai B3 Random dan FairFedCS pada sel yang sama.
3. **Target CIFAR-10 tidak tercapai pada α = 0,1** oleh _run_ mana pun. Karena itu, A2 dan T tidak terdefinisi pada sel tersebut, dan efisiensi waktu pada sel itu hanya dibandingkan melalui T_total. Sebaliknya, target MNIST tercapai pada ronde ke-1 hingga ke-10 di semua _run_, sehingga T pada MNIST hanya mencerminkan beberapa ronde awal pelatihan.
4. **T_total Oort lebih kecil daripada Random dan FairFedCS pada _seed_ yang sama di seluruh 30 kombinasi dataset × α × _seed_.** Pola ini tidak terlihat pada A1. Contohnya, pada CIFAR-10 α = 0,5, Oort memiliki A1 lebih tinggi daripada Random pada dua dari lima _seed_.

### **3.3 Statistik Deskriptif dan Visualisasi Hasil**

Subbab ini merangkum nilai per _run_ pada Subbab 3.2.4 menjadi rata-rata, simpangan baku, dan interval kepercayaan per sel, lalu menyajikannya dalam bentuk grafik. Signifikansi perbedaan yang terlihat di sini diuji pada Subbab 3.4.

#### **3.3.1 Akurasi Global**

Akurasi global akhir (A1) disajikan pada Tabel 3.12 dan Gambar 3.3, sedangkan sebarannya antar-_seed_ ditunjukkan pada Gambar 3.4.

**Tabel 3.12** Akurasi global akhir A1 (%), rata-rata ± simpangan baku [IK 95%]

| **Dataset** | **α** | **Random** | **Oort** | **FairFedCS** |
| --- | --- | --- | --- | --- |
| MNIST | 0,1 | 98,27 ± 1,19 [96,79; 99,74] | 98,47 ± 0,22 [98,20; 98,75] | 98,83 ± 0,21 [98,56; 99,09] |
| MNIST | 0,5 | 99,19 ± 0,05 [99,13; 99,25] | 99,14 ± 0,07 [99,05; 99,23] | 99,16 ± 0,11 [99,03; 99,30] |
| MNIST | 1,0 | 99,18 ± 0,08 [99,09; 99,28] | 99,22 ± 0,05 [99,15; 99,28] | 99,24 ± 0,05 [99,18; 99,30] |
| CIFAR-10 | 0,1 | 52,32 ± 3,43 [48,06; 56,59] | 55,64 ± 1,63 [53,61; 57,66] | 54,72 ± 7,14 [45,86; 63,59] |
| CIFAR-10 | 0,5 | 70,57 ± 1,05 [69,26; 71,88] | 70,05 ± 0,65 [69,25; 70,85] | 69,75 ± 1,55 [67,83; 71,67] |
| CIFAR-10 | 1,0 | 73,14 ± 0,75 [72,21; 74,07] | 72,29 ± 0,97 [71,09; 73,49] | 72,61 ± 0,55 [71,93; 73,29] |

\[GAMBAR 3.3: sisipkan notebooks/figures/results_system_n50/03_heatmap_A1.png di sini\]

**Gambar 3.3** Rata-rata akurasi global akhir A1 per strategi dan α

\[GAMBAR 3.4: sisipkan notebooks/figures/results_system_n50/04_boxplot_A1.png di sini\]

**Gambar 3.4** Sebaran A1 dari lima _seed_ per strategi dan α

Pada setiap kombinasi dataset dan α, interval kepercayaan ketiga strategi saling tumpang tindih. Perbedaan rata-rata terbesar antarstrategi terdapat pada CIFAR-10 α = 0,1, yaitu Oort 55,64% dan Random 52,32%. Selisih 3,3 poin ini lebih kecil daripada sebaran antar-_seed_ FairFedCS pada sel yang sama, yang berkisar 46,85–65,68%. Pada sel tersebut, Oort memiliki sebaran paling sempit (simpangan baku 1,63), sedangkan FairFedCS memiliki sebaran paling lebar (7,14). Pada MNIST, akurasi ketiga strategi berada pada 98,3–99,2%, sehingga ruang untuk membedakan strategi sangat sempit. Sebaliknya, perbedaan antar-α sangat besar. Pada CIFAR-10, A1 turun 16,7–20,8 poin dari α = 1,0 ke α = 0,1, sedangkan pada MNIST hanya turun 0,4–0,9 poin.

Rata-rata akurasi sepanjang ronde (A_auc) disajikan pada Tabel 3.13, dan contoh progres akurasi per ronde ditunjukkan pada Gambar 3.5.

**Tabel 3.13** Rata-rata akurasi sepanjang ronde A_auc (%), rata-rata ± simpangan baku

| **Dataset** | **α** | **Random** | **Oort** | **FairFedCS** |
| --- | --- | --- | --- | --- |
| MNIST | 0,1 | 95,02 ± 0,94 | 94,06 ± 0,88 | 95,61 ± 0,46 |
| MNIST | 0,5 | 98,49 ± 0,16 | 98,49 ± 0,16 | 98,61 ± 0,10 |
| MNIST | 1,0 | 98,80 ± 0,03 | 98,78 ± 0,05 | 98,87 ± 0,08 |
| CIFAR-10 | 0,1 | 41,18 ± 0,84 | 42,09 ± 2,72 | 43,49 ± 3,92 |
| CIFAR-10 | 0,5 | 62,65 ± 0,65 | 61,97 ± 0,40 | 62,97 ± 0,66 |
| CIFAR-10 | 1,0 | 65,77 ± 0,27 | 65,17 ± 0,68 | 66,09 ± 0,46 |

\[GAMBAR 3.5: sisipkan notebooks/figures/results_system_n50/06_accuracy_progression.png di sini\]

**Gambar 3.5** Progres akurasi global per ronde pada MNIST, _seed_ 42, untuk α = 0,1, 0,5, dan 1,0. Garis putus-putus menunjukkan target akurasi 85%.

Selisih A_auc antarstrategi paling besar 1,6 poin pada MNIST dan 2,3 poin pada CIFAR-10. Secara rata-rata, FairFedCS memiliki A_auc tertinggi di keenam sel. Pada Gambar 3.5, perbedaan antarstrategi hanya terlihat pada ronde-ronde awal α = 0,1. Pada ronde tersebut, kurva Oort naik lebih lambat dan lebih berfluktuasi. Setelah sekitar ronde ke-20, ketiga kurva berimpit. Pada α = 0,5 dan 1,0, ketiga kurva sudah melampaui target dalam 1–2 ronde.

#### **3.3.2 Efisiensi Waktu**

Ronde menuju target (A2), waktu simulasi menuju target (T), dan waktu simulasi seluruh pelatihan (T_total) disajikan pada Tabel 3.14 dan Tabel 3.15, serta Gambar 3.6 hingga Gambar 3.9.

**Tabel 3.14** Waktu simulasi menuju target T (detik), rata-rata ± simpangan baku, beserta rasio terhadap Oort

| **Dataset** | **α** | **Random** | **Oort** | **FairFedCS** | **Random/Oort** | **FairFedCS/Oort** |
| --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | 556 ± 165 | 174 ± 74 | 647 ± 501 | 3,19× | 3,71× |
| MNIST | 0,5 | 118 ± 78 | 44 ± 9 | 111 ± 58 | 2,71× | 2,56× |
| MNIST | 1,0 | 41 ± 13 | 32 ± 15 | 63 ± 33 | 1,28× | 2,00× |
| CIFAR-10 | 0,1 | tidak tercapai | tidak tercapai | tidak tercapai | — | — |
| CIFAR-10 | 0,5 | 3.983 ± 1.430 | 2.507 ± 272 | 3.713 ± 861 | 1,59× | 1,48× |
| CIFAR-10 | 1,0 | 2.485 ± 415 | 1.699 ± 141 | 2.818 ± 549 | 1,46× | 1,66× |

**Tabel 3.15** Ronde menuju target A2 dan waktu simulasi seluruh pelatihan T_total, rata-rata ± simpangan baku

| **Dataset** | **α** | **A2 Random** | **A2 Oort** | **A2 FairFedCS** | **T_total Random (detik)** | **T_total Oort (detik)** | **T_total FairFedCS (detik)** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | 6,4 ± 2,2 | 7,2 ± 1,3 | 5,8 ± 1,9 | 9.165 ± 1.342 | 4.117 ± 1.035 | 8.238 ± 1.352 |
| MNIST | 0,5 | 1,8 ± 0,4 | 2,0 ± 0,0 | 2,0 ± 0,0 | 7.262 ± 1.766 | 4.019 ± 416 | 7.045 ± 1.455 |
| MNIST | 1,0 | 1,0 ± 0,0 | 1,2 ± 0,4 | 1,2 ± 0,4 | 6.842 ± 880 | 3.926 ± 496 | 6.670 ± 1.111 |
| CIFAR-10 | 0,1 | tidak tercapai | tidak tercapai | tidak tercapai | 8.902 ± 2.745 | 3.167 ± 295 | 8.600 ± 2.243 |
| CIFAR-10 | 0,5 | 65,8 ± 9,3 | 74,6 ± 12,0 | 60,0 ± 7,1 | 6.181 ± 1.251 | 3.635 ± 303 | 6.358 ± 1.365 |
| CIFAR-10 | 1,0 | 43,0 ± 3,1 | 54,4 ± 3,4 | 46,2 ± 2,5 | 5.988 ± 1.026 | 3.707 ± 598 | 6.237 ± 1.455 |

\[GAMBAR 3.6: sisipkan notebooks/figures/results_system_n50/05_A2_rounds_to_target.png di sini\]

**Gambar 3.6** Ronde menuju target A2 per strategi terhadap α (rata-rata ± simpangan baku). Pada CIFAR-10 α = 0,1, target tidak tercapai.

\[GAMBAR 3.7: sisipkan notebooks/figures/results_system_n50/13_time_to_accuracy_cifar10.png di sini\]

**Gambar 3.7** Akurasi global terhadap waktu simulasi kumulatif pada CIFAR-10

\[GAMBAR 3.8: sisipkan notebooks/figures/results_system_n50/13_time_to_accuracy_mnist.png di sini\]

**Gambar 3.8** Akurasi global terhadap waktu simulasi kumulatif pada MNIST

\[GAMBAR 3.9: sisipkan notebooks/figures/results_system_n50/14_mean_round_duration.png di sini\]

**Gambar 3.9** Rata-rata durasi ronde simulasi per strategi dan α

Secara deskriptif, Oort mencapai target paling cepat secara waktu pada kelima sel yang dapat diukur, yaitu 1,28–3,19 kali lebih cepat daripada Random dan 1,48–3,71 kali lebih cepat daripada FairFedCS (Tabel 3.14). T_total Oort juga 38–64% lebih singkat daripada Random dan 41–63% lebih singkat daripada FairFedCS di keenam sel (Tabel 3.15). Pada CIFAR-10 α = 0,1, yang tidak dapat diukur dengan T, T_total Oort sekitar 3.167 detik, sedangkan Random 8.902 detik dan FairFedCS 8.600 detik.

Keunggulan waktu Oort tersebut tidak berasal dari jumlah ronde. Pada CIFAR-10, Oort justru membutuhkan ronde paling banyak untuk mencapai target, yaitu 74,6 ronde pada α = 0,5 dan 54,4 ronde pada α = 1,0, dibandingkan Random 65,8 dan 43,0 ronde serta FairFedCS 60,0 dan 46,2 ronde (Tabel 3.15 dan Gambar 3.6). Pada Gambar 3.7 dan Gambar 3.8, kurva Oort berada di sebelah kiri kurva strategi lain karena setiap rondenya lebih singkat (Gambar 3.9). Sebagai gambaran, rata-rata durasi ronde pada CIFAR-10 α = 0,1 adalah sekitar 32 detik untuk Oort dan 89 detik untuk Random, yang diperoleh dari T_total dibagi 100 ronde. Pada MNIST, rata-rata A2 hanya 1,0–7,2 ronde, sehingga perbedaan A2 antarstrategi kecil.

#### **3.3.3 Keadilan Akurasi Antarklien**

Simpangan baku akurasi antarklien (B1) disajikan pada Tabel 3.16. B1 bersama koefisien Gini (B2) ditunjukkan pada Gambar 3.10.

**Tabel 3.16** Simpangan baku akurasi antarklien B1, rata-rata ± simpangan baku (nilai lebih kecil berarti lebih adil)

| **Dataset** | **α** | **Random** | **Oort** | **FairFedCS** |
| --- | --- | --- | --- | --- |
| MNIST | 0,1 | 0,0150 ± 0,0118 | 0,0112 ± 0,0028 | 0,0095 ± 0,0031 |
| MNIST | 0,5 | 0,0034 ± 0,0005 | 0,0034 ± 0,0007 | 0,0037 ± 0,0008 |
| MNIST | 1,0 | 0,0023 ± 0,0003 | 0,0026 ± 0,0004 | 0,0026 ± 0,0002 |
| CIFAR-10 | 0,1 | 0,216 ± 0,023 | 0,179 ± 0,017 | 0,188 ± 0,025 |
| CIFAR-10 | 0,5 | 0,074 ± 0,014 | 0,081 ± 0,003 | 0,092 ± 0,021 |
| CIFAR-10 | 1,0 | 0,055 ± 0,005 | 0,075 ± 0,007 | 0,072 ± 0,005 |

\[GAMBAR 3.10: sisipkan notebooks/figures/results_system_n50/07_B1_B2_vs_alpha.png di sini\]

**Gambar 3.10** Keadilan akurasi antarklien B1 dan B2 terhadap α

B1 meningkat tajam ketika α mengecil. Pada CIFAR-10, B1 naik 2,4–3,9 kali dari α = 1,0 ke α = 0,1, yaitu dari 0,055–0,075 menjadi 0,179–0,216. Perbedaan antarstrategi jauh lebih kecil daripada perbedaan antar-α. Pada CIFAR-10, garis strategi pada Gambar 3.10 saling bersilangan. Random paling merata pada α = 0,5 dan 1,0, tetapi paling timpang pada α = 0,1. Pada MNIST, B1 Random α = 0,1 yang tinggi terutama berasal dari satu _run_ (_seed_ 42; lihat Subbab 3.2.4).

#### **3.3.4 Keadilan Partisipasi**

Simpangan baku jumlah partisipasi (B3) dan _Jain's Fairness Index_ berbobot kualitas (B4) disajikan pada Tabel 3.17, Gambar 3.11, dan Gambar 3.13. Pola partisipasi setiap klien ditunjukkan pada Gambar 3.12.

**Tabel 3.17** Keadilan partisipasi B3 (↓) dan B4 (↑), rata-rata ± simpangan baku

| **Dataset** | **α** | **B3 Random** | **B3 Oort** | **B3 FairFedCS** | **B4 Random** | **B4 Oort** | **B4 FairFedCS** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MNIST | 0,1 | 3,19 ± 0,39 | 5,84 ± 0,56 | 4,49 ± 0,36 | 0,873 ± 0,023 | 0,700 ± 0,044 | 0,836 ± 0,021 |
| MNIST | 0,5 | 3,17 ± 0,41 | 4,60 ± 0,64 | 4,42 ± 0,24 | 0,882 ± 0,022 | 0,806 ± 0,036 | 0,845 ± 0,023 |
| MNIST | 1,0 | 3,16 ± 0,42 | 4,43 ± 0,89 | 4,43 ± 0,21 | 0,887 ± 0,027 | 0,829 ± 0,050 | 0,842 ± 0,016 |
| CIFAR-10 | 0,1 | 3,19 ± 0,39 | 8,35 ± 1,04 | 4,70 ± 0,35 | 0,875 ± 0,018 | 0,569 ± 0,092 | 0,829 ± 0,033 |
| CIFAR-10 | 0,5 | 3,17 ± 0,41 | 6,16 ± 0,11 | 4,82 ± 0,39 | 0,849 ± 0,050 | 0,707 ± 0,046 | 0,832 ± 0,019 |
| CIFAR-10 | 1,0 | 3,19 ± 0,39 | 5,80 ± 0,45 | 4,49 ± 0,61 | 0,888 ± 0,032 | 0,728 ± 0,035 | 0,842 ± 0,036 |

\[GAMBAR 3.11: sisipkan notebooks/figures/results_system_n50/08_B3_participation_fairness.png di sini\]

**Gambar 3.11** Keadilan partisipasi B3 terhadap α

\[GAMBAR 3.12: sisipkan notebooks/figures/results_system_n50/09_participation_pattern.png di sini\]

**Gambar 3.12** Jumlah keterpilihan setiap klien pada MNIST α = 0,1, _seed_ 42

\[GAMBAR 3.13: sisipkan notebooks/figures/results_system_n50/16_jfi_selection_fairness.png di sini\]

**Gambar 3.13** _Jain's Fairness Index_ berbobot kualitas B4 per strategi dan α

Berbeda dengan metrik akurasi, perbedaan antarstrategi pada keadilan partisipasi terlihat jelas. Urutan rata-rata B3 sama di semua kondisi, yaitu Random paling merata, diikuti FairFedCS, lalu Oort. Pada Gambar 3.12, satu klien Oort terpilih 34 kali, padahal rata-rata keterpilihan setiap klien adalah 10 kali. Ketimpangan Oort meningkat ketika α mengecil. Pada CIFAR-10, B3 Oort naik dari 5,80 pada α = 1,0 menjadi 8,35 pada α = 0,1, sedangkan B3 Random dan FairFedCS relatif stabil terhadap α (Gambar 3.11). B4 memberikan urutan yang sama, yaitu Random > FairFedCS > Oort di semua kondisi (Gambar 3.13).

#### **3.3.5 Hubungan antara Akurasi dan Keadilan**

Hubungan antara A1 dan B1 untuk setiap _run_ ditunjukkan pada Gambar 3.14, dan hubungan antara A1 dan B3 ditunjukkan pada Gambar 3.15.

\[GAMBAR 3.14: sisipkan notebooks/figures/results_system_n50/10_scatter_A1_vs_B1.png di sini\]

**Gambar 3.14** Hubungan A1 dan B1 pada setiap _run_. Warna menunjukkan strategi dan bentuk penanda menunjukkan α.

\[GAMBAR 3.15: sisipkan notebooks/figures/results_system_n50/11_scatter_A1_vs_B3.png di sini\]

**Gambar 3.15** Hubungan A1 dan B3 pada setiap _run_

Pada Gambar 3.14, titik-titik mengelompok menurut α, bukan menurut strategi. _Run_ dengan akurasi tinggi juga memiliki B1 rendah, sehingga titik-titik membentuk pola menurun. Pada Gambar 3.15, titik-titik berlapis menurut strategi. Random berada pada B3 terendah, Oort pada B3 tertinggi, dan akurasi ketiganya berada pada rentang yang sama. Kedua pola ini dianalisis lebih lanjut pada Subbab 3.4.3.

### **3.4 Hasil Analisis Statistik**

#### **3.4.1 Uji Asumsi**

Hasil uji asumsi ANOVA disajikan pada Tabel 3.18.

**Tabel 3.18** Nilai _p_ uji normalitas residual (Shapiro–Wilk) dan homogenitas varians (Levene)

| **Metrik** | **Shapiro–Wilk MNIST** | **Shapiro–Wilk CIFAR-10** | **Levene MNIST** | **Levene CIFAR-10** |
| --- | --- | --- | --- | --- |
| A1 | < 0,001 | < 0,001 | 0,180 | 0,007 |
| A_auc | < 0,001 | < 0,001 | 0,006 | 0,021 |
| B1 | < 0,001 | 0,028 | 0,098 | 0,242 |
| B1_lastK | < 0,001 | 0,409 | 0,058 | 0,020 |
| B3 | 0,550 | 0,095 | 0,438 | 0,457 |
| B4 | 0,131 | 0,036 | 0,606 | 0,620 |
| T_total | 0,441 | 0,005 | 0,607 | 0,196 |

Normalitas residual tidak terpenuhi pada A1, A_auc, dan B1 di kedua dataset, serta pada beberapa metrik lain di salah satu dataset. Sebagian pelanggaran ini berasal dari nilai ekstrem yang telah diidentifikasi pada Subbab 3.2.4. Sesuai rancangan pada Subbab 2.4.4, kesimpulan ANOVA dikonfirmasi dengan uji Kruskal–Wallis dan Mann–Whitney dengan koreksi Holm.

#### **3.4.2 Pengaruh Strategi Seleksi Klien (Rumusan Masalah 1)**

Hasil ANOVA dua arah untuk seluruh metrik disajikan pada Tabel 3.19, dan hasil uji non-parametrik per sel disajikan pada Tabel 3.20.

**Tabel 3.19** Hasil ANOVA dua arah (strategi × α) per dataset. Setiap sel berisi F; _p_; η²p.

| **Metrik** | **Dataset** | **Strategi, F(2, 36)** | **α, F(2, 36)** | **Strategi × α, F(4, 36)** |
| --- | --- | --- | --- | --- |
| A1 | MNIST | 0,89; 0,419; 0,047 | 13,07; < 0,001; 0,421 | 0,75; 0,564; 0,077 |
| A1 | CIFAR-10 | 0,20; 0,820; 0,011 | 189,61; < 0,001; 0,913 | 0,94; 0,453; 0,094 |
| A_auc | MNIST | 6,10; 0,005; 0,253 | 335,35; < 0,001; 0,949 | 4,21; 0,007; 0,319 |
| A_auc | CIFAR-10 | 1,96; 0,156; 0,098 | 864,06; < 0,001; 0,980 | 0,65; 0,632; 0,067 |
| B1 | MNIST | 0,59; 0,559; 0,032 | 23,03; < 0,001; 0,561 | 0,83; 0,512; 0,085 |
| B1 | CIFAR-10 | 0,55; 0,580; 0,030 | 298,00; < 0,001; 0,943 | 5,56; 0,001; 0,382 |
| B2 | MNIST | 0,65; 0,530; 0,035 | 20,15; < 0,001; 0,528 | 0,87; 0,492; 0,088 |
| B2 | CIFAR-10 | 0,85; 0,437; 0,045 | 168,79; < 0,001; 0,904 | 3,38; 0,019; 0,273 |
| B1_lastK | MNIST | 0,21; 0,808; 0,012 | 114,93; < 0,001; 0,865 | 0,16; 0,957; 0,017 |
| B1_lastK | CIFAR-10 | 1,65; 0,207; 0,084 | 574,60; < 0,001; 0,970 | 1,94; 0,125; 0,177 |
| B3 | MNIST | 50,87; < 0,001; 0,739 | 4,56; 0,017; 0,202 | 3,68; 0,013; 0,290 |
| B3 | CIFAR-10 | 182,43; < 0,001; 0,910 | 12,92; < 0,001; 0,418 | 11,59; < 0,001; 0,563 |
| B4 | MNIST | 41,25; < 0,001; 0,696 | 11,04; < 0,001; 0,380 | 7,02; < 0,001; 0,438 |
| B4 | CIFAR-10 | 85,91; < 0,001; 0,827 | 7,05; 0,003; 0,282 | 6,13; < 0,001; 0,405 |
| T_total | MNIST | 45,53; < 0,001; 0,717 | 5,59; 0,008; 0,237 | 1,23; 0,316; 0,120 |
| T_total | CIFAR-10 | 28,65; < 0,001; 0,614 | 5,42; 0,009; 0,231 | 2,44; 0,064; 0,214 |

**Tabel 3.20** Nilai _p_ Kruskal–Wallis per kombinasi dataset dan α, beserta pasangan yang signifikan setelah koreksi Holm

| **Dataset, α** | **A1** | **B1** | **B3** | **T** | **T_total** |
| --- | --- | --- | --- | --- | --- |
| MNIST, 0,1 | 0,150 | 0,677 | 0,002; R < F < O | 0,009; O < R, O < F | 0,008; O < R, O < F |
| MNIST, 0,5 | 0,652 | 0,811 | 0,011; R < O, R < F | 0,013; O < R, O < F | 0,009; O < R, O < F |
| MNIST, 1,0 | 0,482 | 0,174 | 0,012; R < O, R < F | 0,060 | 0,009; O < R, O < F |
| CIFAR-10, 0,1 | 0,330 | 0,048; O < R | 0,002; R < F < O | tidak dapat diuji | 0,009; O < R, O < F |
| CIFAR-10, 0,5 | 0,832 | 0,326 | 0,002; R < F < O | 0,019; O < R, O < F | 0,009; O < R, O < F |
| CIFAR-10, 1,0 | 0,265 | 0,009; R < O, R < F | 0,003; R < F < O | 0,009; O < R, O < F | 0,019; O < R, O < F |

_Keterangan: R = Random, O = Oort, F = FairFedCS. Tanda "<" berarti nilai metrik lebih kecil, yang untuk B1, B3, T, dan T_total berarti lebih baik. Pasangan hanya dicantumkan bila Kruskal–Wallis signifikan dan p_Holm < 0,05._

**Akurasi global.** Efek strategi pada A1 tidak signifikan, baik pada MNIST (F(2, 36) = 0,89; p = 0,419; η²p = 0,047) maupun CIFAR-10 (F(2, 36) = 0,20; p = 0,820; η²p = 0,011). Interaksi strategi × α juga tidak signifikan (MNIST p = 0,564; CIFAR-10 p = 0,453). Uji Kruskal–Wallis memberikan kesimpulan yang sama di keenam sel, dengan p antara 0,150 dan 0,832 (Tabel 3.20). Dengan demikian, tidak ditemukan bukti bahwa strategi seleksi klien memengaruhi akurasi global akhir.

A_auc merupakan satu-satunya metrik akurasi dengan efek strategi yang signifikan, dan hanya pada MNIST (F(2, 36) = 6,10; p = 0,005; η²p = 0,253), disertai interaksi strategi × α (F(4, 36) = 4,21; p = 0,007; η²p = 0,319). Uji per sel menunjukkan bahwa efek tersebut berasal dari MNIST α = 0,1 (Kruskal–Wallis p = 0,018), dengan FairFedCS lebih tinggi daripada Oort (95,61% dan 94,06%; p_Holm = 0,024). Hal ini sesuai dengan Gambar 3.5, ketika kurva Oort naik lebih lambat pada ronde-ronde awal α = 0,1. Pada CIFAR-10, efek strategi pada A_auc tidak signifikan (p = 0,156). Kruskal–Wallis pada CIFAR-10 α = 1,0 menghasilkan p = 0,044, tetapi tidak ada pasangan strategi yang tetap signifikan setelah koreksi Holm.

**Efisiensi waktu.** Uji Kruskal–Wallis pada T signifikan pada empat dari lima sel yang dapat diuji. Pada keempat sel itu, Oort lebih cepat daripada Random dan daripada FairFedCS setelah koreksi Holm, dengan p_Holm antara 0,024 dan 0,048. Satu-satunya sel yang tidak signifikan adalah MNIST α = 1,0 (Kruskal–Wallis p = 0,060), yang juga memiliki percepatan terkecil (1,28 kali). Random dan FairFedCS tidak berbeda signifikan di sel mana pun (p_Holm ≥ 0,29). Pada CIFAR-10 α = 0,5, nilai p_Holm untuk kedua pasangan yang melibatkan Oort adalah 0,048, sehingga hasil pada sel ini berada dekat batas signifikansi.

Efek strategi pada T_total signifikan dan besar di kedua dataset (MNIST F(2, 36) = 45,53; p < 0,001; η²p = 0,717; CIFAR-10 F(2, 36) = 28,65; p < 0,001; η²p = 0,614), tanpa interaksi yang signifikan dengan α (MNIST p = 0,316; CIFAR-10 p = 0,064). Kruskal–Wallis signifikan di keenam sel, termasuk CIFAR-10 α = 0,1 yang tidak dapat diuji dengan T. α juga berpengaruh signifikan pada T_total (MNIST p = 0,008; CIFAR-10 p = 0,009). Pada Random dan FairFedCS, T_total cenderung lebih panjang pada α = 0,1. Hasil ini bergantung pada simulasi heterogenitas perangkat (Subbab 2.4.2), karena hanya Oort yang menggunakan informasi durasi klien dalam seleksi.

**Keadilan akurasi antarklien.** Efek utama strategi pada B1 tidak signifikan, baik pada MNIST (F(2, 36) = 0,59; p = 0,559; η²p = 0,032) maupun CIFAR-10 (F(2, 36) = 0,55; p = 0,580; η²p = 0,030). Pada CIFAR-10 terdapat interaksi strategi × α yang signifikan (F(4, 36) = 5,56; p = 0,001; η²p = 0,382), yang sesuai dengan garis yang bersilangan pada Gambar 3.10. B2 memberikan kesimpulan yang sama, yaitu efek strategi tidak signifikan (MNIST p = 0,530; CIFAR-10 p = 0,437) dan terdapat interaksi pada CIFAR-10 (p = 0,019). Uji per sel menunjukkan perbedaan B1 yang signifikan hanya pada dua sel CIFAR-10. Pada α = 1,0, Random lebih merata daripada Oort dan FairFedCS (Kruskal–Wallis p = 0,009; p_Holm = 0,024 untuk kedua pasangan). Pada α = 0,1, Oort lebih merata daripada Random (Kruskal–Wallis p = 0,048; p_Holm = 0,048).

Karena interaksi pada B1 signifikan, ANOVA diulang pada B1_lastK sesuai rancangan pada Subbab 2.4.4. Hasilnya disajikan pada Tabel 3.21.

**Tabel 3.21** Uji ketahanan B1 pada CIFAR-10: B1 ronde terakhir dibandingkan dengan B1_lastK

| **Uji** | **B1 (ronde terakhir)** | **B1_lastK (rata-rata lima ronde terakhir)** |
| --- | --- | --- |
| Interaksi strategi × α (ANOVA) | F(4, 36) = 5,56; p = 0,001 | F(4, 36) = 1,94; p = 0,125 |
| α = 0,1 (Kruskal–Wallis) | p = 0,048; Oort < Random | p = 0,811 |
| α = 0,5 (Kruskal–Wallis) | p = 0,326 | p = 0,046; tidak ada pasangan signifikan setelah Holm |
| α = 1,0 (Kruskal–Wallis) | p = 0,009; Random < Oort, Random < FairFedCS | p = 0,015; Random < Oort, Random < FairFedCS (p_Holm = 0,048) |

Interaksi strategi × α tidak lagi signifikan pada B1_lastK. Keunggulan Oort pada CIFAR-10 α = 0,1 juga hilang (p = 0,811), dengan nilai B1_lastK ketiga strategi pada sel tersebut berada pada 0,190–0,199. Dengan demikian, keunggulan tersebut kemungkinan berasal dari fluktuasi pada ronde terakhir. Temuan B1 yang bertahan pada kedua ukuran hanyalah keunggulan Random pada CIFAR-10 α = 1,0.

**Keadilan partisipasi.** Efek strategi pada B3 signifikan dan sangat besar di kedua dataset (MNIST F(2, 36) = 50,87; p < 0,001; η²p = 0,739; CIFAR-10 F(2, 36) = 182,43; p < 0,001; η²p = 0,910). Interaksi strategi × α juga signifikan (MNIST p = 0,013; CIFAR-10 p < 0,001), yang terutama berasal dari meningkatnya ketimpangan Oort ketika α mengecil (Subbab 3.3.4). Uji per sel menunjukkan bahwa Random lebih merata daripada kedua strategi lain di keenam sel (p_Holm ≤ 0,042). FairFedCS lebih merata daripada Oort secara signifikan di ketiga sel CIFAR-10 dan di MNIST α = 0,1 (p_Holm ≤ 0,032). Pada MNIST α = 0,5 dan 1,0, perbedaan FairFedCS dan Oort tidak signifikan (p_Holm = 0,421 dan 0,690). Efek strategi pada B4 juga besar dan signifikan (MNIST η²p = 0,696; CIFAR-10 η²p = 0,827; keduanya p < 0,001). Dengan demikian, kesimpulan mengenai keadilan partisipasi tidak berubah bila keadilan diukur relatif terhadap kualitas klien.

Kesimpulan uji non-parametrik sama dengan kesimpulan ANOVA. A1 tidak berbeda signifikan di semua sel. B3 berbeda signifikan di semua sel. Efisiensi waktu Oort signifikan di empat dari lima sel untuk T dan di keenam sel untuk T_total. Perbedaan hanya terdapat pada B1, seperti telah diuraikan di atas.

**Ringkasan jawaban rumusan masalah 1.** Strategi seleksi klien tidak memengaruhi akurasi global akhir secara signifikan di kedua dataset. Pengaruh strategi terhadap keadilan akurasi antarklien bersifat bersyarat dan tidak kokoh, karena hanya keunggulan Random pada CIFAR-10 α = 1,0 yang bertahan pada uji ketahanan. Sebaliknya, strategi sangat memengaruhi keadilan partisipasi, dengan urutan Random > FairFedCS > Oort di semua kondisi, dan efisiensi waktu, dengan Oort sebagai strategi tercepat dalam simulasi heterogenitas perangkat.

#### **3.4.3 Pengaruh Tingkat _Label Skew_ terhadap _Trade-off_ (Rumusan Masalah 2)**

**Pengaruh α.** Tingkat _label skew_ merupakan faktor yang paling berpengaruh pada akurasi global dan keadilan akurasi antarklien (Tabel 3.19). Efek α pada A1 signifikan dan besar di kedua dataset (MNIST F(2, 36) = 13,07; p < 0,001; η²p = 0,421; CIFAR-10 F(2, 36) = 189,61; p < 0,001; η²p = 0,913). Efek α pada B1 juga signifikan dan besar (MNIST F(2, 36) = 23,03; η²p = 0,561; CIFAR-10 F(2, 36) = 298,00; η²p = 0,943; keduanya p < 0,001). Besar efek α ini jauh melampaui besar efek strategi pada kedua metrik, yaitu η²p 0,42–0,94 untuk α dibandingkan η²p 0,01–0,05 untuk strategi. Interaksi strategi × α pada A1 tidak signifikan di kedua dataset, sehingga tidak ada bukti bahwa tingkat _label skew_ mengubah pengaruh strategi terhadap akurasi. Pada B1, interaksi hanya signifikan pada CIFAR-10, dan interaksi tersebut tidak bertahan pada B1_lastK (Subbab 3.4.2).

**Hubungan akurasi dan keadilan akurasi.** Korelasi Spearman antara A1 dan B1 bernilai negatif dan kuat, yaitu ρ = −0,90 pada CIFAR-10 dan ρ = −0,76 pada MNIST, dengan p < 10⁻⁸ pada keduanya. Korelasi negatif ini berarti _run_ dengan akurasi global yang lebih tinggi juga memiliki ketimpangan akurasi antarklien yang lebih rendah. Dengan demikian, tidak terdapat _trade-off_ antara akurasi global dan keadilan akurasi antarklien. Pengelompokan titik menurut α pada Gambar 3.14 menunjukkan bahwa kedua metrik digerakkan bersama oleh tingkat _label skew_. Sebaliknya, pada Gambar 3.15 strategi dibedakan oleh B3 pada akurasi yang sama. Artinya, perbedaan nyata antarstrategi terletak pada pemerataan partisipasi, bukan pada akurasi.

**_Pareto frontier_.** _Pareto frontier_ untuk A1 (dimaksimalkan) dan B1 (diminimalkan) disusun dari nilai rata-rata per kombinasi dataset dan α (Tabel 3.22, Gambar 3.16, dan Gambar 3.17).

**Tabel 3.22** Strategi yang tidak didominasi (_Pareto-optimal_) untuk A1 dan B1

| **α** | **MNIST** | **CIFAR-10** |
| --- | --- | --- |
| 0,1 | FairFedCS | Oort |
| 0,5 | Random | Random |
| 1,0 | Random, Oort, FairFedCS | Random |

\[GAMBAR 3.16: sisipkan notebooks/figures/results_system_n50/15_pareto_mnist_A1_vs_B1.png di sini\]

**Gambar 3.16** _Pareto frontier_ A1 dan B1 pada MNIST

\[GAMBAR 3.17: sisipkan notebooks/figures/results_system_n50/15_pareto_cifar10_A1_vs_B1.png di sini\]

**Gambar 3.17** _Pareto frontier_ A1 dan B1 pada CIFAR-10

Pada lima dari enam kombinasi, satu strategi sekaligus memiliki A1 tertinggi dan B1 terendah, sehingga strategi tersebut mendominasi dua strategi lainnya. Pola ini konsisten dengan tidak adanya _trade-off_ antara akurasi dan keadilan akurasi. Satu-satunya pengecualian adalah MNIST α = 1,0, dengan ketiga strategi tidak saling mendominasi. Namun, selisih A1 dan B1 antarstrategi pada sel tersebut sangat kecil, yaitu di bawah 0,06 poin untuk A1 dan di bawah 0,0004 untuk B1.

Sesuai rancangan pada Subbab 2.4.4, dominasi dengan selisih lebih kecil daripada simpangan baku antar-_seed_ tidak ditafsirkan secara kuat. Kondisi ini berlaku pada hampir semua sel. Contohnya, keunggulan Oort atas FairFedCS dalam A1 pada CIFAR-10 α = 0,1 hanya 0,9 poin, sedangkan simpangan baku FairFedCS pada sel tersebut 7,14 poin. Karena itu, strategi yang menjadi _Pareto-optimal_ pada Tabel 3.22 tidak dapat ditafsirkan sebagai strategi terbaik.

**Ringkasan jawaban rumusan masalah 2.** Tingkat _label skew_ berpengaruh signifikan dan besar terhadap akurasi global dan keadilan akurasi antarklien di kedua dataset. Semakin kecil α, semakin rendah akurasi dan semakin timpang akurasi antarklien. Namun, _label skew_ tidak menimbulkan _trade-off_ antara keduanya, karena keduanya memburuk bersamaan (Spearman −0,90 dan −0,76). Tingkat _label skew_ juga tidak mengubah pengaruh strategi terhadap akurasi. _Trade-off_ yang nyata dalam penelitian ini hanya muncul antara efisiensi waktu dan pemerataan partisipasi.

#### **3.4.4 Konsistensi Pola Lintas Dataset (Rumusan Masalah 3)**

**ANOVA tiga arah.** Hasil ANOVA tiga arah pada data yang distandarkan per dataset (Persamaan 2.10) disajikan pada Tabel 3.23. Efek utama dataset bernilai nol akibat standardisasi dan tidak ditafsirkan.

**Tabel 3.23** Interaksi yang melibatkan dataset pada ANOVA tiga arah (_z-score_). Nilai _p_ dari analisis _rank transformation_ ditulis dalam kurung.

| **Metrik** | **Strategi × dataset, F(2, 72)** | **Strategi × α × dataset, F(4, 72)** | **α × dataset, F(2, 72)** |
| --- | --- | --- | --- |
| A1 | p = 0,505; η²p = 0,019 (0,418) | p = 0,799; η²p = 0,022 (0,391) | p = 0,049; η²p = 0,080 (0,039) |
| A_auc | p = 0,129; η²p = 0,055 (0,959) | p = 0,020; η²p = 0,148 (0,128) | p = 0,333; η²p = 0,030 (0,992) |
| B1 | p = 0,530; η²p = 0,017 (0,584) | p = 0,968; η²p = 0,008 (0,312) | p = 0,153; η²p = 0,051 (0,593) |
| B1_lastK | p = 0,812; η²p = 0,006 (0,312) | p = 0,648; η²p = 0,033 (0,224) | p = 0,744; η²p = 0,008 (0,441) |
| B3 | p = 0,008; η²p = 0,127 (0,009) | p = 0,995; η²p = 0,003 (0,812) | p = 0,944; η²p = 0,002 (0,612) |
| B4 | p = 0,097; η²p = 0,063 (0,050) | p = 0,801; η²p = 0,022 (0,457) | p = 0,378; η²p = 0,027 (0,301) |

Pada A1 dan B1, interaksi strategi × dataset dan strategi × α × dataset tidak signifikan dan kecil (η²p ≤ 0,022), dengan kesimpulan yang sama pada _rank transformation_. Sesuai kriteria pada Subbab 2.4.4, hasil ini ditafsirkan sebagai tidak adanya bukti perbedaan pola strategi antardataset, bukan sebagai bukti bahwa pola kedua dataset identik.

Interaksi α × dataset pada A1 signifikan secara marginal (p = 0,049; _rank_ p = 0,039; η²p = 0,080). Interaksi ini mencerminkan perbedaan besarnya penurunan akurasi akibat _label skew_ pada kedua dataset, yaitu 16,7–20,8 poin pada CIFAR-10 dan 0,4–0,9 poin pada MNIST (Subbab 3.3.1). Arah pengaruhnya sama di kedua dataset. Pada A_auc, interaksi strategi × α × dataset signifikan pada data _z-score_ (p = 0,020; η²p = 0,148), tetapi tidak signifikan pada _rank transformation_ (p = 0,128). Karena itu, interaksi tersebut tidak dianggap kokoh.

Pada B3, interaksi strategi × dataset signifikan (p = 0,008; _rank_ p = 0,009; η²p = 0,127). Seperti ditunjukkan di bawah, interaksi ini tidak disebabkan oleh perbedaan urutan strategi, karena urutannya identik di kedua dataset. Interaksi tersebut mencerminkan jarak antarstrategi yang lebih lebar pada CIFAR-10. Pada CIFAR-10, B3 Oort berada pada 5,80–8,35, sedangkan pada MNIST 4,43–5,84 (Tabel 3.17).

**Urutan strategi dan Kendall τ.** Urutan strategi pada setiap α di kedua dataset disajikan pada Tabel 3.24, dan koefisien Kendall τ (Kendall, 1938; Persamaan 2.11) disajikan pada Tabel 3.25.

**Tabel 3.24** Urutan strategi (dari terbaik) pada setiap α dan kesamaannya antardataset

| **Metrik** | **α** | **MNIST** | **CIFAR-10** | **Sama?** |
| --- | --- | --- | --- | --- |
| A1 | 0,1 | F > O > R | O > F > R | Tidak |
| A1 | 0,5 | R > F > O | R > O > F | Tidak |
| A1 | 1,0 | F > O > R | R > F > O | Tidak |
| A_auc | 0,1 | F > R > O | F > O > R | Tidak |
| A_auc | 0,5 | F > R > O | F > R > O | Ya |
| A_auc | 1,0 | F > R > O | F > R > O | Ya |
| B1 | 0,1 | F > O > R | O > F > R | Tidak |
| B1 | 0,5 | R > O > F | R > O > F | Ya |
| B1 | 1,0 | R > O > F | R > F > O | Tidak |
| B3 | 0,1; 0,5; 1,0 | R > F > O | R > F > O | Ya (ketiganya) |
| B4 | 0,1; 0,5; 1,0 | R > F > O | R > F > O | Ya (ketiganya) |

_Keterangan: R = Random, O = Oort, F = FairFedCS. Untuk B1 dan B3, "lebih baik" berarti nilai lebih kecil._

**Tabel 3.25** Koefisien Kendall τ antara MNIST dan CIFAR-10

| **Metrik** | **τ 9 sel (p)** | **τ dalam α, rata-rata** | **α dengan urutan sama** |
| --- | --- | --- | --- |
| A1 | 0,72 (p = 0,006) | 0,11 | 0 dari 3 |
| A_auc | 0,94 (p < 0,001) | 0,78 | 2 dari 3 |
| B1 | 0,83 (p = 0,001) | 0,56 | 1 dari 3 |
| B1_lastK | 0,78 (p = 0,002) | 0,11 | 0 dari 3 |
| B3 | 0,76 (p = 0,005) | 1,00 | 3 dari 3 |
| B4 | 0,89 (p < 0,001) | 1,00 | 3 dari 3 |

Kendall τ untuk sembilan sel strategi × α bernilai tinggi dan signifikan pada semua metrik (0,72–0,94). Namun, nilai tinggi ini terutama mencerminkan pengaruh α yang sama di kedua dataset. Pada kedua dataset, sel dengan α kecil memiliki akurasi rendah dan ketimpangan tinggi, sehingga urutan sel sebagian besar ditentukan oleh α. Ukuran yang lebih tepat untuk menilai konsistensi pola strategi adalah τ dalam α. Pada ukuran ini, B3 dan B4 sejalan sempurna (τ = 1,00), sedangkan A1 dan B1_lastK hampir tidak sejalan (τ = 0,11). B1 dan A_auc berada di antara keduanya (0,56 dan 0,78).

**Sintesis konsistensi.** Jawaban rumusan masalah ketiga perlu dibedakan menurut jenis pola.

1. **Pengaruh _label skew_ konsisten.** Pada kedua dataset, α kecil menurunkan akurasi dan meningkatkan ketimpangan akurasi antarklien. Interaksi α × dataset pada A1 hanya mencerminkan perbedaan besarnya penurunan, bukan arahnya.
2. **Pengaruh strategi terhadap akurasi global tidak menunjukkan inkonsistensi yang signifikan, tetapi juga tidak memiliki urutan yang konsisten.** Urutan strategi pada A1 tidak pernah sama antardataset, yaitu 0 dari 3 α. Hal ini sejalan dengan hasil Subbab 3.4.2, bahwa strategi tidak berpengaruh signifikan terhadap A1 di kedua dataset. Urutan yang tidak konsisten tersebut mencerminkan selisih antarstrategi yang berada dalam variasi acak antar-_seed_. Jadi, yang konsisten adalah ketiadaan efek strategi, bukan urutan strateginya.
3. **Pengaruh strategi terhadap keadilan akurasi antarklien tidak dapat disimpulkan konsisten maupun tidak konsisten.** Interaksi dengan dataset tidak signifikan, tetapi urutan strategi hanya sama pada 1 dari 3 α untuk B1 dan 0 dari 3 α untuk B1_lastK. Selain itu, efek strategi pada B1 hanya muncul pada CIFAR-10. Dengan lima _seed_ per sel, data tidak cukup untuk menyatakan polanya sama maupun berbeda.
4. **Pola keadilan partisipasi konsisten sempurna.** Urutan Random > FairFedCS > Oort pada B3 dan B4 identik di semua α pada kedua dataset (τ dalam α = 1,00). Interaksi strategi × dataset pada B3 hanya mencerminkan jarak antarstrategi yang lebih lebar pada CIFAR-10.

**Ringkasan jawaban rumusan masalah 3.** Pola pengaruh _label skew_ dan pola keadilan partisipasi konsisten antara MNIST dan CIFAR-10 sepanjang rentang α. Untuk akurasi global dan keadilan akurasi antarklien, tidak ditemukan inkonsistensi yang signifikan. Namun, hal ini terutama terjadi karena perbedaan antarstrategi pada kedua metrik tersebut memang kecil, sehingga tidak terdapat pola strategi yang kuat untuk dibandingkan.

### **3.5 Pembahasan**

#### **3.5.1 Dominasi _Label Skew_ atas Strategi Seleksi**

Hasil utama penelitian ini adalah bahwa tingkat _label skew_ menentukan akurasi dan keadilan akurasi antarklien jauh lebih kuat daripada pilihan strategi seleksi. Temuan ini konsisten dengan studi _benchmark_ yang menunjukkan bahwa akurasi FedAvg menurun seiring meningkatnya _label skew_ (Hsu dkk., 2019; Li dkk., 2022). Secara mekanisme, model lokal pada data dengan distribusi label yang timpang cenderung menyesuaikan diri dengan kelas dominan, sehingga arah pembaruan antarklien berbeda dan rata-ratanya menyimpang dari arah optimal distribusi global (Zhu dkk., 2021; Li dkk., 2020b). Penyimpangan ini dialami oleh ketiga strategi, karena ketiganya tetap menggunakan agregasi FedAvg yang sama. Strategi seleksi hanya mengubah klien mana yang dilibatkan, bukan cara pembaruan lokal digabungkan.

Terdapat dua kemungkinan penyebab mengapa strategi seleksi tidak menghasilkan perbedaan akurasi yang terdeteksi. Pertama, dengan 500 slot seleksi untuk 50 klien, setiap klien rata-rata terpilih 10 kali dengan strategi apa pun. Seluruh 50 klien juga pernah terpilih pada ketiga strategi (Tabel 3.6). Bahkan pada Oort, strategi dengan partisipasi paling timpang, seluruh klien telah pernah terpilih pada ronde ke-13 karena mekanisme eksplorasinya (Subbab 2.4.2). Akibatnya, model global pada akhir pelatihan dibentuk dari data sebagian besar klien pada ketiga strategi. Kedua, MNIST mengalami efek plafon. Akurasi 98,3–99,2% pada semua kondisi menyisakan ruang yang sangat kecil untuk perbedaan antarstrategi. Kedua penjelasan ini merupakan interpretasi yang konsisten dengan data, tetapi tidak diuji secara langsung dalam penelitian ini.

#### **3.5.2 Oort: Efisiensi Waktu dan Konsentrasi Partisipasi**

Oort lebih lambat dalam jumlah ronde tetapi lebih cepat dalam waktu. Hal ini sejalan dengan rancangan Oort yang menyeimbangkan efisiensi statistik dan efisiensi sistem (Lai dkk., 2021). Utilitas sistem pada Persamaan (1.3) menurunkan prioritas klien yang lebih lambat dari durasi ronde yang diinginkan, sehingga ronde Oort didominasi klien berperangkat cepat. Karena FedAvg bersifat sinkron dan durasi ronde ditentukan oleh klien terpilih yang paling lambat (Persamaan 2.3), menghindari klien lambat langsung memperpendek setiap ronde. Konsekuensinya, sebagian klien lambat yang datanya mungkin informatif lebih jarang dilibatkan, sehingga Oort membutuhkan lebih banyak ronde untuk mencapai target pada CIFAR-10. Pada simulasi ini, pengurangan durasi ronde lebih besar daripada penambahan jumlah ronde, sehingga Oort tetap tercepat secara waktu.

Percepatan Oort sebesar 1,28–3,19 kali terhadap Random berada dalam rentang 1,2–14,1 kali yang dilaporkan pada paper Oort (Lai dkk., 2021). Namun, kedua angka tersebut tidak dapat dibandingkan secara langsung, karena skala populasi, dataset, model perangkat, dan implementasinya berbeda. Paper Oort juga melaporkan peningkatan akurasi akhir sebesar 1,3–9,8%, sedangkan penelitian ini tidak menemukan peningkatan akurasi yang signifikan. Perbedaan ini dapat berasal dari perbedaan skenario evaluasi. Paper Oort mengevaluasi populasi ribuan hingga jutaan klien dengan partisi alami, sedangkan penelitian ini memakai 50 klien dengan partisi Dirichlet. Perbedaan ini juga dapat berasal dari enam penyesuaian implementasi yang diuraikan pada Subbab 2.4.2.

Ketimpangan partisipasi Oort merupakan konsekuensi langsung dari mekanisme eksploitasi. Klien dengan utilitas tinggi dan perangkat cepat dipilih berulang kali. Penyesuaian kelima dan keenam pada Subbab 2.4.2 membuat seleksi lebih terkonsentrasi pada klien tersebut, dan batas partisipasi 10 kali pada paper tidak diaktifkan. Peningkatan B3 Oort ketika α mengecil juga sejalan dengan mekanisme ini. Pada α kecil, perbedaan _loss_ antarklien lebih besar, sehingga utilitas statistik lebih terkonsentrasi pada sejumlah klien. Penjelasan terakhir ini merupakan dugaan yang belum diuji secara langsung. Temuan ini juga sejalan dengan Cho dkk. (2022), yang menunjukkan bahwa seleksi yang condong pada klien dengan _loss_ tinggi dapat mempercepat konvergensi tetapi menimbulkan bias.

#### **3.5.3 FairFedCS: Keadilan Relatif terhadap Reputasi**

FairFedCS tidak menghasilkan partisipasi yang paling merata. Hasil ini tidak bertentangan dengan rancangannya. Antrean ketidakadilan pada Persamaan (1.6) bertambah sebanding dengan reputasi klien, sehingga klien bereputasi tinggi lebih cepat kembali terpilih. Shi dkk. (2023) secara eksplisit menyatakan bahwa seleksi yang benar-benar merata tidak selalu adil, karena klien yang berkontribusi besar diperlakukan sama dengan klien yang berkontribusi kecil. Random, yang tidak memiliki preferensi apa pun, secara alami menghasilkan partisipasi paling merata. Namun, FairFedCS tetap jauh lebih merata daripada Oort pada sebagian besar kondisi, sehingga mekanisme antreannya berfungsi membatasi konsentrasi partisipasi.

FairFedCS juga tidak unggul pada metrik paper-nya sendiri (B4). Salah satu kemungkinan penyebabnya adalah tidak adanya klien dengan data berderau. Pada paper FairFedCS, keunggulan keadilan sebesar 19,6% diperoleh pada skenario dengan proporsi data berderau yang berbeda antarklien (Shi dkk., 2023). Pada skenario tersebut, perbedaan kualitas antarklien besar, sehingga reputasi memiliki informasi yang berguna untuk membedakan klien. Dalam penelitian ini, perbedaan kualitas antarklien hanya berasal dari partisi Dirichlet. Penjelasan ini masih berupa hipotesis dan dapat diuji dengan menambahkan skenario data berderau.

Sebaran A1 FairFedCS yang lebar pada CIFAR-10 α = 0,1 (46,85–65,68%) juga perlu dicatat. Salah satu kemungkinan penyebabnya adalah seleksi _top-m_ yang deterministik dan reputasi yang terakumulasi. Dengan kedua sifat ini, perbedaan kecil pada ronde awal dapat menentukan klien mana yang terus terpilih, sehingga hasil antar-_seed_ berbeda jauh. Dugaan ini belum diverifikasi dalam penelitian ini.

FairFedCS juga memiliki biaya komputasi server yang paling besar. Waktu nyata satu _run_ FairFedCS sekitar 5–10 kali lebih lama daripada Random dan Oort (Tabel 3.3), yang konsisten dengan perhitungan _Shapley Value_ pada setiap ronde. Biaya ini tidak tercakup dalam metrik waktu simulasi.

#### **3.5.4 Tidak Adanya _Trade-off_ antara Akurasi dan Keadilan Akurasi**

Literatur menyebutkan bahwa memprioritaskan klien tertentu dapat membuat model global bias terhadap data klien tersebut (Shi dkk., 2023). Literatur juga menempatkan keseimbangan kinerja dan keadilan sebagai masalah terbuka. Penelitian ini tidak menemukan _trade-off_ tersebut pada keadilan akurasi antarklien. Akurasi tinggi justru disertai ketimpangan rendah. Hal ini dapat dijelaskan karena ketimpangan akurasi antarklien pada kondisi _label skew_ terutama merupakan gejala model global yang buruk. Ketika model global gagal mengenali sebagian kelas, klien yang datanya didominasi kelas tersebut memiliki akurasi rendah, sehingga akurasi global turun dan ketimpangan naik secara bersamaan. Karena strategi seleksi tidak banyak mengubah kualitas model global, strategi juga tidak banyak mengubah ketimpangan tersebut.

_Trade-off_ yang nyata justru muncul pada dimensi partisipasi. Oort mengorbankan pemerataan partisipasi demi efisiensi waktu, sedangkan Random memberikan partisipasi paling merata tanpa keunggulan waktu. Dengan demikian, pertanyaan "akurasi atau keadilan" pada konteks penelitian ini lebih tepat dibaca sebagai pilihan antara efisiensi waktu dan pemerataan partisipasi.

Keunggulan Random pada keadilan akurasi di CIFAR-10 α = 1,0 juga perlu ditafsirkan bersama keterbatasan metrik B1. B1 diukur pada data latih lokal, sehingga mencerminkan kesesuaian model global terhadap data setiap klien. Salah satu kemungkinan penjelasannya adalah bahwa Random melibatkan data setiap klien secara lebih merata sepanjang pelatihan, sehingga kesesuaian model terhadap data klien juga lebih merata. Penjelasan ini belum diuji dalam penelitian ini.

#### **3.5.5 Implikasi Praktis**

Dalam batas simulasi penelitian ini, hasil di atas memberikan beberapa pertimbangan bagi pengembang sistem FL dengan data _label skew_.

1. Pilihan strategi seleksi klien tidak menentukan akurasi akhir secara signifikan. Upaya meningkatkan akurasi pada kondisi _label skew_ berat lebih tepat diarahkan pada cara pelatihan atau agregasi, bukan pada seleksi klien.
2. Bila waktu pelatihan menjadi prioritas dan kemampuan perangkat klien sangat beragam, Oort memberikan efisiensi waktu terbaik. Konsekuensinya, partisipasi klien menjadi paling timpang, terutama pada _label skew_ berat.
3. Bila pemerataan kesempatan berpartisipasi menjadi prioritas, Random memberikan hasil terbaik tanpa mengorbankan akurasi. FairFedCS berada di antara keduanya, tetapi menambah biaya komputasi di sisi server karena menghitung _Shapley Value_ pada setiap ronde.

### **3.6 Keterbatasan Penelitian**

Hasil dan pembahasan di atas perlu dibaca dengan memperhatikan keterbatasan berikut.

1. **Waktu adalah waktu simulasi.** Metrik waktu dihitung dari model heterogenitas perangkat log-normal yang merupakan asumsi simulasi, dan tidak mencakup biaya komputasi di sisi server. Keunggulan waktu Oort bergantung pada asumsi tersebut.
2. **Akurasi per klien diukur pada data latih lokal.** B1 dan B2 mencerminkan kesesuaian model global terhadap data klien, bukan kemampuan generalisasi, dan cenderung optimis. B1 juga diambil dari ronde terakhir, sehingga dilengkapi dengan B1_lastK.
3. **_Shapley Value_ FairFedCS menggunakan data uji yang sama dengan evaluasi A1.** Kebocoran informasi ini berpotensi menguntungkan FairFedCS pada A1. Namun, FairFedCS tidak unggul secara signifikan pada A1, sehingga kesimpulan mengenai akurasi tidak berubah.
4. **Implementasi Oort dan FairFedCS memiliki penyesuaian terhadap paper.** Penyesuaian tersebut diuraikan pada Subbab 2.4.2. Hasil berlaku untuk implementasi tersebut, termasuk tidak aktifnya batas partisipasi Oort dan inisialisasi reputasi FairFedCS $a_i = b_i = 1$.
5. **Skenario data berderau tidak diuji.** Skenario yang menjadi keunggulan FairFedCS pada paper aslinya tidak direproduksi.
6. **Partisi Dirichlet menimbulkan _quantity skew_ bersamaan dengan _label skew_.** Pengaruh α dalam penelitian ini adalah pengaruh gabungan keduanya (Subbab 3.1).
7. **Lima _seed_ per sel.** Daya uji untuk efek kecil, terutama interaksi, terbatas. Hasil yang tidak signifikan tidak berarti tidak ada perbedaan. Desain berpasangan per _seed_ juga tidak dimanfaatkan dalam ANOVA, sehingga uji cenderung konservatif.
8. **Banyak uji dilakukan.** Koreksi Holm hanya diterapkan pada perbandingan pasangan di dalam setiap sel, bukan lintas metrik dan sel. Hasil dengan _p_ di sekitar 0,05 dibaca sebagai indikasi, bukan temuan kokoh.
9. **Satu konfigurasi skala.** Penelitian ini hanya memakai N = 50 dan m = 5, sehingga belum diketahui apakah pola yang sama berlaku pada populasi atau fraksi partisipasi yang berbeda.

### **Daftar Pustaka**

Cho, Y. J., Wang, J., & Joshi, G. (2022). Towards understanding biased client selection in federated learning. Dalam _Proceedings of the 25th International Conference on Artificial Intelligence and Statistics (AISTATS)_, PMLR 151 (hlm. 10351–10375). <https://proceedings.mlr.press/v151/jee-cho22a.html>

Hsu, T. M. H., Qi, H., & Brown, M. (2019). Measuring the effects of non-identical data distribution for federated visual classification. _arXiv:1909.06335_. <https://arxiv.org/abs/1909.06335>

Kendall, M. G. (1938). A new measure of rank correlation. _Biometrika, 30_(1–2), 81–93. <https://doi.org/10.1093/biomet/30.1-2.81>

Lai, F., Zhu, X., Madhyastha, H. V., & Chowdhury, M. (2021). Oort: Efficient federated learning via guided participant selection. Dalam _Proceedings of the 15th USENIX Symposium on Operating Systems Design and Implementation (OSDI)_ (hlm. 19–35). <https://www.usenix.org/conference/osdi21/presentation/lai>

Li, Q., Diao, Y., Chen, Q., & He, B. (2022). Federated learning on non-IID data silos: An experimental study. Dalam _Proceedings of the 38th IEEE International Conference on Data Engineering (ICDE)_ (hlm. 965–978). <https://arxiv.org/abs/2102.02079>

Li, X., Huang, K., Yang, W., Wang, S., & Zhang, Z. (2020b). On the convergence of FedAvg on non-IID data. Dalam _International Conference on Learning Representations (ICLR)_. <https://arxiv.org/abs/1907.02189>

Shi, Y., Liu, Z., Shi, Z., & Yu, H. (2023). Fairness-aware client selection for federated learning. Dalam _2023 IEEE International Conference on Multimedia and Expo (ICME)_ (hlm. 324–329). <https://doi.org/10.1109/ICME55011.2023.00063>

Zhu, H., Xu, J., Liu, S., & Jin, Y. (2021). Federated learning on non-IID data: A survey. _Neurocomputing, 465_, 371–390. <https://doi.org/10.1016/j.neucom.2021.07.098>
