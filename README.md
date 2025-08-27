# Klasifikasi Citra Orang Dewasa vs. Anak-anak dengan PyTorch

Proyek ini adalah implementasi model *deep learning* untuk melakukan klasifikasi citra biner, yaitu membedakan antara gambar orang dewasa dan anak-anak. Model ini dibangun menggunakan PyTorch dengan memanfaatkan teknik *transfer learning* dari arsitektur ResNet-18.

## Deskripsi

Tujuan utama dari proyek ini adalah untuk melatih sebuah *Convolutional Neural Network* (CNN) yang akurat dan efisien pada dataset yang relatif kecil. Untuk mencapai hal ini, beberapa teknik optimasi diterapkan, termasuk augmentasi data untuk memperkaya variasi data latih dan *fine-tuning* dengan membekukan lapisan-lapisan awal dari model *pre-trained*.

## Fitur Utama

-   **Arsitektur Model:** Menggunakan **ResNet-18** yang sudah terbukti andal untuk tugas visi komputer.
-   **Transfer Learning:** Memanfaatkan bobot (*weights*) yang sudah dilatih pada dataset ImageNet untuk mempercepat konvergensi dan meningkatkan akurasi.
-   **Fine-Tuning:** Menerapkan strategi *freezing layers*, di mana hanya lapisan klasifikasi akhir yang dilatih. Ini sangat efektif untuk mencegah *overfitting* pada dataset kecil.
-   **Augmentasi Data:** Meningkatkan ketangguhan model dengan menerapkan transformasi acak pada data latih, seperti rotasi, *flipping* horizontal, dan penyesuaian warna.
-   **Validasi & Penyimpanan Model Terbaik:** Dataset dibagi menjadi set training (80%) dan validasi (20%). Model dengan akurasi validasi terbaik akan disimpan secara otomatis.

## Dataset

Dataset yang digunakan adalah **"Children vs Adults Images"** yang tersedia di Kaggle. Dataset ini berisi gambar-gambar yang sudah dipisahkan ke dalam subdirektori `adults` dan `children`.

-   **Link Dataset:** [Children vs Adults Images on Kaggle](https://www.kaggle.com/datasets/die9origephit/children-vs-adults-images/versions/1)

## Hasil

Setelah dilatih selama 15 *epoch*, model berhasil mencapai:
-   **Akurasi Validasi Terbaik: 79.41%**

Hasil ini menunjukkan bahwa pendekatan yang digunakan cukup efektif untuk tugas ini.

## Persyaratan (Requirements)

Pastikan Anda memiliki pustaka Python berikut terpasang:

```
pip install torch torchvision matplotlib numpy Pillow
```

## Cara Penggunaan

1.  **Struktur Direktori:**
    Pastikan dataset Anda memiliki struktur seperti berikut:
    ```
    /path/to/your/dataset/
    └── train/
        ├── adults/
        │   ├── 0.jpg
        │   ├── 1.jpg
        │   └── ...
        └── children/
            ├── 0.jpg
            ├── 1.jpg
            └── ...
    └── test/
        ├── adults/
        │   └── 0.jpg
        └── children/
            └── 1.jpg
    ```

2.  **Menjalankan Training:**
    -   Buka file notebook (`.ipynb`) atau skrip (`.py`).
    -   Ubah variabel `TRAIN_DIRECTORY` agar sesuai dengan path ke folder `train` Anda.
    -   Jalankan semua sel atau skrip. Proses ini akan memulai training, mengevaluasi model di setiap *epoch*, dan menyimpan model terbaik sebagai `best_model.pth`.

3.  **Melakukan Prediksi:**
    -   Setelah training selesai, skrip akan secara otomatis memuat `best_model.pth`.
    -   Ubah variabel `TEST_IMAGE_PATH` ke path gambar yang ingin Anda uji.
    -   Hasil prediksi akan ditampilkan dan disimpan sebagai `prediction_result.png`.

## Kontribusi

Saran dan kontribusi untuk perbaikan lebih lanjut sangat diterima. Anda bisa membuat *issue* atau *pull request*.
