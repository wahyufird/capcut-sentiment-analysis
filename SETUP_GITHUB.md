# Cara Push Repository ke GitHub

Panduan step-by-step untuk memublikasikan repo ini ke GitHub kamu (`@wahyufird`).

## Prasyarat

- Git terinstall di komputer ([download](https://git-scm.com/downloads))
- Akun GitHub aktif dengan username `wahyufird`

## Langkah 1 — Buat Repository Baru di GitHub

1. Buka https://github.com/new
2. **Repository name:** `capcut-sentiment-analysis`
3. **Description:** `Sentiment analysis of 21K+ CapCut Google Play reviews using BiLSTM & LinearSVC (Test Accuracy 87%)`
4. **Visibility:** Public (biar bisa dishare di LinkedIn)
5. **JANGAN** centang "Add README" / "Add .gitignore" / "Add license" — kita sudah punya
6. Klik **Create repository**

## Langkah 2 — Push dari Komputer Lokal

Buka terminal / Command Prompt / PowerShell di folder repo ini:

```bash
cd "D:\AI Class\Coding Camp 26 DBS\7. Analisis Sentimen\capcut-sentiment-analysis"
```

Jalankan perintah berikut:

```bash
# Initialize git repo
git init

# Set nama dan email (kalau belum pernah)
git config user.name "Wahyu Nur Firdausy"
git config user.email "wahyufirdausy@gmail.com"

# Add semua file
git add .

# Commit pertama
git commit -m "Initial commit: CapCut sentiment analysis (BiLSTM & LinearSVC, 87% acc)"

# Set branch utama ke 'main' (standar GitHub modern)
git branch -M main

# Hubungkan ke repo GitHub
git remote add origin https://github.com/wahyufird/capcut-sentiment-analysis.git

# Push ke GitHub
git push -u origin main
```

Kalau diminta login, gunakan **Personal Access Token** (bukan password akun):
- Buat token: https://github.com/settings/tokens
- Scope minimum: `repo`

## Langkah 3 — Verifikasi

Buka https://github.com/wahyufird/capcut-sentiment-analysis — semua file harus muncul dengan README ter-render otomatis di halaman utama.

## Langkah 4 — Post di LinkedIn (Tips)

**Format post yang efektif:**

```
Just shipped my sentiment analysis project — classifying 21K+ CapCut Google Play reviews with 87% accuracy using BiLSTM & LinearSVC.

Key highlights:
▸ Custom content-based labeling (rating + Indonesian sentiment lexicon) untuk atasi ambiguitas kelas netral
▸ Zero data leakage — split sebelum tokenize/TF-IDF fit
▸ 3 skema pelatihan dengan margin akurasi aman di atas 85%
▸ Actionable insight: 3 tema keluhan utama pengguna CapCut (monetisasi, stabilitas, performa)

Tech stack: Python · TensorFlow/Keras · scikit-learn · Sastrawi

Kode + notebook + presentasi lengkap di GitHub:
https://github.com/wahyufird/capcut-sentiment-analysis

#DataScience #MachineLearning #NLP #SentimentAnalysis #DeepLearning #Python
```

**Bonus:**
- Upload thumbnail (misal screenshot chart perbandingan akurasi dari `figures/05_accuracy_compare.png`) sebagai media post
- Convert `Deck_Sentiment_Analysis.pptx` ke PDF dan upload sebagai document post — LinkedIn punya "slide viewer" bawaan yang bagus

## Update Repository Nanti

Kalau ada perubahan:
```bash
git add .
git commit -m "Deskripsi perubahan"
git push
```
