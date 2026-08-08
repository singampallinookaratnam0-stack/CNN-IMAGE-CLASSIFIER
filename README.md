# 🖼️ CNN CIFAR-10 Image Classifier

> A deep learning image classification project using **Convolutional Neural Networks (CNN)**, **TensorFlow/Keras**, and **Streamlit** to classify images into 10 CIFAR-10 categories.

## 📌 About the Project

This project implements a **Convolutional Neural Network (CNN)** for image classification using the **CIFAR-10 dataset**.

The trained model is integrated with a **Streamlit web application**, allowing users to upload an image and receive the predicted class along with the model's confidence score.

The CNN notebook uses TensorFlow/Keras layers including `Conv2D`, `MaxPooling2D`, `Dropout`, `Flatten`, and `Dense`.

---

## ✨ Key Features

* 🧠 CNN-based image classification
* 📚 CIFAR-10 dataset
* 🖼️ Upload images through a web interface
* 🔄 Automatic image preprocessing
* 🎯 Class prediction
* 📊 Prediction confidence score
* 🌐 Interactive Streamlit application
* ⚡ TensorFlow/Keras model

---

## 🗂️ CIFAR-10 Classes

The model classifies images into:

| #  | Class         |
| -- | ------------- |
| 1  | ✈️ Airplane   |
| 2  | 🚗 Automobile |
| 3  | 🐦 Bird       |
| 4  | 🐱 Cat        |
| 5  | 🦌 Deer       |
| 6  | 🐕 Dog        |
| 7  | 🐸 Frog       |
| 8  | 🐎 Horse      |
| 9  | 🚢 Ship       |
| 10 | 🚚 Truck      |

These are the 10 classes configured in the application.

---

## 📊 Dataset

The project uses the **CIFAR-10 dataset**:

* **50,000** training images
* **10,000** testing images
* Image size: **32 × 32 pixels**
* RGB color images
* **10** classification categories

The notebook loads CIFAR-10 using TensorFlow/Keras.

---

## 🛠️ Tech Stack

| Technology | Purpose               |
| ---------- | --------------------- |
| Python     | Programming           |
| TensorFlow | Deep Learning         |
| Keras      | CNN Model Development |
| NumPy      | Numerical Processing  |
| Pillow     | Image Processing      |
| Streamlit  | Web Application       |
| Matplotlib | Visualization         |
| Pandas     | Data Handling         |

---

## 🧠 CNN Workflow

```text
             CIFAR-10 Dataset
                    ↓
             Data Preprocessing
                    ↓
             CNN Model Training
                    ↓
             Model Evaluation
                    ↓
          Save Trained CNN Model
                    ↓
             Streamlit Application
                    ↓
             Upload an Image
                    ↓
          Resize Image → 32×32
                    ↓
           Normalize Pixel Values
                    ↓
             CNN Prediction
                    ↓
       Predicted Class + Confidence
```

The Streamlit application resizes uploaded images to `32×32`, converts them into a NumPy array, normalizes the pixel values, and sends the processed image to the trained model.

---

## 📁 Project Structure

```text
CNN-CIFAR10-Image-Classifier/
│
├── CNN.IPYNB              # CNN model training notebook
├── App.py                 # Streamlit application
├── cnn5_cifar10.keras     # Trained CNN model
├── requirements.txt       # Required Python packages
└── README.md              # Project documentation
```

The Streamlit application loads the trained `cnn5_cifar10.keras` model.

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/CNN-CIFAR10-Image-Classifier.git
```

### 2. Open the Project

```bash
cd CNN-CIFAR10-Image-Classifier
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run App.py
```

---

## 🖥️ Application

The application provides a simple interface where the user can:

1. Upload an image.
2. View the uploaded image.
3. Send the image to the CNN model.
4. Get the predicted class.
5. View the prediction confidence.

The application supports **JPG, JPEG, and PNG** uploads.

### Example Output

```text
Prediction : Dog

Confidence : 92.35%
```

---

## 🎯 Objective

The objective of this project is to demonstrate the complete workflow of a deep learning image classification system:

**Dataset → CNN Training → Model Saving → Image Preprocessing → Prediction → Web Deployment**

---

## 🚀 Future Improvements

* Improve model accuracy
* Add data augmentation
* Display probabilities for all 10 classes
* Add model performance graphs
* Add confusion matrix
* Improve Streamlit UI
* Deploy the application online
* Add support for additional datasets

---

## 👨‍💻 Author

**Singampalli Nookaratnam**

B.Tech – Computer Science and Engineering

---

## ⭐ Support

If you found this project useful, please consider giving the repository a ⭐ **Star**.

**Built with ❤️ using Python, TensorFlow, Keras, CNN, and Streamlit.**

