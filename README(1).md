# Fashion MNIST Classification using CNN

## Overview
This project uses a Convolutional Neural Network (CNN) to classify grayscale clothing images from the Fashion MNIST dataset into 10 categories.

## Dataset
The dataset is loaded automatically using `tf.keras.datasets.fashion_mnist.load_data()`. It contains 60,000 training images and 10,000 test images. Each image is 28×28 pixels.

## Classes
- T-shirt/top
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle boot

## Files
- `Fashion_MNIST_Classification.ipynb` — complete notebook with preprocessing, visualization, CNN training, evaluation, and results.
- `README.md` — project information and instructions.
- `requirements.txt` — required Python packages.

## Run
1. Install dependencies: `pip install -r requirements.txt`
2. Open the notebook in Jupyter Notebook or Google Colab.
3. Run the cells from top to bottom.

The dataset downloads automatically when the notebook is run.

## Model
The CNN uses convolution, max-pooling, dropout, and dense layers. It is compiled with the Adam optimizer and sparse categorical cross-entropy loss.
