# AI-Classifier-Identifying-Cats-Dogs-Pandas-with-PyTorch
## NAME: EZHIL NEVEDHA K
## REG.NO: 212223230055
## CAT-DOG-PANDA CLASSIFIER
## Description
This project implements an Image Classifier to distinguish between three animal classes: Cat, Dog, and Panda.

The model leverages Transfer Learning using the pre-trained VGG19 Convolutional Neural Network (CNN) architecture from Torchvision. The VGG19 convolutional layers are frozen, and a new custom classification head is trained for the three specific classes.

## Technologies
PyTorch (for the deep learning framework)

Torchvision (for VGG19 model and data transformations)

VGG19 (Pre-trained CNN Model)

## Dataset
The model was trained and tested on an image dataset containing 3 classes: cat, dog, and panda.

Training Images: 2100 images

Testing Images: 300 images

The dataset is expected to be structured into Train and Test directories, with subdirectories for each class (cat, dog, panda) inside each.

## Model Training Summary
Architecture: VGG19 (Feature Extractor Frozen) + Custom Classifier Head

Loss Function: nn.CrossEntropyLoss()

Optimizer: torch.optim.Adam

Learning Rate (lr): 0.001

Epochs: 3

Training Accuracy: The final epoch batch showed a training accuracy of approximately 90.43%.
