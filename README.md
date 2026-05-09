# Neural Network Fundamentals and Training Behavior Analysis

## Project Overview

This project focuses on building and analyzing a Feed-Forward Neural Network for a supervised learning problem using customer churn prediction data.

The objective of this project is not only to train a neural network model, but also to understand how neural networks learn through:

- Forward propagation
- Loss calculation
- Backpropagation
- Weight and bias updates
- Hyperparameter tuning

The project was completed as part of the Applied Neural Networks and Deep Learning module.

---

# Problem Statement

The goal of this project is to predict whether a customer is likely to churn based on customer behavior and service-related features.

Target Variable:

- `churn`
  - `1` → Customer churned
  - `0` → Customer retained

---

# Dataset Information

Dataset Name:
- `customer_churn_nn.csv`


Dataset Source:
- Provided in the assignment Google Drive folder (https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing)

Features Included:
- Customer region
- Plan type
- Contract type
- Payment method
- Tenure
- Charges
- Login activity
- Support tickets
- Data usage
- Satisfaction score
- Referral count
- Discount usage
- Complaint recency

Excluded Column:
- `customer_id` (Identifier column)

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

---

# Project Workflow

## 1. Dataset Understanding

Performed:
- Dataset loading
- Shape analysis
- Data type inspection
- Missing value analysis
- Statistical summary
- Target variable distribution visualization

---

## 2. Data Preprocessing

Performed preprocessing steps:

- Removed unnecessary identifier column
- Encoded categorical variables
- Scaled numerical features using StandardScaler
- Split dataset into training and testing sets

Train-Test Split:
- Training Data: 80%
- Testing Data: 20%

---

# Neural Network Architecture

The neural network model contains:

- Input Layer
- Hidden Layer 1:
  - 16 neurons
  - ReLU activation
- Hidden Layer 2:
  - 8 neurons
  - ReLU activation
- Output Layer:
  - 1 neuron
  - Sigmoid activation

Loss Function:
- Binary Crossentropy

Optimizer:
- Adam Optimizer

Evaluation Metric:
- Accuracy

---

# Model Training

Training Parameters:

| Parameter | Value |
|---|---|
| Epochs | 30 |
| Batch Size | 32 |
| Learning Rate | 0.001 |

---

# Model Evaluation

Evaluation metrics used:

- Training Accuracy
- Testing Accuracy
- Confusion Matrix
- Classification Report

Example Results:

| Metric | Score |
|---|---|
| Training Accuracy | 85% |
| Testing Accuracy | 83% |

---

# Confusion Matrix

The confusion matrix was used to evaluate:

- True Positives
- True Negatives
- False Positives
- False Negatives

This helped analyze prediction quality beyond accuracy.

---

# Hyperparameter Experiments

Multiple experiments were conducted by changing:

- Number of hidden layers
- Number of neurons
- Batch size
- Learning rate
- Epochs

## Experiment Comparison

Observation:
- Increasing neurons improved learning capability.
- Very high complexity slightly increased overfitting.
- Moderate learning rate gave stable convergence.

---

# Task 6: Final Reflection

## Role of Weights and Biases

- Weights determine feature importance during prediction.
- Bias allows shifting of activation values and improves flexibility.

---

## Importance of Activation Function

Activation functions introduce non-linearity into the model.

Without activation functions:
- Neural networks behave like linear models
- Complex pattern learning becomes impossible

ReLU helped the hidden layers learn non-linear relationships effectively.

---

## Effect of Learning Rate

### High Learning Rate
- Faster training
- Risk of unstable learning
- Can overshoot minima

### Low Learning Rate
- Slow convergence
- Longer training time
- May get stuck before optimal learning

---

## Underfitting and Overfitting

### Underfitting
Occurs when:
- Model is too simple
- Model fails to capture patterns

### Overfitting
Occurs when:
- Training accuracy becomes very high
- Testing accuracy becomes comparatively lower

The final model showed balanced learning with minimal overfitting.

---

