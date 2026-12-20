# Studi Kasus Clustering Menggunakan K-Means dan Self-Organizing Map (SOM) pada Wine Dataset

## Deskripsi Tugas

Tugas ini merupakan implementasi dan perbandingan algoritma *clustering* menggunakan **Wine Dataset** yang tersedia pada library Scikit-learn.

Algoritma yang diterapkan terdiri atas tiga konfigurasi, yaitu **K-Means, Self-Organizing Map (SOM-A), dan Self-Organizing Map (SOM-B)**. Ketiganya digunakan untuk mengelompokkan data berdasarkan karakteristik fitur tanpa menggunakan label kelas asli dalam proses pembentukan cluster.

Evaluasi dilakukan untuk membandingkan kualitas hasil clustering, kesesuaian terhadap kelas asli, stabilitas hasil, waktu komputasi, serta pengaruh perubahan ukuran grid terhadap performa SOM-B.

Seluruh proses pengerjaan menggunakan Python dan Jupyter Notebook.

## Tujuan Pengerjaan

1. Melakukan eksplorasi dan preprocessing pada Wine Dataset.
2. Menentukan jumlah cluster menggunakan metode Elbow dan Silhouette Score.
3. Mengimplementasikan algoritma K-Means, SOM-A, dan SOM-B.
4. Membandingkan kualitas clustering menggunakan metrik evaluasi internal dan eksternal.
5. Menguji stabilitas hasil clustering terhadap perubahan random seed.
6. Membandingkan waktu komputasi setiap algoritma.
7. Memvisualisasikan hasil clustering dan struktur topologi SOM.
8. Menganalisis pengaruh perubahan ukuran grid terhadap performa SOM-B.

## Dataset

Dataset yang digunakan adalah **Wine Dataset** dari modul `sklearn.datasets.load_wine`.

| Informasi | Keterangan |
|---|---|
| Nama dataset | Wine |
| Sumber | Scikit-learn |
| Jumlah sampel | 178 |
| Jumlah fitur | 13 fitur numerik |
| Jumlah kelas asli | 3 kelas |
| Jenis data | Numerik |
| Jenis pembelajaran | Unsupervised Learning |

**Catatan:** Label kelas asli tidak digunakan sebagai masukan dalam proses pelatihan clustering. Label tersebut hanya digunakan untuk evaluasi eksternal dan analisis hasil.

## Teknologi dan Library

| Library | Fungsi |
|---|---|
| NumPy | Operasi numerik dan pengolahan array. |
| Pandas | Pengolahan dan analisis data berbentuk tabel. |
| Matplotlib | Pembuatan grafik dan visualisasi. |
| Seaborn | Visualisasi statistik. |
| Scikit-learn | Dataset Wine, preprocessing, K-Means, PCA, dan metrik evaluasi. |
| SciPy | Optimasi dan Hungarian Algorithm untuk penyelarasan label cluster. |
| MiniSom | Implementasi Self-Organizing Map. |
| Joblib | Penyimpanan dan pemuatan model. |
| Jupyter Notebook | Menjalankan eksperimen secara interaktif. |

## Tahapan Pengerjaan Tugas

### 1. Eksplorasi Data

Eksplorasi dilakukan untuk memahami karakteristik Wine Dataset sebelum proses clustering, meliputi:

- Memeriksa struktur dan dimensi dataset.
- Menampilkan statistik deskriptif.
- Memeriksa nilai hilang (*missing values*).
- Memeriksa data duplikat.
- Menganalisis rentang nilai setiap fitur.

Hasil pemeriksaan menunjukkan bahwa dataset tidak memiliki nilai hilang maupun data duplikat.

### 2. Preprocessing Data

Seluruh fitur numerik distandardisasi menggunakan metode **Z-Score Standardization** melalui `StandardScaler`.

Standardisasi dilakukan agar setiap fitur memiliki skala yang sebanding sehingga fitur dengan rentang nilai besar tidak mendominasi perhitungan jarak.

### 3. Penentuan Jumlah Cluster

Penentuan jumlah cluster dilakukan dengan menguji nilai \(k\) dari 2 hingga 10 menggunakan:

- **Elbow Method (SSE/Inertia):** mengamati perubahan nilai SSE untuk menentukan titik siku.
- **Silhouette Score:** mengukur kekompakan cluster dan pemisahan antarcluster.

Hasil eksperimen menunjukkan bahwa Silhouette Score tertinggi diperoleh pada \(k=3\), yaitu 0,284859. Pendekatan jarak geometris pada metode Elbow menunjukkan \(k=4\), sedangkan pendekatan turunan kedua menunjukkan \(k=3\).

