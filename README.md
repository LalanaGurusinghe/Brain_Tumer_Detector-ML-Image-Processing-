# 🧠 Brain Tumor Detection using K-Means Clustering (Computer Vision Project)

## 📌 Project Overview

This project is a **computer vision-based brain tumor detection system** built using Python and OpenCV. It applies **unsupervised machine learning (K-Means clustering)** to segment MRI images and identify potential tumor regions.

The system processes brain MRI scans, separates different intensity regions, and highlights abnormal areas that may indicate tumors.

---

## 🚀 Features

- 📷 Load and process MRI brain images
- 🎯 Convert images into grayscale for analysis
- 🔍 Apply K-Means clustering for image segmentation
- 🧩 Identify tumor-like regions using cluster separation
- 🧱 Extract tumor regions using binary masking
- 📦 Detect contours and highlight tumor boundaries
- 🖼️ Draw bounding boxes around detected tumor areas
- 🏷️ Label detected regions as "TUMOR"
- 📊 Visualize segmentation results using Matplotlib

---

## 🛠️ Technologies Used

- Python 🐍
- OpenCV (cv2)
- NumPy
- Matplotlib
- Scikit-learn (KMeans)
- Joblib (model saving)

---

## ⚙️ Workflow

1. Load MRI image using OpenCV  
2. Convert image to grayscale  
3. Flatten image into feature vector  
4. Apply K-Means clustering  
5. Reshape clustered output back to image format  
6. Create binary mask for tumor cluster  
7. Extract tumor region using bitwise operations  
8. Detect contours of tumor region  
9. Draw bounding box and label tumor  

---

## 🧠 Key Concepts Used

- Image Segmentation
- Unsupervised Learning (K-Means)
- Contour Detection
- Morphological Image Processing
- Binary Masking
- Computer Vision Pipelines

---

## 📷 Output

The system highlights tumor regions in MRI images by:

- Drawing bounding boxes around detected tumor areas
- Labeling them as "TUMOR"
- Extracting segmented tumor regions

---

## 📌 Limitations

- Works based on pixel intensity only
- Not a deep learning-based medical-grade system
- Accuracy depends on image quality and preprocessing
- Sensitive to noise in MRI images

---

## 🚀 Future Improvements

- Replace K-Means with Deep Learning (U-Net)
- Improve preprocessing (CLAHE, denoising)
- Add multi-class tumor classification
- Build web-based deployment (Flask / Spring Boot backend)
- Improve accuracy using CNN-based segmentation

---

## 👨‍💻 Author

Developed by **Lalana Gurusinghe**  
🎓 Undergraduate | University of Moratuwa  
💡 Passionate about AI, Machine Learning & Backend Engineering

---

## ⭐ If you like this project

Give it a star ⭐ and feel free to contribute!
