# LieWave – Test Result Report
**Version 1**  
**CENG 408 – Innovative System Design and Development II**  
**ÇANKAYA UNIVERSITY – COMPUTER ENGINEERING DEPARTMENT**  

---

## 1. GENERAL INFORMATION

- **Project Name:** LieWave  
- **Test Date(s):** May 18–20, 2025  
- **Tested By:** Melih Taşkın, Eray Yıkar, Çağrı Başaran, Onur Güven, Berkay Üğe  
- **Devices Used:**  
  - iPhone 15 Pro Max (iOS 17.4)  
  - iPad 10th Generation (iPadOS 17.3)  

---

## 2. TEST SUMMARY

| Test Case ID | Description | Expected Result | Actual Result | Status | Notes |
|--------------|-------------|------------------|----------------|--------|-------|
| LG.AD.01 | Admin Login with valid credentials | Dashboard appears | Success | ✅ Pass |  |
| LG.AD.02 | Admin Login with blank password | Error shown | Success | ✅ Pass | Validation works |
| UR.UP.01 | Upload valid .wav file | File accepted, processed | Success | ✅ Pass | |
| UR.UP.02 | Upload invalid file (.mp4) | Error shown | Success | ✅ Pass | |
| UR.UP.03 | Display of result | Correct result shown | Success | ✅ Pass | |
| RT.LD.01 | Start real-time analysis | Analysis starts | Success | ✅ Pass | |
| RT.LD.02 | Interrupt during session | Stops gracefully | Success | ✅ Pass | |
| RT.LD.03 | Real-time result shown | Result shown | Success | ✅ Pass | |
| AU.AD.01 | Register new admin | Success message | Success | ✅ Pass | |
| AU.AD.02 | Register with existing email | Error shown | Success | ✅ Pass | |
| LA.CD.01 | Audio classification (truth) | Result: "Truth" | Success | ✅ Pass | |
| LA.CD.02 | Audio classification (lie) | Result: "Lie" | Success | ✅ Pass | |
| LA.CD.03 | Audio with noise | Result: "Uncertain" | Success | ✅ Pass | Acceptable detection |
| UR.UP.04 | Audio upload fails (no internet) | Error shown | Success | ✅ Pass | Tested offline |
| RT.LD.04 | Live analysis fails (no mic access) | Permission error | Success | ✅ Pass | Proper message shown |

---

## 3. BUGS & ISSUES

### ✅ Critical Bug Resolved

- **Issue:** Audio not uploaded due to Firebase error  
- **Status:** Solved by integrating **Cloudinary** for audio storage and referencing via secure URL  
- **Fix Detail:** Audio files are now uploaded to Cloudinary, and their URLs are saved in Firebase Realtime DB

---

## 4. CONCLUSION

- All **High and Medium** priority test cases were executed.  
- All **test cases passed successfully** (14/14).  
- **Real-time testing** on both iPhone and iPad yielded consistent results.  
- The only major issue (audio upload) was resolved by changing the storage method.  
- The LieWave system is stable, functional, and ready for deployment or further optimization.

---

## 5. ATTACHMENTS

- Screenshots of test executions  
- Sample audio files used in tests  
- Firebase + Cloudinary integration logs  
