# 3D Printer Error Prediction System

A Machine Learning based web application that predicts whether an error is likely to occur during a 3D printing process using X, Y, and Z direction sensor values.

The project uses machine learning techniques for sensor-data analysis and provides predictions through a Flask-based web interface.

## Features

- Predicts 3D printer errors using X, Y, and Z sensor readings
- Binary classification:
  - Error Detected
  - No Error Detected
- Handles class imbalance using SMOTE
- Compares multiple machine learning algorithms
- Uses GridSearchCV for hyperparameter tuning
- Provides a simple Flask-based web interface
- Displays user-friendly prediction results

## Machine Learning Models

The following classification algorithms were explored and evaluated:

- Logistic Regression
- Random Forest
- Support Vector Classifier (SVC)
- K-Nearest Neighbors (KNN)
- XGBoost
- Naive Bayes

The final application uses a GridSearchCV-tuned Support Vector Classifier (SVC).

### Best SVC Parameters

- C: 0.1
- Kernel: Linear

### Model Performance

The selected SVC model achieved approximately:

**Test Accuracy: 88.48%**

The dataset contains two target classes:

- `0` = No Error
- `1` = Error Found

## Input Features

The model uses three sensor measurements:

- X-direction
- Y-direction
- Z-direction

These values are provided to the trained machine learning model to predict whether an error is likely to occur.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Matplotlib
- Seaborn
- Flask
- HTML
- Bootstrap
- Jupyter Notebook / Google Colab

## Project Structure

```text
3d_printer_error_app/
│
├── templates/
│   ├── index.html
│   └── results.html
│
├── ADXL345_SensorData.csv
├── app.py
├── LP3_3D_Printer.ipynb
├── model.pkl
├── requirements.txt
├── .gitignore
└── README.md