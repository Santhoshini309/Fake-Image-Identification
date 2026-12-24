# 🖼️ Fake Image Identification Using Machine Learning

## 📌 Project Overview

Fake Image Identification is a Python-based application designed to identify whether an input image is **Fake or Real** using image processing and machine learning techniques.

The project combines Local Binary Patterns (LBP), Convolutional Neural Networks (CNN), and Extreme Learning Machine (ELM) to analyze image features and classify images.

## 🛠️ Technologies Used

- Python
- Convolutional Neural Network (CNN)
- Local Binary Patterns (LBP)
- Extreme Learning Machine (ELM)
- TensorFlow / Keras
- OpenCV
- Tkinter
- NumPy
- Scikit-learn

## ✨ Key Features

- Graphical user interface using Tkinter.
- Image selection from the local system.
- Image preprocessing using LBP.
- CNN-based image classification.
- ELM-based classification experiment.
- Prediction of images as Fake or Real.

## 📂 Project Structure

```text
Fake-Image-Identification/
│
├── FakeImageDetect.py
├── LBP.py
├── test.py
├── model.json
├── model_weights.h5
├── run.bat
├── test.jpg
├── test1.jpg
│
├── data/
│   ├── Fake/
│   └── Real/
│
├── LBP/
│   ├── train/
│   │   ├── Fake/
│   │   └── Real/
│   └── validation/
│       ├── Fake/
│       └── Real/
│
├── testimages/
│
├── 13 FINAL.pdf
├── Batch 13 Fake Image Identification.pptx
│
└── README.md
```

## ⚙️ How It Works

1. The user selects an image through the graphical interface.
2. The application processes the selected image.
3. LBP is used for texture feature extraction and preprocessing.
4. The CNN model analyzes the processed image.
5. The trained model predicts whether the image is Fake or Real.
6. The classification result is displayed to the user.

## 📥 Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/Santhoshini309/Fake-Image-Identification.git
```

**Step 2: Navigate to the project directory**

```bash
cd Fake-Image-Identification
```

**Step 3: Install dependencies**

```bash
pip install numpy opencv-python pillow matplotlib scikit-learn imutils tensorflow keras
```

**Note:** The project uses older Keras/TensorFlow model files and APIs. Compatible library versions may be required. The dependency installation command is a starting point and has not been verified against a fresh environment.

## 📊 Dataset Requirements

The project requires two image categories:

- Fake Images
- Real Images

Place the corresponding images inside:

```text
data/Fake/
data/Real/
```

The LBP preprocessing script generates processed images in the training and validation directories.

Ensure the required dataset folders and test images are available before running the application.

## ▶️ How to Run

Run the main application:

```bash
python FakeImageDetect.py
```

Alternatively, execute the `run.bat` file on Windows if its paths and environment are configured correctly.

## 📁 Project Components

| File | Description |
|---|---|
| `FakeImageDetect.py` | Main Tkinter application |
| `LBP.py` | Image preprocessing using LBP |
| `test.py` | ELM classification experiment |
| `model.json` | CNN model architecture |
| `model_weights.h5` | CNN model weights |
| `run.bat` | Windows execution script |

## 🎯 Learning Outcomes

- Understanding image processing techniques.
- Learning Local Binary Patterns.
- Understanding CNN-based image classification.
- Exploring Extreme Learning Machines.
- Developing Python desktop applications using Tkinter.

## 📄 Project Documentation

- [Project Report](13%20FINAL.pdf)
- [Project Presentation](Batch%2013%20%20Fake%20Image%20Identification.pptx)

## 👩‍💻 Author

**Santhoshini Poladi**

- GitHub: [Santhoshini309](https://github.com/Santhoshini309)
- LinkedIn: [Santhoshini Poladi](https://www.linkedin.com/in/santhoshini-poladi/)
