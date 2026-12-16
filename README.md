Tugas UAS: K-Means, PCA, & Q-Learning

Identitas Mahasiswa
Nama: Risma Nur Indriyani
NIM: 241011400326
Kelas: 05TPLE005 (Reg C)
random_state: 26 

Struktur Repositoriuas-machine-learning-<NIM>/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv

Ringkasan Hasil:
1. Bagian A – K-Means Clustering (Kopi_Data.csv)
a. Jumlah Cluster Terpilih (K): 4 
b. Inertia (K = 4): 23.6910
c. Silhouette Score (K = 4): 0.6325
d. Ringkasan Segmen: Pengelompokan pelanggan kedai kopi berdasarkan frekuensi kunjungan bulanan dan rata-rata belanja per kunjungan (dalam satuan asli via inverse_transform) untuk mendukung penentuan program promosi tiap segmen.

2. Bagian B – PCA + K-Means (Smartphone_Data.csv)
a. Explained Variance Ratio (2 Komponen): PC1 = 0.4452 (44.52%), PC2 = 0.3443 (34.43%), total 0.7895 (78.95%).
b. Jumlah Cluster Terpilih (K): 4 (pada ruang PCA 2D).
c. Silhouette Score (PCA 2D, K = 4): 0.7091 (NumPy) / 0.7101 (scikit-learn).
d. Ringkasan Segmen: Segmentasi smartphone berdasarkan 7 fitur terstandarisasi (Harga, RAM, Storage, Kamera, Baterai, Berat, Layar) dan diinterpretasikan kembali menggunakan fitur asli serta z-score heatmap dan biplot.

3. Bagian C – Q-Learning (Maze_Map.csv, 7 \times 9)
a. Environment & Reward: S start, G goal (+20), H lubang (-20, terminal), W tembok (-1), sel kosong (.) (-1), dan lumpur M (-10 default, non-terminal).
b. Jalur Optimal Terpelajari (mud_reward = -10): Memutar menghindari sel lumpur M (10 langkah, total reward 11).
c. Sensitivitas Reward Lumpur (-1, -2, -5, -10 & titik impas -3):
- Saat mud_reward bernilai -1 dan -2, agen memilih jalur pendek 8 langkah melewati lumpur (total reward 13 dan 12).
- Saat mud_reward bernilai -5 dan -10, agen memilih jalur memutar 10 langkah tanpa lumpur (total reward 11).
- Pada titik impas mud_reward = -3, kedua jalur memiliki total reward yang sama (11), sehingga pilihan rute pada 5 random_state berbeda dapat bervariasi akibat stokastisitas eksplorasi.
d. Eksperimen Hyperparameter (alpha & epsilon_decay): alpha yang terlalu kecil (0.01) memperlambat propagasi nilai goal dalam 500 episode, sedangkan epsilon_decay = 0.999 mempertahankan eksplorasi tinggi sehingga rata-rata reward selama training tetap rendah meskipun kebijakan greedy sudah menemukan jalur 10 langkah (reward = 11).

4. Bonus – Perbandingan dengan scikit-learn
Metrik utama (inertia, silhouette_score, explained_variance_ratio) dan pembagian cluster (pd.crosstab) konsisten antara implementasi NumPy dan scikit-learn, dengan perbedaan kecil pada batas cluster atau tanda (+/-) loading PCA yang disebabkan oleh pengaturan init / n_init pada KMeans serta arah vektor eigen/SVD pada PCA.