# IMDB Cinematic Intelligence – Multi-Dimensional NLP Review Analysis

## Project Overview

This project builds a **multi-dimensional NLP-based movie review analysis system** using IMDB movie reviews.

Traditional sentiment-analysis projects usually classify a review only as **positive** or **negative**. This project extends that idea by extracting several additional layers of information from each review, including:

* Overall sentiment
* Emotion profile
* Writing style characteristics
* Aspect-wise sentiment
* Contextual similarity between reviews

The final goal is to create a **Cinematic Intelligence Profile** for each movie review, providing a deeper understanding of how viewers express opinions about different elements of a movie.

---

## Project Objective

The objective of this project is to move beyond basic binary sentiment classification and analyze movie reviews from multiple NLP perspectives.

For each review, the system attempts to answer questions such as:

* Is the review positive or negative?
* What emotions are expressed?
* What kind of writing style does the reviewer use?
* Which parts of the movie are praised or criticized?
* Which other reviews express similar ideas?

This type of analysis can help platforms and businesses better understand audience feedback.

---

## Dataset

The project uses an IMDB movie review dataset containing two primary columns:

| Column      | Description                                        |
| ----------- | -------------------------------------------------- |
| `review`    | Text written by the movie reviewer                 |
| `sentiment` | Sentiment label used for supervised classification |

### Dataset Availability

The dataset used during development is **not included in this GitHub repository**.

This repository contains the analysis and implementation code only.

If you want to reproduce the project, obtain an appropriate IMDB review dataset from its original source and make sure that your use of the dataset complies with the source's licensing and usage terms.

Keeping the dataset outside the repository also prevents unnecessary redistribution of third-party data.

---

## Project Workflow

The project follows the workflow below:

```text
Raw IMDB Reviews
        ↓
Text Cleaning
        ↓
NLP Preprocessing
        ↓
TF-IDF Feature Extraction
        ↓
Sentiment Classification
        ↓
Emotion Analysis
        ↓
Writing Style Analysis
        ↓
Aspect-Level Sentiment Analysis
        ↓
Contextual Embeddings
        ↓
Similar Review Detection
        ↓
Cinematic Intelligence Profile
```

---

## 1. Text Cleaning

The raw IMDB reviews are cleaned before being used for NLP analysis.

The cleaning process includes:

* Removing HTML tags
* Removing punctuation
* Removing numbers
* Removing unnecessary symbols
* Removing extra spaces
* Normalizing text

This step reduces noise and prepares the review text for further processing.

---

## 2. NLP Preprocessing

After cleaning, the text is processed using common NLP techniques such as:

* Tokenization
* Stopword removal
* Lemmatization

These steps help transform the raw text into a cleaner representation that can be used for machine-learning and linguistic analysis.

---

## 3. Sentiment Classification

The `sentiment` column is used as the supervised target.

The processed review text is converted into numerical features using:

**TF-IDF – Term Frequency-Inverse Document Frequency**

A baseline machine-learning classifier is then trained to classify reviews into:

```text
Positive
Negative
```

This provides the main sentiment prediction for each review.

---

## 4. Emotion Analysis

The project goes beyond positive and negative sentiment by generating an emotion profile.

The analyzed emotions include:

* Joy
* Anger
* Sadness
* Surprise
* Disgust

This helps identify the emotional tone of a review rather than representing the entire opinion with only one sentiment label.

Example:

```text
Sentiment: Negative

Emotion Profile:
Joy       : Low
Anger     : High
Sadness   : Medium
Surprise  : Low
Disgust   : High
```

---

## 5. Writing Style Analysis

The project also studies how reviewers express their opinions.

Part-of-speech analysis is used to identify linguistic patterns such as:

* Nouns
* Verbs
* Adjectives
* Adverbs

From these values, writing-style features are calculated, including:

```text
Noun Ratio
Verb Ratio
Adjective Ratio
Adverb Ratio
```

These features provide additional information about the reviewer's writing style.

---

## 6. Aspect-Level Sentiment Analysis

A movie review may contain different opinions about different parts of a movie.

For example:

> The acting was excellent, but the story was predictable and the music was disappointing.

A single overall sentiment score may not capture this properly.

The project therefore analyzes sentiment for individual movie aspects such as:

* Story
* Acting
* Visuals
* Music
* Direction

Example output:

```text
Story      : Negative
Acting     : Positive
Visuals    : Positive
Music      : Negative
Direction  : Neutral
```

This provides a more detailed understanding of what viewers actually liked or disliked.

---

## 7. Contextual Review Similarity

Traditional text comparison methods often depend heavily on matching the same words.

