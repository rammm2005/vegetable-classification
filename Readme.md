# 🥕🫑🥬 Vegetable Image Classification — README

Dokumen ini merupakan **README.md** yang dirancang berdasarkan isi notebook **notebook.ipynb**. Semua poin dijelaskan secara terstruktur, lengkap, dan mudah dipahami.

---
## 👨‍💻 Pengembang

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | I Putu Rama Dita M014D5Y0812 |
| **Link Dataset** | https://www.kaggle.com/datasets/misrakahmed/vegetable-image-dataset |
---

# 📌 **Vegetable Image Classification Project**

Proyek ini bertujuan membangun sistem **klasifikasi gambar sayuran** menggunakan TensorFlow & Keras. Model dilatih untuk mengenali beberapa kelas sayuran berdasarkan dataset yang disiapkan secara manual.

---

# 📁 **Struktur Proyek**

```
.
├── notebook.ipynb
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/               (opsional)
├── saved_model/            (output SavedModel)
├── tflite/                 (output TFLite)
└── tfjs/                   (output TensorFlow.js)
```

---

# 📚 **1. Library & Dependencies**

Notebook menginstal dan menggunakan library berikut:

* TensorFlow
* TensorFlow.js Converter
* Matplotlib
* Seaborn
* Pandas
* PIL (Pillow)
* glob, os, shutil
* zipfile
* tabulate

Instalasi:

```bash
pip install tensorflow tensorflowjs matplotlib pandas seaborn pillow tabulate
```

---

# 🗂️ **2. Data Preparation**

## ✔️ **Data Loading**

Notebook menggunakan:

```python
files.upload()
```

untuk mengunggah dataset ZIP berisi folder `train/`, `validation/`, dan `test`.

## ✔️ **Ekstraksi File ZIP**

Dataset diekstraksi menggunakan modul `zipfile`.

## ✔️ **Struktur Folder Dataset**

```
train/<nama_kelas>/
validation/<nama_kelas>/
```

---

# 🧹 **3. Data Cleaning & Verifikasi**

Notebook melakukan:

### • Validasi ekstensi file

Menghapus file invalid/non-gambar.

### • Pengecekan file rusak

Dengan `PIL.Image.open()` dan exception handling.

---

# 🔄 **4. Data Augmentation**

Menggunakan **ImageDataGenerator** dengan konfigurasi:

* rescale
* rotation_range
* width_shift_range
* height_shift_range
* shear_range
* zoom_range
* horizontal_flip
* validation_split

Contoh:

```python
train_datagen = ImageDataGenerator(
    rescale=1./255,
    rotation_range=20,
    width_shift_range=0.2,
    height_shift_range=0.2,
    shear_range=0.2,
    zoom_range=0.2,
    horizontal_flip=True
)
```

---

# 🧠 **5. Model Development**

Model dibuat menggunakan TensorFlow Keras dengan fitur:

* Arsitektur CNN
* Compile model (optimizer, loss, metrics)
* Training menggunakan `fit()`
* Menyimpan model terbaik menggunakan **ModelCheckpoint**

---

# 📊 **6. Training Visualization**

Notebook menampilkan grafik:

* Akurasi train vs validation
* Loss train vs validation

Menggunakan:

```python
plt.plot(history.history['accuracy'])
plt.plot(history.history['val_accuracy'])
```

---

# 📝 **7. Evaluasi Model**

Model dievaluasi dengan:

```python
model.evaluate(validation_generator)
```

Output:

* Accuracy
* Loss

---

# 💾 **8. Model Export (SavedModel)**

Model disimpan dalam format:

```
saved_model/
```

Dengan perintah:

```python
model.export("saved_model")
```

---

# 📱 **9. Konversi ke TFLite**

Notebook mengonversi model ke `.tflite`:

```python
converter = tf.lite.TFLiteConverter.from_saved_model("saved_model")
tflite_model = converter.convert()
```

Output:

```
tflite/model.tflite
```

---

# 🌐 **10. Konversi ke TensorFlow.js**

Menggunakan:

```python
import tensorflowjs as tfjs

tfjs.converters.save_keras_model(model_keras, "tfjs")
```

Output:

```
tfjs/
├── model.json
└── group1-shard1.bin (dsb.)
```

---

# 🔍 **11. Inference (Optional)**

Notebook menyediakan contoh inference:

* Mengambil gambar random dari dataset
* Melakukan prediksi menggunakan SavedModel
* Menampilkan hasil klasifikasi

---

# 🧪 **12. Testing Dengan Gambar Baru (Opsional)**

```python
img = Image.open("sample.jpg").resize((224,224))
pred = model_infer(img_tensor)
```

---
# 🧾 Kesimpulan

Proyek klasifikasi gambar sayuran ini berhasil membangun sebuah pipeline lengkap dengan Akurasi **1.00** mulai dari persiapan data, pembersihan, augmentasi, pembangunan model CNN, evaluasi, hingga konversi model ke berbagai format siap deploy seperti SavedModel, TFLite, dan TensorFlow.js. Notebook tidak hanya melatih model tetapi juga menyediakan proses validasi, visualisasi performa, serta inference untuk pengujian mandiri.