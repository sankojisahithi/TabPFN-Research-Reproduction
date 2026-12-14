# Research Report
# Evaluation of TabPFN v2 Through Paper-Aligned and Independent Classification Experiments

**Author:** Sahithi Sankoji  
**Program:** B.Tech – Computer Science and Engineering (Artificial Intelligence and Machine Learning)  
**Project Type:** Research Study and Experimental Evaluation

---

# Abstract

Tabular data classification is an important task in machine learning. Traditional algorithms such as Logistic Regression and Random Forest are commonly used for classification, while foundation models such as TabPFN introduce an alternative approach to learning from tabular datasets.

This project investigates the classification performance of TabPFN v2 through two experimental studies. The first is a paper-aligned experiment based on selected aspects of the original TabPFN research methodology, using the Blood Transfusion Service Center dataset. The second is an independent experiment using the Online Shoppers Purchasing Intention dataset.

In both experiments, TabPFN v2 is evaluated against Logistic Regression and Random Forest using classification metrics including accuracy, balanced accuracy, precision, recall, F1-score, ROC-AUC and Average Precision.

The paper-aligned experiment evaluates model performance across ten experimental seeds. The independent experiment uses three training-sample experiments with a fixed outer test split.

The results show that TabPFN v2 achieved competitive performance in both experimental settings. However, the best-performing model varied depending on the evaluation metric. The study also examines prediction errors, probability distributions, experimental variability and methodological limitations.

**Keywords:** TabPFN v2, Tabular Foundation Models, Machine Learning, Classification, Model Evaluation, Experimental Reproduction.

---

# 1. Introduction

Machine learning algorithms are widely used to identify patterns and make predictions from structured datasets.

Traditional machine learning methods such as Logistic Regression and Random Forest have been extensively applied to tabular classification problems.

Recently, foundation models for tabular data have introduced new approaches to classification. TabPFN is one such model, designed to perform classification on tabular datasets using a pretrained transformer-based architecture.

The objective of this project is to investigate the performance of TabPFN v2 and understand how it compares with traditional machine learning algorithms under different experimental settings.

The study consists of two experiments:

1. A paper-aligned experiment based on selected methodology from the original TabPFN research.
2. An independent experiment conducted using a separate classification dataset.

The experiments are analyzed separately because they use different datasets and evaluation configurations.

## 1.1 Problem Statement

The performance of machine learning models can vary depending on dataset characteristics, class distribution, training configuration and evaluation methodology.

Therefore, evaluating a model using accuracy alone may not provide a complete understanding of its classification behavior.

This project investigates how TabPFN v2 performs across multiple classification metrics and compares its results with Logistic Regression and Random Forest.

## 1.2 Research Objectives

- Study the original TabPFN research.
- Implement an experiment using selected aspects of the original research methodology.
- Conduct an independent classification experiment using another dataset.
- Compare TabPFN v2 with traditional machine learning algorithms.
- Evaluate classification performance using multiple metrics.
- Examine model performance variation across repeated experiments.
- Analyze prediction errors and probability distributions.
- Identify experimental limitations and possible future improvements.

---

# 2. Background and Related Research

## 2.1 TabPFN

TabPFN is a transformer-based foundation model designed for tabular classification.

Unlike conventional machine learning algorithms that are trained separately for each dataset, TabPFN uses a pretrained model that performs predictions on new tabular datasets through in-context learning.

The original research demonstrated the potential of transformer-based models for small tabular classification problems.

## 2.2 Traditional Machine Learning Models

### Logistic Regression

Logistic Regression is a supervised classification algorithm that estimates the probability of a class using a logistic function.

It is commonly used as a baseline model for binary classification.

### Random Forest

Random Forest is an ensemble learning algorithm that combines predictions from multiple decision trees.

It can capture nonlinear relationships and interactions between input features.

### TabPFN v2

TabPFN v2 is the foundation model evaluated in this project.

The study investigates its classification performance in comparison with Logistic Regression and Random Forest.

