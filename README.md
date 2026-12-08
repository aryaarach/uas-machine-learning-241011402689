# Tugas UAS Machine Learning: K-Means, PCA, & Q-Learning

**Identitas Mahasiswa**
- **Nama**  : Arya Rachman Indrawan
- **NIM**   : 241011402689
- **Kelas** : Reg B
- **`random_state`** : `89` (2 digit terakhir NIM)

---

## Ringkasan Hasil

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **K Terpilih**: **4** (Elbow Method dan Silhouette Score sama-sama menunjukkan titik optimal di $K = 4$).
- **Inertia ($K = 4$)**: `23.6910`
- **Silhouette Score ($K = 4$)**: `0.6325`
- **Profil Cluster**:
  - **Cluster 0 (30 pelanggan)** – *Pelanggan Jarang & Hemat* (rata-rata 4,47 kunjungan/bulan, Rp47,37 ribu)
  - **Cluster 1 (24 pelanggan)** – *Pelanggan Sultan / Royal* (rata-rata 10,33 kunjungan/bulan, Rp121,79 ribu)
  - **Cluster 2 (35 pelanggan)** – *Pelanggan Harian Hemat* (rata-rata 21,80 kunjungan/bulan, Rp27,91 ribu)
  - **Cluster 3 (31 pelanggan)** – *Pelanggan Reguler Seimbang* (rata-rata 13,87 kunjungan/bulan, Rp75,81 ribu)

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance Ratio**:
  - `PC1`: **44.52%** (didominasi `Harga`, `RAM`, `Storage`, `Kamera` → *Kelas Harga & Performa*)
  - `PC2`: **34.43%** (didominasi `Berat`, `Baterai`, `Layar` → *Ukuran Fisik & Kapasitas Baterai*)
  - **Total 2 Komponen (PC1 + PC2)**: **78.95%** (untuk $\ge 80\%$ dibutuhkan 3 komponen = **85.81%**)
- **K Terpilih pada Ruang PCA**: **4** (Inertia = `57.9853`, Silhouette Score = `0.7091`)
- **Konsistensi PCA 2D vs 7 Fitur Scaled**: **117 / 120** smartphone (97,5%) berada pada cluster yang bersesuaian (`3` berbeda di area perbatasan).

### Bagian C – Q-Learning (`Maze_Map.csv`)
- **Ukuran Labirin**: $7 \times 9$ dengan sel lumpur `M` (`reward = -10`, `done = False`).
- **Performa Training**: Rata-rata total reward meningkat dari **-48,98** (50 episode awal) menjadi **+10,30** (50 episode akhir); agen mulai konsisten mencapai `G` sejak episode **201**.
- **Jalur Policy Terbaik (`reward lumpur = -10`)**:
  - **10 langkah**, **Total Reward = +11**, **Tidak melewati lumpur** (memilih rute memutar lewat `(2,2) → (3,2) → (4,2)` dibandingkan rute lewat lumpur 8 langkah yang ber-reward `+4`).
- **Titik Impas Reward Lumpur**: `reward = -3` (kedua jalur menghasilkan total reward sama yaitu `+11`).

### Bonus – Perbandingan dengan `scikit-learn`
- Implementasi NumPy sendiri menghasilkan **inertia, silhouette score, explained variance ratio, loading PCA, dan pembagian cluster (`pd.crosstab`) yang identik** dengan `scikit-learn` baik pada Bagian A maupun Bagian B.

---

## Struktur Repositori

```
uas-machine-learning-241011402689/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```
