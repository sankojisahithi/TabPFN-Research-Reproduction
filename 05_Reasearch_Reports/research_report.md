# TabPFN v2: Research Reproduction and Independent Experimental Evaluation

## Abstract

Tabular data classification is an important task in machine learning. Traditional machine learning algorithms often require task-specific training and parameter optimization. Tabular foundation models provide an alternative approach by leveraging pretrained models for predictions on tabular datasets.

This project investigates TabPFN v2 through an original reproduction experiment and an independent experiment. The original reproduction uses the Blood Transfusion Service Center dataset, while the independent experiment uses the Online Shoppers Purchasing Intention dataset.

TabPFN v2 is evaluated against Logistic Regression and Random Forest using multiple classification metrics. The experiments investigate predictive performance, minority-class detection, classification threshold behaviour, and consistency across repeated experiments.

The results demonstrate the potential of TabPFN v2 for tabular classification while highlighting the importance of dataset characteristics and evaluation protocols.

## 1. Introduction

Tabular data is widely used in areas such as healthcare, finance, business, and scientific research. Classification algorithms are commonly applied to identify patterns and predict outcomes from structured datasets.

Traditional machine learning models such as Logistic Regression and Random Forest are widely used for these tasks. However, their performance can depend on dataset characteristics, preprocessing, and parameter selection.

TabPFN is a tabular foundation model designed to make predictions on tabular datasets using knowledge learned during pretraining.

This project studies the performance of TabPFN v2 through two experiments:

- Original reproduction experiment.
- Independent experiment using a different dataset.

The study also compares TabPFN v2 with traditional machine learning algorithms.

## 2. Research Objectives

The main objectives are:

1. Study the TabPFN research paper and understand its methodology.
2. Reproduce an experimental evaluation using a tabular classification dataset.
3. Compare TabPFN v2 with Logistic Regression and Random Forest.
4. Conduct an independent experiment using another dataset.
5. Evaluate classification performance using multiple metrics.
6. Investigate the effect of classification thresholds on minority-class detection.
7. Examine model consistency through repeated experiments.
8. Identify limitations and possible future improvements.

## 3. Literature and Research Background

The project is based on the research paper:

**Accurate predictions on small data with a tabular foundation model**, published in Nature (2025).

The research introduces TabPFN as a foundation-model approach for tabular prediction.

The original paper provides the research motivation and experimental background for this project. The implementation and evaluation conducted here are independent experimental reproductions and extensions, rather than an exact replication of every experiment in the paper.

## 4. Experimental Setup

### 4.1 Tools and Technologies

The following technologies were used:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- OpenML
- TabPFN v2

### 4.2 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision (where available)

These metrics provide different perspectives on classification performance, particularly when datasets contain imbalanced classes.

## 5. Original Reproduction Experiment

### 5.1 Dataset Description

The original reproduction experiment uses the Blood Transfusion Service Center dataset obtained from OpenML.

Dataset details:

- Dataset name: Blood Transfusion Service Center
- OpenML dataset ID: 1464
- Number of samples: 748
- Number of features: 4
- Number of classes: 2

Class distribution:

- Class 1: 570 samples
- Class 2: 178 samples

The dataset is imbalanced, making minority-class evaluation particularly important.

### 5.2 Experimental Methodology

The experiment uses the OpenML task ID 359955 with 10-fold cross-validation.

TabPFN v2 was loaded using the pretrained checkpoint. The experiment was conducted on CPU with four estimators.

The baseline models were:

1. Logistic Regression
2. Random Forest

All three models were evaluated using classification metrics.

**Protocol note:** This experiment uses an independently selected OpenML 10-fold cross-validation task. It does not exactly reproduce the original paper's described protocol of ten evaluation repetitions with 90/10 train-test splits.

### 5.3 TabPFN v2 Results

| Metric | Score |
|---|---:|
| Accuracy | 78.74% |
| Balanced Accuracy | 61.32% |
| Mean ROC-AUC | 76.21% |

### 5.4 Class-wise Performance

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Class 1 | 80.81% | 94.56% | 87.15% |
| Class 2 | 61.73% | 28.09% | 38.61% |

The results indicate that TabPFN identifies Class 1 more effectively than Class 2.

The low recall for Class 2 highlights the difficulty of detecting minority-class samples.

### 5.5 Baseline Model Comparison

| Model | Accuracy | Balanced Accuracy | ROC-AUC | Class 2 Recall |
|---|---:|---:|---:|---:|
| TabPFN v2 | 78.74% | 61.32% | 76.21% | 28.09% |
| Logistic Regression | 77.14% | 54.67% | 75.37% | 11.80% |
| Random Forest | 75.27% | 60.45% | 68.72% | 32.12% |

TabPFN v2 achieved the highest accuracy, balanced accuracy, and ROC-AUC among the evaluated models.

Random Forest achieved the highest Class 2 recall, while Logistic Regression showed the lowest minority-class recall.

### 5.6 Classification Threshold Analysis

Different classification thresholds were evaluated to understand their effect on Class 2 prediction.

| Threshold | Class 2 Precision | Class 2 Recall | Class 2 F1-score |
|---:|---:|---:|---:|
| 0.3 | 49.25% | 55.62% | 52.24% |
| 0.4 | 59.70% | 44.94% | 51.28% |
| 0.5 | 61.73% | 28.09% | 38.61% |
| 0.6 | 68.57% | 13.48% | 22.54% |
| 0.7 | 57.14% | 4.49% | 8.33% |

