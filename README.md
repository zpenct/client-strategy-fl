
# Analisis Perbandingan Strategi Seleksi Klien pada Federated Learning
**Judul:** Analisis Perbandingan Strategi Seleksi Klien pada Federated Learning dengan Data Label-Skewed: Studi Simulasi menggunakan Framework Flower


## Daftar Isi

- [Gambaran Umum](#gambaran-umum)
- [Desain Eksperimen](#desain-eksperimen)
- [Setup (Ubuntu / Linux / macOS)](#setup-ubuntu--linux--macos)
- [Setup (Windows)](#setup-windows)
- [Menjalankan Eksperimen](#menjalankan-eksperimen)
- [Format Output](#format-output)
- [Analisis Hasil](#analisis-hasil)
- [Dokumen](#dokumen)

## Gambaran Umum

Repository ini berisi sistem simulasi Federated Learning (FL) untuk membandingkan tiga strategi seleksi klien pada kondisi data Non-IID (label-skewed) menggunakan framework [Flower (flwr)](https://flower.ai/).

**Tiga strategi yang dibandingkan:**

| Strategi | Deskripsi | Paper acuan |
|---|---|---|
| `random` | Seleksi klien sepenuhnya acak per round | FedAvg baseline (McMahan dkk., 2017) |
| `performance` | Statistical utility berbasis loss lokal (`U(i)=|Bi|*sqrt(mean(Loss(k)^2))`) + bandit exploration-exploitation (staleness bonus, robustness clipping, cutoff-pool proportional sampling). Dengan `--system_hetero` (grid final, `results_system/`), system utility `(T/t_i)^2`, pacer, dan exploration berbasis kecepatan diaktifkan di atas heterogenitas perangkat tersimulasi (`src/system/device_model.py`). | Oort (Lai dkk., 2021) |
| `fairness` | Beta Reputation System (dari exact Shapley Value kontribusi klien tiap round) + virtual fairness queue (Lyapunov optimization), dikombinasikan jadi Client Suitability Index `CSI_i = sigma*r_i + Q_i` untuk pilih top-m klien | FairFedCS (Shi dkk., 2023) |

**Non-IID disimulasikan** menggunakan distribusi Dirichlet dengan parameter α:

| α | Tingkat Skew | Keterangan |
|---|---|---|
| 0.1 | Berat | Kelas dominan rata-rata ±65% data klien; ±3,6 dari 10 kelas tidak dimiliki |
| 0.5 | Sedang | Kelas dominan rata-rata ±37% data klien |
| 1.0 | Ringan | Kelas dominan rata-rata ±29%; hampir semua klien punya seluruh kelas |


## Desain Eksperimen

**Grid final: 3 strategi × 3 α × 2 dataset × 5 seed = 90 eksperimen** (dengan heterogenitas perangkat tersimulasi, `--system_hetero`).

| Dimensi | Nilai |
|---|---|
| Strategi | random, performance (Oort), fairness (FairFedCS) |
| Alpha (Dirichlet) | 0.1, 0.5, 1.0 |
| Dataset | MNIST, CIFAR-10 |
| Seed | 42, 123, 456, 789, 1024 |
| **Total** | **90 eksperimen** |

**Konfigurasi per eksperimen:**

| Parameter | Nilai |
|---|---|
| Total klien (N) | 50 |
| Klien per round (m) | 5 |
| Communication rounds (T) | 100 |
| Local epochs | 3 |
| Learning rate | 0.01 |
| Target accuracy (MNIST) | 85% |
| Target accuracy (CIFAR-10) | 70% |

> Grid lama (10 klien, 20 round, 3 seed, 54 eksperimen) sudah tidak dipakai. Nilai default CLI dan `configs/experiment_config.yaml` masih mengikuti grid lama, jadi argumen N=50 harus ditulis eksplisit (lihat [Menjalankan Eksperimen](#menjalankan-eksperimen)).

**Metrik evaluasi:**

| Kode | Nama | Interpretasi |
|---|---|---|
| A1 | Global Accuracy | Akurasi model global di test set setelah round terakhir (%) |
| A_auc | Rata-rata akurasi sepanjang round | Kecepatan sekaligus stabilitas belajar (%) |
| A2 | Rounds to Target | Round pertama mencapai target accuracy |
| T | Time to Target | Waktu simulasi kumulatif sampai target tercapai (detik) |
| T_total | Total Simulated Time | Waktu simulasi seluruh 100 round (detik) |
| B1 / B1_lastK | Accuracy Std antar klien | Lebih rendah = lebih fair; B1_lastK = rata-rata 5 round terakhir |
| B2 | Gini Coefficient | Ketidakmerataan akurasi antar klien |
| B3 | Participation Fairness | Std dev jumlah seleksi per klien (lebih rendah = lebih merata) |
| B4 | Quality-weighted JFI | Metrik keadilan versi paper FairFedCS (lebih tinggi = lebih adil) |

Analisis statistik: ANOVA dua arah per dataset, Kruskal–Wallis + Mann–Whitney (Holm), Spearman A1–B1, Pareto frontier, ANOVA tiga arah (z-score dan rank), serta Kendall τ antar-dataset.

> **CIFAR-10:** Jika server resmi (`cs.toronto.edu`) tidak bisa diakses, sistem otomatis fallback ke Hugging Face Hub. Tidak perlu intervensi manual.

---

## Setup (Ubuntu / Linux / macOS)

```bash

# 2. Buat virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set PYTHONPATH (wajib — ulangi setiap buka terminal baru)
export PYTHONPATH="$PWD"

# 5. Generate partisi data (jalankan SEKALI, ±5-10 menit)
python experiments/prepare_data.py --num_clients 50 --datasets mnist cifar10 --seeds 42 123 456 789 1024

# 6. Validasi setup
python experiments/validate.py
```

**Tip:** Supaya tidak perlu set PYTHONPATH ulang setiap saat, tambahkan ke `~/.bashrc`:
```bash
echo 'export PYTHONPATH="$HOME/path/to/<repo>"' >> ~/.bashrc
source ~/.bashrc
```

---

## Setup (Windows)

### Opsi A — Git Bash (direkomendasikan)

Git Bash disertakan bersama [Git for Windows](https://git-scm.com/download/win). Syntax-nya sama dengan Linux.

```bash

# 2. Buat virtual environment
python -m venv venv
source venv/Scripts/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set PYTHONPATH
export PYTHONPATH="$PWD"

# 5. Generate partisi data
python experiments/prepare_data.py --num_clients 50 --datasets mnist cifar10 --seeds 42 123 456 789 1024

# 6. Validasi setup
python experiments/validate.py
```

### Opsi B — PowerShell

```powershell

# 2. Buat virtual environment
python -m venv venv
venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set PYTHONPATH
$env:PYTHONPATH = $PWD

# 5. Generate partisi data
python experiments\prepare_data.py --num_clients 50 --datasets mnist cifar10 --seeds 42 123 456 789 1024

# 6. Validasi setup
python experiments\validate.py
```

### VS Code (Windows)

Buat file `.env` di root project:
```
PYTHONPATH=.
```
VS Code akan otomatis load ini saat membuka terminal terintegrasi.

---

## Menjalankan Eksperimen

> Pastikan virtual environment aktif dan `PYTHONPATH` sudah di-set sebelum menjalankan command apapun.

### Validasi sebelum batch

```bash
python experiments/validate.py --datasets cifar10 mnist \
    --num_clients 50 --clients_per_round 5 --seeds 42 123 456 789 1024
python -m pytest tests -q
```

Tambahkan `--skip_pipeline` untuk validasi cepat tanpa smoke test pipeline.

### Grid final (90 eksperimen)

```bash
python experiments/run_batch.py --num_clients 50 --clients_per_round 5 --rounds 100 \
    --seeds 42 123 456 789 1024 --system_hetero --skip_existing
```

- Hasil tersimpan di `results_system/<strategi>_<dataset>_a<α>_s<seed>_n50/`.
- Bisa dicicil, misalnya `--strategies fairness --datasets cifar10`. Jika terputus, jalankan ulang perintah yang sama; `--skip_existing` melewati eksperimen yang sudah selesai. `--dry_run` menampilkan daftar tanpa menjalankan.
- Tiap klien diberi kecepatan komputasi dan bandwidth tetap (log-normal, diacak per seed, independen dari data). Durasi klien `t_i = |D_i|*E/s_i + 2*M/b_i`; durasi round = klien terpilih paling lambat.

### Satu eksperimen spesifik

```bash
python experiments/run_single.py --strategy random --dataset mnist --alpha 0.1 --seed 42 \
    --num_clients 50 --clients_per_round 5 --rounds 100 --system_hetero
```

> **Catatan runtime.** Rata-rata waktu nyata per eksperimen di CPU (MNIST / CIFAR-10): Random 10,2 / 24,7 menit, Oort 14,5 / 19,2 menit, FairFedCS 104,6 / 125,8 menit. FairFedCS paling lama karena menghitung exact Shapley Value (32 subset koalisi untuk m = 5) setiap round. Total grid ±75 jam.

---

## Format Output

```
results_system/random_mnist_a0.1_s42_n50/
├── config.json              # Parameter eksperimen
├── device_profiles.json     # Kecepatan, bandwidth, jumlah data, dan durasi tiap klien
├── metrics_per_round.json   # Akurasi global serta akurasi & loss per klien tiap round
├── participation_log.json   # Jumlah seleksi kumulatif tiap klien
└── final_metrics.json       # A1, A2, T, T_total, B1–B3, riwayat akurasi, durasi round
```

---

## Analisis Hasil

```bash
python experiments/analyze_results.py    # default: --results_dir results_system --num_clients 50
python experiments/analysis_extra.py     # uji statistik tambahan (CSV berawalan extra_)
cd notebooks && ../venv/bin/python3 -m nbconvert --to notebook --execute --inplace analysis.ipynb \
    --ExecutePreprocessor.timeout=1200
```

| Lokasi | Isi |
|---|---|
| `results_system/analysis_n50/` | Ringkasan mean±std, data Pareto, ringkasan threshold fairness |
| `notebooks/figures/results_system_n50/` | Figure 01–16 dan semua CSV uji statistik (`extra_*.csv`, `anova_*.csv`, `summary_*.csv`) |

---

## Dokumen

| File | Isi |
|---|---|
| `bab/` | Naskah skripsi (Markdown): Bab 1–4, `referensi.md`, `pertanyaan_sidang.md`, dan gambar bab |
| `docs/current-context.md` | Konteks proyek lengkap: desain, rumus, cara menjalankan, hasil, status |
| `docs/ANALISIS_HASIL.md` | Analisis statistik lengkap; sumber angka hasil |
| `docs/perhitungan.md` | Penelusuran perhitungan dari hasil mentah sampai angka yang dilaporkan |
| `current.md` | Log perubahan proyek |
