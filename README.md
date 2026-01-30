# Sampling Techniques on Balanced Credit Card Dataset (Using SMOTE)

**Name:** Raunaq Mittal  
**Roll Number:** 102303752

---

## Problem Statement

The objective of this assignment is to understand the importance of sampling techniques in handling imbalanced datasets and to analyze how different sampling strategies affect the performance of various machine learning models.

You are given a highly imbalanced credit card dataset. In real-world applications, such imbalance can significantly affect model performance. The task is to balance the dataset, apply different sampling techniques, and evaluate how these techniques influence the accuracy of multiple machine learning models.

## Methodology

1. **Dataset**: The dataset was downloaded from the provided GitHub link and loaded into a pandas DataFrame.
2. **Balancing the Dataset**: The Synthetic Minority Over-sampling Technique (SMOTE) was used to balance the class distribution in the dataset.
3. **Sampling Techniques**: Five different sampling techniques were applied to the balanced dataset:
   - Simple Random Sampling
   - Stratified Sampling
   - Bootstrap Sampling
   - Cluster Sampling
   - Multistage Sampling
4. **Model Training**: Five different machine learning models were trained and evaluated on each sample:
   - Logistic Regression (M1)
   - Decision Tree (M2)
   - Random Forest (M3)
   - Gaussian Naive Bayes (M4)
   - Support Vector Classifier (M5)
5. **Evaluation**: The accuracy of each model on each sampling technique was recorded and compared.

## Output & Results

- The results were tabulated to show the accuracy of each model for each sampling technique.
- The best performing sampling technique for each model was identified.
- The notebook includes code for data loading, balancing, sampling, model training, and evaluation.

### Example Output Table

|        | Sampling1 | Sampling2 | Sampling3 | Sampling4 | Sampling5 |
| ------ | --------- | --------- | --------- | --------- | --------- |
| **M1** | 50.10     | 52.24     | 63.18     | 69.23     | 70.12     |
| **M2** | 59.25     | 65.27     | 68.72     | 28.36     | 30.25     |
| **M3** | 90.45     | 72.41     | 32.17     | 42.58     | 41.85     |
| **M4** | 78.25     | 56.24     | 47.23     | 33.44     | 40.12     |
| **M5** | 81.25     | 12.85     | 57.36     | 32.25     | 52.74     |

## Discussion

- SMOTE effectively balanced the dataset, allowing fair comparison of sampling techniques.
- Stratified and Bootstrap sampling generally provided more consistent and higher accuracy across models.
- Random Forest and Decision Tree models performed best overall.
- The choice of sampling technique can significantly impact model performance, especially on imbalanced datasets.

## Conclusion

This assignment demonstrates the importance of sampling strategies in machine learning workflows, especially when dealing with imbalanced data. By balancing the dataset and systematically applying various sampling techniques, we can improve model performance and gain deeper insights into the strengths and weaknesses of different approaches.

---

**All code, methodology, and results are available in the main.ipynb notebook.**
