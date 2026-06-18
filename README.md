# 📧 Email Spam Detection System

> An offline full stack machine learning application for classifying email messages as **Spam** or **Not Spam**.

Built using **Python**, **Flask**, **Scikit-learn**, and **SQLite**, this project combines machine learning with web technologies to provide real-time email classification through a secure and user-friendly interface.

This application is an enhanced version of my **HAL Internship Project**, further developed as a **Final Semester Project**.

---

## ✨ Highlights

* 🔐 User Registration and Login
* 👤 Role-Based Access Control (Admin/User)
* 🤖 Real-Time Email Spam Classification
* 📊 Admin Dashboard with Detection Statistics
* 📝 Prediction History Tracking
* 💾 Local SQLite Database
* 🌐 Fully Offline Deployment

---

## 🧠 Machine Learning Approach

The system uses the **Multinomial Naive Bayes** algorithm to classify email content.

### Workflow

```text id="3n6g5d"
Email Input → Text Vectorization → Trained Model → Prediction Result
```

---

## 🛠️ Tech Stack

| Category         | Technologies         |
| ---------------- | -------------------- |
| Frontend         | HTML, CSS            |
| Backend          | Python, Flask        |
| Machine Learning | Scikit-learn, Pandas |
| Database         | SQLite               |
| Model Storage    | Pickle (.pkl)        |

---

## 📂 Directory Structure

```text id="8o6m4v"
Email Spam Detection Project/
├── app.py
├── train_model.py
├── spam_model.pkl
├── vectorizer.pkl
├── users.db
├── dataset/
├── static/
├── templates/
└── Output/
```

---

## 🚀 Installation & Execution

### Clone the Repository

```bash id="nssgg8"
git clone <repository-url>
cd Email-Spam-Detection-Project
```

### Install Required Packages

```bash id="njmzrn"
pip install flask pandas scikit-learn
```

### Train the Model

```bash id="jv7b2z"
python train_model.py
```

### Run the Application

```bash id="jrf1oz"
python app.py
```

### Open in Browser

```text id="uq99nq"
http://127.0.0.1:5000/
```

---

## 📸 Application Screens

* Welcome Page
* Login & Registration
* Spam Detection Interface
* Admin Dashboard
* Prediction Results

Application screenshots are available in the **Output/** folder.

---

## 🔮 Future Scope

* Email Client Integration
* Password Encryption
* Cloud Deployment
* Advanced Deep Learning Models
* Multi-Language Support

---

## 👩‍💻 Author

**Prajvitha P**
**Final Semester Project**
