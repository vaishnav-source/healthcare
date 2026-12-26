# ❤️ HealthPredict
 
### Healthcare Appointment No-Show Risk Prediction System
 
**[🔗 Live Demo](https://healthcare-x4of.onrender.com/)**
 
![HealthPredict Home page](Home.png)
![HealthPredict Section ](prediciton.png)
 
HealthPredict is a machine learning web application that estimates how likely a patient is to miss a scheduled healthcare appointment. The interface opens with a scrolling heart animation that leads to the prediction form.
 
> This is a learning project, not a medical tool.
 
## 📌 Project Overview
 
Missed appointments (**no-shows**) waste staff time and medical resources, and make other patients wait longer. Knowing which appointments are at risk lets a clinic send extra reminders.
 
## ⚙️ How It Works
 
**Inputs:** gender, age, neighbourhood, scholarship, hypertension, diabetes, alcoholism, handicap, SMS received, lead time (days) and appointment weekday.
 
The app derives two more features (weekend flag and age group), then passes everything to a trained pipeline (`pipeline.pkl`).
 
**Output:**
 
| Probability | Risk Level | Prediction |
| :--- | :--- | :--- |
| Below 20% | Low | Likely to Attend |
| 20% to below 50% | Medium | Potential No-show |
| 50% and above | High | Potential No-show |
 
The classification threshold is **0.20**.
 
## 🧪 Try These Sample Inputs
 
| Field | Test 1 | Test 2 |
| :--- | :---: | :---: |
| Gender | Male | Female |
| Age | 45 | 18 |
| Neighbourhood | JARDIM DA PENHA | JARDIM DA PENHA |
| Scholarship, hypertension, diabetes, alcoholism, handicap | No | No |
| SMS received | No | Yes |
| Lead time (days) | 0 | 1 |
| Appointment weekday | Monday | Monday |
| **Probability** | **1.14%** | **22.07%** |
| **Risk level** | **Low** | **Medium** |
 
## 🛠️ Tech Stack
 
Python, Flask, XGBoost, scikit-learn, pandas, NumPy, joblib, Gunicorn, HTML, CSS, JavaScript
 
## ▶️ Run Locally
 
```bash
git clone https://github.com/vaishnav-source/healthcare.git
cd healthcare
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
 
Then open `http://127.0.0.1:5000`.
 
## 📁 Project Structure
 
```text
├── app.py              # Flask app and prediction logic
├── pipeline.pkl        # Trained model pipeline
├── medical.csv         # Dataset
├── requirements.txt
├── templates/          # HTML pages
└── static/             # CSS, JavaScript, animation frames
```
 