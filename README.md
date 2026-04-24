# Sentiment Analysis with RoBERTa (SST-2)

## Overview
This project implements sentiment analysis using a transformer-based model (RoBERTa) on the SST-2 dataset.

## Objective
To evaluate the performance of pretrained transformer models on binary sentiment classification tasks.

## Methodology
- Dataset: Stanford Sentiment Treebank (SST-2)
- Model: `cardiffnlp/twitter-roberta-base-sentiment-latest`
- Framework: HuggingFace Transformers
- Evaluation Metrics: Accuracy, Precision, Recall, F1-score

## Results
- Accuracy: 86.12%
- Precision: 89.68%
- Recall: 82.21%
- F1-score: 85.78%

## Key Learnings
- Transformer models significantly outperform traditional ML methods on NLP tasks
- Fine-tuning and preprocessing affect performance
- Batch inference improves efficiency

## Future Work
- Fine-tune model instead of using pretrained weights
- Compare with BERT / DistilBERT
- Extend to multi-class sentiment classification
