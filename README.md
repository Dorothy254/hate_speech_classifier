# Hate Speech Classification Using Machine Learning
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dorothy254/hate-speech-classifier/blob/main/Hate_Speech_Classification.ipynb)

## Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning
to classify tweets into three categories:

- Neither
- Offensive Language
- Hate Speech

The project covers data exploration, text preprocessing, TF-IDF feature
extraction, model training, and model evaluation.

## Dataset

The dataset was obtained from kaggle and it contains 48,076 tweets labelled into three classes.
[View Dataset on Kaggle](https://www.kaggle.com/datasets/edwardombui/hatespeech-kenya)


## Tools and packages Used

- Python
- Pandas
- NLTK
- Scikit-learn
- TF-IDF
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

1. Data loading and exploration
2. Text preprocessing
3. TF-IDF feature extraction
4. Train-test splitting
5. Model training
6. Model evaluation
7. Model comparison

## Machine Learning Models

The following models were evaluated:

- Decision Tree
- Logistic Regression
- Random Forest

## Results

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Decision Tree | 69% | 0.43 |
| Logistic Regression | 61% | 0.47 |
| Random Forest | 74% | 0.39 |

Although Random Forest achieved the highest accuracy, Logistic Regression
achieved the highest macro F1-score and provided more balanced performance
across the three classes.

## Conclusion

Logistic Regression was selected as the best overall model because the
dataset is imbalanced and macro F1-score provides a better indication of
performance across the different classes.

## Notebook

The complete analysis and implementation can be found in:

`Hate_Speech_Classification.ipynb`
