# Studi Kasus Clustering Dataset Wine

## Deskripsi Proyek

Proyek ini merupakan implementasi dan perbandingan algoritma clustering menggunakan **Wine Dataset** yang tersedia pada `Scikit-learn`.

Penelitian ini bertujuan untuk menganalisis dan membandingkan kinerja tiga pendekatan clustering, yaitu **K-Means, Self-Organizing Map (SOM-A), dan Self-Organizing Map (SOM-B)**.

Evaluasi dilakukan untuk mengetahui kualitas pengelompokan data, kesesuaian hasil clustering terhadap kelas asli, stabilitas algoritma, waktu komputasi, serta pengaruh perubahan hyperparameter terhadap performa SOM-B.

Seluruh proses eksperimen dilakukan menggunakan Python dan Jupyter Notebook.

## Tujuan

1. Melakukan eksplorasi dan preprocessing pada Wine Dataset.
2. Menentukan jumlah cluster optimal menggunakan Elbow Method dan Silhouette Score.
3. Mengimplementasikan algoritma K-Means, SOM-A, dan SOM-B.
4. Membandingkan kualitas hasil clustering menggunakan metrik evaluasi internal dan eksternal.
5. Menguji stabilitas hasil clustering terhadap perubahan random seed.
6. Menganalisis perbandingan waktu komputasi setiap algoritma.
7. Memvisualisasikan hasil clustering dan topologi SOM.
8. Melakukan eksperimen hyperparameter untuk mengetahui pengaruh perubahan ukuran grid terhadap performa SOM-B.

## Dataset

Dataset yang digunakan adalah **Wine Dataset** dari modul `sklearn.datasets`.

| Informasi | Keterangan |
|---|---|
| Nama Dataset | Wine |
| Sumber | Scikit-learn |
| Jumlah sampel | 178 |
| Jumlah fitur | 13 fitur numerik |
| Jumlah kelas asli | 3 kelas |
| Jenis data | Numerik |
| Jenis pembelajaran | Unsupervised Learning |

**Catatan:** Label kelas asli hanya digunakan untuk evaluasi eksternal dan analisis hasil clustering. Label tersebut tidak digunakan sebagai masukan dalam proses pelatihan algoritma clustering.

## Teknologi dan Library

| Library | Fungsi |
|---|---|
| NumPy | Operasi numerik dan pengolahan array. |
| Pandas | Pengolahan dan analisis data berbentuk tabel. |
| Matplotlib | Pembuatan visualisasi dan grafik. |
| Seaborn | Visualisasi statistik. |
| Scikit-learn | Dataset Wine, preprocessing, K-Means, PCA, dan evaluasi clustering. |
| SciPy | Optimasi dan Hungarian Algorithm untuk penyelarasan label cluster. |
| MiniSom | Implementasi Self-Organizing Map. |
| Joblib | Penyimpanan dan pemuatan model clustering. |
| Jupyter | Menjalankan eksperimen dalam notebook interaktif. |

## Metodologi Penelitian

### 1. Eksplorasi Data (Exploratory Data Analysis)

Eksplorasi data dilakukan untuk memahami karakteristik dataset sebelum proses clustering.

Tahapan yang dilakukan meliputi:

- Memeriksa struktur dan dimensi dataset.
- Menampilkan statistik deskriptif.
- Memeriksa nilai hilang (*missing values*).
- Memeriksa data duplikat.
- Menganalisis rentang skala setiap fitur.

### 2. Preprocessing Data

Seluruh fitur numerik distandardisasi menggunakan metode **Z-Score Standardization** melalui `StandardScaler`.

Standardisasi dilakukan agar setiap fitur memiliki skala yang sebanding sehingga fitur dengan rentang nilai besar tidak mendominasi proses pengukuran jarak.

### 3. Penentuan Jumlah Cluster Optimal

Penentuan jumlah cluster dilakukan menggunakan algoritma K-Means dengan menguji nilai k dari 2 sampai 10.

Metode evaluasi yang digunakan:

- **Elbow Method (SSE/Inertia):** mengamati perubahan nilai SSE untuk mengidentifikasi titik siku.
- **Silhouette Score:** mengukur kekompakan cluster dan pemisahan antar-cluster.

Berdasarkan hasil eksperimen, jumlah cluster yang digunakan dalam penelitian ini adalah **k = 3**.

### 4. Implementasi Algoritma Clustering

#### A. K-Means

K-Means digunakan sebagai algoritma pembanding untuk mengelompokkan data berdasarkan kedekatan terhadap centroid.

Konfigurasi:

| Parameter | Nilai |
|---|---:|
| Jumlah cluster | 3 |
| n_init | 10 |
| random_state | 42 |

#### B. SOM-A

