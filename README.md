# InternCircle Project 4: Titanic Survival Prediction

## 📌 Project Overview
This project uses Machine Learning to predict Titanic passenger survival with a Decision Tree Classifier and compares its performance with a majority-class baseline.

## 🎯 Objectives
- Understand train-test splitting.
- Train a Decision Tree Classifier using Scikit-learn.
- Evaluate the model using Accuracy, Confusion Matrix, and Mean Squared Error (MSE).
- Compare the model with a baseline classifier.
- Identify model limitations.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle Notebook

## 📊 Results

| Metric | Decision Tree | Baseline |
|---|---:|---:|
| Accuracy | 79.33% | 61.45% |
| Mean Squared Error | 0.2067 | 0.3855 |

The Decision Tree performed better than the baseline on the held-out test dataset.

## ⚠️ Limitations
- The dataset is relatively small.
- The model may overfit.
- Survivor recall was approximately 55%, so some actual survivors were incorrectly classified.

## 📁 Project File
- `InternCircle_Project4_ML_Classifier.zip` — Contains the generated project outputs and supporting files.

## ✅ Conclusion
This project demonstrates a basic Machine Learning workflow, including data preprocessing, model training, testing, evaluation, and baseline comparison.

**InternCircle — Project 4**
