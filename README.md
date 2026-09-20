# Low-Light Street Image Enhancement Using Convolutional Autoencoder

Final Project (AOL) for the **Deep Learning** course — building a **Convolutional Autoencoder (CAE)** model to enhance the quality of street images captured under low-light conditions, improving their visibility to more closely resemble normal-lighting conditions.

## 📌 Project Overview

Images captured at night or in low-light environments often suffer from poor visibility, noise, and loss of color detail. This project implements a deep learning model based on a **Convolutional Autoencoder with skip connections (U-Net-style architecture)**, trained to map low-light images to their brightness-enhanced counterparts, using paired low-light and ground-truth images from the **LoLI-Street** dataset.

## 🎯 Objectives

- Build a CAE model capable of enhancing the brightness and visibility of street images under low-light conditions.
- Learn image feature representations through an encoder-decoder architecture with skip connections.
- Evaluate enhancement results quantitatively using **PSNR** and **SSIM** metrics, not just visually.
- Analyze the model's internal representations through activation maps, saliency maps, and bottleneck feature analysis.

## 🗂️ Dataset

**LoLI-Street (Low-Light Image Enhancement of Street)** — a dataset containing paired street images under low-light and normal/high-light conditions (used as ground truth), organized as follows:

```
Train/
 ├── low/     # low-light images for training
 └── high/    # ground-truth (normal-light) images for training
Val/
 ├── low/
 └── high/
Test/
 └── ...      # test images without ground truth
```

## 🏗️ Model Architecture

The model is a **Convolutional Autoencoder with skip connections**:

- **Encoder**: a series of Conv2D + ReLU blocks followed by MaxPooling to extract features and progressively reduce spatial dimensions.
- **Skip connections**: link encoder features to decoder layers at matching resolutions, helping preserve spatial detail that would otherwise be lost during downsampling.
- **Decoder**: progressively upsamples and merges skip-connected features to reconstruct the brightness-enhanced image.
- Input size: `256 x 256 x 3`.

## ⚙️ Loss Function & Evaluation Metrics

- **Combined Loss**: a weighted combination of *Mean Absolute Error (MAE)* and *(1 − SSIM)*, with `alpha = 0.8` for MAE, balancing pixel-level accuracy with perceptual quality.
- **PSNR (Peak Signal-to-Noise Ratio)** — measures pixel-level reconstruction accuracy.
- **SSIM (Structural Similarity Index)** — measures structural similarity between the enhanced image and the ground truth.

## 🚀 Training

- Optimizer: **Adam** (initial learning rate `1e-3`)
- Batch size: `8`
- Max epochs: `50`
- Callbacks used:
  - `ModelCheckpoint` — saves the best model based on `val_loss`
  - `EarlyStopping` — stops training when `val_loss` stops improving (patience 10)
  - `ReduceLROnPlateau` — automatically reduces the learning rate when training plateaus

## 📊 Evaluation & Analysis

Beyond quantitative evaluation (PSNR/SSIM on the validation set), the notebook also includes interpretability analysis to understand what the model learns:

- **Per-channel enhancement analysis** — intensity distribution per color channel (R/G/B) before and after enhancement
- **Activation maps** — visualization of feature maps from each convolutional layer
- **Saliency maps** — visualization of the image regions that most influence the model's output
- **Bottleneck feature analysis (PCA)** — dimensionality reduction on latent features to inspect representation patterns
- **Error/residual maps** — visualization of the difference between predicted and ground-truth images
- **Before-after comparison** — visual comparison of low-light input, enhanced output, and ground truth

## 🛠️ Tech Stack

- Python 3.9 / 3.10
- TensorFlow / Keras 2.10
- OpenCV, Pillow, scikit-image
- NumPy, SciPy, scikit-learn
- Matplotlib, Seaborn (visualization)

## 📦 Installation

```bash
git clone https://github.com/alexandrotheo68/AOL_Deep-Learning.git
cd AOL_Deep-Learning
pip install -r requirements.txt
```

## ▶️ Usage

1. Make sure the `Train/`, `Val/`, and `Test/` folder structure matches the layout described in the [Dataset](#️-dataset) section.
2. Run the `AOL_Deep Learning.ipynb` notebook sequentially from top to bottom:
   - Data loading & preprocessing
   - Model building (Convolutional Autoencoder)
   - Model training
   - Evaluation (PSNR/SSIM) & result visualization
   - Inference on the Test set

## 📄 Status

**Completed** — developed as part of the Final Project (AOL) for the Deep Learning course.

---

*This repository serves as documentation and a portfolio of this Deep Learning project.*
