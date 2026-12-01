# Persiapan Sidang: Pertanyaan yang Mungkin Diajukan dan Jawabannya

Dokumen ini disusun dari `bab/Bab 1 - Reviced.md`, `bab/Bab 2 - Reviced.md`, dan `docs/ANALISIS_HASIL.md`. Semua angka hasil diambil dari `docs/ANALISIS_HASIL.md`, yang dihitung ulang dari 90 eksperimen pada 2026-10-21.

Setiap pertanyaan memuat:
- **Jawaban inti**, yaitu kalimat pertama yang diucapkan saat menjawab;
- **Penjelasan** bila penguji meminta rincian;
- **Rujukan** ke subbab terkait.

Bagian bertanda **⚠ Sesuaikan** belum memiliki alasan tertulis di naskah. Isi bagian itu dengan alasanmu yang sebenarnya, dan jangan mengarang.

---

## Daftar isi

- A. Latar belakang, kebaruan, dan kontribusi
- B. Landasan teori
- C. Desain eksperimen
- D. Implementasi Oort
- E. Implementasi FairFedCS
- F. Simulasi heterogenitas perangkat dan metrik waktu
- G. Metrik keadilan
- H. Analisis statistik
- I. Hasil dan interpretasi
- J. Keterbatasan, validitas, dan saran
- K. Pertanyaan jebakan dan cara menanggapinya
- L. Hal yang perlu dilengkapi sebelum sidang

---

## A. Latar belakang, kebaruan, dan kontribusi

### A1. Apa masalah yang ingin diselesaikan penelitian ini?

**Jawaban inti.** Penelitian ini membandingkan tiga pendekatan seleksi klien dalam satu kerangka eksperimen yang sama pada berbagai tingkat _label skew_. Selama ini ketiganya dievaluasi pada skenario yang berbeda-beda, sehingga belum dapat dibandingkan secara langsung.

**Penjelasan.**
- Oort dievaluasi pada dataset dengan partisi alami dan berfokus pada _time-to-accuracy_ (Lai dkk., 2021).
- FairFedCS dievaluasi pada skenario _noisy data_ dan tidak dibandingkan dengan Oort (Shi dkk., 2023).
- Studi yang mengontrol _label skew_ melalui Dirichlet berfokus pada algoritma pelatihan dan agregasi, bukan seleksi klien (Hsu dkk., 2019; Li dkk., 2022).

Akibatnya, belum diketahui bagaimana ketiga pendekatan berperilaku bila diuji dengan data, model, dan profil perangkat yang sama. Belum diketahui pula apakah perilaku itu berubah menurut tingkat _label skew_.

**Rujukan:** Bab 1 §1.1, paragraf 6–7.

### A2. Apa kebaruan (_novelty_) penelitian ini? Bukankah Oort dan FairFedCS sudah ada?

**Jawaban inti.** Kebaruannya bukan pada algoritma baru, melainkan pada perbandingan terkontrol. Ketiga strategi diuji dengan partisi data, inisialisasi model, dan profil perangkat yang identik. Tingkat _label skew_ divariasikan, dan akurasi, waktu, serta dua jenis keadilan diukur sekaligus dengan replikasi dan uji statistik.

**Penjelasan.** Kontribusi ini bersifat empiris. Penelitian ini juga menunjukkan dua hal yang tidak terlihat bila setiap metode hanya dievaluasi di skenario aslinya:
1. Di kondisi _label skew_, strategi seleksi tidak membedakan akurasi akhir secara signifikan. Strategi seleksi hanya membedakan waktu dan pemerataan partisipasi.
2. Akurasi dan keadilan akurasi antarklien tidak saling dikorbankan.

Penggunaan kata "sejauh penelusuran penulis" di Bab 1 disengaja agar klaim kesenjangan tidak berlebihan.

### A3. Mengapa memilih Oort dan FairFedCS sebagai wakil kategori?

**Jawaban inti.** Keduanya mewakili kategorinya secara jelas dan memiliki rumus seleksi yang lengkap di paper aslinya, sehingga dapat diimplementasikan.

**Penjelasan.**
- **Oort (OSDI 2021).** Oort menggabungkan utilitas statistik (_loss_) dan utilitas sistem (kecepatan perangkat), sehingga mewakili _performance-based selection_ yang juga memperhitungkan heterogenitas perangkat. Metrik utamanya, _time-to-accuracy_, juga relevan dengan pertanyaan efisiensi.
- **FairFedCS (ICME 2023).** FairFedCS secara eksplisit memasukkan keadilan ke dalam aturan seleksi melalui antrean Lyapunov, sambil tetap mempertimbangkan reputasi klien. Penulisnya juga menyatakan bahwa keseimbangan kinerja–keadilan dalam seleksi klien masih merupakan masalah terbuka. Pernyataan itu menjadi motivasi penelitian ini.
- **Random.** Random adalah mekanisme bawaan FedAvg (McMahan dkk., 2017), sehingga menjadi pembanding dasar alami.

**Rujukan:** Bab 1 §1.1 paragraf 5, §1.2.3.

### A4. Mengapa tidak memakai Power-of-Choice atau RBCS-F?

**Jawaban inti.** Setiap kategori cukup diwakili satu metode agar rancangan faktorial tetap terkelola, yaitu 90 eksperimen. Oort dan FairFedCS dipilih karena masing-masing menggabungkan dua pertimbangan dalam satu aturan seleksi.

**Penjelasan.**
- Power-of-Choice hanya memakai _loss_ lokal dan tidak memperhitungkan kecepatan perangkat. Karena itu, metode ini tidak dapat diuji pada dimensi efisiensi waktu yang menjadi kekuatan _performance-based selection_.
- RBCS-F menjamin tingkat keterpilihan jangka panjang. FairFedCS lebih baru, dibandingkan langsung dengan RBCS-F pada paper aslinya, dan menambahkan pertimbangan reputasi.
- Menambah strategi akan menambah 30 eksperimen per strategi. Penambahan ini dapat diposisikan sebagai saran penelitian lanjutan.

### A5. Apa manfaat praktisnya bagi pengembang sistem FL?

**Jawaban inti.** Hasilnya memberi gambaran konsekuensi setiap strategi, dalam batas simulasi ini:
- bila waktu pelatihan penting dan perangkat beragam, Oort paling efisien, tetapi partisipasinya paling timpang;
- bila pemerataan kesempatan berpartisipasi penting, Random paling merata;
- pilihan strategi tidak mengubah akurasi akhir secara signifikan.

**Penjelasan.** Hasil ini diperoleh dari simulasi, sehingga penerapannya pada sistem nyata harus mempertimbangkan batasan di Bab 1 §1.6. Batasan itu mencakup waktu yang disimulasikan, satu konfigurasi skala, dan tidak adanya _noisy data_.

---

## B. Landasan teori

### B1. Apa itu _label skew_ dan apa bedanya dengan bentuk Non-IID lain?

**Jawaban inti.** _Label skew_ adalah kondisi ketika proporsi kelas $P_k(y)$ pada setiap klien berbeda dari proporsi kelas global, walaupun hubungan fitur–label pada setiap kelas dapat sama.

