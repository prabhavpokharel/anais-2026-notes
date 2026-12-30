# Deep learning for computer vision

Anirban Ray · Day 1, session 2

[Lecture slides · Deep Learning for Computer Vision](slides/02-computer-vision.pdf) · 200 pages

## From pixels to feature maps

Imagine a tiny grayscale image with three rows. Each row reads 0, 0, 1. Dark pixels are 0 and bright pixels are 1. The image has a vertical edge. A filter that subtracts the left column from the right column gives $1+1+1=3$. On a uniformly bright patch it gives zero. Slide the filter across the image and record its output at each position. Those readings form a **feature map**.

A 32 × 32 RGB image gives a fully connected layer 3,072 inputs. A convolution keeps the spatial layout and applies the same filter at each location. Each filter spans every input channel and produces one output feature map. Sharing weights lets a detector respond to a pattern wherever it appears. (pp. 92–105)

**Worked example.** A 3 × 3 filter with stride 2 and no padding visits three positions along each axis of a 7 × 7 input. The output is 3 × 3. With six such filters on RGB input, the layer learns $6(3 \times 3 \times 3 + 1) = 168$ parameters including biases. Changing stride changes the output size without changing the parameter count. (pp. 118–131)

## Why build deeper networks?

Two successive 3 × 3 convolutions with unit stride cover a 5 × 5 receptive field. With equal channel widths they use fewer weights than one 5 × 5 convolution, and an activation between them adds a nonlinearity. VGG uses this pattern. (pp. 143–144)

A residual block learns a correction $F(x)$ and adds it to the input. If the best transformation is close to the identity, the block can learn a small correction. This gives a deep network a direct path for information and gradients. (pp. 145–157)

## Learning without class labels

Self-supervised learning constructs a training task from the data. SimCLR makes two augmented views of an image and learns to bring their representations together while distinguishing other images. Mapping everything to a single vector would erase useful distinctions. This is representation collapse. (pp. 170–182)

A joint-embedding predictive architecture (JEPA) predicts a target representation from context. The rotation example near the end of the deck asks what a model can learn about a change in state by predicting features. (pp. 183–196)

**Try it.** If the task is to estimate an image’s rotation, what information would a rotation-invariant representation lose? This matters in [The Crooked Scanner](../day-02/lab-crooked-scanner.md).
