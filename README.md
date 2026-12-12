
# IRL60203 – Automated Student Attendance System

**Course:** IRL60203 Advanced Computer Science  
**Assessment:** Test – Module 6  
**Project Title:** Automated Student Attendance System via CCTV Streaming

## Student Information

| Field | Details |
|---|---|
| **Student Name** | Nur Zulaikha binti Lokman |
| **Student ID** | 5232610010 |
| **Institution** | Universiti Kuala Lumpur (UniKL MIIT) |

---

## Project Overview

This project focuses on developing an Automated Student Attendance System using facial recognition technology. The system aims to identify students through facial images captured from a CCTV video stream and automate the attendance recording process.

---

## Technical Stack & Validation Summary

- **Dataset:** Labeled Faces in the Wild (LFW) filtered subset ($\ge 30$ images per subject)
- **Pipeline:** MTCNN Face Alignment $\rightarrow$ FaceNet (`InceptionResnetV1`) 512-D Embeddings $\rightarrow$ Calibrated RBF SVM Classifier
- **Hold-Out Performance:** 99.79% Test Accuracy | 0.00% FAR | 5.34% FRR (at confidence threshold $\tau = 0.65$)
- **Deliverable:** `IRL60203_Face_Attendance_LFW.ipynb`