**Penjelasan.** Bentuk Non-IID lainnya adalah _feature distribution skew_ (fitur berbeda untuk label yang sama) dan _quantity skew_ (jumlah data berbeda) (Kairouz dkk., 2021; Zhu dkk., 2021). Penelitian ini berfokus pada _label skew_ karena bentuk inilah yang dilaporkan paling menantang bagi FedAvg (Li dkk., 2022).

**Rujukan:** Bab 1 §1.2.2.

### B2. Bagaimana cara kerja partisi Dirichlet dan apa arti α?

**Jawaban inti.** Untuk setiap kelas, proporsi data kelas tersebut yang diterima ke-50 klien diambil dari distribusi Dirichlet simetris dengan parameter α. α kecil menghasilkan proporsi yang sangat timpang, sedangkan α besar menghasilkan distribusi yang mendekati IID.

**Penjelasan.** Bukti dari partisi penelitian ini (Bab 3, Tabel 3.1):

| Ukuran | α = 0,1 | α = 1,0 |
|---|---|---|
| Proporsi kelas dominan per klien (MNIST) | 64,9% | 29,2% |
| Kelas yang tidak dimiliki per klien | 3,57–3,80 | 0,04–0,07 |

Semua ukuran berubah monoton terhadap α, sehingga tiga tingkat skew terbentuk sesuai rancangan.

**Rujukan:** Bab 1 §1.2.2, Bab 2 §2.4.1, Persamaan 2.1.

### B3. Mengapa _label skew_ menurunkan akurasi FedAvg?

**Jawaban inti.** Model lokal setiap klien cenderung menyesuaikan diri dengan kelas yang dominan di datanya. Akibatnya, arah pembaruan antarklien berbeda, dan rata-ratanya menyimpang dari arah optimal untuk distribusi global. Penyimpangan ini membuat konvergensi lebih lambat dan akurasi lebih rendah (Zhu dkk., 2021; Hsu dkk., 2019; Li dkk., 2020b).

### B4. Jelaskan rumus utilitas Oort.

**Jawaban inti.** Utilitas Oort adalah hasil kali utilitas statistik dan utilitas sistem (Persamaan 1.3).
- **Utilitas statistik** $|B_i|\sqrt{\frac{1}{|B_i|}\sum \mathrm{Loss}^2}$: klien dengan _loss_ besar dan data banyak dianggap masih banyak memberi informasi.
- **Utilitas sistem** $(T/t_i)^{\mathbb{1}(T<t_i)\cdot\alpha}$: klien yang lebih lambat dari durasi target $T$ diberi penalti.

**Penjelasan.** Seleksi Oort dimodelkan sebagai _multi-armed bandit_. Sebagian slot dipakai untuk eksploitasi, yaitu klien yang sudah dikenal dan berutilitas tinggi. Sisanya dipakai untuk eksplorasi, yaitu klien yang belum dicoba, dengan prioritas pada perangkat cepat. Fraksi eksplorasi ε turun dari 0,9 dengan laju 0,98 per ronde hingga batas bawah 0,2. Mekanisme _pacer_ menaikkan $T$ bila total utilitas statistik menurun.

Catat bahwa notasi $T$ dan $\alpha$ di rumus Oort berbeda dengan jumlah ronde $T$ dan parameter Dirichlet $\alpha$. Hal ini sudah dinyatakan di Bab 1.

### B5. Jelaskan cara kerja FairFedCS.

**Jawaban inti.** Pada setiap ronde, FairFedCS memilih $m$ klien dengan _Client Suitability Index_ tertinggi, yaitu $\Psi_i = \sigma r_i + Q_i$ (Persamaan 1.7). Rumus ini menjumlahkan reputasi $r_i$ dan antrean ketidakadilan $Q_i$.

**Penjelasan.**
- Reputasi dihitung dengan _Beta Reputation System_, $r_i = (a_i+1)/(a_i+b_i+2)$. Nilai $a_i$ bertambah satu bila _Shapley Value_ klien pada ronde tersebut ≥ 0, dan $b_i$ bertambah satu bila sebaliknya.
- Antrean $Q_i$ bertambah sebesar $\varepsilon\, r_i$ setiap kali klien tidak terpilih, dan berkurang 1 setiap kali klien terpilih.
- Klien yang lama tidak terpilih lambat laun akan terpilih. Klien bereputasi tinggi lebih cepat "antre".
- σ = 0,6 mengatur bobot kinerja terhadap keadilan, mengikuti paper.

### B6. Apa bedanya keadilan kinerja dan keadilan seleksi?

**Jawaban inti.**
- **Keadilan kinerja** (B1, B2) menanyakan apakah akurasi model global merata di semua klien.
- **Keadilan seleksi** (B3, B4) menanyakan apakah kesempatan berpartisipasi terbagi merata.

Keduanya tidak selalu sejalan, sehingga diukur terpisah.

**Penjelasan.** Hasil penelitian ini menguatkan pemisahan tersebut. Strategi sangat memengaruhi B3 (η²p 0,74–0,91), tetapi tidak memengaruhi B1 secara kokoh. Artinya, membagi kesempatan secara merata tidak otomatis membuat akurasi merata.

**Rujukan:** Bab 1 §1.2.4.

### B7. Apa itu Pareto frontier dan mengapa dipakai?

**Jawaban inti.** Pareto frontier adalah himpunan strategi yang tidak didominasi strategi lain, yaitu tidak ada strategi lain yang sama baik atau lebih baik di semua tujuan dan lebih baik di setidaknya satu tujuan. Pareto frontier dipakai untuk melihat _trade-off_ antara A1 (dimaksimalkan) dan B1 (diminimalkan).

**Penjelasan.** Pareto frontier hanya analisis pendukung, karena dihitung dari rata-rata dan tidak memiliki uji signifikansi. Dominasi dengan selisih lebih kecil dari simpangan baku antar-seed tidak ditafsirkan secara kuat.

---

## C. Desain eksperimen

### C1. Jelaskan desain eksperimennya.

**Jawaban inti.** Desainnya faktorial lengkap 3 × 3 × 2: tiga strategi, tiga α, dan dua dataset. Setiap kombinasi diulang dengan lima _seed_ (42, 123, 456, 789, 1024), sehingga ada 90 eksperimen. Unit observasinya adalah satu eksperimen.

**Penjelasan.** Pada setiap kombinasi dataset, α, dan seed, ketiga strategi memakai partisi data, inisialisasi model, dan profil perangkat yang identik. Dengan begitu, perbedaan hasil dapat diatribusikan pada cara seleksi klien.

**Rujukan:** Bab 2 §2.3.2.

### C2. Mengapa N = 50 klien dan m = 5 per ronde?

**Jawaban inti.** Fraksi 10% mengikuti kondisi yang menjadi dasar rancangan kedua algoritma, yaitu hanya sebagian kecil klien yang dilibatkan setiap ronde. FairFedCS sendiri memakai 4 dari 40 klien, juga 10% (Shi dkk., 2023, §4.1).

