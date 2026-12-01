# Warning
- implementasi pada codebase ini dibagi atas 3 yaitu data loader(sekaligus pertisi), running experiment/strategi, dan evaluasi hasil experiment
- Pada kode ini aku mau kamu memperthaanakan proses partisi data/data loadernya, karena aku merasa itu sudah cukup, dan juga datasetnya sudah terbagi (kamu bisa lihat di folder /data)
- yg perlu kamu ubah adalah pada tahap simulasinya (kode strategi seleksi cleunt dan running experimentnya) soalnya pada kode sekarang semua strategynya itu belum berdasarkan pada paper2 yg seharusnya yaitu "FAIRNESS-AWARE CLIENT SELECTION FOR FEDERATED LEARNING" dan "Oort: Efficient Federated Learning via Guided Participant Selection". Selain itu pada tahap evaluasinya juga masih belum sesuai dgn yg ada di proposal jadi tolong bantu sesuaikan juga kode evaluasinya
- pastikan hasil dari expeiment/kode ini bisa menjawab semua pertanayn pada proposal kita 
- setiap ada pembaruan penting tolong berikan updatenya di file ini


# Data final skripsi (per 2026-10-08)

**Hanya `results_system/`** yang dipakai: 90 eksperimen, 50 klien (5/round), 100 round, heterogenitas perangkat, seed 42/123/456/789/1024. Folder `results/` (tanpa heterogenitas) **tidak dipakai lagi**. Step 3a di bawah tidak dijalankan.

Analisis — tidak perlu flag atau edit apa pun, default sudah mengarah ke grid final:
```bash
python experiments/analyze_results.py          # → results_system/analysis_n50/
```
Notebook `notebooks/analysis.ipynb`: langsung **Restart kernel → Run All** (default `RESULTS_SUBDIR='results_system'`, `NUM_CLIENTS=50`). Figure & CSV → `notebooks/figures/results_system_n50/`.

# Evaluasi hasil final vs proposal (2026-10-09)

Sumber: `results_system/analysis_n50/*`, `notebooks/figures/results_system_n50/*`, plus uji Mann-Whitney tambahan untuk time-to-target. Setting: 50 klien, 5 per round, 100 round, heterogenitas perangkat, 5 seed.

**Temuan utama**
- **A1 (akurasi):** efek strategi tidak signifikan (MNIST p=0.42, CIFAR p=0.82). Efek α dominan (CIFAR η²p=0.91). Deskriptif CIFAR α=0.1: Oort 55.6±1.6, FairFedCS 54.7±**7.1** (sangat tidak stabil), Random 52.3±3.4.
- **B1/B2 (fairness per-klien):** efek utama strategi tidak signifikan, tapi **interaksi strategi×α signifikan di CIFAR** (B1 p=0.0014, B2 p=0.019). Polanya bersilangan: di α=0.1 Random paling timpang (B1 0.216 vs Oort 0.179, FairFedCS 0.188); di α=0.5/1.0 Random paling merata. Catatan: versi robust (rata-rata 5 round terakhir) interaksinya tidak signifikan (p=0.13), jadi temuan ini sebagian sensitif terhadap snapshot round terakhir.
- **B3 (partisipasi):** efek strategi sangat signifikan (η²p 0.74 MNIST / 0.91 CIFAR). Urutannya konsisten: Random (~3.2) < FairFedCS (~4.5) < Oort (hingga 8.3). **FairFedCS tidak menghasilkan partisipasi paling merata.**
- **Efisiensi waktu (heterogenitas perangkat):** Oort tercepat & signifikan. Time-to-target CIFAR α=0.5: 2507 s vs Random 3983 / FairFedCS 3713 (~1,5×); MNIST α=0.1: 174 vs 556/647 (~3,2×). Mann-Whitney p≈0.008–0.016, kecuali MNIST α=1.0 (p≈0.1). Total waktu Oort ±40–55% lebih rendah. Oort butuh **lebih banyak round** (CIFAR α=0.5: 74.6 vs 65.8) tapi round-nya jauh lebih singkat. Konsisten dengan klaim paper Oort (1,2×–14,1×).
- **Pareto (A1 vs Gini):** CIFAR α=0.1 → Oort; α=0.5 → Random; α=1.0 → Random (robust: Random+FairFedCS). MNIST α=0.1 → FairFedCS; α=0.5 → Random; α=1.0 → FairFedCS+Random. Threshold FairFedCS **tidak konsisten** antar dataset; di MNIST selisihnya di dalam noise.
- **Asumsi ANOVA:** normalitas residual dilanggar untuk A1/B1/B2 (Shapiro p<0.001). Kruskal-Wallis memberi kesimpulan yang sama, jadi laporkan keduanya.

**Status terhadap proposal:** RM1–RM3 bisa dijawab (jawabannya sebagian besar "tidak berbeda signifikan; α dominan; FairFedCS tidak konsisten optimal"). Tujuan 1–2 tercapai, Tujuan 3 tercapai dalam bentuk panduan bersyarat. Bagian proposal yang perlu direvisi: lihat jawaban chat 2026-10-09 (Batasan, Tabel 1, metrik, metodologi Oort/FairFedCS, definisi fairness, sitasi).

# Prompt analisis hasil (versi terbaru, 2026-10-21 — sudah disesuaikan dengan RM3 baru)

**Perubahan RM3.** RM3 lama: *"Pada kondisi label skew seperti apa (nilai α berapa) fairness-aware selection menjadi strategi yang lebih optimal…, dan apakah threshold tersebut konsisten antara MNIST dan CIFAR-10?"* RM3 baru:

> **RM3:** Apakah pola akurasi global dan fairness per-klien pada strategi seleksi klien (fairness-aware, performance-based, dan random) bersifat konsisten lintas dataset MNIST dan CIFAR-10 sepanjang rentang label skew (α)?

Konsekuensi metodologis: RM3 sekarang menguji **konsistensi pola**, bukan mencari strategi optimal. Pareto frontier tidak lagi menjadi uji utama RM3 (cukup pendukung). Uji utamanya adalah interaksi **dataset** pada ANOVA tiga arah (strategi × α × dataset), yang dibantu analisis kesamaan peringkat antar dataset. Bagian lain yang masih memakai RM3 lama perlu disesuaikan: `skripsi.md`, Bab 2 (Tabel 2.6 dan Langkah 4), serta bagian "Metrik final…" di bawah.

**Uji kelayakan (2026-10-21, dijalankan pada 90 hasil asli; belum masuk pipeline otomatis):**
- ANOVA tiga arah dengan z-score per dataset berjalan tanpa error. A1: strategi × dataset p = 0,505; strategi × α × dataset p = 0,799. B1: strategi × dataset p = 0,530; strategi × α × dataset p = 0,968. Tidak ada bukti bahwa pola strategi berbeda antar dataset.
- Kesamaan peringkat 9 sel (strategi × α) MNIST vs CIFAR-10: A1 Kendall τ = 0,72 (p = 0,006); B1 τ = 0,83 (p = 0,001). Nilai tinggi ini terutama didorong pola α yang sama.
- Urutan strategi per α identik di kedua dataset untuk **B3 dan B4q (3/3 α)**, A_auc (2/3), B1 (1/3), dan A1 (0/3). Karena selisih A1 antarstrategi tidak signifikan, urutan A1 yang berbeda kemungkinan besar noise.

