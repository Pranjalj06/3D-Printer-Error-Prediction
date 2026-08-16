# 3D Printer Error Prediction System

A Machine Learning-based web application that predicts whether an error is likely to occur during a 3D printing process using X, Y, and Z direction sensor readings.

The project analyzes ADXL345 sensor data, compares multiple machine learning classification algorithms, handles class imbalance using SMOTE, and provides real-time predictions through a Flask-based web interface.

## Live Demo

The deployed web application is available here:
https://pranjalj06.pythonanywhere.com/

## Features

- Predicts potential 3D printer errors using X, Y, and Z sensor readings
- Binary classification:
  - `0` → No Error
  - `1` → Error Detected
- Handles class imbalance using SMOTE
- Compares multiple machine learning algorithms
- Performs hyperparameter tuning using GridSearchCV
- Uses a tuned Support Vector Classifier (SVC) for the final prediction system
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

After model evaluation and hyperparameter tuning, the final application uses a **GridSearchCV-tuned Support Vector Classifier (SVC)**.

### Best SVC Parameters

- **C:** 0.1
- **Kernel:** Linear

### Model Performance

The selected SVC model achieved:

**Test Accuracy: 88.48%**

## Dataset

The project uses ADXL345 accelerometer sensor data containing measurements from three axes:

- X-direction
- Y-direction
- Z-direction

The target variable is `Error_found`:

- `0` = No Error
- `1` = Error Found

SMOTE (Synthetic Minority Over-sampling Technique) was applied to the training data to address class imbalance.

## Application Screenshots

### Sensor Input

Users enter X, Y, and Z sensor readings into the web application.

![Sensor Input](screenshots/homepage.png)

### Error Detected

The system displays an alert when the model predicts a potential printing error.

![Error Detected](screenshots/error-result.png)

### No Error Detected

The system confirms when the supplied sensor readings are classified as normal.

![No Error Detected](screenshots/no-error-result.png)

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
- Git & GitHub

## Project Structure

```text
3d_printer_error_app/
│
├── screenshots/
│   ├── home.png
│   ├── error-result.png
│   └── no-error-result.png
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
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Pranjalj06/3D-Printer-Error-Prediction.git
cd 3D-Printer-Error-Prediction
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

On Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

Open the local Flask URL displayed in the terminal, typically:

```text
http://127.0.0.1:5000
```

## How It Works

1. The user enters X, Y, and Z accelerometer sensor readings.
2. Flask receives the input values from the web interface.
3. The values are converted into the format required by the trained ML model.
4. The trained SVC model performs the classification.
5. The application displays either:
   - ⚠️ **Error Detected**
   - ✅ **No Error Detected**

## Future Improvements

- Integrate live sensor readings directly from a 3D printer
- Add real-time monitoring and visualization
- Store prediction history for analysis
- Improve model evaluation with additional sensor data
- Develop an automated alert system for detected errors

## Disclaimer

This project is intended for educational and experimental purposes. Predictions should not be treated as a replacement for professional industrial monitoring or safety systems.
