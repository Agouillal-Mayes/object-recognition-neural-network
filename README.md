# Object Recognition using ResNet50 and Flask

A deep learning project for image classification using a **ResNet50 convolutional neural network**, trained on the **Caltech-256 dataset** and integrated into an interactive web application built with Flask.

The application allows users to upload an image, run inference using the trained model, and visualize the predicted object category along with its classification score.

## Features

- Image classification across 256 object categories.
- ResNet50-based convolutional neural network.
- Image preprocessing using Pillow and NumPy.
- Interactive web interface built with HTML, CSS, and JavaScript.
- Image upload through file selection or drag-and-drop.
- Image preview and input validation.
- Asynchronous communication between JavaScript and Flask using the Fetch API.
- Display of the predicted class and softmax confidence score.
- Loading indicators and error handling.
- Automatic model download from Hugging Face Hub.

## Technologies Used

**Deep Learning:** Python, TensorFlow, Keras, ResNet50, NumPy

**Backend:** Flask, Pillow, Hugging Face Hub

**Frontend:** HTML5, CSS3, JavaScript, Fetch API

**Version Control:** Git, GitHub

## Project Structure

```text
object-recognition-neural-network/
├── src/
│   ├── dataset.py
│   ├── model.py
│   ├── train.py
│   └── evaluate.py
├── notebooks/
├── models/
├── web/
│   ├── app.py
│   ├── templates/
│   │   └── index.html
│   └── static/
│       ├── css/
│       │   └── style.css
│       └── js/
│           └── script.js
├── object_recogn.ipynb
├── requirements.txt
└── README.md
```

## Model Architecture

The image classification model is based on **ResNet50**, a deep convolutional neural network using residual connections.

The model leverages **transfer learning with weights pre-trained on ImageNet**, allowing it to benefit from previously learned visual features and adapt them to the Caltech-256 classification task.

The architecture includes:

- ResNet50 backbone initialized with pre-trained ImageNet weights for feature extraction.
- Global Average Pooling layer.
- Dense layer with 256 neurons and ReLU activation.
- L2 regularization.
- Dropout layer with a rate of 0.5.
- Final Dense layer with softmax activation for classification.

The model accepts RGB images of size **224 × 224 pixels**.

Input preprocessing is handled inside the saved architecture using the ResNet50-specific `preprocess_input` function.

## Model Development & Experiments

During the development of this project, several approaches were explored to improve image classification performance on the Caltech-256 dataset.

**1. Custom CNN — Training from Scratch**

Initially, a custom Convolutional Neural Network (CNN) was designed and trained from scratch. However, the model struggled to learn sufficiently representative features and achieve satisfactory generalization performance.

**2. ResNet50 — Without Pre-trained Weights**

A ResNet50 architecture was then implemented with randomly initialized weights. Despite its deeper architecture and residual connections, the model did not achieve the expected classification performance when trained from scratch.

**3. ResNet50 — Transfer Learning with ImageNet Weights**

Finally, a ResNet50 model initialized with pre-trained ImageNet weights was adopted.

This approach allowed the model to leverage previously learned visual features, providing a stronger starting point for learning the 256 object categories.

**The final approach was selected based on the limitations observed during the previous experiments**, highlighting the benefits of transfer learning for this classification task.

## Dataset

The model was developed using the **Caltech-256** dataset, which contains images organized into object categories.

The class names are stored in `class_names.json` and mapped to the model's output indices.

## Web Application

The Flask application exposes two main endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Displays the web interface |
| POST | `/predict` | Receives an image and returns the classification result |

The prediction workflow consists of:

1. Upload an image from the browser.
2. Validate the file and display a preview.
3. Send the image to Flask using a POST request.
4. Convert the image to RGB and resize it to 224 × 224.
5. Transform the image into a NumPy array and add a batch dimension.
6. Run inference with ResNet50.
7. Identify the class with the highest softmax score.
8. Return the result as JSON and display it in the browser.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Agouillal-Mayes/object-recognition-neural-network.git
cd object-recognition-neural-network
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start the Flask application

```bash
python web/app.py
```

Open the following URL in your browser:

http://127.0.0.1:5000/

The application downloads the model and class names from Hugging Face Hub when needed. An internet connection is required for the initial download.

## Trained Model

The trained ResNet50 model is hosted on Hugging Face:

[ResNet50 — Caltech-256](https://huggingface.co/MayesAgl23/resnet50-caltech256)

The repository contains:

- `resnet50_best.keras`: trained model.
- `class_names.json`: class labels used during inference.

The model is automatically loaded by the Flask application.

## Future Improvements

- Improve prediction accuracy and generalization to unseen images.
- Expand the model's classification capabilities beyond the current 256 categories by incorporating additional datasets and training it to recognize a broader range of objects.
- Enhance server-side image validation and error handling.
- Add top-k predictions.
- Optimize inference performance.
- Deploy the web application to a hosting platform.

## Author

Developed as a deep learning and web development project using Python, TensorFlow, Keras, and Flask.