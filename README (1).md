# Identifikasi Keaslian Tanda Tangan Menggunakan Kombinasi Operasi Thresholding dan Edge Detection pada Citra Hasil Pemindaian

Repositori ini berisi kode eksperimen untuk verifikasi tanda tangan *offline* (hasil pemindaian) berbasis kombinasi operasi *thresholding* dan *edge detection*. Pipeline membandingkan empat konfigurasi pemrosesan citra dan tiga metrik jarak untuk membedakan tanda tangan asli (*genuine*) dari tiruan terampil (*skilled forgery*), lengkap dengan validasi silang 5-*fold* berbasis pemisahan subjek, kalibrasi ambang *writer-dependent*, dan checkpoint otomatis.

---

## Ringkasan Penelitian

Verifikasi tanda tangan *offline* sulit dilakukan ketika tiruan terampil (*skilled forgery*) menyerupai bentuk tanda tangan asli secara visual. Penelitian ini menguji empat kombinasi metode binarisasi dan deteksi tepi — **K1** (Global Otsu + Canny, *baseline*), **K2** (Adaptive Gaussian + Canny), **K3** (Global Otsu + Sobel), dan **K4** (Adaptive Gaussian + Sobel) — yang masing-masing dipasangkan dengan tiga metrik jarak: **Euclidean**, **Dice**, dan **Jaccard Distance**.

Setiap citra diproses menjadi *grayscale* 8-bit, di-*crop* otomatis, dinormalisasi ke 256×256 piksel, lalu direpresentasikan sebagai peta tepi biner (vektor fitur 65.536 elemen). Template referensi dibentuk dari rata-rata empat citra *enrollment* per subjek, dan ambang keputusan dihitung secara *writer-dependent* (`τ_s = μ_s + k·σ_s`) menggunakan statistik *leave-one-out*. Evaluasi dilakukan dengan 5-*fold cross-validation* yang memisahkan subjek antara data *pool* (kalibrasi parameter & k) dan data *test* (evaluasi akhir), sehingga tidak ada kebocoran identitas penulis antar kelompok.

---

## Struktur Direktori Proyek

Repositori ini hanya menyimpan kode sumber dan dokumentasi inti. Direktori dataset (`dataset/`) tidak disertakan karena ukuran berkasnya yang besar, sedangkan direktori keluaran (`hasil_final_75subjek/`) akan **dibuat secara otomatis** oleh notebook saat dijalankan.

```text
├── Pipeline_Final_VerifikasiTandaTangan_75Subjek.ipynb  # Notebook utama berisi seluruh alur eksperimen
├── requirements.txt                                     # Daftar dependensi pustaka Python
├── .gitignore                                            # Berkas & direktori lokal yang dikecualikan dari Git
├── README.md                                             # Dokumentasi proyek
│
├── [Disiapkan Secara Lokal Sebelum Menjalankan Kode]
├── dataset/                         # 75 folder genuine (001-075) + 75 folder forgery (001_forg-075_forg)
│
└── [Terbuat Otomatis Saat Notebook Dijalankan]
    └── hasil_final_75subjek/
        ├── audit_dataset_75subjek.csv       # Audit jumlah citra per subjek
        ├── parameter_terpilih_per_fold.csv  # Parameter & k terbaik tiap metode x metrik x fold
        ├── prediksi_detail_per_citra.csv    # Prediksi per citra query (detail)
        ├── hasil_per_fold_final.csv         # Skor evaluasi per fold
        ├── ringkasan_final_mean_std.csv     # Rekap akhir (mean ± std lintas fold)
        ├── log_grid_search_final.csv        # Log pencarian grid parameter
        └── checkpoint_*.pkl / cache fitur    # Progres grid search untuk resume otomatis
```

---

## Prasyarat & Panduan Instalasi

### 1. Perangkat Lunak
* **Python 3.10+**

### 2. Instalasi Dependensi Python
Buat dan aktifkan *virtual environment* (`venv`) terlebih dahulu:

```powershell
# 1. Buat virtual environment
python -m venv venv

# 2. Aktivasi virtual environment
# Windows (PowerShell/CMD):
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 3. Perbarui pip dan instal seluruh dependensi
python -m pip install --upgrade pip
pip install -r requirements.txt
```

