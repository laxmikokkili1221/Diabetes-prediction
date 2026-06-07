# 🩺 Diabetes Prediction System

A Machine Learning project that predicts whether a patient is diabetic based on Glucose and Insulin levels. The system trains multiple classification models and provides a simple graphical user interface (GUI) using Tkinter for real-time predictions.

---

## 📌 Features

- Data preprocessing and cleaning
- Feature scaling using StandardScaler
- Multiple machine learning algorithms:
  - K-Nearest Neighbors (KNN)
  - Logistic Regression
  - Gaussian Naive Bayes
- Model evaluation and comparison
- Interactive Tkinter GUI
- Real-time diabetes prediction

## 📊 Machine Learning Models Used

### 1. K-Nearest Neighbors (KNN)

KNN is a supervised machine learning algorithm that classifies a new data point based on the majority class of its nearest neighbors. It measures similarity between data points and assigns the class that is most common among the selected neighbors.

### 2. Logistic Regression

Logistic Regression is a classification algorithm used to predict binary outcomes. It calculates the probability of a patient being diabetic or non-diabetic based on the input features and classifies the result accordingly.

### 3. Gaussian Naive Bayes

Gaussian Naive Bayes is a probabilistic classification algorithm based on Bayes' Theorem. It assumes that the features follow a normal distribution and are independent of each other. It is fast, efficient, and works well for medical prediction tasks.

### Model Comparison

The performance of all three models was evaluated using the diabetes dataset. Their prediction accuracy was compared to identify the most suitable model for diabetes prediction.

## 🔄 Project Flowchart

```mermaid
flowchart TD
    A[Diabetes Dataset] --> B[Data Preprocessing]
    B --> C[Feature Selection<br/>Glucose & Insulin]
    C --> D[Train-Test Split]
    D --> E[Feature Scaling<br/>StandardScaler]

    E --> F[KNN Classifier]
    E --> G[Logistic Regression]
    E --> H[Gaussian Naive Bayes]

    F --> I[Model Evaluation]
    G --> I
    H --> I

    I --> J[Tkinter GUI]
    J --> K[User Inputs Glucose & Insulin]
    K --> L[Prediction]
    L --> M{Result}
    M --> N[Diabetic]
    M --> O[Non-Diabetic]
```

---

## 📂 Dataset

The project uses a diabetes dataset containing medical information of patients.

### Input Features

- Glucose
- Insulin

### Target Variable

- Outcome
  - 0 → Non-Diabetic
  - 1 → Diabetic

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Tkinter
- Jupyter Notebook

---

## 🚀 Installation

### Install Dependencies

```bash
pip install pandas numpy scikit-learn
```


## 📁 Project Structure

```text
Diabetes-Prediction-System/
│
├── diabetesssnew.ipynb
├── Diabetes.csv
├── Glucose_Output.csv
├── README.md
```

---

## ⚙️ Model Workflow

1. Load the dataset using Pandas.
2. Select Glucose and Insulin as input features.
3. Split the data into training and testing sets.
4. Standardize the data using StandardScaler.
5. Train machine learning models:
   - KNN Classifier
   - Logistic Regression
   - Gaussian Naive Bayes
6. Evaluate model performance.
7. Use the trained model for predictions through the GUI.

---

## ▶️ Running the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
diabetesssnew.ipynb
```

Run all cells to train the models and launch the prediction interface.


## 💻 How to Use

1. Enter the Glucose value.
2. Enter the Insulin value.
3. Click the Predict button.
4. View the result.

### Example

**Input**

```text
Glucose: 150
Insulin: 120
```

**Output**

  text
Prediction: Diabetic


## 📊 Machine Learning Models Used

### 1. K-Nearest Neighbors (KNN)

- Classifies data based on the nearest neighbors.
- Simple and effective for small datasets.

### 2. Logistic Regression

- Statistical classification algorithm.
- Provides probability-based predictions.

### 3. Gaussian Naive Bayes

- Probabilistic classifier based on Bayes' theorem.
- Fast and efficient for classification tasks.


## 📈 Future Enhancements

- Add more health parameters for improved accuracy.
- Save trained models using Pickle.
- Deploy as a Flask web application.
- Create a Streamlit dashboard.
- Improve GUI design.
- Add performance visualization charts.


## 📷 Sample Prediction Workflow

text
User Input
   │
   ▼
Glucose + Insulin
   │
   ▼
Data Scaling
   │
   ▼
Trained ML Model
   │
   ▼
Prediction
   │
   ├── Diabetic
   └── Non-Diabetic
```


## 👨‍💻 Author

Developed as a Machine Learning project for diabetes prediction and healthcare analytics.
https://github.com/laxmikokkili1221

## 📄 License

This project is intended for educational and research purposes only.