Berdasarkan pertimbangan tersebut, jumlah cluster yang digunakan dalam konfigurasi utama adalah **3 cluster**.

### 4. Implementasi Algoritma Clustering

#### A. K-Means

K-Means digunakan sebagai algoritma pembanding untuk mengelompokkan data berdasarkan kedekatan terhadap centroid.

| Parameter | Nilai |
|---|---:|
| Jumlah cluster | 3 |
| `n_init` | 10 |
| `random_state` | 42 |

#### B. SOM-A

SOM-A menggunakan jaringan Self-Organizing Map dengan grid satu dimensi berukuran 1 × 3. Setiap neuron merepresentasikan satu cluster. Label sampel ditentukan berdasarkan neuron pemenang atau *Best Matching Unit* (BMU).

| Parameter | Nilai |
|---|---:|
| Ukuran grid | 1 × 3 |
| Jumlah neuron | 3 |
| Sigma | 1.0 |
| Learning rate | 0.5 |
| Iterasi | 5.000 |
| Inisialisasi | Random |

#### C. SOM-B

SOM-B menggunakan grid dua dimensi berukuran 10 × 10 yang terdiri atas 100 neuron. Setelah proses pelatihan SOM, bobot neuron dikelompokkan menggunakan K-Means menjadi tiga cluster. Label sampel ditentukan berdasarkan cluster dari neuron BMU masing-masing.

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
| `n_init` K-Means | 10 |
| `random_state` K-Means | 42 |

## Evaluasi Hasil Clustering

### 1. Evaluasi Internal

Evaluasi internal digunakan untuk mengukur kualitas cluster tanpa menggunakan label kelas asli.

Metrik yang digunakan:

- **SSE (Sum of Squared Errors):** mengukur jumlah kuadrat jarak sampel terhadap centroid cluster.
- **Silhouette Score:** mengukur kekompakan sampel dalam cluster dan pemisahan antarcluster. Nilai lebih tinggi menunjukkan hasil lebih baik.
- **Davies-Bouldin Index (DBI):** mengukur kemiripan antarcluster. Nilai lebih rendah menunjukkan hasil lebih baik.
- **Calinski-Harabasz Index (CHI):** mengukur rasio dispersi antarcluster terhadap dispersi dalam cluster. Nilai lebih tinggi menunjukkan hasil lebih baik.

### 2. Evaluasi Eksternal

Evaluasi eksternal dilakukan dengan membandingkan hasil clustering terhadap label kelas asli Wine Dataset.

Metrik yang digunakan:

- **Adjusted Rand Index (ARI):** mengukur kesesuaian hasil clustering dengan label kelas asli.
- **Normalized Mutual Information (NMI):** mengukur kesamaan informasi antara hasil clustering dan label asli.
- **Purity:** mengukur proporsi anggota mayoritas dari setiap cluster terhadap keseluruhan sampel.

### 3. Evaluasi Topologi SOM

Evaluasi topologi digunakan untuk mengetahui kemampuan SOM dalam merepresentasikan struktur data.

- **Quantization Error (QE):** mengukur rata-rata jarak data terhadap neuron pemenang (BMU). Nilai lebih rendah menunjukkan representasi data yang lebih dekat.
- **Topographic Error (TE):** mengukur proporsi data yang dua neuron terbaiknya tidak saling bertetangga. Nilai lebih rendah menunjukkan pelestarian topologi yang lebih baik.

### 4. Pengujian Stabilitas

Pengujian stabilitas dilakukan menggunakan 10 random seed untuk mengetahui konsistensi hasil clustering ketika inisialisasi algoritma berubah.

Stabilitas dianalisis melalui:

- ARI antarhasil clustering dari pasangan percobaan.
- ARI hasil clustering terhadap label kelas asli.
- Nilai rata-rata, standar deviasi, nilai minimum, dan nilai maksimum.

### 5. Perbandingan Waktu Komputasi

Waktu komputasi diukur untuk mengetahui durasi proses clustering masing-masing algoritma berdasarkan pengujian utama.

### 6. Visualisasi PCA

PCA (*Principal Component Analysis*) digunakan untuk mereduksi data menjadi dua komponen utama agar hasil clustering dapat divisualisasikan dalam bentuk dua dimensi.

Pada eksperimen ini, PC1 menjelaskan 36,20% varians dan PC2 menjelaskan 19,21% varians, sehingga total varians yang direpresentasikan sebesar 55,41%.

## Eksperimen Hyperparameter SOM-B

Eksperimen dilakukan dengan mengubah ukuran grid SOM-B untuk mengetahui pengaruh jumlah neuron terhadap kualitas pemetaan dan hasil clustering.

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
| Jumlah cluster akhir | 3 |
| Inisialisasi | PCA |
| Jumlah random seed | 5 |

