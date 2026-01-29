# 🌾 Rice Leaf Disease Detection using CNN

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview
This Capstone Project focuses on building a **Deep Learning model (CNN)** to automatically classify diseases in rice plants. Early detection of diseases is crucial for preventing crop loss and ensuring food security. 

The model is trained to identify three major rice leaf diseases:
1.  **Bacterial Leaf Blight**
2.  **Brown Spot**
3.  **Leaf Smut**

The primary challenge of this project was the **extreme scarcity of data** (only 120 images total), which led to severe overfitting. The project demonstrates how **Data Augmentation** techniques can be used to build a robust model even with a small dataset.

---

## 📂 Dataset Details
* **Total Images:** 119-120 (Balanced Dataset)
* **Classes:** 3 (Bacterial leaf blight, Brown spot, Leaf smut)
* **Images per Class:** ~40 images

---

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** TensorFlow, Keras, NumPy, Pandas, Matplotlib, Seaborn, OpenCV, Scikit-learn.
* **Environment:** Google Colab / Jupyter Notebook.

---

## ⚙️ Methodology & Workflow

### 1. Data Extraction & Cleaning
* **Challenge:** The raw dataset was provided as a "Nested Zip" (zip inside a zip) with inconsistent naming conventions.
* **Solution:** A custom Python script was written to recursively extract, sort, and rename images (e.g., `Bacterial_001.jpg`) to ensure a clean directory structure.

### 2. Exploratory Data Analysis (Task 1)
* Analyzed the distribution of classes using Bar Charts to ensure the dataset was balanced.
* Visualized sample images from each category.

### 3. Model Development (Task 2 & 3)
We trained two separate versions of the model to demonstrate the impact of Data Augmentation.

* **Model 1 (Baseline):** A simple CNN trained on raw images.
    * *Result:* The model suffered from massive **Overfitting** (Memorized the training data).
* **Model 2 (Final):** A CNN trained with **Data Augmentation** (Zoom, Rotation, Flip, Width Shift).
    * *Result:* The model generalized better on unseen data.

---

## 📊 Results & Comparison

| Feature | Model 1 (No Augmentation) | Model 2 (With Augmentation) |
| :--- | :--- | :--- |
| **Training Accuracy** | ~97% (Overfit) | ~79% (Realistic) |
| **Validation Accuracy** | ~56% | ~60% |
| **Conclusion** | Failed to generalize. | **Better Generalization.** Reduced the overfitting gap significantly. |

> **Key Takeaway:** Data Augmentation proved to be a critical technique for handling small agricultural datasets, reducing the performance gap between training and validation.

---


## 🚩 Challenges Faced
1.  **Nested Zip Files:** Handling complex folder structures programmatically.
2.  **Data Scarcity:** With only 40 images per class, the model initially failed to learn generic features.
3.  **Overfitting:** The baseline model showed a 41% gap between training and validation accuracy. This was mitigated using **Dropout Layers** and **Data Augmentation**.

---

## 🔮 Future Scope
* **Collect More Data:** Increasing the dataset to 1000+ images per class.
* **Transfer Learning:** Implement MobileNetV2 or ResNet50 for higher accuracy.
* **Mobile App:** Deploy the `.h5` model on an Android app for farmers to use in fields.

---
