# Machine-Learning-Project-OCR-Handwritten-Digits-OpenCV
OCR of Handwritten Digits using OpenCV and KNN. This project recognizes handwritten digits from 0 to 9 using image processing and the K-Nearest Neighbors algorithm, achieving 91.64% accuracy.


# OCR of Handwritten Digits | OpenCV

## 📌 Project Overview

**Optical Character Recognition (OCR)** is a computer vision technique used to recognize and classify characters from images.

In this project, **OpenCV** and the **K-Nearest Neighbors (KNN)** algorithm are used to recognize handwritten digits from **0 to 9**.

The handwritten digit dataset contains **5,000 samples**, and the trained KNN model achieves an accuracy of **91.64%** on the test dataset.

---

## 📊 Dataset

The dataset contains **5,000 handwritten digit images**.

Each digit is represented as a **20 × 20 pixel** grayscale image.

| Dataset            | Samples |
| ------------------ | ------: |
| Total Images       |   5,000 |
| Training Images    |   2,500 |
| Testing Images     |   2,500 |
| Images per Digit   |     500 |
| Training per Digit |     250 |
| Testing per Digit  |     250 |
| Image Size         | 20 × 20 |

The dataset contains **500 images for each digit from 0 to 9**.

---

## 🛠️ Technologies Used

* **Python**
* **OpenCV**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **Google Colab**

---

## 🤖 Machine Learning Algorithm

### K-Nearest Neighbors (KNN)

**K-Nearest Neighbors (KNN)** is a supervised machine learning algorithm commonly used for classification tasks.

In this project, KNN is used to classify handwritten digits based on their pixel values.

For every test image, KNN finds the nearest training samples and predicts the digit based on the classes of those neighboring samples.

The model uses:

```text
K = 3
```

This means that the **3 nearest neighbors** are considered when making each prediction.

---

## 🔄 Project Workflow

```text
Handwritten Digit Image
        ↓
Image Loading
        ↓
Grayscale Conversion
        ↓
Image Segmentation
        ↓
20 × 20 Pixel Images
        ↓
Feature Extraction
        ↓
Train / Test Split
        ↓
KNN Model Training
        ↓
Digit Prediction
        ↓
Model Evaluation
        ↓
91.64% Accuracy
```

---

## ⚙️ Data Preprocessing

The input image contains all handwritten digit samples arranged in a grid.

The following preprocessing steps are performed:

1. Load the image using OpenCV.
2. Convert the image to grayscale.
3. Divide the image into individual **20 × 20 pixel** digit images.
4. Convert the images into NumPy arrays.
5. Reshape each 20 × 20 image into a **400-pixel feature vector**.
6. Divide the dataset into training and testing sets.

---

## 🧠 Model Training

The KNN classifier is trained using:

* **2,500 training images**
* **400 features per image**
* Digit labels ranging from **0 to 9**
* **K = 3**

The model learns from the pixel-level features of the handwritten digits and uses them to classify unseen test images.

---

## 📈 Model Evaluation

After training, the model is evaluated using **2,500 test images**.

### Accuracy

**91.64%**

The model correctly classified approximately **92 out of every 100 handwritten digit images** from the test dataset.

---

## 📁 Project Structure

```text
Machine-Learning-Project-OCR-Handwritten-Digits-OpenCV/
│
├── OCR-Handwritten-Digits-OpenCV.ipynb
├── digits1.png
└── README.md
```

### Files Description

**`OCR-Handwritten-Digits-OpenCV.ipynb`**
Contains the complete implementation, preprocessing, KNN training, prediction, and evaluation.

**`digits1.png`**
Contains the handwritten digit dataset used for training and testing.

**`README.md`**
Project documentation and explanation.

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Open the Notebook

Open:

```text
OCR-Handwritten-Digits-OpenCV.ipynb
```

using **Google Colab** or **Jupyter Notebook**.

### 3. Install Required Libraries

```bash
pip install numpy opencv-python scikit-learn matplotlib
```

### 4. Add the Dataset

Make sure `digits1.png` is available in the notebook's working directory.

### 5. Run the Notebook

Run all cells sequentially to preprocess the data, train the KNN model, make predictions, and calculate accuracy.

---

## 🎯 Results

| Metric           |     Result |
| ---------------- | ---------: |
| Training Samples |      2,500 |
| Testing Samples  |      2,500 |
| K Value          |          3 |
| Accuracy         | **91.64%** |

---

## 📌 Conclusion

This project demonstrates the application of **computer vision and machine learning** for handwritten digit recognition.

OpenCV is used to preprocess and segment the handwritten digit images, while the **K-Nearest Neighbors (KNN)** algorithm is used for classification.

The model achieved an accuracy of **91.64%**, demonstrating that KNN can effectively recognize handwritten digits using their pixel-level features.

---

If you found this project useful, consider giving the repository a ⭐.
