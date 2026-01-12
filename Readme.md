# GAN Trained on CIFAR-10
## Overview
This project implements a Generative Adversarial Network (GAN) trained on the CIFAR-10 dataset.
The goal of the model is to learn the distribution of real images and generate new, realistic-looking images similar to those in the dataset.
GANs work by training two neural networks together:
* A Generator, which creates fake images
* A Discriminator, which tries to distinguish between real and fake images
Over time, both networks improve, resulting in higher-quality generated images.
## Dataset
The model is trained using the CIFAR-10 dataset, which contains:
60,000 color images (64×64 pixels)
10 classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck
50,000 training images and 10,000 test images
CIFAR-10 is commonly used for benchmarking image generation and classification models.
## Model Architecture
### Generator
* Takes random noise as input
* Uses deep neural layers to generate 64×64 RGB images
### Discriminator
* Receives real or generated images
* Outputs a probability indicating whether the image is real or fake
* Both models are trained simultaneously in an adversarial manner.
## Training Details
* Dataset: CIFAR-10
* Image size: 32×32
* Optimizer: Adam
* Loss function: Binary Cross-Entropy
Training strategy: Alternating updates between Generator and Discriminator
During training, the Generator gradually learns to produce more realistic images as the Discriminator becomes better at spotting fakes.
## Results
After training, the model is able to generate images that resemble CIFAR-10 samples in terms of structure and color distribution.
While the images may not be perfect, they show clear improvement over training epochs.
Sample outputs can be found in the results directory (if applicable).
### After 50 epochs
![Fake image created after 50 epochs](GAN(Pytorch)/images/plot_epoch_050_generated.png) 
## How to Run
1. Clone the repository
2. Install the required dependencies
3. Train the model using the provided training script
4. Generate images using the trained Generator
(Adjust paths and parameters as needed.)
## Requirements
* Python 3.x
* PyTorch / TensorFlow (depending on your implementation)
* NumPy
* Matplotlib
* torchvision (for CIFAR-10 loading)
## Notes
* Training GANs can be unstable; results may vary depending on hyperparameters
* Longer training generally improves image quality
* This project is intended for learning and experimentation purposes
## Acknowledgements
* CIFAR-10 dataset by the Canadian Institute for Advanced Research
* Original GAN paper by Ian Goodfellow et al.
