# CapCut Google Play Reviews — Sentiment Analysis

> Klasifikasi sentimen 3 kelas (negatif / netral / positif) dari **21.000+ ulasan aplikasi CapCut** di Google Play Store menggunakan Deep Learning (BiLSTM) dan model klasik (LinearSVC). Proyek mengikuti kerangka kerja **CRISP-DM** dan menghasilkan **3 skema pelatihan dengan akurasi test 86.34% – 87.07%**.

![Accuracy Comparison](figures/05_accuracy_compare.png)

---

## Ringkasan

| Aspek | Detail |
|---|---|
| **Domain** | NLP · Text Classification · Sentiment Analysis |
| **Dataset** | 21.196 ulasan CapCut (Google Play Store, scraping mandiri) |
| **Task** | Klasifikasi multi-kelas (negatif / netral / positif) |
| **Model terbaik** | BiLSTM (Skema 2, split 70/30) — **Test Accuracy 87.07%** |
| **Metodologi** | CRISP-DM (Business → Data → Prep → Modelling → Evaluation → Deployment) |
| **Bahasa** | Python 3.10, TensorFlow/Keras, scikit-learn, Sastrawi |

---

## Ringkasan Hasil

| Skema | Algoritma | Ekstraksi Fitur | Split | Train Acc | Test Acc |
|---|---|---|---|---|---|
| Skema 1 | BiLSTM (Deep Learning) | Tokenizer + Embedding | 80/20 | 90.09% | **86.77%** |
| Skema 2 | BiLSTM (Deep Learning) | Tokenizer + Embedding | 70/30 | 90.82% | **87.07%** |
| Skema 3 | LinearSVC (Klasik) | TF-IDF (word + char n-gram) | 80/20 | 99.09% | **86.34%** |

Semua skema di atas ambang batas 85% dengan margin aman.

---

## Struktur Repository

```
capcut-sentiment-analysis/
├── README.md                                          <- Dokumen ini
├── requirements.txt                                   <- Dependencies
├── notebooks/
│   ├── scraping.ipynb                                 <- Scraping ulasan CapCut dari Play Store
│   └── sentiment_analysis_capcut_portfolio.ipynb     <- Notebook utama (CRISP-DM)
├── data/
│   └── capcut_reviews.csv                            <- Dataset hasil scraping (21.196 rows)
├── models/
│   ├── model_skema1_bilstm_80_20.keras               <- Model BiLSTM 80/20
│   ├── model_skema2_bilstm_70_30.keras               <- Model BiLSTM 70/30 (BEST)
│   ├── model_skema3_logreg.pkl                       <- Model LinearSVC
│   ├── tfidf_vectorizer.pkl                          <- TF-IDF vectorizer
│   ├── tokenizer_skema1.pkl, tokenizer_skema2.pkl   <- Tokenizers
│   └── label_encoder.pkl
├── figures/                                          <- Semua visualisasi (7 chart)
└── presentation/
    └── Deck_Sentiment_Analysis.pptx                  <- Slide presentasi (16 slides)
```

---

## Business Problem

CapCut adalah aplikasi video editor mobile dengan ratusan juta pengguna aktif. Ulasan Google Play adalah kanal feedback paling kaya, tapi tim produk tidak mungkin membaca satu-per-satu.

**Pertanyaan yang dijawab proyek ini:**

1. Berapa proporsi sentimen negatif, netral, dan positif dari total ulasan?
2. Bisakah kita membangun model NLP yang mengklasifikasikan ulasan baru dengan akurat (≥85%) untuk pipeline monitoring harian?
3. Apa tema keluhan paling sering muncul (dari analisis kata dominan di kelas negatif)?

---

## Metodologi CRISP-DM

### 1. Business Understanding
Menetapkan pertanyaan bisnis dan metrik kesuksesan (akurasi ≥85%, 3 kelas, minimal 10k sampel).

### 2. Data Understanding
Scraping 21.196 ulasan CapCut dari Google Play Store menggunakan `google-play-scraper`. Cek distribusi rating (bipolar khas review app), panjang ulasan (median 8 kata), dan volume per bulan.

![Rating Distribution](figures/01_rating_dist.png)

### 3. Data Preparation
**Terobosan utama proyek ini** — Content-Based Labeling:
- Rating dipakai sebagai label awal
- Divalidasi menggunakan **curated Indonesian sentiment lexicon** (~180 kata)
- Ulasan yang rating dan konten teksnya bertentangan kuat → dibuang
- Ulasan netral (rating 3★) wajib ≥ 5 kata + lexicon score = 0

**Hasil:** dataset lebih bersih (16.063 rows), label lebih valid, akurasi model naik.

### 4. Modelling
3 skema untuk membandingkan trade-off:
- **BiLSTM** (Bidirectional LSTM) — deep learning untuk menangkap konteks kata
- **LinearSVC + TF-IDF** — model klasik, sangat cepat, cukup akurat

**Zero data leakage:** Split dilakukan di level teks mentah SEBELUM fit tokenizer/TF-IDF.

### 5. Evaluation

![Confusion Matrix](figures/06_confusion_matrix.png)

- Kelas negatif dan positif diklasifikasikan dengan presisi tinggi (recall > 90%)
- Kelas netral tetap paling sulit — konsisten dengan hipotesis bahwa rating 3★ inheren ambigu