**Penjelasan.** Dengan 100 ronde, setiap klien rata-rata terpilih $T m/N = 10$ kali. Angka ini cukup agar perbedaan pola partisipasi antarstrategi terlihat. Konsekuensinya, populasi 50 jauh lebih kecil daripada populasi Oort (14.477 hingga 1.660.820 klien), sehingga beberapa aturan Oort perlu disesuaikan (lihat bagian D).

### C3. Mengapa α = 0,1; 0,5; 1,0?

**Jawaban inti.** Ketiga nilai mewakili skew berat, sedang, dan ringan. Rentang ini lazim dipakai pada _benchmark_ Non-IID berbasis Dirichlet (Hsu dkk., 2019; Li dkk., 2022).

**Penjelasan.** Tabel 3.1 di Bab 3 menunjukkan bahwa ketiga nilai menghasilkan kondisi yang benar-benar berbeda. Pada α = 0,1, klien rata-rata tidak memiliki sekitar 3,6 kelas. Pada α = 1,0, hampir semua klien memiliki seluruh kelas.

### C4. Mengapa MNIST dan CIFAR-10?

**Jawaban inti.** Kedua dataset memiliki tingkat kompleksitas yang berbeda: MNIST berupa digit _grayscale_ yang mudah, sedangkan CIFAR-10 berupa objek RGB yang lebih sulit. Dengan dua dataset, RM3 dapat menguji apakah pola yang ditemukan bergantung pada dataset.

**Penjelasan.** Konsekuensinya, MNIST mengalami efek plafon. Akurasinya 98–99% untuk semua strategi, sehingga ruang untuk membedakan strategi sempit. Hal ini dibahas saat menafsirkan RM3.

### C5. Mengapa hanya lima seed? Apakah cukup?

**Jawaban inti.** Lima seed adalah kompromi antara anggaran komputasi (90 eksperimen) dan kebutuhan replikasi. Konsekuensinya, daya uji untuk efek kecil terbatas, dan hal ini dinyatakan terbuka di naskah.

**Penjelasan.** Ada tiga cara keterbatasan ini diperhitungkan:
1. Hasil yang tidak signifikan ditafsirkan sebagai "tidak ada bukti perbedaan", bukan "tidak ada perbedaan".
2. Interval kepercayaan 95% dilaporkan.
3. Dengan n = 5 per kelompok, nilai _p_ Mann–Whitney terkecil yang mungkin adalah 0,0079. Hal ini disebutkan di Bab 2 §2.4.4.

Untuk efek besar, seperti α pada akurasi (η²p 0,91) dan strategi pada B3 (η²p 0,91), lima seed sudah cukup untuk mendeteksinya.

### C6. Mengapa hanya 100 ronde?

**⚠ Sesuaikan.** Naskah belum memuat alasan eksplisit. Usulan kerangka jawaban:
- 100 ronde berlaku sama untuk semua strategi, sehingga perbandingan tetap adil;
- batas ini dipilih karena anggaran komputasi 90 eksperimen;
- dinamika sepanjang ronde ditangkap oleh A_auc dan kurva akurasi.

Jangan mengklaim semua konfigurasi sudah konvergen kecuali kurva akurasinya memang datar di akhir. CIFAR-10 α = 0,1 tidak mencapai target 70% dengan strategi mana pun.

### C7. Mengapa hiperparameter (lr 0,01, momentum 0,9, batch 32, E = 3) dipilih seperti itu? Apakah sudah dituning?

**Jawaban inti.** Hiperparameter tidak dituning per strategi. Nilainya ditetapkan sama untuk ketiga strategi sebagai variabel kontrol, karena fokus penelitian adalah perbandingan seleksi klien, bukan optimasi akurasi.

**Penjelasan.** Tuning per strategi justru dapat menimbulkan bias, karena strategi yang dituning lebih baik akan tampak lebih unggul.

**⚠ Sesuaikan.** Di Tabel 2.4, E = 3 dirujuk ke McMahan dkk. (2017), sedangkan baris lr, momentum, dan batch bertanda "—".
- Bila ditanya, katakan bahwa E adalah konsep _local epoch_ dari FedAvg, sedangkan nilai 3 adalah pilihan penelitian ini.
- Sebaiknya periksa ulang apakah nilai E = 3 benar-benar dipakai di paper McMahan. Sejauh yang saya ingat, eksperimen di paper itu memakai E ∈ {1, 5, 20}.

### C8. Mengapa CNN sederhana, bukan ResNet?

**Jawaban inti.** Arsitektur dipilih agar sesuai dengan dataset, bukan untuk mengoptimalkan akurasi. Yang dibandingkan adalah strategi seleksi dengan model yang sama. CNN dua lapis konvolusi juga membuat 90 eksperimen beserta 32 evaluasi Shapley per ronde FairFedCS tetap layak dijalankan.

**Rujukan:** Bab 2 Tabel 2.3.

### C9. Mengapa memakai Flower?

**Jawaban inti.** Pada Flower, aturan seleksi dan agregasi didefinisikan dalam _strategy_ di sisi server. Ketiga strategi dapat diimplementasikan dengan memperluas FedAvg bawaannya, sehingga prosedur pelatihan identik dan perbedaannya hanya pada langkah seleksi. Mode simulasinya juga menjalankan banyak klien virtual pada satu mesin.

**Rujukan:** Bab 1 §1.2.6.

### C10. Mengapa pelatihan di CPU padahal ada GPU?

**⚠ Sesuaikan** dengan alasan sebenarnya. Yang pasti dan tertulis di naskah: metrik waktu dihitung dari model simulasi (Persamaan 2.2–2.3), sehingga perangkat keras tidak memengaruhi nilai metrik waktu.

---

## D. Implementasi Oort

### D1. Apakah implementasi Oort sama persis dengan paper?

**Jawaban inti.** Tidak. Ada enam penyesuaian, dan semuanya dinyatakan di Bab 2 §2.4.2 beserta alasannya. Sebagian besar penyesuaian diperlukan karena paper Oort dirancang untuk ribuan hingga jutaan klien, sedangkan penelitian ini memakai 50 klien. Aturan yang diterapkan apa adanya pada populasi sekecil ini akan berperilaku berbeda dari maksud paper.

**Penjelasan.** Ringkasan keenam penyesuaian:

| # | Penyesuaian | Alasan singkat |
|---|---|---|
| 1 | Utilitas statistik dirata-ratakan atas paling banyak 10 laporan _loss_ terakhir | Meredam fluktuasi |
| 2 | $T$ dimulai dari persentil ke-30 dan naik 5 poin persentil per langkah _pacer_ | Aturan paper ($W \times K$ = 25 klien) menaikkan $T$ sejauh separuh populasi per langkah, sehingga penalti cepat hilang |
| 3 | Jendela _pacer_ 5 ronde, bukan 20 ronde | Dengan 20 ronde hanya ada 3 evaluasi _pacer_ dalam 100 ronde; dengan 5 ronde ada 18 evaluasi |
| 4 | Batas partisipasi 10× tidak diaktifkan | Rata-rata partisipasi tepat 10, sehingga batas itu akan memaksa partisipasi merata dan menghapus perilaku khas Oort |
| 5 | Kandidat eksploitasi sebanyak ⌈k/0,95⌉ = k+1 klien | Ambang rasio 95% dapat memasukkan hampir semua klien bila utilitas berdekatan, sehingga eksploitasi menjadi acak |
| 6 | Slot eksplorasi setelah semua klien pernah dicoba diisi secara acak berbobot kecepatan | Paper tidak mengatur kondisi ini; hanya alternatif ini yang mempertahankan jadwal ε dan aturan eksplorasi Oort |