---

# 3. Experimental Design

The project consists of two separate experimental components.

## 3.1 Paper-Aligned Experiment

The first experiment uses the Blood Transfusion Service Center dataset.

The experiment follows selected aspects of the methodology described in the original TabPFN research.

The three evaluated models are:

- TabPFN v2
- Logistic Regression
- Random Forest

The models are evaluated across ten experimental seeds, from 42 to 51.

The experiment records model performance and prediction-level results for further analysis.

**Scope clarification:** This experiment is a paper-aligned methodological adaptation. It does not reproduce every experiment, dataset or result from the original TabPFN paper.

## 3.2 Independent Experiment

The second experiment uses the Online Shoppers Purchasing Intention dataset from the UCI Machine Learning Repository.

Dataset characteristics:

| Property | Description |
|---|---|
| Dataset | Online Shoppers Purchasing Intention |
| Source | UCI Machine Learning Repository |
| Dataset ID | 468 |
| Total records | 12,330 |
| Input features | 17 |
| Target variable | Revenue |
| Task | Binary classification |

The target variable indicates whether a browsing session resulted in a purchase.

The experiment compares TabPFN v2, Logistic Regression and Random Forest.

To manage computational requirements, the training data is restricted through an additional sampling procedure.

Three training-sample experiments are conducted using seeds 42, 21 and 7.

The same outer test split is used across these experiments, while the selected training samples vary.

## 3.3 Experimental Comparison

| Component | Paper-Aligned Experiment | Independent Experiment |
|---|---|---|
| Dataset | Blood Transfusion Service Center | Online Shoppers Purchasing Intention |
| Models | 3 | 3 |
| Experimental repetitions | 10 seeds | 3 training-sample experiments |
| Evaluation | Classification metrics | Classification metrics |
| Prediction analysis | Aggregated predictions | Model comparison and repeated results |

---

# 4. Data and Preprocessing

## 4.1 Blood Transfusion Service Center

The Blood Transfusion Service Center dataset is used for the paper-aligned experiment.

It represents a binary classification problem involving blood donation-related records.

The dataset is used to evaluate the three selected classification models under the implemented experimental configuration.

## 4.2 Online Shoppers Purchasing Intention

The Online Shoppers dataset contains information about website browsing sessions and whether visitors completed a purchase.

The dataset includes numerical and categorical input features.

Exploratory analysis identified:

- 12,330 records.
- 17 input features.
- No missing values.
- 125 duplicate records.
- An imbalanced target distribution, with approximately 84.53% non-purchase sessions and 15.47% purchase sessions.

The dataset was examined to understand its structure, feature types, class distribution and potential patterns before model evaluation.

## 4.3 Feature Processing

The independent experiment uses separate preprocessing approaches for numerical and categorical features in the traditional machine learning pipelines.

- Numerical features are processed using StandardScaler.
- Categorical features are processed using OneHotEncoder.
- Logistic Regression and Random Forest are evaluated using the preprocessing pipeline.

TabPFN v2 receives the categorical feature information through its categorical feature configuration.

---

# 5. Evaluation Metrics

Multiple classification metrics are used to examine model performance.

## 5.1 Accuracy

Measures the proportion of correctly classified observations among all observations.

## 5.2 Balanced Accuracy

Calculates the average recall across the classes and is useful when the target distribution is imbalanced.

## 5.3 Precision

Measures how many predicted positive cases are actually positive.

## 5.4 Recall

Measures how many actual positive cases are correctly identified.

## 5.5 F1-score

Combines precision and recall using their harmonic mean.

## 5.6 ROC-AUC

Measures the ability of a model to distinguish between positive and negative classes across classification thresholds.

## 5.7 Average Precision

Summarizes the precision-recall curve and is useful for examining performance on imbalanced classification tasks.

---

# 6. Results: Paper-Aligned Experiment

The paper-aligned experiment evaluates three models across ten experimental seeds.

