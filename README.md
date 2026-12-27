# 🎓 Student Placement Prediction

**Predicting student placement outcomes using Machine Learning.**

A Machine Learning web application that predicts whether a student is likely to get placed based on student-related data. This project demonstrates the application of a Decision Tree classification algorithm through a web-based interface.

---

## 📌 Project Overview

Getting placed is an important milestone for students. This project explores how Machine Learning can help analyze student-related information and estimate placement outcomes.

The application uses a trained **Decision Tree Classifier** to generate placement predictions based on the input features provided by the user.

The project covers the complete workflow, from data preprocessing and model training to backend development and deployment.

## ✨ Key Features

- 🎯 **Placement Prediction:** Predicts student placement outcomes using a trained ML model.
- 📊 **Data Preprocessing:** Prepares student data for machine learning.
- 🌳 **Decision Tree Classifier:** Uses a supervised classification algorithm.
- 🔗 **FastAPI Backend:** Handles prediction requests and backend operations.
- 💻 **Web Interface:** Built using HTML, CSS and JavaScript.
- ☁️ **Cloud Deployment:** Deployed using Render.

## 🛠️ Tech Stack

| Category             | Technologies             |
| -------------------- | ------------------------ |
| Programming Language | Python                   |
| Machine Learning     | Scikit-learn             |
| ML Algorithm         | Decision Tree Classifier |
| Data Processing      | Pandas, NumPy (if used)  |
| Backend              | FastAPI                  |
| Frontend             | HTML, CSS, JavaScript    |
| Deployment           | Render                   |

## ⚙️ How It Works

The application follows a machine learning workflow:

1. **Data Collection:** Student-related dataset is used for model development.
2. **Data Preprocessing:** Data is cleaned and prepared for training.
3. **Feature Selection:** Relevant features are selected for prediction.
4. **Model Training:** A Decision Tree Classifier is trained using the prepared dataset.
5. **Model Testing:** The trained model is evaluated on test data.
6. **Prediction:** User inputs are processed by the backend, and the model generates a placement prediction.

## 🏗️ Application Architecture

```text
          User
           |
           v
    Web Interface
 (HTML, CSS, JavaScript)
           |
           v
     FastAPI Backend
           |
           v
    Data Preprocessing
           |
           v
 Decision Tree Classifier
           |
           v
   Prediction Result
           |
           v
     Display to User
```

## 🚀 Live Demo

Try the deployed application:

[**Student Placement Prediction – Live Application**](https://student-placement-prediction-4-b3qi.onrender.com)

## 💻 Run Locally

Follow these steps to run the project on your computer.

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Student-Placement-Prediction
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Start the FastAPI server**

```bash
uvicorn app:app --reload
```

**6. Open the application**

Visit:

```text
http://127.0.0.1:8000
```

*Note: These instructions assume your FastAPI application is named `app.py`, exposes an application instance named `app`, and serves the frontend at the root URL.*

## 📂 Project Structure

```text
Student-Placement-Prediction/
│
├── app.py
├── requirements.txt
├── README.md
│
├── Template/
│   └── index.html
│
├── models/
│   └── trained_model.joblib
│
└── static/
    ├── css/
    │   └── style.css
    └── js/
        └── script.js
```

*Adjust this structure to match the actual files in your repository.*

## 📊 Model Evaluation

**Algorithm:** Decision Tree Classifier

The model is trained and tested using Scikit-learn.

Evaluation metrics to document:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

*Add your actual evaluation results here after verifying them. No performance figures are assumed.*

## 🔮 Future Improvements

- Experiment with Random Forest, Logistic Regression and XGBoost.
- Improve model performance through hyperparameter tuning.
- Add more relevant student-related features.
- Improve prediction explainability.
- Enhance the user interface and user experience.

## ⚠️ Disclaimer

This application provides machine learning-based estimates, not guaranteed placement outcomes. Actual placement decisions depend on many factors beyond the model's input data.

## 👨‍💻 Author

**Yash Geed**

B.Tech – Artificial Intelligence & Data Science

- GitHub: [yashgeed-AI-DS](https://github.com/yashgeed-AI-DS)
- LinkedIn: [Yash Geed](https://www.linkedin.com/in/yash-geed-64a263408/)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Feedback and suggestions are always welcome.**
