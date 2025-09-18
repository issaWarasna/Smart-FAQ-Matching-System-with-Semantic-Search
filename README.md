# Smart-FAQ-Matching-System-with-Semantic-Search

## Introduction
This project implements a Smart FAQ Matching system. 
Given a user query, the system finds the most relevant answer from a predefined FAQ dataset.

## Dataset
- Ecommerce FAQ dataset from Kaggle
- Converted from JSON to CSV
- Split into train, validation, and test sets

## Methodology
- Level 1: TF-IDF / BM25 for baseline
- Level 2: Sentence Embeddings (semantic search)
- Level 3: Hybrid / Re-ranking with cross-encoder (optional)
- Decision logic: thresholding, margin, fallback messages

## Evaluation
- Metrics: Recall@1, Recall@3, MRR, Coverage
- Error analysis: classify errors into paraphrases, OOV entities, ambiguous queries, noisy labels

## Usage
1. Load the model and embeddings
2. Call the function:

```python
from faq_bot import get_answer
answer = get_answer("How can I create an account?")
print(answer)
