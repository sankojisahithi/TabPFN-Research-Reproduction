# TabPFN Research Reproduction and Independent Evaluation

## Overview

This project investigates the performance of **TabPFN v2**, a foundation model for tabular classification, through two experimental studies.

The project consists of:

1. **Paper-Aligned Experiment:** An experimental implementation based on selected methodology from the original TabPFN research, using the Blood Transfusion Service Center dataset.
2. **Independent Experiment:** An additional evaluation of TabPFN v2 against traditional machine learning algorithms using the Online Shoppers Purchasing Intention dataset.

Both experiments evaluate TabPFN v2 alongside Logistic Regression and Random Forest to understand their classification performance under different experimental settings.

The project also includes experimental result analysis, visualizations, and a discussion of methodological limitations.

> **Research scope:** The first experiment is a paper-aligned methodological adaptation, not an exact reproduction of the complete original research paper.

---

## Research Objectives

- Study the methodology behind TabPFN.
- Implement a paper-aligned classification experiment.
- Independently evaluate TabPFN v2 on another dataset.
- Compare TabPFN v2 with traditional machine learning algorithms.
- Evaluate classification performance using multiple metrics.
- Examine experimental variation across repeated runs.
- Analyze model predictions and classification errors.
- Identify limitations and opportunities for further research.

---

## Models Evaluated

Three classification algorithms are evaluated in both experiments:

| Model | Description |
|---|---|
| TabPFN v2 | Foundation model for tabular data |
| Logistic Regression | Linear classification algorithm |
| Random Forest | Ensemble learning algorithm |

---

## Datasets

### 1. Blood Transfusion Service Center

Used in the Paper-Aligned Experiment.

- Binary classification task.
- Used to examine model performance following selected aspects of the original research methodology.
- Evaluated across ten experimental seeds.

### 2. Online Shoppers Purchasing Intention

Used in the Independent Experiment.

- Source: UCI Machine Learning Repository.
- Dataset ID: 468.
- 12,330 session records.
- 17 input features.
- Target variable: `Revenue`.
- Binary classification task.

The independent experiment uses a training subset to manage computational requirements.

---

## Experimental Methodology

### Paper-Aligned Experiment

- Evaluates TabPFN v2, Logistic Regression and Random Forest.
- Uses ten experimental seeds.
- Records model performance across repeated experiments.
- Saves model comparison results and prediction-level records.
- Examines classification performance using multiple evaluation metrics.

### Independent Experiment

- Evaluates the same three classification algorithms on the Online Shoppers dataset.
- Uses stratified group-based splitting.
- Restricts the training data through an additional sampling procedure.
- Performs three training-sample experiments.
- Saves individual and aggregated experimental results.

**Important methodological note:** The same outer test split is used across the three independent training-sample experiments. The training samples vary, but the test split remains fixed. Therefore, these runs do not represent three independent train-test splits.

---

## Evaluation Metrics

The following metrics are used to evaluate classification performance:

| Metric | Purpose |
|---|---|
| Accuracy | Overall classification correctness |
| Balanced Accuracy | Average recall across classes |
| Precision | Correctness of positive predictions |
| Recall | Identification of actual positive cases |
| F1-score | Harmonic mean of precision and recall |
| ROC-AUC | Ability to distinguish between classes |
| Average Precision | Summary of the precision-recall curve |

Multiple metrics are considered because accuracy alone may not adequately describe performance on imbalanced datasets.

---

## Key Experimental Findings

### Paper-Aligned Experiment

TabPFN v2 achieved:

- Highest mean accuracy: **0.7973**
- Highest mean balanced accuracy: **0.6272**
- Highest mean F1-score: **0.4089**
- Highest mean Average Precision: **0.5614**

Logistic Regression achieved the highest mean precision (0.7867) and ROC-AUC (0.7630).

TabPFN v2 identified more positive cases than the other models in the aggregated confusion matrix, although its mean recall was only 0.3000.

### Independent Experiment

TabPFN v2 achieved:

- Highest mean accuracy: **0.9000**
- Highest mean F1-score: **0.6458**
- Highest mean ROC-AUC: **0.9274**
- Highest mean Average Precision: **0.7240**

Logistic Regression achieved the highest mean recall (0.7237) and balanced accuracy (0.7918).

Random Forest achieved the highest mean precision (0.7487).

These findings indicate that model performance varies depending on the dataset and experimental configuration. No model achieved the highest result across every metric.

---

## Visualizations

The project includes visualizations of model performance and prediction behavior.

The visualizations are stored in:

`04_Analysis/Visualizations/`

Current visualizations:

1. `paper_aligned_model_performance.png`
2. `independent_model_performance.png`
3. `paper_aligned_confusion_matrices.png`
4. `paper_aligned_probability_distribution.png`

---

## Project Structure

```text
TabPFN-Research-Reproduction/
│
├── 01_Paper_Study/
│   └── Research_Notes.md
│
├── 02_Paper_Reproduction/
│   └── paper_aligned_results/
│
├── 03_Independent_Experiment/
│   ├── data/
│   └── results/
│
├── 04_Analysis/
│   ├── Model_Comparison_Analysis.ipynb
│   └── Visualizations/
│
├── 05_Research_Reports/
│   └── Research_Report.md
│
├── README.md
└── requirements.txt
```

---

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TabPFN
- Jupyter Notebook
- UCI Machine Learning Repository

---

## Limitations

- The paper-aligned experiment implements selected aspects of the original research methodology rather than reproducing the complete paper.
- The experiments use a limited number of datasets.
- Both classification tasks involve class imbalance.
- The independent experiment uses only three training-sample experiments.
- The independent experiment uses a fixed outer test split.
- The independent experiment restricts the available training data.
- Results may vary under different datasets, configurations and computational environments.

---

## Future Work

- Evaluate TabPFN v2 on additional classification datasets.
- Conduct experiments using multiple independent train-test splits.
- Increase the number of repeated experiments.
- Investigate classification threshold selection.
- Study model behavior under different levels of class imbalance.
- Explore computational efficiency and scalability.
- Evaluate additional machine learning algorithms.

---

## Research References

1. Hollmann et al. (2023). *TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second.*  
   https://arxiv.org/abs/2207.01848

2. UCI Machine Learning Repository — Blood Transfusion Service Center Dataset.

3. UCI Machine Learning Repository — Online Shoppers Purchasing Intention Dataset.  
   https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

4. Official TabPFN implementation:  
   https://github.com/PriorLabs/TabPFN

---

## Author

**Sahithi Sankoji**

B.Tech — Computer Science and Engineering (Artificial Intelligence and Machine Learning)

This project was developed as an independent study of tabular foundation models, research methodology and machine learning experimentation.