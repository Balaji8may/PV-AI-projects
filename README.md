# Adverse Event Seriousness Classification using NLP

## Overview
This project applies **Natural Language Processing (NLP)** to classify adverse event narratives related to **Ibuprofen** as **Serious** or **Non-Serious**, supporting initial pharmacovigilance triage.

## Problem
Manual seriousness assessment of adverse event narratives is time-consuming and subjective. This project explores whether an NLP model can assist in early classification.

## Approach
- Text preprocessing and exploratory analysis
- Fine-tuning **Bio_ClinicalBERT** for binary text classification
- Evaluation using standard classification metrics

## Model
- Bio_ClinicalBERT (HuggingFace Transformers)

## Example
**Input:**  
Patient died after ibuprofen administration  

**Output:**  
Serious  

## Tools
Python, Pandas, Scikit-learn, Transformers, Jupyter Notebook

## Note
This is a **proof-of-concept** project intended for educational purposes and not for regulatory or clinical use.

## Author
Balaji Shinde
