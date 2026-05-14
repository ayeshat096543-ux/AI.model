# Internship Selection Prediction Model

## Project Overview
This project uses a **Random Forest Classifier** to predict whether a student will be selected for an internship based on various academic and professional parameters.

## Dataset Features
The model analyzes 20 input features, including:
* **Academic Metrics:** CGPA, College Tier, and Backlogs.
* **Technical Skills:** Coding test scores, Github score, and Certifications.
* **Soft Skills:** Communication score and Interview performance.
* **Experience:** Previous internships and projects count.

## Model Performance
The model was trained on a dataset of 10,000 students and achieved the following results:
* **Accuracy:** 76.35%
* **Key Metrics:** High recall for selected candidates, ensuring most qualified students are identified.

## Files in this Repository
* `internship_selection_model.pkl`: The trained Random Forest model saved using Joblib.
* `prediction_results.csv`: Sample predictions against actual test data.

## How to Use
You can load this model using `joblib`:
```python
import joblib
model = joblib.load('internship_selection_model.pkl')
