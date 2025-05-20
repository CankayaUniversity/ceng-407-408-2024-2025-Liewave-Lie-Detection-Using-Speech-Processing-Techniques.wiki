#  Software Design Document (SDD)

## LieWave: Lie Detection Using Speech Processing Techniques

---

##  1. Introduction

This document provides a detailed description of the software design for the **LieWave** project, which focuses on detecting deception through speech processing. The system analyzes **acoustic**, **prosodic**, and **emotional** features using machine learning techniques. The design choices outlined here serve as a development roadmap and align stakeholder expectations.

---

### 1.1 Purpose

The purpose of this document is to outline the design and architectural choices of the system and guide development. Main goals:

- Establishing a comprehensive software design framework  
- Guiding the engineering and testing teams  
- Aligning stakeholders on the technical scope  

---

### 1.2 Definitions

| Term                      | Definition                                                             |
|---------------------------|------------------------------------------------------------------------|
| Lie Detection             | Identifying deception using speech signals                             |
| Speech Processing         | Techniques for analyzing and extracting features from speech           |
| CNN                       | Convolutional Neural Network for structured data (e.g., spectrograms)  |
| LSTM                      | Long Short-Term Memory network for sequential audio data               |
| Librosa                   | Python library for audio feature extraction                            |
| TensorFlow / PyTorch      | Frameworks for deep learning model development                         |
| Deceptive Speech Corpus   | Dataset for training deception detection models                        |

---

## 2. System Overview

The LieWave system aims to classify speech as truthful or deceptive using advanced AI.

---

### 2.1 System Components

####  Speech Preprocessing Module
- Audio cleaning and segmentation
- Acoustic feature extraction via **Librosa**

####  Machine Learning Module
- SVM for traditional classification
- CNN/LSTM for deep learning-based deception detection

####  Mobile Interface
- Built with Flutter
- Allows file upload, real-time recording, and result viewing

####  Visualization Tools
- Graphical output of pitch, prosody, and emotional cues

---

### 2.2 System Interaction

1. **Audio Input:** Real-time or uploaded audio is collected  
2. **Preprocessing:** Noise removal and feature extraction  
3. **Model Analysis:** Processed features sent to ML model  
4. **Result Display:** Output (Truth, Lie, Uncertain) shown in-app  

---

### 2.3 Key Technologies and Tools

| Component              | Technology                      |
|------------------------|----------------------------------|
| Language               | Python (Backend), Dart (Frontend) |
| Libraries              | Librosa, TensorFlow, PyTorch     |
| Frameworks             | Flask (API), Flutter (App)       |
| ML Serving             | TensorFlow Serving               |
| Database               | PostgreSQL                       |
| Deployment             | Docker                           |

---

##  3. System Design

A comprehensive breakdown of the architectural and behavioral design.

---

### 3.1 Architectural Design

#### 3.1.1 System Architecture Overview

- **Mobile App (Frontend):**
  - User interface for login, audio upload, real-time detection

- **Backend Server:**
  - Handles authentication, audio handling, model interaction

- **ML Model Server:**
  - Receives features, returns classification (Truth/Lie/Uncertain)

- **Database:**
  - Stores user data, audio metadata, and analysis results

---

#### 3.1.2 Architecture Diagram

>  _Diagram Placeholder:_  
> ![Architecture Diagram](architecturelast)

---

### 3.2 Class Diagram

>  _Diagram Placeholder:_  
> ![Class Diagram](classdiagram)

---

### 3.3 System Modelling

#### 3.3.1 Lie Detection Workflow

**Activity Diagram:**  
![Lie Detection Activity Diagram](activitiy_LieDetection)

**Sequence Diagram:**  
![Lie Detection Sequence Diagram](sequence_LieDetection)

---

#### 3.3.2 Authentication Workflow

**Activity Diagram:**  
![Authentication Activity Diagram](activity_auth)

**Sequence Diagram:**  
![Authentication Sequence Diagram](sequence_auth)

---

##  4. Interface Design

Below are mockups representing the key screens of the mobile interface:

---

### 4.1 Login Screen

> ![Login UI](UI1)

---

### 4.2 Lie Detection Screen

> ![Lie Detection UI](UI2)

---

