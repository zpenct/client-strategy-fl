# Panduan Slide Presentasi Hasil Eksperimen

Ringkasan dari `docs/ANALISIS_HASIL.md` untuk PowerPoint. Semua gambar ada di `notebooks/figures/results_system_n50/`.

**Format tiap slide:** Judul · Visual (gambar/tabel) · Caption · Isi slide (poin di slide) · Catatan pembicara (diucapkan, tidak ditulis di slide).

Total: **14 
## Slide 1 — Judul

- **Judul:** Analisis Perbandingan Strategi Seleksi Klien pada FedAvg di Bawah Label Skew
- **Subjudul:** Hasil Eksperimen — Random vs Oort vs FairFedCS
- **Isi:** Nama · NIM · Dosen Pembimbing · Tanggal

---

## Slide 2 — Rumusan Masalah

- **Visual:** —
- **Isi slide:**
  - **RM1:** Bagaimana pengaruh strategi seleksi klien terhadap akurasi global dan *fairness* antarklien?
  - **RM2:** Sejauh mana tingkat *label skew* memengaruhi *trade-off* akurasi–*fairness*, dan apakah signifikan?
  - **RM3:** Apakah pola akurasi dan *fairness* per-klien konsisten antara MNIST dan CIFAR-10 sepanjang α?
- **Catatan pembicara:** RM3 sudah direvisi: tidak lagi mencari "α optimal untuk FairFedCS", tetapi menguji konsistensi pola antar dataset.

---

## Slide 3 — Setup Eksperimen

- **Visual:** Tabel

| Komponen | Nilai |
|---|---|
| Strategi | Random · Oort (*performance*) · FairFedCS (*fairness*) |
| Klien | 50 total, 5 per ronde (10%), 100 ronde |
| Dataset | MNIST, CIFAR-10 |
| Label skew (α) | 0,1 berat · 0,5 sedang · 1,0 ringan |
| Replikasi | 5 seed → **90 eksperimen** |
| Lainnya | Heterogenitas kecepatan perangkat disimulasikan |

- **Caption:** *Tabel 1. Konfigurasi eksperimen (desain faktorial 3 × 3 × 2, 5 seed).*
- **Catatan pembicara:** Konfigurasi direvisi dari proposal (10 klien, 50% per ronde), karena dengan separuh klien selalu ikut, cara memilih klien hampir tidak berpengaruh.

---

## Slide 4 — Metrik dan Metode Analisis

- **Visual:** Dua tabel kecil berdampingan

| Metrik | Mengukur | Arah baik |
|---|---|---|
| **A1** | Akurasi global akhir | ↑ |
| **T** | Waktu (simulasi) sampai target akurasi | ↓ |
| **B1** | Ketimpangan akurasi antarklien | ↓ |
| **B3** | Ketimpangan jumlah partisipasi | ↓ |
| **B4q** | Keadilan seleksi versi paper FairFedCS (JFI) | ↑ |

| RM | Uji |
|---|---|
| RM1, RM2 | ANOVA dua arah + η²p, Kruskal–Wallis, Mann–Whitney (Holm) |
| RM3 | ANOVA tiga arah (strategi × α × dataset), urutan strategi, Kendall τ |

- **Caption:** *Tabel 2. Metrik utama dan teknik analisis per rumusan masalah.*
- **Catatan pembicara:** Uji non-parametrik dipakai karena asumsi normalitas ANOVA tidak terpenuhi untuk sebagian metrik.

---

## Slide 5 — Label Skew Terbentuk Sesuai Rancangan

- **Visual:** `02_partition_heatmap.png`
- **Caption:** *Gambar 1. Proporsi label per klien (MNIST, 50 klien). Kiri α = 0,1, kanan α = 1,0.*
- **Isi slide:**
  - α = 0,1: kelas dominan ±65% per klien, rata-rata **4 dari 10 kelas tidak dimiliki**
  - α = 1,0: kelas dominan ±28%, hampir semua kelas dimiliki
- **Catatan pembicara:** Warna gelap terpusat berarti klien hanya punya sedikit kelas. Partisi Dirichlet juga menimbulkan ketimpangan jumlah data (*quantity skew*).

