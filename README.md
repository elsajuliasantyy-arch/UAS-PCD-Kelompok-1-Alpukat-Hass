# 🥑 Klasifikasi Tingkat Kematangan Buah Alpukat Hass

**Proyek UAS Pengolahan Citra Digital – Kelompok 1**

Program Studi Teknologi Informasi  
Universitas Teuku Umar  
Tahun Akademik 2026/2027

## 👥 Anggota Kelompok 1

| No. | Nama Lengkap | NIM | Peran dan Kontribusi |
|:---:|---|---|---|
| 1 | Umera | 2405903040099 | Ketua kelompok dan dokumentasi metodologi pengolahan citra digital |
| 2 | Puja Adi Saputra | 2405903040067 | Studi literatur, dokumentasi dataset, dan penelitian terdahulu |
| 3 | Zaka Alfarizi | 2405903040107 | Penyusunan pendahuluan dan perumusan masalah |
| 4 | Nadzila Audia Putri | 2405903040063 | Dokumentasi metode klasifikasi dan evaluasi E1 |
| 5 | Islamiyah Jannatun Khairah | 2405903040041 | Pembahasan hasil eksperimen E2, E3, dan E4 |
| 6 | Elsa Julia Santy | 2405903040026 | Pengolahan dataset, implementasi program, pelaksanaan eksperimen, dan evaluasi model |

## 📌 Deskripsi Proyek

Proyek ini membahas klasifikasi tingkat kematangan buah alpukat Hass menggunakan pengolahan citra digital, ekstraksi fitur warna, bentuk, dan tekstur, serta algoritma machine learning.

## 📊 Dataset

- Dataset: Hass Avocado Ripening Photographic Dataset
- Jumlah sampel penelitian: 600 citra
- Jumlah kelas: 5 tingkat kematangan
- Data latih: 473 citra
- Data uji: 127 citra
- Jumlah fitur: 30 fitur

### Akses Dataset dan Data Pendukung

- [Dataset Publik – Kaggle](https://www.kaggle.com/datasets/evanferrao23bai1262/hass-avocado-ripening-photographic-dataset)
- [Dataset Asli – Mendeley Data](https://doi.org/10.17632/3xd9n945v8.1)
- [Google Drive – Dataset dan Hasil Eksperimen Kelompok 1](https://drive.google.com/drive/folders/1t4FrlG6WAaCio1gb3ex3leUiTXd3Cr6v?usp=sharing)

## ⚙️ Metodologi

1. Pengumpulan dan pemeriksaan dataset
2. Preprocessing citra
3. Segmentasi Otsu dan operasi morfologi
4. Ekstraksi fitur warna, bentuk, dan tekstur
5. Pembagian data latih dan data uji
6. Pelatihan dan penyetelan model
7. Evaluasi hasil klasifikasi

## 🤖 Algoritma Klasifikasi

- K-Nearest Neighbors (kNN)
- Support Vector Machine (SVM)
- Naive Bayes
- Decision Tree

## 🧪 Skenario Eksperimen

| Eksperimen | Deskripsi |
|---|---|
| E1 | Perbandingan algoritma klasifikasi |
| E2 | Perbandingan kelompok fitur |
| E3 | Pengaruh penggunaan CLAHE |
| E4 | Analisis kesalahan klasifikasi |

## 🏆 Hasil Model Terbaik

Model terbaik: Support Vector Machine (SVM)

| Metrik Data Uji | Hasil |
|---|---:|
| Accuracy | 58,27% |
| Precision Macro | 59,38% |
| Recall Macro | 58,60% |
| F1-score Macro | 58,78% |

## 💻 Teknologi

- Python
- Google Colab
- OpenCV
- Scikit-learn
- NumPy
- Pandas
- Matplotlib

## 📂 Dokumentasi

Repositori ini digunakan sebagai dokumentasi pendukung proyek UAS Pengolahan Citra Digital Kelompok 1.

---

**Kelompok 1 | Teknologi Informasi | Universitas Teuku Umar**

## 💻 Cara Menjalankan Notebook

1. Unduh file `UAS_PCD_Kel1_Notebook.ipynb` dari repository ini.
2. Buka notebook menggunakan Google Colab.
3. Unduh file `dataset_klp_1.zip` melalui link Google Drive yang telah disediakan.
4. Buat folder `PCD_UAS_KELOMPOK_1` pada Google Drive pribadi.
5. Masukkan file dataset ZIP ke dalam folder tersebut.
6. Hubungkan Google Colab dengan Google Drive.
7. Pastikan lokasi dataset sesuai dengan path pada notebook.
8. Jalankan seluruh sel secara berurutan menggunakan Run All.

Notebook telah dilengkapi dengan output hasil pengolahan citra,
ekstraksi fitur, visualisasi, dan evaluasi model klasifikasi
sehingga hasil penelitian juga dapat dilihat tanpa menjalankan
ulang program.
