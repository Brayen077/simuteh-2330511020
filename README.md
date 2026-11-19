# SIMUTEH: Analisis Citra Daun Teh (v0.3-morfologi)

Praktikum P5–P6 Computer Vision
**Try Dymaz Prayoga · NIM 2330511020 · Kelas 7A · SEED = 1020**
Repository: https://github.com/Brayen077/simuteh-2330511020

SIMUTEH membantu petugas sortir kelompok tani teh rakyat menilai bercak cacar daun dari foto ponsel. Keluarannya persentase luas bercak dan saran kelas mutu (Sehat, Bercak Ringan, Bercak Berat); keputusan akhir tetap di tangan petugas. Tahap ini mencakup **deteksi tepi (P5)** dan **analisis bercak berbasis morfologi (P6)**.

## Isi folder

```
simuteh-2330511020/
├── data/sintetis/        # 60 citra SEED 1020 (dibangkitkan ulang, tidak diunggah ke git)
├── notebook/
│   ├── P5_tepi.ipynb         # gradien, operator tepi, Canny, keputusan pemakaian tepi
│   └── P6_morfologi.ipynb    # morfologi, komponen terhubung, modul bercak.py
├── src/
│   ├── buat_dataset_sintetis.py  # SEED = 1020
│   ├── utils_cv.py
│   ├── praproses.py              # modul praproses adaptif dari P1–P4
│   ├── utils_tepi.py             # kode awal P5–P6
│   └── bercak.py                 # modul analisis bercak (dipakai mulai P7)
├── hasil/                # gambar, CSV, param_praproses.json, param_bercak.json
├── laporan/              # laporan dan slide
├── requirements.txt
└── README.md
```

## Cara menjalankan

```bash
pip install -r requirements.txt
python src/buat_dataset_sintetis.py      # dari folder utama; membuat data/sintetis/
cd notebook
python -m jupyter nbconvert --to notebook --execute --inplace P5_tepi.ipynb
python -m jupyter nbconvert --to notebook --execute --inplace P6_morfologi.ipynb
```

Notebook dijalankan dari dalam folder `notebook/` karena memakai path `../`.

## Reprodusibilitas

| Hal | Nilai |
|---|---|
| SEED dataset | 1020 (4 digit terakhir NIM) |
| Dataset | 60 citra 640 × 480 (20 sehat, 20 ringan, 20 berat; 5 kondisi cahaya) |
| Pemeriksaan dataset | KB kanal R berat 7,33 dan ringan 6,21, sama dengan P1–P4; deteksi kondisi 60/60 |
| Lingkungan uji | Python 3.13, OpenCV 4.13.0, NumPy 2.3.5, pandas 2.2.3, scikit-image 0.26.0 |
| Parameter | `hasil/param_praproses.json`, `hasil/param_bercak.json` |

## Ringkasan hasil

**Deteksi tepi (P5, 40 citra berbercak, kanal R sesudah praproses)**

| Operator | F1 |
|---|---|
| Sobel T = 100 | 0,926 |
| Prewitt T = 75 | 0,935 |
| LoG sigma 3 | 0,941 |
| Canny 30/90, sigma 2 | 0,978 |
| `canny_persentil` q = 98, sigma 2 | **0,990** (simpangan antarkondisi 0,006) |

Tepi tidak dipakai untuk menghitung luas (isi kontur Canny IoU 0,24/0,37); `canny_persentil` dipakai sebagai pemeriksa batas bercak.

**Analisis bercak (P6, 60 citra)**

| Ukuran | Parameter bawaan | Parameter final |
|---|---|---|
| Galat absolut rerata persen bercak | 0,290 | **0,278** |
| Korelasi persen prediksi vs acuan | 0,977 | 0,977 |
| Akurasi kelas | 0,933 | 0,933 (56/60) |
| Galat jumlah bercak rerata | 0,68 | **0,20** |
| Daun sehat dinilai berbercak | 0 | 0 |

Kesalahan kelas: teh_030 dan teh_034 (ringan → Sehat, ambang global pada citra teduh/pudar) serta teh_043 dan teh_048 (berat → Ringan, bercak bertumpuk terbuang oleh syarat bentuk pada kondisi terang). Waktu praproses + `analisis_daun` ±8,4 ms per citra.

## Keterbatasan

Bercak sintetis selalu bundar, bayangan selalu jatuh dari kiri ke kanan, dan parameter dipilih serta diuji pada data yang sama, sehingga akurasi masih optimistis. Rencana P7: ambang lokal/adaptif, top-hat, pemisahan bercak bertumpuk, dan evaluasi dengan data uji terpisah.
