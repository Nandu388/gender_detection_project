# Gender Detection System using Machine Learning and Flask

## Project Overview

This project is a simple Gender Detection Web Application developed using:

* Python
* Machine Learning
* Flask
* Scikit-learn

The application predicts gender based on a person's name using a classification algorithm.

---

# Features

* Gender prediction from names
* Machine Learning classification model
* Flask web application
* CSV dataset support
* Simple frontend interface

---

# Technologies Used

* Python
* Flask
* Pandas
* Scikit-learn
* Joblib

---

# Project Structure

```text
gender_detection_project/
│
├── app.py
├── train_model.py
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
│
├── dataset/
│   └── gender_data.csv
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── README.md
```

---

# Dataset Format

Example dataset:

```csv
id,name,gender
1,Kanoj,Male
2,Sneha,Female
3,Rahul,Male
4,Priya,Female
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/gender-detection-project.git
```

## Open Project Folder

```bash
cd gender-detection-project
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Train Machine Learning Model

Run:

```bash
python train_model.py
```

This generates:

* model.pkl
* vectorizer.pkl

---

# Run Flask Application

```bash
python app.py
```

---

# Open in Browser

```text
http://127.0.0.1:5000
```

---

# Machine Learning Algorithm

This project uses:

## Naive Bayes Classification

Used for:

* Text classification
* Name-based prediction
* Small datasets

---

# Example Prediction

| Name  | Predicted Gender |
| ----- | ---------------- |
| Nandini | Female           |
| Rahul | Male             |

# Output 
---<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/4b5f3418-b1d4-4fa1-9abc-0103db0eb02f" />


# Future Enhancements

* Large dataset support
* Deep Learning integration
* Accuracy visualization
* Deployment on cloud
* API integration

---

# Author

Developed by Your Name

---

# License

This project is for educational purposes.
