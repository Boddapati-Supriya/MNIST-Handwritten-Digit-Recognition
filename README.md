# MNIST Handwritten Digit Recognition Using Deep Learning

## Project Overview
This project uses a deep learning neural network to recognize handwritten digits (0–9) from the MNIST dataset.

The model is built using TensorFlow and Keras and trained on handwritten digit images to classify them accurately.

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Loaded the MNIST handwritten digit dataset.
2. Explored and visualized sample digit images.
3. Preprocessed the images by normalizing pixel values.
4. Built a neural network using Dense layers and Dropout.
5. Trained the model for 10 epochs.
6. Evaluated model performance using test data.
7. Generated predictions and a confusion matrix.
8. Analyzed performance using a classification report.
9. Saved and loaded the trained model.

## Model Architecture
- Flatten layer
- Dense layer with 128 neurons and ReLU activation
- Dropout layer (0.2)
- Dense layer with 64 neurons and ReLU activation
- Output layer with 10 neurons and Softmax activation

## Model Performance
- Training Accuracy: 98.28%
- Validation Accuracy: 98.17%
- Test Accuracy: **97.71%**

## Project Files
- `MNIST_Digit_Recognition.ipynb` – Jupyter Notebook containing the complete implementation.
- `mnist_model.keras` – Saved trained model.
- `sample_digits_output.png` – Visualization of sample handwritten digits.

## Dataset
The project uses the MNIST dataset, which contains handwritten digit images of size 28 × 28 pixels.

The dataset is loaded directly using the Keras datasets API.

## How to Run
1. Clone this repository.
2. Open the notebook in JupyterLab.
3. Install the required Python libraries.
4. Run the notebook cells sequentially.

## Conclusion
This project demonstrates how deep learning can be used for handwritten digit recognition and how model performance can be evaluated using accuracy, precision, recall, F1-score, and a confusion matrix.
