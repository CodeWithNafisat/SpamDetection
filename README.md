# SMS Spam Detection Using Machine Learning

## Project Overview

This project develops a machine learning model to classify SMS messages as **Spam** or **Ham (Legitimate)** using Natural Language Processing (NLP) and a Decision Tree Classifier.

The objective is to identify patterns in text messages and build a classification model that can distinguish unwanted messages from legitimate communication.

The project implements an end-to-end machine learning workflow, covering data exploration, preprocessing, feature extraction, class balancing, hyperparameter tuning, and model evaluation using Python.

## Problem Statement

Unsolicited SMS messages, including promotional spam and potentially fraudulent messages, remain a challenge for mobile users. Identifying these messages manually can be inefficient.

This project explores how machine learning and text-based feature extraction can automate SMS spam classification and support more effective message filtering.

## Methodology

The project follows these key stages:

1. **Data Exploration:** Examined the dataset structure, checked for missing values and identified duplicate records and class distribution.
2. **Data Cleaning:** Removed 415 duplicate records and encoded message categories into numerical labels (Ham: 0, Spam: 1).
3. **Data Splitting:** Divided the dataset into training and testing sets using an 80:20 stratified split.
4. **Feature Extraction:** Applied TF-IDF (Term Frequency-Inverse Document Frequency) to convert SMS messages into numerical feature representations.
5. **Class Balancing:** Applied SMOTE (Synthetic Minority Over-sampling Technique) to address class imbalance in the training data.
6. **Model Development:** Implemented a Decision Tree Classifier for binary text classification.
7. **Hyperparameter Tuning:** Used RandomizedSearchCV with 5-fold cross-validation to explore model configurations and optimise F1-score.
8. **Model Evaluation:** Assessed performance using accuracy, precision, recall, F1-score, classification reports, and confusion matrix visualisations.

## Model Performance

The optimised Decision Tree Classifier achieved the following results on the held-out test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 96% |
| Precision (Spam) | 87% |
| Recall (Spam) | 75% |
| F1-Score (Spam) | 81% |

**Key Observations:**
- The model correctly classified 96% of messages in the test dataset.
- Spam precision of 87% indicates that most messages predicted as spam were actually spam.
- Spam recall of 75% indicates that the model identified three-quarters of the actual spam messages.
- The F1-score of 81% reflects the balance between spam precision and recall.

## Technologies and Libraries

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualisation:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Natural Language Processing:** TF-IDF Vectorizer
- **Class Imbalance Handling:** Imbalanced-learn (SMOTE)
- **Model Optimisation:** RandomizedSearchCV, StratifiedKFold
- **Development Environment:** Jupyter Notebook

## Dataset

The project uses an SMS Spam Collection dataset obtained from Kaggle. The dataset contains labelled SMS messages categorised as spam or ham.

- Original records: 5,572
- Duplicate records removed: 415
- Records retained: 5,157
- Training records: 4,125
- Testing records: 1,032

The dataset was originally compiled from SMS spam reports collected through the Grumbletext website.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/CodeWithNafisat/SpamDetection.git
cd SpamDetection
```

### 2. Install Dependencies

```bash
pip install numpy pandas scikit-learn imbalanced-learn scipy matplotlib seaborn jupyter
```

### 3. Run the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `spam.ipynb` and execute the cells sequentially.

**Note:** Ensure the dataset is available and update the dataset file path in the notebook to match your local environment.

## Project Structure

```text
SpamDetection/
│
├── spam.ipynb    # Complete machine learning implementation
├── LICENSE        # MIT License
└── README.md       # Project documentation
```

## Key Learning Outcomes

- Applied NLP techniques to a real-world text classification problem.
- Explored class imbalance and implemented SMOTE.
- Developed and optimised a Decision Tree classification model.
- Used cross-validation and hyperparameter tuning to improve model selection.
- Evaluated classification performance using multiple metrics and visualisations.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
