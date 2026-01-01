# RFMT Customer Segmentation Analysis

Proyek ini melakukan segmentasi pelanggan menggunakan analisis RFMT (Recency, Frequency, Monetary, Tenure) dengan algoritma K-Means Clustering untuk mengidentifikasi karakteristik dan perilaku pelanggan yang berbeda.

## 📋 Deskripsi

Analisis RFMT adalah metode segmentasi pelanggan yang memperluas model RFM tradisional dengan menambahkan dimensi **Tenure** (lama menjadi pelanggan). Proyek ini menggunakan data transaksi retail untuk mengelompokkan pelanggan berdasarkan:

- **Recency**: Seberapa baru pelanggan melakukan transaksi terakhir
- **Frequency**: Seberapa sering pelanggan melakukan transaksi
- **Monetary**: Total nilai transaksi pelanggan
- **Tenure**: Lama waktu pelanggan bertransaksi dengan bisnis

## 🗂️ Struktur Folder

```
RFMT_Analysis/
├── RFMT.ipynb                      # Notebook utama untuk analisis
├── Market_Basket_Analysis.csv      # Dataset transaksi retail
├── model_clustering.h5             # Model K-Means yang telah di-training
└── requirements.txt                # Daftar dependencies
```

## 📊 Dataset

Dataset menggunakan data transaksi retail dari **United Kingdom** yang mencakup:
- CustomerID
- BillNo (Invoice Number)
- Date (Tanggal transaksi)
- Quantity
- Price
- Country

## 🔧 Teknologi yang Digunakan

- **Python 3.x**
- **pandas**: Manipulasi dan analisis data
- **numpy**: Komputasi numerik
- **scikit-learn**: Algoritma machine learning (K-Means, PCA, preprocessing)
- **matplotlib & seaborn**: Visualisasi data
- **plotly**: Visualisasi interaktif 3D
- **yellowbrick**: Visualisasi model clustering

## 🚀 Cara Menjalankan

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Jalankan notebook:**
   - Buka `RFMT.ipynb` menggunakan Jupyter Notebook atau VS Code
   - Jalankan semua cell secara berurutan

## 📈 Workflow Analisis

### 1. Data Loading & Preprocessing
- Load dataset dari CSV
- Filter data untuk pelanggan United Kingdom
- Membersihkan missing values
- Membuat kolom TotalAmount

### 2. Feature Engineering
- Menghitung metrik RFMT untuk setiap pelanggan:
  - Recency: Jumlah hari sejak transaksi terakhir
  - Frequency: Jumlah transaksi unik
  - Monetary: Total nilai pembelian
  - Tenure: Lama waktu sejak transaksi pertama

### 3. Outlier Handling
- Deteksi outlier menggunakan metode IQR (Interquartile Range)
- Capping outlier ke batas IQR untuk mempertahankan data

### 4. Data Scaling
- Normalisasi data menggunakan MinMaxScaler
- Mengubah semua fitur ke skala 0-1

### 5. Penentuan Jumlah Cluster Optimal
Menggunakan berbagai metode evaluasi:
- **Elbow Method**: Menentukan titik "siku" pada kurva inertia
- **Silhouette Score**: Mengukur seberapa baik objek cocok dengan clusternya
- **Calinski-Harabasz Index**: Mengukur rasio dispersi antar cluster
- **AIC & BIC**: Untuk Gaussian Mixture Model

**Hasil**: Jumlah cluster optimal = **4 clusters**

### 6. K-Means Clustering
- Training model K-Means dengan 4 clusters
- Menyimpan model ke `model_clustering.h5`

### 7. Visualisasi & Evaluasi
- **3D Scatter Plot**: Visualisasi cluster dalam ruang 3D (Recency, Frequency, Monetary)
- **PCA Visualization**: Reduksi dimensi untuk visualisasi 2D dan 3D
- **Silhouette Plot**: Analisis kualitas cluster per segmen
- **Distribution Plots**: Distribusi pelanggan dan metrik RFMT per cluster
- **Violin Plots**: Distribusi detail metrik RFMT dalam setiap cluster

### 8. Cluster Profiling
- Inverse transformation untuk mendapatkan nilai asli
- Analisis karakteristik setiap cluster (mean, min, max)
- Interpretasi segmen pelanggan

## 📊 Hasil & Interpretasi

Model menghasilkan 4 segmen pelanggan dengan karakteristik berbeda yang dapat digunakan untuk:
- Strategi marketing yang lebih personal
- Program retensi pelanggan
- Identifikasi pelanggan high-value
- Pengembangan program loyalitas

## 💾 Output

- **model_clustering.h5**: Model K-Means yang telah di-training (dapat digunakan untuk prediksi cluster pelanggan baru)
- **Visualisasi**: Berbagai plot dan grafik untuk analisis segmen

## 📝 Catatan

- Data yang digunakan difokuskan pada pelanggan dari United Kingdom
- Outlier ditangani dengan metode capping untuk mempertahankan semua data
- Model dapat di-load kembali menggunakan `joblib.load("model_clustering.h5")`

## 👥 Penggunaan Model

Untuk menggunakan model yang sudah di-training:

```python
import joblib
import pandas as pd
from sklearn.preprocessing import MinMaxScaler

# Load model
model = joblib.load("model_clustering.h5")

# Persiapkan data baru (harus di-scale terlebih dahulu)
# ... proses data ...

# Prediksi cluster
cluster_labels = model.predict(scaled_data)
```

## 📚 Referensi

- RFMT Analysis untuk Customer Segmentation
- K-Means Clustering Algorithm
- Silhouette Analysis untuk validasi cluster

---

**Proyek ini adalah bagian dari Capstone Project untuk analisis segmentasi pelanggan menggunakan teknik machine learning.**