### D2. Apakah penyesuaian itu membuat hasil Oort tidak valid?

**Jawaban inti.** Tidak. Penyesuaian itu mempertahankan mekanisme inti Oort, yaitu utilitas statistik × sistem, eksplorasi–eksploitasi, dan _pacer_, pada skala yang berbeda. Namun hasilnya berlaku untuk implementasi ini, dan hal itu dinyatakan di Bab 1 §1.6 butir 4.

**Penjelasan.** Arah bias dari penyesuaian itu sudah dinyatakan: seleksi Oort di penelitian ini lebih terkonsentrasi pada klien berutilitas tinggi dan klien berperangkat cepat dibandingkan paper. Ini berarti ketimpangan partisipasi Oort (B3) mungkin lebih besar daripada versi aslinya, dan hal ini diperhitungkan saat menafsirkan hasil.

### D3. Mengapa batas partisipasi tidak diaktifkan? Bukankah itu membuat Oort tampak paling tidak adil?

**Jawaban inti.** Ada 500 slot seleksi untuk 50 klien, jadi rata-rata partisipasi tepat 10 kali. Batas 10× akan memaksa partisipasi Oort mendekati merata pada akhir pelatihan. Perbedaan perilaku Oort dibanding strategi lain, yang justru menjadi objek perbandingan, akan hilang.

**Penjelasan.** Pada populasi di paper, batas tersebut jarang tercapai karena jumlah klien jauh melebihi jumlah slot. Jadi, mengaktifkannya di sini akan mengubah sifat Oort, bukan mereproduksinya. Dampaknya diakui: satu klien Oort terpilih 34 kali, sedangkan rata-ratanya 10 (MNIST α = 0,1, seed 42). Menjalankan ulang dengan batas aktif disebut sebagai saran lanjutan.

### D4. Apa maksud 149 dari 500 slot?

**Jawaban inti.** Karena populasinya hanya 50, semua klien sudah pernah terpilih pada ronde ke-13, padahal fraksi eksplorasi ε masih sekitar 0,71. Slot eksplorasi yang tersisa sejak ronde itu, total 149 dari 500 slot, diisi dengan aturan eksplorasi Oort sendiri, yaitu acak berbobot kecepatan perangkat.

**Penjelasan.** Jumlah ini sama di semua eksperimen karena hanya ditentukan oleh jadwal ε dan jumlah klien. Perhitungannya: 0,9 × 0,98¹² ≈ 0,71, dan ε mencapai batas bawah 0,2 pada ronde ke-76.

---

## E. Implementasi FairFedCS

### E1. Mengapa Shapley Value dihitung eksak, bukan dengan GTG-Shapley seperti di paper?

**Jawaban inti.** Dengan m = 5 klien terpilih, jumlah subsetnya hanya 2⁵ = 32. Perhitungan eksak masih murah dan menghilangkan galat aproksimasi. GTG-Shapley dibutuhkan paper karena perhitungan eksak tumbuh eksponensial terhadap jumlah klien, dan masalah itu tidak muncul pada m = 5.

**Penjelasan.**
- Model setiap subset diperoleh dengan rata-rata berbobot FedAvg dari anggota subset.
- Subset kosong memakai model global sebelum ronde tersebut.
- Normalisasinya memakai bentuk baku 1/m, yang memenuhi aksioma efisiensi.
- Fungsi nilainya adalah akurasi pada data uji terpusat.

### E2. Mengapa inisialisasi reputasi a = b = 1, padahal paper memakai a = b = 0?

**Jawaban inti.** Kedua inisialisasi menghasilkan reputasi awal yang sama, 0,5. Bedanya, a = b = 1 membuat reputasi berubah lebih lambat. Contohnya, satu kontribusi positif pertama menaikkan reputasi menjadi 3/5 = 0,6, sedangkan pada a = b = 0 reputasi naik menjadi 2/3 ≈ 0,67.

**Penjelasan.** Ini adalah keputusan implementasi yang dinyatakan terbuka di Bab 1 §1.6 dan Bab 2 §2.4.2. Dampaknya terhadap hasil tidak diuji. Menjalankan ulang dengan a = b = 0 disebut sebagai saran lanjutan.

**⚠ Sesuaikan.** Bila kamu punya alasan awal yang lebih spesifik, misalnya agar reputasi tidak langsung berayun ekstrem setelah satu ronde, sampaikan alasan itu. Jangan mengklaim pilihan ini mengikuti paper.

### E3. Mengapa skenario _noisy data_ dari paper FairFedCS tidak direproduksi?

**Jawaban inti.** Faktor yang diteliti adalah _label skew_. Bila _noisy data_ ditambahkan, efek kedua sumber heterogenitas akan tercampur. Akibatnya, perbedaan kualitas klien dalam penelitian ini hanya berasal dari partisi Dirichlet.

**Penjelasan.** Hal ini juga menjelaskan mengapa FairFedCS tidak unggul. Tanpa _noisy data_, perbedaan kualitas antarklien relatif kecil, sehingga mekanisme reputasinya kurang berperan. Penjelasan ini masih berstatus **hipotesis** yang dapat diuji di penelitian lanjutan, bukan temuan.

### E4. Bukankah Shapley Value yang memakai data uji berarti data uji bocor?

**Jawaban inti.** Ya, dan hal ini diakui di Bab 1 §1.6 butir 5. Keputusan seleksi FairFedCS memanfaatkan informasi dari data uji yang juga dipakai untuk mengevaluasi A1.

**Penjelasan.** Kebocoran ini akan menguntungkan FairFedCS pada A1. Namun FairFedCS tetap tidak unggul secara signifikan pada A1 (MNIST p = 0,419; CIFAR-10 p = 0,820), sehingga kebocoran ini tidak mengubah kesimpulan.

Perbaikan yang lebih bersih adalah memakai himpunan validasi terpisah untuk Shapley Value. Penelitian ini tidak memisahkan data validasi karena seluruh data latih dipartisi ke klien.

---

## F. Simulasi heterogenitas perangkat dan metrik waktu

### F1. Mengapa waktu disimulasikan, bukan diukur?

**Jawaban inti.** Seluruh klien berjalan di satu mesin, sehingga waktu nyata tidak mencerminkan perbedaan perangkat antarklien. Pendekatan emulasi waktu eksekusi seperti ini juga dipakai dalam evaluasi Oort (Lai dkk., 2021, §7.1).

**Penjelasan.** Durasi ronde klien dihitung sebagai $t_i = |D_i|E/s_i + 2M/b_i$, yaitu waktu komputasi ditambah waktu unduh dan unggah model. Durasi ronde global adalah durasi klien terpilih yang paling lambat, karena FedAvg bersifat sinkron.

