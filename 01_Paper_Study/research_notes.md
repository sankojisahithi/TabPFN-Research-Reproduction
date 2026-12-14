TabPFN Research Notes

1. Research Paper Information

- Title: Accurate predictions on small data with a tabular foundation model
- Model: TabPFN
- Publication: Nature, 2025
- Research Area: Machine Learning – Tabular Foundation Models
- DOI: 10.1038/s41586-024-08328-6
- Paper: https://www.nature.com/articles/s41586-024-08328-6

2. Research Objective

To study the TabPFN tabular foundation model and conduct an independent experimental evaluation inspired by the original research paper.

The project investigates its classification performance and compares it with traditional machine learning algorithms.

3. Dataset Information

- Dataset: Blood Transfusion Service Center
- Source: OpenML
- Dataset ID: 1464
- OpenML Task ID: 359955
- Samples: 748
- Input Features: 4
- Classes: 2
- Domain: Healthcare

The dataset contains 570 samples from Class 1 and 178 samples from Class 2.

4. Dataset Exploration

The notebook includes:

- Dataset dimensions and feature names.
- Data types and descriptive statistics.
- Missing-value analysis.
- Duplicate-record analysis.
- Target-variable inspection.
- Class distribution visualization.
- Feature correlation analysis.
- Feature distribution analysis.
- Outlier inspection.
- Class-wise feature statistics.

5. Experimental Methodology

The experiment uses the predefined 10-fold cross-validation splits from OpenML Task 359955.

Each fold uses separate training and testing samples.

The implementation evaluates TabPFN v2 using the authors' classifier implementation and a local model checkpoint.

6. Models Compared

1. TabPFN v2
2. Logistic Regression
3. Random Forest

Logistic Regression uses StandardScaler preprocessing.

Random Forest uses 200 estimators.

TabPFN uses the v2 classifier with four estimators.

7. Evaluation Metrics

The experiment considers:

- Accuracy
- Balanced Accuracy
- ROC-AUC
- Precision
- Recall
- F1-score

Additional analyses investigate class-wise performance and classification thresholds.

8. Experimental Findings

According to the notebook's reported results:

- TabPFN achieved 78.74% accuracy.
- TabPFN achieved 61.33% pooled balanced accuracy.
- TabPFN achieved 0.7565 pooled ROC-AUC.
- Random Forest achieved 32% Class 2 recall.
- TabPFN achieved a Class 2 F1-score of approximately 0.39.

TabPFN performed strongly across most reported metrics, while Random Forest achieved better minority-class recall.

9. Classification Threshold Analysis

The notebook investigates thresholds of 0.3, 0.4, 0.5, 0.6 and 0.7.

The reported results indicate that lowering the threshold to 0.3 increased Class 2 recall to 0.556.

However, this analysis is exploratory because the thresholds were evaluated on the same test folds.

10. Research Limitations

- Only one dataset was evaluated.
- The OpenML 10-fold protocol differs from the paper's reported 10 repetitions of 90/10 evaluation.
- The exact original benchmark configuration has not been confirmed.
- Minority-class detection remains challenging.
- Threshold selection requires independent validation.
- The experiment does not reproduce the paper's complete benchmark.

11. Research Scope

This project is an independent experimental study inspired by the TabPFN research paper.

It evaluates TabPFN v2 against traditional machine learning models using the Blood Transfusion Service Center dataset.

It should not be represented as an exact reproduction of the complete published benchmark.

12. Conclusion

The experiment demonstrates the practical application of TabPFN v2 to tabular classification and provides a comparison with Logistic Regression and Random Forest.

The findings highlight the importance of evaluating multiple classification metrics, particularly when dealing with imbalanced datasets.

Further experiments using the exact original benchmark configuration and additional datasets would be required for a closer reproduction of the published research.