# 🎓 IntelliGrade

<p align="center">
  <img src="client/public/hat.svg" width="100" alt="IntelliGrade Logo"/>
</p>

<h3 align="center">AI-Powered Student Performance & Final Grade Prediction</h3>

<p align="center">
  <b>Predict academic performance. Understand outcomes. Make informed decisions.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-Enabled-008CFF?style=for-the-badge"/>
</p>

---

## 📌 Overview

**IntelliGrade** is a machine learning-powered web application designed to predict a student's final academic grade based on selected academic performance indicators.

The application takes four inputs:

- Study Time
- Number of Absences
- First Period Grade (G1)
- Second Period Grade (G2)

These values are processed by a pre-trained machine learning model to estimate the student's final grade on a scale of 0–20.

Based on the predicted result, IntelliGrade also determines whether the student is likely to **PASS or FAIL**.

The application combines an interactive React frontend with a Python Flask backend to provide a simple and intuitive prediction experience.

---

## ✨ Features

- 🎯 **Final Grade Prediction** – Estimates the student's final academic grade using a machine learning model.
- 📚 **Study Time Analysis** – Accepts study hours as one of the prediction inputs.
- 📅 **Attendance Consideration** – Includes student absences in the prediction process.
- 📊 **Previous Grade Analysis** – Uses G1 and G2 academic scores.
- ✅ **Pass/Fail Classification** – Determines the predicted academic outcome.
- 📈 **Visual Result Display** – Displays the predicted grade along with a visual progress indicator.
- 🌌 **Interactive UI** – Features an animated background powered by Vanta.js and Three.js.
- ⚡ **Responsive Interface** – Built with React and Tailwind CSS.

---

## 🖥️ Application Workflow

<p align="center">
  <img src="https://img.shields.io/badge/STEP%2001-Student%20Input-008CFF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/STEP%2002-Backend%20Processing-008CFF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/STEP%2003-ML%20Prediction-008CFF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/STEP%2004-Result%20Display-008CFF?style=for-the-badge"/>
</p>

1. The student enters their study time, absences, G1 and G2 grades.
2. The React frontend validates the input ranges.
3. The input data is sent to the Flask backend through a POST request.
4. The backend processes the input and passes the features to the pre-trained ML model.
5. The model predicts the student's final grade.
6. The backend determines the PASS/FAIL status.
7. The frontend displays the predicted grade and academic outcome.

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 19 | User interface development |
| JavaScript | Application logic |
| Tailwind CSS 4 | Styling and responsive UI |
| React Router DOM | Client-side navigation |
| Vite | Development server and build tool |
| Three.js | 3D graphics support |
| Vanta.js | Interactive animated background |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | REST API development |
| Flask-CORS | Cross-origin communication |
| Joblib | Loading the serialized ML model |
| Scikit-learn | Machine learning model support |
| NumPy | Numerical operations |
| Pandas | Data processing dependency |
| Gunicorn | Production WSGI server |

### Machine Learning

- Pre-trained serialized model (`final_model.pkl`)
- Four prediction features: `studytime`, `absences`, `G1`, and `G2`
- Regression-based numerical grade prediction interface
- Predicted grade constrained to the range of 0–20

*The exact estimator algorithm and training configuration are not documented in the current repository.*

---

## 📂 Project Structure

```text
IntelliGrade/
│
├── client/
│   ├── public/
│   │   └── hat.svg
│   │
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   └── Result.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── server/
│   ├── app.py
│   ├── final_model.pkl
│   └── requirements.txt
│
└── README.md
```

---

## ⚙️ Getting Started

Follow these steps to run IntelliGrade locally.

### Prerequisites

Make sure you have installed:

- Node.js and npm
- Python 3
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd IntelliGrade
```

### 2. Set Up the Backend

Navigate to the server directory:

```bash
cd server
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask server:

```bash
python app.py
```

The backend will run at:

```text
http://127.0.0.1:5000
```

### 3. Set Up the Frontend

Open another terminal and navigate to the client directory:

```bash
cd client
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed by Vite, usually:

```text
http://localhost:5173
```

---

## 🔗 API Reference

IntelliGrade uses a Flask REST API to communicate between the frontend and backend.

### Base Endpoint

```text
POST /predict
```

### Request Body

Content-Type: `application/json`

```json
{
  "studytime": 10,
  "absences": 5,
  "g1": 12,
  "g2": 14
}
```

### Input Parameters

| Parameter | Description | Accepted Range |
|---|---|---|
| `studytime` | Study time in hours | 0–24 |
| `absences` | Number of absences | 0–100 |
| `g1` | First period grade | 0–20 |
| `g2` | Second period grade | 0–20 |

### Response

```json
{
  "prediction": 15.42,
  "status": "PASS"
}
```

The response contains:

- `prediction`: Predicted final grade, rounded to two decimal places.
- `status`: Predicted academic outcome (`PASS` or `FAIL`).

### Prediction Criteria

| Predicted Grade | Result |
|---|---|
| 10 or above | PASS |
| Below 10 | FAIL |

---

## 🌐 Deployment

The frontend currently sends prediction requests to the following deployed backend:

```text
https://intelligrade-lpnw.onrender.com/predict
```

The backend uses Flask and includes Gunicorn as a production server dependency.

For local development, update the frontend API endpoint in:

```text
client/src/pages/Home.jsx
```

Replace the deployed endpoint with:

```javascript
http://127.0.0.1:5000/predict
```

## 🌐 Live Demo

<p align="center">

<a href="https://intelli-grade.vercel.app/">
  <img src="https://img.shields.io/badge/Frontend-Live%20Demo-008CFF?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>

<a href="https://intelligrade-lpnw.onrender.com/">
  <img src="https://img.shields.io/badge/Backend-Render-000000?style=for-the-badge&logo=render&logoColor=white"/>
</a>

</p>

IntelliGrade is deployed and accessible online.

- **Frontend:** React application hosted on Vercel.
- **Backend:** Flask API hosted on Render.

Experience IntelliGrade directly through the live application:

### [🚀 Launch IntelliGrade](https://intelli-grade.vercel.app/)

## 🔮 Future Improvements

Potential enhancements for future development:

- [ ] Improve input validation and error handling.
- [ ] Add detailed student performance analytics.
- [ ] Introduce graphical performance visualizations.
- [ ] Add prediction history and student records.
- [ ] Improve model evaluation and prediction accuracy.
- [ ] Add model training and evaluation documentation.
- [ ] Introduce personalized academic recommendations.
- [ ] Improve deployment configuration and environment management.

---

## ⚠️ Disclaimer

IntelliGrade provides machine learning-based academic grade estimates using the supplied input features.

Predictions are estimates and should not be treated as guaranteed academic outcomes or official grades.

The application is intended for educational and experimental purposes.

---

## 👨‍💻 Developer

**Chaitanya Pahade**

Aspiring Software Engineer | AI/ML Explorer | Full Stack Developer

<p align="left">
  <a href="https://github.com/pahadedchaitanya">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/chaitanyapahade95/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://codolio.com/profile/pahadeD.C95">
    <img src="https://img.shields.io/badge/Codolio-000000?style=for-the-badge&logoColor=white"/>
  </a>
  <a href="https://leetcode.com/u/pahade_chaitanya95/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/>
  </a>
</p>

---

<p align="center">
  <b>Built with curiosity, powered by machine learning. 💙</b>
</p>
