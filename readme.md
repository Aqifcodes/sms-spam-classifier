# 📧 SMS Spam Classifier

## Project Overview

This project is a Machine Learning based SMS Spam Classifier that predicts whether a message is Spam or Not Spam. The model uses Natural Language Processing (NLP) techniques along with the Bernoulli Naive Bayes algorithm to classify SMS messages.

A Gradio-based web interface has been integrated to allow users to interact with the model and obtain predictions in real time.

---

## Dataset Overview

The dataset consists of SMS messages categorized into two classes:

* Spam
* Ham (Not Spam)

### Features

| Column | Description                   |
| ------ | ----------------------------- |
| target | Message category (spam / ham) |
| text   | Actual SMS message            |

The dataset was cleaned, preprocessed, and transformed before training the model.

---

## Workflow

The project follows the following workflow:

1. Data Cleaning

   * Remove unnecessary columns
   * Rename columns
   * Remove duplicate records
   * Encode target labels

2. Exploratory Data Analysis (EDA)

   * Analyze class distribution
   * Compare spam and ham messages
   * Visualize dataset characteristics

3. Feature Engineering

   * Number of characters
   * Number of words
   * Number of sentences

4. Text Preprocessing

   * Lowercasing
   * Tokenization
   * Removing special characters
   * Removing stopwords
   * Stemming

5. Text Vectorization

   * CountVectorizer

6. Train-Test Split

7. Model Training

   * Multinomial Naive Bayes
   * Bernoulli Naive Bayes

8. Model Evaluation

   * Accuracy Score
   * Precision Score
   * Confusion Matrix

9. Model Selection

10. Model Serialization

    * Save model.pkl
    * Save vectorizer.pkl

11. Deployment

    * Gradio Web Interface
    * Real-Time Spam Prediction

---

## Requirements / Dependencies

The project uses the following libraries:

* pandas
* numpy
* matplotlib
* seaborn
* nltk
* scikit-learn
* gradio
* pickle

Install the required packages using:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn gradio
```

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-link>
```

### 2. Navigate to the Project Directory

```bash
cd sms-spam-classifier
```

### 3. Open and Run the Notebook

Run all cells sequentially in:

```text
sms_spam_classifier.ipynb
```

### 4. Launch the Gradio Application

Execute the deployment section of the notebook to generate the Gradio interface.

---

## Model Evaluation + Results

The model was evaluated using:

* Accuracy Score
* Precision Score
* Confusion Matrix

### Results

* Accuracy: 98%+
* Precision: High precision for spam detection
* Bernoulli Naive Bayes achieved the best performance among the tested models.

---

## Benefits / Impact

* Detects spam messages automatically.
* Helps users avoid phishing and fraudulent SMS messages.
* Demonstrates the practical application of NLP and Machine Learning.
* Provides an easy-to-use web interface for real-time predictions.
* Serves as a beginner-friendly end-to-end Machine Learning project.

---

## Usage / Demo

Users can:

1. Enter an SMS message.
2. Click the Predict button.
3. View whether the message is classified as Spam or Not Spam.

### Demo Screenshots

![Demo 1](demo1.png)


![Demo 2](demo2.png)

---

## Technologies Used

* Python
* Machine Learning
* Natural Language Processing (NLP)
* Scikit-Learn
* NLTK
* Gradio
* Pandas
* NumPy
* Matplotlib
* Seaborn

---
