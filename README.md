# Medicine Tablet Recognition and Classification System using CNN

A deep learning-based computer vision system built with Convolutional Neural Networks (CNN) to identify and classify medicinal tablets from images, helping reduce medication identification errors in healthcare and pharmacy workflows.

## Features
- Image preprocessing and normalization (`224x224` resizing and data augmentation)
- Multi-layer Convolutional Neural Network (`Conv2D`, `MaxPooling2D`, `BatchNormalization`, `Dropout`, `Dense`, `Softmax`)
- Model evaluation with accuracy/loss curves, confusion matrix, and classification metrics
- Grad-CAM visual heatmaps for model interpretability

## Tech Stack
- **Language:** Python
- **Environment:** Google Colab
- **Frameworks & Libraries:** TensorFlow, Keras, OpenCV, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to Run
1. Open `Copy of PRJ.ipynb` in Google Colab.
2. Upload or connect your medicinal tablet dataset.
3. Run the cells sequentially to train, evaluate, and test tablet predictions.