```markdown
Saya sudah menyelesaikan eksperimen skripsi saya: perbandingan strategi seleksi klien (Random, Oort, FairFedCS) pada FedAvg di bawah label skew. Saya akan mempresentasikan hasilnya, tetapi belum menguasai statistik secara mendalam. Bantu saya menyusun analisis dan interpretasi yang **sesuai dengan metode penelitian yang sudah saya tetapkan** dan bisa saya pahami.

## Rumusan masalah (versi final — gunakan ini, abaikan versi lama di dokumen lain)
- **RM1:** Bagaimana pengaruh tiga strategi seleksi klien (random, performance-based, fairness-aware) terhadap akurasi global dan fairness antarklien pada berbagai tingkat label skew?
- **RM2:** Sejauh mana tingkat keparahan label skew memengaruhi trade-off antara akurasi global dan per-client fairness untuk masing-masing strategi, dan apakah pengaruh tersebut signifikan secara statistik?
- **RM3:** Apakah pola akurasi global dan fairness per-klien pada strategi seleksi klien (fairness-aware, performance-based, dan random) bersifat konsisten lintas dataset MNIST dan CIFAR-10 sepanjang rentang label skew (α)?

Catatan: `skripsi.md` dan sebagian `Bab 2 - Draft Hasil - Fayzul Haq.md` masih memuat RM3 versi lama ("threshold α di mana fairness-aware optimal"). **Jangan gunakan RM3 versi lama.** Laporkan bagian dokumen yang perlu disesuaikan.

## Sumber kebenaran (baca dulu, jangan buat definisi sendiri)
1. `Bab 2 - Draft Hasil - Fayzul Haq.md`: metode resmi (metrik, rumus, teknik analisis, batasan), dengan pengecualian RM3 di atas. Jika menurutmu ada metode yang keliru, laporkan sebagai saran terpisah. Jangan diam-diam menggantinya.
2. `current.md`: bagian "Metrik final, validitas, cara analisis & kesimpulan" dan "Glosarium simbol statistik".
3. `skripsi.md`: proposal, untuk Tujuan dan Batasan.
4. `docs/penjelasan_figure_n50.md`: analisis sebelumnya. Gunakan sebagai pembanding, lalu **verifikasi ulang** angkanya; jangan disalin begitu saja.

## Data
- Hasil per eksperimen: `results_system/*_n50/` (`final_metrics.json`, `metrics_per_round.json`, `participation_log.json`, `device_profiles.json`, `config.json`).
- Hasil analisis: `results_system/analysis_n50/` (summary_table, anova_results, pareto_data, pareto_data_robust, fairness_threshold_summary).
- Figure dan CSV notebook: `notebooks/figures/results_system_n50/` (termasuk anova_*.csv, kruskal_wallis.csv, summary_sim_time.csv, summary_jfi.csv, spearman_participation_quality.csv).
- Notebook: `notebooks/analysis.ipynb`. Kode analisis: `experiments/analyze_results.py`, `src/metrics/evaluator.py`. Fungsi `load_all_results()` di `experiments/analyze_results.py` sudah memuat semua metrik termasuk A_auc, B1_lastK, dan B4q.
- Partisi data: `data/partitions/*/alpha*_seed*_n50/partition_info.json`.

## Setting (verifikasi dari `config.json`; jika berbeda, laporkan)
N = 50 klien, m = 5 per ronde, T = 100 ronde, E = 3 local epoch, 2 dataset (MNIST, CIFAR-10), α Dirichlet ∈ {0,1; 0,5; 1,0}, 5 seed (42, 123, 456, 789, 1024), heterogenitas perangkat disimulasikan. Total 90 eksperimen = 45 per dataset, n = 5 per sel (strategi × α × dataset).

## Metrik (daftar terkunci, jangan menambah metrik baru)
| Kode | Peran | Boleh di-ANOVA? |
|---|---|---|
| A1 akurasi global | Utama | Ya |
| A_auc rata-rata akurasi 100 ronde | Pendukung | Ya |
| A2 ronde ke target | Deskriptif | **Tidak** (kosong pada run yang gagal) |
| T waktu simulasi ke target | Utama (efisiensi) | **Tidak** → Mann–Whitney per sel |
| Total waktu simulasi | Pendukung | Ya |
| B1 simpangan baku akurasi antarklien (data latih lokal, ronde terakhir) | Utama | Ya |
| B2 Gini akurasi | Konfirmasi B1 (korelasi ≈ 0,99) | Ya, laporkan sebagai konfirmasi |
| B1_lastK (rata-rata 5 ronde terakhir) | Uji ketahanan B1 | Ya |
| B3 simpangan baku partisipasi | Utama | Ya |
| B4q JFI berbobot kualitas (Shi dkk., 2023, Pers. 15) | Utama | Ya |
| JFI tanpa bobot | **Jangan dilaporkan terpisah** (transformasi B3) | — |

Untuk RM3, "akurasi global" = A1 (pendukung: A_auc) dan "fairness per-klien" = B1 (pendukung: B2, B1_lastK). B3 dan B4q boleh disertakan sebagai pembanding karena merupakan fairness partisipasi, tetapi pisahkan kesimpulannya dari fairness per-klien.

## Langkah 1 — Inventarisasi
- Daftar semua figure dengan urutannya, kelompokkan yang saling terkait, dan petakan setiap kelompok ke RM1, RM2, atau RM3.
- Cek bahwa setiap sel (dataset × strategi × α) memiliki tepat 5 seed. Jika ada yang kurang, laporkan sebelum lanjut.

## Langkah 2 — Penjelasan per figure atau kelompok
Untuk setiap figure/kelompok:
1. Apa yang ditampilkan (sumbu, legenda, setting).
2. Apa yang terbaca, dengan **angka spesifik** dari data, bukan perkiraan visual.
3. Interpretasi: kaitkan dengan mekanisme strategi (rumus di Bab 2) dan label skew.
4. Hubungan dengan figure lain.
5. Satu sampai dua kalimat kunci untuk slide.

## Langkah 3 — Analisis statistik (ikuti urutan ini)

**3.1 Deskriptif.** Rata-rata ± simpangan baku, plus 95% CI berbasis distribusi t dengan df = 4 (t₀,₉₇₅ = 2,776), untuk setiap sel. Sebutkan bahwa CI dengan n = 5 lebar.

**3.2 Two-way ANOVA per dataset (RM1, RM2)** dengan faktor strategi dan α, untuk metrik yang boleh di-ANOVA.
- Laporkan ketiga efek: strategi, α, dan strategi × α.
- Format: F(df1, df2) = …, p = …, η²p = …. Derajat bebas yang benar adalah **F(2, 36)** untuk strategi dan α, serta **F(4, 36)** untuk interaksi. Jika df berbeda, berarti ada data hilang, dan itu harus dilaporkan.
- Gunakan **η²p (partial eta squared)**, bukan η². Interpretasi: 0,01 kecil, 0,06 sedang, 0,14 besar (Cohen, 1988).
- **Jika interaksi signifikan**, efek utama strategi tidak boleh ditafsirkan sendirian. Lanjutkan dengan analisis per α (3.4).

**3.3 Uji asumsi.**
- Shapiro–Wilk pada **residual ANOVA** (bukan data mentah per kelompok).
- Levene untuk homogenitas varians antar kelompok.
- Jika asumsi dilanggar, kesimpulan ANOVA **wajib** dikonfirmasi dengan uji non-parametrik pada 3.4. Laporkan apakah kesimpulannya sama.

**3.4 Uji per sel dan post-hoc (non-parametrik).**
- Kruskal–Wallis untuk efek strategi pada setiap (dataset, α): H(2) = …, p = ….
- Bila signifikan, lakukan uji pasangan **Mann–Whitney U** (Random vs Oort, Random vs FairFedCS, Oort vs FairFedCS) dengan **koreksi Holm** untuk 3 pasangan. Laporkan p mentah dan p terkoreksi.
- Untuk T (waktu ke target): gunakan Mann–Whitney per sel. Sel tempat target tidak tercapai (CIFAR-10 α = 0,1) dilaporkan sebagai "tidak tercapai", bukan diuji.
- Catat: dengan n = 5 per kelompok, p dua sisi terkecil yang mungkin pada Mann–Whitney adalah 0,0079.

**3.5 Ketahanan.** Bandingkan kesimpulan B1 (ronde terakhir) dengan B1_lastK (5 ronde terakhir). Jika kesimpulannya berbeda, nyatakan temuan B1 sebagai "belum kokoh".

**3.6 Uji konsistensi lintas dataset (RM3) — inti RM3.** RM3 menanyakan apakah **pola** strategi × α sama antara MNIST dan CIFAR-10, bukan apakah nilai absolutnya sama. Lakukan tiga analisis berikut untuk A1 dan B1 (utama), serta A_auc, B1_lastK, B3, dan B4q (pendukung):

(a) **ANOVA tiga arah** (strategi × α × dataset) pada data gabungan 90 run, setelah metrik di-**z-score per dataset** (dikurangi rata-rata dataset, dibagi simpangan bakunya).
- Alasan z-score: skala A1 MNIST (±99%) dan CIFAR-10 (±52–73%) sangat berbeda. Tanpa standardisasi, efek dataset akan mendominasi dan interaksi dataset akan mencerminkan perbedaan skala, bukan perbedaan pola.
- Akibat z-score, efek utama dataset otomatis 0 (F = 0, p = 1). Itu bukan temuan; jangan ditafsirkan.
- **Yang menjawab RM3 adalah interaksi dengan dataset:**
  - **strategi × dataset**: apakah efek strategi berbeda antar dataset;
  - **strategi × α × dataset**: apakah pola strategi sepanjang α berbeda antar dataset;
  - α × dataset: apakah pengaruh label skew berbeda antar dataset (pendukung).
- Derajat bebas yang benar: F(2, 72) untuk strategi × dataset dan α × dataset, F(4, 72) untuk strategi × α × dataset. Laporkan F, p, dan η²p.
- Interpretasi: interaksi dataset **tidak signifikan** berarti tidak ada bukti bahwa polanya berbeda antar dataset. **Ini bukan bukti bahwa polanya identik**, terutama dengan n = 5. Gunakan juga η²p: interaksi yang kecil (η²p < 0,06) mendukung konsistensi secara praktis.
- Lakukan pemeriksaan ketahanan: ulangi ANOVA tiga arah dengan transformasi peringkat (*rank*) per dataset alih-alih z-score. Laporkan apakah kesimpulannya sama.

(b) **Kesamaan urutan strategi per α.** Untuk setiap α, bandingkan urutan ketiga strategi (berdasarkan rata-rata) di MNIST dan CIFAR-10, lalu laporkan berapa dari 3 nilai α yang urutannya sama. Hubungkan dengan hasil 3.4: urutan yang berbeda pada metrik yang selisih antarstrateginya tidak signifikan kemungkinan besar noise, bukan inkonsistensi nyata.

(c) **Korelasi peringkat** Kendall τ antara 9 rata-rata sel (strategi × α) MNIST dan 9 sel CIFAR-10. Laporkan τ dan p. Beri catatan bahwa τ dapat tinggi hanya karena pola α yang kuat dan sama; karena itu bandingkan juga dengan (b), yang hanya melihat urutan strategi dalam setiap α.

(d) **Pareto frontier (pendukung, bukan uji utama RM3).** Gunakan `results_system/analysis_n50/fairness_threshold_summary*.csv` dan `pareto_data*.csv` untuk melaporkan apakah strategi Pareto-optimal (A1 vs B2, B1, B3) pada setiap α sama antara MNIST dan CIFAR-10. Beri catatan bila selisih antarstrategi lebih kecil dari simpangan baku antar-seed.

**Jawaban RM3** dirumuskan per metrik, misalnya: "pola X konsisten / tidak konsisten / tidak dapat disimpulkan", dengan menyebut bukti dari (a), (b), dan (c). Bedakan konsistensi **pengaruh α** dari konsistensi **pengaruh strategi**.

**3.7 Tabel ringkas** berisi semua uji di atas. Untuk setiap hasil, tulis satu kalimat makna praktis yang bisa dibawakan saat presentasi, bukan hanya "signifikan" atau "tidak signifikan". Bedakan "tidak signifikan" (tidak ada bukti perbedaan) dari "tidak ada perbedaan".

**Reproduktibilitas.** Untuk setiap uji yang belum ada di notebook (ANOVA tiga arah, uji peringkat, Kendall τ, Mann–Whitney + Holm, CI), **tuliskan skrip/perintah yang kamu jalankan** dan simpan hasilnya sebagai CSV di `notebooks/figures/results_system_n50/`, agar dapat direproduksi.

**Daya uji dan banyak uji.** n = 5 per sel memberi daya uji rendah untuk efek kecil, terutama untuk interaksi. Karena banyak metrik dan sel diuji, hasil dengan p di sekitar 0,05 dibaca sebagai indikasi, bukan bukti kuat.

## Langkah 4 — Glosarium
Definisikan istilah teknis dalam bahasa Indonesia sederhana, **mengambil definisi dan rumus dari Bab 2**, bukan membuat sendiri. Untuk setiap metrik, sebutkan juga letak kodenya (file dan fungsi). Istilah minimal: FedAvg, ronde, client selection, non-IID, label skew, Dirichlet α, quantity skew, ketiga strategi, semua metrik di atas, ANOVA dua arah dan tiga arah, efek utama, interaksi, η²p, p-value, CI, z-score, Kruskal–Wallis, Mann–Whitney, koreksi Holm, Kendall τ, Pareto frontier. Jika definisi di kode dan Bab 2 tidak cocok, **tandai dan tanyakan kepada saya**.

## Langkah 5 — Anomali
1. Tandai hasil yang tidak sesuai harapan di bagian khusus "Anomali".
2. Analisis penyebabnya dari kode dan data. **Penyimpangan yang sudah diketahui** (lihat Bab 2, Subbab 2.5) harus diperiksa lebih dulu sebagai penjelasan:
   - waktu adalah simulasi (asumsi log-normal) dan tidak mencakup biaya server;
   - B1/B2 diukur pada data latih lokal;
   - batas partisipasi Oort (10×) tidak aktif;
   - inisialisasi reputasi FairFedCS a = b = 1 (paper: 0);
   - tidak ada label noise, sehingga skenario unggulan FairFedCS tidak diuji;
   - partisi Dirichlet juga menghasilkan quantity skew;
   - efek plafon MNIST (A1 98–99%), yang dapat membuat pola MNIST tampak "tidak konsisten" dengan CIFAR-10 karena selisihnya hanya noise.
3. Bedakan penyebab yang **terbukti** dari kode/data dan **hipotesis** yang perlu diuji.
4. Sarankan cara verifikasi singkat untuk setiap hipotesis.

## Langkah 6 — Format output
Tulis ke `docs/ANALISIS_HASIL.md` (jangan menimpa file docs lain). Struktur:
1. Ringkasan eksperimen dan 5–7 temuan utama
2. Glosarium
3. Analisis per figure/kelompok
4. Analisis statistik (tabel ringkas + narasi)
5. **Jawaban RM1, RM2, RM3** (masing-masing menyebut metrik dan uji yang mendukungnya)
6. Anomali dan kemungkinan penyebab
7. Keterbatasan penelitian
8. Kesimpulan dan kalimat kunci untuk slide
9. Saran perbaikan metode dan daftar dokumen yang perlu disesuaikan dengan RM3 baru (terpisah dari analisis utama)

Gunakan bahasa Indonesia yang jelas, paragraf dan tabel, dan jelaskan istilah saat pertama kali muncul.

## Aturan penting
- Jangan mengarang angka. Semua angka harus berasal dari file hasil, output notebook, atau perhitungan ulang yang kamu jalankan; sebutkan sumbernya.
- Jangan menambah metrik, uji, atau definisi di luar yang ditetapkan, kecuali sebagai saran terpisah.
- Jika data tidak cukup untuk menjawab sesuatu, katakan dengan jelas.
- Sebelum menulis, tampilkan dulu daftar figure, pemetaannya ke RM, dan rencana strukturnya. Lanjutkan setelah saya setujui.
```

# Metrik final, validitas, cara analisis & kesimpulan (review 2026-10-13)

Dasar: 90 eksperimen di `results_system/` (N=50, m=5, 100 round, heterogenitas perangkat, seed 42/123/456/789/1024), `results_system/analysis_n50/`, dan `notebooks/figures/results_system_n50/`. Semua klaim di bawah sudah dicek ulang dari data.

## A. Daftar metrik & status validitas

Status: **UTAMA** = dipakai untuk menjawab RM · **PENDUKUNG** = memperkuat/menjelaskan, tidak berdiri sendiri · **TIDAK DIPAKAI** = alasan di kolom terakhir.

### A.1 Performa global

| Kode | Nama | Definisi operasional | Mengukur apa | Arah baik | Status | Catatan validitas |
|---|---|---|---|---|---|---|
| **A1** | Global accuracy | Akurasi model global pada **test set terpusat** (10.000 gambar) setelah round terakhir | Kualitas model akhir | ↑ | **UTAMA** | Valid. Test set sama untuk semua strategi. Pada MNIST terjadi efek plafon (98–99%), sehingga daya bedanya rendah |
| **A_auc** | Rata-rata akurasi sepanjang round | Rerata A1 dari round 1–100 | Kecepatan konvergensi dalam **round** | ↑ | **PENDUKUNG** (pengganti A2) | Valid untuk semua 90 run, tidak ada nilai kosong |
| A2 | Rounds-to-target | Round pertama akurasi ≥ target (MNIST 85%, CIFAR 70%) | Kecepatan konvergensi | ↓ | **DESKRIPTIF SAJA** | **Tidak valid untuk uji statistik**: 15/45 run CIFAR (semua α=0,1) tidak mencapai target → nilai kosong yang bias. MNIST α≥0,5 jenuh di round 1–2. Tampilkan deskriptif, jangan di-ANOVA |
| **T** | Time-to-target (simulasi) | Waktu simulasi kumulatif sampai target tercapai; durasi round = klien terpilih terlambat | Efisiensi **waktu** di bawah heterogenitas perangkat | ↓ | **UTAMA** (untuk klaim Oort) | Valid **bersyarat**: bergantung asumsi distribusi kecepatan perangkat (log-normal σ=1). Tidak menghitung biaya komputasi server (Shapley FairFedCS). Kosong pada CIFAR α=0,1 → diuji per sel dengan Mann–Whitney |
| T_total | Total waktu simulasi | Jumlah durasi 100 round | Biaya waktu per run | ↓ | **PENDUKUNG** | Valid (tanpa nilai kosong), boleh di-ANOVA |

### A.2 Fairness akurasi antarklien

| Kode | Nama | Definisi operasional | Mengukur apa | Arah baik | Status | Catatan validitas |
|---|---|---|---|---|---|---|
| **B1** | Std akurasi antarklien | Simpangan baku akurasi model global pada data **latih lokal** ke-50 klien, round terakhir | Pemerataan performa model antarklien | ↓ | **UTAMA** | Valid dengan batasan: (1) dievaluasi di data latih lokal, bukan data uji lokal; (2) snapshot 1 round, sensitif fluktuasi. Nama di kode "accuracy variance" keliru → sebut **simpangan baku** |
| B1_lastK | B1 rata-rata 5 round terakhir | Rerata B1 dari round 96–100 | Sama, versi stabil | ↓ | **PENDUKUNG** (uji ketahanan) | Dipakai untuk mengecek apakah temuan B1 kokoh |
| B2 | Gini akurasi antarklien | Koefisien Gini dari akurasi per klien | Ketimpangan akurasi | ↓ | **PENDUKUNG** | **Redundan dengan B1** (korelasi Spearman 0,99 di kedua dataset). Laporkan sebagai konfirmasi, jangan dihitung sebagai bukti terpisah |

### A.3 Fairness seleksi/partisipasi

