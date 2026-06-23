# 🚀 PlacementForge

An AI-powered Placement Prediction System that leverages Machine Learning to estimate a student's placement probability based on academic performance indicators.

---

## 📌 Overview

PlacementForge is a predictive analytics web application developed using Flask and Scikit-learn. The system processes student attributes such as IQ and CGPA, applies feature scaling, and utilizes a trained classification model to predict placement outcomes with confidence scores.

---

## ✨ Features

* Machine Learning based placement prediction
* Real-time prediction through a web interface
* Probability-based confidence scoring
* Data preprocessing using feature scaling
* Lightweight and responsive Flask application
* Simple and intuitive user experience

---

## 🛠️ Tech Stack

| Technology   | Purpose                   |
| ------------ | ------------------------- |
| Python       | Core Programming Language |
| Flask        | Web Framework             |
| Scikit-learn | Machine Learning          |
| NumPy        | Numerical Computation     |
| Pickle       | Model Serialization       |
| HTML/CSS     | Frontend Interface        |

---

## 📂 Project Structure

```bash
PlacementForge/
│
├── app.py
├── model.pkl
├── scaler.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── assets/
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/PlacementForge.git
cd PlacementForge
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python app.py
```

---

## 🧠 Machine Learning Pipeline

1. Collect student data
2. Perform feature preprocessing
3. Scale features using StandardScaler
4. Train classification model
5. Serialize model using Pickle
6. Deploy model with Flask
7. Generate predictions with confidence scores

---

## 📊 Input Parameters

| Parameter | Description                  |
| --------- | ---------------------------- |
| IQ        | Student IQ Score             |
| CGPA      | Student Academic Performance |

---

## 🎯 Output

The system predicts:

* Placed ✅
* Not Placed ❌

Additionally, a confidence score is generated to indicate prediction certainty.

---

## 🔮 Future Improvements

* Multiple ML algorithm comparison
* Advanced feature engineering
* Student profile analytics dashboard
* Resume analysis integration
* Placement trend visualization
* Cloud deployment support

---

## 👨‍💻 Author

**Aditya Bhardwaj**

B.Tech Computer Science Engineering

Machine Learning | Cloud Computing | Data Analytics

---

## 📜 License

This project is developed for educational and portfolio purposes.
