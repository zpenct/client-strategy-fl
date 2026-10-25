# Ilmu Statistik untuk Skripsi Ini: Penjelasan dari Nol, Berbasis Kasus Kita

> **Untuk siapa:** untuk Fayzul (atau siapa pun) yang belum terbiasa dengan statistik inferensial tetapi perlu memahami, membaca, dan mempertahankan analisis di `docs/ANALISIS_HASIL.md` dan `docs/current-context.md`.
>
> **Cara pakai:** baca Bagian 1–3 dulu, karena semua bagian lain bergantung padanya. Setelah itu, setiap teknik bisa dibaca terpisah. Setiap teknik dijelaskan dengan pola yang sama: **Apa → Kenapa dipakai → Bagaimana cara kerjanya → Cara membaca → Contoh dari data kita → Efeknya pada kesimpulan.** Bagian 17 berisi tabel contekan "kalau X tinggi, artinya Y", dan Bagian 18 berisi latihan tanya-jawab untuk sidang.
>
> **Semua angka** diambil dari `docs/ANALISIS_HASIL.md` (hasil 90 eksperimen, N = 50 klien, 100 ronde, 5 seed).

---

## Daftar Isi

1. [Gambaran Besar: Kenapa Kita Butuh Statistik?](#1-gambaran-besar-kenapa-kita-butuh-statistik)
2. [Kosakata Dasar Desain Eksperimen](#2-kosakata-dasar-desain-eksperimen)
3. [Statistik Deskriptif: Rata-rata, Simpangan Baku, Varians](#3-statistik-deskriptif-rata-rata-simpangan-baku-varians)
4. [Statistik di Dalam Metrik Kita (B1, B2, B3, B4q)](#4-statistik-di-dalam-metrik-kita-b1-b2-b3-b4q)
5. [Selang Kepercayaan 95% (95% CI)](#5-selang-kepercayaan-95-95-ci)
6. [Logika Uji Hipotesis dan p-value](#6-logika-uji-hipotesis-dan-p-value)
7. [ANOVA Dua Arah](#7-anova-dua-arah)
8. [Ukuran Efek: η²p (Partial Eta Squared)](#8-ukuran-efek-ηp-partial-eta-squared)
9. [Uji Asumsi: Shapiro–Wilk dan Levene](#9-uji-asumsi-shapirowilk-dan-levene)
10. [Uji Non-Parametrik: Kruskal–Wallis dan Mann–Whitney](#10-uji-non-parametrik-kruskalwallis-dan-mannwhitney)
11. [Masalah Banyak Uji dan Koreksi Holm](#11-masalah-banyak-uji-dan-koreksi-holm)
12. [Uji Ketahanan (Robustness Check): B1 vs B1_lastK](#12-uji-ketahanan-robustness-check-b1-vs-b1_lastk)
13. [Korelasi Spearman dan Konsep Trade-off](#13-korelasi-spearman-dan-konsep-trade-off)
14. [Analisis Konsistensi Lintas Dataset (RM3)](#14-analisis-konsistensi-lintas-dataset-rm3)
15. [Pareto Frontier](#15-pareto-frontier)
16. [Istilah Pendukung: Efek Plafon, Noise, Path-Dependence, Desain Berpasangan](#16-istilah-pendukung)
17. [Contekan: "Kalau X Tinggi, Artinya Y"](#17-contekan-kalau-x-tinggi-artinya-y)
18. [Latihan Tanya-Jawab untuk Sidang](#18-latihan-tanya-jawab-untuk-sidang)

---

## 1. Gambaran Besar: Kenapa Kita Butuh Statistik?

### Masalahnya

Misalkan di CIFAR-10 α = 0,1 kita mendapat akurasi akhir rata-rata:

- Random 52,32%
- Oort 55,64%
- FairFedCS 54,72%

Sekilas Oort "menang" 3,3 poin dari Random. Tetapi apakah Oort **benar-benar** lebih baik, atau ini cuma **kebetulan**?

Pertanyaan ini muncul karena hasil FL dipengaruhi banyak hal acak: cara data dibagi ke klien (partisi Dirichlet), inisialisasi bobot model, urutan batch, dan klien mana yang terpilih. Karena itu setiap konfigurasi dijalankan **5 kali dengan seed berbeda** (42, 123, 456, 789, 1024). Hasil kelima seed itu tidak sama. Contohnya, A1 FairFedCS di sel tersebut berkisar dari **46,9% sampai 65,7%**, rentang hampir 19 poin.

Kalau satu strategi saja bisa bergeser 19 poin hanya karena seed berganti, selisih 3 poin antarstrategi belum tentu berarti apa-apa.

### Tugas statistik

Statistik menjawab satu pertanyaan inti:

> **Apakah perbedaan yang kita lihat lebih besar daripada perbedaan yang wajar muncul karena kebetulan (noise)?**

Kalau ya, perbedaannya disebut **signifikan**. Kalau tidak, kita belum punya bukti bahwa perbedaan itu nyata.

### Alur analisis di proyek ini

```
Hasil mentah 90 eksperimen
   │
   ├─ 1. Deskriptif: rata-rata ± std, 95% CI          → "seperti apa datanya?"
   ├─ 2. ANOVA dua arah per dataset                   → "faktor mana yang berpengaruh?"  (RM1, RM2)
   ├─ 3. Uji asumsi (Shapiro–Wilk, Levene)            → "boleh percaya ANOVA?"
   ├─ 4. Kruskal–Wallis + Mann–Whitney + Holm         → "konfirmasi tanpa asumsi; pasangan mana yang beda?" (RM1)
   ├─ 5. Uji ketahanan B1_lastK                       → "temuan ini stabil atau kebetulan ronde terakhir?"
   ├─ 6. Spearman A1–B1 + Pareto                      → "ada trade-off?" (RM2)
   └─ 7. ANOVA tiga arah (z-score), urutan, Kendall τ → "polanya sama di MNIST dan CIFAR-10?" (RM3)
```

---

## 2. Kosakata Dasar Desain Eksperimen

| Istilah | Arti umum | Di proyek kita |
|---|---|---|
| **Variabel terikat / respons / metrik** | Yang diukur | A1, A_auc, A2, T, T_total, B1, B2, B1_lastK, B3, B4q |
| **Faktor** (variabel bebas) | Yang sengaja diubah peneliti | **Strategi**, **α** (tingkat label skew), dan **dataset** |
| **Level** | Nilai-nilai sebuah faktor | Strategi: Random, Oort, FairFedCS (3 level). α: 0,1; 0,5; 1,0 (3 level). Dataset: MNIST, CIFAR-10 (2 level) |
| **Sel** | Satu kombinasi level semua faktor | Contoh: "Oort, CIFAR-10, α = 0,1". Ada 3 × 3 × 2 = **18 sel** |
| **Ulangan / replikasi (n)** | Berapa kali satu sel dijalankan | **n = 5** (5 seed) per sel |
| **Observasi** | Satu angka hasil | Satu eksperimen = satu observasi per metrik. Total **90** |
| **Desain faktorial** | Semua kombinasi level diuji | 3 × 3 × 2 × 5 = 90 |
| **Noise / galat / error** | Variasi yang tidak dijelaskan faktor | Perbedaan antar-seed di dalam sel yang sama |

### Hati-hati: dua arti "α"

Ini sumber kebingungan yang sering terjadi:

| Simbol | Arti | Nilai |
|---|---|---|
| **α Dirichlet** | Tingkat label skew dalam partisi data | 0,1 / 0,5 / 1,0 |
| **α signifikansi** (taraf nyata) | Batas p-value untuk menyebut "signifikan" | 0,05 |

Di dokumen kita, "α" **hampir selalu berarti α Dirichlet**. Untuk taraf nyata, dokumen menulis "tingkat signifikansi 0,05" atau "p < 0,05". Kalau ditanya penguji, sebutkan dengan jelas yang mana.

### Hati-hati juga: "N" vs "n"

- **N = 50** adalah jumlah klien FL (bukan istilah statistik).
- **n = 5** adalah jumlah ulangan per sel (istilah statistik).

---

## 3. Statistik Deskriptif: Rata-rata, Simpangan Baku, Varians

### 3.1 Rata-rata (mean, x̄)

**Apa:** jumlah semua nilai dibagi banyaknya nilai.

**Kenapa:** satu angka yang mewakili "nilai khas" sebuah sel.

**Contoh:** A1 Oort CIFAR-10 α = 0,1 dari 5 seed dirata-rata menjadi **55,64%**.

### 3.2 Varians dan simpangan baku (std, s)

**Apa:** ukuran **seberapa tersebar** nilai-nilai di sekitar rata-ratanya.

$$\text{varians} = \frac{1}{n-1}\sum (x_i - \bar{x})^2, \qquad \text{std} = \sqrt{\text{varians}}$$

**Intuisinya:** hitung jarak setiap nilai ke rata-rata, kuadratkan (agar negatif dan positif tidak saling menghapus), rata-ratakan, lalu akarkan agar satuannya kembali sama dengan data aslinya (persen, detik, dst.).

**Kenapa dibagi n − 1, bukan n?** Saat menghitung std dari *sampel* (5 seed), rata-ratanya juga diestimasi dari sampel yang sama, sehingga sebarannya cenderung sedikit diremehkan. Pembagi n − 1 mengoreksinya. Untuk pemahaman, anggap saja ini "rata-rata jarak kuadrat".

**Cara baca:**

- **std kecil** → kelima seed memberi hasil mirip → strategi **stabil** / hasil **dapat diandalkan**.
- **std besar** → hasil sangat tergantung keberuntungan seed → strategi **tidak stabil**.

**Contoh dari data kita (CIFAR-10 α = 0,1, A1):**

| Strategi | Rata-rata ± std | Artinya |
|---|---|---|
| Random | 52,32 ± 3,43 | Cukup bervariasi |
| Oort | 55,64 ± **1,63** | **Paling stabil**: semua seed di 53,6–57,3% |
| FairFedCS | 54,72 ± **7,14** | **Paling tidak stabil**: dari 46,9% sampai 65,7% |

Inilah dasar kalimat di presentasi: *"Oort paling stabil pada skew berat, FairFedCS paling bervariasi."*

### 3.3 Format "rata-rata ± std"

Di semua tabel kita, "52,32 ± 3,43" berarti rata-rata 52,32 dan **simpangan baku** 3,43 dari 5 seed. **Ini bukan selang kepercayaan.** Selang kepercayaan ditulis dalam kurung siku, misalnya [48,06; 56,59]. Lihat Bagian 5.

---

## 4. Statistik di Dalam Metrik Kita (B1, B2, B3, B4q)

Ada hal yang sering membingungkan: metrik fairness kita **sendiri sudah berupa statistik**. Artinya ada dua lapis "std":

1. **Lapis dalam (di dalam satu eksperimen):** B1 adalah std akurasi **antar 50 klien**; B3 adalah std jumlah keterpilihan **antar 50 klien**.
2. **Lapis luar (antar eksperimen):** saat menulis "B1 = 0,216 ± 0,023", angka 0,023 adalah std B1 **antar 5 seed**.

### 4.1 B1: simpangan baku akurasi antarklien (fairness per-klien)

$$B1 = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(a_i - \bar{a})^2}, \quad N = 50$$

dengan aᵢ adalah akurasi model global pada data latih lokal klien ke-i, diukur di ronde terakhir.

**Intuisi:** model global yang sama dicoba di 50 klien. Kalau akurasinya mirip di semua klien, model itu "adil" untuk semua. Kalau ada klien yang 95% dan klien lain 40%, model itu timpang.

**Cara baca (↓ lebih baik):**

- **B1 kecil** → akurasi merata di semua klien → **fairness per-klien tinggi**.
- **B1 besar** → ada klien yang "dianaktirikan" model global → **fairness per-klien rendah**.
- Skala B1 adalah proporsi (0–1). **B1 = 0,216** berarti akurasi klien rata-rata menyimpang sekitar **±21,6 poin persen** dari rata-ratanya.

**Contoh:** CIFAR-10 Random: α = 1,0 → B1 = 0,055 (akurasi klien rata-rata menyimpang ±5,5 poin); α = 0,1 → B1 = 0,216 (menyimpang ±21,6 poin). Jadi **skew berat membuat model jauh lebih tidak adil antarklien.**

**Catatan kode:** fungsinya bernama `compute_accuracy_variance`, tetapi isinya **simpangan baku**, bukan varians. Kalau ditanya, jawab: "namanya historis, rumusnya std."

### 4.2 B2: koefisien Gini

**Apa:** ukuran ketimpangan yang terkenal dari ekonomi (ketimpangan pendapatan). Di sini dipakai untuk ketimpangan akurasi.

**Intuisi:** ambil semua pasangan klien, hitung selisih akurasinya, rata-ratakan, lalu bandingkan dengan rata-rata akurasi.

**Cara baca (↓ lebih baik):**

- **Gini = 0** → semua klien punya akurasi persis sama (sempurna merata).
- **Gini mendekati 1** → sangat timpang.

**Peran di proyek kita:** hanya **konfirmasi** B1. Korelasi B1 dan B2 ≈ 0,99, jadi keduanya hampir selalu bercerita sama. Bedanya, Gini bersifat **relatif** (dibagi rata-rata), sedangkan B1 **absolut**.

### 4.3 B3: simpangan baku jumlah keterpilihan (fairness partisipasi)

$$B3 = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(y_i - \bar{y})^2}, \quad \bar{y} = \frac{T \cdot m}{N} = \frac{100 \cdot 5}{50} = 10$$

dengan yᵢ adalah berapa kali klien ke-i terpilih selama 100 ronde.

**Intuisi:** setiap ronde ada 5 "kursi", total 500 kursi untuk 50 klien. Kalau dibagi rata, setiap klien mendapat 10. B3 mengukur seberapa jauh pembagian nyata menyimpang dari 10.

**Cara baca (↓ lebih baik):**

- **B3 kecil** → semua klien kebagian kesempatan hampir sama → **partisipasi merata**.
- **B3 besar** → ada klien yang sering sekali dipilih dan ada yang jarang/tidak pernah → **partisipasi terkonsentrasi**.

**Acuan teoretis untuk Random (kenapa angka 3,0 penting):**

Pada Random, di setiap ronde setiap klien punya peluang 5/50 = 0,1 untuk terpilih. Selama 100 ronde, jumlah keterpilihan satu klien mengikuti **distribusi Binomial(100; 0,1)**:

$$\text{rata-rata} = 100 \times 0{,}1 = 10, \qquad \text{std} = \sqrt{100 \times 0{,}1 \times 0{,}9} = \sqrt{9} = 3{,}0$$

Artinya, **bahkan seleksi yang benar-benar acak pun tidak menghasilkan B3 = 0**. Secara alami ada klien yang terpilih 6 kali dan ada yang 14 kali, hanya karena keberuntungan. Nilai ±3 inilah "ketimpangan alami".

**Hasil kita:** Random B3 = 3,16–3,19, mendekati 3,0. Ini **memvalidasi** bahwa implementasi Random benar.

**Membaca strategi lain dengan acuan ini:**

- FairFedCS 4,42–4,82 → sekitar 1,5× ketimpangan alami.
- Oort sampai **8,35** (CIFAR-10 α = 0,1) → hampir 3× ketimpangan alami. Contoh ekstrem: satu klien Oort terpilih **34 kali**, padahal rata-ratanya 10.

### 4.4 B4q: Jain's Fairness Index berbobot kualitas

**Apa:** indeks keadilan yang dipakai di paper FairFedCS. Versi dasarnya (tanpa bobot):

$$JFI = \frac{(\sum y_i)^2}{N \cdot \sum y_i^2}$$

**Cara baca (↑ lebih baik):**

- **JFI = 1** → semua klien mendapat porsi persis sama.
- **JFI = 1/N = 0,02** → satu klien mengambil semuanya (paling timpang).

**Versi berbobot (B4q):** yᵢ diganti yᵢ/zᵢ, dengan zᵢ adalah "kualitas" klien (jumlah kelas yang dimiliki klien, dinormalisasi ke [0,5; 1]). Idenya mengikuti filosofi FairFedCS: **adil itu bukan sama rata, tetapi sebanding kualitas**. Klien berkualitas tinggi "pantas" dipilih lebih sering. B4q tinggi berarti frekuensi seleksi sebanding kualitas.

**Kenapa JFI tanpa bobot tidak dilaporkan?** Secara matematis, JFI = 1/(1 + (B3/10)²) persis. Jadi informasinya **sama dengan B3**, hanya skala berbeda. Melaporkan keduanya berarti mengulang informasi.

**Hasil kita:** Random 0,849–0,888 > FairFedCS 0,829–0,845 > Oort 0,569–0,829. **Bahkan dengan metrik paper-nya sendiri, FairFedCS tidak mengungguli Random.** Kemungkinan karena tidak ada *label noise*, sehingga perbedaan kualitas antarklien kecil (masih hipotesis).

### 4.5 Ringkasan: tiga jenis fairness

| Jenis | Metrik | Pertanyaannya | Arah baik |
|---|---|---|---|
| Fairness per-klien | B1, B2 | "Apakah **hasil** model merata untuk semua klien?" | ↓ |
| Fairness partisipasi mutlak | B3 | "Apakah semua klien **diberi kesempatan** sama?" | ↓ |
| Fairness partisipasi relatif kualitas | B4q | "Apakah kesempatan **sebanding kualitas**?" | ↑ |

Ini perbedaan yang **wajib** dikuasai: fairness hasil (B1) ≠ fairness kesempatan (B3). Temuan kita: strategi sangat memengaruhi B3, tetapi hampir tidak memengaruhi B1.

---

## 5. Selang Kepercayaan 95% (95% CI)

### Apa

Rentang nilai yang **kemungkinan besar memuat rata-rata sebenarnya**. "Rata-rata sebenarnya" adalah rata-rata yang akan kita dapat kalau eksperimen dijalankan dengan tak hingga banyak seed.

### Kenapa dipakai

Rata-rata dari 5 seed hanyalah **perkiraan**. Kalau kita menjalankan 5 seed lain, rata-ratanya akan sedikit berbeda. CI menunjukkan **seberapa yakin** kita terhadap perkiraan itu.

### Bagaimana menghitungnya

$$CI_{95\%} = \bar{x} \pm t_{0,975;\,df} \cdot \frac{s}{\sqrt{n}}$$

- s/√n disebut **standard error (SE)**: seberapa "goyah" rata-ratanya. Semakin banyak seed, semakin kecil SE.
- t adalah pengali dari **distribusi t**. Dengan n = 5, derajat bebas df = n − 1 = 4, dan t = **2,776**.
- Kenapa distribusi t, bukan angka 1,96 yang sering dilihat? Angka 1,96 berlaku kalau sampelnya besar. Dengan sampel sangat kecil (5), ketidakpastian lebih besar, sehingga pengalinya lebih besar (2,776).

### Contoh hitungan dari data kita

A1 FairFedCS, CIFAR-10 α = 0,1: x̄ = 54,72; s = 7,14; n = 5.

$$SE = \frac{7{,}14}{\sqrt{5}} = \frac{7{,}14}{2{,}236} = 3{,}19, \qquad \text{margin} = 2{,}776 \times 3{,}19 = 8{,}86$$

$$CI = [54{,}72 - 8{,}86;\ 54{,}72 + 8{,}86] = [45{,}86;\ 63{,}58]$$

Hasilnya sama dengan `ANALISIS_HASIL.md`: **[45,86; 63,59]** (beda pembulatan).

### Cara membaca

- **CI sempit** → perkiraan presisi; kita cukup yakin di mana rata-rata sebenarnya.
- **CI lebar** → perkiraan kasar. CI FairFedCS di atas selebar ±18 poin, artinya **rata-rata sebenarnya bisa di mana saja antara 46% dan 64%**.
- **Membandingkan dua strategi dengan CI:**
  - CI **tidak tumpang tindih** → hampir pasti berbeda nyata.
  - CI **tumpang tindih banyak** → belum ada bukti berbeda.
  - CI tumpang tindih sedikit → abu-abu; perlu uji formal (Bagian 6–10).

### Contoh interpretasi dari data kita

CIFAR-10 α = 0,1:

```
Random     [48,06 ─────────── 56,59]
Oort              [53,61 ──── 57,66]
FairFedCS [45,86 ─────────────────────── 63,59]
```

Ketiganya saling tumpang tindih. Kesimpulannya: **selisih 3,3 poin Oort vs Random belum bisa dibedakan dari noise**. Ini selaras dengan hasil ANOVA dan Kruskal–Wallis (tidak signifikan).

### Efeknya pada kesimpulan

Karena n = 5, CI kita umumnya lebar. Akibatnya, **selisih rata-rata di bawah ±2 poin di CIFAR-10 hampir selalu berada dalam ketidakpastian.** Jangan klaim "strategi X lebih baik" hanya dari rata-rata.

---

## 6. Logika Uji Hipotesis dan p-value

Ini fondasi untuk semua uji di bagian selanjutnya. Pahami bagian ini baik-baik.

### 6.1 Hipotesis nol (H₀) dan alternatif (H₁)

Uji statistik selalu dimulai dengan anggapan "tidak ada apa-apa":

- **H₀ (hipotesis nol):** "Strategi tidak berpengaruh. Semua perbedaan yang terlihat hanya kebetulan."
- **H₁ (hipotesis alternatif):** "Strategi berpengaruh. Setidaknya ada satu strategi yang berbeda."

Analogi pengadilan: terdakwa dianggap **tidak bersalah** (H₀) sampai ada bukti kuat sebaliknya. Data adalah bukti.

### 6.2 p-value

**Definisi:** *Seandainya H₀ benar (strategi sama sekali tidak berpengaruh), berapa peluang kita mendapatkan perbedaan sebesar yang kita lihat, atau lebih besar, hanya karena kebetulan?*

**Cara baca:**

| p-value | Artinya | Bahasa sehari-hari |
|---|---|---|
| Sangat kecil (< 0,001) | Hampir mustahil perbedaan ini muncul karena kebetulan | "Buktinya sangat kuat" |
| < 0,05 | Kecil kemungkinan karena kebetulan → **tolak H₀** → **signifikan** | "Ada bukti perbedaan" |
| ≈ 0,05 (0,04–0,06) | Di batas | "Indikasi lemah, hati-hati" |
| > 0,05 | Perbedaan seperti ini cukup wajar muncul karena kebetulan → **gagal tolak H₀** | "Belum ada bukti perbedaan" |

**Semakin kecil p, semakin kuat bukti bahwa perbedaannya nyata.**

**Contoh dari data kita:**

- A1 CIFAR-10, efek strategi: **p = 0,820**. Artinya, kalau strategi memang tidak berpengaruh, perbedaan sebesar yang kita lihat akan muncul 82% dari waktu. Perbedaannya sangat wajar sebagai kebetulan. → Tidak signifikan.
- B3 CIFAR-10, efek strategi: **p < 0,001**. Kalau strategi tidak berpengaruh, perbedaan partisipasi sebesar ini hampir tidak mungkin muncul. → Sangat signifikan.

### 6.3 Kesalahan tafsir yang paling sering (WAJIB dihindari)

1. **"p = 0,82 berarti strategi pasti tidak berpengaruh."** ❌ Salah. Artinya: **tidak ada bukti** bahwa strategi berpengaruh. Bisa jadi ada efek kecil yang tidak terdeteksi karena n = 5. Kalimat yang benar: *"tidak ditemukan perbedaan yang signifikan"*.
2. **"p = 0,001 berarti efeknya besar."** ❌ Salah. p kecil hanya berarti efeknya **nyata** (bukan kebetulan), bukan berarti **besar** atau **penting**. Besar efek diukur dengan η²p (Bagian 8).
3. **"p adalah peluang H₀ benar."** ❌ Salah. p adalah peluang data seperti ini muncul **jika** H₀ benar.

### 6.4 Dua jenis kesalahan

| | Kenyataannya tidak ada efek | Kenyataannya ada efek |
|---|---|---|
| Kita bilang "signifikan" | **Kesalahan Tipe I** (*false positive*): "melihat hantu" | Benar ✓ |
| Kita bilang "tidak signifikan" | Benar ✓ | **Kesalahan Tipe II** (*false negative*): "melewatkan yang nyata" |

- Batas p < 0,05 berarti kita menerima risiko Tipe I sebesar 5% per uji.
- **Daya uji (*power*)** adalah kemampuan mendeteksi efek yang memang ada. Dengan **n = 5, daya uji kita rendah untuk efek kecil.** Ini alasan kita tidak boleh bilang "terbukti tidak berbeda".

### 6.5 Signifikan secara statistik ≠ penting secara praktis

**Contoh dari data kita:** A_auc MNIST, efek strategi **signifikan** (p = 0,005). Tetapi selisih terbesarnya hanya FairFedCS 95,61% vs Oort 94,06%, sekitar 1,5 poin, dan hanya di α = 0,1. Secara praktis ini kecil. Maka di dokumen ditulis: *"signifikan, tetapi kecil secara praktis."*

---

## 7. ANOVA Dua Arah

### 7.1 Apa

**ANOVA** (*Analysis of Variance*) adalah uji untuk membandingkan rata-rata **lebih dari dua kelompok** sekaligus. "Dua arah" berarti ada **dua faktor** yang diuji bersamaan, yaitu **strategi** dan **α**, serta **interaksi** keduanya.

Di proyek kita, ANOVA dua arah dijalankan **terpisah untuk setiap dataset** (MNIST sendiri, CIFAR-10 sendiri), untuk setiap metrik. Data per uji: 3 strategi × 3 α × 5 seed = 45 observasi.

### 7.2 Kenapa tidak cukup membandingkan rata-rata saja atau memakai banyak uji-t?

- Membandingkan rata-rata saja tidak memperhitungkan noise (lihat Bagian 1).
- Memakai uji-t berulang (Random vs Oort, Random vs FairFedCS, Oort vs FairFedCS, untuk setiap α) memperbanyak peluang "signifikan palsu" (Bagian 11). ANOVA menguji semuanya dalam **satu uji payung**.
- ANOVA dua arah juga bisa mendeteksi **interaksi**, yang tidak bisa dilakukan uji-t.

### 7.3 Ide dasarnya: memecah variasi

Semua 45 angka A1 di CIFAR-10 berbeda-beda. ANOVA bertanya: **dari mana asal perbedaan itu?**

```
Total variasi A1 CIFAR-10
 ├─ karena strategi berbeda                 (efek utama strategi)
 ├─ karena α berbeda                        (efek utama α)
 ├─ karena kombinasi strategi × α tertentu  (interaksi)
 └─ sisa: perbedaan antar-seed dalam sel    (noise / galat / residual)
```

Setiap bagian dihitung sebagai **Sum of Squares (SS)**, yaitu jumlah kuadrat penyimpangan yang "dijelaskan" oleh sumber tersebut.

### 7.4 Statistik F

$$F = \frac{\text{variasi yang dijelaskan faktor (per derajat bebas)}}{\text{variasi noise (per derajat bebas)}} = \frac{MS_{\text{faktor}}}{MS_{\text{galat}}}$$

**Intuisi:** F adalah rasio **"sinyal" terhadap "noise"**.

- **F ≈ 1** → perbedaan antarkelompok sebesar noise biasa → tidak ada efek.
- **F jauh > 1** → perbedaan antarkelompok jauh lebih besar dari noise → kemungkinan ada efek nyata.
- F < 1 juga mungkin; artinya perbedaan antarkelompok bahkan lebih kecil dari noise.

**Contoh dari data kita (CIFAR-10):**

| Metrik, faktor | F | Bacaan |
|---|---|---|
| A1, strategi | 0,20 | Sinyal **lebih kecil** dari noise → strategi tak berpengaruh |
| A1, α | **189,6** | Sinyal ±190× noise → α sangat berpengaruh |
| B3, strategi | **182,4** | Strategi sangat berpengaruh pada partisipasi |

### 7.5 Derajat bebas (df): kenapa F(2, 36) dan F(4, 36)?

Notasi **F(df₁, df₂)**: df₁ milik faktor, df₂ milik galat.

| Sumber | Rumus df | Nilai |
|---|---|---|
| Strategi | jumlah level − 1 = 3 − 1 | **2** |
| α | 3 − 1 | **2** |
| Interaksi strategi × α | 2 × 2 | **4** |
| Galat | total observasi − jumlah sel = 45 − 9 | **36** |

Jadi efek strategi dan α memakai F(2, 36), interaksi memakai F(4, 36). Karena df galat tepat 36, berarti **tidak ada data yang hilang** (setiap sel tepat 5 seed). Ini alasan dokumen menulis "derajat bebas sesuai rancangan".

**Nilai F kritis** (batas signifikan pada 0,05): untuk F(2, 36) sekitar **3,26**, untuk F(4, 36) sekitar **2,63**. F di atas angka ini → p < 0,05.

### 7.6 Efek utama (*main effect*)

**Apa:** pengaruh satu faktor **secara rata-rata**, dengan merata-ratakan faktor lainnya.

- "Efek utama strategi" menjawab: *"Kalau dirata-rata di semua α, apakah strategi berpengaruh?"*
- "Efek utama α" menjawab: *"Kalau dirata-rata di semua strategi, apakah tingkat skew berpengaruh?"*

**Hasil kunci kita:**

- A1: efek strategi **tidak** signifikan (p = 0,419 MNIST; 0,820 CIFAR-10); efek α **sangat** signifikan. → **RM1: strategi tidak memengaruhi akurasi. RM2: skew sangat memengaruhi akurasi.**
- B3: efek strategi sangat signifikan (p < 0,001 keduanya). → **Strategi sangat memengaruhi pemerataan partisipasi.**

### 7.7 Interaksi

**Apa:** pengaruh satu faktor **bergantung** pada level faktor lain. Dengan kata lain, "jawabannya tergantung".

**Analogi:** pupuk A lebih baik dari pupuk B di tanah basah, tetapi lebih buruk di tanah kering. Kalau hanya melihat rata-rata, kita bisa menyimpulkan "pupuk A dan B sama saja", padahal keduanya berbeda di setiap jenis tanah dengan arah berlawanan.

**Cara melihatnya di grafik:** plot rata-rata metrik terhadap α, satu garis per strategi.

- Garis-garis **sejajar** → tidak ada interaksi (strategi berpengaruh sama di setiap α).
- Garis-garis **tidak sejajar / bersilangan** → ada interaksi.

**Contoh nyata dari data kita: B1 CIFAR-10 (interaksi p = 0,001)**

| | α = 0,1 | α = 0,5 | α = 1,0 |
|---|---|---|---|
| Random | 0,216 (terburuk) | **0,074** (terbaik) | **0,055** (terbaik) |
| Oort | **0,179** (terbaik) | 0,081 | 0,075 |
| FairFedCS | 0,188 | 0,092 | 0,072 |

```
B1 ↑ (buruk)
0,22 │ R
     │   F
0,18 │ O
     │
0,09 │         F
0,08 │         O
0,07 │         R    F  O
0,05 │                R
     └──────────────────────► α
       0,1     0,5   1,0
```

Random paling baik di α ≥ 0,5 tetapi paling buruk di α = 0,1. Urutannya **bersilangan**. Inilah interaksi.

**Aturan tafsir penting:** kalau interaksi signifikan, **efek utama tidak boleh ditafsirkan sendirian**. Efek utama strategi pada B1 CIFAR-10 tidak signifikan (p = 0,580) justru karena keunggulan Random di α besar dan kekalahannya di α kecil saling menetralkan saat dirata-rata. Karena itu analisis dilanjutkan **per α** (Bagian 10).

**Contoh lain: B3 (interaksi signifikan, p ≤ 0,013).** Urutan tidak bersilangan (selalu Random > FairFedCS > Oort), tetapi **jaraknya berubah**: Oort makin timpang saat skew berat (CIFAR-10: 5,80 → 6,16 → 8,35). Jadi interaksi tidak selalu berarti urutan berubah; bisa juga berarti **besar perbedaannya** berubah.

### 7.8 Cara membaca satu baris tabel ANOVA kita

Contoh baris dari `ANALISIS_HASIL.md`:

| Dataset | Metrik | Strategi | α | Strategi × α |
|---|---|---|---|---|
| CIFAR-10 | A1 | F = 0,20; p = 0,820; η²p = 0,011 | F = 189,6; **p < 0,001**; η²p = 0,913 | F = 0,94; p = 0,453 |

Dibaca:

1. **Strategi:** F jauh di bawah 3,26, p = 0,82 → tidak signifikan; η²p = 0,011 → strategi hanya menjelaskan ±1% variasi. **Strategi tidak memengaruhi akurasi akhir CIFAR-10.**
2. **α:** F sangat besar, p < 0,001 → signifikan; η²p = 0,913 → α menjelaskan ±91% variasi. **Tingkat skew adalah penentu utama akurasi.**
3. **Interaksi:** p = 0,453 → tidak signifikan. **Ketiadaan efek strategi berlaku di semua α**, jadi efek utama aman ditafsirkan.

---

## 8. Ukuran Efek: η²p (Partial Eta Squared)

### Apa

Angka yang menunjukkan **seberapa besar** pengaruh sebuah faktor, bukan sekadar **ada atau tidaknya**.

$$\eta^2_p = \frac{SS_{\text{efek}}}{SS_{\text{efek}} + SS_{\text{galat}}}$$

**Intuisi:** dari variasi yang "bisa dijelaskan efek ini ditambah noise", berapa persen yang benar-benar dijelaskan efek ini?

### Kenapa perlu selain p-value

p-value hanya menjawab "nyata atau kebetulan?". η²p menjawab "seberapa penting?". Dua efek bisa sama-sama p < 0,001, tetapi yang satu menjelaskan 20% variasi dan yang lain 94%.

### Cara membaca (patokan Cohen, 1988)

| η²p | Besar efek |
|---|---|
| ≈ 0,01 | Kecil |
| ≈ 0,06 | Sedang |
| ≥ 0,14 | Besar |

**Semakin tinggi η²p, semakin besar porsi variasi metrik yang ditentukan oleh faktor tersebut.**

### Contoh dari data kita

| Metrik, faktor | η²p | Bacaan |
|---|---|---|
| A1 CIFAR-10, strategi | 0,011 | Kecil: pilihan strategi hampir tak berarti bagi akurasi |
| A1 CIFAR-10, α | **0,913** | Sangat besar: ±91% variasi akurasi dijelaskan skew |
| B1 CIFAR-10, α | **0,943** | Ketimpangan antarklien ±94% ditentukan skew |
| B3 CIFAR-10, strategi | **0,910** | Pemerataan partisipasi ±91% ditentukan strategi |
| T_total CIFAR-10, strategi | 0,614 | Waktu total sangat ditentukan strategi (Oort) |

Kalimat kunci skripsi *"label skew adalah faktor paling dominan"* didasarkan pada angka-angka η²p ini.

### Catatan teknis

η²p setiap faktor dihitung terpisah, jadi **jumlah η²p semua faktor boleh melebihi 1**. Jangan menjumlahkannya.

---

## 9. Uji Asumsi: Shapiro–Wilk dan Levene

### 9.1 Kenapa ada asumsi?

ANOVA adalah uji **parametrik**: perhitungan p-value-nya mengandaikan data punya bentuk tertentu. Kalau andaian itu tidak terpenuhi, p-value-nya bisa kurang akurat. Dua asumsi utama:

1. **Normalitas residual:** noise mengikuti distribusi normal (kurva lonceng).
2. **Homogenitas varians:** sebaran noise kira-kira sama di setiap sel.

(Asumsi ketiga, **independensi**, dibahas di Bagian 16.4.)

### 9.2 Apa itu residual?

**Residual** = nilai observasi − rata-rata selnya. Contoh: A1 FairFedCS CIFAR-10 α = 0,1 seed 123 = 46,85, rata-rata selnya 54,72, maka residualnya −7,87.

Residual adalah "noise murni" setelah efek faktor dikeluarkan. Normalitas diuji pada **residual**, bukan pada data mentah, karena data mentah memang wajar tidak normal (terdiri dari beberapa kelompok dengan rata-rata berbeda).

### 9.3 Shapiro–Wilk (uji normalitas)

**Apa:** menguji apakah residual berdistribusi normal.

- H₀: residual **normal**.
- **p < 0,05 → asumsi normalitas dilanggar.**
- p ≥ 0,05 → tidak ada bukti pelanggaran (asumsi dianggap terpenuhi).

Perhatikan arahnya terbalik dari biasanya: di sini kita **berharap tidak signifikan**.

**Hasil kita:** dilanggar untuk A1, A_auc, B1 (p < 0,03). Terpenuhi untuk B3 (MNIST 0,550; CIFAR-10 0,095).

**Kenapa A1 tidak normal?** Penyebab utamanya **efek plafon** di MNIST (Bagian 16.1): akurasi menumpuk di 98–99% dan tidak bisa naik lagi, sementara sesekali ada seed yang jatuh (Random α = 0,1 std 1,19). Distribusinya menjadi miring, bukan lonceng simetris. Di CIFAR-10, sebaran FairFedCS di α = 0,1 yang sangat lebar juga menimbulkan nilai ekstrem.

### 9.4 Levene (uji homogenitas varians)

**Apa:** menguji apakah sebaran (varians) setiap sel kira-kira sama.

- H₀: varians semua sel **sama**.
- **p < 0,05 → asumsi dilanggar** (ada sel yang jauh lebih tersebar).

**Contoh:** A1 CIFAR-10, Levene p = **0,007** (dilanggar). Penyebabnya terlihat jelas: std FairFedCS α = 0,1 adalah 7,14, sedangkan sel lain sekitar 0,5–1,6. Satu sel ini jauh lebih "berisik".

### 9.5 Apa efeknya kalau asumsi dilanggar?

ANOVA cukup tahan terhadap pelanggaran ringan, terutama dengan desain seimbang (semua sel n = 5, seperti kita). Tetapi kalau dilanggar, kesimpulan **wajib dikonfirmasi** dengan uji yang **tidak memerlukan asumsi tersebut**, yaitu uji non-parametrik (Bagian 10).

**Hasil konfirmasi kita:** kesimpulan utama **sama**. A1 tidak signifikan di semua sel, B3 signifikan di semua sel. Hanya B1 yang berbeda sedikit (dan memang tidak kokoh). Ini membuat kesimpulan kita lebih bisa dipercaya: **ia tidak bergantung pada asumsi normalitas**.

---

## 10. Uji Non-Parametrik: Kruskal–Wallis dan Mann–Whitney

### 10.1 Ide dasar: pakai peringkat, bukan nilai

Uji **non-parametrik** tidak memakai nilai aslinya, melainkan **peringkatnya** (*rank*). Semua nilai diurutkan dari terkecil ke terbesar, lalu diberi nomor 1, 2, 3, …

**Kenapa ini membantu?**

- Tidak perlu asumsi normal.
- **Tahan terhadap nilai ekstrem.** Seed 123 FairFedCS (46,85%) yang sangat rendah hanya menjadi "peringkat 1", bukan nilai yang menarik rata-rata jauh ke bawah.

**Harganya:** sedikit kurang sensitif dibanding ANOVA kalau asumsi ANOVA sebenarnya terpenuhi.

### 10.2 Kruskal–Wallis (H)

**Apa:** versi non-parametrik ANOVA satu arah. Membandingkan **3 kelompok atau lebih** (di sini Random, Oort, FairFedCS) dalam **satu sel dataset × α**.

**Bagaimana:** gabungkan 15 nilai (3 strategi × 5 seed), beri peringkat 1–15, lalu lihat apakah rata-rata peringkat ketiga strategi berbeda jauh. Kalau satu strategi selalu menempati peringkat 1–5 dan yang lain 11–15, H akan besar dan p kecil.

**Cara baca:**

- p < 0,05 → setidaknya ada satu strategi yang berbeda di sel itu. Lanjutkan ke uji pasangan.
- p ≥ 0,05 → tidak ada bukti perbedaan. **Uji pasangan tidak ditafsirkan** (ditulis "—" di tabel kita).

**Kenapa per sel?** Karena ada interaksi (Bagian 7.7), kita perlu tahu perbedaan **di setiap α** secara terpisah. Dengan 2 dataset × 3 α = 6 sel.

**Fakta menarik dari data kita:** dengan 3 kelompok × 5 seed, p Kruskal–Wallis terkecil yang mungkin sekitar **0,002**. Itu hanya terjadi kalau ketiga kelompok **terpisah sempurna** (semua seed strategi X di bawah semua seed strategi Y, dan seterusnya). B3 CIFAR-10 mendapat **p = 0,002–0,003** di semua α. Artinya: **kelima seed Random selalu lebih merata dari kelima seed FairFedCS, yang selalu lebih merata dari kelima seed Oort.** Ini pemisahan yang sangat bersih.

### 10.3 Mann–Whitney U

**Apa:** uji non-parametrik untuk **dua kelompok**. Dipakai sebagai uji lanjutan (*post-hoc*) setelah Kruskal–Wallis signifikan, untuk menjawab **pasangan mana** yang berbeda: Random vs Oort, Random vs FairFedCS, Oort vs FairFedCS.

**Bagaimana:** gabungkan 10 nilai (5 + 5), beri peringkat, lalu hitung seberapa sering nilai kelompok A berada di atas nilai kelompok B.

**Batas penting: p terkecil dengan n = 5 adalah 0,0079.**

Kenapa? Ada C(10, 5) = **252** cara menyusun 10 peringkat menjadi dua kelompok berisi 5. Pemisahan paling ekstrem (semua A di bawah semua B, atau sebaliknya) hanya 2 cara dari 252:

$$p_{\min} = \frac{2}{252} = 0{,}0079$$

Nilai p berikutnya yang mungkin: 4/252 = 0,016 (satu kali "tukar posisi"), 8/252 = 0,032, 14/252 = 0,056 (sudah tidak signifikan). Jadi dengan n = 5, **p Mann–Whitney hanya bisa mengambil beberapa nilai tertentu**, dan untuk signifikan kedua kelompok harus hampir terpisah sempurna.

**Efeknya:** setelah koreksi Holm (×3 untuk pasangan terkecil), p terkecil menjadi 0,0079 × 3 = 0,024. Masih di bawah 0,05, jadi pemisahan sempurna masih bisa dinyatakan signifikan, tetapi satu-dua seed yang "nyelonong" bisa langsung membuatnya tidak signifikan. Ini salah satu bentuk **daya uji rendah** akibat n = 5.

### 10.4 Alur "payung lalu pasangan"

```
Kruskal–Wallis per sel (3 strategi)
   │
   ├─ p ≥ 0,05 → berhenti: "tidak ada perbedaan" (—)
   │
   └─ p < 0,05 → Mann–Whitney 3 pasangan → koreksi Holm → pasangan mana yang signifikan
```

### 10.5 Contoh membaca tabel 4.4 kita

| Dataset, α | A1 | B3 | T (waktu ke target) |
|---|---|---|---|
| CIFAR-10 0,5 | p = 0,832 — | p = 0,002: semua pasangan berbeda | p = 0,019: Oort < Random, Oort < FairFedCS |

- **A1:** KW p = 0,832 → tidak ada strategi yang berbeda akurasinya. Uji pasangan tidak dilihat.
- **B3:** KW p = 0,002 → ada perbedaan. Setelah Holm, ketiga pasangan berbeda → urutan tegas Random < FairFedCS < Oort (B3 lebih kecil lebih merata).
- **T:** KW p = 0,019 → ada perbedaan. Oort lebih cepat dari Random dan dari FairFedCS, sedangkan Random vs FairFedCS tidak berbeda.

**Kenapa T di CIFAR-10 α = 0,1 "tidak dapat diuji"?** Tidak ada strategi yang mencapai target 70%, sehingga T tidak terdefinisi untuk semua run. Tidak ada data untuk dibandingkan.

**Kenapa T di MNIST α = 1,0 tidak signifikan (p = 0,060)?** Semua strategi sudah mencapai 85% di ronde 1–2, sehingga waktunya sangat singkat (32–63 detik) dan selisihnya kecil dibanding variasinya.

### 10.6 Rasio percepatan (speedup)

"Oort 3,19× lebih cepat" di MNIST α = 0,1 dihitung sederhana: **T Random / T Oort = 556 / 174 = 3,19**. Ini statistik **deskriptif**. Signifikansinya ditunjukkan oleh Mann–Whitney + Holm di kolom T.

---

## 11. Masalah Banyak Uji dan Koreksi Holm

### 11.1 Masalahnya: semakin banyak uji, semakin besar peluang "hantu"

Setiap uji dengan batas 0,05 punya 5% risiko signifikan palsu. Kalau kita menjalankan 3 uji pasangan sekaligus, peluang **setidaknya satu** yang signifikan palsu adalah:

$$1 - (1 - 0{,}05)^3 = 1 - 0{,}857 = 0{,}143 \approx 14\%$$

Bukan lagi 5%. Semakin banyak uji, semakin besar peluangnya. Analogi: lempar dadu sekali, peluang dapat 6 kecil; lempar 20 kali, hampir pasti dapat 6 sekali. Kalau setiap "6" dianggap penemuan, kita akan "menemukan" banyak hal palsu.

### 11.2 Solusi: koreksi Holm

**Apa:** cara menyesuaikan p-value agar risiko signifikan palsu **secara keseluruhan** (untuk satu kelompok uji) tetap ≤ 5%.

**Langkahnya (untuk 3 pasangan):**

1. Urutkan p mentah dari terkecil ke terbesar: p₁ ≤ p₂ ≤ p₃.
2. Kalikan p terkecil dengan 3, p kedua dengan 2, p ketiga dengan 1.
3. Pastikan hasilnya tidak menurun (kalau p yang disesuaikan lebih kecil dari sebelumnya, naikkan menjadi sama), dan batasi maksimal 1.
4. Bandingkan dengan 0,05.

**Contoh ilustrasi (pola khas di data kita, kolom T):**

| Pasangan | p mentah | Pengali | p_Holm | Signifikan? |
|---|---|---|---|---|
| Oort vs Random | 0,0079 | ×3 | 0,024 | ✓ |
| Oort vs FairFedCS | 0,0079 | ×2 | 0,016 → dinaikkan ke 0,024 | ✓ |
| Random vs FairFedCS | 0,31 | ×1 | 0,31 | ✗ |

Inilah pola "Oort < Random, Oort < FairFedCS; Random dan FairFedCS tidak berbeda".

**Contoh kasus batas:** B1 CIFAR-10 α = 0,1, Oort < Random dengan **p_Holm = 0,048**. Angka ini kemungkinan besar berasal dari p mentah 0,016 × 3 (satu kali tukar posisi peringkat). Sangat dekat dengan 0,05, jadi dibaca sebagai **indikasi lemah**, dan memang kemudian gugur di uji ketahanan (Bagian 12).

### 11.3 Kenapa Holm, bukan Bonferroni?

**Bonferroni** mengalikan **semua** p dengan jumlah uji (×3). Holm hanya mengalikan p terkecil dengan 3, lalu ×2, ×1. Keduanya sama-sama menjaga risiko keseluruhan ≤ 5%, tetapi Holm **lebih tidak pelit** (lebih mudah mendeteksi efek nyata). Jadi Holm lebih baik tanpa mengorbankan keamanan.

### 11.4 Batasannya di proyek kita

Koreksi Holm hanya diterapkan **di dalam setiap sel** (3 pasangan), bukan lintas semua metrik dan semua sel. Secara keseluruhan kita menjalankan puluhan uji. Karena itu hasil dengan p di sekitar 0,05 (misalnya 0,048 atau 0,049) **dibaca sebagai indikasi**, bukan bukti kuat. Ini sudah dicatat di Keterbatasan.

---

## 12. Uji Ketahanan (Robustness Check): B1 vs B1_lastK

### Apa

Uji ketahanan adalah mengulang analisis dengan **cara ukur yang sedikit berbeda tetapi masuk akal**, untuk melihat apakah kesimpulannya tetap sama.

- Kalau tetap sama → temuan **kokoh** (*robust*).
- Kalau berubah → temuan **rapuh**; mungkin hanya kebetulan dari cara ukur tertentu.

### Kenapa dibutuhkan untuk B1

B1 diukur hanya di **ronde terakhir** (ronde 100), satu "foto" (*snapshot*). Di FL, akurasi per-klien naik-turun dari ronde ke ronde karena setiap ronde hanya 5 klien yang ikut. Kalau kebetulan ronde 100 diikuti klien yang "membantu" klien minoritas, B1 bisa terlihat bagus padahal di ronde 99 dan 98 tidak.

**B1_lastK** = rata-rata B1 di **5 ronde terakhir** (96–100). Merata-ratakan lima foto membuat ukuran lebih stabil.

### Hasil kita

| | B1 (ronde 100) | B1_lastK (ronde 96–100) | Kokoh? |
|---|---|---|---|
| Interaksi CIFAR-10 (ANOVA) | p = 0,001 | p = 0,125 | ✗ hilang |
| CIFAR-10 α = 0,1 (Oort < Random) | p = 0,048 | p = 0,811 | ✗ hilang |
| CIFAR-10 α = 1,0 (Random terbaik) | p = 0,009 | p = 0,016 | ✓ **bertahan** |

### Efeknya pada kesimpulan

- Keunggulan Oort dalam B1 di skew berat **tidak boleh diklaim**. Kemungkinan besar itu fluktuasi ronde terakhir.
- Satu-satunya temuan B1 yang boleh disampaikan: **Random paling merata per-klien di CIFAR-10 α = 1,0.**
- Maka kalimat di dokumen: *"pengaruh strategi terhadap fairness per-klien kecil dan belum kokoh."*

---

## 13. Korelasi Spearman dan Konsep Trade-off

### 13.1 Apa itu korelasi

Korelasi mengukur **seberapa kuat dua variabel bergerak bersama**. Nilainya dari −1 sampai +1.

| Nilai | Artinya |
|---|---|
| +1 | Sempurna searah: X naik, Y selalu naik |
| 0 | Tidak ada hubungan |
| −1 | Sempurna berlawanan: X naik, Y selalu turun |
| ±0,7 ke atas | Kuat |
| ±0,3–0,7 | Sedang |
| < ±0,3 | Lemah |

### 13.2 Spearman (ρ) vs Pearson (r)

- **Pearson** mengukur hubungan **garis lurus** dan peka nilai ekstrem.
- **Spearman** bekerja pada **peringkat** (seperti uji non-parametrik). Ia mengukur apakah hubungannya **selalu searah** (monoton), tanpa harus lurus, dan tahan terhadap nilai ekstrem.

Kita memakai Spearman karena data akurasi tidak normal dan hubungannya belum tentu lurus.

### 13.3 Apa itu trade-off

**Trade-off** = untuk mendapatkan lebih banyak X, kita **harus mengorbankan** Y. Contoh sehari-hari: harga vs kualitas.

Untuk akurasi (A1, ↑ baik) dan fairness per-klien (B1, ↓ baik):

- **Ada trade-off** jika akurasi tinggi selalu disertai ketimpangan **tinggi** → A1 naik, B1 naik → korelasi **positif**.
- **Tidak ada trade-off (malah sejalan)** jika akurasi tinggi disertai ketimpangan **rendah** → A1 naik, B1 turun → korelasi **negatif**.

**Hati-hati arah tanda!** Karena B1 "kecil = baik", korelasi **negatif** justru berarti keduanya **sama-sama membaik**.

### 13.4 Hasil kita

Spearman A1–B1: **ρ = −0,90** (CIFAR-10), **ρ = −0,76** (MNIST), keduanya p < 10⁻⁸.

**Bacaan:** semakin tinggi akurasi global, semakin rendah ketimpangan antarklien, dan hubungannya sangat kuat. Eksperimen dengan akurasi tinggi hampir selalu juga yang paling adil per-klien.

**Kenapa begitu?** Kedua metrik digerakkan oleh **penyebab yang sama: tingkat skew**. Skew berat → *client drift* → model global buruk secara umum **dan** buruk terutama untuk klien yang datanya "aneh". Jadi titik-titik scatter mengelompok berdasarkan α, bukan strategi.

**Kesimpulan RM2:** **tidak ada trade-off akurasi–fairness per-klien.** Trade-off yang benar-benar ada adalah antara akurasi dan **pemerataan partisipasi** (B3), terlihat di Fig. 11 dan di Pareto A1 vs B3.

### 13.5 Korelasi lain di dokumen kita

**Spearman partisipasi vs kualitas klien:** FairFedCS **+0,25 s/d +0,37**, Random dan Oort ≈ 0.

**Bacaan:** pada FairFedCS, klien berkualitas lebih tinggi cenderung lebih sering dipilih (lemah–sedang). Pada Random dan Oort tidak ada hubungannya. Ini bukti bahwa **mekanisme reputasi FairFedCS bekerja**, tetapi efeknya tidak cukup kuat untuk membuat B4q-nya melampaui Random.

### 13.6 Korelasi ≠ sebab-akibat

Korelasi −0,90 tidak berarti "akurasi tinggi **menyebabkan** fairness tinggi". Keduanya disebabkan faktor ketiga (α). Ini contoh klasik **variabel perancu** (*confounder*).

---

## 14. Analisis Konsistensi Lintas Dataset (RM3)

RM3 bertanya: *"Apakah pola strategi dan skew sama di MNIST dan CIFAR-10?"* Untuk ini dipakai tiga alat yang saling melengkapi.

### 14.1 z-score: menyamakan skala

**Masalahnya:** akurasi MNIST sekitar 98–99%, sedangkan CIFAR-10 52–73%. Kalau digabung langsung dalam satu ANOVA, perbedaan dataset (±35 poin) akan "menenggelamkan" semua hal lain, dan selisih kecil di MNIST tidak akan pernah terlihat.

**Solusi: z-score per dataset.**

$$z = \frac{x - \bar{x}_{\text{dataset}}}{s_{\text{dataset}}}$$

Setiap nilai dikurangi rata-rata dataset-nya, lalu dibagi std dataset-nya. Hasilnya, di setiap dataset rata-ratanya 0 dan std-nya 1.

**Cara baca z-score:**

- z = 0 → sama dengan rata-rata dataset itu.
- z = +1 → satu std di atas rata-rata.
- z = −2 → dua std di bawah rata-rata (cukup ekstrem).

Dengan begitu, pertanyaannya bergeser dari "berapa persen?" ke "**seberapa jauh di atas/bawah rata-rata dataset-nya?**", yang bisa dibandingkan antar dataset.

**Efek samping penting:** karena setiap dataset dipaksa rata-ratanya 0, **efek utama dataset otomatis bernilai 0**. Ini bukan temuan, melainkan akibat transformasi. Jadi efek utama dataset **tidak ditafsirkan**.

### 14.2 ANOVA tiga arah

**Apa:** seperti ANOVA dua arah, tetapi dengan tiga faktor: strategi × α × dataset. Data 90 observasi, 18 sel, sehingga df galat = 90 − 18 = **72**. Itulah sebabnya ditulis F(2, 72) dan F(4, 72).

**Yang menjawab RM3 adalah interaksi yang melibatkan dataset:**

| Interaksi | Pertanyaannya | Kalau signifikan berarti |
|---|---|---|
| **Strategi × dataset** | "Apakah efek strategi berbeda di MNIST dan CIFAR-10?" | Strategi berperilaku beda di kedua dataset |
| **α × dataset** | "Apakah efek skew berbeda di kedua dataset?" | Pengaruh skew beda besar/arahnya |
| **Strategi × α × dataset** | "Apakah pola interaksi strategi × α berbeda di kedua dataset?" | Pola "tergantung α" juga beda antar dataset |

**Tidak signifikan** → tidak ada bukti inkonsistensi → polanya **dapat dianggap sejalan**, dengan catatan daya uji rendah.

**Hasil kunci:**

- A1, strategi × dataset p = 0,505; η²p = 0,019 → **tidak ada bukti efek strategi pada akurasi berbeda antar dataset**.
- A1, α × dataset p = **0,049** → marginal. Artinya **besar** penurunan akibat skew berbeda (CIFAR-10 turun ±20 poin, MNIST hanya ±1 poin karena plafon), tetapi **arahnya** sama.
- B3, strategi × dataset p = **0,008** → signifikan. Tetapi urutannya identik; yang berbeda adalah **jaraknya** (Oort jauh lebih timpang di CIFAR-10).

**Pelajaran penting:** interaksi signifikan **tidak otomatis** berarti pola berlawanan. Bisa berarti arah sama tetapi besar berbeda. Karena itu ANOVA tiga arah dilengkapi dengan analisis **urutan** (14.4–14.5).

### 14.3 Transformasi peringkat (rank) sebagai pemeriksaan ketahanan

Di tabel RM3, angka dalam kurung "(rank: …)" adalah p-value ANOVA yang sama, tetapi setelah 90 nilai diganti peringkatnya (1–90). Ini memeriksa apakah hasil ANOVA tetap sama tanpa bergantung pada asumsi normalitas.

**Cara baca:** kalau p asli dan p rank **sejalan** (keduanya signifikan atau keduanya tidak), hasil kokoh. Contoh: A1 strategi × dataset 0,505 vs rank 0,418 → sejalan, tidak signifikan. B3 strategi × dataset 0,008 vs rank 0,009 → sejalan, signifikan. Sebaliknya, A_auc strategi × α × dataset 0,020 vs rank 0,128 → **tidak sejalan**, sehingga temuan itu rapuh.

### 14.4 Kesamaan urutan strategi per α

**Apa:** cara paling sederhana. Untuk setiap α, urutkan ketiga strategi dari terbaik ke terburuk di MNIST, lalu di CIFAR-10. Apakah urutannya identik?

**Hasil:**

| Metrik | α dengan urutan sama |
|---|---|
| A1 | 0 dari 3 |
| B1 | 1 dari 3 |
| B3 | **3 dari 3** (Random > FairFedCS > Oort) |
| B4q | **3 dari 3** |

### 14.5 Kendall τ (tau)

**Apa:** korelasi peringkat yang mengukur **seberapa mirip dua urutan**.

**Bagaimana:** ambil setiap pasangan item. Kalau urutan pasangan itu sama di kedua daftar → **concordant** (setuju). Kalau terbalik → **discordant** (tidak setuju).

$$\tau = \frac{\#\text{setuju} - \#\text{tidak setuju}}{\#\text{semua pasangan}}$$

**Cara baca:**

| τ | Artinya |
|---|---|
| +1 | Urutan identik |
| 0 | Tidak ada kemiripan (seperti acak) |
| −1 | Urutan terbalik total |

**Contoh dengan 3 strategi (3 pasangan):**

- MNIST: Random > FairFedCS > Oort; CIFAR-10: Random > FairFedCS > Oort → 3 setuju, 0 tidak → τ = 3/3 = **1**.
- Kalau satu pasangan tertukar → 2 setuju, 1 tidak → τ = 1/3 ≈ **0,33**.
- Kalau dua pasangan tertukar → τ = −1/3.
- Kalau terbalik total → τ = −1.

Jadi dengan 3 strategi, τ dalam satu α **hanya bisa bernilai −1, −0,33, +0,33, atau +1**.

**Ini menjelaskan angka "τ dalam α (rata-rata)" kita:**

- B3 = 1,00 → (1 + 1 + 1)/3: urutan identik di ketiga α.
- A_auc = 0,78 → (1 + 1 + 0,33)/3.
- B1 = 0,56 → (1 + 0,33 + 0,33)/3.
- A1 = 0,11 → (0,33 + 0,33 − 0,33)/3: hampir tidak ada kemiripan.

### 14.6 τ 9 sel vs τ dalam α: kenapa hasilnya beda jauh?

**τ 9 sel** membandingkan urutan **kesembilan sel** (3 strategi × 3 α) antara MNIST dan CIFAR-10. A1 mendapat 0,72 (tinggi, signifikan).

**τ dalam α** hanya membandingkan urutan **strategi di dalam setiap α**. A1 mendapat 0,11 (sangat rendah).

**Kenapa beda?** Pada τ 9 sel, urutannya didominasi α: semua sel α = 0,1 berada di bawah, α = 1,0 di atas, di kedua dataset. Jadi τ tinggi terutama karena **efek α sama**, bukan karena urutan strategi sama. Begitu α "dikeluarkan" (τ dalam α), terlihat bahwa urutan strategi untuk A1 hampir acak.

**Analogi:** dua kelas sama-sama punya siswa kelas 6 lebih tinggi daripada siswa kelas 1 (efek umur), tetapi urutan tinggi badan **di dalam** setiap kelas bisa berbeda total.

### 14.7 Menyatukan bukti RM3

| Jenis pola | ANOVA 3 arah | Urutan sama | τ dalam α | Kesimpulan |
|---|---|---|---|---|
| Pengaruh skew (α) | α × dataset marginal (beda besar, bukan arah) | — | τ 9 sel tinggi | **Konsisten** |
| Strategi → A1 | Tidak signifikan | 0/3 | 0,11 | **Tidak ada inkonsistensi, tetapi juga tidak ada pola strategi.** Yang konsisten adalah *ketiadaan efek* |
| Strategi → B1 | Tidak signifikan | 1/3 | 0,56 | **Tidak dapat disimpulkan** |
| Strategi → B3, B4q | B3 signifikan (beda jarak) | 3/3 | 1,00 | **Konsisten sempurna** dalam urutan |

**Kenapa urutan A1 tidak pernah sama tetapi disebut "tidak ada inkonsistensi"?** Karena efek strategi pada A1 tidak signifikan di **kedua** dataset. Kalau selisihnya cuma noise, urutannya pun cuma noise, seperti mengurutkan tiga lemparan koin. Tidak masuk akal mengharapkan urutan noise sama di dua dataset. Yang sama adalah fakta bahwa **strategi tidak berpengaruh di keduanya**.

---

## 15. Pareto Frontier

### Apa

Konsep dari ekonomi untuk keputusan dengan **dua tujuan atau lebih** yang mungkin bertentangan (di sini: akurasi ↑ dan ketimpangan ↓).

**Dominasi:** strategi A **mendominasi** B jika A **tidak lebih buruk** di semua kriteria dan **lebih baik** di setidaknya satu.

**Pareto frontier** = kumpulan strategi yang **tidak didominasi** oleh strategi lain. Mereka adalah "pilihan yang masuk akal"; memilih di antara mereka tergantung prioritas.

### Ilustrasi

```
Akurasi ↑
   │      ● A   (akurasi tertinggi, ketimpangan sedang)
   │            ● B  (didominasi A: akurasi lebih rendah DAN ketimpangan lebih tinggi)
   │  ● C       (akurasi lebih rendah tapi ketimpangan terendah)
   └──────────────────► Ketimpangan (B2) →
```

Frontier = {A, C}. B tidak masuk karena A lebih baik di kedua sisi.

### Cara baca

- Kalau **satu strategi** di frontier → strategi itu menang di kedua kriteria.
- Kalau **beberapa strategi** di frontier → ada trade-off; tidak ada pemenang tunggal.
- "**Robust**" di tabel kita: frontier yang dihitung dengan memperhitungkan ketidakpastian antar-seed, sehingga strategi yang selisihnya dalam noise ikut dianggap setara.

### Hasil kita (A1 vs B2)

| α | MNIST | CIFAR-10 |
|---|---|---|
| 0,1 | FairFedCS | Oort |
| 0,5 | Random | Random |
| 1,0 | FairFedCS, Random | Random |

### Peringatan

Pareto hanya melihat **rata-rata**, tanpa memperhitungkan signifikansi. Di MNIST, selisih A1 antarstrategi (0,05–0,56 poin) lebih kecil dari std antar-seed, jadi "dominasi" di MNIST sebenarnya berada dalam noise. Karena itu Pareto diturunkan menjadi **analisis pendukung**, bukan uji utama RM3.

---

## 16. Istilah Pendukung

### 16.1 Efek plafon (*ceiling effect*)

**Apa:** ketika metrik sudah mendekati nilai maksimum, sehingga tidak ada ruang untuk naik dan perbedaan antar perlakuan tidak terlihat.

**Di kasus kita:** akurasi MNIST 98–99%. Strategi terbaik pun tidak bisa melampaui ±100%. Semua strategi "menumpuk" di atas, sehingga:

- Selisih antarstrategi sangat kecil (0,05–0,56 poin).
- Distribusi residual menjadi miring (penyebab Shapiro dilanggar).
- Penurunan akibat skew di MNIST jauh lebih kecil daripada di CIFAR-10 (penyebab α × dataset marginal signifikan).

**Analogi:** ujian terlalu mudah, semua siswa dapat 98–100. Ujian itu tidak bisa membedakan siswa pintar dan sangat pintar. CIFAR-10 adalah "ujian yang lebih sulit", sehingga lebih informatif untuk membedakan strategi.

### 16.2 Noise dan variasi antar-seed

**Noise** = variasi yang muncul bukan karena faktor yang kita ubah, melainkan karena keacakan (seed). Semua uji di dokumen ini pada dasarnya membandingkan **sinyal** (perbedaan antarstrategi atau antar-α) dengan **noise** (perbedaan antar-seed).

### 16.3 *Client drift*

Bukan istilah statistik, tetapi menjadi **mekanisme penjelas** banyak hasil. Saat data tiap klien sangat berbeda (α kecil), model lokal ditarik ke arah yang berlainan, sehingga rata-ratanya (model global) menjadi kompromi yang buruk. Ini menjelaskan kenapa skew berat sekaligus menurunkan A1 dan menaikkan B1.

### 16.4 Independensi dan desain berpasangan (*blocking*)

**Asumsi independensi:** setiap observasi tidak saling memengaruhi.

**Kondisi kita:** untuk satu seed, **ketiga strategi memakai partisi data yang sama**. Jadi hasil Random, Oort, dan FairFedCS pada seed 123 saling terkait: kalau partisi seed 123 "sulit", ketiganya cenderung rendah (contoh: Random 47,19% dan FairFedCS 46,85% di CIFAR-10 α = 0,1).

**Efeknya:** ANOVA kita memperlakukan data sebagai independen, sehingga variasi akibat "seed sulit vs seed mudah" ikut dihitung sebagai noise. Noise jadi lebih besar dari seharusnya, sehingga F lebih kecil. Uji kita menjadi **sedikit konservatif** (cenderung *tidak* menemukan efek). Artinya, temuan yang tetap signifikan justru makin bisa dipercaya, sedangkan yang tidak signifikan mungkin sebagian karena ini.

**Perbaikan yang mungkin:** ANOVA berpasangan / *repeated measures* atau **model campuran** (*mixed model*) dengan seed sebagai **blok**. Caranya, variasi antar-seed dikeluarkan dari noise sehingga daya uji naik. Ini tercatat sebagai saran.

### 16.5 *Path-dependence*

Hasil akhir sangat bergantung pada keputusan-keputusan awal. FairFedCS memilih top-5 secara deterministik berdasarkan reputasi kumulatif. Kalau di ronde-ronde awal reputasinya "salah arah", efeknya terbawa terus. Ini hipotesis penjelas kenapa std A1 FairFedCS di CIFAR-10 α = 0,1 sangat besar (7,14).

### 16.6 Quantity skew sebagai faktor perancu

Partisi Dirichlet tidak hanya membuat label timpang, tetapi juga **jumlah data** timpang (klien terkecil CIFAR-10 α = 0,1 hanya 2 sampel). Jadi efek "α" di penelitian ini sebenarnya adalah efek **gabungan** label skew dan quantity skew. Secara statistik, keduanya **tercampur** (*confounded*) dan tidak bisa dipisahkan dengan desain ini.

---

## 17. Contekan: "Kalau X Tinggi, Artinya Y"

### 17.1 Metrik eksperimen

| Kalau… | Artinya… | Di data kita |
|---|---|---|
| **A1 tinggi** | Model global akurat di data uji | MNIST ±99%, CIFAR-10 52–73% |
| **A_auc tinggi** | Model cepat bagus sepanjang pelatihan (konvergensi per ronde cepat) | FairFedCS sedikit tertinggi, tetapi selisih kecil |
| **A2 tinggi** | Butuh banyak ronde untuk capai target | Oort tertinggi di CIFAR-10 (74,6 ronde di α = 0,5) |
| **T tinggi** | Butuh lama (waktu simulasi) untuk capai target | Oort terendah (1,3–3,2× lebih cepat dari Random) |
| **T_total tinggi** | 100 ronde memakan waktu lama | Oort 38–64% lebih singkat |
| **B1 tinggi** | Akurasi model **timpang** antarklien | Naik 2,4–3,9× saat α 1,0 → 0,1 |
| **B2 tinggi** | Sama dengan B1 (ketimpangan relatif) | Konfirmasi B1 |
| **B3 tinggi** | Kesempatan ikut pelatihan **timpang** | Oort tertinggi (sampai 8,35); Random ±3,2 ≈ teori 3,0 |
| **B4q tinggi** | Kesempatan **sebanding kualitas** (adil versi FairFedCS) | Random tertinggi, bahkan di atas FairFedCS |
| **α (Dirichlet) kecil** | Label skew **berat** | α = 0,1 → klien rata-rata hanya punya ±6 dari 10 kelas |

### 17.2 Statistik

| Kalau… | Artinya… |
|---|---|
| **std (antar-seed) besar** | Hasil tidak stabil, sangat tergantung keberuntungan seed |
| **CI lebar** | Perkiraan rata-rata tidak presisi; perbedaan kecil tidak bisa dipercaya |
| **CI dua strategi tumpang tindih banyak** | Belum ada bukti keduanya berbeda |
| **F ≈ 1 (atau < 1)** | Perbedaan antarkelompok seukuran noise → tidak ada efek |
| **F jauh di atas ±3,3 (df 2,36)** | Sinyal jauh lebih besar dari noise → efek kemungkinan nyata |
| **p < 0,05** | Ada bukti perbedaan (signifikan) |
| **p > 0,05** | **Tidak ada bukti** perbedaan (bukan bukti tidak ada perbedaan) |
| **p ≈ 0,05** | Indikasi lemah, hati-hati, cek uji ketahanan |
| **η²p ≥ 0,14** | Faktor ini menjelaskan porsi besar variasi → pengaruhnya penting |
| **η²p ≈ 0,01** | Pengaruh sangat kecil walaupun mungkin signifikan |
| **Interaksi signifikan** | "Tergantung": efek satu faktor berbeda di tiap level faktor lain → analisis per α |
| **Shapiro p < 0,05** | Residual tidak normal → konfirmasi dengan non-parametrik |
| **Levene p < 0,05** | Ada sel yang jauh lebih tersebar → konfirmasi dengan non-parametrik |
| **Kruskal–Wallis p ≈ 0,002 (3×5)** | Ketiga strategi terpisah hampir sempurna |
| **Mann–Whitney p = 0,0079 (5 vs 5)** | Dua strategi terpisah sempurna (nilai terkecil yang mungkin) |
| **p_Holm < 0,05** | Pasangan itu tetap berbeda walaupun diuji bersama pasangan lain |
| **Spearman ρ mendekati −1 (A1 vs B1)** | Akurasi tinggi selalu disertai ketimpangan rendah → **tidak ada trade-off** |
| **Spearman ρ mendekati +1 (A1 vs B1)** | Akurasi tinggi selalu disertai ketimpangan tinggi → **ada trade-off** |
| **Kendall τ = 1** | Urutan strategi identik di dua dataset |
| **Kendall τ ≈ 0** | Urutan tidak mirip (seperti acak) |
| **Interaksi × dataset tidak signifikan** | Tidak ada bukti pola berbeda antar dataset |
| **Interaksi × dataset signifikan, urutan sama** | Arah pola sama, tetapi **besar** perbedaannya beda |
| **p asli dan p rank sejalan** | Hasil kokoh terhadap asumsi |
| **Temuan hilang di B1_lastK** | Temuan rapuh, mungkin hanya fluktuasi ronde terakhir |

---

## 18. Latihan Tanya-Jawab untuk Sidang

**T: Kenapa Anda bilang strategi tidak memengaruhi akurasi, padahal Oort 3 poin lebih tinggi di CIFAR-10 α = 0,1?**
J: Selisih 3 poin itu lebih kecil dari variasi antar-seed. Std FairFedCS saja 7,14 poin dan CI ketiga strategi saling tumpang tindih. ANOVA memberi p = 0,820 dengan η²p = 0,011, dan Kruskal–Wallis di sel itu p = 0,330. Jadi tidak ada bukti selisih itu nyata.

**T: Apakah itu berarti ketiga strategi pasti sama akuratnya?**
J: Tidak. "Tidak signifikan" berarti tidak ada bukti perbedaan. Dengan n = 5, efek kecil sulit terdeteksi. Yang bisa saya katakan: kalaupun ada perbedaan, besarnya jauh lebih kecil daripada pengaruh label skew (η²p 0,011 vs 0,913).

**T: Asumsi normalitas ANOVA Anda dilanggar. Apakah hasilnya masih valid?**
J: Karena itu saya mengonfirmasi dengan Kruskal–Wallis dan Mann–Whitney, yang tidak memerlukan asumsi normal. Kesimpulan utamanya sama: A1 tidak signifikan di semua sel, B3 signifikan di semua sel. Selain itu, ANOVA tiga arah juga dicek dengan transformasi rank dan hasilnya sejalan.

**T: Kenapa perlu koreksi Holm?**
J: Saya membandingkan 3 pasangan strategi sekaligus. Tanpa koreksi, peluang setidaknya satu signifikan palsu naik dari 5% ke ±14%. Holm menjaga peluang itu tetap ≤ 5%, dan lebih tidak konservatif dibanding Bonferroni.

**T: Kenapa FairFedCS, strategi "fairness-aware", malah tidak paling adil?**
J: Tergantung definisi adil. FairFedCS tidak mengejar pemerataan mutlak; antreannya tumbuh sebanding reputasi, jadi ia adil secara proporsional kontribusi. Itu sebabnya B3-nya di antara Random dan Oort. Pada metrik paper-nya sendiri (B4q) pun ia tidak mengungguli Random, kemungkinan karena tanpa *label noise* perbedaan kualitas antarklien kecil. Tetapi korelasi partisipasi–kualitas FairFedCS positif (+0,25 s/d +0,37), sedangkan Random dan Oort ≈ 0, jadi mekanismenya bekerja.

**T: Interaksi strategi × α pada B1 CIFAR-10 signifikan (p = 0,001). Kenapa Anda bilang efek strategi pada B1 tidak kokoh?**
J: Karena saat B1 dirata-rata 5 ronde terakhir (B1_lastK), interaksi itu hilang (p = 0,125) dan keunggulan Oort di α = 0,1 juga hilang. Artinya temuan itu kemungkinan berasal dari fluktuasi ronde terakhir. Yang bertahan hanya Random paling merata di CIFAR-10 α = 1,0.

**T: Apakah ada trade-off antara akurasi dan fairness?**
J: Untuk fairness per-klien, tidak. Spearman A1–B1 −0,90 di CIFAR-10 dan −0,76 di MNIST: akurasi tinggi justru disertai ketimpangan rendah, karena keduanya sama-sama digerakkan tingkat skew. Trade-off yang nyata ada antara akurasi/efisiensi dan pemerataan partisipasi: Oort paling cepat tetapi paling timpang partisipasinya.

**T: Oort butuh ronde paling banyak, kenapa Anda bilang paling cepat?**
J: Ronde dan waktu adalah dua hal berbeda. Oort menghindari klien lambat, sehingga setiap ronde jauh lebih singkat (total 100 ronde 38–64% lebih singkat). Walaupun rondenya lebih banyak, waktu totalnya ke target 1,3–3,2× lebih cepat dari Random, signifikan di 4 dari 5 sel yang bisa diuji. Ini bersyarat pada asumsi heterogenitas perangkat yang disimulasikan.

**T: Kenapa data di-z-score untuk RM3? Bukankah itu menghilangkan perbedaan dataset?**
J: Ya, sengaja. RM3 tidak menanyakan "dataset mana yang lebih akurat" (itu jelas MNIST), tetapi "apakah polanya sama". Tanpa z-score, selisih skala ±35 poin antara MNIST dan CIFAR-10 akan menenggelamkan pola kecil. Akibatnya efek utama dataset menjadi 0 dan tidak ditafsirkan; yang menjawab RM3 adalah interaksi dengan dataset.

**T: τ 9 sel untuk A1 adalah 0,72 (signifikan), tapi Anda bilang urutan strategi A1 tidak konsisten. Kontradiksi?**
J: Tidak. τ 9 sel tinggi terutama karena pengaruh α sama di kedua dataset (α = 0,1 selalu terendah). Ketika hanya urutan strategi di dalam setiap α yang dilihat, τ-nya 0,11. Itu wajar karena efek strategi pada A1 tidak signifikan di kedua dataset, jadi urutannya hanya mencerminkan noise.

**T: Interaksi strategi × dataset pada B3 signifikan (p = 0,008). Bukankah itu berarti tidak konsisten?**
J: Interaksi bisa berarti urutan berubah atau hanya jarak yang berubah. Di sini urutannya identik di semua α kedua dataset (τ = 1,00). Yang berbeda adalah jaraknya: Oort jauh lebih timpang di CIFAR-10 (5,8–8,4) daripada di MNIST (4,4–5,8). Jadi arahnya konsisten, besarnya berbeda.

**T: Kenapa hanya 5 seed? Apa dampaknya?**
J: Karena keterbatasan komputasi: satu run FairFedCS butuh ±105–126 menit, dan seluruh grid ±4 hari di komputer lab. Dampaknya CI lebar dan daya uji rendah untuk efek kecil, terutama interaksi. Karena itu saya selalu melaporkan ukuran efek (η²p) dan tidak menyimpulkan "tidak ada perbedaan" dari hasil tidak signifikan.

**T: Ketiga strategi memakai partisi yang sama per seed. Apakah itu masalah?**
J: Itu justru membuat perbandingan lebih adil. Secara statistik, data jadi berpasangan per seed, tetapi saya menganalisisnya sebagai independen. Akibatnya uji sedikit konservatif (noise terhitung lebih besar). Jadi temuan yang tetap signifikan justru makin meyakinkan. Perbaikannya adalah model campuran dengan seed sebagai blok, dan ini saya catat sebagai saran.
