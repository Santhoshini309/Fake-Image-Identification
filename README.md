<h1 align="center">Fake Image Identification Using Machine Learning</h1>

<h3 align="center">An Image Classification System for Identifying Fake and Real Images</h3>

<p align="center">
  A Python-based application that uses image processing, Machine Learning, and Deep Learning techniques to classify images as Fake or Real.
</p>

---

## Project Overview

Fake Image Identification is a Python-based application designed to identify whether an input image is Fake or Real using image processing and machine learning techniques.

The project combines Local Binary Patterns (LBP), Convolutional Neural Networks (CNN), and Extreme Learning Machine (ELM) to analyze image characteristics and perform classification.

A Tkinter-based graphical user interface allows users to select images from their local system and view the classification results.

## Project Highlights

- Image classification using machine learning and deep learning techniques.
- Texture feature extraction using Local Binary Patterns.
- CNN-based image classification.
- ELM-based classification experiment.
- Interactive desktop application developed using Tkinter.
- Image selection and prediction through a graphical interface.

## Project Objectives

- Identify fake and real images using machine learning techniques.
- Apply image preprocessing and feature extraction.
- Explore Local Binary Patterns for texture analysis.
- Implement CNN-based image classification.
- Explore Extreme Learning Machine for classification.
- Develop a user-friendly desktop application using Tkinter.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | CNN |
| Machine Learning | Extreme Learning Machine (ELM) |
| Image Processing | OpenCV |
| Feature Extraction | Local Binary Patterns (LBP) |
| Deep Learning Framework | TensorFlow, Keras |
| Libraries | NumPy, Scikit-learn, Pillow, Matplotlib |
| GUI | Tkinter |

## Key Features

- **Graphical User Interface:** Desktop application developed using Tkinter.
- **Image Selection:** Select images directly from the local system.
- **Image Preprocessing:** Process images using Local Binary Patterns.
- **Texture Feature Extraction:** Analyze image texture characteristics using LBP.
- **CNN Classification:** Use a trained CNN model for image classification.
- **ELM Experiment:** Explore Extreme Learning Machine for classification.
- **Prediction Results:** Display whether an image is classified as Fake or Real.

## Machine Learning Techniques

### 1. Local Binary Patterns (LBP)

LBP is an image processing technique used to extract texture features from images.

It analyzes local pixel patterns and generates useful texture information that can be used during image preprocessing and classification.

### 2. Convolutional Neural Network (CNN)

CNN is a Deep Learning architecture used for image classification.

It learns important image patterns and features through convolutional and other neural network layers to distinguish between different image categories.

### 3. Extreme Learning Machine (ELM)

ELM is a machine learning approach based on a single-hidden-layer feedforward neural network.

The project includes an ELM classification experiment to explore an alternative approach to image classification.

## How the System Works

The application follows this workflow:

1. The user launches the Tkinter-based application.
2. The user selects an image from the local system.
3. The application processes the selected image.
4. LBP is used for texture feature extraction and preprocessing.
5. The CNN model analyzes the processed image.
6. The trained model predicts whether the image belongs to the Fake or Real category.
7. The classification result is displayed through the graphical interface.

## Project Structure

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
│   │
│   └── validation/
│       ├── Fake/
│       └── Real/
│
├── testimages/
│
├── screenshots/
│
├── 13 FINAL.pdf
├── Batch 13 Fake Image Identification.pptx
│
└── README.md
```

## Installation and Setup

Follow these steps to set up the project on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Santhoshini309/Fake-Image-Identification.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Fake-Image-Identification
```

### Step 3: Install Dependencies

```bash
pip install numpy opencv-python pillow matplotlib scikit-learn imutils tensorflow keras
```

**Note:** This project uses older Keras/TensorFlow model files and APIs. Compatible library versions may be required. The installation command is a starting point and has not been verified against a fresh environment.

## Dataset Requirements

The project requires two image categories:

| Category | Description |
|---|---|
| Fake | Images belonging to the fake image category |
| Real | Images belonging to the real image category |

Organize the dataset using the following directory structure:

```text
data/
│
├── Fake/
│   └── Fake image samples
│
└── Real/
    └── Real image samples
```

The LBP preprocessing script generates processed images in the training and validation directories.

**Note:** Ensure the required dataset folders and test images are available before running the application.

## How to Run the Project

### Step 1: Open the Project

Open the project directory in your preferred Python IDE or terminal.

### Step 2: Run the Main Application

Execute the following command:

```bash
python FakeImageDetect.py
```

### Step 3: Select an Image

Use the graphical interface to select an image from your local system.

### Step 4: View the Prediction

The application processes the selected image and displays the classification result as Fake or Real.

**Alternative:** Windows users can execute the `run.bat` file if its paths and environment are configured correctly.

## Application Screenshots

The following screenshots demonstrate the dataset, application interface, model generation, image selection, and classification results.

### 1. Dataset Images

![Dataset Images](screenshots/dataset-images.jpg)

### 2. Main Application Interface

![Main Application Interface](screenshots/main-application-interface.jpg)

### 3. CNN Model Generated

![CNN Model Generated](screenshots/cnn-model-generated.jpg)

### 4. Real and Fake Images

![Real and Fake Images](screenshots/real-and-fake-images.jpg)

### 5. Selecting Test Images

![Selecting Test Images](screenshots/selecting-test-images.jpg)

### 6. Uploading Test Image

![Uploading Test Image](screenshots/uploading-test-image.jpg)

### 7. Uploaded Test Image

![Uploaded Test Image](screenshots/uploaded-test-image.jpg)

### 8. Fake Image Classification Result

![Fake Image Classification Result](screenshots/fake-image-classification-result.jpg)

## Project Components

| File | Description |
|---|---|
| `FakeImageDetect.py` | Main Tkinter application |
| `LBP.py` | Image preprocessing using LBP |
| `test.py` | ELM classification experiment |
| `model.json` | CNN model architecture |
| `model_weights.h5` | CNN model weights |
| `run.bat` | Windows execution script |

## Model Evaluation and Limitations

The project explores different approaches to image classification using LBP, CNN, and ELM.

The classification output depends on the dataset, preprocessing steps, and trained model.

For a more comprehensive evaluation, the following metrics can be included after testing:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

**Limitation:** The model's Fake or Real prediction should be treated as an experimental classification result. It does not independently establish whether an image is authentic or manipulated.

## Learning Outcomes

Through this project, the following concepts were explored:

- Image processing and preprocessing techniques.
- Local Binary Patterns for texture feature extraction.
- CNN-based image classification.
- Extreme Learning Machine concepts.
- Python desktop application development using Tkinter.
- Integration of machine learning models into Python applications.

## Project Documentation

The following documents provide additional information about the project:

- [Project Report](13%20FINAL.pdf)
- [Project Presentation](Batch%2013%20%20Fake%20Image%20Identification.pptx)

## Future Enhancements

- Improve classification accuracy using larger and more diverse datasets.
- Explore advanced image feature extraction techniques.
- Experiment with additional Deep Learning architectures.
- Improve the graphical user interface.
- Support additional image formats.
- Explore deployment as a web-based application.

## Developer

**Santhoshini Poladi**

- GitHub: [Santhoshini309](https://github.com/Santhoshini309)
- LinkedIn: [Santhoshini Poladi](https://www.linkedin.com/in/santhoshini-poladi/)

---

<p align="center">
  If you find this project interesting, consider giving the repository a star!
</p>