`requirements.txt` mencakup: `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `tqdm`.

---

## Cara Menjalankan Eksperimen

1. Siapkan folder `dataset/` berisi 75 subjek dengan struktur `dataset/001/`, `dataset/001_forg/`, ... `dataset/075/`, `dataset/075_forg/` (10 citra genuine + 10 citra forgery per subjek).
2. Buka **`Pipeline_Final_VerifikasiTandaTangan_75Subjek.ipynb`** menggunakan VS Code atau Jupyter Notebook, lalu pilih kernel Python dari `venv` yang telah dibuat.
3. Jalankan sel secara berurutan dari atas ke bawah:
   * **Cell 1–2 — Konfigurasi & Audit Dataset:** Memindai 75 subjek, memvalidasi jumlah citra per subjek (target 10+10), dan menyimpan audit ke CSV.
   * **Cell 3 — Prapemrosesan Citra:** Konversi *grayscale*, *auto-cropping*, dan *resize* ke 256×256 piksel.
   * **Cell 4 — Ekstraksi Fitur (K1–K4):** Binarisasi (Otsu/Adaptive Gaussian) + deteksi tepi (Canny/Sobel) menjadi vektor fitur, dengan *caching* agar fitur yang sama tidak dihitung ulang.
   * **Cell 5 — Pembagian Enrollment & 5-Fold CV:** Split subjek *pool*/*test* per fold serta pemilihan citra *enrollment* vs *query*.
   * **Cell 6 — Distance Metric & Threshold:** Perhitungan Euclidean/Dice/Jaccard Distance dan ambang *writer-dependent* per subjek.
   * **Cell 7 — Grid Parameter:** 114 kandidat parameter (16 pada K1, 32 pada K2, 18 pada K3, 48 pada K4).
   * **Cell 8–9 — Checkpoint & Grid Search Nested:** Pencarian parameter+k terbaik di data *pool*, lalu evaluasi ke subjek *test*; progres tersimpan otomatis sehingga proses dapat **dilanjutkan** jika terhenti di tengah jalan (*kernel crash*, listrik mati, dsb.) tanpa mengulang dari nol.
   * **Cell 10 — Ringkasan Final:** Agregasi skor (*mean* ± *std*) lintas 5 fold per metode dan metrik jarak.
   * **Cell 11 — Grafik Perbandingan:** Visualisasi *accuracy* dan HTER dengan *error bar*.
   * **Cell 12 (opsional) — Diagnostik Fold Bermasalah:** Mencari subjek penyebab fold tertentu memiliki akurasi rendah.

---

## Ringkasan Hasil Utama

### 1. Dataset
* **Sumber:** *Signature Verification Dataset* — Kaggle (Akashgundu).
* 75 subjek pertama dari 686 subjek yang tersedia, dengan total **1.500 citra** (750 genuine, 750 skilled forgery).

### 2. Kinerja Verifikasi (12 Kombinasi Konfigurasi × Metrik Jarak, lintas 5 fold)

| Kombinasi | Accuracy | F1-Macro | HTER | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: |
| **K2 – Euclidean (terbaik)** | **68,50% ± 6,25%** | 66,82% ± 5,79% | **32,49% ± 5,00%** | **74,60% ± 3,08%** |
| K2 – Jaccard | 67,92% ± 7,37% | 66,37% ± 6,47% | 32,56% ± 4,36% | 72,66% ± 4,36% |
| K1 – Euclidean (baseline) | 68,08% ± 3,47% | 66,38% ± 2,85% | 33,13% ± 2,14% | 73,17% ± 2,03% |

### 3. Rincian Hasil Uji (Agregat 1.200 Citra Query Lintas 5 Fold, K2 + Euclidean)

| True Rejection (TR) | True Acceptance (TA) | False Acceptance (FA) | False Rejection (FR) |
| :---: | :---: | :---: | :---: |
| 536 | 286 | 214 | 164 |

### 4. Temuan Utama
* **K2 (Adaptive Gaussian + Canny) dengan Euclidean Distance** memberikan kinerja rata-rata terbaik, tetapi variasi antar-*fold*-nya lebih besar daripada K1 — kinerja rata-rata terbaik tidak selalu berarti paling stabil.
* **Euclidean Distance** konsisten menghasilkan HTER terendah pada seluruh konfigurasi (K1–K4), karena mempertahankan nilai kontinu template rata-rata, sementara Dice dan Jaccard membinerisasi kembali template pada ambang 0,5 sehingga kehilangan informasi frekuensi piksel.
* **Keterbatasan:** pencocokan peta tepi dilakukan secara piksel-demi-piksel (*pixel-wise*), sehingga vektor fitur belum invarian terhadap rotasi, kemiringan, atau pergeseran spasial nonlinier pada tanda tangan asli.

---

## Penulis

* **Maulina Putri Andinha,**
  **Farel Muslimin,**
  **Muh. Tata Ramadhan,**
  **Muhammad Fadhlullah Khalilullah Taqwal Qulub,**
  **Dyah Dharma Andayani**
  Universitas Negeri Makassar
