# 🦠 Bird Flu Diagnosis System

Flask-based healthcare web application designed to analyze bird flu symptoms, estimate infection risk, and recommend nearby hospitals using Google Maps API integration.

---

## 🚀 Features

- Bird flu risk prediction based on symptoms
- Symptom-based scoring and diagnosis
- Nearby hospital recommendations using Google Maps API
- Medicine and home remedy suggestions
- REST API-based backend
- Flask web application interface

---

## 🛠 Technologies Used

- Python
- Flask
- REST API
- Google Maps Places API
- HTML/CSS
- JSON
- Requests Library

---

## 📂 Project Structure

```bash
.
├── static/
├── templates/
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/bird-flu-diagnosis-system.git
cd bird-flu-diagnosis-system
```

---

## 🔧 Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Project

```bash
python app.py
```

---

## 📍 Features Overview

### Symptom Analysis
The system evaluates:
- Fever
- Cough
- Sore throat
- Fatigue
- Difficulty breathing
- Travel history

and generates a bird flu risk score.

---

### Nearby Hospital Recommendation
Uses Google Maps Places API to:
- Detect nearby hospitals
- Display hospital names and addresses
- Generate Google Maps navigation links

---

## 💊 Recommendations Provided

- Basic medicine suggestions
- Home remedies
- Risk-based health guidance

---

## 🌐 API Endpoints

### Diagnose Symptoms

```bash
POST /diagnose
```

### Nearby Hospitals

```bash
POST /nearby_hospitals
```

---

## 🔒 Security Note

Google API keys should be stored securely using environment variables and `.env` files.

---

## 🔮 Future Enhancements

- AI-based disease prediction
- Chatbot integration
- Medical report analysis
- User authentication system
- Cloud deployment
