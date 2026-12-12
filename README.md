# TrashNet Waste Classification

## Project Overview
This project focuses on classifying waste images into six categories using Deep Learning and Convolutional Neural Networks (CNNs).

The goal is to compare a CNN model trained from scratch with a pretrained ResNet18 model using transfer learning.

## Dataset
The project uses the TrashNet dataset.

The dataset contains six classes:
- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

Total images: 2,527

Dataset split:
- Training: 1,768 images (70%)
- Validation: 379 images (15%)
- Testing: 380 images (15%)

## Models

### Model A – Custom CNN
A convolutional neural network designed and trained from scratch.

- Three convolutional layers
- Max pooling
- Fully connected layers
- Six output classes

Test accuracy: **67.63%**

### Model B – ResNet18
A pretrained ResNet18 model using transfer learning with ImageNet weights.

The model was first trained with a frozen feature extractor and then fine-tuned by unfreezing the final convolutional block.

Initial test accuracy (frozen model): **83.95%**

## Experiments

1. **Hyperparameter tuning:** Compared different learning rates and batch sizes.
2. **Data augmentation:** Compared training with and without augmentation.
3. **Fine-tuning:** Compared a frozen ResNet18 with a fine-tuned ResNet18.

### Results

| Experiment | Validation Accuracy |
|---|---:|
| Frozen ResNet18 | 84.96% ± 0.70% |
| Fine-tuned ResNet18 | 92.08% ± 0.53% |

The results are mean accuracy ± standard deviation over three random seeds (42, 123, 2026).

Fine-tuning improved mean validation accuracy by 7.12 percentage points.

## Technologies
- Python
- PyTorch
- Torchvision
- Google Colab
- NumPy
- Matplotlib
- Scikit-learn
- How to Run

Open Semestralni_prace.ipynb in Google Colab.

Run the notebook cells in order.

The dataset is downloaded automatically.

Hardware

Experiments were performed using Google Colab with an NVIDIA Tesla T4 GPU.

Author

Khantushig Bayarsaikhan
