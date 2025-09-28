# Cuisine Classification Model - Task 3

This project implements a machine learning model to classify restaurants based on their cuisine type.

## Overview

- Dataset includes restaurant features like average cost, aggregate rating, and votes.
- Target variable is cuisine type (multiple classes).
- Used a Random Forest classifier for multi-class classification.
- Evaluated model performance with accuracy and classification report.
- Visualized feature importance and confusion matrix of top cuisines.

## How to Run

1. Install dependencies:

pip install -r requirements.txt


2. Run the Jupyter notebook `Task3_Cuisine_Classification.ipynb` step by step.

3. The notebook preprocesses data, trains the model, evaluates, and visualizes results.

4. Model and label encoder are saved to `models/`, predictions saved to `results/`.

## Files

- `Dataset.csv` - input dataset
- `Task3_Cuisine_Classification.ipynb` - notebook implementation
- `models/cuisine_classifier_rf.pkl` - trained model file
- `models/label_encoder.pkl` - label encoder object
- `results/prediction_results.csv` - predicted vs actual cuisines

## Author

Sai Satyasri
