# LieWave – Test Plan, Test Design Specifications and Test Cases
**Version 1**  
**CENG 408 – Innovative System Design and Development II**  
**ÇANKAYA UNIVERSITY – COMPUTER ENGINEERING DEPARTMENT**

---

## 1. INTRODUCTION

### 1.1 Version Control

| Version No | Description of Changes | Date |
|------------|------------------------|------|
| 1.0        | First Version          | May 21, 2025 |

---

### 1.2 Overview
This document outlines the test strategy for the LieWave project, a deception detection system using speech processing and machine learning. It includes test cases for login and lie detection features, including functional coverage, priorities, and expected behaviors.

---

### 1.3 Scope
This document will include:
- Functional test scenarios for login, audio upload, and lie detection processing.
- Test case priorities and criteria for pass/fail decisions.
- Detailed steps for verifying real-time and recorded deception analysis.

---

### 1.4 Terminology

| Acronym | Definition             |
|---------|------------------------|
| LG      | Login                  |
| AU      | Add User               |
| LA      | Lie Analysis           |
| UR      | Upload Recording       |
| RT      | Real-Time Detection    |

---

## 2. FEATURES TO BE TESTED

### 2.1 Login (LG)
Allows registered users to log in using email/password or third-party providers like Google or Apple. The system authenticates credentials and grants access to features.

### 2.2 Add User (AU)
Allows users to register via a signup form or social login. Validates credentials and stores user data securely.

### 2.3 Upload Recording (UR)
Users can upload audio files for offline analysis. The system processes files and returns deception likelihood and analysis results.

### 2.4 Real-Time Detection (RT)
Users can initiate live speech analysis through the app. The system processes audio in real-time and returns immediate results.

---

## 3. FEATURES NOT TO BE TESTED

- Internal model training processes (already pre-trained)  
- Dataset annotation quality (assumed as external data)  
- External API authentication (e.g., Google/Firebase) – assumed to be tested by provider  

---

## 4. ITEM PASS/FAIL CRITERIA

A test case passes if all expected outcomes match actual results with no critical errors or crashes.  
It fails if:
- Output deviates from expected result  
- System crashes or freezes  
- UI becomes unresponsive or unusable  

### 4.1 Exit Criteria
- 100% of High and Medium priority test cases executed  
- 95%+ of test cases passed  
- All critical bugs resolved  

---

## 5. REFERENCES

- LieWaveProjectReport.docx  
- Software Requirements Specification, Version 1  
- Software Design Document, Version 1  

---

## 6. TEST DESIGN SPECIFICATIONS

### 6.1 Login (LG)

#### 6.1.1 Subfeatures to be tested
- **Admin Login (LG.AD):** Admin users should be able to log in successfully.  
- **Guest Login (LG.GT):** Guest users can log in via Google or Apple ID.  

#### 6.1.2 Test Cases

| TC ID     | Requirements | Priority | Scenario Description                       |
|-----------|--------------|----------|--------------------------------------------|
| LG.AD.01  | 3.1          | High     | Valid admin login using email/password     |
| LG.AD.02  | 3.1          | High     | Admin login with blank password            |
| LG.GT.01  | 3.1          | Medium   | Google login with valid account            |
| LG.GT.02  | 3.1          | Medium   | Google login with expired token            |

---

### 6.2 Add User (AU)

#### 6.2.1 Subfeatures to be tested
- **Admin Sign-Up (AU.AD):** Admin user creation with secure storage.  
- **Guest Sign-Up (AU.GT):** Guest sign-up with third-party providers.  

#### 6.2.2 Test Cases

| TC ID     | Requirements | Priority | Scenario Description                        |
|-----------|--------------|----------|---------------------------------------------|
| AU.AD.01  | 3.2          | High     | Register new admin user via email/password  |
| AU.AD.02  | 3.3          | High     | Attempt to register with an existing email  |
| AU.GT.01  | 3.3          | Medium   | Sign up using Google account                |

---

### 6.3 Upload Recording (UR)

#### 6.3.1 Subfeatures to be tested
- File validation  
- Model processing  
- Result display  

| TC ID     | Requirements | Priority | Scenario Description                      |
|-----------|--------------|----------|-------------------------------------------|
| UR.UP.01  | 3.2          | High     | Upload supported audio file (.wav)        |
| UR.UP.02  | 3.2          | Medium   | Upload unsupported file format            |
| UR.UP.03  | 3.2          | High     | Display analysis result after processing  |

---

### 6.4 Real-Time Detection (RT)

#### 6.4.1 Subfeatures to be tested
- Audio recording  
- Live model execution  
- Result presentation  

| TC ID     | Requirements | Priority | Scenario Description                      |
|-----------|--------------|----------|-------------------------------------------|
| RT.LD.01  | 3.3          | High     | Start real-time analysis session          |
| RT.LD.02  | 3.3          | High     | Interrupt session mid-way                 |
| RT.LD.03  | 3.3          | High     | Analyze and display real-time result      |

---

## 7. DETAILED TEST CASES

### 7.1 LG.AD.01 – Valid Admin Login

- **Purpose:** Ensure login is successful for registered admin user  
- **Requirements:** 3.1  
- **Priority:** High  
- **Estimated Time:** 5 minutes  
- **Dependency:** Add User must succeed  
- **Setup:** Admin user already created  

**Procedure:**
- [A01] Open login screen  
- [A02] Enter valid admin email and password  
- [A03] Click Login  
- [V01] Dashboard appears with admin controls  

**Cleanup:** Logout  

---

### 7.2 UR.UP.01 – Upload Valid Audio File

- **Purpose:** Verify that a valid audio file is accepted  
- **Requirements:** 3.2  
- **Priority:** High  
- **Setup:** User is logged in  

**Procedure:**
- [A01] Navigate to upload page  
- [A02] Select a `.wav` file  
- [A03] Submit file for analysis  
- [V01] System begins processing and shows progress  

**Expected Result:** Analysis result is displayed correctly  
**Cleanup:** Return to home  