A threshold of 0.3 achieved the highest Class 2 recall and F1-score among the tested thresholds.

Reducing the threshold improved minority-class detection, although it involved a trade-off in precision.

This threshold analysis is exploratory because the same evaluation folds were used for threshold comparison. An independent validation procedure would be needed to establish a generalizable threshold.

## 6. Independent Experiment

### 6.1 Dataset Description

The independent experiment uses the Online Shoppers Purchasing Intention dataset.

This dataset is used to evaluate model performance on a different tabular classification problem.

The experiment compares TabPFN v2 with Logistic Regression and Random Forest.

### 6.2 Model Performance Comparison

| Model | Accuracy | Balanced Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| TabPFN v2 | 90.93% | 80.64% | 69.32% | 66.20% | 67.72% | 93.06% |
| Logistic Regression | 84.90% | 80.40% | 48.35% | 74.08% | 58.51% | 88.25% |
| Random Forest | 89.84% | 71.21% | 74.07% | 45.07% | 56.04% | 90.50% |

TabPFN v2 achieved the highest accuracy, balanced accuracy, F1-score, and ROC-AUC.

Logistic Regression achieved the highest recall, while Random Forest achieved the highest precision.

### 6.3 Repeated Experiment Analysis

Repeated experiments were conducted to investigate model consistency.

The mean and standard deviation of the evaluation metrics were calculated.

| Model | Mean Accuracy | Mean Balanced Accuracy | Mean F1-score | Mean ROC-AUC | Mean Average Precision |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 83.90% | 79.18% | 57.96% | 88.15% | 62.42% |
| Random Forest | 88.24% | 66.66% | 47.72% | 90.63% | 66.70% |
| TabPFN v2 | 90.00% | 77.58% | 64.58% | 92.74% | 72.40% |

TabPFN v2 achieved the highest mean accuracy, F1-score, ROC-AUC, and Average Precision.

Logistic Regression achieved the highest mean balanced accuracy and recall.

The standard deviation of TabPFN v2 accuracy was approximately 0.0081, while its ROC-AUC standard deviation was approximately 0.0035.

These results indicate relatively consistent performance across the repeated runs.

## 7. Performance Visualizations

The following visualizations were generated as part of the experimental analysis:

1. Original Reproduction Model Comparison.
2. Independent Experiment Model Comparison.
3. Original Reproduction Threshold Analysis.

These visualizations help explain the differences in model performance and the effect of classification thresholds.

## 8. Findings and Discussion

### 8.1 Original Reproduction

TabPFN v2 achieved competitive results on the Blood Transfusion Service Center dataset.

It outperformed the baseline models in accuracy, balanced accuracy, and ROC-AUC.

However, Class 2 recall remained relatively low, indicating difficulty in detecting minority-class samples.

Threshold analysis demonstrated that reducing the classification threshold improved Class 2 recall.

### 8.2 Independent Experiment

In the Online Shoppers Purchasing Intention experiment, TabPFN v2 demonstrated strong predictive performance.

It achieved the highest accuracy, F1-score, and ROC-AUC in the model comparison.

Repeated experiments also indicated relatively consistent performance.

### 8.3 Overall Discussion

The experiments demonstrate that TabPFN v2 can provide competitive performance across different tabular classification tasks.

However, the best-performing metric varied across models. For example, Logistic Regression achieved higher recall in the independent experiment, while Random Forest achieved higher Class 2 recall in the original reproduction.

Therefore, model selection should consider the specific requirements of a classification task rather than relying only on accuracy.

The two experiments should be interpreted separately because they use different datasets and evaluation procedures.

## 9. Limitations

The project has the following limitations:

1. Only two datasets were evaluated.
2. The original reproduction does not exactly follow the evaluation protocol described in the research paper.
3. Only three classification models were compared.
4. The Blood Transfusion dataset contains class imbalance.
5. Threshold analysis used the same evaluation folds and should be considered exploratory.
6. CPU-based experimentation limited computational flexibility.
7. The experiments do not establish that TabPFN will outperform traditional models on every dataset.

## 10. Future Work

Future improvements may include:

1. Evaluating TabPFN v2 on additional tabular datasets.
2. Including more traditional machine learning algorithms.
3. Exploring hyperparameter optimization.
4. Investigating class imbalance handling techniques.
5. Performing independent threshold validation.
6. Comparing computational efficiency and prediction time.
7. Following the original research paper's evaluation protocol more closely.
8. Investigating the generalization performance of TabPFN across different domains.

## 11. Conclusion

This project investigated TabPFN v2 through an original reproduction experiment and an independent experiment.

The original reproduction demonstrated competitive performance on the Blood Transfusion Service Center dataset, while the independent experiment showed strong predictive performance on the Online Shoppers Purchasing Intention dataset.

The comparison with Logistic Regression and Random Forest highlighted the strengths and limitations of different classification approaches.

Overall, the study provides practical insights into the application of tabular foundation models and demonstrates the importance of using multiple evaluation metrics, repeated experiments, and appropriate validation procedures.

## References

1. Hollmann, N. et al. *Accurate predictions on small data with a tabular foundation model*. Nature (2025).
2. OpenML. Blood Transfusion Service Center dataset, dataset ID 1464.
3. OpenML. Evaluation task ID 359955.
4. Online Shoppers Purchasing Intention dataset.
5. Scikit-learn documentation.
6. TabPFN documentation and implementation resources.