Metrik yang digunakan untuk membandingkan setiap konfigurasi meliputi SSE, Silhouette Score, DBI, CHI, ARI, NMI, Purity, QE, TE, dan waktu komputasi.

### Ringkasan Hasil Eksperimen Grid SOM-B

Nilai berikut merupakan rata-rata hasil dari lima random seed.

| Ukuran Grid | QE | TE | ARI | Silhouette | Waktu (detik) |
|---|---:|---:|---:|---:|---:|
| 5 × 5 | 1,8943 | 0,0876 | 0,7384 | 0,2698 | 0,1775 |
| 10 × 10 | 1,2092 | 0,0899 | 0,8221 | 0,2790 | 0,2194 |
| 15 × 15 | 0,7007 | 0,0225 | 0,8778 | 0,2834 | 0,2954 |

Berdasarkan hasil tersebut, grid 15 × 15 memberikan hasil terbaik pada QE, TE, ARI, dan Silhouette Score. Namun, konfigurasi tersebut membutuhkan waktu komputasi paling lama dibandingkan dua ukuran grid lainnya.

## Ringkasan Hasil Eksperimen Utama

### 1. Evaluasi Internal

| Metrik | K-Means | SOM-A | SOM-B |
|---|---:|---:|---:|
| SSE | 1277,9285 | 1317,6719 | 1298,0887 |
| Silhouette Score | 0,2849 | 0,2620 | 0,2791 |
| Davies-Bouldin Index | 1,3892 | 1,4221 | 1,4266 |
| Calinski-Harabasz Index | 70,9400 | 66,1612 | 68,4793 |
| Quantization Error | 2,5327 | 2,6974 | 1,1914 |
| Topographic Error | — | 0,0281 | 0,0562 |

K-Means memperoleh hasil terbaik pada metrik internal berupa SSE, Silhouette Score, DBI, dan CHI. SOM-B memperoleh Quantization Error terendah, sedangkan SOM-A memperoleh Topographic Error terendah.

### 2. Evaluasi Eksternal

| Algoritma | ARI | NMI | Purity |
|---|---:|---:|---:|
| K-Means | 0,8975 | 0,8759 | 0,9663 |
| SOM-A | 0,6764 | 0,7483 | 0,8820 |
| SOM-B | 0,8819 | 0,8615 | 0,9607 |

K-Means memperoleh nilai evaluasi eksternal tertinggi pada ketiga metrik. SOM-B menghasilkan nilai yang mendekati K-Means, sedangkan SOM-A memperoleh nilai lebih rendah.

### 3. Waktu Komputasi

| Algoritma | Waktu Komputasi (detik) |
|---|---:|
| K-Means | 0,021203 |
| SOM-A | 0,116209 |
| SOM-B | 0,131761 |

K-Means memiliki waktu komputasi paling singkat pada pengujian utama.

### 4. Stabilitas terhadap Label Asli

| Algoritma | Rata-rata ARI | Standar Deviasi | Minimum | Maksimum |
|---|---:|---:|---:|---:|
| K-Means | 0,8992 | 0,0055 | 0,8975 | 0,9149 |
| SOM-A | 0,8222 | 0,0330 | 0,7723 | 0,8791 |
| SOM-B | 0,8208 | 0,0485 | 0,7605 | 0,9149 |

K-Means memiliki rata-rata ARI tertinggi dan standar deviasi terendah terhadap label asli.

Selain itu, berdasarkan perbandingan ARI antar-run, K-Means memperoleh rata-rata 0,9964, SOM-B 0,8708, dan SOM-A 0,8245. Hasil tersebut menunjukkan bahwa K-Means memiliki konsistensi hasil paling tinggi antarpercobaan.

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
9. Grafik eksperimen ukuran grid SOM-B.

## Struktur Folder Proyek

Struktur folder berikut disesuaikan dengan isi ZIP pengumpulan:

