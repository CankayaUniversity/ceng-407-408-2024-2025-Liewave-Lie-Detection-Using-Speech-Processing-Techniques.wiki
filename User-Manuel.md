# LieWave – User Manual

**Version 1**  
**CENG 408 – Innovative System Design and Development II**  
**ÇANKAYA UNIVERSITY – COMPUTER ENGINEERING DEPARTMENT**

---

##  1. Introduction

**LieWave** is a mobile-based speech deception detection system that uses advanced machine learning and deep learning algorithms to determine whether a statement is truthful or deceptive based on speech patterns. This manual provides guidance for end-users to install, access, and use the system's core features on supported devices.

---

##  2. System Requirements

- **Supported Devices:**
  - iPhone 15 Pro Max (iOS 17.4)
  - iPad 10th Generation (iPadOS 17.3)

- **Supported Audio Format:**
  - `.wav` files for pre-recorded analysis

- **Internet Connection:**
  - Required for file upload, live analysis, and result retrieval

- **Permissions:**
  - Microphone access
  - File storage access (for audio upload)

---

##  3. Getting Started

### Step-by-step:

1. **Install the Application:**
   - Download and install the LieWave app on your device (via TestFlight or direct link).

2. **Launch the App:**
   - Open the LieWave application from your home screen.

3. **Register/Login:**
   - Create a new account with email/password or
   - Use third-party login (Google or Apple ID).

4. **Permissions:**
   - Allow microphone and file storage access when prompted.

---

##  4. Main Features

### 🔴 4.1 Real-Time Lie Detection

Use your microphone to perform live analysis.

**How to Use:**
1. Tap on the **"Live Detection"** tab.
2. Press the **"Start"** button to begin.
3. Speak clearly and naturally.
4. Wait for the analysis result:
   - 🟢 **Truth**
   - 🔴 **Lie**
   - ⚪ **Uncertain**
5. Press **"Stop"** to end the session.

**Note:** A stable internet connection is required.

---

###  4.2 Upload Recorded Audio

Analyze pre-recorded `.wav` audio files.

**Steps:**
1. Tap on the **"Upload Audio"** tab.
2. Choose a `.wav` file from your device.
3. Tap **"Submit"** to upload.
4. View the detailed report once analysis is complete.

**Report Includes:**
- Acoustic features (e.g., pitch)
- Prosodic patterns (e.g., pauses, emphasis)
- Emotional cues (e.g., stress, fear)

---

###  4.3 View History and Reports

**Steps:**
1. Navigate to the **"History"** tab.
2. Browse a list of previously analyzed sessions.
3. Tap a session to open its detailed results.
4. Optionally export the report as PDF.

---

##  5. Troubleshooting

| Problem | Cause | Solution |
|--------|-------|----------|
| App cannot access microphone | Permission not granted | Go to **Settings > Privacy > Microphone**, and enable it for LieWave |
| Upload fails | No internet or unsupported format | Ensure connection and use `.wav` format |
| Analysis result is "Uncertain" | Low-quality audio | Record in a quiet environment and speak clearly |
| Login fails | Wrong credentials | Reset password or check third-party login status |

---

##  6. Support

For help or feedback:

- **Email:** liewave-support@cunet.edu.tr  
- **GitHub Issues:** [github.com/liewave/issues](https://github.com/liewave/issues)

---

##  7. About

LieWave is a final-year project developed at Çankaya University under the supervision of Hayri Sever. The system combines speech processing libraries like Librosa with machine learning models (SVM, CNN, LSTM) for intelligent deception detection. Results are displayed in a user-friendly interface, providing both real-time and offline analysis options.

---