| Kode | Nama | Definisi operasional | Mengukur apa | Arah baik | Status | Catatan validitas |
|---|---|---|---|---|---|---|
| **B3** | Std partisipasi | Simpangan baku jumlah kali tiap klien dipilih selama 100 round | Pemerataan **mutlak** kesempatan berpartisipasi | ↓ | **UTAMA** | Valid. Tervalidasi teori: Random ≈ 3,17 vs prediksi Binomial(100; 0,1) = 3,0 |
| B4 | JFI tanpa bobot | Jain's Fairness Index dari jumlah partisipasi | Sama dengan B3, skala 0–1 | ↑ | **TIDAK DIPAKAI terpisah** | **Redundan sempurna dengan B3**: karena rerata partisipasi selalu 10, B4 = 1/(1+(B3/10)²) persis (selisih < 10⁻⁷). Cukup sebut sebagai konversi B3 |
| **B4q** | JFI berbobot kualitas | JFI pada yᵢ/zᵢ, dengan zᵢ = jumlah kelas klien (dinormalisasi ke [0,5;1]) — Pers. 15 paper FairFedCS | Keadilan seleksi **relatif terhadap kualitas klien** (definisi fairness FairFedCS) | ↑ | **UTAMA** (pembanding definisi paper) | Valid sebagai adaptasi: proksi kualitas (jumlah kelas) karena tidak ada label noise. Korelasi dengan B3 −0,92 → mirip tapi tidak identik |
| ρ_q | Spearman partisipasi vs kualitas | Korelasi Spearman antara jumlah partisipasi dan jumlah kelas klien, per run | Apakah strategi memilih klien berkualitas lebih sering | + (untuk FairFedCS) | **PENDUKUNG** (penjelas mekanisme) | Valid, deskriptif |

### A.4 Analisis gabungan

| Analisis | Untuk apa | Status | Catatan |
|---|---|---|---|
| **Two-way ANOVA** (strategi × α, per dataset) + η²p | Signifikansi & besar efek strategi, α, interaksi (RM1, RM2) | **UTAMA** | Normalitas residual dilanggar untuk A1/B1/B2 (Shapiro p<0,03), homogenitas varians dilanggar untuk B3/B4q (Levene p≤0,036) → **wajib** dikonfirmasi uji non-parametrik |
| **Kruskal–Wallis** per (dataset, α) | Konfirmasi non-parametrik efek strategi | **UTAMA** (pendamping ANOVA) | n=5 per kelompok |
| **Mann–Whitney** berpasangan | Uji time-to-target & perbandingan 2 strategi | **UTAMA** untuk T | p minimum yang mungkin dengan n=5: 0,0079 |
| **Pareto frontier** (A1 vs B2/B1/B3) | Strategi dengan keseimbangan terbaik per (dataset, α) (RM3) | **UTAMA, dengan catatan** | Dihitung dari **rerata** tanpa memperhitungkan varians. Pada MNIST selisih akurasi < noise → dominasi tidak bermakna |
| Korelasi antar metrik | Menguji ada/tidaknya trade-off A1–B1 | **PENDUKUNG** | Spearman A1–B1 = −0,90 (CIFAR), −0,76 (MNIST) |

### A.5 Ringkasan: metrik final yang disarankan untuk skripsi

| Peran | Metrik |
|---|---|
| Performa | **A1** (utama), A_auc (konvergensi per round), A2 (deskriptif) |
| Efisiensi waktu | **T** (time-to-target simulasi), T_total |
| Fairness akurasi | **B1** (utama), B2 & B1_lastK (konfirmasi/ketahanan) |
| Fairness partisipasi | **B3** (pemerataan mutlak), **B4q** (definisi paper FairFedCS) |
| Statistik | Two-way ANOVA + η²p, Kruskal–Wallis, Mann–Whitney, Pareto |

Perubahan dari proposal (perlu direvisi di Batasan Penelitian poin 5): proposal hanya menyebut 5 metrik (A1, A2, B1, B2, B3) + Pareto + ANOVA. Yang **ditambahkan**: T (waktu), A_auc, B4q, uji non-parametrik, η²p. Yang **diturunkan statusnya**: A2 (deskriptif saja), B2 (konfirmasi B1).

## B. Cara analisis per rumusan masalah

| RM | Pertanyaan | Metrik | Uji | Figure/tabel |
|---|---|---|---|---|
| **RM1** | Pengaruh strategi terhadap akurasi & fairness | A1, A_auc, B1, B3, B4q, T | Two-way ANOVA (efek strategi) + η²p; Kruskal–Wallis per sel; Mann–Whitney untuk T | Fig 03, 04, 07, 08, 13, 14, 16; `anova_*.csv`, `kruskal_wallis.csv` |
| **RM2** | Pengaruh label skew terhadap trade-off & signifikansinya | A1, B1/B2, B3 vs α; korelasi A1–B1 | Two-way ANOVA (efek α + interaksi) + η²p; Spearman A1–B1 | Fig 01, 02, 03, 07, 10, 11 |
| **RM3** *(versi lama — sudah diganti, lihat bagian "Prompt analisis hasil" di atas)* | Threshold α di mana FairFedCS optimal, konsistensi MNIST vs CIFAR | A1 vs B2 (utama), A1 vs B1, A1 vs B3 | Pareto frontier per (dataset, α), versi snapshot & robust | Fig 15; `fairness_threshold_summary*.csv` |

## C. Kesimpulan sejauh ini

**RM1 — Pengaruh strategi**
1. **Akurasi global (A1): tidak dipengaruhi strategi** (MNIST F=0,89; p=0,419; η²p=0,047 · CIFAR F=0,20; p=0,820; η²p=0,011). Kruskal–Wallis tidak signifikan di keenam sel.
2. **Pemerataan partisipasi (B3): sangat dipengaruhi strategi** (η²p 0,74 MNIST; 0,91 CIFAR; Kruskal–Wallis signifikan di keenam sel). Urutan konsisten **Random (paling merata) < FairFedCS < Oort**.
3. **Fairness versi paper FairFedCS (B4q): urutan tetap** Random ≥ FairFedCS > Oort (η²p 0,70 MNIST; 0,83 CIFAR), tetapi jarak Random–FairFedCS menyempit dan tidak selalu signifikan (CIFAR α=0,5 p=0,42). FairFedCS **satu-satunya** strategi yang memilih klien berkualitas lebih sering (ρ_q +0,25 s/d +0,37; Random/Oort ≈ 0). Mekanisme reputasinya bekerja, tetapi tidak cukup untuk mengungguli Random. Penyebab paling mungkin: tidak ada label noise.
4. **Fairness akurasi (B1): efek strategi tidak signifikan**, tetapi interaksi strategi×α signifikan di CIFAR (p=0,0014): Random paling merata pada α≥0,5, paling timpang pada α=0,1. **Temuan ini tidak kokoh**: hilang pada B1_lastK (p=0,125). Laporkan sebagai indikasi.
5. **Efisiensi waktu (T): Oort unggul signifikan**, 1,5–3,7× lebih cepat mencapai target (Mann–Whitney p 0,008–0,016; kecuali MNIST α=1,0, p≈0,1). Durasi round Oort 45–65% lebih singkat, meski butuh **lebih banyak round**. Ini mereplikasi klaim paper Oort (1,2–14,1×), **bersyarat pada asumsi heterogenitas perangkat**.

**RM2 — Pengaruh label skew**
1. **α adalah faktor paling dominan** pada akurasi dan fairness akurasi (A1 CIFAR η²p=0,91; B1 CIFAR η²p=0,94; semua p<0,001). Dari α=1,0 ke 0,1 akurasi CIFAR turun ±18–21 poin.
2. **Tidak ada trade-off akurasi–fairness akurasi**: A1 dan B1 bergerak searah (Spearman −0,90 CIFAR; −0,76 MNIST). Skew berat sekaligus menurunkan akurasi dan meningkatkan ketimpangan, sesuai mekanisme *client drift* (Wang dkk., 2020).
3. **Trade-off yang nyata hanya antara akurasi dan fairness partisipasi**, dan hanya pada CIFAR α=0,1 (ketiga strategi di Pareto frontier A1 vs B3).
4. Pengaruh α terhadap B3 kecil dibanding pengaruh strategi, kecuali pada Oort (B3 memburuk tajam di α=0,1).

**RM3 — Threshold FairFedCS** *(menjawab RM3 versi lama; RM3 sudah diganti menjadi pertanyaan konsistensi lintas dataset — lihat bagian "Prompt analisis hasil" di atas)*
1. **Tidak ditemukan threshold α yang konsisten.** Pada Pareto A1 vs B2: FairFedCS optimal di MNIST α=0,1 dan α=1,0, **tidak pernah** di CIFAR (kecuali α=1,0 versi robust).
2. Dominasi di MNIST berada dalam rentang noise (selisih akurasi ±0,05 poin < std antar-seed), jadi tidak bermakna kuat.
3. Panduan praktis yang didukung data (Tujuan 3, dalam bentuk bersyarat):
   - perangkat heterogen & waktu penting → **Oort**;
   - pemerataan partisipasi / baseline stabil → **Random**;
   - FairFedCS **tidak terbukti unggul** pada setting tanpa label noise, dan biaya komputasi servernya tertinggi (32 evaluasi Shapley/round).

**Kesimpulan umum (satu kalimat):** di bawah label skew, akurasi dan fairness akurasi ditentukan oleh tingkat skew, bukan strategi seleksi; strategi hanya membedakan pola partisipasi (Random paling merata, Oort paling terkonsentrasi) dan efisiensi waktu (Oort tercepat bila perangkat heterogen); FairFedCS memilih klien berkualitas lebih sering, tetapi keunggulannya tidak terlihat tanpa label noise.

## D. Batasan yang wajib disebutkan bersama kesimpulan

1. Waktu = **waktu simulasi** dengan asumsi distribusi kecepatan perangkat; biaya server tidak dimodelkan.
2. B1/B2 diukur di **data latih lokal**, snapshot round terakhir.
3. **Batas partisipasi Oort (10×) tidak aktif** → B3/B4q Oort lebih buruk dari yang mungkin terjadi pada Oort versi paper.
4. **Tidak ada label noise** → skenario unggulan FairFedCS tidak diuji; kualitas klien diproksikan dengan jumlah kelas.
5. Partisi Dirichlet juga menghasilkan **quantity skew**; efek "label skew" adalah efek gabungan.
6. n=5 per sel, asumsi ANOVA dilanggar (dikompensasi uji non-parametrik), tanpa koreksi perbandingan ganda.
7. Satu konfigurasi skala (N=50, m=5); tidak menguji N/m lain.

# Glosarium simbol statistik (untuk membaca hasil ANOVA & uji lain)

Contoh dari hasil A1 MNIST: **F = 0,89; p = 0,419; η²p = 0,047**.

## Ringkasan simbol

| Simbol | Nama | Arti singkat | Cara membaca |
|---|---|---|---|
| **n** | Ukuran sampel | Jumlah ulangan (eksperimen) per kelompok/sel | Di sini **n = 5** (5 seed) per kombinasi strategi × α × dataset |
| **N** | Jumlah klien | *Bukan* simbol statistik; jumlah klien FL | N = 50 |
| **F** | Statistik F | Rasio variasi **antar** kelompok terhadap variasi **dalam** kelompok | F ≈ 1 → perbedaan antar kelompok seukuran noise; F jauh > 1 → perbedaan antar kelompok jauh melebihi noise |
| **p** | *p-value* | Peluang memperoleh perbedaan sebesar ini (atau lebih) **jika sebenarnya tidak ada efek** | p < 0,05 → **signifikan** (efek kemungkinan nyata); p ≥ 0,05 → tidak signifikan |
| **η²p** | *Partial eta squared* | **Besar efek**: proporsi variasi data yang dijelaskan oleh faktor tersebut | 0,01 kecil · 0,06 sedang · ≥ 0,14 besar (Cohen, 1988) |
| **H** | Statistik Kruskal–Wallis | "Versi F" untuk uji non-parametrik (berbasis peringkat) | Makin besar → makin berbeda; baca bersama p |
| **U** | Statistik Mann–Whitney | Uji non-parametrik untuk membandingkan **dua** kelompok | Baca bersama p |
| **α (alpha)** | Konsentrasi Dirichlet | *Bukan* taraf signifikansi di dokumen ini, tetapi **tingkat label skew** | α kecil = skew berat |
| **σ (sigma)** | — | Dua arti di proyek ini: (1) σ = 0,6 di FairFedCS = bobot reputasi dalam CSI; (2) σ = 1 di model perangkat = sebaran distribusi log-normal | Lihat konteks |
| **±** / std | Simpangan baku | Seberapa jauh hasil 5 seed menyebar dari reratanya | Makin kecil = makin konsisten |

> Catatan: di dokumen ini **α selalu berarti parameter Dirichlet**. Batas signifikansi ditulis langsung sebagai "p < 0,05" supaya tidak tertukar.

## Penjelasan lebih rinci

**1. F (statistik F, dari ANOVA)**
ANOVA membandingkan dua sumber variasi:
- variasi **antar kelompok**, misalnya perbedaan rerata akurasi Random vs Oort vs FairFedCS;
- variasi **dalam kelompok**, yaitu perbedaan antar-seed pada strategi yang sama (noise).

F = (variasi antar kelompok) ÷ (variasi dalam kelompok).
- **F = 0,89** (efek strategi pada A1 MNIST): perbedaan antarstrategi **lebih kecil** daripada perbedaan antar-seed. Dengan kata lain, strategi tidak membuat perbedaan yang melebihi noise.
- **F = 189,6** (efek α pada A1 CIFAR-10): perbedaan antar tingkat skew sekitar 190 kali lebih besar daripada noise, sehingga efeknya sangat kuat.

**2. p (*p-value*)**
p menjawab: "Kalau sebenarnya strategi **tidak** berpengaruh sama sekali, seberapa mungkin kita tetap melihat perbedaan sebesar ini hanya karena kebetulan?"
- **p = 0,419** → peluangnya 41,9%. Perbedaan seperti itu sangat wajar muncul karena kebetulan, jadi **tidak signifikan**.
- **p < 0,001** → peluangnya di bawah 0,1%, sangat kecil untuk kebetulan, jadi **signifikan**.
- Batas yang dipakai: **p < 0,05**.
- Kesalahan umum: p **bukan** peluang hipotesis benar, dan p kecil **tidak** berarti efeknya besar. Untuk besar efek, lihat η²p.

