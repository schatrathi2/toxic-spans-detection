# Toxic Spans Detection

Code for SI 630 course project on SemEval 2021 Task 5: Toxic Spans Detection.

## Overview

This project investigates four methods for detecting toxic spans in online comments,
identifying the specific words or phrases that make a comment toxic rather than
assigning a single toxicity label to the entire comment. The methods evaluated are
a random baseline, a word-list baseline, a token-frequency method that learns a
toxic vocabulary directly from training data, and a GloVe-based logistic regression
classifier using pretrained Twitter word embeddings.

## Data

The project uses two external data sources that are not included in this repository.

**SemEval 2021 Task 5 dataset**
Download from the official repository: https://github.com/ipavlopoulos/toxic_spans

Place the following files in `SemEval2021/data/`:
- `tsd_train.csv`
- `tsd_trial.csv`
- `tsd_test.csv`

The evaluation code (`fix_spans.py`, `semeval2021.py`) is also from this repository
and should be placed in `SemEval2021/evaluation/`.

**GloVe Twitter Vectors**
Download the Twitter vectors from: https://nlp.stanford.edu/projects/glove/

Download `glove.twitter.27B.zip` and extract `glove.twitter.27B.200d.txt`.
Place it in the root project directory.