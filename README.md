# Sentiment Analysis Shopee Reviews (Deep Learning)

## Deskripsi Proyek

Proyek ini melakukan analisis sentimen terhadap ulasan pengguna aplikasi Shopee di Google Play Store menggunakan **Deep Learning**. Data review diklasifikasikan ke dalam tiga kategori: **positif**, **netral**, dan **negatif** melalui implementasi Natural Language Processing (NLP).

---

## Dataset

Dataset diperoleh via web scraping dengan library `google-play-scraper`:

- **Sumber:** Google Play Store (Shopee)
- **Volume:** ±10.000 review
- **Format:** CSV
- **Kolom:** `content` (isi review), `score` (rating 1–5)

---

## Tahapan Proyek

1. **Data Collection** - Scraping review Shopee dari Google Play Store
2. **Data Preprocessing** - Lowercase, hapus URL, hapus non-huruf, stopword removal (Sastrawi)
3. **Labeling** - 1–2 (Negatif), 3 (Netral), 4–5 (Positif)
4. **Feature Extraction** - Tokenization & padding sequence
5. **Modeling** - LSTM, GRU, CNN
6. **Evaluation** - Accuracy & classification report
7. **Inference** - Prediksi sentimen dari teks baru

---

## Model

| Model | Deskripsi                      |
| ----- | ------------------------------ |
| LSTM  | RNN untuk memahami urutan teks |
| GRU   | Versi ringan dari LSTM         |
| CNN   | Penangkap pola lokal teks      |

**Akurasi:** >85% pada data testing

---

## Struktur & Setup

```
sentiment-analysis/
├── scraping.py
├── training.ipynb
├── requirements.txt
├── shopee_reviews.csv
└── README.md
```

Install & jalankan:

```bash
pip install -r requirements.txt
python scraping.py
# Buka training.ipynb dan jalankan semua cell
```

---

## Contoh | Teknologi | Catatan

**Contoh:** Input `aplikasi sangat membantu` → Output `Positif`

**Tech Stack:** Python, TensorFlow/Keras, Scikit-learn, Pandas, NumPy, Sastrawi, Google Play Scraper

Dibuat untuk submission tugas analisis sentimen NLP dengan Deep Learning.

**Author:** Erika Ayu Febrianti