---

## Slide 6 — Akurasi: Strategi Tidak Berpengaruh, Skew Sangat Berpengaruh

- **Visual:** `03_heatmap_A1.png`
- **Caption:** *Gambar 2. Rata-rata akurasi global (5 seed) per strategi dan α.*
- **Isi slide:**
  - Strategi: **tidak signifikan** (MNIST p = 0,42; CIFAR-10 p = 0,82)
  - Label skew: **signifikan, efek sangat besar** (CIFAR-10 η²p = 0,91)
  - CIFAR-10: akurasi turun **17–21 poin** dari α = 1,0 ke α = 0,1
- **Kalimat kunci:** *Akurasi ditentukan tingkat label skew, bukan strategi seleksi.*
- **Catatan pembicara:** MNIST mengalami efek plafon (98–99%), jadi perbedaan strategi lebih terlihat di CIFAR-10.

---

## Slide 7 — Konsistensi Antar Seed

- **Visual:** `04_boxplot_A1.png`
- **Caption:** *Gambar 3. Sebaran akurasi dari 5 seed.*
- **Isi slide (CIFAR-10, α = 0,1):**
  - Oort paling stabil: 53,6–57,3% (std 1,6)
  - FairFedCS paling bervariasi: 46,9–65,7% (std 7,1)
- **Catatan pembicara:** Dugaan penyebab: FairFedCS memilih klien secara deterministik berdasarkan reputasi yang terakumulasi, sehingga perbedaan kecil di awal bisa berujung jauh berbeda. Ini masih hipotesis.

---

## Slide 8 — Oort: Lebih Banyak Ronde, Tapi Lebih Cepat

- **Visual:** `05_A2_rounds_to_target.png` (kiri) + `14_mean_round_duration.png` (kanan)
- **Caption:** *Gambar 4. Kiri: ronde menuju target. Kanan: rata-rata durasi per ronde (simulasi).*
- **Isi slide:**
  - Dalam **ronde**, Oort paling lambat (CIFAR-10 α = 0,5: 74,6 vs Random 65,8)
  - Tetapi tiap ronde Oort jauh lebih singkat (total waktu **38–64% lebih rendah**)
- **Catatan pembicara:** Oort memberi penalti pada klien lambat (*system utility*). Ronde jadi singkat, tetapi kadang melewatkan klien lambat yang datanya berguna.

---

## Slide 9 — Efisiensi Waktu: Oort Tercepat

- **Visual:** `13_time_to_accuracy_cifar10.png`
- **Caption:** *Gambar 5. Akurasi terhadap waktu simulasi kumulatif (rata-rata 5 seed), CIFAR-10.*
- **Isi slide (waktu ke target, detik simulasi):**

| | Random | Oort | FairFedCS |
|---|---|---|---|
| MNIST α = 0,1 | 556 | **174** | 647 |
| CIFAR-10 α = 0,5 | 3.983 | **2.507** | 3.713 |
| CIFAR-10 α = 1,0 | 2.485 | **1.699** | 2.818 |

  - Oort **1,3–3,2× lebih cepat** dari Random, signifikan di 4 dari 5 kondisi
- **Kalimat kunci:** *Keunggulan Oort ada pada efisiensi waktu, sesuai klaim paper Oort (1,2–14,1×).*
- **Catatan pembicara:** Waktu adalah simulasi berdasarkan asumsi kecepatan perangkat. CIFAR-10 α = 0,1 tidak mencapai target 70% untuk semua strategi.

---

## Slide 10 — Fairness Partisipasi

- **Visual:** `08_B3_participation_fairness.png` (+ opsional `16_jfi_selection_fairness.png`)
- **Caption:** *Gambar 6. Ketimpangan partisipasi (B3) per strategi dan α.*
- **Isi slide:**
  - Urutan selalu sama: **Random (paling merata) → FairFedCS → Oort**
  - Efek strategi sangat besar (η²p 0,74 MNIST; 0,91 CIFAR-10)
  - Tetap sama bila diukur dengan metrik paper FairFedCS (B4q)