**3. η²p (*partial eta squared*, besar efek)**
η²p menjawab: "Seberapa **besar** pengaruh faktor ini?" Nilainya 0–1 dan bisa dibaca sebagai persentase variasi yang dijelaskan faktor tersebut.
- **η²p = 0,047** (strategi → A1 MNIST): strategi hanya menjelaskan ±4,7% variasi akurasi. Efeknya kecil.
- **η²p = 0,913** (α → A1 CIFAR-10): label skew menjelaskan ±91% variasi akurasi. Efeknya sangat besar.
- **η²p = 0,910** (strategi → B3 CIFAR-10): strategi menjelaskan ±91% variasi pemerataan partisipasi. Efeknya sangat besar.
- Kata *partial* berarti dihitung setelah efek faktor lain dalam model (α dan interaksi) dipisahkan.

**4. Kenapa harus melihat p DAN η²p bersama-sama**
| p | η²p | Artinya |
|---|---|---|
| < 0,05 | besar | Efek nyata **dan** penting → temuan kuat (contoh: α → A1; strategi → B3) |
| < 0,05 | kecil | Efek nyata tapi kecil secara praktis (contoh: strategi → A1 robust MNIST, selisih < 0,4 poin) |
| ≥ 0,05 | kecil | Tidak ada bukti efek (contoh: strategi → A1 MNIST, p = 0,419; η²p = 0,047) |
| ≥ 0,05 | sedang/besar | Mungkin ada efek, tapi data kurang (n terlalu kecil) untuk memastikannya |

**5. Efek utama vs interaksi (istilah di tabel ANOVA)**
- **Efek utama strategi:** apakah strategi berpengaruh *secara rata-rata* di semua α.
- **Efek utama α:** apakah tingkat skew berpengaruh *secara rata-rata* di semua strategi.
- **Interaksi strategi × α:** apakah **strategi terbaik berubah tergantung α**. Contoh: B1 CIFAR-10, di mana Random paling merata pada α = 0,5–1,0 tetapi paling timpang pada α = 0,1 (interaksi p = 0,0014).

**6. Uji asumsi & uji non-parametrik**
- **Shapiro–Wilk** (kolom "Normalitas resid."): menguji apakah residual berdistribusi normal. p < 0,05 berarti **tidak normal**, sehingga asumsi ANOVA dilanggar.
- **Levene**: menguji apakah varians antar kelompok sama. p < 0,05 berarti varians **tidak sama**.
- **Kruskal–Wallis (H)** dan **Mann–Whitney (U)**: uji berbasis peringkat yang **tidak** membutuhkan asumsi normalitas. Dipakai untuk mengonfirmasi ANOVA ketika asumsinya dilanggar. Kalau kesimpulannya sama dengan ANOVA, hasilnya robust.

**Contoh kalimat untuk skripsi:**
> "Two-way ANOVA menunjukkan bahwa strategi seleksi tidak berpengaruh signifikan terhadap akurasi global pada MNIST (F = 0,89; p = 0,419; η²p = 0,047), sedangkan tingkat label skew berpengaruh signifikan dengan efek besar (F = 13,07; p < 0,001; η²p = 0,421)."

Referensi ambang besar efek: Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.). Lawrence Erlbaum.

# Tutorial: Up-scaling eksperimen (N=50 klien) — partisi → run → analisis

> Ditulis 2026-10-05. Kode untuk skala N≠10 sudah siap (lihat Refactor Log 2026-10-05 di bawah). Data & hasil 10 klien **tidak tersentuh**: semua artefak N=50 memakai akhiran `_n50`.

**Konfigurasi yang disarankan:** 50 klien, 5 per round (10%), 100 round, 3 local epoch, seed 42/123/456/789/1024, α 0.1/0.5/1.0. Dengan 100 round, tiap klien rata-rata dipilih 10×, sama dengan grid 10 klien × 20 round. Exact Shapley tetap dipakai (m=5 → 32 evaluasi/round).

Semua perintah dijalankan dari root project, dengan venv aktif (`source venv/bin/activate`).

### Step 0 — Persiapan (sekali saja)
1. Tarik kode terbaru ke komputer lab (`git pull`). Pastikan file-file ini ada: `src/strategies/client_ids.py`, `src/system/device_model.py`, dan argumen `num_clients` di `src/data/partitioner.py::_get_partition_dir`.
2. **Cek ruang disk.** Satu partisi = ±590 MB (CIFAR-10) / ±190 MB (MNIST), untuk N berapa pun (total data sama, hanya dibagi lebih banyak file). 5 seed × 3 α × 2 dataset ≈ **12 GB**. Hanya CIFAR-10 ≈ **9 GB**. Cek dengan `df -h .`. Laptop ini tinggal ±3 GB kosong, jadi **jalankan di komputer lab**.
3. Jalankan test: `python -m pytest tests -q` (harus 47 passed).

### Step 1 — Generate partisi 50 klien
```bash
python experiments/prepare_data.py --num_clients 50 \
    --datasets cifar10 mnist --seeds 42 123 456 789 1024
```
- Hasil: `data/partitions/<dataset>/alpha01_seed42_n50/` dst (`client_0.pt` … `client_49.pt` + `partition_info.json`). Folder lama tanpa `_n50` tetap utuh.
- ±20 detik per partisi (30 partisi ≈ 10 menit).
- Catatan α=0.1: beberapa klien hanya dapat sangat sedikit data (uji coba CIFAR-10 α=0.1 seed 42: klien terkecil 2 sampel). Ini konsekuensi wajar Dirichlet dengan N besar; tulis di Batasan Penelitian. Tidak ada klien dengan 0 sampel di 5 seed yang disarankan (sudah disimulasikan).
- Cek ulang tanpa generate: tambahkan `--verify_only`.

### Step 2 — Validasi sebelum batch
```bash
python experiments/validate.py --datasets cifar10 mnist \
    --num_clients 50 --clients_per_round 5 --seeds 42 123 456 789 1024
```
Level 4 menjalankan 1 round × 3 strategi pada N=50 (hasil di `results/_validation/`, boleh dihapus). Semua harus PASS. Untuk cek cepat tanpa pipeline, tambahkan `--skip_pipeline`.

### Step 3 — Jalankan eksperimen
**3a. Tanpa heterogenitas perangkat** (pembanding langsung dengan grid 10 klien):
```bash
python experiments/run_batch.py --num_clients 50 --clients_per_round 5 --rounds 100 \
    --seeds 42 123 456 789 1024 --skip_existing
```
→ hasil di `results/<strategy>_<dataset>_a<α>_s<seed>_n50/`

**3b. Dengan heterogenitas perangkat:**
```bash
python experiments/run_batch.py --num_clients 50 --clients_per_round 5 --rounds 100 \
    --seeds 42 123 456 789 1024 --system_hetero --skip_existing
```
→ hasil di `results_system/..._n50/`

Tips:
- Total 90 eksperimen per mode (3 strategi × 2 dataset × 3 α × 5 seed). Bisa dicicil per strategi/dataset dengan `--strategies fairness --datasets cifar10`, dst. Kalau terputus, jalankan ulang perintah yang sama; `--skip_existing` melewati yang sudah selesai.
- Cek daftar dulu tanpa menjalankan: tambahkan `--dry_run`.
- Estimasi waktu nyata kasar (CPU, dari grid lama ×5 karena round 5×): Random ±25–40 mnt, Oort ±35–50 mnt, FairFedCS ±2,5–3 jam per eksperimen. FairFedCS paling dominan, jadi jalankan semalaman. Ukur dari 1–2 eksperimen pertama lalu sesuaikan.
- Pacer Oort tetap W=5 round (`OORT_PACER_WINDOW` di `run_single.py`). Dengan 100 round, nilai W=20 sesuai paper juga masuk akal; kalau mau diganti, putuskan **sebelum** batch dijalankan dan catat di metodologi.

### Step 4 — Analisis lintas eksperimen
```bash
python experiments/analyze_results.py      # default: --results_dir results_system --num_clients 50
# set hasil lain, mis.: --results_dir results --num_clients 10
```
Output: `results/analysis_n50/` dan `results_system/analysis_n50/` (summary, Pareto, ANOVA, threshold; versi heterogen juga berisi metrik waktu simulasi). `--num_clients` **wajib**, karena folder `results/` berisi campuran 10 dan 50 klien; tanpa flag ini script akan berhenti dengan pesan error, bukan diam-diam mencampur.

### Step 5 — Notebook
Default cell setup (`# ── Style konsisten`) sudah grid final, jadi langsung **Restart kernel → Run All**:
```python
RESULTS_SUBDIR = 'results_system'
NUM_CLIENTS    = 50
```
- Seed, jumlah round, dan klien/round dibaca otomatis dari `final_metrics.json`. Cek output cell load: harus `Loaded : 90 eksperimen ... (N=50)`, `Config : 5 klien/round | 100 round | seeds=[42, 123, 456, 789, 1024]`, `Missing : 0`.
- Figure & CSV tersimpan di `notebooks/figures/results_n50/` atau `results_system_n50/`.
- Partisi N=50 harus ada di mesin yang menjalankan notebook untuk section 1 (visualisasi partisi). Kalau tidak ada, section itu dilewati otomatis; section lain tetap jalan.

### Ringkasan lokasi artefak
| | 10 klien (lama) | 50 klien (baru) |
|---|---|---|
| Partisi | `data/partitions/<ds>/alpha01_seed42/` | `data/partitions/<ds>/alpha01_seed42_n50/` |
| Hasil homogen | `results/random_cifar10_a0.1_s42/` | `results/random_cifar10_a0.1_s42_n50/` |
| Hasil heterogen | `results_system/random_cifar10_a0.1_s42/` | `results_system/random_cifar10_a0.1_s42_n50/` |
| Analisis | `results*/analysis/` | `results*/analysis_n50/` |


# Refactor Log:

## 2026-10-12 — Metrik B4: Jain's Fairness Index (metrik evaluasi paper FairFedCS)

Alasan: B3 (std partisipasi) mengukur pemerataan mutlak, sedangkan FairFedCS mengejar keadilan **relatif terhadap kualitas klien** dan dievaluasi paper-nya dengan JFI berbobot (Shi dkk. 2023, Pers. 15).

- `src/metrics/evaluator.py`: `compute_jain_fairness_index()` (opsional berbobot kualitas) + `client_quality_from_partition()` (z_i = jumlah kelas, min-max ke [0,5;1], mengikuti protokol paper tanpa label noise).
- `experiments/analyze_results.py`: kolom `B4_jfi` dan `B4_jfi_quality` di summary dan ANOVA. Versi berbobot butuh `partition_info.json`; kalau partisi tidak ada, nilainya NaN dan ANOVA-nya dilewati.
- `notebooks/analysis.ipynb`: kolom `B4`/`B4_q` di cell load dan ANOVA; **section 12 baru** (Figure `16_jfi_selection_fairness.png`, `summary_jfi.csv`, korelasi Spearman partisipasi vs kualitas → `spearman_participation_quality.csv`).
- `tests/test_system_heterogeneity.py`: +5 test JFI. Total **52/52 pass**. Notebook 0 error pada 90 hasil asli.
- `docs/penjelasan_figure_n50.md`: bagian 15b (Figure 16), sintesis RM1, anomali #9, dan jawaban pertanyaan dosen diperbarui.

**Hasil:** urutan tetap Random ≥ FairFedCS > Oort pada JFI berbobot; jarak Random–FairFedCS menyempit (beberapa sel tidak signifikan). FairFedCS satu-satunya strategi yang partisipasinya berkorelasi positif dengan kualitas klien (ρ ≈ +0,25 s/d +0,37), Random/Oort ρ ≈ 0.

## 2026-10-08 — Grid final = `results_system/` (N=50); `results/` tidak dipakai

- `experiments/analyze_results.py`: default `--results_dir results_system --num_clients 50` (sebelumnya `results`, semua skala). Dijalankan pada 90 hasil asli → `results_system/analysis_n50/` (summary, Pareto, robust Pareto, ANOVA, threshold).
- `notebooks/analysis.ipynb`: default `RESULTS_SUBDIR='results_system'`, `NUM_CLIENTS=50`; header notebook diperbarui. Dijalankan tanpa edit: 0 error, 90 termuat.
- Kode untuk set hasil lain tetap berfungsi lewat flag/variabel (tidak ada yang dihapus).

## 2026-10-08 — Fix error cell load notebook (`'DataFrame' object has no attribute 'dataset'`)

Penyebab: notebook yang dijalankan di komputer lab menyusun daftar eksperimen tanpa akhiran `_n50` (loader versi lama, belum memakai `NUM_CLIENTS`), sehingga 0 hasil termuat. `df` kosong lalu crash di `df.dataset`. Folder hasil juga bernama `results_system-n-20`, bukan `results_system`.

Perbaikan loader (`# ── Load semua hasil eksperimen`):
- Jumlah klien tiap run dideteksi berurutan dari `final_metrics.json` → `config.json` → akhiran nama folder `_n<N>` → default 10. Run tetap terbaca walau salah satu file tidak mencatat `num_clients`.
- Kalau 0 hasil termuat, cell mencetak **diagnosis**: folder ada/tidak, jumlah subfolder & `final_metrics.json`, `num_clients` yang terdeteksi, dan daftar folder `results*` di root. Setelah itu baru berhenti dengan pesan jelas, bukan `AttributeError`.

