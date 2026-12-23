# Rencana Evaluation Metric

## 1. Tujuan Evaluasi
Evaluasi digunakan untuk mengukur kemampuan EfficientNet-B0 dalam mengklasifikasikan citra roti ke kelas `fresh` atau `moldy`. Pengujian akhir dilakukan satu kali pada data uji setelah pelatihan dan pemilihan konfigurasi terbaik pada data validasi selesai.

Kelas positif ditetapkan sebagai **`moldy`** agar nilai precision dan recall mudah ditafsirkan dalam konteks pendeteksian roti berjamur.

## 2. Confusion Matrix
Confusion matrix membandingkan label sebenarnya dengan prediksi model.

| | Prediksi `moldy` | Prediksi `fresh` |
|---|---:|---:|
| Aktual `moldy` | True Positive (TP) | False Negative (FN) |
| Aktual `fresh` | False Positive (FP) | True Negative (TN) |

- **TP:** gambar berjamur diprediksi berjamur.
- **FN:** gambar berjamur keliru diprediksi segar.
- **FP:** gambar segar keliru diprediksi berjamur.
- **TN:** gambar segar diprediksi segar.

## 3. Metrik dan Rumus
### Accuracy
Proporsi seluruh prediksi yang benar.

\[
Accuracy = \frac{TP + TN}{TP + TN + FP + FN}
\]

### Precision untuk kelas `moldy`
Dari semua gambar yang diprediksi berjamur, berapa bagian yang benar-benar berjamur.

\[
Precision = \frac{TP}{TP + FP}
\]

Precision rendah berarti banyak gambar segar yang salah ditandai sebagai berjamur.

### Recall untuk kelas `moldy`
Dari semua gambar yang benar-benar berjamur, berapa bagian yang berhasil dikenali.

\[
Recall = \frac{TP}{TP + FN}
\]

Recall rendah berarti banyak gambar berjamur yang terlewat. Dalam konteks inspeksi, FN perlu diperhatikan secara khusus.

### F1-score
Rata-rata harmonik precision dan recall.

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
\]

F1 membantu merangkum precision dan recall dalam satu angka. Pada perhitungan menggunakan pustaka `scikit-learn`, pembagian dengan nol ditangani dengan parameter `zero_division=0`.

## 4. Prosedur Evaluasi yang Benar
1. Audit label dan identifikasi gambar sumber serta turunannya.
2. Pisahkan dataset menjadi training, validation, dan test berdasarkan kelompok gambar sumber asli. Jangan membagi hasil augmentasi dari gambar yang sama ke subset berbeda.
3. Lakukan augmentasi hanya pada training set.
4. Latih model dengan training set dan gunakan validation set untuk memilih konfigurasi.
5. Setelah konfigurasi final ditetapkan, evaluasi pada test set yang belum digunakan selama pelatihan maupun pemilihan model.
6. Laporkan confusion matrix, accuracy, precision, recall, F1-score, jumlah sampel aktual per kelas, serta metode pembagian data.
7. Cantumkan seed, preprocessing, bobot pretrained, parameter pelatihan, dan versi dataset agar hasil dapat direproduksi.
8. Analisis kesalahan dengan meninjau false positive dan false negative. Gunakan Grad-CAM sebagai bantuan interpretasi pada contoh yang dipilih, bukan pengganti metrik.

## 5. Catatan Interpretasi
- Jika kelas tidak seimbang, accuracy saja dapat menyesatkan; baca bersama precision, recall, dan F1-score.
- Jika terdapat label yang salah atau meragukan, metrik yang dihitung terhadap label tersebut tidak mencerminkan kinerja sebenarnya.
- Jika gambar dari sumber yang sama muncul di training dan test, hasil dapat terlalu optimistis karena data leakage.
- Hasil dari dataset publik tidak langsung menunjukkan kinerja pada roti burger di gerai.
- Tidak boleh menyimpulkan limbah berkurang hanya berdasarkan metrik klasifikasi. Klaim itu membutuhkan evaluasi operasional terpisah.

## 6. Hasil Eksperimen

### 6.1 Ringkasan Metrik Data Uji (`n = 33`)
| Metrik | Nilai |
|---|---:|
| Jumlah sampel uji | 33 citra (11 `fresh`, 22 `moldy`) |
| TP / FP / FN / TN | 21 / 0 / 1 / 11 |
| Accuracy | 0,9697 (96,97%) |
| Precision (`moldy`) | 1,0000 (100,00%) |
| Recall (`moldy`) | 0,9545 (95,45%) |
| F1-score (`moldy`) | 0,9767 (97,67%) |
| Precision / Recall / F1 (`fresh`) | 0,9167 / 1,0000 / 0,9565 |
| Macro F1 | 0,9666 |
| ROC-AUC | 1,0000 |

