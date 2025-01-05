
# Software Requirements Specification (SRS)  
## LieWave: Lie Detection Using Speech Processing Techniques  

---

## 1. Introduction  

### 1.1 Purpose of this Document  
This Software Requirements Specification (SRS) document serves as a comprehensive guide for the development of a lie detection system using speech processing techniques. It outlines the functional and technical requirements, providing a framework to guide the development team in creating an efficient and accurate system. The document ensures that all stakeholders have a clear understanding of project objectives, constraints, and deliverables.  

### 1.2 Scope of the Project  
The project focuses on developing a system capable of detecting deception by analyzing speech patterns. Using machine learning algorithms (e.g., Support Vector Machines, Decision Trees) and deep learning techniques (e.g., CNN, LSTM), the system extracts and processes features like pitch, intonation, and emotional cues.  

Key features include:  
- Robust pipeline for speech preprocessing, feature extraction, and model training.  
- Real-time analysis with pre-trained models for high accuracy.  
- Applications in security, law enforcement, and psychological research.  
- Developed in Python with tools like Librosa, TensorFlow, and PyTorch.  

The deliverables include a web-based user interface, datasets for training and testing, and model evaluation reports to ensure transparency and reliability.  

---

## 2. General Description  

The project develops a speech-based lie detection system leveraging advanced AI models. The system analyzes acoustic (e.g., pitch, speech rate), prosodic (e.g., rhythm, intonation), and emotional (e.g., stress, anxiety) features in speech to detect deception.  

Key features:  
- Preprocessing of speech data to extract features.  
- Training and evaluation of machine learning models, including SVM, CNN, and LSTM.  
- A web-based interface for real-time input and output interaction.  
- Visualization tools for speech data insights.  

### 2.1 Glossary  

| **Term**                | **Definition**                                                                                                                                             |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AI (Artificial Intelligence) | A branch of computer science focused on creating systems capable of performing tasks requiring human intelligence.                                     |
| ML (Machine Learning)        | A subset of AI where algorithms learn patterns from data to make predictions or decisions.                                                             |
| DL (Deep Learning)           | A subset of ML that uses neural networks with many layers to analyze complex patterns in data.                                                         |
| Speech Processing           | Techniques used to analyze and process speech signals for various applications.                                                                        |
| Acoustic Features           | Characteristics of sound, such as pitch, intensity, and formant frequency, used in speech analysis.                                                   |
| Prosodic Features           | Speech attributes related to rhythm, intonation, and stress, providing insights into cognitive and emotional states.                                   |
| Emotion Recognition         | The process of identifying emotions in speech or other forms of data through analysis and modeling.                                                   |
| LSTM (Long Short-Term Memory)| A type of recurrent neural network (RNN) effective in processing sequential data, such as speech signals.                                             |
| SVM (Support Vector Machine)| A machine learning algorithm used for classification and regression tasks by finding an optimal decision boundary.                                     |
| Librosa                    | A Python library for analyzing and extracting features from audio signals.                                                                              |
| TensorFlow/PyTorch         | Popular frameworks for implementing and training machine learning and deep learning models.                                                             |
| Dataset                    | A collection of data samples used for training and testing machine learning models.                                                                     |
| User                       | An individual interacting with the lie detection system, typically providing audio input for analysis.                                                  |

---

### 2.2 User Characteristics  

- **Technical Proficiency:** Users need basic computing skills to upload audio files.  
- **Professional Background:** Primary users include professionals in law enforcement, psychological research, and security.  
- **Training Requirements:** Minimal training required; includes a help guide and tooltips.  
- **Problem-Solving Skills:** Users should interpret the system's outputs for their specific contexts.  
- **Adaptability:** Users must integrate this tool into existing workflows.  

---

### 2.3 Overview of Functional Requirements  

- **Speech Analysis:** Analyze audio input files to extract acoustic, prosodic, and emotional features.  
- **Lie Detection:** Classify speech as deceptive or truthful using machine learning models.  
- **Real-Time Processing:** Provide real-time or near-real-time analysis.  
- **User Interface:** User-friendly web interface for audio input and result visualization.  
- **Visualization Tools:** Graphical representations of speech patterns to highlight deception-related features.  
- **Model Customization:** Update or retrain models with new datasets.  
- **Data Security:** Ensure secure handling of user data.  

---

### 2.4 General Constraints and Assumptions  

#### Constraints  
1. **Hardware Requirements:** Performance depends on server computational capabilities.  
2. **Dataset Availability:** Model accuracy depends on dataset quality.  
3. **Real-Time Limitations:** Limited by audio file size and server resources.  
4. **Internet Dependency:** Requires stable internet for system access.  