Verifikasi: notebook dijalankan pada **90 hasil asli N=50 heterogen** (`results_system/`, disalin dari lab) — 0 error, `Loaded 90 (N=50)`, `100 round`, `seeds=[42,123,456,789,1024]`, `Missing 0`, 24 figure/CSV di `notebooks/figures/results_system_n50/`. Juga diuji pada folder bernama `results_system-n-20`, run tanpa `num_clients`, dan N salah (memunculkan diagnosis).

Tambahan: deteksi `ROOT` notebook sebelumnya mensyaratkan folder `results/` ada. Kalau hanya ada `results_system/`, ROOT bisa salah sehingga 0 hasil termuat. Sekarang ROOT dideteksi dari `src/` + `experiments/`. Cell pertama juga mencetak daftar semua folder `results*` beserta jumlah eksperimennya. Diuji dengan hanya `results_system/` (tanpa `results/`): 0 error, 90 termuat.

Lokasi hasil yang diharapkan (tidak perlu dipindah): `<root>/results/` (homogen) dan `<root>/results_system/` (heterogen), dengan subfolder `<strategy>_<dataset>_a<α>_s<seed>[_n<N>]`.

Catatan: di laptop, folder `results/` saat ini **kosong** (54 hasil 10-klien tidak ada di disk, tapi masih aman di git commit `68e6d60`; pulihkan dengan `git checkout -- results/`).

## 2026-10-08 — Deep check pipeline analisis untuk hasil N=50 (sebelum batch 90 eksperimen selesai)

**Kesimpulan: siap**, setelah perbaikan di bawah. Diverifikasi dengan hasil sintetis N=50 (format file persis sama dengan output `run_single.py`; nilai acak, hanya untuk menguji kode).

Masalah yang ditemukan & diperbaiki:
1. `notebooks/analysis.ipynb` **tidak bisa** membaca hasil N=50 (folder `_n50`, seed 3 hardcode, partisi diasumsikan 10 klien). Diperbaiki:
   - Saklar `NUM_CLIENTS` (+ `SEEDS_EXPECTED` opsional). Hasil dipindai langsung dari folder & disaring berdasarkan `num_clients` di `final_metrics.json`. Seed, round, dan klien/round terdeteksi otomatis. Ada peringatan kalau konfigurasi tercampur.
   - Section 1 (partisi): membaca folder partisi sesuai N. 1A menampilkan 10 klien pertama, heatmap 1B menampilkan semua klien, 1C ditambah `min_samples`.
   - Label "3 seeds" / "20 rounds" / tabel konfigurasi / seed=42 tetap → dinamis.
   - 4C (participation per klien): klien yang tidak pernah terpilih kini tampil sebagai 0. Sebelumnya hilang dari grafik, padahal kasus ini mungkin terjadi di N=50.
   - ANOVA (section 9) ditulis ulang: A2 dikeluarkan dari ANOVA (run yang gagal mencapai target menjadi NaN, sehingga desain tidak seimbang dan bias). Ditambah effect size η²p, uji asumsi (Shapiro residual + Levene), uji non-parametrik Kruskal-Wallis per (dataset, α), dan ekspor CSV. Cell debug `df.info()` dan cell kosong dihapus.
   - Plot Pareto (10) sekarang disimpan ke file (`15_pareto_*.png`); sebelumnya hanya ditampilkan.
2. `experiments/analyze_results.py`: kolom metrik dikonversi ke numerik saat load. Kalau semua run di satu sel tidak mencapai target, `A2` bertipe object dan bisa crash.

Verifikasi (semua 0 error): notebook × 3 skenario (N=10 hasil asli; N=50 homogen dan N=50 heterogen pada folder campuran 10+50 klien), `analyze_results.py` × 4 skenario (termasuk menolak folder campuran tanpa `--num_clients`). Figure N=50 dicek visual (participation 50 batang, heatmap 50 baris, kurva 100 round).

Belum terverifikasi: smoke test run sungguhan N=50 di laptop terputus 2× (disk laptop 98% penuh, Ray memberi peringatan). Run 1 round N=50 sempat berjalan normal (akurasi round 1 = 38%). Batch di komputer lab yang sedang berjalan adalah verifikasi sebenarnya.

## 2026-10-05 — Dukungan skala N≠10 (persiapan up-scaling)

- `src/data/partitioner.py`: `_get_partition_dir`, `check_partition_exists`, `create_dirichlet_partition`, `load_partition_info` menerima `num_clients`. Untuk N=10 nama folder **tetap sama** (`alpha01_seed42`). Untuk N lain diberi akhiran `_n<N>`. **Logika partisi Dirichlet tidak diubah sama sekali.** Diverifikasi: algoritma yang sama mereproduksi persis jumlah sampel partisi 10-klien yang tersimpan.
- `src/data/loader.py`, `src/client/fl_client.py`: meneruskan `num_clients` agar klien memuat folder partisi yang benar.
- `experiments/run_single.py`: helper `make_experiment_id()`, dengan akhiran `_n<N>` untuk N≠10. `final_metrics.json` kini mencatat `num_clients`, `clients_per_round`, `num_rounds`.
- `experiments/run_batch.py`: memakai `make_experiment_id`, jadi `--skip_existing` mengenali hasil per skala.
- `experiments/validate.py`: argumen `--num_clients`, `--clients_per_round`, `--seeds`.
- `experiments/analyze_results.py`: argumen `--num_clients`, menolak mencampur skala berbeda, output default `analysis_n<N>/`.
- Verifikasi: 47/47 test pass, `validate.py --skip_pipeline` (N=10) pass, `analyze_results.py` pada grid 10 klien tetap jalan. Uji coba partisi N=50 (CIFAR-10 α=0.1 seed 42) berhasil, dan partisi 10 klien di folder lama tidak berubah. Smoke test run 50 klien **terputus di tengah** karena sesi berakhir dan disk laptop hampir penuh (Ray memperingatkan >95% terpakai), jadi **belum terverifikasi**. Jalankan Step 2 (`validate.py` Level 4) di komputer lab sebelum batch.
- Partisi uji `data/partitions/cifar10/alpha01_seed42_n50/` (587 MB) masih ada di laptop; aman dihapus atau dipakai ulang.

## 2026-10-05 — Notebook disesuaikan untuk hasil heterogenitas perangkat (`results_system/`)

User sudah menjalankan 54 eksperimen `--system_hetero` di komputer lab, plus `analyze_results.py`.

Perubahan `notebooks/analysis.ipynb`:
- Cell setup: saklar **`RESULTS_SUBDIR`** (`'results'` / `'results_system'`). Figure & CSV ditulis ke `notebooks/figures/<RESULTS_SUBDIR>/`, jadi kedua set hasil tidak saling menimpa. (Figure lama di `notebooks/figures/*.png` dibiarkan; versi barunya ada di `figures/results/`.)
- Cell load: membaca `sim_total_time_seconds`, `A2_time_to_target_seconds`, `sim_cumulative_time`, `system_hetero`.
- Section **11 baru** (otomatis dilewati untuk `results/`): 11A tabel time-to-target & total waktu simulasi (+ `summary_sim_time.csv`), 11B kurva time-to-accuracy (akurasi vs waktu simulasi kumulatif), 11C rata-rata durasi round + ANOVA total waktu simulasi.

Verifikasi: notebook dieksekusi headless dua kali, **0 error** di kedua mode: (1) `results/` asli, (2) fixture `results_system/` tiruan, yaitu metrik waktu yang dihitung ulang dari participation log lama + device model. Fixture hanya untuk uji kode; angkanya bukan hasil eksperimen. Notebook yang disimpan adalah hasil eksekusi mode `results/`.

## 2026-10-03 — Opsi C: heterogenitas perangkat tersimulasi + Oort system utility (kode siap, batch BELUM dijalankan)

Setelah bimbingan: opsi A (sudah selesai 2026-09-29) dan C dikerjakan, opsi B (N=50) ditunda.

**File baru/diubah:**
- `src/system/device_model.py` (baru): tiap klien diberi `compute_speed` (sampel/detik, log-normal median 200, σ=1) dan `bandwidth` (MB/s, log-normal median 5, σ=1). Diacak dengan seed+10000, sehingga independen dari partisi data dan tidak berkorelasi dengan label skew. Durasi klien `t_i = |B_i|·E/speed_i + 2·model_MB/bandwidth_i`. Durasi round = klien terpilih paling lambat (FedAvg sinkron). Pendekatan ini mengikuti metodologi Oort sendiri, yang juga mengemulasi runtime perangkat (§7.1, trace AI Benchmark/MobiPerf); spread ~±1 orde besaran sesuai Fig. 2 paper.
- `src/strategies/performance_strategy.py`: bila diberi `device_model`, Oort memakai Eq. 1 penuh: `Util(i) = (U(i)+staleness)·(T/t_i)^α` jika `t_i>T`, dengan α=2. **Pacer** (Alg. 1 baris 7–8): jika utilitas statistik W round terakhir < W round sebelumnya, T dinaikkan. T dinyatakan sebagai persentil durasi klien (awal 30, Δ=+5 poin), mengikuti implementasi resmi Oort di FedScale. W=5 (paper W=20 untuk ratusan round; pacer baru bisa aktif setelah 2W round). **Exploration** memakai SampleBySpeed (peluang ∝ 1/t_i). Tanpa `device_model`, perilakunya identik dengan versi lama.
- `experiments/run_single.py` & `run_batch.py`: flag `--system_hetero`. Hasilnya ke folder **`results_system/`** (terpisah, tidak menimpa `results/`). Output tambahan: `device_profiles.json`, `sim_round_durations`, `sim_total_time_seconds`, **`A2_time_to_target_seconds`** (waktu simulasi sampai target akurasi). Random & FairFedCS tetap tidak memakai info kecepatan (sesuai algoritmanya), tapi waktu simulasi mereka tetap dicatat agar bisa dibandingkan.
- `experiments/analyze_results.py`: membaca `sim_total_time_seconds` & `A2_time_to_target_seconds` (summary) + ANOVA untuk `sim_total_time_seconds`. Pakai `--results_dir results_system`.
- `tests/test_system_heterogeneity.py` (baru): 16 test (device model deterministik & independen dari data, rumus durasi, penalti straggler, pacer, SampleBySpeed, metrik waktu simulasi). Total **47/47 test pass**.

**Bug yang ditemukan & diperbaiki saat implementasi — memengaruhi Oort di grid 54 eksperimen lama:**
Di Flower 1.32, `ClientProxy.cid` adalah *node id acak 64-bit*, bukan nomor partisi data. Ketiga strategi memetakan cid → index dengan mengurutkan cid, sehingga "klien 3" di strategi **bukan** klien yang memegang `client_3.pt` (urutannya acak per run). Fix: `src/strategies/client_ids.py`, memetakan via `proxy.partition_id`.
- Dampak ke hasil lama: **Oort** memakai `client_num_samples[index]` (|B_i| di U(i)), jadi pada grid lama |B_i| tertukar antar klien. Utility Oort memakai jumlah sampel klien yang salah. Komponen loss-nya tetap benar karena loss & seleksi memakai index yang sama.
- **Random**: tidak berdampak pada seleksi; hanya label log/participation_count yang permutasi (B3 tidak berubah karena std invarian terhadap permutasi).
- **FairFedCS**: tidak berdampak. Reputasi/antrean/Shapley hanya memakai index yang konsisten dalam 1 run dan tidak memakai metadata partisi; hanya label klien di log yang tidak cocok dengan nomor file partisi.
- Rekomendasi: jalankan ulang 18 eksperimen Oort pada grid lama (`run_batch.py --strategies performance`, setelah folder lama dipindah) agar U(i) benar. Belum dikerjakan — butuh keputusan user.

**Smoke test** (MNIST α=0.1, 2 round, 1 epoch, `--system_hetero`): random & performance jalan tanpa error. Durasi round & `device_profiles.json` tersimpan, dan `analyze_results.py --results_dir` bisa membaca hasilnya. Contoh: waktu simulasi 2 round Oort 83s vs Random 109s.

**Cara menjalankan (belum dijalankan):**
```
python experiments/run_batch.py --system_hetero --skip_existing
python experiments/analyze_results.py --results_dir results_system
```
Estimasi waktu nyata ~ sama dengan grid lama (simulasi waktu tidak menambah komputasi): ±16 jam untuk 54 eksperimen, didominasi FairFedCS.

## 2026-09-28 — Rangkuman hasil 54 eksperimen & jawaban Rumusan Masalah

Sumber: `results/analysis/{summary_table.csv, anova_results.json, pareto_data.csv, fairness_threshold_summary.csv}` + `accuracy_history` tiap run. Setup: N=10 klien, m=5/round, 20 round, 3 local epoch, 3 seed per sel (n=3). Semua angka = rata-rata 3 seed.

### Tabel ringkas (mean)

| Dataset | α | Strategi | A1 Akurasi (%) | A2 Round→target | B1 Std akurasi | B2 Gini | B3 Std partisipasi |
|---|---|---|---|---|---|---|---|
| CIFAR-10 | 0.1 | Random | 54.13 ± 5.86 | tidak tercapai | 0.230 | 0.240 | **2.31** |
| | | Oort | 55.08 ± 5.35 | tidak tercapai | 0.238 | 0.243 | 3.42 |
| | | FairFedCS | **58.10** ± 4.17 | tidak tercapai | **0.223** | **0.237** | 3.17 |
| CIFAR-10 | 0.5 | Random | 69.25 ± 4.97 | 14.0 (3/3) | **0.094** | **0.070** | **1.91** |
| | | Oort | 69.21 ± 1.02 | 15.5 (2/3) | 0.105 | 0.072 | 3.55 |
| | | FairFedCS | **70.63** ± 1.13 | 14.0 (3/3) | 0.125 | 0.085 | 2.77 |
| CIFAR-10 | 1.0 | Random | **72.60** | 12.3 | **0.045** | **0.031** | 1.91 |
| | | Oort | 72.26 | **12.0** | 0.057 | 0.039 | 2.79 |
| | | FairFedCS | 71.76 | 13.3 | 0.054 | 0.036 | **1.30** |
| MNIST | 0.1 | Random | **98.29** | 4.0 | **0.014** | **0.008** | **1.91** |
| | | Oort | 96.95 | 3.3 | 0.034 | 0.019 | 2.82 |
| | | FairFedCS | 97.96 | **3.0** | 0.019 | 0.010 | 2.29 |
| MNIST | 0.5 | semua | 99.12–99.21 | 1.0 (semua) | ≈0.002 | ≈0.001 | R 1.91 / O 2.43 / F 2.48 |
| MNIST | 1.0 | semua | 99.20–99.23 | 1.0 (semua) | ≈0.0015 | ≈0.0008 | O **1.77** / R 1.88 / F 2.44 |

