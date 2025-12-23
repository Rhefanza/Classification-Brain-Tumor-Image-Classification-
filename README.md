# Classification-Brain-Tumor-Image-Classification-
classification of x-ray images
# Klasifikasi Tumor Otak Menggunakan Convolutional Neural Network (CNN) 🧠🔬

Proyek ini bertujuan untuk mendeteksi dan mengklasifikasikan jenis tumor otak dari citra MRI menggunakan pendekatan *Deep Learning* dengan arsitektur **Convolutional Neural Network (CNN)**.

## 📌 Deskripsi Proyek
Deteksi dini tumor otak sangat krusial dalam dunia medis. Proyek ini mengimplementasikan model saraf tiruan untuk membedakan kategori tumor otak dari dataset gambar MRI secara otomatis.

### Tahapan Utama:
* **Dataset Loading**: Mengimpor dataset citra MRI tumor otak.
* **Image Preprocessing**: Melakukan normalisasi, *resizing* gambar ke ukuran (150, 150), dan augmentasi data untuk meningkatkan performa model.
* **Arsitektur Model**: Membangun model CNN menggunakan library Keras/TensorFlow.
* **Training**: Proses pelatihan model dengan pembagian data *training* dan *validation*.
* **Evaluasi**: Mengukur tingkat akurasi dan *loss* melalui visualisasi grafik.

## 🛠️ Teknologi & Library
* **Bahasa**: Python
* **Deep Learning Framework**: `TensorFlow` & `Keras`
* **Data Manipulation**: `NumPy`, `Pandas`
* **Visualization**: `Matplotlib`
* **Image Processing**: `OpenCV` (cv2)

## 📊 Detail Model CNN
Model ini disusun dengan beberapa lapisan utama meliputi:
1. **Conv2D**: Untuk ekstraksi fitur gambar.
2. **MaxPooling2D**: Untuk reduksi dimensi spasial.
3. **Flatten**: Mengubah matriks menjadi vektor linear.
4. **Dense Layer (Fully Connected)**: Untuk klasifikasi akhir dengan fungsi aktivasi *Softmax* atau *Sigmoid*.

## 📂 Cara Penggunaan
1. Pastikan dataset tumor otak sudah tersedia di direktori yang sesuai.
2. Jalankan dependensi:
   ```bash
   pip install tensorflow numpy matplotlib opencv-python