- **Catatan pembicara:** FairFedCS memang tidak mengejar pemerataan mutlak, tetapi keadilan sebanding reputasi. Oort paling timpang karena batas partisipasi 10× tidak diaktifkan.

---

## Slide 11 — Akurasi vs Fairness: Tidak Ada Trade-off

- **Visual:** `10_scatter_A1_vs_B1.png`
- **Caption:** *Gambar 7. Akurasi global terhadap ketimpangan akurasi antarklien (tiap titik = 1 eksperimen).*
- **Isi slide:**
  - Titik mengelompok menurut **α**, bukan strategi
  - Korelasi A1–B1: **−0,90** (CIFAR-10), **−0,76** (MNIST)
  - Efek strategi pada B1 kecil dan **belum kokoh** (hilang bila dirata-rata 5 ronde terakhir)
- **Kalimat kunci:** *Akurasi dan fairness per-klien tidak saling dikorbankan; keduanya memburuk bersama saat skew berat.*

---

## Slide 12 — RM3: Konsistensi MNIST vs CIFAR-10

- **Visual:** Tabel

| Pola | Interaksi dengan dataset (ANOVA tiga arah) | Urutan strategi sama | Kesimpulan |
|---|---|---|---|
| Pengaruh label skew | — | — | **Konsisten** (τ 0,72–0,94) |
| Akurasi (A1) | p = 0,51 / 0,80 | 0 dari 3 α | Tidak ada bukti inkonsistensi* |
| Fairness per-klien (B1) | p = 0,53 / 0,97 | 1 dari 3 α | Tidak dapat disimpulkan |
| Partisipasi (B3, B4q) | urutan identik | **3 dari 3 α** | **Konsisten** |

- **Caption:** *Tabel 3. Uji konsistensi pola lintas dataset.*
- **Isi slide:** \*Urutan strategi untuk akurasi berbeda karena selisihnya memang tidak signifikan, sehingga urutannya hanya noise.
- **Kalimat kunci:** *Pola pengaruh skew dan pola partisipasi konsisten di kedua dataset.*
- **Catatan pembicara:** "Tidak ada bukti perbedaan pola" tidak sama dengan "pola identik", terutama dengan 5 seed.

---

## Slide 13 — Kesimpulan

- **Visual:** —
- **Isi slide:**
  1. **RM1:** Strategi tidak memengaruhi akurasi; Oort tercepat secara waktu; Random paling merata partisipasinya
  2. **RM2:** Label skew adalah faktor paling dominan; tidak ada trade-off akurasi–fairness per-klien
  3. **RM3:** Pola skew dan partisipasi konsisten di MNIST dan CIFAR-10
- **Kalimat kunci:** *Pilih Oort bila waktu penting dan perangkat beragam; Random bila pemerataan partisipasi penting.*

---

## Slide 14 — Keterbatasan

- **Visual:** —
- **Isi slide:**
  - Waktu = **simulasi** (asumsi distribusi kecepatan perangkat); biaya server tidak dihitung
  - Akurasi per-klien diukur di **data latih lokal**
  - Batas partisipasi Oort **tidak aktif**; inisialisasi reputasi FairFedCS berbeda dari paper
  - **Tanpa label noise** → skenario unggulan FairFedCS tidak diuji
  - 5 seed per kondisi → daya uji terbatas

---

## Cadangan (untuk menjawab pertanyaan)

| Pertanyaan | Gambar / jawaban singkat |
|---|---|
| Kenapa FairFedCS tidak paling adil? | `16_jfi_selection_fairness.png` — fairness-nya proporsional reputasi; tanpa label noise perbedaan kualitas klien kecil |
| Bagaimana pola partisipasi per klien? | `09_participation_pattern.png` — satu klien Oort terpilih 34× (rata-rata 10×) |
| Kurva akurasi per ronde? | `06_accuracy_progression.png` |
| Hasil Pareto? | `15_pareto_cifar10_A1_vs_B1.png` — Random paling sering optimal |
| Kalau tanpa heterogenitas perangkat? | Eksperimen awal: Oort tidak lebih cepat → keunggulannya berasal dari menghindari perangkat lambat |