SOM-A menggunakan jaringan Self-Organizing Map dengan grid satu dimensi berukuran 1 × 3. Setiap neuron merepresentasikan satu cluster, dan label sampel ditentukan berdasarkan neuron pemenang atau Best Matching Unit (BMU).

Konfigurasi:

| Parameter | Nilai |
|---|---:|
| Ukuran grid | 1 × 3 |
| Jumlah neuron | 3 |
| Sigma | 1.0 |
| Learning rate | 0.5 |
| Iterasi | 5.000 |
| Inisialisasi | Random |

#### C. SOM-B

SOM-B menggunakan grid dua dimensi berukuran 10 × 10 untuk memetakan karakteristik data ke dalam topologi neuron.

Bobot neuron SOM kemudian dikelompokkan menggunakan K-Means dengan jumlah cluster sebanyak tiga. Label cluster setiap sampel ditentukan berdasarkan BMU masing-masing.

Konfigurasi:

| Parameter | Nilai |
|---|---:|
| Ukuran grid | 10 × 10 |
| Jumlah neuron | 100 |
| Sigma | 1.5 |
| Learning rate | 0.5 |
| Iterasi | 5.000 |
| Inisialisasi bobot | PCA |
| Algoritma clustering bobot | K-Means |
| Jumlah cluster | 3 |

## Evaluasi Hasil Clustering

### 1. Evaluasi Internal

Evaluasi internal digunakan untuk mengukur kualitas cluster tanpa menggunakan label kelas asli.

Metrik yang digunakan:

- **Silhouette Score:** mengukur kekompakan sampel dalam cluster dan jarak pemisahan dari cluster lain. Nilai lebih tinggi menunjukkan hasil yang lebih baik.
- **Davies-Bouldin Index (DBI):** mengukur kemiripan antar-cluster. Nilai lebih rendah menunjukkan hasil yang lebih baik.
- **Calinski-Harabasz Index (CHI):** mengukur rasio dispersi antar-cluster terhadap dispersi dalam cluster. Nilai lebih tinggi menunjukkan hasil yang lebih baik.

### 2. Evaluasi Eksternal

Evaluasi eksternal dilakukan dengan membandingkan hasil clustering terhadap label kelas asli dataset Wine.

Metrik yang digunakan:

- **Adjusted Rand Index (ARI):** mengukur kesesuaian pengelompokan dengan memperhitungkan kemungkinan kesesuaian secara acak.
- **Normalized Mutual Information (NMI):** mengukur tingkat kesesuaian informasi antara hasil cluster dan kelas asli.
- **Purity:** mengukur proporsi anggota mayoritas dari setiap cluster terhadap keseluruhan sampel.

### 3. Pengujian Stabilitas Clustering

Pengujian stabilitas dilakukan menggunakan 10 random seed untuk mengetahui konsistensi hasil pengelompokan ketika inisialisasi algoritma berubah.

Pengujian dilakukan dengan membandingkan:

- ARI antarhasil clustering dari pasangan percobaan.
- ARI hasil clustering terhadap label kelas asli.

Hasil pengujian dirangkum menggunakan nilai rata-rata dan standar deviasi.

### 4. Perbandingan Waktu Komputasi

Waktu komputasi diukur untuk mengetahui durasi proses clustering masing-masing algoritma.

Perbandingan dilakukan terhadap waktu eksekusi K-Means, SOM-A, dan SOM-B berdasarkan pengukuran pada eksperimen.

## Eksperimen Hyperparameter SOM-B

Eksperimen hyperparameter dilakukan dengan mengubah ukuran grid SOM-B untuk menganalisis pengaruh jumlah neuron terhadap kualitas hasil clustering.

Tiga konfigurasi yang diuji:

| Konfigurasi | Ukuran Grid | Jumlah Neuron |
|---|---:|---:|
| SOM-B 1 | 5 × 5 | 25 |
| SOM-B 2 (Baseline) | 10 × 10 | 100 |
| SOM-B 3 | 15 × 15 | 225 |

Parameter lainnya dipertahankan:

| Parameter | Nilai |
|---|---:|
| Sigma | 1.5 |
| Learning rate | 0.5 |
| Iterasi | 5.000 |
| Jumlah cluster | 3 |
| Inisialisasi | PCA |
| Jumlah random seed | 5 |

Pengaruh perubahan ukuran grid dianalisis menggunakan metrik:

- SSE.
- Silhouette Score.
- Davies-Bouldin Index.
- Calinski-Harabasz Index.
- Adjusted Rand Index.
- Normalized Mutual Information.
- Purity.
- Quantization Error.
- Topographic Error.
- Waktu komputasi.

Hasil eksperimen digunakan untuk membandingkan pengaruh ukuran grid terhadap kualitas pemetaan dan pengelompokan data.

## Visualisasi

Visualisasi yang digunakan untuk mendukung analisis hasil eksperimen meliputi:

1. Grafik Elbow Method dan Silhouette Score.
2. Visualisasi hasil clustering menggunakan PCA 2D.
3. Perbandingan hasil clustering K-Means, SOM-A, dan SOM-B.
4. Confusion Matrix terhadap label kelas asli.
5. U-Matrix SOM-B untuk menggambarkan jarak antar-neuron.
6. Component Planes SOM-B untuk mengamati distribusi bobot setiap fitur.
7. Grafik pengujian stabilitas clustering.
8. Grafik perbandingan waktu komputasi.
9. Grafik eksperimen hyperparameter SOM-B.

## Struktur Folder Proyek

```text
TUGAS_AKHIR_PEMBELAJARAN_MESIN/
│
├── .venv/
│
├── clustering_wine_final.ipynb
│
├── requirements.txt
│
├── README.md
│
└── hasil/
    │
    ├── grafik/
    │   ├── elbow_silhouette.png
    │   ├── pca_2d_perbandingan.png
    │   ├── confusion_matrix_perbandingan.png
    │   ├── u_matrix_som_b.png
    │   ├── component_planes_som_b.png
    │   ├── stabilitas_ari.png
    │   ├── stabilitas_ari_antar_run.png
    │   ├── perbandingan_waktu.png
    │   └── ...
    │
    ├── tabel/
    │   ├── evaluasi_eksternal.csv
    │   ├── pengujian_stabilitas.csv
    │   ├── stabilitas_terhadap_label_asli.csv
    │   ├── nilai_ari_antar_run.csv
    │   ├── ari_per_seed.csv
    │   └── ...
    │
    ├── model/
    │   ├── kmeans_model.pkl
    │   ├── som_a_model.pkl
    │   ├── som_b_model.pkl
    │   └── som_b_kmeans_model.pkl
    │
    └── laporan/
        └── ...
```

*Catatan: Nama berkas grafik dan tabel di atas merupakan gambaran struktur hasil. Berkas yang dicantumkan perlu disesuaikan dengan nama berkas yang benar-benar dihasilkan oleh notebook.*

## Instalasi dan Penggunaan

### 1. Clone Repository

```bash
git clone <URL_REPOSITORY>
cd TUGAS_AKHIR_PEMBELAJARAN_MESIN
```

Ganti `<URL_REPOSITORY>` dengan alamat repository yang digunakan.

### 2. Membuat Virtual Environment

```bash
python -m venv .venv
```

### 3. Mengaktifkan Virtual Environment

Untuk Windows Git Bash:

```bash
source .venv/Scripts/activate
```

### 4. Menginstal Library

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Menjalankan Jupyter Notebook

```bash
jupyter notebook
```

Buka berkas:

```text
clustering_wine_final.ipynb
```

Jalankan setiap cell secara berurutan dari awal hingga akhir.

## Hasil Penelitian

Berdasarkan hasil pengujian utama yang telah diperoleh, ringkasan metrik evaluasi internal adalah sebagai berikut:

| Metrik | K-Means | SOM-A | SOM-B |
|---|---:|---:|---:|
| SSE | 1277.928489 | 1317.671863 | 1298.088675 |
| Silhouette Score | 0.284859 | 0.261967 | 0.279099 |
| Davies-Bouldin Index | 1.389188 | 1.422069 | 1.426598 |
| Calinski-Harabasz Index | 70.940008 | 66.161170 | 68.479329 |
| Quantization Error | 2.532749 | 2.697354 | 1.191419 |
| Topographic Error | — | 0.028090 | 0.056180 |

Berdasarkan metrik internal tersebut, K-Means menghasilkan Silhouette Score dan Calinski-Harabasz Index tertinggi serta Davies-Bouldin Index terendah di antara ketiga metode.

SOM-B memiliki Quantization Error paling rendah, yang menunjukkan bahwa sampel cenderung lebih dekat dengan neuron representatifnya berdasarkan pengukuran QE yang digunakan.

Waktu komputasi pada pengujian utama:

| Algoritma | Waktu Komputasi |
|---|---:|
| K-Means | 0.022396 detik |
| SOM-B | 0.155424 detik |
| SOM-A | 0.194478 detik |

K-Means memiliki waktu komputasi paling singkat pada pengujian tersebut.

Hasil evaluasi eksternal, stabilitas, dan eksperimen hyperparameter dianalisis lebih lanjut menggunakan tabel serta visualisasi yang dihasilkan dari notebook.

## Mata Kuliah

| Informasi | Keterangan |
|---|---|
| Mata Kuliah | Pembelajaran Mesin |
| Semester | Ganjil 2026/2027 |
| Kelas | IK24A |
| Studi Kasus | Clustering Dataset Wine |
| Metode | K-Means, SOM-A, dan SOM-B |

---

**Catatan:** Seluruh hasil dan interpretasi penelitian mengacu pada eksperimen yang dijalankan dalam notebook `clustering_wine_final.ipynb`.