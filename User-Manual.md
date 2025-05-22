# LieWave – User Manual  
Version 1  
CENG 408 – Innovative System Design and Development II  
ÇANKAYA UNIVERSITY – COMPUTER ENGINEERING DEPARTMENT  
________________________________________

## 1. Introduction  
LieWave is a mobile-based deception detection application leveraging Google Firebase Authentication, audio recording, cloud storage, and a Flask API with machine learning models to predict truthfulness from speech patterns. This manual guides users on installing, accessing, and utilizing LieWave’s main features on supported devices.

________________________________________

## 2. System Requirements  

- **Supported Devices:**  
  - Android and iOS smartphones supporting Flutter apps  

- **Supported Audio Format:**  
  - AAC (.aac) audio for recording and upload  

- **Internet Connection:**  
  - Required for uploading audio files, live API analysis, and retrieving predictions  

- **Permissions:**  
  - Microphone access for recording  
  - Internet access for communication with Firebase and Flask API  

________________________________________

## 3. Getting Started  

1. **Install the Application:**  
   Download and install LieWave from the official source or app store.

2. **Launch the App:**  
   Open the LieWave app on your device.

3. **Sign in with Google:**  
   Authenticate using your Google account via Firebase Authentication.

4. **Grant Permissions:**  
   Allow microphone permission when prompted for recording features.

________________________________________

## 4. Main Features  

### 4.1 Record & Analyze Audio  

- Use the microphone to record your speech for deception detection.  
- **Steps:**  
  1. Tap the **Record** button.  
  2. Speak naturally for at least 10 seconds.  
  3. Tap **Stop** to finish recording.  
  4. Tap **Analyze Recording** to upload audio and get prediction.  
- **Results:**  
  - Prediction shows as **Truth** (green) or **Lie** (red).  
  - Confidence percentage is displayed below the prediction.  
- Note: Stable internet is required for upload and API communication.

### 4.2 Playback Audio  

- Play back your recordings with easy controls.  
- Use the **Play/Stop** button to listen to any saved audio.  

### 4.3 View Past Predictions  

- Access your historical recordings and their predictions.  
- Select any past recording to listen and review the associated lie/truth result.

________________________________________

## 5. Troubleshooting  

| Problem                   | Cause                               | Solution                                          |
|---------------------------|-----------------------------------|--------------------------------------------------|
| Microphone access denied  | Permissions not granted            | Go to device settings and enable microphone for LieWave |
| Upload fails              | No internet or server unavailable | Check internet connection and retry              |
| Analysis result unclear   | Poor audio quality                 | Record in quiet environment, speak clearly       |
| Google login issues       | Incorrect account or connectivity | Verify account credentials and network status    |

________________________________________

## 6. About  

LieWave is a graduation project from Çankaya University’s Computer Engineering Department. The app combines Firebase Authentication, cloud storage, and Flask-based ML prediction to provide an intuitive interface for speech deception detection. The backend utilizes machine learning models analyzing acoustic and prosodic speech features to classify truthful versus deceptive statements in real-time and offline modes.

Developed under supervision of Hayri Sever.
