# CSCI 5122 Exam 3

Sejal Hukare, Fall 2026

This repo has the code for Exam 3.

## What is in the notebook
- Part 2, Question 2.1: Keras model for a fully connected ANN (4 inputs, 4 sigmoid units, 3 ReLU units, 3 softmax outputs)
- Part 2, Question 2.2: Keras model for a two-layer CNN on a 30 x 30 grayscale image
- Part 3: Classify discussion messages as sports, science or politics using an ANN (bag of words), a 1D CNN and an LSTM. It covers data exploration, one improvement test, and test-set results with confusion matrices.

## Files
- `CSCI_5122_Exam_3_Fall2026_SejalHukare.ipynb`: the notebook, with outputs already saved
- `Exam3_text_classification.csv`: the dataset (must stay in the same folder as the notebook)
- `requirements.txt`: packages needed

## How to run
1. Install the packages: `pip install -r requirements.txt`
2. Open `Exam3_SejalHukare.ipynb`
3. Run all cells 

A fixed random seed (42) is used, so results should be close to the ones saved in the notebook. Small differences can happen on a different computer or TensorFlow version.

## Data
Twenty Newsgroups, UCI Machine Learning Repository (Mitchell, 1997), https://doi.org/10.24432/C5C323, CC BY 4.0. The CSV is a three-category teaching subset.
