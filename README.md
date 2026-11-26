# 🩺 Diabetes Prediction Using Machine Learning

## 🌐 Live Application
**Try the application here:**  
https://diabetes-prediction-app-eomsbst4xsccsqtyztfhtr.streamlit.app/

---

## 📌 Project Overview

Diabetes is a chronic health condition that affects how the human body regulates blood glucose levels.

This project aims to build a **Machine Learning-based Diabetes Prediction System** using Python and Scikit-learn.

A Decision Tree Classification algorithm is used to predict whether a patient is likely to have diabetes based on medical input features such as glucose level, blood pressure, BMI, age, and other health-related information.

The trained Machine Learning model is integrated into a Streamlit web application, allowing users to enter patient information and obtain a model prediction through an interactive interface.

## 🎯 Project Objectives

- To analyze and preprocess diabetes-related data.
- To identify important input features for diabetes prediction.
- To handle missing and invalid values.
- To build a Machine Learning classification model.
- To evaluate the trained model using performance metrics.
- To develop an interactive web application using Streamlit.
- To deploy the application online using Streamlit Community Cloud.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning |
| Decision Tree Classifier | Prediction algorithm |
| Joblib | Saving and loading the model |
| Streamlit | Web application development |
| GitHub | Version control and project hosting |
| Streamlit Community Cloud | Application deployment |

## 📊 Dataset Description

The dataset contains medical information used to predict diabetes.

It consists of the following 8 input features and 1 target variable.

### Input Features

| Feature | Description |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Skin fold thickness |
| Insulin | Insulin level |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age of the patient |

### Target Variable

| Feature | Description |
|---|---|
| Outcome | 0 = No Diabetes, 1 = Diabetes |

## 🔍 Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Checked the first and last records.
3. Examined dataset information and data types.
4. Checked the number of rows and columns.
5. Generated descriptive statistical summaries.
6. Checked duplicate records.
7. Identified invalid zero values in Glucose, BloodPressure, SkinThickness, Insulin, and BMI.
8. Replaced invalid zero values with NaN.
9. Analyzed feature distributions using histograms.
10. Checked feature skewness.
11. Used mean imputation for approximately normally distributed features.
12. Used median imputation for skewed features.
13. Analyzed the target variable distribution.

## 📈 Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the dataset.

The following visualizations were created:

- Histograms of numerical features.
- Diabetes class distribution using a bar chart.
- Descriptive statistical analysis.

These visualizations helped understand feature distributions and class imbalance.

## 🤖 Machine Learning Model

A **Decision Tree Classifier** was selected for diabetes prediction.

### Model Configuration

```python
DecisionTreeClassifier(
    max_depth=3,
    class_weight="balanced",
    random_state=42
)
```

### Train-Test Split

The dataset was divided into training and testing sets.

- Training data: 80%
- Testing data: 20%
- Random state: 42
- Stratification: Enabled

### Model Evaluation

The trained model was evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

A Decision Tree visualization was also generated to understand the model's decision-making process.

## 💾 Model Saving

After training, the Decision Tree model was saved using Joblib.

```python
import joblib

joblib.dump(decision_tree, "model.pkl")
```

The saved model is loaded by the Streamlit application to generate predictions without retraining.

## 🖥️ Streamlit Web Application

The trained model was integrated into an interactive Streamlit application.

### Application Features

- User-friendly interface.
- Eight patient input fields.
- Interactive number input controls.
- Predict button.
- Real-time model prediction.
- Prediction result display.

### Prediction Categories

- **0 – No Diabetes**
- **1 – Diabetes**

## 📁 Project Structure

```text
diabetes-prediction-app/
│
├── app.py
│   └── Streamlit web application
│
├── model.pkl
│   └── Trained Decision Tree model
│
├── requirements.txt
│   └── Required Python libraries
│
└── README.md
    └── Project documentation
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/diabetes-prediction-app.git
```

### Step 2: Navigate to the Project Folder

```bash
cd diabetes-prediction-app
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Streamlit Application

```bash
python -m streamlit run app.py
```

### Step 5: Open the Application

Open the following URL in your browser:

```text
http://localhost:8501
```

## 📦 Requirements

The project uses the following Python libraries:

```text
streamlit
pandas
numpy
scikit-learn==1.6.1
joblib
```

## 🚀 Deployment

The application is deployed using **Streamlit Community Cloud**.

Deployment steps:

1. Upload the project files to GitHub.
2. Connect the GitHub repository to Streamlit Community Cloud.
3. Select the main branch.
4. Select `app.py` as the main application file.
5. Configure the compatible Python version.
6. Deploy the application.
7. Access the application using the generated public URL.

### Live Project Link

https://diabetes-prediction-app-eomsbst4xsccsqtyztfhtr.streamlit.app/

## 🔮 Future Enhancements

The project can be improved with the following features:

- Implement additional Machine Learning algorithms.
- Compare model performance.
- Improve prediction accuracy through model tuning.
- Add interactive data visualizations.
- Create a prediction history feature.
- Improve the user interface and dashboard design.
- Add better input validation.
- Introduce model explainability features.

## ⚠️ Disclaimer

This project is developed for educational and academic purposes only.

The predictions generated by this Machine Learning model are not medical diagnoses and should not be used as a substitute for professional medical advice, diagnosis, or treatment.

Always consult a qualified healthcare professional for medical assessment.

## 👨‍💻 Project Information

**Project Name:** Diabetes Prediction Using Machine Learning

**Domain:** Machine Learning / Healthcare

**Algorithm:** Decision Tree Classification

**Frontend:** Streamlit

**Programming Language:** Python

**Deployment Platform:** Streamlit Community Cloud

**Project Status:** Completed and Deployed 🚀

---

⭐ If you find this project interesting, feel free to explore the repository and try the live application!
