# Heart Disease Prediction using Artificial Neural Networks (ANN)

## Overview

This project implements an Artificial Neural Network (ANN) using TensorFlow and Keras to predict the likelihood of heart disease based on patient health records and clinical parameters.

The model learns complex relationships between medical features and predicts whether a patient is at risk of developing heart disease.

This project demonstrates the application of Deep Learning in healthcare analytics and disease prediction.

---

## Problem Statement

Heart disease is one of the leading causes of death worldwide. Early detection can significantly improve treatment outcomes and reduce mortality rates.

The objective of this project is to develop a Deep Learning-based Heart Disease Prediction System capable of identifying high-risk patients using medical and lifestyle-related attributes.

---

## Dataset

The dataset contains patient information such as:

* Age
* Gender
* Blood Pressure
* Cholesterol Level
* Blood Sugar
* Heart Rate
* Chest Pain Type
* ECG Results
* Exercise-Induced Angina
* Other Clinical Features

### Target Variable

* 0 → No Heart Disease
* 1 → Heart Disease

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Feature Engineering
4. Data Preprocessing
5. Feature Scaling
6. ANN Model Development
7. Model Training
8. Model Evaluation
9. Prediction

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn

---

## ANN Architecture

The Artificial Neural Network consists of:

### Input Layer

Receives patient health parameters.

### Hidden Layers

* Dense Layer
* ReLU Activation
* Dropout Layers (if applied)

### Output Layer

* Single Neuron
* Sigmoid Activation

### Architecture Summary

```text
Input Layer
      ↓
Dense Layer (ReLU)
      ↓
Dense Layer (ReLU)
      ↓
Dropout Layer
      ↓
Output Layer (Sigmoid)
```

---

## Features

* Heart Disease Risk Prediction
* Artificial Neural Network Implementation
* Binary Classification
* Medical Data Analysis
* Deep Learning-Based Prediction
* Healthcare Decision Support

---

## Model Training

Training process includes:

* Data Splitting (Training & Testing)
* Feature Normalization
* ANN Training
* Validation
* Performance Evaluation

### Loss Function

```text
Binary Crossentropy
```

### Optimizer

```text
Adam
```

### Evaluation Metric

```text
Accuracy
```

---

## Prediction

The trained ANN model predicts:

### Output

```text
0 → No Heart Disease
1 → Heart Disease
```

## Applications

* Clinical Decision Support Systems
* Healthcare Analytics
* Preventive Healthcare
* Medical Risk Assessment
* Hospital Management Systems
* AI-Assisted Diagnosis

---

## Results

The ANN model successfully learns patterns from patient health records and predicts heart disease risk with high accuracy.

The project demonstrates how Deep Learning can assist healthcare professionals in identifying potential cardiovascular conditions at an early stage.

---

## Future Improvements

* Hyperparameter Optimization
* Explainable AI (XAI)
* Integration with Electronic Health Records
* Real-Time Risk Monitoring
* Streamlit Web Application
* Cloud Deployment

---

## Learning Outcomes

This project covers:

* Artificial Neural Networks
* Binary Classification
* Forward Propagation
* Backpropagation
* Activation Functions
* Model Evaluation
* Healthcare AI Applications

---

