# 🌸 Simple Deploy Model — Streamlit ML App

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.45%2B-FF4B4B.svg)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.6%2B-F7931E.svg)](https://scikit-learn.org/)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit%20Cloud-FF4B4B?logo=streamlit)](https://simple-deploy-model-gcpnctiajhbvrkx6jhnj9x.streamlit.app/)

Aplikasi web Machine Learning interaktif berbasis **Streamlit** untuk memprediksi spesies bunga Iris secara *real-time* menggunakan berbagai algoritma klasifikasi.

🔗 **Live Demo:** [Buka Aplikasi Prediksi Iris](https://simple-deploy-model-gcpnctiajhbvrkx6jhnj9x.streamlit.app/)

---

## ✨ Fitur Utama
1. **Multi-Model Selection:** Membandingkan hasil prediksi dari 4 model Machine Learning (*Logistic Regression*, *Decision Tree*, *Random Forest*, dan *SVM*).
2. **Real-Time Prediction & Confidence Score:** Menampilkan hasil klasifikasi spesies bunga beserta tingkat keyakinan model berdasarkan ukuran kelopak dan mahkota bunga yang dimasukkan.
3. **Visualisasi Probabilitas:** Grafik distribusi probabilitas untuk setiap kelas spesies bunga Iris (*Setosa*, *Versicolor*, *Virginica*).
4. **Streamlit Basics Demo (`sesi_6_streamlit_basics.py`):** Halaman demo komponen dasar antarmuka Streamlit (widget interaktif, tata letak kolom, metrik, dan grafik).

---

## 📁 Struktur Proyek

```text
simple-deploy-model/
├── README.md                   # Dokumentasi proyek
├── requirements.txt            # Daftar dependensi library Python
├── .gitignore                  # Filter file cache & virtual environment
├── train_model.py              # Script pelatihan & penyimpanan model (.pkl)
├── sesi_6_iris_app.py          # Aplikasi utama prediksi spesies bunga Iris
├── sesi_6_streamlit_basics.py  # Demo komponen dasar Streamlit
├── iris_feature_names.txt      # Metadata nama fitur input
├── iris_target_names.txt       # Metadata nama kelas target
├── iris_logistic_model.pkl     # Model: Logistic Regression
├── iris_tree_model.pkl         # Model: Decision Tree
├── iris_forest_model.pkl     # Model: Random Forest
└── iris_svm_model.pkl        # Model: Support Vector Machine (SVM)
```

---

## ⚡ Cara Menjalankan di Komputer Lokal

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/dhoengineer/simple-deploy-model.git](https://github.com/dhoengineer/simple-deploy-model.git)
   cd simple-deploy-model
   ```

2. **Install dependensi:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Jalankan aplikasi Streamlit:**
   ```bash
   streamlit run sesi_6_iris_app.py
   ```

---

## 🛠️ Tech Stack
- **Language:** Python
- **Web Framework:** Streamlit
- **Machine Learning:** Scikit-Learn, Joblib
- **Data & Visualization:** Pandas, NumPy, Matplotlib

---

## 👤 Author
**Ridho (`dhoengineer`)**
- GitHub: [@dhoengineer](https://github.com/dhoengineer)
- Repository: [simple-deploy-model](https://github.com/dhoengineer/simple-deploy-model)