### F2. Dari mana parameter LogNormal(ln 200, 1) dan LogNormal(ln 5, 1)?

**Jawaban inti.** Parameter itu adalah asumsi simulasi penelitian ini, dan dinyatakan demikian di Tabel 2.4. Yang mengacu pada literatur hanya bentuk sebarannya, yaitu kecepatan antarperangkat berbeda sekitar satu orde besaran, sesuai Lai dkk. (2021, Gambar 2).

**Penjelasan.**
- Distribusi log-normal dipilih karena nilainya selalu positif dan miring ke kanan. Sebagian besar perangkat berada di sekitar median, dan sedikit perangkat sangat lambat atau sangat cepat.
- Nilai median 200 sampel/detik dan 5 MB/detik menentukan skala absolut waktu, tetapi tidak menentukan perbandingan antarstrategi, karena ketiga strategi memakai profil yang sama.
- Profil perangkat dibangkitkan dari aliran bilangan acak yang terpisah dari partisi, sehingga kecepatan tidak berkorelasi dengan distribusi label.

### F3. Mengapa tidak memakai FedScale atau _trace_ perangkat nyata?

**Jawaban inti.** Penelitian ini tidak memakai FedScale. Platformnya Flower, dan model perangkatnya log-normal sederhana untuk 50 klien. Dataset FedScale juga berpartisi alami, sehingga α, faktor utama penelitian ini, tidak dapat dikontrol.

**Penjelasan.** Metodologi _time-to-accuracy_ dan emulasi waktu eksekusi berasal dari paper Oort (Lai dkk., 2021, §7.1), bukan dari FedScale.

### F4. Apakah hasil Oort tercepat masih berlaku di dunia nyata?

**Jawaban inti.** Hasil itu bersyarat pada asumsi heterogenitas perangkat. Bila semua perangkat sama cepat, utilitas sistem Oort tidak memberi keuntungan waktu.

**Penjelasan.** Waktu simulasi juga tidak mencakup biaya komputasi di sisi server. Dalam waktu nyata, FairFedCS akan paling berat karena menghitung 32 evaluasi Shapley per ronde.

### F5. Bagaimana dasar penetapan target akurasi 85% (MNIST) dan 70% (CIFAR-10)?

**⚠ Sesuaikan. Bagian ini wajib kamu isi, karena naskah masih bertanda [ISI].** Fakta dari hasil yang perlu kamu ketahui:
- Akurasi akhir MNIST 98–99% di semua kondisi, sehingga target 85% tercapai oleh semua strategi di semua α.
- Akurasi akhir CIFAR-10 sekitar 70% pada α = 0,5 dan sekitar 72–73% pada α = 1,0. Pada α = 0,1, tidak ada strategi yang mencapai 70%.

Kemungkinan penguji akan bertanya: "Mengapa target MNIST jauh di bawah akurasi akhirnya?" Siapkan alasan yang jujur. Bila target ditetapkan sebelum eksperimen, katakan demikian. Bila mengacu pada sumber tertentu, sebutkan sumbernya.

### F6. Mengapa Oort butuh lebih banyak ronde tetapi tercepat secara waktu?

**Jawaban inti.** Utilitas sistem Oort memberi penalti kepada klien lambat, sehingga setiap ronde Oort jauh lebih singkat. Konsekuensinya, Oort kadang melewatkan klien lambat yang datanya informatif, sehingga butuh lebih banyak ronde.

**Penjelasan.** Angka di CIFAR-10 α = 0,5:

| Metrik | Oort | Random | FairFedCS |
|---|---|---|---|
| A2 (ronde ke target) | 74,6 | 65,8 | 60,0 |
| T (detik simulasi ke target) | 2.507 | 3.983 | 3.713 |

Karena itulah A2 dilaporkan berdampingan dengan T, untuk menunjukkan apakah perbedaan waktu berasal dari jumlah ronde atau dari durasi tiap ronde.

---

## G. Metrik keadilan

### G1. Mengapa akurasi per klien diukur pada data latih lokal? Bukankah itu bias?

**Jawaban inti.** Tidak tersedia data uji lokal terpisah per klien, karena seluruh data latih dipartisi ke klien. Karena itu, B1 mengukur kesesuaian model global terhadap data milik setiap klien, bukan kemampuan generalisasi. Hal ini dinyatakan di Bab 1 §1.6 butir 5 dan Bab 2 §2.4.3.

**Penjelasan.**
- Nilainya cenderung optimis, karena klien terpilih pernah melatih model pada data itu.
- Yang dibandingkan adalah sebaran antarklien di antara strategi, dan bias itu berlaku untuk ketiga strategi.
- Alternatifnya adalah membagi data setiap klien menjadi latih dan uji lokal. Alternatif ini disebut sebagai saran perbaikan.

### G2. Mengapa memakai simpangan baku (B1), bukan varians seperti Li dkk. (2020a)?

**Jawaban inti.** Simpangan baku adalah akar varians, sehingga urutannya sama. Kelebihannya, simpangan baku memiliki satuan yang sama dengan akurasi dan lebih mudah ditafsirkan. Li dkk. (2020a) menyebut varians atau simpangan baku sebagai ukuran keseragaman.

### G3. Mengapa ada B1 dan B2 (Gini) sekaligus?

**Jawaban inti.** B1 adalah metrik utama. B2 hanya pelengkap untuk memeriksa apakah kesimpulan berubah bila ketimpangan diukur relatif terhadap rata-rata.

**Penjelasan.** Hasilnya sama: B2 memberi kesimpulan yang sama dengan B1 (efek strategi MNIST p = 0,530; CIFAR-10 p = 0,437).

### G4. Untuk apa B1_lastK?

**Jawaban inti.** B1 diambil dari satu ronde, yaitu ronde terakhir, sehingga dapat berfluktuasi. B1_lastK merata-ratakan lima ronde terakhir untuk memeriksa apakah efek strategi pada B1 bertahan bila fluktuasi diredam.

**Penjelasan.** Hasilnya penting:
- Interaksi strategi × α pada B1 CIFAR-10 (p = 0,001) tidak bertahan pada B1_lastK (p = 0,125).
- Keunggulan Oort pada CIFAR-10 α = 0,1 juga hilang.
- Yang bertahan hanya satu temuan: Random paling merata pada CIFAR-10 α = 1,0.

### G5. Mengapa keadilan partisipasi diukur dengan simpangan baku (B3), bukan Jain's Fairness Index?

**Jawaban inti.** Rata-rata partisipasi $\bar{y}$ selalu 10, sehingga JFI tanpa bobot hanya transformasi B3, yaitu $1/(1+(\mathrm{B3}/\bar{y})^2)$. Melaporkan keduanya tidak menambah informasi.

**Penjelasan.** B3 juga memiliki acuan teoretis. Seleksi acak seragam menghasilkan $y_i \sim \mathrm{Binomial}(100; 0,1)$ dengan simpangan baku 3,0. B3 Random terukur 3,16–3,19, dekat dengan nilai teoretis tersebut, sehingga implementasi Random tervalidasi.

