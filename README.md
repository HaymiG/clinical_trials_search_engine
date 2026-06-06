#  Clinical Trials Information Retrieval System

A Flask-based Information Retrieval (IR) system that indexes and searches through clinical trial XML documents using **TF-IDF weighting** and **Cosine Similarity** ranking.

---

##  Features

- **Inverted Index** built from 700+ clinical trial XML documents
- **TF-IDF Vectorization** with Porter Stemming and stopword removal
- **Cosine Similarity** ranking for query-document relevance
- **Paginated Results** (5 per page)
- **Per-term TF-IDF breakdown** shown for each result
- Clean web interface with Flask + Jinja2 templates

---

##  Project Structure

```
IR-System/
├── backend/
│   ├── app.py          # Flask app — routing, indexing, search logic
│   └── search.py       # Core IR functions (TF-IDF, cosine similarity)
├── documents/          # Clinical trial XML files (NCT050xxxxx.xml)
├── frontend/
│   └── styles.css      # Stylesheet
├── templates/
│   └── index.html      # Main search UI template
└── README.md
```

---

##  Tech Stack

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Backend   | Python, Flask                     |
| NLP       | NLTK (stopwords, Porter Stemmer)  |
| IR Model  | TF-IDF + Vector Space Model       |
| Frontend  | HTML, CSS (Jinja2 templates)      |
| Data      | ClinicalTrials.gov XML dataset    |

---

##  Setup & Run Locally

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/ir-clinical-trials.git
cd ir-clinical-trials
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install flask nltk scikit-learn
```

### 4. Download NLTK data

```bash
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt')"
```

### 5. Run the app

```bash
python backend/app.py
```

Then open your browser at `http://127.0.0.1:5000`

---

##  How It Works

1. **Document Loading** — All `.xml` files in `/documents` are parsed and their text content extracted.
2. **Preprocessing** — Text is lowercased, punctuation stripped, stopwords removed, and terms stemmed using Porter Stemmer.
3. **Inverted Index** — A term → document frequency map is built across the corpus.
4. **TF-IDF Scoring** — Each document is represented as a weighted term vector: `TF × log(N/DF)`.
5. **Query Processing** — The query goes through the same preprocessing pipeline and is vectorized.
6. **Cosine Similarity** — Query vector is compared against all document vectors; top results are returned ranked by score.

---

##  Example Query

Search: `aerobic exercise covid`

Returns ranked clinical trials with similarity scores and per-term breakdown showing how much each query term contributed to the relevance score.

---

## Dataset

Documents are sourced from [ClinicalTrials.gov](https://clinicaltrials.gov/) in XML format. Each file corresponds to one registered clinical study.

---

