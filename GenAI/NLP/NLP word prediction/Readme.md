# NLP Word Prediction using NLTK

## 📌 Project Overview

This project demonstrates a simple **Next Word Prediction System** using Natural Language Processing (NLP) and Python's NLTK library.

The project uses a Bigram (2-gram) Language Model to predict the next word based on the previous word in a given text.

It also generates sentences by repeatedly predicting the next word using a dictionary of previously observed word pairs.

## 🎯 Objectives

- Understand the basics of N-gram language models.
- Perform text tokenization using NLTK.
- Generate bigrams (2-grams) from tokenized text.
- Create a dictionary of possible next-word predictions.
- Predict the next word based on the input word.
- Generate sentences using the Bigram Model.

## 🛠️ Technologies Used

- Python
- NLTK (Natural Language Toolkit)
- Jupyter Notebook / Google Colab

## 📚 Concepts Implemented

### 1. Library Import and Setup

Imported the required Python libraries:

- `random` – Selects a random next-word prediction.
- `nltk` – Provides NLP functionalities.
- `word_tokenize` – Splits text into individual tokens.
- `ngrams` – Generates N-grams from tokens.
- `defaultdict` – Creates a dictionary with default list values.

### 2. Sample Input Text

Used sample sentences related to cats and dogs for word prediction.

### 3. Tokenization

Tokenization converts the input text into individual words and punctuation marks using NLTK's `word_tokenize()`.

### 4. Bigram Creation (2-grams)

A Bigram is a sequence of two consecutive tokens.

Implemented using:

```python
bigrams = list(ngrams(tokens_nltk, 2))
```

Example:

```text
The cat sat on the mat.
```

Generated bigrams:

```text
('The', 'cat')
('cat', 'sat')
('sat', 'on')
('on', 'the')
('the', 'mat')
```

### 5. Word Prediction Dictionary

Created a dictionary using `defaultdict(list)` to store possible next words for each current word.

```python
word_dict = defaultdict(list)

for w1, w2 in bigrams:
    word_dict[w1].append(w2)
```

### 6. Next Word Prediction

Implemented a `predict_next_word()` function.

It accepts a word and randomly selects one of its possible next words from the dictionary using `random.choice()`.

If the word is not available, it returns "No prediction available".

### 7. Sentence Generation

Implemented a `generate_sentence()` function.

It starts with a given word and repeatedly predicts the next word to generate a sentence.

## 📂 Project Structure

```text
NLP-Word-Prediction/
│
└── NLP_word_prediction.ipynb
```

## ⚙️ Installation and Setup

**Step 1: Install NLTK**

```bash
pip install nltk
```

**Step 2: Download required NLTK resources**

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
```

**Step 3: Run the notebook**

Open `NLP_word_prediction.ipynb` using Jupyter Notebook or Google Colab and execute the cells sequentially.

## 📊 Sample Output

**Word Prediction Dictionary:**

```text
The : ['cat', 'dog', 'cat', 'dog', 'cat']
cat : ['sat', 'chased', '.', 'played']
sat : ['on', 'on']
on : ['the', 'the']
the : ['mat', 'rug', 'dog', 'cat', 'dog']
```

**Next Word Prediction:**

```text
the -> rug
```

**Generated Sentence:**

```text
the rug . The dog sat on the dog .
```

*Note: The output may vary because the model randomly selects from available next-word predictions.*

## 🚀 Learning Outcomes

Through this project, I learned how to implement a basic N-gram language model using Python and NLTK.

I understood how tokenization and bigram generation work, how word relationships can be stored in a dictionary, and how a simple language model can predict the next word and generate sentences.

This project provides a foundation for understanding more advanced NLP techniques and language models.

---

**Author:** Malathi Sreekumar  
**Domain:** Natural Language Processing (NLP)
