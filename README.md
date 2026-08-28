
# Wine Classification using KNN and StandardScaler

## Project Overview

This project performs Exploratory Data Analysis (EDA) and machine learning classification on the Scikit-learn Wine dataset.

The main objective is to investigate the dataset using univariate, bivariate, and multivariate analysis and demonstrate how feature scaling affects the performance of the K-Nearest Neighbors (KNN) algorithm.

## Dataset

The Wine dataset contains:

- 178 observations
- 13 numerical input features
- 3 target classes
- No missing values

The features include alcohol, malic acid, ash, magnesium, total phenols, flavanoids, color intensity, hue, proline, and other chemical measurements.

## Exploratory Data Analysis

The project includes:

- Basic data inspection
- Missing value and duplicate checks
- Summary statistics
- Histograms and KDE plots
- Boxplots and IQR-based outlier detection
- Correlation analysis and heatmap
- Bivariate analysis
- Multivariate analysis
- Pairplots
- Target class analysis

Several features, particularly flavanoids, proline, color intensity, total phenols, alcohol, hue, and OD280/OD315 of diluted wines, showed useful relationships with the target classes.

## Feature Scaling

StandardScaler was applied after splitting the dataset into training and testing sets.

The scaler was fitted only on the training data to prevent data leakage.

StandardScaler transforms features so that they have approximately:

- Mean = 0
- Standard deviation = 1

## Machine Learning Model

A K-Nearest Neighbors (KNN) classifier with 5 neighbors was trained both before and after feature scaling.

## Results

| Model | Accuracy |
|---|---:|
| KNN Without Scaling | 80.56% |
| KNN With StandardScaler | **97.22%** |

Feature scaling improved the model accuracy by approximately **16.67 percentage points**.

The scaled KNN model correctly classified **35 out of 36 test observations**.

## Model Evaluation

The scaled model achieved:

- Accuracy: 97%
- Class 0 F1-score: 1.00
- Class 1 F1-score: 0.96
- Class 2 F1-score: 0.95
- Macro Average F1-score: 0.97
- Weighted Average F1-score: 0.97

## Key Learning

This project demonstrates that feature scaling is particularly important for distance-based algorithms such as KNN.

Without scaling, features with large numerical ranges can dominate distance calculations. StandardScaler places the features on comparable scales, allowing KNN to use the available information more effectively.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Conclusion

The project demonstrates a complete machine learning workflow, from exploratory data analysis and preprocessing to model training and evaluation.

Applying StandardScaler significantly improved KNN classification performance from **80.56% to 97.22%**, highlighting the importance of appropriate preprocessing for distance-based machine learning algorithms.
