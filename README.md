# Segmentasi Pelanggan Grosir dengan Clustering

Tugas Proyek mata kuliah **Fundamental Data Science**.

## Anggota Kelompok
| Nama | NIM | Peran | Tugas |
|---|---|---|---|
| Fina Nailatul Izzah | 25523264 | Ketua | Koordinasi, preprocessing, repository GitHub |
| Endah Ayu Inten Sari | 25523254 | Anggota | EDA dan visualisasi |
| Chelsy Alfaddhillah | 25523272 | Anggota | Pemodelan dan evaluasi |
| Aqila Sabrina | 25523097 | Anggota | Profil cluster, analisis, kesimpulan |

## Rumusan Masalah
Kelompok pelanggan apa saja yang ada pada distributor grosir berdasarkan pola belanja tahunannya? Hasilnya ditujukan bagi tim pemasaran, penjualan, dan logistik.

## Dataset
[Wholesale Customers, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/292/wholesale+customers): 440 baris, 6 fitur numerik (Fresh, Milk, Grocery, Frozen, Detergents_Paper, Delicatessen).

## Metode
1. Preprocessing: cek nilai hilang dan duplikat, transformasi log, StandardScaler
2. Exploratory Data Analysis
3. Pemodelan: K-Means dan Hierarchical Clustering (ward)
4. Evaluasi: Silhouette Score dan Davies-Bouldin Index

## Hasil
| Model | Cluster | Silhouette | Davies-Bouldin |
|---|---|---|---|
| **K-Means** | 2 |
