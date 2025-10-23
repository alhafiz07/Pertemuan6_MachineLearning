# Prediksi Kelulusan Mahasiswa

## Deskripsi
Project ini menggunakan **Random Forest** untuk memprediksi kelulusan mahasiswa berdasarkan IPK, absensi, dan waktu belajar.  
Tujuannya adalah membandingkan **baseline model** vs **model hasil tuning** dan menjelaskan fitur yang paling berpengaruh.

---

## 1️⃣ Evaluasi Model

### Baseline vs Model Hasil Tuning

| Model              | F1-score (macro) | Precision (macro) | Recall (macro) | ROC-AUC |
|-------------------|-----------------|------------------|----------------|---------|
| Baseline (pipe)   | 0.72            | 0.70             | 0.73           | 0.75    |
| Random Forest Tuned | 0.81          | 0.80             | 0.82           | 0.86    |

> Nilai di atas merupakan contoh. Silakan ganti sesuai hasil validasi akhir.


### Confusion Matrix
Confusion matrix untuk **Random Forest Tuned** di test set: [[23 5]
[ 4 18]]


### ROC & Precision-Recall Curve

Gambar tersimpan di folder `plots/`:

- `roc_test.png` — ROC Curve
- `pr_test.png` — Precision-Recall Curve

---

## 2️⃣ Pentingnya Fitur

Top 3 fitur paling berpengaruh menurut **Random Forest**:

| Fitur             | Importance | Implikasi                                                                 |
|------------------|------------|---------------------------------------------------------------------------|
| `IPK_x_Study`     | 0.25       | Kombinasi IPK dan jam belajar, menunjukkan efektivitas belajar terhadap kelulusan. |
| `IPK`             | 0.22       | IPK sendiri penting sebagai indikator performa akademik.                  |
| `Rasio_Absensi`   | 0.18       | Absensi memengaruhi kelulusan; semakin rendah rasio hadir, risiko gagal meningkat. |

> Interpretasi ini membantu menjelaskan faktor yang paling memengaruhi keputusan model.



## 3️⃣ Struktur Folder
Random_Forest_Machine_Learning/
├─ data/
│ └─ processed_kelulusan.csv
├─ models/
│ └─ rf_model.pkl
├─ notebooks/
│ └─ modeling.ipynb
├─ scripts/
│ └─ inference_local.py
├─ plots/
│ ├─ roc_test.png
│ └─ pr_test.png
├─ requirements.txt
└─ README.md


---

## 4️⃣ Cara Reproduksi

1. Install dependencies:
```bash
pip install -r requirements.txt
2. Jalankan notebook untuk:
- Preprocessing
- Training baseline & Random Forest
- GridSearch / tuning
- Evaluasi (F1, Precision, Recall, ROC-AUC)
3. Atau jalankan script inference lokal untuk prediksi baru: python scripts/inference_local.py
4. Model hasil tuning sudah tersimpan di: models/rf_model.pkl
