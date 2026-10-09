# Evaluating Cross-Script Consistency of Deep Learning Models for Nepali Sentiment Analysis

## Problem

Nepali users express the same opinion in Devanagari, Romanized Nepali, and code-mixed forms, but sentiment models may produce different predictions.

## Research Question

Do deep-learning models stay consistent across Devanagari, Romanized, and code-mixed Nepali?

## Proposed Approach

* Prepare Nepali sentiment data with Positive, Neutral, and Negative labels.
* Create human-verified triplets of equivalent sentences across the three writing forms.
* Train and compare SVM, BiLSTM, XLM-R, and MuRIL.
* Evaluate accuracy, Macro-F1, per-script performance, prediction flip rate, and correct cross-script consistency.
* Improve robustness using script-aware augmentation.

## Expected Contribution

A clearer way to evaluate and improve Nepali sentiment models for real online writing styles.
