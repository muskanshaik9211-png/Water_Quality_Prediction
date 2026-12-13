# Water Quality Prediction Using Machine Learning

## Project Overview
This project uses machine-learning algorithms to predict water potability based on different water-quality parameters.

## Objectives
- Explore and understand water-quality data.
- Clean and preprocess the dataset.
- Apply machine-learning algorithms.
- Compare model performance.
- Identify important features influencing model predictions.

## Dataset
**Source:** [Kaggle – Water Potability Dataset](https://www.kaggle.com/datasets/adityakadiwal/water-potability)

The dataset contains 3,276 records and 10 columns, including nine water-quality features and one target variable called Potability.

## Algorithms Used
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)

## Selected Model Results
The SVM model achieved:
- Test Accuracy: 62.20%
- Balanced Accuracy: 60.14%
- Macro F1-score: 0.60

Random Forest achieved the highest cross-validation accuracy of 67.1%.
SVM was selected as the final model because it provided a better balance between the two classes, while Random Forest achieved the highest cross-validation accuracy.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Important Note
This model predicts labels from the available dataset. It does not independently verify drinking-water safety or replace laboratory testing.

## Project File
`Water_Quality_Prediction.ipynb`