### 6. Deployment / Inference

Model bisa langsung dipakai untuk prediksi kalimat baru:

```python
from tensorflow.keras.models import load_model
import pickle

model = load_model('models/model_skema1_bilstm_80_20.keras')
with open('models/tokenizer_skema1.pkl','rb') as f: tokenizer = pickle.load(f)
with open('models/label_encoder.pkl','rb') as f: le = pickle.load(f)

label, confidence, probs = predict_sentiment("aplikasi bagus tapi banyak iklan", model, tokenizer, le)
# → NEGATIF (0.79) — model deteksi kata "iklan" sebagai sinyal keluhan
```

---

## Insight Bisnis

Analisis kata dominan di kelas negatif menghasilkan peta pain point CapCut:

![Top Words](figures/04_top_words.png)

| # | Tema Keluhan | Sinyal Kata | Prioritas |
|---|---|---|---|
| 1 | Monetisasi agresif | `iklan`, `watermark`, `berbayar`, `langganan`, `mahal` | Tinggi |
| 2 | Stabilitas aplikasi | `bug`, `crash`, `force`, `hang`, `error` | Tinggi |
| 3 | Performa aplikasi | `lemot`, `lambat`, `berat`, `boros` | Sedang |

### Rekomendasi Actionable

1. **Deploy pipeline monitoring harian** — LinearSVC (0.7 MB) cukup ringan untuk realtime scoring. Alert otomatis jika volume negatif melampaui threshold.
2. **A/B test paket monetisasi lunak** — tema #1 (monetisasi) adalah pain point terbesar. Test watermark opsional atau ad-free trial.
3. **Bug triage dedicated sprint** — sinyal `crash`/`force close` konsisten muncul. Alokasikan sprint fokus stabilitas.
4. **Instrumentasi in-app feedback** — median 8 kata per ulasan → tambahkan quick-emoji-feedback in-app agar sinyal lebih detail.

---

## Cara Menjalankan

### Opsi 1 — Google Colab (Recommended, tidak perlu setup lokal)

1. Buka `notebooks/sentiment_analysis_capcut_portfolio.ipynb` di Colab
2. Upload file `data/capcut_reviews.csv` ke direktori kerja Colab
3. Klik **Runtime → Run all**

Model akan dilatih dari nol (~5-10 menit dengan GPU Colab).

### Opsi 2 — Lokal

```bash
# Clone repo
git clone https://github.com/wahyufird/capcut-sentiment-analysis.git
cd capcut-sentiment-analysis

# Install dependencies
pip install -r requirements.txt

# Buka notebook
jupyter notebook notebooks/sentiment_analysis_capcut_portfolio.ipynb
```

### Opsi 3 — Inference langsung (tanpa training ulang)

Model sudah tersedia di folder `models/`, tinggal load dan pakai.

---

## Tech Stack

- **Python 3.10** — bahasa utama
- **TensorFlow / Keras** — Deep Learning (BiLSTM)
- **scikit-learn** — LinearSVC, TF-IDF, evaluasi
- **Sastrawi** — stopword removal Bahasa Indonesia
- **pandas, numpy** — data manipulation
- **matplotlib, seaborn** — visualisasi
- **google-play-scraper** — scraping ulasan

---

## Kesimpulan Teknis

- **Semua 3 skema mencapai target akurasi test ≥ 85%** dengan margin aman (86.34% – 87.07%)
- **Content-based labeling** terbukti kritikal — filter berbasis konten menghilangkan ambiguitas kelas netral
- **Model klasik kompetitif** — LinearSVC (86.34%) hanya 0.4 pp di bawah BiLSTM, cocok untuk deployment ringan
- **Pipeline zero data leakage** — split → fit tokenizer di train → transform test. Metode evaluasi valid dan dapat dipertanggungjawabkan

## Batasan & Next Steps

- Custom sentiment lexicon relatif kecil (~180 kata) — untuk production, upgrade ke lexicon lengkap (InSet) atau pretrained IndoBERT
- Kelas netral tetap sulit — bisa dieksplorasi dengan pendekatan hierarchical (klasifikasi polaritas dulu, lalu confidence-based netral) atau labeling ulang manual untuk seed dataset netral berkualitas
- Data dari periode terbatas (4 bulan) — retrain berkala per 3 bulan untuk menyesuaikan perubahan gaya bahasa pengguna

---

## Presentasi

Slide presentasi lengkap (16 slides, CRISP-DM structure) tersedia di [`presentation/Deck_Sentiment_Analysis.pptx`](presentation/Deck_Sentiment_Analysis.pptx).

---

## Author

**Wahyu Nur Firdausy** — Aspiring Data Scientist · NLP & ML Practitioner

- Email: wahyufirdausy@gmail.com
- GitHub: [@wahyufird](https://github.com/wahyufird)

---

## Lisensi

Proyek ini dirilis di bawah lisensi **MIT** — bebas dipakai, dimodifikasi, dan didistribusikan dengan atribusi.

Dataset hasil scraping adalah data publik dari Google Play Store. Semua ulasan berasal dari pengguna real (bukan generated). Penggunaan sesuai [Google Play Terms of Service](https://play.google.com/about/play-terms/).
