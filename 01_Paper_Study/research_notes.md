# TabPFN Research Notes

## 1. Research Paper Information

- **Title:** Accurate predictions on small data with a tabular foundation model
- **Authors:** Noah Hollmann, Samuel Müller, Lennart Purucker and co-authors
- **Model:** TabPFN
- **Publication:** Nature, 2025
- **Volume:** 637, pages 319–326
- **DOI:** 10.1038/s41586-024-08328-6
- **Research Area:** Machine Learning – Tabular Foundation Models
- **Paper:** https://www.nature.com/articles/s41586-024-08328-6

## 2. Research Background

Traditional machine learning algorithms, including tree-based models, have been widely used for tabular classification tasks.

The paper introduces TabPFN (Tabular Prior-data Fitted Network), a foundation model designed to make predictions on small and medium-sized tabular datasets using in-context learning.

## 3. Research Objective

The objective of this project is to study the TabPFN research paper, reproduce a selected part of its experimental methodology, and conduct an additional independent experiment.

The project aims to:

- Understand the TabPFN architecture and its approach to tabular learning.
- Implement and evaluate a selected paper benchmark.
- Compare experimental results with the published findings.
- Conduct an independent experiment using additional machine learning models.
- Analyze performance, limitations and possible sources of variation.

## 4. Original Paper's Experimental Methodology

According to the published paper, its quantitative classification evaluation includes:

- 29 classification datasets.
- Datasets with up to 10,000 samples, 500 features and 10 classes.
- 10 repetitions using different random seeds and train-test splits.
- 90% training data and 10% testing data.
- Shared OpenML-defined splits across evaluated methods.
- ROC-AUC and accuracy as the main classification metrics.
- Random-search hyperparameter tuning using five-fold cross-validation for the compared methods.

The complete published benchmark covers multiple datasets and algorithms. This project will focus on reproducing a selected part rather than claiming to reproduce the entire benchmark.

## 5. TabPFN Model and Inference

TabPFN uses a Transformer-based architecture with in-context learning.

The model receives training and test samples together during inference and predicts the labels of unseen samples.

The paper also describes an ensemble-based inference procedure involving different data preprocessing and prediction postprocessing configurations.

The exact model version and inference configuration used in this project must be documented separately and verified against the selected paper experiment.

## 6. Original Paper's Evaluation

The paper compares TabPFN with traditional machine learning methods, including:

- Random Forest
- XGBoost
- CatBoost
- LightGBM
- Logistic and other linear models
- Support Vector Machines
- Multi-layer Perceptrons

For classification, ROC-AUC and accuracy are among the principal evaluation metrics.

## 7. Project Experimental Components

This project contains two main experimental components:

### A. Paper Reproduction

A selected experiment based on the original paper's methodology.

The implementation will document:

- Selected benchmark dataset and OpenML task.
- Original train-test split definitions.
- Model version and configuration.
- Baseline models.
- Evaluation metrics.
- Comparison with published results.

### B. Independent Experiment

An additional experiment designed to investigate TabPFN's classification performance on a selected dataset and compare it with traditional machine learning algorithms.

This experiment is separate from the paper reproduction and will have its own methodology and findings.

## 8. Research Scope and Limitations

This project does not aim to reproduce the complete published benchmark.

The reproduction component will focus on a selected experiment, and any differences from the original paper's methodology will be explicitly documented.

Results from the independent experiment will not be presented as results from the original paper.

## 9. Primary Reference

Hollmann, N., Müller, S., Purucker, L., et al. (2025). Accurate predictions on small data with a tabular foundation model. *Nature, 637*, 319–326.

https://doi.org/10.1038/s41586-024-08328-6