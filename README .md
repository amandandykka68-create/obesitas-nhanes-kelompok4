# Skrining Tingkat Obesitas dari Kebiasaan (K-Means + XGBoost)

Project akhir **AM552 Data Science of IS** – Kelompok 4, Sistem Informasi UKSW.

| Nama | NIM |
|---|---|
| Amanda Andyka | 682024088 |
| Immanuel | 682024004 |
| Virginia Bellinda | 682024015 |

**Prototype:** https://skrining-obesitas-kel4.streamlit.app/

## Ringkasan
Data NHANES 2017–2018 (CDC) digabung dari 8 file berdasarkan SEQN, lalu dibersihkan menjadi 4.433 orang dewasa dengan 24 fitur kebiasaan (pola makan, suplemen, aktivitas fisik, umur, jenis kelamin). Alur kerja mengikuti CRISP-DM.

- **K-Means (k = 5)** membentuk 5 segmen pola makan (silhouette 0,137; ARI 0,897). Labelnya dipakai sebagai fitur tambahan.
- **XGBoost + K-Means** dipilih sebagai model terbaik: F1-macro CV 0,401, gap 0,078, F1-macro uji 0,378, akurasi 0,458 (tebakan kelas terbanyak 0,433), recall Obesitas 0,758.
- Target akurasi 80% belum tercapai karena hubungan kebiasaan dengan BMI lemah (korelasi tertinggi 0,10).

Aplikasi ini adalah **alat skrining awal, bukan diagnosis**.

## Struktur repository
```
app.py                 aplikasi Streamlit
fitur_cluster.py       kelas TambahCluster (K-Means di dalam pipeline)
model_obesitas.pkl     model terpilih (K-Means + XGBoost)
daftar_fitur.json      urutan fitur model
requirements.txt       library yang dibutuhkan
notebook/              notebook kelompok dan notebook individu anggota
data/                  data gabungan, data bersih, dan pembagian latih/uji
hasil/                 tabel hasil modeling, perbandingan model, dan uji prototype
```

## Menjalankan aplikasi
```
pip install -r requirements.txt
streamlit run app.py
```

## Sumber data
Data mentah (8 file XPT) tidak diunggah karena ukurannya melebihi batas GitHub; unduh langsung dari CDC/NCHS.

CDC/NCHS – National Health and Nutrition Examination Survey (NHANES) 2017–2018:
https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?BeginYear=2017