This project uses **pretrained transformer-based contextual embeddings** to represent reviews according to their semantic meaning.

The embeddings are then used to find reviews that are contextually similar.

This allows the system to identify reviews that discuss similar ideas even when they use different vocabulary.

Example:

```text
Review A:
"The performances were outstanding."

Review B:
"The cast delivered excellent acting."

```

Although the sentences use different words, their meanings are similar.

---

## Cinematic Intelligence Profile

The final result combines the different NLP components into a single **Cinematic Intelligence Profile**.

Example structure:

```text
Cinematic Intelligence Profile
--------------------------------

Overall Sentiment:
Positive

Emotion Profile:
Joy       : High
Anger     : Low
Sadness   : Low
Surprise  : Medium
Disgust   : Low

Writing Style:
Noun Ratio      : ...
Verb Ratio      : ...
Adjective Ratio : ...
Adverb Ratio    : ...

Aspect Sentiment:
Story      : Positive
Acting     : Positive
Visuals    : Positive
Music      : Neutral
Direction  : Positive

Similar Reviews:
1. Review ...
2. Review ...
3. Review ...
```

This provides a richer representation of audience feedback than standard binary sentiment analysis.

---

## Technologies Used

### Programming Language

* Python

### Data Processing

* Pandas
* NumPy

### Machine Learning

* Scikit-learn
* TF-IDF Vectorization
* Supervised Classification

### Natural Language Processing

* Text Cleaning
* Tokenization
* Stopword Removal
* Lemmatization
* POS Tagging
* Emotion Analysis
* Aspect-Level Sentiment Analysis

### Semantic Analysis

* Pretrained Transformer Embeddings
* Contextual Similarity Analysis

### Development Environment

* Google Colab
* Jupyter Notebook

---

## Repository Structure

```text
IMDB-Cinematic-Intelligence/
│
├── IMDB_Cenamtic.ipynb
├── README.md
└── .gitignore
```

The dataset is intentionally excluded from the repository.

---

## Running the Project

The project was developed using **Google Colab**.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/IMDB-Cinematic-Intelligence.git
```

### 2. Open the notebook

Open:

```text
IMDB_Cenamtic.ipynb
```

You can run it locally with Jupyter Notebook or upload it directly to Google Colab.

### 3. Add the dataset

Download an appropriate IMDB movie review dataset from its original source.

The dataset should contain at least:

```text
review
sentiment
```

Update the dataset-loading path in the notebook according to where your dataset is stored.

### 4. Run the notebook

Execute the notebook cells in order from top to bottom.

---

## Potential Business Applications

The project demonstrates how deeper NLP analysis could support systems used by:

### OTT Platforms

Platforms can understand what viewers liked or disliked about movies instead of relying only on ratings.

### Production Houses

Production teams can identify recurring feedback about:

* Acting
* Story
* Direction
* Music
* Visual quality

### Recommendation Systems

Semantic review similarity can help discover movies or audience groups with related preferences.

### Audience Research

Emotion and aspect analysis can provide a more detailed understanding of audience reactions.

---

## Key Learning Outcomes

This project demonstrates the practical use of:

* Text preprocessing
* Feature engineering for NLP
* TF-IDF
* Supervised sentiment classification
* Emotion analysis
* POS-based linguistic analysis
* Aspect-level sentiment analysis
* Transformer embeddings
* Semantic similarity
* Multi-dimensional NLP analysis

It also demonstrates how several NLP techniques can be combined into one analytical system rather than being used independently.

---

## Limitations

* Sentiment predictions depend on the quality and balance of the training data.
* Emotion detection may not fully capture sarcasm or complex emotional expressions.
* Aspect-level sentiment depends on whether the relevant movie aspect is clearly mentioned in the review.
* Writing-style ratios provide linguistic indicators but should not be treated as definitive psychological characteristics.
* Semantic similarity identifies reviews with related meaning but does not necessarily mean that the reviewers have identical opinions.
* Transformer-based embedding generation may require significantly more computation than traditional TF-IDF methods.

---

## Future Improvements

Possible improvements include:

* Multi-class or fine-grained sentiment analysis
* Improved sarcasm detection
* More advanced aspect extraction
* Better emotion classification
* Topic modeling
* Interactive visualization dashboard
* Review clustering
* Movie-level intelligence summaries
* Recommendation-system integration
* Advanced transformer-based sentiment models

---

## Dataset Notice

The dataset used to develop and test this project is **not distributed with this repository**.

This repository is intended to demonstrate the implementation, analysis workflow, and NLP methodology.

Anyone reproducing the project should obtain the dataset independently from its original source and follow the applicable terms and conditions of that source.

---
