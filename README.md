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
