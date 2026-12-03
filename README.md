# # Financial Sentiment Classification

## Project Title
Comparing Traditional Machine Learning and Pretrained Transformer Models for Financial Sentiment Classification

## Project Overview
This project compares traditional machine learning models and a pretrained transformer model for financial sentiment classification. The goal is to classify financial sentences into positive, negative, and neutral sentiment categories and evaluate the trade-off between predictive performance and computational efficiency.

## Dataset
The project uses the `sentences_50agree` configuration of the Financial PhraseBank dataset from Hugging Face. It contains 4,846 financial sentences labeled as positive, negative, or neutral.

Dataset: https://huggingface.co/datasets/takala/financial_phrasebank

## Models
- TF-IDF + Logistic Regression
- TF-IDF + Multinomial Naive Bayes
- Pretrained FinBERT (`ProsusAI/finbert`)

## Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- Macro-F1
- Confusion matrices
- Training and inference time

## Project Files
- `Financial_Sentiment_Classification.ipynb`: Notebook containing dataset analysis, preprocessing, model evaluation, and results.

## How to Run
Open the notebook in Jupyter Notebook or Google Colab and execute the cells in order. Required Python packages include pandas, numpy, scikit-learn, matplotlib, seaborn, datasets, transformers, and torch.

## Author
University of Michigan
