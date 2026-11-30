# Similar Product Categories with Word2Vec & BERT

An NLP project that finds **related product categories** on an e-commerce site. Categories are scraped from **Jumia Morocco**, then two embedding approaches are trained and compared: **Word2Vec** (trained from scratch) and **BERT** (pre-trained). Results are evaluated with precision, recall and F1-score.

> Example: for the keyword *"Maison"*, the model returns related categories such as kitchen appliances (toaster, coffee machine, blender…).

## Pipeline

```
Jumia.ma ──► Scraping ──► datajumia.csv ──► Preprocessing ──► Word2Vec / BERT ──► Similar categories ──► Evaluation
           (Selenium +    (~500 categories    (lowercase,        (embeddings,         (cosine            (precision,
            BeautifulSoup)  + group id)         tokenization)      similarity)          similarity)        recall, F1)
```

## Project structure

| File | Description |
|---|---|
| `scrapping.py` | Scrapes the category menu of jumia.ma with Selenium and BeautifulSoup |
| `datajumia.csv` | Dataset: ~500 product categories, each with the id of its parent group |
| `entrainement.py` | Preprocessing (NLTK) and training of a **Word2Vec** model (gensim); returns the most similar categories for a keyword |
| `word2vec_model.model` | Trained Word2Vec model |
| `bert.py` | Computes **BERT** embeddings (`bert-base-uncased`) and a cosine similarity matrix between categories |
| `evaluation.py` | Compares the model output with the expected categories: confusion matrix, precision, recall, F1-score |

## Tech stack

- **Scraping:** Selenium, BeautifulSoup
- **NLP:** Gensim (Word2Vec), Hugging Face Transformers (BERT), NLTK
- **ML / evaluation:** scikit-learn, PyTorch
- **Data:** Pandas
- **Language:** Python

## Getting started

```bash
pip install pandas gensim nltk scikit-learn torch transformers selenium beautifulsoup4
python -c "import nltk; nltk.download('punkt')"
```

```bash
python entrainement.py   # train Word2Vec and show similar categories
python bert.py           # BERT embeddings + similarity matrix
python evaluation.py     # precision, recall, F1-score
```

> `scrapping.py` requires Google Chrome and ChromeDriver.

## What I learned

- Collecting real-world data with web scraping
- Text preprocessing and tokenization
- Training word embeddings (Word2Vec) vs. using a pre-trained language model (BERT)
- Measuring semantic similarity with cosine similarity
- Evaluating results with precision, recall and F1-score

## Author

**Hafssa Hamidi** – Software engineer (ENSA Marrakech), M2 student at Université de Lorraine
[LinkedIn](https://www.linkedin.com/in/hafssa-hamidi-0a7593204)
