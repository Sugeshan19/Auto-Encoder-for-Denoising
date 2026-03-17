# Auto-Encoder for Denoising

This project demonstrates image denoising using a convolutional autoencoder implemented in PyTorch.
The model is trained on MNIST digits to reconstruct clean images from noisy inputs.

## Project File

- `EX_7.ipynb`: End-to-end notebook for data loading, model definition, training, and denoising visualization.

## Features

- Uses MNIST from `torchvision.datasets`.
- Adds Gaussian noise to input images during training.
- Trains a convolutional denoising autoencoder with `Conv2d` and `ConvTranspose2d` layers.
- Visualizes original, noisy, and denoised outputs.

## Model Architecture

The denoising autoencoder contains:

- Encoder:
	- `Conv2d(1, 16, kernel_size=3, stride=2, padding=1)`
	- `ReLU`
	- `Conv2d(16, 32, kernel_size=3, stride=2, padding=1)`
	- `ReLU`
- Decoder:
	- `ConvTranspose2d(32, 16, kernel_size=3, stride=2, padding=1, output_padding=1)`
	- `ReLU`
	- `ConvTranspose2d(16, 1, kernel_size=3, stride=2, padding=1, output_padding=1)`
	- `Sigmoid`

## Requirements

- Python 3.8+
- PyTorch
- torchvision
- matplotlib
- numpy

Install dependencies:

```bash
pip install torch torchvision matplotlib numpy
```

## How To Run

1. Open `EX_7.ipynb` in Jupyter or VS Code Notebook.
2. Run all cells in order.
3. The notebook will:
	 - Download MNIST
	 - Train the model (default: 5 epochs)
	 - Display denoising results

## Training Notes

- Loss function: `MSELoss`
- Optimizer: `Adam` with learning rate `1e-3`
- Batch size: `128`
- Noise factor in `add_noise`: `0.5`

## Output

At the end of execution, the notebook plots three rows of images:

1. Original images
2. Noisy images
3. Denoised reconstructions

## Repository

Target GitHub repository:

- https://github.com/Sugeshan19/Auto-Encoder-for-Denoising.git