ANOVA dua arah (strategy × α, per dataset, n=3/sel):

| Dataset | Metrik | p strategi | p α | p interaksi |
|---|---|---|---|---|
| CIFAR-10 | A1 | 0.618 | <0.001 | 0.818 |
| CIFAR-10 | B1 | 0.694 | <0.001 | 0.816 |
| CIFAR-10 | B2 | 0.971 | <0.001 | 0.998 |
| CIFAR-10 | B3 | **<0.001** | 0.001 | 0.054 |
| MNIST | A1 | 0.130 | <0.001 | 0.103 |
| MNIST | B1 | **0.010** | <0.001 | **0.002** |
| MNIST | B2 | **0.017** | <0.001 | **0.005** |
| MNIST | B3 | 0.135 | 0.466 | 0.399 |

Pareto (akurasi vs Gini, per dataset×α): CIFAR-10 α=0.1 → FairFedCS; α=0.5 → FairFedCS & Random; α=1.0 → Random. MNIST α=0.1 → Random; α=0.5 → FairFedCS & Oort; α=1.0 → Oort & Random.

### RM1 — Pengaruh strategi terhadap akurasi global & fairness

Pada seluruh kondisi, **tingkat label skew (α) jauh lebih menentukan daripada pilihan strategi**. Perbedaan akurasi antar strategi pada satu α umumnya 1–4 poin persen dan berada di dalam rentang simpangan baku antar-seed; ANOVA tidak menemukan efek strategi yang signifikan terhadap akurasi global (CIFAR-10 p=0.62, MNIST p=0.13).

Secara deskriptif, FairFedCS unggul akurasi pada skew berat–sedang di CIFAR-10 (α=0.1: 58.1% vs 55.1% Oort vs 54.1% Random; α=0.5: 70.6% dan satu-satunya selain Random yang mencapai target 70% di ketiga seed), dengan varians antar-seed yang juga lebih kecil. Keunggulan ini hilang pada α=1.0, di mana Random sedikit lebih baik. Di MNIST, semua strategi mencapai ≥97% dan target 85% tercapai sejak round 1 untuk α≥0.5 (efek plafon), sehingga dataset ini kurang mampu membedakan strategi kecuali pada α=0.1.

Untuk fairness per-klien (B1/B2), efek strategi signifikan hanya di MNIST, dan efek itu terutama digerakkan oleh **Oort yang paling tidak adil pada α=0.1** (std akurasi 0.034 vs 0.019 FairFedCS vs 0.014 Random) — terlihat juga dari interaksi strategi×α yang signifikan (p≈0.002–0.005): perbedaan antar strategi hanya muncul saat skew berat. Untuk fairness partisipasi (B3), strategi berpengaruh signifikan di CIFAR-10 (p<0.001): Oort konsisten menghasilkan partisipasi paling timpang, Random paling merata pada α rendah, FairFedCS paling merata pada α=1.0.

### RM2 — Label skew terhadap trade-off akurasi–fairness & signifikansinya

α berpengaruh signifikan (p<0.001) terhadap A1, B1, dan B2 di kedua dataset. Makin berat skew, akurasi turun dan ketimpangan antar-klien naik, dan efeknya jauh lebih besar pada CIFAR-10 (akurasi turun ~14–18 poin dan Gini naik ~7× dari α=1.0 ke α=0.1) daripada MNIST (turun ~1–2 poin). Trade-off akurasi–fairness baru benar-benar muncul pada skew berat, yang terlihat dari interaksi strategi×α yang signifikan untuk B1/B2 di MNIST. Pada skew ringan (α=1.0), ketiga strategi praktis setara. Di CIFAR-10 interaksi untuk A1/B1/B2 tidak signifikan: dengan n=3 seed dan varians antar-seed yang tinggi pada α=0.1 (std ±4–6 poin), perbedaan deskriptif yang ada belum dapat dikonfirmasi secara statistik.

### RM3 — Threshold α di mana FairFedCS optimal & konsistensinya

Berdasarkan Pareto frontier (akurasi vs Gini), FairFedCS optimal di CIFAR-10 pada **α=0.1 (satu-satunya titik optimal) dan α=0.5**, tetapi tidak pada α=1.0. Jadi FairFedCS menguntungkan pada skew berat–sedang dan kehilangan keunggulannya saat data mendekati IID. Pola ini **tidak konsisten di MNIST**: pada α=0.1 justru Random yang optimal, dan FairFedCS hanya ikut optimal pada α=0.5, dengan selisih yang sangat kecil (orde 0.01–0.1 poin, dalam noise). Ketidakkonsistenan ini wajar, karena MNIST terlalu mudah untuk model CNN ini sehingga hampir semua strategi mendekati plafon akurasi. Catatan: Pareto dihitung dari rata-rata, dan perbedaan A1/B2 antar strategi di CIFAR-10 tidak signifikan secara ANOVA, jadi klaim threshold sebaiknya ditulis sebagai kecenderungan empiris, bukan kesimpulan statistik.

### Mengapa beberapa hasil terlihat "berlawanan" dengan sifat strategi (untuk pembahasan)

1. **Oort bukan yang tercepat.** Keunggulan kecepatan Oort di paper aslinya berasal terutama dari *system utility* (memilih klien cepat untuk mengurangi durasi round/wall-clock), dan komponen ini sengaja di-drop di sini. Yang tersisa hanya *statistical utility* `|B_i|·sqrt(mean loss²)`, yang memilih klien dengan **loss tinggi**, bukan klien "berperforma bagus". Di bawah label skew berat, klien loss-tinggi adalah klien dengan distribusi label paling menyimpang, sehingga model global terdorong ke arah klien tersebut. Itu sebabnya Oort paling tidak adil di MNIST α=0.1 (std akurasi 0.034) dan akurasinya terendah di sana (96.9%). A2 diukur dalam round, bukan waktu, jadi keuntungan Oort memang tidak bisa terlihat di metrik ini.
2. **Mekanisme bandit Oort hampir tidak bekerja pada N=10, m=5.** ε awal 0.9 → round 1–2 hampir semuanya eksplorasi, dan setelah ~2 round semua 10 klien sudah "explored" sehingga eksplorasi habis. Selanjutnya seleksi adalah eksploitasi proporsional utility pada pool kecil. Oort dirancang untuk ribuan klien, sehingga pada skala ini perilakunya mendekati "random terbobot loss". Hal ini menjelaskan hasil yang mirip Random tetapi dengan partisipasi lebih timpang (B3 tertinggi di hampir semua sel).
3. **FairFedCS tidak selalu punya B3 terendah.** FairFedCS tidak mengejar partisipasi *sama rata*. Ia mengejar keadilan *proporsional terhadap reputasi*: antrean virtual `Q_i` tumbuh sebesar `ε·r_i`, jadi klien bereputasi rendah (Shapley negatif) memang sengaja lebih jarang dipilih. Random dengan 20 round × 5/10 memberi partisipasi yang secara statistik sudah cukup merata. B3 Random bernilai sama (1.9121) di 4 dari 6 sel. Ini kemungkinan karena urutan sampling acak Flower terutama ditentukan oleh seed, bukan oleh α/dataset, dan ini wajar untuk baseline random (belum diverifikasi di kode, 2 sel lain berbeda).
4. **Perbedaan kecil & banyak yang tidak signifikan.** Dengan hanya 10 klien (m/N=50%), setiap strategi tetap melihat sebagian besar klien tiap 2 round, sehingga ruang pembeda antar strategi sempit. Ditambah n=3 seed, daya uji statistik menjadi rendah. Ini perlu dicantumkan di bagian keterbatasan.
5. **Biaya komputasi.** Rata-rata waktu per run: Random 4.9/8.0 menit, Oort 7.2/10.3 menit, FairFedCS 29.5/33.1 menit (MNIST/CIFAR). FairFedCS ~4–6× lebih lambat karena 32 evaluasi subset Shapley per round.

### Anomali tambahan (dicek dari participation_log.json & log Shapley)

6. **Random justru paling adil di akurasi per-klien (B1/B2) di banyak kondisi.** Random punya B1/B2 terendah di CIFAR α=0.5, CIFAR α=1.0, dan MNIST α=0.1. FairFedCS di CIFAR α=0.5 malah punya B1 terburuk (0.125), padahal akurasinya tertinggi. Penyebabnya: "fairness" pada FairFedCS adalah keadilan *seleksi* yang proporsional terhadap reputasi, bukan pemerataan *akurasi* per klien. Model global yang lebih bias ke klien berkontribusi tinggi bisa naik akurasinya, tapi klien minoritas makin tertinggal.
7. **FairFedCS tetap membuat partisipasi timpang.** Contoh CIFAR α=0.1 s42: klien 3 dipilih 17/20 round, sedangkan klien 6 hanya 6/20. Pola 17× ini muncul di ketiga seed. Klien dengan Shapley selalu positif (klien 3 & 7: φ≈+2 sampai +11 tiap round) reputasinya terus naik, lalu antrean Q klien itu juga tumbuh lebih cepat (`c_i = ε·r_i`). Akibatnya klien itu makin sering dipilih dan terjadi efek "rich get richer".
8. **Seleksi awal FairFedCS deterministik & identik di semua seed.** Round 1–3 selalu {0-4}, {5-9}, {0-4}. Saat semua reputasi masih 0.5 dan Q=0, CSI semua klien sama, sehingga tie-break memakai indeks klien. Perilaku ini sesuai algoritma (seleksi top-m yang deterministik, bukan sampling), tapi artinya seed hanya memengaruhi FairFedCS lewat partisi data dan inisialisasi model, bukan lewat seleksi.
9. **Shapley Value kehilangan daya beda pada data mudah/IID.** Di MNIST α=1.0, setelah round 1 nilai φ hanya berkisar ±0.01–0.2 poin akurasi, pada level noise. Karena reputasi di-update berdasarkan *tanda* φ, reputasi praktis diisi noise. Di kondisi ini FairFedCS berperilaku mirip round-robin + noise, sehingga B3-nya tidak lebih baik dari Random. Sebaliknya, di CIFAR α=0.1 Shapley sangat informatif (rentang −6 s/d +11). Ini konsisten dengan temuan bahwa FairFedCS hanya unggul pada skew berat.
10. **Nilai φ round 1 sangat besar (MNIST: +15 s/d +19).** Baseline f(∅) adalah model inisialisasi acak (~10%), jadi semua klien mendapat φ positif besar dan +1 reputasi "gratis". Ini wajar, tapi round 1 tidak membedakan kualitas klien.
11. **B3 Random identik (1.9121) di beberapa sel** — sudah dicek: yang sama adalah *multiset* jumlah partisipasi, sedangkan ID klien yang terpilih berbeda. Sampling Flower memakai urutan RNG dari seed yang sama terhadap daftar CID, sehingga pola hitungannya sama walaupun datasetnya berbeda. Ini bukan bug, dan wajar karena seleksi random memang tidak bergantung pada data.
12. **Oort sering "melupakan" klien tertentu.** Contoh: di MNIST α=0.1 s42 klien 8 hanya dipilih 3/20, di CIFAR α=0.5 s42 klien 8 dipilih 4/20. Klien yang loss-nya kecil (datanya sudah "dipelajari") utility-nya rendah dan jarang terpilih lagi. Ini sumber B3 tertinggi pada Oort.
13. **Metrik A2 jenuh/kosong di dua ekstrem.** Di MNIST α≥0.5 semua strategi mencapai target 85% di round 1, jadi A2 = 1 untuk semua dan tidak membedakan apa pun. Di CIFAR α=0.1 tidak ada strategi yang mencapai 70% (A2 = NaN semua). Metrik "kecepatan konvergensi" hanya informatif di CIFAR α=0.5/1.0 dan MNIST α=0.1. Sebagai pelengkap bisa dipakai rata-rata akurasi sepanjang round (AUC); dengan metrik ini FairFedCS tertinggi di CIFAR α=0.1 (46.7 vs 44.4/44.1) dan MNIST α=0.1.
14. **Variansi antar-seed sangat besar di CIFAR α=0.1** (std A1 ±4–6 poin, lebih besar dari selisih antar strategi). Partisi Dirichlet berbeda per seed, dan pada α=0.1 pembagian label antar klien sangat bergantung pada hasil sampling. Inilah penyebab utama efek strategi tidak signifikan di ANOVA.

### Akar penyebab anomali & opsi perbaikan (2026-09-29, belum dikerjakan — menunggu keputusan user)

