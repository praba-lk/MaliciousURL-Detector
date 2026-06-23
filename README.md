# MaliciousURL-Detector
A machine learning-powered cybersecurity solution that detects phishing and malicious URLs using feature engineering, Flask, scikit-learn, Docker, and GitHub Actions. 🔒🚀🤖
# 🔒 Malicious URL Detection System

## Overview

The Malicious URL Detection System is a machine learning-based cybersecurity solution designed to identify phishing and malicious websites before users interact with them. The system analyzes URL characteristics using feature engineering techniques and classifies URLs as legitimate or malicious using supervised machine learning models.

The application is built with Flask for deployment and containerized using Docker to ensure consistent execution across development, testing, and production environments.

---

## Features

* Detects phishing and malicious URLs
* Feature extraction from URL patterns and characteristics
* Machine learning-based classification
* Real-time URL prediction through a Flask web interface
* Dockerized deployment for portability and scalability
* CI/CD automation using GitHub Actions
* Easy integration into cybersecurity workflows

---

## Tech Stack

| Technology        | Purpose                   |
| ----------------- | ------------------------- |
| Python            | Core Development          |
| Flask             | Web Application Framework |
| scikit-learn      | Machine Learning Models   |
| Random Forest     | Classification Algorithm  |
| Gradient Boosting | Classification Algorithm  |
| Docker            | Containerization          |
| GitHub Actions    | CI/CD Automation          |

---

## Problem Statement

Cybercriminals frequently use malicious URLs to conduct phishing attacks, steal credentials, and distribute malware. Manual identification of suspicious websites is difficult and prone to human error.

This project provides an automated machine learning solution capable of detecting malicious URLs based on extracted URL features and classification models.

---

## System Architecture

```text
User URL Input
       │
       ▼
 Feature Extraction
       │
       ▼
 Machine Learning Model
(Random Forest / Gradient Boosting)
       │
       ▼
 Prediction Engine
       │
       ▼
 Legitimate URL / Malicious URL
```

---

## Key Features Used

### URL Feature Engineering

* URL Length
* Number of Dots
* Number of Special Characters
* Presence of Suspicious Keywords
* Domain Characteristics
* Path and Query Features

### Machine Learning Models

* Random Forest Classifier
* Gradient Boosting Classifier

### Deployment

* Flask-based web application
* Docker containerization
* Automated build and deployment using GitHub Actions

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/malicious-url-detection.git

cd malicious-url-detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python app.py
```

Access the application through:

```text
http://localhost:5000
```

---

## Docker Deployment

### Build Image

```bash
docker build -t malicious-url-detector .
```

### Run Container

```bash
docker run -p 5000:5000 malicious-url-detector
```

---

## CI/CD Pipeline

GitHub Actions automates:

* Code validation
* Dependency installation
* Automated testing
* Docker image build process
* Deployment workflow execution

---

## Use Cases

* Phishing Website Detection
* Enterprise Security Monitoring
* Secure Browsing Applications
* Threat Intelligence Systems
* Cybersecurity Awareness Platforms

---

## Future Enhancements

* Deep Learning-based URL Classification
* Browser Extension Integration
* Real-Time Threat Intelligence Feeds
* API-based Detection Service
* Cloud Deployment with Kubernetes
* Monitoring with Prometheus and Grafana

---

## Learning Outcomes

This project provided hands-on experience in:

* Machine Learning Classification
* Cybersecurity Applications of AI
* Feature Engineering
* Flask Application Development
* Docker Containerization
* CI/CD with GitHub Actions
* MLOps Fundamentals

---

## Author

**Praba L K**

Software Engineer | Cloud & DevOps Enthusiast | AI/ML Practitioner