The following table presents the mean evaluation metrics.

| Model | Accuracy | Balanced Accuracy | Precision | Recall | F1-score | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7800 | 0.5569 | 0.7867 | 0.1278 | 0.2129 | 0.7630 | 0.5501 |
| TabPFN v2 | **0.7973** | **0.6272** | 0.6959 | **0.3000** | **0.4089** | 0.7615 | **0.5614** |
| Random Forest | 0.7093 | 0.5617 | 0.3571 | 0.2778 | 0.3095 | 0.6778 | 0.4049 |

## 6.1 Results Interpretation

TabPFN v2 achieved the highest mean accuracy, balanced accuracy, F1-score and Average Precision.

Logistic Regression achieved the highest mean precision and ROC-AUC.

Random Forest produced lower mean performance across most evaluation metrics.

However, TabPFN v2 achieved a mean recall of only 0.3000. This indicates that a substantial proportion of actual positive cases were not identified.

The results demonstrate that the highest accuracy does not necessarily indicate the best performance across all classification metrics.

## 6.2 Experimental Variability

The standard deviation values were examined across the ten experimental seeds.

| Model | Accuracy | Balanced Accuracy | Precision | Recall | F1-score | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.0169 | 0.0316 | 0.2240 | 0.0644 | 0.0956 | 0.0398 | 0.0739 |
| TabPFN v2 | 0.0265 | 0.0446 | 0.1637 | 0.0951 | 0.1044 | 0.0361 | 0.0533 |
| Random Forest | 0.0265 | 0.0418 | 0.0785 | 0.0907 | 0.0858 | 0.0519 | 0.0570 |

The results show that no single model had the lowest standard deviation across all metrics.

## 6.3 Confusion Matrix Analysis

Aggregated prediction counts across the ten experimental seeds:

| Model | True Negatives | False Positives | False Negatives | True Positives |
|---|---:|---:|---:|---:|
| TabPFN v2 | 544 | 26 | 126 | 54 |
| Logistic Regression | 562 | 8 | 157 | 23 |
| Random Forest | 482 | 88 | 130 | 50 |

TabPFN v2 identified the highest number of positive cases among the three models.

Logistic Regression produced the fewest false positives but also missed the highest number of positive cases.

Random Forest produced the highest number of false positives.

These findings illustrate the trade-off between identifying positive cases and avoiding false positive predictions.

The confusion matrix counts represent aggregated prediction records across ten seeds, not unique observations.

---

# 7. Results: Independent Experiment

The independent experiment evaluates TabPFN v2, Logistic Regression and Random Forest using the Online Shoppers Purchasing Intention dataset.

The following table presents the mean performance across three training-sample experiments.

| Model | Accuracy | Balanced Accuracy | Precision | Recall | F1-score | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8390 | **0.7918** | 0.4834 | **0.7237** | 0.5796 | 0.8815 | 0.6242 |
| Random Forest | 0.8824 | 0.6666 | **0.7487** | 0.3546 | 0.4772 | 0.9063 | 0.6670 |
| TabPFN v2 | **0.9000** | 0.7758 | 0.7081 | 0.5961 | **0.6458** | **0.9274** | **0.7240** |

## 7.1 Results Interpretation

TabPFN v2 achieved the highest mean accuracy, F1-score, ROC-AUC and Average Precision.

Logistic Regression achieved the highest mean recall and balanced accuracy, indicating stronger identification of positive purchase sessions.

Random Forest achieved the highest mean precision but had lower recall.

TabPFN v2 demonstrated a strong balance between precision and recall, as reflected by its highest mean F1-score.

## 7.2 Experimental Variability

The standard deviation values across the three training-sample experiments are:

| Model | Accuracy | Balanced Accuracy | Precision | Recall | F1-score | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.0087 | 0.0108 | 0.0045 | 0.0154 | 0.0066 | 0.0112 | 0.0203 |
| Random Forest | 0.0139 | 0.0401 | 0.0129 | 0.0845 | 0.0740 | 0.0014 | 0.0171 |
| TabPFN v2 | 0.0081 | 0.0266 | 0.0187 | 0.0575 | 0.0272 | 0.0035 | 0.0125 |