Akar penyebab (terverifikasi dari kode & log):
- **Skala eksperimen (paling dominan).** N=10 dan m=5 (50%): Random saja sudah memilih tiap klien ±10×/20 round, sehingga hampir tidak ada ruang bagi strategi pintar untuk berbeda. Oort (ribuan klien) dan FairFedCS (ratusan klien, m/N kecil) dirancang untuk populasi besar. Eksplorasi Oort sudah habis di round ~2.
- **Beda definisi fairness.** FairFedCS mengejar keadilan *seleksi* yang proporsional terhadap reputasi (Q tumbuh `ε·r_i`), bukan pemerataan *akurasi*. Ini menimbulkan efek rich-get-richer: klien 3 dipilih 17/20. Oort statistical utility memilih klien loss-tinggi, yang di bawah skew adalah klien paling menyimpang.
- **Cara ukur.** B1/B2 diambil dari 1 snapshot round terakhir. Akurasi per-klien dievaluasi pada data *train* lokal klien (`fl_client.evaluate` memakai `self.trainloader`). A2 jenuh (MNIST round 1) atau NaN (CIFAR α=0.1). n=3 seed dengan variansi besar.
- **Shapley.** Dihitung pada test set global. Nilainya noise pada data mudah, sementara reputasi hanya memakai tanda φ.

Opsi perbaikan yang sah (bukan mengakali hasil):
1. Tanpa re-run: B1/B2 rata-rata k round terakhir, metrik AUC akurasi, reframing pembahasan. Hasil "Random kompetitif pada N kecil" adalah temuan yang valid.
2. Re-run dengan desain lebih tepat: N lebih besar (mis. 50, m=5 / 10%), seed ditambah, evaluasi per-klien pada split test lokal. Mengubah Batasan proposal (N=10) → perlu persetujuan dosen.
3. Oort + heterogenitas sistem tersimulasi + metrik wall-clock (asumsi latency harus dicatat eksplisit).
Tidak sah: tuning σ/parameter atau memilih seed sampai hasil "sesuai harapan".

### Opsi A dieksekusi (2026-09-29)

`experiments/analyze_results.py` ditambah metrik robust dari `metrics_per_round.json` (tanpa re-run): `A_auc_accuracy` (rata-rata akurasi 20 round, proxy kecepatan konvergensi), `A1_lastK_accuracy`, `B1_lastK_accuracy_std`, `B2_lastK_gini` (rata-rata 5 round terakhir). Metrik ini masuk ke `summary_table.csv` dan `anova_results.json`. Output baru: `pareto_data_robust.csv` dan `fairness_threshold_summary_robust.csv`.

Hasil utama:
- AUC akurasi: FairFedCS tertinggi di CIFAR α=0.1 (46.7 vs 44.4 Oort vs 44.1 Random) dan MNIST α=0.1 (92.7 vs 92.6 vs 91.7). Oort tertinggi di CIFAR α=0.5 (61.8), Random tertinggi di α=1.0.
- Setelah dirata-rata 5 round, keunggulan "Random paling adil" mengecil: selisih B1/B2 antar strategi jadi sangat tipis. Efek strategi yang tadinya signifikan di MNIST (B1 p=0.010, B2 p=0.017) **hilang** (p≈0.85–0.89). Artinya signifikansi itu berasal dari fluktuasi round terakhir, bukan efek yang stabil.
- ANOVA semua metrik robust: efek α signifikan (p<0.001), efek strategi & interaksi tidak signifikan (p>0.5).
- Pareto robust: FairFedCS optimal di CIFAR α=0.1 (bersama Random), MNIST α=0.1 & 0.5. Random optimal di hampir semua sel. Threshold "FairFedCS optimal pada skew berat (α=0.1)" kini **konsisten di kedua dataset**, tapi tidak eksklusif.
- Kesimpulan jujur: dengan N=10/m=5, pengaruh strategi seleksi terhadap akurasi & fairness per-klien tidak signifikan. Label skew yang dominan. FairFedCS cenderung unggul (deskriptif) pada α=0.1.

### Catatan untuk opsi B (belum dikerjakan)
`configs/experiment_config.yaml` **tidak dibaca kode**. Parameter diambil dari argumen CLI `run_batch.py` (`--num_clients`, `--clients_per_round`, `--rounds`, `--seeds`). Namun sebelum re-run dengan N≠10 wajib ada 2 perubahan kecil:
1. Folder partisi `data/partitions/<ds>/alpha{a}_seed{s}/` tidak memuat N. Menjalankan N=50 akan membuat partisi baru di folder yang sama dan **menimpa `partition_info.json` partisi 10-klien**.
2. `experiment_id` hasil (`results/<strategy>_<ds>_a<a>_s<s>`) juga tidak memuat N, sehingga `--skip_existing` akan melewati semua eksperimen dan hasil lama bisa tertimpa.

### Saran penulisan/lanjutan (opsional, belum dikerjakan)
- Tulis keunggulan FairFedCS di CIFAR-10 α≤0.5 sebagai temuan deskriptif, dan dukung dengan uji post-hoc/effect size alih-alih klaim signifikansi.
- Jika waktu memungkinkan: tambah seed (mis. 5), dan/atau tambah metrik "AUC kurva akurasi" (rata-rata akurasi 20 round) sebagai proxy kecepatan konvergensi, karena A2 di MNIST jenuh di round 1.

## 2026-09-28 — Verifikasi & perbaikan pipeline analisis end-to-end (setelah full batch 54 eksperimen selesai)

User sudah menjalankan full batch 54 eksperimen baru (hasil di `results/`). Diminta verifikasi kode analisis (`experiments/analyze_results.py`, `notebooks/analysis.ipynb`, dan file terkait) bebas error sebelum dipakai untuk tahap analisis skripsi.

**2 bug nyata ditemukan & diperbaiki, keduanya baru ketahuan setelah dijalankan terhadap data 54-eksperimen asli:**

1. `experiments/analyze_results.py` — `build_pareto_frontier()` grouping salah: `groupby("dataset")` mencampur SEMUA nilai alpha jadi satu perbandingan dominance, padahal Pareto frontier harus dibandingkan PER (dataset, alpha) — akibatnya banyak titik yang seharusnya optimal (mis. `random` di MNIST α=0.1 yang terbaik di akurasi DAN Gini sekaligus) malah ditandai `pareto_optimal=False`. Fix: groupby `["dataset","alpha"]`.
2. `src/metrics/evaluator.py` — `run_two_way_anova()` hardcode nama kolom pingouin `"p-unc"` (strip), padahal versi pingouin terinstal (0.6.1) pakai `"p_unc"` (underscore) — selalu `KeyError`. Fix: resolve nama kolom p-value secara dinamis (menerima kedua ejaan).
3. `notebooks/analysis.ipynb` — bug yang SAMA (`'p-unc'`) juga ada ter-duplikasi langsung di cell notebook (bukan cuma di evaluator.py), plus 2 cell "Pareto Frontier" detail (multi-metrik) memakai nama kolom panjang (`A1_global_accuracy`, dst) yang TIDAK ADA di DataFrame notebook (kolomnya pendek: `A1`,`A2`,`B1`,`B2`,`B3`) — akan `KeyError` kalau dijalankan. Root cause: `notebooks/add_improvements.py` adalah script one-time yang dulu inject cell-cell ini ke notebook dengan asumsi nama kolom yang salah. **Jangan jalankan ulang `add_improvements.py`** — akan menyuntik ulang bug yang sama di atas notebook yang sudah diperbaiki.
4. Notebook juga dirapikan: hapus 1 cell mati (`savefig2`, typo `bbox_inches='thight'`, tidak pernah dipanggil), hapus 1 fungsi duplikat mati (`run_two_way_anova_fixed`, tidak pernah dipanggil karena cell pemanggilnya di-comment), dan penomoran section dirapikan (8→Early Insights, 9→ANOVA Detail, 10→Pareto Detail).

**Verifikasi:** `analysis.ipynb` dieksekusi headless end-to-end (`python -m nbconvert --execute`) terhadap 54 hasil eksperimen asli — **0 error di 38 cell**. Angka F/p ANOVA dari notebook dicek silang dengan `analyze_results.py` — identik. Notebook (dengan output baru yang benar) sudah menggantikan versi lama yang tersimpan (sebelumnya berisi path mesin lama + error `'p-unc'` + angka dari strategi lama/salah).

**Belum ditindak (butuh keputusan user), tidak diubah sendiri:**
- `notebooks/analysis_fixed.ipynb` — nyaris duplikat `analysis.ipynb` versi lebih lama, bug yang sama, tidak direferensikan README. Perlu diputuskan: dihapus / disamakan / dibiarkan.
- `notebooks/analysis_baseline.ipynb` + `.py` — analisis cepat 3-eksperimen (α=0.1, seed=42), dari commit Juli, kemungkinan sudah superseded oleh `analysis.ipynb` yang mencakup 54 eksperimen penuh.
- `notebooks/add_improvements.py` — script codegen one-time, sudah selesai tugasnya (jangan dijalankan ulang, lihat poin 3 di atas).

## 2026-09-22 — Strategi seleksi klien dirombak sesuai paper Oort & FairFedCS

**Keputusan desain (dikonfirmasi user):**
- Oort: komponen system-utility/pacer/straggler-penalty di-DROP sepenuhnya (tidak relevan untuk simulasi 1 mesin tanpa heterogenitas device nyata, dan proposal tidak mengukur efisiensi sistem). Implementasi fokus pada statistical utility (loss-based) + full exploration-exploitation bandit.
- FairFedCS: kontribusi klien dinilai via **exact Shapley Value** (enumerasi 2^m subset koalisi per round), bukan aproksimasi GTG-Shapley dari paper asli — feasible karena m=5 klien/round, dan lebih presisi.

**File yang diubah:**
- `src/client/fl_client.py` — tambah metrik `loss_rms` (sqrt(mean(per-sample loss²))) di `fit()`, dibutuhkan Oort untuk U(i).
- `src/strategies/performance_strategy.py` — rewrite total jadi Oort: statistical utility, explored-set tracking, temporal uncertainty (staleness bonus), robustness clipping (percentile 95), cutoff-pool proportional sampling (exploitation), uniform random sampling klien belum-pernah-dipilih (exploration), epsilon decay dgn floor 0.2. Menambahkan override `aggregate_fit()` untuk menangkap `loss_rms` per klien dengan identitas benar (lihat catatan bug di bawah).
- `src/strategies/fairness_strategy.py` — rewrite total jadi FairFedCS: Beta Reputation System (`r_i=(a_i+1)/(a_i+b_i+2)`), virtual fairness queue (Lyapunov), Client Suitability Index (`CSI_i=sigma*r_i+Q_i`, sigma=0.6), override `aggregate_fit()` untuk hitung exact Shapley Value tiap round & update reputasi berdasarkan tanda kontribusi.
- `experiments/run_single.py` — `build_strategy()` diperbarui (hapus latency generation, tambah `make_shapley_eval_fn()` — scratch model terpisah untuk evaluasi subset Shapley agar tidak menimpa global model utama). **Bug fix**: `make_callbacks()` sebelumnya salah mengira elemen pertama tuple `evaluate_metrics_aggregation_fn`/`fit_metrics_aggregation_fn` sebagai client_id — padahal API Flower mengembalikan `(num_examples, metrics)`, BUKAN `(client_id, metrics)`. Ini menyebabkan `per_client_losses` di `metrics_per_round.json` salah label (dan hook Oort lama `update_client_loss` menerima cid palsu). Fix: per-client bookkeeping yang butuh identitas asli (Oort loss_rms, FairFedCS Shapley) sekarang dilakukan di dalam `aggregate_fit()` strategi masing-masing (punya akses `ClientProxy.cid` asli), bukan lewat callback generik Flower.
- `experiments/analyze_results.py` — BARU. Agregasi seluruh `results/*/final_metrics.json`, hasilkan `summary_table.csv`, `pareto_data.csv` (C1), `anova_results.json` (C2), `fairness_threshold_summary.csv` (jawaban Rumusan Masalah 3).
- `tests/test_performance_strategy.py`, `tests/test_fairness_strategy.py` (baru), `tests/smoke_test_performance.py` — direvisi/dibuat mengikuti API baru. Shapley Value diverifikasi manual di toy example 3-klien (efficiency axiom: sum(phi_i) == f(full)-f(empty)) — semua 31 test pass.
- `configs/experiment_config.yaml`, `README.md`, `requirements.txt` (+`ray`) — disesuaikan dengan implementasi baru.
- 54 hasil eksperimen lama (strategi lama, tidak valid lagi) dipindah ke `results_archive_old/`.

**Verifikasi:**
- `experiments/validate.py` (full, termasuk Level 4 pipeline smoke test end-to-end 1 round × 3 strategi di MNIST): **SEMUA PASS** (Level 1: 22/22, Level 2: 19/19, Level 3: 9/9, Level 4: 3/3).
- `pytest tests/` — 31/31 test pass, termasuk verifikasi manual Shapley Value pada toy example 3-klien (efficiency axiom `sum(phi_i) == f(full)-f(empty)` terbukti exact).
- `tests/smoke_test_performance.py` standalone — pass.

**Catatan runtime penting (perlu diperhatikan sebelum full batch 54 eksperimen):**
Dari pipeline smoke test (1 round, 1 local epoch, MNIST alpha=0.5): random=67s, performance=93s, **fairness=228s**. Selisih ~135-160s untuk fairness berasal dari 32 evaluasi subset Shapley per round (≈4-5s/eval). Untuk eksperimen penuh (20 round), overhead Shapley diestimasi **+45-55 menit per eksperimen FairFedCS** di atas baseline. Dengan 18 eksperimen FairFedCS (9 MNIST + 9 CIFAR-10) dari total 54, full batch 54 eksperimen kemungkinan makan waktu **jauh lebih lama dari estimasi lama di README (~15-20 jam)** — kemungkinan 20+ jam tergantung hardware. Belum dijalankan full batch — itu keputusan terpisah yang diserahkan ke user.



# Catatan 2026-10-27: Bab II formal dan dua batasan baru