#### Assumptions  
1. **User Proficiency:** Users possess basic computer skills.  
2. **Speech Quality:** Audio input must be clear with minimal background noise.  
3. **Ethical Use:** Assumes ethical and legal use of the system.  
4. **Model Accuracy:** Accuracy depends on training data and model optimization.  

---

## 3. Specific Requirements  

### 3.1 Interface Requirements  

#### 3.1.1 User Interface  
- **Real-Time Data Visualization:** Display analysis results with key detected features.  
- **Interactive Dashboard:** Show metrics like deception probability and emotional states.  
- **Audio Upload Interface:** Simple interface for uploading audio files.  

#### 3.1.2 Hardware Interface  
- **Computing Power:** Requires high-performance CPUs and GPUs.  
- **Audio Input Devices:** Support standard microphones for real-time capture.  
- **Peripheral Support:** Compatible with basic input/output devices.  

#### 3.1.3 Software Interface  
- **Python Environment:** Compatibility with Python and necessary libraries.  
- **Model Integration:** Seamless integration of machine learning models.  
- **Database Support:** Use of PostgreSQL for storing results and logs.  
- **Operating System Support:** Compatible with Ubuntu and Windows.  

#### 3.1.4 Communication Interfaces  
- **Data Exchange Protocols:** Secure and efficient data exchange.  
- **API Integration:** Connect with external services for data sharing.  
- **Real-Time Communication Support:** Minimize latency during real-time processing.  

---

### 3.3 Non-Functional Requirements  

1. **Performance:** Process speech data and generate results within 1000ms.  
2. **Reliability:** Ensure 99% uptime, supporting up to 100 simultaneous users.  
3. **Usability:** Achieve a System Usability Scale (SUS) score of 80 or higher.  
4. **Scalability:** Handle 50% increase in data load with minimal performance impact.  
5. **Maintainability:** Modular architecture with unit test coverage of 90% or more.  
6. **Security:** AES-256 encryption for storage, TLS 1.3 for transmission.  
7. **Compatibility:** Compatible with 90% of common hardware and software configurations.  
8. **Portability:** Export trained models in standard formats like ONNX.  
9. **Compliance:** Adhere to GDPR, CCPA, and ISO/IEC 22989 standards.  
10. **Accessibility:** Conform to WCAG 2.1 Level AA guidelines.  

---

## 4. Analysis-UML  

### 4.1 Use Cases  

#### 4.1.1 Use Case Diagram  
![Use Case 1](https://github.com/user-attachments/assets/804f2115-6851-45c3-b943-9ed948cacd32)
![Use Case 2](https://github.com/user-attachments/assets/74ed0be1-5b66-4a4b-b49e-5dad3eb81e13)
![Use Case 3](https://github.com/user-attachments/assets/90bf634e-e912-4c1a-b97d-9cd4b52bdfc2)
![Use Case 4](https://github.com/user-attachments/assets/f9c03ed3-2b67-4d86-a1a2-9b35818d6061)

#### 4.1.2 Describe Use Cases  

| **Use Case Number** | **Use Case Name**                | **Actor** | **Description**                                                                                   |  
|----------------------|----------------------------------|-----------|---------------------------------------------------------------------------------------------------|  
| Use Case 1           | User Registration and Authentication | User      | Users create an account or log in to access the app.                                              |  
| Use Case 2           | Real-Time Lie Detection         | User      | Users record or stream audio for lie detection.                                                  |  
| Use Case 3           | Analysis of Recorded Conversations | User      | Users upload pre-recorded files for analysis.                                                    |  
| Use Case 4           | View History and Reports        | User      | Users review past lie detection reports.                                                         |  

---

### 4.2 Functional Modeling (DFD)  

#### Level-0 Diagram  
![level 0 dfd](https://github.com/user-attachments/assets/2e784b9c-db8a-4733-bbaa-1533738ce4ef)
![level 1 dfd](https://github.com/user-attachments/assets/63cce285-7e9c-43b1-8d0f-89d9bd511248)

#### Level-1 Diagram  

---

## 5. Conclusion  
The "Lie Detection Using Speech Processing Techniques" project aims to provide a fast, accurate, and non-invasive method for detecting deception. Utilizing advanced AI and speech processing technologies, it offers applications in fields like law enforcement, security, and psychological research.  

---

## 6. References and Resources  

- **Librosa Documentation:** [https://librosa.org/](https://librosa.org/)  
- **TensorFlow Documentation:** [https://www.tensorflow.org/](https://www.tensorflow.org/)  
- **PyTorch Documentation:** [https://pytorch.org/](https://pytorch.org/)  
- **Columbia SRI-Colorado Corpus**  
- **Deceptive Speech Corpus**  