Logistic Regression showed relatively low variation across most metrics.

TabPFN v2 showed low variation in accuracy, ROC-AUC and Average Precision.

Random Forest showed higher variation in recall and F1-score.

**Interpretation limitation:** These standard deviations describe variation across training-sample experiments using the same outer test split. They do not measure variation across independent test datasets.

---

# 8. Cross-Experiment Discussion

The two experiments provide different perspectives on the classification performance of TabPFN v2.

In the paper-aligned experiment, TabPFN v2 achieved the highest mean accuracy, balanced accuracy, F1-score and Average Precision.

In the independent experiment, TabPFN v2 achieved the highest mean accuracy, F1-score, ROC-AUC and Average Precision.

However, Logistic Regression achieved higher recall and balanced accuracy in the independent experiment.

These findings suggest that TabPFN v2 can be competitive with traditional machine learning algorithms in the evaluated settings.

The experiments also demonstrate why evaluating classification models using multiple metrics is important.

The results from the two experiments should not be treated as a direct performance comparison because the datasets, experimental configurations and evaluation procedures differ.

---

# 9. Limitations

The project has several limitations.

1. **Limited datasets:** Only two classification datasets were examined.

2. **Methodological adaptation:** The paper-aligned experiment implements selected aspects of the original TabPFN research rather than reproducing the complete paper.

3. **Class imbalance:** Both classification tasks involve imbalanced target distributions, which influence classification metrics.

4. **Limited repetitions:** The paper-aligned experiment uses ten seeds, while the independent experiment uses three training-sample experiments.

5. **Fixed test split:** The independent experiment uses the same outer test split across its three training-sample experiments.

6. **Training sample restriction:** The independent experiment uses a subset of the available training data to manage computational requirements.

7. **Computational constraints:** The experiments use specific model configurations and a limited computational setup.

8. **Generalization:** The findings may not generalize to other datasets, domains or experimental configurations.

---

# 10. Future Work

The following directions could strengthen and extend this research:

- Evaluate TabPFN v2 on additional classification datasets.
- Conduct experiments using multiple independent train-test splits.
- Increase the number of repeated experiments.
- Investigate classification threshold selection.
- Study model performance under different levels of class imbalance.
- Explore computational efficiency and scalability.
- Evaluate additional machine learning algorithms.
- Investigate the impact of different training sample sizes.

---

# 11. Conclusion

This project investigated TabPFN v2 through a paper-aligned experiment and an independent classification experiment.

The paper-aligned experiment evaluated TabPFN v2 using selected aspects of the original research methodology on the Blood Transfusion Service Center dataset.

The independent experiment evaluated TabPFN v2 on the Online Shoppers Purchasing Intention dataset and compared its performance with Logistic Regression and Random Forest.

Across both experiments, TabPFN v2 achieved competitive results and obtained the highest mean F1-score among the evaluated models.

However, the experiments also showed that different models performed better on different evaluation metrics.

The study highlights the importance of experimental design, repeated evaluation, multiple classification metrics and careful interpretation of model performance.

Overall, this project provided practical experience in research methodology, machine learning experimentation, model evaluation, result analysis and the identification of research limitations.

---

# 12. References

1. Hollmann, N., Müller, S., Eggensperger, K., and Hutter, F. (2023). *TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second.* International Conference on Learning Representations (ICLR).  
   https://arxiv.org/abs/2207.01848

2. UCI Machine Learning Repository. *Blood Transfusion Service Center Data Set.*

3. UCI Machine Learning Repository. *Online Shoppers Purchasing Intention Dataset.*  
   https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

4. Prior Labs. *TabPFN Official Implementation.*  
   https://github.com/PriorLabs/TabPFN

---

**End of Research Report**