### G6. Apa itu B4 dan mengapa z_i dipetakan ke [0,5; 1]?

**Jawaban inti.** B4 adalah Jain's Fairness Index berbobot kualitas dari paper FairFedCS. Metrik ini mengukur apakah partisipasi sebanding dengan kualitas klien. $z_i$ dipetakan ke [0,5; 1] karena $z_i$ menjadi penyebut. Bila rentangnya memuat nol, B4 tidak terdefinisi untuk klien berkualitas terendah.

**Penjelasan.** Paper menulis normalisasi "_from [0.5, 1] to [0, 1]_" tanpa menyatakan arahnya dengan tegas. Karena tidak ada _noisy data_, kualitas klien di penelitian ini direpresentasikan oleh jumlah kelas yang dimilikinya.

B4 dipakai untuk memastikan bahwa FairFedCS tidak dirugikan oleh definisi keadilan kita. Ternyata urutannya tetap Random > FairFedCS > Oort.

---

## H. Analisis statistik

### H1. Mengapa ANOVA dua arah per dataset, bukan langsung tiga arah?

**Jawaban inti.** RM1 dan RM2 menanyakan pengaruh strategi dan α di setiap dataset. Skala akurasi kedua dataset sangat berbeda (MNIST 98–99%, CIFAR-10 52–73%), sehingga menggabungkannya tanpa standardisasi akan didominasi perbedaan skala. ANOVA tiga arah dipakai khusus untuk RM3 pada data yang sudah distandarkan dengan _z-score_.

**Penjelasan.** Derajat bebasnya:
- per dataset: 45 eksperimen dan 9 sel, sehingga F(2, 36) dan F(4, 36);
- tiga arah: 90 eksperimen dan 18 sel, sehingga F(2, 72) dan F(4, 72).

Derajat bebas yang sesuai rancangan menunjukkan tidak ada data hilang.

### H2. Asumsi normalitas ANOVA dilanggar. Mengapa tetap memakai ANOVA?

**Jawaban inti.** Sejak awal rancangan analisis menetapkan bahwa bila asumsi dilanggar, kesimpulan ANOVA dikonfirmasi dengan Kruskal–Wallis dan Mann–Whitney dengan koreksi Holm. Hasilnya, kesimpulan utamanya sama: A1 tidak signifikan di semua sel, dan B3 signifikan di semua sel.

**Penjelasan.**
- Normalitas residual dilanggar untuk A1, A_auc, dan B1 (Shapiro p < 0,05), tetapi terpenuhi untuk B3.
- Desainnya seimbang, yaitu tepat 5 per sel, sehingga ANOVA relatif tahan terhadap pelanggaran normalitas.
- ANOVA tetap dipakai karena memberi uji interaksi dan besar efek (η²p) yang tidak tersedia pada Kruskal–Wallis.

### H3. Apa arti η²p dan batas 0,01 / 0,06 / 0,14?

**Jawaban inti.** _Partial eta squared_ adalah proporsi variasi yang dijelaskan suatu faktor setelah faktor lain dikeluarkan. Batas 0,01, 0,06, dan 0,14 berturut-turut menandai efek kecil, sedang, dan besar (Cohen, 1988).

**Penjelasan.** Contoh: α menjelaskan sekitar 91% variasi A1 CIFAR-10 (η²p = 0,913), sedangkan strategi hanya 1% (η²p = 0,011).

### H4. Mengapa koreksi Holm, dan mengapa tidak dikoreksi lintas metrik?

**Jawaban inti.** Holm mengoreksi tiga perbandingan pasangan strategi di setiap sel. Holm lebih kuat daripada Bonferroni, tetapi tetap mengendalikan _family-wise error rate_.

**Penjelasan.** Koreksi tidak diterapkan lintas metrik dan sel, dan ini diakui sebagai keterbatasan. Karena itu, hasil dengan p di sekitar 0,05, misalnya B1 CIFAR-10 α = 0,1 dengan p_Holm = 0,048, dibaca sebagai indikasi, bukan temuan kokoh. Temuan utama penelitian ini memiliki p jauh di bawah 0,05 atau jauh di atasnya, sehingga tidak bergantung pada pilihan koreksi.

### H5. Mengapa memakai z-score untuk RM3?

**Jawaban inti.** Yang dibandingkan pada RM3 adalah pola, bukan nilai absolut. Tanpa standardisasi, interaksi dengan dataset akan muncul hanya karena skala akurasi MNIST dan CIFAR-10 berbeda. Setelah _z-score_ per dataset, interaksi strategi × dataset mencerminkan perbedaan pola.

**Penjelasan.** Efek utama dataset menjadi nol dan tidak ditafsirkan. Sebagai pemeriksaan ketahanan, nilai p dari analisis berbasis _rank transformation_ (Conover & Iman, 1981) dilaporkan berdampingan.

### H6. Desainnya berpasangan per seed. Mengapa tidak memakai ANOVA berpasangan atau model campuran?

**Jawaban inti.** Ini keterbatasan yang diakui. ANOVA memperlakukan data sebagai independen, sehingga ujinya sedikit lebih konservatif. Artinya, efek yang ditemukan signifikan tetap sahih, tetapi sebagian efek kecil mungkin terlewat.

**Penjelasan.** Model campuran dengan seed sebagai blok disebut sebagai saran perbaikan.

### H7. Hasil tidak signifikan berarti strategi tidak berpengaruh?

**Jawaban inti.** Tidak. Hasil itu berarti tidak ada bukti perbedaan pada daya uji yang dimiliki. Dengan n = 5 per sel, efek kecil sulit terdeteksi.

**Penjelasan.** Namun untuk A1, besar efeknya juga kecil (η²p 0,011–0,047), dan interval kepercayaan ketiga strategi saling tumpang tindih. Jadi, setidaknya tidak ada efek besar yang terlewat.

---

## I. Hasil dan interpretasi

### I1. Apa jawaban RM1?

**Jawaban inti.** Strategi seleksi tidak memengaruhi akurasi akhir secara signifikan, tetapi sangat memengaruhi pemerataan partisipasi dan efisiensi waktu.

**Penjelasan.**

| Metrik | Hasil |
|---|---|
| A1 | MNIST F(2, 36) = 0,89; p = 0,419. CIFAR-10 F(2, 36) = 0,20; p = 0,820. Kruskal–Wallis tidak signifikan di keenam sel. |
| B3 | η²p 0,74 (MNIST) dan 0,91 (CIFAR-10). Urutan Random > FairFedCS > Oort di semua kondisi. |
| T | Oort 1,3–3,2× lebih cepat daripada Random, signifikan di 4 dari 5 sel yang dapat diuji. |
| B1 | Pengaruhnya bersyarat dan belum kokoh; hanya bertahan pada CIFAR-10 α = 1,0 (Random terbaik). |

### I2. Apa jawaban RM2?

**Jawaban inti.** α adalah faktor paling dominan, dan tidak ada _trade-off_ antara akurasi dan keadilan akurasi antarklien. Keduanya memburuk bersama saat skew berat.

