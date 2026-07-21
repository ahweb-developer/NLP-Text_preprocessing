# Text Preprocessing & Bag-of-Words (BoW) in Python

This repository demonstrates fundamental **Natural Language Processing (NLP)** preprocessing techniques and basic text vectorization (**Bag-of-Words**) using Python, `NLTK`, and `scikit-learn`.

---

## 📌 Features & Workflow

The code covers the end-to-end basic pipeline for text cleaning, normalization, and feature extraction:

1. **Lowercasing & Cleaning:** Text normalization and punctuation removal via regex (`re`) and string tools.
2. **Tokenization:** Splitting text into individual tokens using Regex and NLTK's `word_tokenize`.
3. **Stop Words Removal:** Filtering out common English filler words using `nltk.corpus.stopwords`.
4. **Stemming & Lemmatization:**
   - **PorterStemmer:** Truncating words to their stem (e.g., `processing` → `process`).
   - **WordNetLemmatizer:** Resolving words to their valid dictionary base forms (e.g., `computers` → `computer`).
5. **Part-of-Speech (POS) Tagging:** Assigning grammatical tags (Nouns, Verbs, Adjectives) using `nltk.pos_tag`.
6. **Bag-of-Words (BoW) Vectorization:**
   - Direct implementation with Python's `collections.Counter` and pure Python loops.
   - Production implementation using `scikit-learn`'s `CountVectorizer`.

---

## 🚀 Installation & Requirements

Ensure you have Python 3.8+ installed along with the required dependencies:

```bash
pip install nltk scikit-learn
```
