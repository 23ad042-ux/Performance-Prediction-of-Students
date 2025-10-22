# Student Performance Prediction using MLP

Predict whether a student will pass or fail based on their theory and practical marks using a Multi-Layer Perceptron (MLP) neural network.

## Table of Contents
- [About](#about)
- [Features](#features)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Model Architecture](#model-architecture)
- [Visualizations](#visualizations)
- [Evaluation](#evaluation)
- [Contributing](#contributing)
- [License](#license)

## About
This project uses machine learning to predict student performance in exams.  
It combines theory and practical marks into a total score and classifies students as **Pass** or **Fail**.  
The goal is to help educators identify at-risk students early and improve academic support.

## Features
- Predict pass/fail outcomes using neural networks
- Encode categorical features automatically
- Standardize numerical features for better model performance
- Train-validation-test split for robust evaluation
- Confusion matrix, ROC curve, and AUC for performance metrics
- Training loss and accuracy visualization
- Save trained model for future predictions

## Dataset
- File: `StudentPerformance.csv`
- Columns include:
  - `theory_mark`: Marks obtained in theory exams
  - `practical_mark`: Marks obtained in practical exams
  - Other categorical features representing student details
- Target variable: `target` (1 = Pass, 0 = Fail)

## Installation
1. Clone the repository:
```bash
git clone https://github.com/yourusername/student-performance-mlp.git
cd student-performance-mlp
