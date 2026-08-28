# Wine Classification using KNN and StandardScaler

This project performs Exploratory Data Analysis (EDA) and classification
on the Scikit-learn Wine dataset.

The project explores feature distributions, correlations, outliers, and
relationships between wine classes. A K-Nearest Neighbors (KNN) classifier
is then trained before and after applying StandardScaler to demonstrate
the importance of feature scaling for distance-based algorithms.

## Key Result

- KNN Accuracy Without Scaling: 80.56%
- KNN Accuracy With StandardScaler: 97.22%

StandardScaler significantly improved the performance of the KNN classifier
by placing features with different numerical ranges on a comparable scale.