- Naskah Bab II versi formal ada di `bab/BAB_II_Metode_Penelitian.md`, dengan struktur 2.1–2.7 dan tanpa kotak bukti. Batasan Penelitian ada di Bab I: `bab/BAB_I_Batasan_Penelitian.md`, pengganti bagian VI `skripsi.md` yang masih menulis 10 klien dan 5 metrik. Draf berkotak bukti (`Bab 2 - Draft Hasil - Fayzul Haq.md`) disimpan sebagai bahan lampiran.
- Split data = split standar torchvision (MNIST 60k/10k, CIFAR-10 50k/10k). Semua data latih dipartisi ke klien tanpa data validasi, dan data uji tetap terpusat di server.
- Batasan baru:
  - (a) Shapley FairFedCS dievaluasi di data uji yang sama dengan A1, sehingga ada test-set leakage ke keputusan seleksi. Kesimpulan tidak berubah karena FairFedCS tidak unggul di A1.
  - (b) B1/B2 dihitung di data latih lokal, jadi yang diukur adalah kecocokan model, bukan generalisasi.

- **2026-11-02**: `docs/perhitungan.md` dibuat — jejak perhitungan manual semua metrik (A1, A_auc, A2, T, T_total, B1, B1_lastK, B2, B3, B4q) dari file mentah run `random_cifar10_a1.0_s42_n50`, agregasi 5 seed (73,14 ± 0,75), serta uji statistik (Kruskal–Wallis, Mann–Whitney+Holm, ANOVA dua arah dengan SS manual, Spearman, z-score/Kendall RM3, Pareto). Semua angka diverifikasi ulang dengan kode.
- **2026-11-04**: Bab II (`bab/Bab_II_Metode Peneltian.md`) disederhanakan:
  - metrik utama: A1, A_auc, T, B1, B3;
  - pendukung: B4q;
  - pelengkap: A2 (di samping T), B2 (di samping B1), B1_lastK (uji ketahanan B1);
  - dihapus: total waktu simulasi, Kendall tau, Spearman partisipasi-kualitas;
  - Pareto pakai A1 vs B1. Hasilnya beda dengan versi B2 hanya di MNIST a=1.0 (Oort ikut optimal);
  - lampiran skripsi hanya kode sumber, jadi tabel software, CNN, dan unit test dikembalikan ke Bab II, dan `bab/LAMPIRAN_Bab_II.md` dihapus.
  - Bab III perlu menyesuaikan: tabel Pareto, serta penghapusan Kendall dan T_total.

## 2026-11-09 — Bab I Pendahuluan ditulis
- `bab/BAB_I_Pendahuluan.md`: 1.1 Latar Belakang, 1.2 Landasan Teori (FedAvg, Non-IID/label skew, seleksi klien: random/Oort/FairFedCS, keadilan, trade-off & Pareto, Flower, penelitian terkait Tabel 1.1), 1.3 RM (versi final, RM3 konsistensi), 1.4 Tujuan (Tujuan 3 disesuaikan RM3), 1.5 Manfaat, 1.6 Lingkup (isi batasan lama dipertahankan), Daftar Pustaka.
- Disesuaikan dari proposal: N=50, m=5, T=100, 5 seed, heterogenitas perangkat, metrik A_auc/T/B4, analisis tambahan. Klaim proposal yang tidak terverifikasi dihapus/diperlunak (Zhang 2022 "26%", Cho 2022 "variance 2×", klaim spesifik Kairouz); penulis Fu dkk. 2023 diperbaiki; Diao → 2024. Rincian di catatan penyusunan (Tabel C.1, C.2) di atas bab.
- Tindak lanjut: isi [ISI] nomor subbab landasan teori di Bab II dengan 1.2.1 (FedAvg) dan 1.2.3 (Oort, FairFedCS).

## 2026-11-11 — Revisi Bab 1 & 2 (file "Reviced") berdasarkan review

- Perbaikan langsung di `bab/Bab 1 - Reviced.md` dan `bab/Bab 2 - Reviced.md` (cadangan sebelum perubahan ada di scratchpad sesi).
- Bab 2:
  - placeholder subbab diisi (1.2.1, 1.2.3, Lampiran 1);
  - Tabel 2.2, Tabel 2.3, Tabel 2.5, dan Persamaan 2.9 yang hilang dari versi revisi dikembalikan dari draf sebelumnya;
  - gambar dinomori ulang, karena contoh citra dataset menjadi Gambar 2.2 dan alur analisis menjadi Gambar 2.13;
  - ringkasan teori Oort/FairFedCS/Dirichlet/Pareto diganti rujukan ke Bab 1;
  - perbaikan lain: η²p, format sitasi uji statistik, 2.1 Tempat & Waktu, dan sampah ekspor di akhir file.
- Bab 1:
  - catatan notasi T/α Oort;
  - $\mathcal{N}$ dan $\varepsilon$;
  - rumus serta relasi Jain's index dengan CV di 1.2.4;
  - perbaikan kata "Keduanya" di 1.6.
- Masih terbuka:
  - Gambar 2.1 belum sesuai empat tahap;
  - Gambar 1.1 dan Gambar 2.9–2.12 belum disisipkan;
  - teks pada gambar alur analisis masih "p²";
  - [ISI]/[PERLU VERIFIKASI] yang tersisa.

## 2026-11-15 — Perbaikan temuan Stage 2.5 (integritas) pada Bab 1 & 2

- IL-MEDIUM-1: istilah "label rusak/label noise" untuk FairFedCS diganti "data berderau (noisy data)", sesuai §4.1 dan §4.3 paper. Definisi z_i ditulis ulang.
- IL-MEDIUM-2 dan Mode 6: paragraf penyesuaian Oort di Bab 2 ditulis ulang menjadi enam penyesuaian, masing-masing dengan alasan:
  - persentil ke-30 dan +5 poin dinyatakan sebagai pilihan sendiri, karena atribusi ke FedScale tidak terverifikasi;
  - alasan W=5 (3 vs 18 evaluasi pacer);
  - alasan batas partisipasi dimatikan (rata-rata tepat 10);
  - cut-off ⌈k/0,95⌉ = k+1;
  - pengisian slot eksplorasi berbobot kecepatan setelah ronde 13: 149/500 slot, deterministik.
- Bab 1 §1.6 butir 4 kini menyebut 149/500 slot.
- MINOR:
  - daftar pustaka dirapikan (Shi 2023 hlm. 324–329 + DOI; Gini; Fu dikonfirmasi via Crossref; Jøsang tanpa halaman + URL; DOI baru diverifikasi via Crossref);
  - pernyataan pelatihan di CPU;
  - alasan rentang z_i [0,5; 1];
  - rujukan fraksi partisipasi Oort/FairFedCS di 2.3.2 diisi.
- `bab/referensi.md` diperbarui: seluruh 39 entri berstatus D.
- Sisa: [ISI] yang hanya bisa diisi penulis (buku metodologi, dasar target akurasi, sumber gambar) dan gambar yang belum disisipkan. Stage 2.5 perlu dijalankan ulang pada bagian yang diubah.

## 2026-11-15 — Kutipan FedScale dihapus
- Kalimat "Lai dkk. (2022) mengembangkan FedScale ..." di §1.2.3 dan entri pustakanya dihapus dari `bab/Bab 1 - Reviced.md` dan `bab/BAB_I_Pendahuluan.md`.
- `bab/referensi.md` sekarang berisi 38 entri (prosiding 10), dengan nomor 22–38 digeser.
- Alasan: penelitian tidak memakai FedScale (platform Flower, model perangkat log-normal sendiri). Klaim heterogenitas dan *time-to-accuracy* sudah didukung oleh Lai dkk. (2021) dan Ye dkk. (2023).

## 2026-11-15 — Persiapan sidang
- File baru `bab/pertanyaan_sidang.md` berisi 68 pertanyaan sidang beserta jawabannya, dikelompokkan A–K (latar belakang, teori, desain, Oort, FairFedCS, simulasi waktu, metrik, statistik, hasil, keterbatasan, pertanyaan jebakan). Angka hasil diambil dari `docs/ANALISIS_HASIL.md`.
- Bagian L memuat hasil pemeriksaan Bab 1, Bab 2, dan referensi: penanda [ISI]/[GAMBAR] yang tersisa, serta 7 perbaikan kecil yang disarankan (RM1 tanpa efisiensi waktu; E = 3 dirujuk ke McMahan; FedConcat pracetak vs AAAI; URL pustaka antarbab belum seragam; Kendall τ/T_total belum ada di Bab 2; istilah campuran di RM; daftar pustaka per bab). Naskah bab tidak diubah.

## 2026-11-16 — Gambar tertanam di Bab 2 dihapus
- `bab/Bab 2 - Reviced.md`: 6 gambar base64 (Gambar 2.2, 2.5–2.8, 2.13) diganti penanda `[GAMBAR x.y: ...]`; caption tetap. 7 persamaan berbentuk gambar (2.2–2.8) diganti blok LaTeX `$$...$$`. Ukuran file 3,6 MB → 41 KB. Cadangan asli di scratchpad sesi.

## 2026-11-16 — Kendall τ dan T_total masuk metode; draf Bab 3
- `bab/Bab 2 - Reviced.md`:
  - T_total ditambahkan sebagai metrik pendukung (Tabel 2.2, §2.3.3, §2.4.3 Persamaan 2.5, Tabel 2.6, daftar metrik ANOVA §2.4.4).
  - Persamaan lama 2.5–2.9 dinomori ulang menjadi 2.6–2.10 beserta rujukannya.
  - Kendall τ_b ditambahkan sebagai analisis ketiga RM3 (§2.4.4, Persamaan 2.11, Tabel 2.6), dengan pustaka Kendall (1938).
- `bab/Bab 3 - Draft.md` (baru): Bab III lengkap, 3.1 validasi, 3.2 RM1, 3.3 RM2, 3.4 RM3, 3.5 pembahasan, 3.6 keterbatasan; 13 tabel, 14 penanda gambar (file di `notebooks/figures/results_system_n50/`). Angka diambil dari CSV `extra_*` (dijalankan 2026-10-21).
- Pareto di Bab 3 dihitung dari rata-rata A1 vs B1 (sesuai metode Bab 2), berbeda dari `docs/ANALISIS_HASIL.md` §4.6d yang memakai A1 vs B2.
- `bab/referensi.md`: 39 entri; Kendall (1938) berstatus B (belum dicocokkan Crossref).

## 2026-11-16 — Bab 3 disusun ulang secara bertahap
- `bab/Bab 3 - Draft.md` disusun ulang mengikuti alur data: 3.1 hasil partisi → 3.2 pelaksanaan eksperimen dan data mentah per _run_ → 3.3 statistik deskriptif dan visualisasi → 3.4 analisis statistik (uji asumsi, RM1, RM2, RM3) → 3.5 pembahasan → 3.6 keterbatasan. Sekarang ada 25 tabel dan 17 penanda gambar (Fig 01, 02, dan 05 kini dipakai; Fig 12 tetap tidak dipakai).
- Isi baru: berkas keluaran per _run_, waktu nyata eksekusi (FairFedCS 5–10× lebih lama), profil perangkat per _seed_, contoh keluaran satu _run_ (CIFAR-10 α=0,5 _seed_ 42), rentang keterpilihan klien, nilai A1/B1/B3/A2(T)/T_total per _seed_, dan tabel ANOVA dua arah lengkap. Tabel per _seed_ dan tabel ANOVA dibangkitkan langsung dari `results_system/*/final_metrics.json` dan `extra_anova_two_way.csv`. Skrip: scratchpad sesi `gen_tables.py`.
- Temuan baru dari data mentah: T_total Oort lebih kecil daripada Random dan FairFedCS pada _seed_ yang sama di seluruh 30 kombinasi; FairFedCS punya A_auc rata-rata tertinggi di keenam sel.
- `bab/Bab 2 - Reviced.md`: Tabel 2.3 dan Gambar 2.4 (hasil partisi) dipindah ke Bab 3 (Tabel 3.1, Gambar 3.2). Tabel 2.4–2.6 menjadi 2.3–2.5, Gambar 2.5–2.13 menjadi 2.4–2.12. Cadangan sebelum perubahan ada di scratchpad sesi.
- `bab/pertanyaan_sidang.md`: rujukan nomor tabel dan gambar disesuaikan.

## 2026-12-01 — Draf Bab 4
- File baru `bab/Bab 4 - Draft.md` (Kesimpulan dan Saran). 4.1 berisi tiga butir kesimpulan yang menjawab RM1–RM3, ditambah satu paragraf penutup. 4.2.1 berisi 8 saran penelitian lanjutan yang diturunkan dari keterbatasan §3.6. 4.2.2 berisi 3 saran praktis.
- Semua angka diambil dari Bab 3. Tidak ada sitasi baru.

## 2026-12-01 — Commit perubahan tertunda; README diperbarui
- README ditulis ulang untuk grid final: N = 50, m = 5, T = 100, 5 _seed_, 90 eksperimen dengan `--system_hetero`. Isinya mencakup perintah lengkap, metrik terbaru (A_auc, T, T_total, B1_lastK, B4), struktur output `results_system/*_n50/`, lokasi hasil analisis, dan peta dokumen.
- `docs/current-context.md`: daftar dokumen terkait dan status pekerjaan diperbarui (Bab 3–4 selesai; to-do baru: gambar, [ISI], verifikasi Kendall, rapikan berkas Bab lama).
- `.gitignore`: PDF, DOCX, salinan "(Copy)", ZIP, `.claude/`, `.claude-bug/`, `graphify-out/`, dan `CLAUDE.md` diabaikan.
- Di-commit: hasil mentah 90 eksperimen (`results_system/*_n50/`), penghapusan hasil/log/figure grid lama, naskah `bab/`, dan dokumen. `docs/tes.md` (catatan percakapan) sengaja tidak di-commit.
