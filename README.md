# YOLOv11-HERIDAL: Human Detection in Disaster-Stricken Areas

This project implements **YOLOv11 for detecting stranded or affected people in disaster-stricken areas** using **aerial imagery from the HERIDAL dataset**. The model was trained using **Google Colab with GPU acceleration** and achieved an **accuracy of approximately 85–90%** in detecting humans from aerial views.

## 📌 Project Overview

During natural disasters such as **earthquakes, floods, landslides, or hurricanes**, locating stranded people quickly is critical for rescue operations.

This project focuses on using **deep learning and aerial imagery** to automatically detect **people in disaster-affected environments**.

By applying **YOLOv11 object detection**, the system can analyze aerial images captured by **drones or satellites** and identify humans who may require rescue.

### Key Objectives

* Detect **people in aerial disaster imagery**
* Assist **search and rescue teams**
* Improve **response time in emergency situations**
* Demonstrate the use of **deep learning in humanitarian applications**

---

## 🗂 Dataset

The project uses the **HERIDAL (High-Resolution Aerial Image Dataset)**.

**Dataset Characteristics:**

* High-resolution aerial images
* Human annotations with bounding boxes
* Images captured from aerial perspectives
* Suitable for **search and rescue detection tasks**

HERIDAL is commonly used for **human detection from aerial imagery** in surveillance and emergency response research.

---

## ⚙️ Technologies Used

* **Python**
* **PyTorch**
* **YOLOv11**
* **OpenCV**
* **NumPy**
* **Google Colab (GPU)**

---

## 🧠 Model

The project uses **YOLOv11 (You Only Look Once)**, a real-time object detection model designed for fast and accurate detection.

Advantages of YOLO for this task:

* Real-time detection
* Strong performance on **small objects**
* Efficient for **drone-based search systems**
* End-to-end object detection pipeline

---

## 🚀 Training Details

| Parameter         | Value        |
| ----------------- | ------------ |
| Model             | YOLOv11      |
| Dataset           | HERIDAL      |
| Training Platform | Google Colab |
| Image Size        | 640 × 640    |
| Epochs            | 50–100       |
| Framework         | PyTorch      |

---

## 📊 Results

The trained model achieved:

* **Detection Accuracy:** ~85–90%
* Reliable detection of **humans in aerial images**
* Effective bounding box localization for small objects

This demonstrates the potential of using **AI-powered aerial detection systems for disaster response**.

![WhatsApp Image 2026-03-04 at 18 37 23](https://github.com/user-attachments/assets/e386d70e-3a9b-4400-9e05-ca1a8667fa2e)
![WhatsApp Image 2026-03-04 at 18 37 24](https://github.com/user-attachments/assets/185b95d5-c780-4a43-a453-406997126467)

---

## 📈 Future Work

* Improve detection in **low-visibility environments**
* Train on **larger disaster datasets**
* Integrate with **drone-based search systems**
* Deploy model for **real-time rescue assistance**

---