**Penjelasan.**
- α menjelaskan 91% variasi A1 CIFAR-10 dan 94% variasi B1.
- Dari α = 1,0 ke 0,1, akurasi CIFAR-10 turun sekitar 17–21 poin.
- Spearman A1–B1 adalah −0,90 (CIFAR-10) dan −0,76 (MNIST). Akurasi tinggi disertai ketimpangan rendah.
- _Trade-off_ yang nyata hanya muncul antara akurasi dan pemerataan partisipasi.

### I3. Apa jawaban RM3?

**Jawaban inti.** Pola pengaruh _label skew_ dan pola keadilan partisipasi konsisten di kedua dataset. Untuk akurasi dan keadilan akurasi antarklien, tidak ditemukan inkonsistensi yang signifikan. Namun hal ini terutama karena perbedaan antarstrategi pada kedua metrik itu memang kecil.

**Penjelasan.**
- Urutan B3 Random > FairFedCS > Oort sama di 3 dari 3 α pada kedua dataset (Kendall τ dalam α = 1,00).
- Urutan strategi A1 tidak pernah sama (0 dari 3), tetapi selisihnya berada dalam _noise_.
- Yang konsisten adalah ketiadaan efek strategi pada A1, bukan urutannya.

### I4. Mengapa FairFedCS justru tidak paling adil partisipasinya?

**Jawaban inti.** FairFedCS memang tidak mengejar pemerataan mutlak. Antreannya tumbuh sebanding dengan reputasi ($\varepsilon r_i$), sehingga klien bereputasi tinggi lebih sering dipilih. Paper FairFedCS sendiri menyatakan bahwa seleksi yang benar-benar merata tidak selalu adil (Shi dkk., 2023).

**Penjelasan.** Random paling merata karena tidak memiliki preferensi apa pun. B3 Random sekitar 3,2, mendekati nilai teoretis 3,0. Bahkan dengan metrik versi paper FairFedCS (B4), urutannya tetap Random > FairFedCS > Oort. Kemungkinan penyebabnya adalah tidak adanya _noisy data_, tetapi ini masih **hipotesis**.

### I5. Apakah ini berarti FairFedCS gagal atau implementasinya salah?

**Jawaban inti.** Tidak dapat disimpulkan demikian. FairFedCS berperilaku sesuai rumusnya: partisipasinya lebih merata daripada Oort dan tidak mengorbankan akurasi. Keunggulan yang dilaporkan paper diperoleh pada skenario _noisy data_ yang tidak diuji di sini.

**Penjelasan.** Kesimpulan yang tepat: dalam kondisi _label skew_ tanpa _noisy data_, FairFedCS tidak memberi keunggulan dibanding Random pada metrik yang diukur.

### I6. Mengapa strategi tidak memengaruhi akurasi akhir?

**Jawaban inti.** Penurunan akurasi karena _label skew_ jauh lebih besar daripada perbedaan yang dapat ditimbulkan oleh cara memilih 5 dari 50 klien. Dalam 100 ronde, setiap klien rata-rata tetap terpilih sekitar 10 kali dengan strategi apa pun, sehingga model global pada akhirnya "melihat" data dari sebagian besar klien.

**Penjelasan.** MNIST juga mengalami efek plafon pada 98–99%. Penjelasan bagian kedua, yaitu cakupan klien, adalah interpretasi. Sampaikan sebagai dugaan yang masuk akal, bukan hasil uji.

### I7. Apa yang terjadi di CIFAR-10 α = 0,1?

**Jawaban inti.** Pada kondisi ini tidak ada strategi yang mencapai target 70%, sehingga T dan A2 tidak terdefinisi dan tidak diuji.

**Penjelasan.**
- Akurasi akhirnya 52–56%.
- Sebaran FairFedCS paling lebar (46,9–65,7%). Dugaannya, seleksi top-m yang deterministik membuat lintasannya bergantung pada kejadian awal, tetapi ini masih **hipotesis**.
- Oort paling stabil, dengan simpangan baku 1,63.
- Total waktu 100 ronde Oort sekitar 3.167 detik, sedangkan Random 8.902 detik.

### I8. Jadi strategi mana yang terbaik?

**Jawaban inti.** Tidak ada strategi yang terbaik di semua metrik. Jawabannya bergantung pada prioritas sistem.

**Penjelasan.**

| Prioritas | Strategi | Catatan |
|---|---|---|
| Waktu, dengan perangkat heterogen | Oort | Partisipasi paling timpang |
| Pemerataan partisipasi | Random | — |
| Akurasi akhir | Ketiganya setara | Tidak berbeda secara signifikan |

Inilah inti manfaat praktis di Bab 1 §1.5.

---

## J. Keterbatasan, validitas, dan saran

### J1. Apa keterbatasan utama penelitian ini?

**Jawaban inti.** Ada enam keterbatasan utama:
1. waktu disimulasikan dengan asumsi log-normal;
2. akurasi per klien diukur pada data latih lokal;
3. Shapley Value memakai data uji yang sama;
4. Oort dan FairFedCS memiliki penyesuaian implementasi;
5. tidak ada _noisy data_;
6. hanya ada lima seed dan satu konfigurasi skala (N = 50, m = 5).

**Rujukan:** Bab 1 §1.6, ANALISIS_HASIL §7.

### J2. Partisi Dirichlet juga menimbulkan _quantity skew_. Bagaimana memisahkan efeknya?

**Jawaban inti.** Efek keduanya tidak dipisahkan, dan hal ini dinyatakan di Bab 1 §1.6 butir 2. Yang disebut "efek _label skew_" dalam penelitian ini adalah efek gabungan keduanya, karena memang begitulah partisi Dirichlet standar bekerja (Hsu dkk., 2019).

**Penjelasan.** Pemisahan dapat dilakukan dengan partisi yang menjaga jumlah data tiap klien tetap sama. Cara ini menjadi saran lanjutan.

### J3. Apa saran untuk penelitian berikutnya?

**Jawaban inti.**
1. Uji FairFedCS dengan _noisy data_.
2. Aktifkan batas partisipasi Oort dan samakan inisialisasi reputasi FairFedCS dengan paper.
3. Gunakan data uji atau validasi lokal per klien, serta himpunan validasi terpisah untuk Shapley Value.
4. Tambah jumlah seed dan pakai model campuran dengan seed sebagai blok.
5. Variasikan N dan m.
6. Pisahkan efek _label skew_ dari _quantity skew_.

### J4. Bagaimana menjamin hasil dapat direproduksi?

**Jawaban inti.**
- Seed tetap.
- Partisi disimpan ke disk dan dipakai bersama oleh ketiga strategi.
- Setiap eksperimen menyimpan konfigurasi, metrik per ronde, catatan partisipasi, profil perangkat, dan _log_.
- Semua uji tambahan dapat diulang dengan satu skrip analisis.
- Kode sumber dilampirkan pada Lampiran 1.

---

## K. Pertanyaan jebakan dan cara menanggapinya

### K1. "Kalau strategi tidak memengaruhi akurasi, untuk apa penelitian ini?"

