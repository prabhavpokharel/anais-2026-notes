# The Crooked Scanner

Aritra Ambudh Dutta · Day 2 lab

[CNN primer](labs/crooked-scanner.pdf) · [Student notebook](labs/crooked-scanner.ipynb) · [Open in Colab](https://colab.research.google.com/github/prabhavpokharel/anais-2026-notes/blob/main/day-02/labs/crooked-scanner.ipynb)

Save a copy in Colab, select a T4 GPU runtime if available, and run the cells in order. The notebook downloads the Devanagari dataset from the [authors’ repository](https://github.com/Prasanna1991/DHCD_Dataset). Complete the five exercises as you reach them. In Task 3, the second scanner’s code is deliberately encoded so you can infer its behavior from practice scans.

The original tutorial is labeled ANAIS 2027 and dated December 29, 2026. It appears in the Day 2 lab folder.

## What happens when the scanner changes?

Start with a familiar letter on paper. Turn the paper sideways. You can probably still read it. A convolutional neural network (CNN) trained only on upright letters may fail. How could we teach it to handle the change? [Review how filters work](../day-01/02-computer-vision.md).

The lab uses 32 × 32 grayscale Devanagari characters. A classifier trained on upright images sees a different distribution when the scanner rotates characters or damages strokes. The notebook compares correcting the input with changing the training data.

### 1. Establish a baseline

Complete the residual stage. The main path uses two 3 × 3 convolutions with batch normalization and a ReLU between them. Add the shortcut, then apply ReLU and pooling. The first stage takes a 1 × 32 × 32 image to 32 × 16 × 16 features. (Primer, pp. 6–11)

Compare the same classifier on upright and rotated images. A filter that recognizes a vertical stroke can respond differently when rotation turns that stroke sideways.

### 2. Estimate and undo rotation

Create training pairs by rotating upright characters through known angles. Train a second CNN to predict $(\cos \theta, \sin \theta)$. Recover the angle with `atan2(sin, cos)` and rotate the scan back before classification. (pp. 14–15)

The angles 179° and −179° are only 2° apart on a circle. The two-component representation keeps them close. Characters with rotational symmetry may still have ambiguous orientations.

### 3. Adapt to damage

Implement three degradations and use the practice scans to identify which transformations the second scanner applies. Combine the chosen transformations in `degrade`. Keep a quarter of training images clean and compare performance on clean and damaged examples. Reserve the final scans for one evaluation after choosing the settings. (pp. 16–18)

**What to record in a run.** Compare clean accuracy, rotated accuracy before and after correction, and accuracy on damaged practice scans. Save examples where the predicted angle looks plausible but the character is still misclassified.

[Review residual connections](../day-01/02-computer-vision.md) · [Compare with latent-space classification](lab-autoencoders.md)
