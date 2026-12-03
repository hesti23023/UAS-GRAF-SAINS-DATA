# UAS GRAF SAINS DATA

## Klasifikasi Aktivitas dan Analisis Pola Pergerakan Pemain Gaelic Football Menggunakan Heterogeneous Graph Neural Network

### Deskripsi Proyek
Proyek ini bertujuan untuk mengklasifikasikan aktivitas pergerakan pemain Gaelic Football menggunakan pendekatan Heterogeneous Graph Neural Network (HGNN).

Penelitian ini membandingkan dua metode, yaitu:
1. Heterogeneous GraphSAGE
2. Heterogeneous Graph Attention Network (GAT)

### Dataset
Dataset yang digunakan adalah `gaa_actions.csv`, dengan informasi:
* 159.610 aktivitas
* 35 pemain
* 11 pertandingan
* 6 kategori aktivitas

### Pemodelan Graf
Graf heterogen terdiri dari tiga jenis node:
* Player
* Action
* Match

Dengan tiga jenis relasi:
* PERFORMS
* OCCURS_IN
* FOLLOWS

### Metode
* Heterogeneous GraphSAGE
* Heterogeneous GAT

### Evaluasi
* Accuracy
* Macro Precision
* Macro Recall
* Macro F1-score
* Confusion Matrix
