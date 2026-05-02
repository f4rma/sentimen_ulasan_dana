# Analisis Sentimen Ulasan Aplikasi DANA

Proyek capstone ini membangun model analisis sentimen dari ulasan pengguna
aplikasi **DANA** di Google Play Store menggunakan berbagai algoritma machine learning
dan deep learning.

## Dataset

Data dikumpulkan secara mandiri melalui scraping Google Play Store menggunakan
library `google-play-scraper`. Total data yang terkumpul: ±10.000 ulasan.

| Aplikasi | Package ID | Sumber |
|---|---|---|
| DANA | `id.dana` | Google Play Store |

Kolom dataset: `app_name`, `content`, `score`, `thumbsUpCount`, `at`

Download di sini: [ulasan_dana.csv](https://drive.google.com/file/d/1ccFiHYicrlw8ztP4IewQDL4_hractlLG/view?usp=sharing)

## Pelabelan

Label sentimen ditentukan menggunakan **lexicon sentimen Bahasa Indonesia**
([sumber](https://github.com/angelmetanosaa/dataset)):

| Label | Keterangan |
|---|---|
| `positive` | Skor lexicon > 0 |
| `neutral` | Skor lexicon = 0 |
| `negative` | Skor lexicon < 0 |

## Skema Pelatihan

Tiga skema pelatihan dengan kombinasi algoritma, ekstraksi fitur, dan split data yang berbeda:

| Skema | Algoritma | Ekstraksi Fitur | Split Data |
|---|---|---|---|
| 1 | SVM (LinearSVC) | TF-IDF Unigram | 80/20 |
| 2 | LSTM (Deep Learning) | Word Embedding | 80/20 |
| 3 | DNN (Deep Learning) | Bag of Words (BoW) | 70/30 |

## Hasil Akurasi

| Skema | Train Accuracy | Test Accuracy |
|---|---|---|
| Skema 1 — SVM  | 97.3% | 93.5% |
| Skema 2 — LSTM | 99.5% | 98.6% |
| Skema 3 — DNN  | 99.7% | 98.1% |

## Cara Menjalankan

1. Clone repository ini
   ```bash
   git clone https://github.com/username/sentiment-analysis-dana.git
   cd sentiment-analysis-dana
   ```

2. Install dependensi
   ```bash
   pip install -r requirements.txt
   ```

3. Jalankan scraping (opsional, dataset sudah tersedia)
   ```bash
   jupyter notebook scraping_dana.ipynb
   ```

4. Jalankan notebook pelatihan
   ```bash
   jupyter notebook sentiment_analysis_dana.ipynb
   ```

> Disarankan menjalankan di **Google Colab** untuk memanfaatkan GPU
> pada pelatihan model deep learning (LSTM & DNN).

## Struktur File

| File | Keterangan |
|---|---|
| `scraping_dana.ipynb` | Kode scraping ulasan DANA dari Play Store |
| `sentiment_analysis_dana.ipynb` | Notebook pelatihan model + inference |
| `dataset_dana.csv` | Dataset hasil scraping (±120.000 ulasan) |
| `requirements.txt` | Daftar library yang digunakan |
| `README.md` | Dokumentasi proyek |

## Teknologi

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-latest-green)

- **Scraping**: google-play-scraper
- **Preprocessing**: NLTK, PySastrawi
- **Machine Learning**: Scikit-learn (LinearSVC)
- **Deep Learning**: TensorFlow / Keras (LSTM, DNN)
- **Visualisasi**: Matplotlib, Seaborn, WordCloud
