# BBC News Text Classification

A machine learning project for classifying BBC news articles into different categories using **TF-IDF text representation** and multiple classification algorithms.

The project compares the performance of several machine learning models, including **Support Vector Machine (SVM), k-Nearest Neighbours (kNN), Naive Bayes, and Neural Networks**, and evaluates their performance using cross-validation and F1 score.

## Overview

Text classification is a common Natural Language Processing (NLP) task used to automatically assign categories to textual documents.

In this project, BBC news articles were classified into predefined news categories. The workflow included text preprocessing, TF-IDF feature extraction, model training, hyperparameter tuning, and performance evaluation.

Several classification algorithms were compared to investigate how different approaches perform on high-dimensional text data.

## Dataset

The project uses BBC news article data divided into training and test datasets.

The repository contains:

- `train.csv` — training dataset used for model development and evaluation
- `test.csv` — test dataset used for final predictions

Each news article contains textual content that is transformed into numerical features before being passed to the machine learning models.

## Methodology

The overall workflow of the project was:

1. Load and explore the BBC News dataset
2. Preprocess the text data
3. Convert text into numerical features using **TF-IDF**
4. Train multiple machine learning classifiers
5. Evaluate model performance using **F1 score**
6. Perform **5-fold cross-validation**
7. Investigate the effect of training dataset size
8. Tune model hyperparameters
9. Compare the performance of different models

## Text Representation

The news articles were transformed using **Term Frequency-Inverse Document Frequency (TF-IDF)**.

TF-IDF assigns greater importance to words that are frequent within a document but relatively uncommon across the entire dataset.

This representation converts the original text into numerical feature vectors that can be used by machine learning algorithms.

## Models

The following classification models were explored:

### Support Vector Machine (SVM)

SVM was used to find a decision boundary that separates news articles belonging to different categories.

Different kernel and hyperparameter settings were investigated to improve classification performance.

### k-Nearest Neighbours (kNN)

kNN classifies documents according to the classes of the most similar observations in the feature space.

Different values of `k` were evaluated.

### Naive Bayes

Naive Bayes provides a probabilistic approach to text classification and is commonly used as a baseline model for NLP tasks.

### Neural Network

A neural network model was also evaluated to investigate whether a nonlinear model could improve classification performance.

## Model Evaluation

Model performance was primarily evaluated using:

- **F1 Score**
- **5-fold Cross-Validation**
- Performance across different training set sizes
- Hyperparameter tuning

F1 score was used because it provides a balance between precision and recall.

## Key Results

The experiments showed that machine learning models were able to classify BBC news articles with high accuracy.

The tuned **RBF Support Vector Machine** achieved particularly strong performance.

One of the best SVM configurations used:

- Kernel: RBF
- C: 1.0
- Gamma: 0.5
- Test F1 Score: approximately **0.988**

The results demonstrate that TF-IDF combined with an appropriately tuned SVM is highly effective for this text classification task.

## My Contribution

This was a group project.

My main responsibility was the **Support Vector Machine (SVM)** component of the project, including:

- Implementing the SVM classifier
- Testing different SVM configurations
- Performing hyperparameter experiments
- Evaluating model performance
- Comparing SVM results with other classification approaches
- Interpreting the SVM results for the final analysis

Other models in the project were developed collaboratively by the group.

## Technologies

- Python
- Jupyter Notebook
- pandas
- NumPy
- scikit-learn
- TF-IDF
- Machine Learning
- Natural Language Processing

## Repository Structure

```text
.
├── BBC News Text Classification.ipynb
├── BBC News Text Classification report.pdf
├── train.csv
├── test.csv
└── README.md
```

## How to Run

Clone or download the repository and install the required Python libraries:

```bash
pip install pandas numpy scikit-learn matplotlib
```

Then open:

```text
BBC News Text Classification.ipynb
```

using Jupyter Notebook or JupyterLab and run the notebook cells in order.

## Limitations

Several limitations should be considered:

- TF-IDF does not fully capture word order or semantic context.
- Model performance may depend on the distribution of the BBC News dataset.
- The models were trained for a fixed set of news categories.
- Traditional machine learning models may not capture complex contextual relationships as effectively as modern transformer-based approaches.
- Hyperparameter tuning was limited to the configurations explored in the project.

Future work could explore transformer-based language models such as BERT and compare their performance with traditional TF-IDF-based classifiers.

## What I Learned

This project provided practical experience with:

- Natural Language Processing
- Text preprocessing
- TF-IDF feature extraction
- Support Vector Machines
- Hyperparameter tuning
- Cross-validation
- Model evaluation using F1 score
- Comparing multiple machine learning algorithms
- Working collaboratively on a machine learning project