### 6.2 Confusion Matrix Data Uji
| | Prediksi `moldy` | Prediksi `fresh` |
|---|---:|---:|
| Aktual `moldy` | 21 (TP) | 1 (FN) |
| Aktual `fresh` | 0 (FP) | 11 (TN) |

### 6.3 Hasil Evaluasi Per Sumber Data
Karena seluruh sampel kelas `fresh` berasal dari Roboflow V3, pengujian juga dihitung secara terpisah menurut sumber gambar untuk memeriksa kemungkinan bias latar belakang.

| Sumber Data Uji | Jumlah Sampel | Accuracy | Precision (`moldy`) | Recall (`moldy`) | F1-score (`moldy`) |
|---|---:|---:|---:|---:|---:|
| Keseluruhan | 33 | 96,97% | 100,00% | 95,45% | 97,67% |
| Roboflow V3 | 21 (11 `fresh`, 10 `moldy`) | 100,00% | 100,00% | 100,00% | 100,00% |
| Kaggle | 12 (seluruhnya `moldy`) | – | – | 91,67% | – |

## 7. Ringkasan Reproduksibilitas dan Analisis Kesalahan
- **Audit dan Pembersihan Data:** Dari 236 berkas awal (173 Roboflow V3 dan 63 Kaggle), seluruh gambar Kaggle diverifikasi secara visual sebagai roti berjamur. Sebanyak 7 berkas WebP unik dikonversi ke JPEG dan 3 duplikat visual (`moldy_bread (2).jpeg`, `moldy_bread (4).jpeg`, dan `moldy_bread (48).jpg`) dikarantina, sehingga tersisa 233 berkas bersih dari 163 kelompok foto sumber.
- **Pembagian Dataset:** Data dibagi secara terstratifikasi berdasarkan kelompok foto sumber (`seed = 42`) dengan rasio 65% latih, 15% validasi, dan 20% uji. Pada data validasi dan uji, hanya 1 citra representatif yang diambil per kelompok sumber (25 varian tambahan dikeluarkan) sehingga total 208 citra digunakan tanpa kebocoran data antar-subset:
  - **Training:** 150 citra dari 105 kelompok sumber (55 `fresh`, 95 `moldy`).
  - **Validation:** 25 citra dari 25 kelompok sumber (8 `fresh`, 17 `moldy`).
  - **Test:** 33 citra dari 33 kelompok sumber (11 `fresh`, 22 `moldy`).
- **Pengaturan Pelatihan:** Model menggunakan EfficientNet-B0 bobot pretrained `IMAGENET1K_V1` dengan masukan RGB berukuran 224 × 224 piksel dan normalisasi ImageNet (`mean = [0,485; 0,456; 0,406]`, `std = [0,229; 0,224; 0,225]`). Augmentasi hanya diterapkan pada data latih (pembalikan horizontal/vertikal, rotasi acak 20°, dan penyesuaian warna). Fungsi rugi menggunakan Cross-Entropy berbobot kelas (`1,3636` untuk `fresh` dan `0,7895` untuk `moldy`) dengan optimizer AdamW (`weight_decay = 1e-4`, `batch_size = 16`). Pelatihan dilakukan dalam dua fase: fase pertama selama 8 epoch hanya melatih lapisan klasifikasi (`lr = 1e-3`), lalu fase kedua selama 17 epoch membuka seluruh lapisan (`lr = 1e-4`, penjadwal `CosineAnnealingLR`). Model terbaik dipilih dari data validasi pada epoch ke-15 (`val_f1 = 1,0000`, `val_loss = 0,0052`).
- **Analisis Kesalahan dan Grad-CAM:** Pada data uji tidak ditemukan false positive (`FP = 0`) dan hanya terdapat satu false negative (`FN = 1`) pada berkas `kg_moldy_bread_2.jpg` dengan probabilitas kelas `moldy` sebesar 0,4071. Pada gambar tersebut, koloni jamur hanya tampak kecil di tepi bawah kiri roti sementara permukaan atas roti masih tampak kuning bersih. Visualisasi Grad-CAM menunjukkan bahwa pada prediksi `moldy` yang benar, aktivasi model terpusat pada area koloni jamur, sedangkan pada kasus false negative tersebut aktivasi prediksi `fresh` berfokus pada bagian roti yang bersih dan melewatkan tepi berjamur.
