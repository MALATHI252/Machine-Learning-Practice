# NLP Preprocessing using NLTK and spaCy

## 📌 Project Overview

This project demonstrates basic **Natural Language Processing (NLP) preprocessing techniques** using Python libraries such as NLTK and spaCy.

Text preprocessing is an important step in NLP that converts raw text into a structured format that can be used for further text analysis and machine learning applications.

This notebook explores different preprocessing techniques using a sample text about cats and dogs.

## 🎯 Objectives

- Understand the fundamentals of NLP preprocessing.
- Perform tokenization using NLTK and spaCy.
- Remove common English stopwords.
- Apply stemming using Porter Stemmer.
- Perform lemmatization using NLTK and spaCy.
- Identify Parts of Speech (POS) in a sentence.

## 🛠️ Technologies Used

- Python
- NLTK (Natural Language Toolkit)
- spaCy
- Jupyter Notebook / Google Colab

## 📚 NLP Techniques Implemented

### 1. Tokenization

Tokenization is the process of splitting text into smaller units called tokens, such as words and punctuation.

Implemented using:
- NLTK `word_tokenize()`
- spaCy tokenizer

### 2. Stopword Removal

Stopwords are commonly occurring words such as "the", "is", "on", and "at" that are often removed during text preprocessing.

Implemented using NLTK English stopwords.

### 3. Stemming

Stemming reduces words to their root form by removing prefixes or suffixes.

Implemented using NLTK's `PorterStemmer`.

Example:
- chased → chase
- barking → bark (depending on the stemming rules)

### 4. Lemmatization

Lemmatization converts words into their meaningful dictionary base forms.

Implemented using:
- NLTK `WordNetLemmatizer`
- spaCy Lemmatizer

Examples from the notebook:
- sat → sit
- lay → lie
- chased → chase

### 5. Part-of-Speech (POS) Tagging

POS tagging identifies the grammatical category of each word in a sentence.

Implemented using spaCy.

Examples:
- NOUN – Noun
- VERB – Verb
- DET – Determiner
- ADP – Adposition
- PUNCT – Punctuation

## 📂 Project Structure

```text
NLP-Preprocessing/
│
└── NLP_Preprocessing.ipynb
```

## ⚙️ Installation and Setup

**Step 1: Install the required libraries**

```bash
pip install nltk spacy
```

**Step 2: Download the spaCy English language model**

```bash
python -m spacy download en_core_web_sm
```

**Step 3: Download the required NLTK resources**

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('wordnet')
```

**Step 4: Run the notebook**

Open `NLP_Preprocessing.ipynb` in Jupyter Notebook or Google Colab and execute the cells sequentially.

## 📊 Sample Input

```text
The cat sat on the mat.
The dog lay on the rug.
The cat chased the dog.
The dog barked at the cat.
```

## 📈 Expected Output

The notebook displays:

- Original input text.
- Tokenized words using NLTK and spaCy.
- Text after stopword removal.
- Stemmed words.
- Lemmatized words using NLTK and spaCy.
- POS tags for each token.

## 🚀 Learning Outcome

Through this project, I learned how to perform fundamental NLP preprocessing operations using NLTK and spaCy. I also understood the differences between tokenization, stopword removal, stemming, lemmatization, and POS tagging.

These techniques form the foundation for advanced NLP applications such as text classification, sentiment analysis, chatbots, and language models.

---

**Author:** Malathi Sreekumar  
**Domain:** Natural Language Processing (NLP)
