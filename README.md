# Brain Tumor MRI Classification with CNN

Proyek deep learning untuk mengklasifikasikan citra MRI otak menggunakan Convolutional Neural Network (CNN).

## Pipeline

1. Memuat dataset citra MRI.
2. Melakukan resize, normalisasi, dan augmentasi.
3. Membagi data menjadi train dan validation.
4. Melatih model CNN.
5. Mengevaluasi loss, akurasi, dan prediksi per kelas.

## Teknologi

- Python
- TensorFlow dan Keras
- NumPy dan Pandas
- OpenCV
- Matplotlib

## Isi Repositori

- `Tumor_Otak (1).ipynb` — notebook preprocessing, training, dan evaluasi.
- `brain_tumor_dataset-20241228T093027Z-001.zip` — arsip dataset yang digunakan dalam eksperimen.

## Instalasi

```bash
pip install tensorflow numpy pandas matplotlib opencv-python jupyter
```

## Menjalankan

```bash
git clone https://github.com/Rhefanza/Classification-Brain-Tumor-Image-Classification-.git
cd Classification-Brain-Tumor-Image-Classification-
jupyter notebook "Tumor_Otak (1).ipynb"
```

Sesuaikan path dataset pada notebook sebelum menjalankan seluruh sel.

## Evaluasi yang Disarankan

Selain akurasi, periksa confusion matrix, precision, recall, dan F1-score setiap kelas. Pastikan pemisahan data mencegah citra dari pasien yang sama masuk ke train dan validation.

## Disclaimer

Proyek ini dibuat untuk pembelajaran dan eksperimen. Model bukan alat diagnosis medis dan tidak boleh menggantikan penilaian tenaga kesehatan.
