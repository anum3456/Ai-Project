# AI Face Recognition Attendance System

An AI-powered **Face Recognition Attendance System** built using **Python, Flask, OpenCV, and Machine Learning**.

This project automatically detects and recognizes faces through a webcam and marks attendance in real time. It provides an efficient, contactless, and smart attendance solution for schools, colleges, offices, and organizations.

---

# Features

* Real-time face detection using webcam
* Face recognition using Machine Learning (KNN Classifier)
* Automatic attendance marking
* Stores attendance with date and time
* Simple and user-friendly Flask web interface
* Easy dataset collection and model training
* Attendance records saved in CSV format
* Fast and lightweight system

---

#Tech Stack

* **Python**
* **Flask**
* **OpenCV**
* **NumPy**
* **Pandas**
* **Scikit-learn**
* **Joblib**
* **HTML**
* **CSS**
* **Bootstrap**

---

# Project Structure

```bash
AI Project/
│
├── Attendance/                           # Saved attendance records
│
├── static/
│   ├── faces/                            # Stored face dataset/images
│   └── face_recognition_model.pkl        # Trained ML model
│
├── templates/                            # HTML templates/UI pages
│
├── haarcascade_frontalface_default.xml   # Haarcascade face detector
├── app.py                                # Main Flask application
├── requirements.txt                      # Project dependencies
└── README.md
```

---

# Installation & Setup

## Clone the Repository

```bash
git clone https://github.com/your-username/ai-face-recognition-attendance.git
cd AI-Project
```

---

## Create Virtual Environment (Recommended)

```bash
python -m venv venv
```

### Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

### Mac/Linux

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
python app.py
```

---

## Open in Browser

```bash
http://127.0.0.1:5000/
```

---

# How It Works

1. Run the Flask application
2. Open the webcam through the web interface
3. The system captures and detects faces
4. The trained ML model compares faces with stored datasets
5. If a face matches:

   * Attendance is marked automatically
   * Date and time are saved
6. Attendance records are stored inside the `Attendance/` folder

---

# Machine Learning Model

The system uses a **K-Nearest Neighbors (KNN)** classifier for face recognition.

### Training Process

* Face images are collected and stored
* Images are converted into numerical data
* The model is trained using labeled face data
* Trained model is saved as:

```bash
face_recognition_model.pkl
```

---

#Attendance Format

Attendance is stored in CSV format:

```csv
Name,Time,Date
Anum,09:10:21,2026-05-07
Ayesha,09:12:45,2026-05-07
```

If you like this project, give it a ⭐ on GitHub and share it with others!
