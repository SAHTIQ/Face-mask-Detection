# 😷 Face Mask Detection using Convolutional Neural Networks (CNN)

## HackZen 2026 Open Challenge Project

An AI-powered Computer Vision project that automatically detects whether a person is wearing a face mask using a Convolutional Neural Network (CNN). The system classifies facial images into **With Mask** and **Without Mask** categories with high accuracy.

---

# Project Information

**Project Title:** Face Mask Detection using Convolutional Neural Networks (CNN)

**Domain:** Computer Vision

**Category:** Deep Learning | Image Classification

**Hackathon:** HackZen 2026 Open Challenge

**Developed By:** <Your Team Name>

---

# Table of Contents

- Project Overview
- Problem Statement
- Objectives
- Features
- System Workflow
- CNN Architecture
- Technologies Used
- Dataset
- Installation
- Project Structure
- Model Training
- Results
- Future Scope
- References
- Team Members

---

# Project Overview

Face masks play an important role in preventing the spread of infectious diseases. Monitoring whether people wear masks correctly in public places is difficult when done manually.

This project presents a **CNN-based Face Mask Detection System** that automatically classifies facial images into:

- 😷 With Mask
- ❌ Without Mask

The model is trained using labeled facial images and performs binary image classification using Deep Learning.

---

# Problem Statement

Manual monitoring of face mask usage in crowded public places is time-consuming, expensive, and prone to human error. There is a need for an intelligent computer vision system capable of automatically identifying whether an individual is wearing a face mask.

---

# Objectives

- Develop a CNN model for face mask detection.
- Automatically classify facial images.
- Improve monitoring efficiency.
- Demonstrate Deep Learning for Computer Vision.
- Build a scalable AI solution.

---

# Features

- Binary Image Classification
- CNN-based Deep Learning Model
- Automatic Feature Extraction
- Image Preprocessing
- High Prediction Accuracy
- Lightweight CNN Architecture
- Easy Deployment
- Extendable to Real-Time Detection

---

# Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| TensorFlow | Deep Learning Framework |
| Keras | CNN Development |
| OpenCV | Image Processing |
| NumPy | Numerical Computing |
| Pandas | Data Handling |
| Matplotlib | Visualization |
| Scikit-learn | Train-Test Split |
| Jupyter Notebook | Development Environment |

---

# Dataset

The project uses a publicly available Face Mask Detection dataset consisting of two classes:

- With Mask
- Without Mask

Dataset preprocessing includes:

- Image Loading
- Image Resizing
- Label Encoding
- Pixel Normalization
- Train-Test Split

---

# System Workflow

Dataset Collection
        │
        ▼
Image Preprocessing
        │
        ▼
Resize Images
        │
        ▼
Normalize Images
        │
        ▼
Train-Test Split
        │
        ▼
CNN Model
        │
        ▼
Training
        │
        ▼
Evaluation
        │
        ▼
Prediction

---

# CNN Architecture

Input Image
        │
        ▼
Conv2D (32 Filters)
        │
        ▼
ReLU
        │
        ▼
MaxPooling2D
        │
        ▼
Conv2D (64 Filters)
        │
        ▼
ReLU
        │
        ▼
MaxPooling2D
        │
        ▼
Flatten
        │
        ▼
Dense (128)
        │
        ▼
Dropout (0.5)
        │
        ▼
Dense (1)
        │
        ▼
Sigmoid
        │
        ▼
Prediction

---

# Project Structure

Face-Mask-Detection/
│
├── dataset/
│ ├── with_mask/
│ └── without_mask/
│
├── notebook/
│ └── Face_Mask_Detection.ipynb
│
├── models/
│ └── model.h5
│
├── images/
│ ├── architecture.png
│ ├── workflow.png
│ └── results.png
│
├── app.py
├── requirements.txt
├── README.md
└── LICENSE

---

# Installation

## Clone Repository

git clone https://github.com/yourusername/Face-Mask-Detection.git

cd Face-Mask-Detection

---

## Install Dependencies

pip install -r requirements.txt

---

## Run Jupyter Notebook

jupyter notebook

Open:

Face_Mask_Detection.ipynb

---

# Model Training

The CNN model is trained using:

- Optimizer: Adam
- Loss Function: Binary Cross-Entropy
- Activation Function: ReLU
- Output Activation: Sigmoid

The network automatically learns important facial features through multiple training epochs.

---

# Results

The trained CNN successfully classifies facial images into:

- With Mask
- Without Mask

The model demonstrates:

- High Accuracy
- Low Loss
- Good Generalization
- Fast Prediction

> **Replace this section with your actual training accuracy, validation accuracy, loss values, and screenshots from your notebook.**

---

# Applications

- Hospitals
- Airports
- Railway Stations
- Schools and Colleges
- Shopping Malls
- Offices
- Public Surveillance
- Smart Cities
- Healthcare Monitoring

---

# Advantages

- High Classification Accuracy
- Automatic Feature Learning
- Low Computational Cost
- Reduced Human Intervention
- Real-Time Deployment Ready
- Scalable Solution

---

# Limitations

- Depends on Dataset Quality
- Sensitive to Extreme Lighting Conditions
- Static Image Classification
- Binary Classification Only

---

# Future Scope

- Live Webcam Detection
- CCTV Integration
- Raspberry Pi Deployment
- Mobile Application
- Cloud Deployment
- Improper Mask Detection
- Face Recognition Integration
- Edge AI Deployment
- Smart Surveillance Systems

---

# References

- TensorFlow Documentation
- Keras Documentation
- OpenCV Documentation
- NumPy Documentation
- Scikit-learn Documentation
- Python Documentation
- Face Mask Detection Dataset (Include actual dataset source)

---

# Team Members

| Name | Role |
|------|------|
| Member 1 | CNN Model Development |
| Member 2 | Data Preprocessing |
| Member 3 | Documentation |
| Member 4 | Testing & Presentation |

---

# License

This project is developed for educational and hackathon purposes.

---

# Acknowledgements

We sincerely thank the organizers of **HackZen 2026 Open Challenge** for providing an opportunity to develop an innovative Computer Vision solution. We also acknowledge the developers and contributors of the open-source libraries and publicly available datasets used in this project.