```text
K-Means-dan-SOM-Clustering-Wine-Dataset/
├── clustering_wine_fix.ipynb
├── README.md
├── requirements.txt
├── laporan/
│   └── LAPORAN TUGAS STUDI KASUS CLUSTERING.pdf
└── hasil/
    ├── grafik/
    │   ├── penentuan_jumlah_cluster.png
    │   ├── stabilitas_ari.png
    │   ├── stabilitas_ari_antar_run.png
    │   ├── perbandingan_waktu_komputasi.png
    │   ├── pca_2d_perbandingan.png
    │   ├── confusion_matrix_perbandingan.png
    │   ├── u_matrix_som_b.png
    │   └── component_planes_som_b.png
    ├── tabel/
    │   ├── eksperimen_ukuran_grid_som_b.csv
    │   ├── eksperimen_grid_som_b_per_seed.csv
    │   ├── ringkasan_eksperimen_grid_som_b.csv
    │   ├── evaluasi_eksternal.csv
    │   ├── pengujian_stabilitas.csv
    │   ├── stabilitas_terhadap_label_asli.csv
    │   ├── nilai_ari_antar_run.csv
    │   ├── ari_per_seed.csv
    │   └── perbandingan_waktu_komputasi.csv
    └── model/
        ├── kmeans_model.pkl
        ├── som_a_model.pkl
        ├── som_b_model.pkl
        └── som_b_kmeans_model.pkl
```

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
clustering_wine_fix.ipynb
```

Jalankan setiap cell secara berurutan dari awal hingga akhir.

### Metrik Evaluasi

Setiap konfigurasi dinilai menggunakan metrik internal, eksternal, stabilitas, kualitas peta topologi, dan efisiensi komputasi. Tidak ada satu metrik yang cukup untuk menilai kualitas clustering secara keseluruhan. Oleh karena itu, kesimpulan didasarkan pada beberapa metrik sekaligus.

| Kelompok Metrik | Nama Metrik | Interpretasi Nilai Baik | Membutuhkan Label Asli? |
|---|---|---|---|
| Internal | Silhouette Coefficient | Semakin besar (maksimum 1) | Tidak |
| Internal | Davies-Bouldin Index (DBI) | Semakin kecil | Tidak |
| Internal | Calinski-Harabasz Index (CHI) | Semakin besar | Tidak |
| Internal | Sum of Squared Errors (SSE) | Semakin kecil | Tidak |
| Eksternal | Adjusted Rand Index (ARI) | Semakin besar (maksimum 1) | Ya |
| Eksternal | Normalized Mutual Information (NMI) | Semakin besar (maksimum 1) | Ya |
| Eksternal | Purity | Semakin besar (maksimum 1) | Ya |
| Stabilitas | ARI antar-run dengan seed berbeda (rata-rata ± standar deviasi) | Rata-rata mendekati 1 dan standar deviasi kecil | Tidak |
| Kualitas Peta SOM | Quantization Error (QE) | Semakin kecil | Tidak |
| Kualitas Peta SOM | Topographic Error (TE) | Semakin kecil | Tidak |
| Efisiensi | Waktu komputasi (detik) | Semakin kecil | Tidak |

Metrik internal digunakan untuk mengevaluasi kualitas struktur cluster tanpa memerlukan label asli. Metrik eksternal membandingkan hasil clustering dengan label kelas pada dataset. Metrik stabilitas mengukur konsistensi hasil clustering pada percobaan dengan seed berbeda. Sementara itu, Quantization Error dan Topographic Error digunakan untuk mengevaluasi kualitas representasi serta struktur topologi peta SOM. Waktu komputasi digunakan untuk membandingkan efisiensi setiap konfigurasi.

## Kesimpulan Hasil Pengerjaan

Berdasarkan hasil eksperimen pada Wine Dataset, jumlah cluster yang digunakan adalah \(k=3\). K-Means menghasilkan kinerja terbaik pada evaluasi internal dan eksternal serta memiliki stabilitas paling tinggi. SOM-B menghasilkan performa yang mendekati K-Means dan memberikan informasi tambahan mengenai struktur topologi data melalui U-Matrix dan Component Planes.

Pada eksperimen ukuran grid SOM-B, konfigurasi 15 × 15 memberikan hasil kualitas clustering dan representasi topologi terbaik di antara tiga ukuran grid yang diuji, tetapi membutuhkan waktu komputasi lebih lama.

## Informasi Mata Kuliah

| Informasi | Keterangan |
|---|---|
| Mata Kuliah | Pembelajaran Mesin |
| Semester | Ganjil 2026/2027 |
| Kelas | IK24A |
| Studi Kasus | Clustering Dataset Wine |
| Algoritma | K-Means, SOM-A, dan SOM-B |
| Bahasa Pemrograman | Python |
| Media Eksperimen | Jupyter Notebook |

## Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1. | Ahmad Fauzan Syalwah | 241011057 |
| 2. | Muh Alif Ripaldi | 241011059 |
| 3. | Muhammad Aqsha Ridwan | 241011089 |
| 4. | Rezki Haedil Safitrah | 241011102 |

---

**Catatan:** Seluruh hasil dan pembahasan dalam README ini mengacu pada eksperimen tugas yang dijalankan menggunakan notebook `clustering_wine_fix.ipynb`.