# Sistem Case-Based Reasoning (CBR) untuk Analisis Putusan Pengadilan

### Pidana Umum — Perjudian | Pengadilan Negeri Surabaya

---

**Mata Kuliah:** Penalaran Komputer
**Program Studi:** Informatika
**Sumber Data:** [Direktori Putusan Mahkamah Agung RI](https://putusan3.mahkamahagung.go.id)

---

## Deskripsi Proyek

Proyek ini mengimplementasikan sistem **Case-Based Reasoning (CBR)** berbasis Python untuk mendukung analisis putusan pengadilan pada domain **Pidana Umum — Perjudian** (Pasal 303 & 303 bis KUHP). Sistem bekerja dengan siklus CBR penuh:

```
Retrieve → Reuse → Revise → Retain
```

Diberikan deskripsi kasus baru, sistem akan:

1. Mencari putusan lama yang paling mirip dari case base (≥ 30 putusan PN Surabaya tahun 2026)
2. Menggunakan putusan-putusan termirip sebagai dasar prediksi vonis
3. Memvalidasi dan menyimpan kasus baru yang terbukti benar ke case base

---

## Struktur Repository

```
cbr-perjudian/
│
├── data/
│   ├── raw/                    # File PDF Putusan
│   │   └── cleaned/            # File .txt bersih per kasus (case_001.txt, ...)
│   ├── processed/
│   │   ├── cases.csv           # Metadata + fitur semua kasus
│   │   └── cases.json          # Versi JSON lengkap (termasuk text_full)
│   ├── eval/
│   │   ├── queries.json        # Query uji (manual + dari test set)
│   │   ├── train_idx.csv       # Indeks data training
│   │   ├── test_idx.csv        # Indeks data testing
│   │   ├── retrieval_metrics.csv
│   │   ├── prediction_metrics.csv
│   │   ├── error_analysis.csv
│   │   ├── model_comparison.png
│   │   └── confusion_matrices.png
│   └── results/
│       ├── predictions.csv     # Hasil prediksi semua query
│       └── retain_log.csv      # Log kasus yang berhasil di-retain
│
├── notebooks/
│   ├── 01_preprocessing.ipynb  # Tahap 1: Bangun Case Base
│   ├── 02_representation.ipynb # Tahap 2: Case Representation
│   ├── 03_retrieval.ipynb      # Tahap 3: Case Retrieval
│   ├── 04_reuse.ipynb          # Tahap 4: Reuse + Revisi & Retain
│   └── 05_evaluation.ipynb     # Tahap 5: Evaluasi Model
│
├── models/                     # Model tersimpan — tidak di-commit (lihat .gitignore)
│   ├── tfidf_vectorizer.pkl
│   ├── svm_model.pkl
│   ├── nb_model.pkl
│   ├── label_encoder.pkl
│   └── bert_embeddings.npy
│
├── logs/
│   └── cleaning.log            # Log proses preprocessing tiap file
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Instalasi

### Prasyarat

- Python 3.9 atau lebih baru
- pip
- (Opsional) GPU untuk mempercepat BERT embedding

### Langkah Instalasi

```bash
# 1. Clone / buka folder project ini di VS Code
cd cbr-perjudian

# 2. Buat virtual environment (sangat disarankan)
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / Mac
source venv/bin/activate

# 3. Install semua dependensi
pip install -r requirements.txt
```

### Dependensi Utama

| Library                 | Versi      | Kegunaan                         |
| ------------------------ | ---------- | --------------------------------- |
| `pandas`                | ≥ 1.5.0    | Manipulasi data tabular          |
| `scikit-learn`          | ≥ 1.2.0    | TF-IDF, SVM, Naive Bayes, metrik |
| `sentence-transformers` | ≥ 2.2.0    | Sentence-BERT embedding          |
| `pdfminer.six`          | ≥ 20221105 | Ekstraksi teks dari PDF          |
| `Sastrawi`              | ≥ 1.0.1    | Stemming Bahasa Indonesia        |
| `matplotlib`            | ≥ 3.6.0    | Visualisasi metrik & grafik      |
| `tqdm`                  | ≥ 4.64.0   | Progress bar                     |

---

## Cara Menjalankan Pipeline

> Buka VS Code → buka folder `cbr-perjudian` → jalankan tiap notebook **secara berurutan**.

### Langkah 0 — Siapkan Data

1. Buka <https://putusan3.mahkamahagung.go.id>
2. Filter pencarian:
   - **Klasifikasi:** Pidana Umum
   - **Sub-klasifikasi:** Perjudian
   - **Pengadilan:** Pengadilan Negeri Surabaya
   - **Tahun:** 2026
3. Download minimal **30 file PDF** putusan
4. Letakkan semua PDF di folder `data/raw/`

### Tahap 1 — Membangun Case Base
**File:** `notebooks/01_preprocessing.ipynb`
- Membaca semua PDF dari `data/raw` menggunakan `pdfminer.six`
- Menghapus header/footer khas Direktori MA RI
- Normalisasi unicode, spasi, dan karakter kontrol
- Validasi kualitas teks (cek kata "putusan", nomor perkara, kata "judi/perjudian/taruhan")
- Menyimpan teks bersih ke `data/raw/cleaned/case_001.txt`, dst.
- Mencatat semua proses ke `logs/cleaning.log`

### Tahap 2 — Case Representation
**File:** `notebooks/02_representation.ipynb`
- Ekstraksi metadata otomatis via regex:
  - Nomor perkara (format `XXX/Pid.B/YYYY/PN.Sby` atau `XXX/Pid.Sus/YYYY/PN.Sby`)
  - Tanggal putusan
  - Jenis perkara (Perjudian / Judi Online / Judi Konvensional)
  - Pasal yang digunakan (Pasal 303 & 303 bis KUHP, UU ITE jika judi online)
  - Nama terdakwa & penuntut umum
  - Vonis & amar putusan
  - Ringkasan fakta & barang bukti
- Feature engineering: `word_count`, `text_combined`, `label_vonis`
- Labeling otomatis: `ringan` / `sedang` / `berat` / `bebas`

### Tahap 3 — Case Retrieval
**File:** `notebooks/03_retrieval.ipynb`
- Preprocessing teks (lowercase, hapus angka & tanda baca, stopword domain hukum)
- **Pendekatan A — TF-IDF:** `TfidfVectorizer` + LinearSVC + Naive Bayes
- **Pendekatan B — Sentence-BERT:** `paraphrase-multilingual-MiniLM-L12-v2`
- Fungsi `retrieve(query, k=5, method='bert')` → List `(case_id, similarity_score)`

### Tahap 4 — Case Reuse + Revisi & Retain
**File:** `notebooks/04_reuse.ipynb`
- Majority Vote dan Weighted Similarity Vote
- Fungsi `predict_outcome(query, k=5, method='bert', voting='weighted')`
- `revise()` — validasi sebelum retain
- `retain()` — tambah kasus baru ke case base

### Tahap 5 — Evaluasi Model
**File:** `notebooks/05_evaluation.ipynb`
- Metrik: Accuracy, Precision, Recall, F1-Score
- Retrieval metrics: Hit@1, Hit@3, Hit@5, MRR
- Visualisasi & error analysis

---

## Arsitektur Sistem CBR

```
Input Kasus Baru
      │
      ▼
┌─────────────┐
│  RETRIEVE   │  TF-IDF / Sentence-BERT + Cosine Similarity
│             │  → Top-5 kasus termirip
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   REUSE     │  Weighted Vote dari amar putusan top-5
│             │  → Prediksi label vonis + teks solusi
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   REVISE    │  Validasi: confidence ≥ 60%, similarity ≥ 0.25
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   RETAIN    │  Simpan ke case base → update model in-memory
└─────────────┘
```

---

## Label Vonis (Perjudian — Pasal 303 & 303 bis KUHP)

| Label    | Kriteria               | Pasal Acuan                              |
| -------- | ----------------------- | ----------------------------------------- |
| `ringan` | Penjara ≤ 1 tahun atau denda | Pasal 303 bis ayat (1) KUHP          |
| `sedang` | Penjara 1–4 tahun       | Pasal 303 bis ayat (2) KUHP, Pasal 303 ayat (1) |
| `berat`  | Penjara > 4 tahun       | Residivis / bandar besar, Pasal 303 jo. UU ITE (judi online) |
| `bebas`  | Bebas / tidak terbukti  | —                                          |

> Catatan: ambang batas ini contoh awal — sesuaikan dengan distribusi vonis nyata di data putusanmu setelah Tahap 2.

---

## Catatan Teknis

| Hal       | Keterangan                                                                    |
| --------- | ------------------------------------------------------------------------------ |
| BERT RAM  | Set `BERT_ENABLED = False` di notebook 03 jika RAM < 4 GB                     |
| Retain    | `dry_run = True` = simulasi tanpa tulis file; ubah ke `False` untuk menyimpan |
| Model     | Folder `models/` tidak di-commit ke GitHub (`.gitignore`)                     |
| Split     | Rasio 80:20 dengan stratify agar tiap label terwakili                         |
| Stopwords | Disesuaikan dengan domain hukum perjudian                                     |

---

## Referensi

- Direktori Putusan MA RI: <https://putusan3.mahkamahagung.go.id>
- Scikit-learn Documentation: <https://scikit-learn.org>
- Sentence-Transformers: <https://www.sbert.net>
- KUHP Pasal 303 & 303 bis tentang Perjudian