Temuan bahwa strategi tidak memengaruhi akurasi justru informatif. Temuan ini menunjukkan bahwa di kondisi _label skew_, memilih strategi seleksi adalah memilih antara waktu dan pemerataan partisipasi, bukan memilih akurasi. Dengan demikian, pengembang tidak perlu mengorbankan akurasi saat memilih strategi yang lebih adil atau lebih cepat.

### K2. "Paper Oort melaporkan peningkatan akurasi 1,3–9,8%. Mengapa di sini tidak?"

Skenarionya berbeda:
- Oort dievaluasi pada populasi ribuan hingga jutaan klien dengan partisi alami.
- Penelitian ini memakai 50 klien dengan partisi Dirichlet dan memerlukan enam penyesuaian implementasi.

Hasil ini tidak membantah paper Oort. Hasil ini menunjukkan bahwa keunggulan akurasi tersebut tidak muncul pada konfigurasi penelitian ini. Keunggulan waktunya (1,3–3,2×) tetap muncul.

### K3. "Mengapa kamu mengubah algoritma orang lain? Itu bukan Oort lagi."

Mekanisme intinya tetap: utilitas statistik × sistem, eksplorasi–eksploitasi dengan jadwal ε dari paper, dan _pacer_. Setiap penyesuaian dinyatakan beserta alasannya. Sebagian besar penyesuaian justru diperlukan agar aturan paper tetap bekerja sesuai maksudnya pada populasi 50 klien. Contohnya, aturan _pacer_ paper akan menghapus penalti setelah satu atau dua langkah. Hasilnya dinyatakan berlaku untuk implementasi ini (Bab 1 §1.6 butir 4).

### K4. "Apakah datamu ada yang diubah atau dibuang?"

Tidak. Seluruh 90 eksperimen dianalisis, dan derajat bebas ANOVA sesuai rancangan, yang menandakan tidak ada data hilang.

Satu catatan transparansi: `config.json` pada satu run (`fairness_cifar10_a0.1_s1024`) sempat terhapus lalu ditambahkan kembali. Isinya konsisten dengan `final_metrics.json` run tersebut, dan kode analisis membaca `final_metrics.json`.

### K5. "Mengapa daftar pustakamu banyak yang pracetak arXiv?"

Hanya dua entri yang berupa pracetak: Flower (Beutel dkk., 2020) dan Hsu dkk. (2019). Keduanya adalah rujukan asli untuk kerangka kerja dan metode partisi yang dipakai, dan banyak dikutip dalam literatur FL. Sumber lainnya adalah 18 artikel jurnal, 10 prosiding konferensi, dan 8 buku atau laporan. Semua data bibliografisnya sudah dicocokkan dengan sumber asli (lihat `bab/referensi.md`).

### K6. "Rujukan Pareto 1906, Gini 1912, Student 1908 terlalu tua."

Rujukan tersebut adalah sumber asli konsep dan metode yang dipakai, sehingga dikutip sebagai sumber primer. Rujukan topik FL-nya sendiri sebagian besar terbit 2019–2024. Ada 16 entri yang terbit dalam lima tahun terakhir.

### K7. "Apa bedanya penelitianmu dengan sekadar menjalankan kode orang lain?"

Ketiga strategi diimplementasikan sendiri di atas _strategy_ Flower, termasuk penyesuaian skala yang tidak diatur paper. Kontribusi lainnya:
- rancangan faktorial yang mengontrol partisi, model, dan profil perangkat agar identik antarstrategi;
- simulasi heterogenitas perangkat;
- perhitungan Shapley Value eksak;
- seluruh analisis statistik, termasuk uji ketahanan dan uji konsistensi lintas dataset.

---

## L. Hal yang perlu dilengkapi sebelum sidang

Hasil pemeriksaan Bab 1, Bab 2, dan `bab/referensi.md` adalah sebagai berikut.

**Wajib diisi (penanda [ISI] dan [GAMBAR] di naskah).**
1. Bab 2 §2.3.1: rujukan buku metodologi penelitian sesuai pedoman program studi.
2. Bab 2 Tabel 2.4: dasar penetapan target akurasi 85% / 70%. Lihat F5, karena pertanyaan ini hampir pasti diajukan.
3. Bab 2 Gambar 2.1: perbarui agar sesuai dengan empat tahap (persiapan data, eksperimen, perhitungan metrik, analisis data).
4. Bab 2 Gambar 2.2: sumber gambar CIFAR-10.
5. Bab 1 Gambar 1.1 beserta sumbernya, serta Bab 2 Gambar 2.8–2.11 (file gambarnya sudah ada di `bab/gambar/`).

**Disarankan diperbaiki (kecil, tetapi bisa ditanyakan).**
1. **RM1 tidak menyebut efisiensi waktu.** Tujuan 1 dan Tabel 2.5 menganalisis T di bawah RM1, tetapi kalimat RM1 hanya menyebut akurasi dan _fairness_. Tambahkan "efisiensi waktu" ke RM1, atau siapkan jawaban bahwa T dianalisis sebagai bagian dari RM1.
2. **E = 3 dirujuk ke McMahan dkk. (2017) di Tabel 2.4.** Pastikan rujukannya tidak terbaca seolah nilai 3 berasal dari paper (lihat C7).
3. **FedConcat (Bab 1 §1.1).** Kalimatnya menyebut angka dari "versi pracetak", tetapi daftar pustaka merujuk versi AAAI. Pilih salah satu: rujuk arXiv-nya, atau pakai angka dari versi AAAI.
4. **Keseragaman daftar pustaka antarbab.** URL Lai dkk. (2021) berbeda antara Bab 1 (arXiv) dan Bab 2 (USENIX), dan Li dkk. (2022) di Bab 2 tidak memiliki URL. Ikuti versi di `bab/referensi.md`. Vallat (2018) dapat diberi DOI 10.21105/joss.01026.
5. **Kendall τ dan T_total** dipakai di hasil (ANALISIS_HASIL §4.2 dan §4.6), tetapi belum disebut di Bab 2 §2.4.4. Bila keduanya akan muncul di Bab III, tambahkan ke metode.
6. **Istilah campuran di rumusan masalah.** Misalnya, "_per-client fairness_" di RM2–RM3 sementara bab lain memakai "keadilan akurasi antarklien". Seragamkan.
7. **Daftar pustaka per bab.** Periksa pedoman program studi apakah daftar pustaka ditulis per bab atau digabung di akhir skripsi.

**Yang sudah baik.**
- Setiap klaim angka dari paper (Oort 1,2×–14,1× dan 1,3%–9,8%; Power-of-Choice 3× dan 10%; FairFedCS 19,6% dan 0,73%) sudah dicocokkan dengan sumbernya pada pemeriksaan integritas sebelumnya.
- Semua sitasi di naskah memiliki entri di daftar pustaka.
- Seluruh 38 entri `referensi.md` berstatus D (Cohen dan Fisher baru dicocokkan keberadaannya).
- Setiap penyimpangan implementasi dari paper dinyatakan beserta alasannya.
- Klaim kesenjangan dibatasi dengan "sejauh penelusuran penulis".
- Keterbatasan (kebocoran data uji, akurasi pada data latih, daya uji n = 5) dinyatakan terbuka.
