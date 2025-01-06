# Software Design Document (SDD)  
## LieWave: Lie Detection Using Speech Processing Techniques  

---

## 1. Introduction  

This document provides a detailed description of the software design for the **"Lie Detection Using Speech Processing Techniques"** project. The system analyzes acoustic, prosodic, and emotional features to detect deception. It outlines the project's purpose, scope, and components, focusing on technical details and architectural decisions.  

The project serves as a roadmap for guiding the development team and stakeholders, integrating speech analysis and machine learning to deliver an effective solution for detecting deceptive behavior.  

### 1.1 Purpose  

The purpose of this document is to outline the design and architectural choices for the **Lie Detection Using Speech Processing Techniques** project and provide guidance during development. Key objectives include:  

- Establishing a comprehensive framework for system design.  
- Providing a clear roadmap for the engineering team.  
- Aligning stakeholders' understanding of the project.  

### 1.2 Definitions  

| Term                      | Definition                                                                                       |  
|---------------------------|--------------------------------------------------------------------------------------------------|  
| Lie Detection             | The process of identifying deception by analyzing speech features.                               |  
| Speech Processing         | Techniques used to analyze and extract features from speech signals.                             |  
| CNN (Convolutional Neural Network) | A deep learning model used to analyze structured data such as speech.                      |  
| LSTM (Long Short-Term Memory)      | A type of neural network effective for sequential data like audio.                        |  
| Librosa                   | A Python library for audio analysis and feature extraction.                                      |  
| TensorFlow/PyTorch        | Frameworks used for building and training machine learning models.                                |  
| Deceptive Speech Corpus   | A dataset designed for research in speech-based deception detection.                             |  

---

## 2. System Overview  

The project is designed to detect deceptive behavior by analyzing speech features. It combines advanced speech processing techniques and machine learning methodologies to achieve this goal.  

### 2.1 System Components  

- **Speech Preprocessing Module**:  
  - Utilizes Librosa for audio cleaning, segmentation, and extraction of acoustic features.  

- **Machine Learning Module**:  
  - Analyzes extracted features using traditional ML models (SVM) and deep learning architectures (CNN, LSTM).  

- **Mobile-Based Interface**:  
  - Provides a user-friendly platform for uploading audio, analyzing results, and offering graphical visualizations.  

- **Visualization Tools**:  
  - Offers graphical representations of speech patterns (e.g., pitch fluctuations, stress markers) for analysis.  

### 2.2 System Interaction  

1. **Audio Input**: Users upload audio files or record in real-time.  
2. **Preprocessing**: Audio files are cleaned, and key features are extracted after noise removal.  
3. **Model Analysis**: Extracted features are analyzed to classify results as "truthful" or "deceptive."  
4. **Result Display**: Analysis results are visualized and presented to users.  

### 2.3 Key Technologies and Tools  

- **Programming Language**: Python, Dart  
- **Libraries**: Librosa, TensorFlow, PyTorch  
- **Databases**: PostgreSQL for storing analysis results  
- **Frameworks**: Flutter(Mobile), Flask (backend), TensorFlow Serving (model deployment)  
- **Deployment**: Docker for platform-independent and portable infrastructure  

# 3. System Design  

This section provides a comprehensive description of the system architecture, its components, and how they interact to fulfill the functional requirements outlined in the Software Requirements Specification (SRS).  

## 3.1 Architectural Design  

### 3.1.1 System Architecture Overview  

The system is composed of four main components:  

1. **Mobile App (Frontend)**:  
   - Provides an interface for users to interact with the system.  
   - Allows users to upload audio files, record real-time audio, and view analysis results.  

2. **Server (Backend)**:  
   - Acts as the intermediary between the mobile app and the machine learning model.  
   - Handles user authentication, audio file processing, and data storage.  
   - Invokes the machine learning model for analysis and returns results to the frontend.  

3. **Machine Learning Model**:  
   - Hosted on the server, trained to analyze speech patterns and classify them as truthful or deceptive.  
   - Processes audio features such as pitch, prosody, and emotional markers to generate results.  

4. **Database**:  
   - Stores user data, audio files, and analysis results securely.  

### 3.1.2 Architecture Diagram  

![architecturelast](https://github.com/user-attachments/assets/5d89f0ea-076b-474c-a8e4-5b806e64b833)

---

## 3.2 Class Diagram  

![classdiagram](https://github.com/user-attachments/assets/708d0052-7a81-4c8e-839f-6e2bb6697509)

---

## 3.3 System Modelling  

### 3.3.1 Lie Detection  

#### Activity Diagram 1  
![activitiy_LieDetection](https://github.com/user-attachments/assets/da3f65da-3ed5-4c8f-a89d-726f4c1652e9)

#### Sequence Diagram 1
![sequence_LieDetection](https://github.com/user-attachments/assets/d8329a30-83d4-481c-84b6-4cc7c14608ff)

### 3.3.2 Authentication  

#### Activity Diagram 2
![activity_auth](https://github.com/user-attachments/assets/47fa03cf-9cf5-4e03-bd38-fc147ff722c5)

#### Sequence Diagram 2  
![sequence_auth](https://github.com/user-attachments/assets/451b6626-17e0-453b-b90f-7eaa35b5e167)

---

# 4. Interface Design  

- **Login Screen**

![UI1](https://github.com/user-attachments/assets/1403fbf2-f661-4611-81e0-36a7b0cd01fe)

- **Lie Detection Screen** 
 
![UI2](https://github.com/user-attachments/assets/d9d08ab0-dcec-42a2-95c7-e4a321375633)
