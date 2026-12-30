# Readmission — Patient Management and Readmission Risk (Django)

A Django web application to record patients and estimate their risk of hospital readmission with a machine learning model. It is the prediction module of **Healthy Living**, an academic hospital platform (ESPRIT, 2024).

## Features
- Patient records: identity, medical history, weight, height and profile photo
- Automatic BMI and age calculation
- Readmission risk model: logistic regression with 5-fold cross-validation
- Results page with accuracy, F1 score and ROC curve, plus a downloadable report

## About the data
This is a learning prototype. The model is trained on patients entered in the app, with data augmentation. The "readmission" label is derived from the medical history, so the results only show how the pipeline works: they are not clinical predictions.

## Stack
Python · Django · scikit-learn · pandas · Matplotlib · SQLite

## Run it
```bash
pip install django scikit-learn pandas matplotlib pillow
python manage.py migrate
python manage.py runserver
```
Then open http://127.0.0.1:8000/patients/

| Page | URL |
|---|---|
| Patient list | `/patients/` |
| Add a patient | `/patients/add/` |
| Model results | `/patients/results/` |

---
Built by [Gniné Diarra](https://gninediarra.dev) · AI engineering student at ESPRIT
