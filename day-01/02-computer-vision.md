# Deep learning for computer vision

Anirban Ray · Day 1, Session 2 · December 28, 2026

[Lecture slides · 200 pages](slides/02-computer-vision.pdf) · [Edited transcript with timestamps](session-2-transcript.md) · [Eight exercises with solutions](session-2-practice.md)

**A photo contains two cats. What should the model return?** The answer depends on the question. A model that labels the photo “cat” might be excellent at classification and still give us no way to count the cats or locate their paws.

The [first session](01-machine-learning.md) used distance and time to predict a fare. Here the input is a grid of pixels. We’ll follow one image from the first filter to a model that can predict what happens after an action. The small calculations below are study examples. Slide numbers refer to pages in the PDF.

[Vision tasks](#what-do-we-want-the-model-to-return) · [Filters](#from-pixels-to-feature-maps) · [Shapes](#how-big-is-the-output) · [ResNet](#why-build-deeper-networks) · [Self-supervision](#learning-without-class-labels) · [World models](#from-what-is-here-to-what-happens-next)

## What do we want the model to return?

| Task | Answer for the two-cat photo |
| --- | --- |
| Classification | A label for the image, such as “cat” |
| Object detection | A bounding box and class label for each cat |
| Semantic segmentation | A class for every pixel, such as cat, grass or sky |
| Instance segmentation | A separate pixel mask for each cat |
| Captioning | A sentence describing the scene |

Look at slide 49. Semantic segmentation can label all cat pixels correctly and still group the two cats together. Instance segmentation must distinguish them. In video, we can also ask questions about movement, such as whether a person is running or jumping. (Slides 38–50, [08:16](session-2-transcript.md#0816--what-do-we-want-to-predict))

The lecture traced the path from hand-designed edge detectors to filters learned from data. ImageNet provided a large classification task, and AlexNet showed how much a convolutional network could learn from it. The central idea is to learn local patterns and reuse them across an image. (Slides 15–37)

## How does a network learn a feature?

A **feature** is a number that helps describe the input. For a fare model, we picked the distance ourselves. In a neural network, hidden layers learn features from the examples. A **hidden unit** takes a weighted sum, adds a bias and applies an activation such as ReLU, which keeps positive values and replaces negative ones with zero.

Why add that activation? Two linear stages with biases can be combined into one affine rule. An activation lets the network change the shape of the decision boundary. [See the four-point example from Session 1](01-machine-learning.md#5-go-beyond-straight-lines).

### Count the weights before training

The diagram on slide 80 has $p$ input features, $M$ hidden units and $K$ outputs. Each hidden unit needs one weight per input and one bias. Each output needs one weight per hidden unit and one bias.

For three input features, four hidden units and two outputs, the first layer has $4(3+1)=16$ parameters. The second has $2(4+1)=10$. That makes **26 adjustable numbers**. The number of examples changes how much work training takes, but the same parameters serve every example. (Slides 80–82, [24:41](session-2-transcript.md#2441--counting-the-parameters))

### Why backpropagation adds contributions

Imagine a hidden feature $h$ that feeds two output scores. Its weights to those outputs are 2 and −1. Suppose the loss gradients at the scores are 3 and 4. How much does changing $h$ affect the loss?

- Through the first score, the contribution is $3(2)=6$.
- Through the second score, the contribution is $4(-1)=-4$.
- Together they give $6-4=2$.

This is the chain rule in action. Multiply along a path and add the contributions from paths that meet. To reach an earlier weight, also account for the activation’s slope and the input on that connection. Backpropagation calculates these gradients. The optimizer uses them to change the weights. (Slides 83–85, [30:04](session-2-transcript.md#3004--why-the-error-flows-backward))

## From pixels to feature maps

A 32 × 32 color image has three channels, red, green and blue. Flattening it gives 3,072 numbers. A convolutional neural network (CNN) keeps the grid and slides a small set of weights, called a **filter** or **kernel**, across it.

Start with a grayscale example. Place the following filter over a patch. Multiply matching entries and add the results. Take the bias to be zero.

```text
Patch          Filter
0  0  1       -1  0  1
0  0  1       -1  0  1
0  0  1       -1  0  1
```

Each row contributes 1, so the output is 3. On a uniformly bright patch, the left and right columns cancel and the output is zero. Reverse the edge and the output becomes −3. This filter responds to a particular direction of change.

**One position gives one number.** Slide the filter to every valid position and collect those numbers in a **feature map**. A learned filter can respond to a pattern at many positions because the same weights are used throughout the image. This is **weight sharing**. (Slides 91–114, [37:23](session-2-transcript.md#3723--a-filter-sliding-across-an-image))

### Do six filters work in sequence?

This was a question in the lecture. Six filters in the same layer all read the same input. Each produces a map. The next layer reads the stack of six maps.

| Stage | Filter shape | Output per image |
| --- | --- | --- |
| RGB input | — | 3 × 32 × 32 |
| First layer, 6 filters | 3 × 5 × 5 each | 6 × 28 × 28 |
| Second layer, 10 filters | 6 × 5 × 5 each | 10 × 24 × 24 |

These calculations use stride 1 and no padding. The convention is **channels × height × width**. Every filter in this ordinary convolution spans all input channels. The first layer has $6(3\times5\times5+1)=456$ learned numbers, including one bias per filter. A batch of two images gives an output of shape 2 × 6 × 28 × 28. The batch size does not change the parameter count.

## How big is the output?

**Stride** is the number of positions the filter moves each time. **Padding** adds a border around the input. For a width $W$, filter width $K$, padding $P$ on each side and stride $S$, the number of positions is

$$
W_{\text{out}}=\left\lfloor\frac{W+2P-K}{S}\right\rfloor+1.
$$

The floor means round down to a whole number. The $+1$ counts the first window. Apply the same rule separately to height.

| Input width | Filter | Padding per side | Stride | Output width |
| ---: | ---: | ---: | ---: | ---: |
| 7 | 3 | 0 | 1 | 5 |
| 7 | 3 | 0 | 2 | 3 |
| 7 | 3 | 1 | 1 | 7 |
| 32 | 5 | 2 | 1 | 32 |

With a 7-pixel row and stride 2, a 3-pixel window starts at positions 1, 3 and 5. A start at 7 would run past the end. Padding with one zero at either side lets us center a 3-pixel filter at the first and last positions. The corner pixels can contribute even without padding, but they participate in fewer windows. (Slides 115–139, [43:43](session-2-transcript.md#4343--what-happens-at-the-corners))

**Pooling** summarizes values within a region. For a 2 × 2 patch containing 1, 3, 2 and 6, max pooling gives 6 and average pooling gives 3. With 2 × 2 windows and stride 2, a 28 × 28 map becomes 14 × 14. The number of channels stays the same.

## Why build deeper networks?

The **receptive field** of an output is the region of the original input that can influence it. A 3 × 3 filter sees three positions along each axis. A second such layer combines three neighboring results, so it can see five original positions. Three layers see seven, assuming stride 1 and no intervening pooling.

VGG uses this idea. With the same channel count $C$ throughout, three 3 × 3 layers have $27C^2$ weights, compared with $49C^2$ for a single 7 × 7 layer. Both cover a 7 × 7 region. The stack also gives us places to apply nonlinear activations. (Slides 125–128, 143–144)

### What batch normalization changes

Imagine one channel has values 2 and 6. Its mean is 4 and its standard deviation is 2. Subtract the mean and divide by the standard deviation. We get −1 and 1, ignoring the small numerical safeguard. The layer then learns a scale $\gamma$ and a shift $\beta$. With $\gamma=2$ and $\beta=3$ the values become 1 and 5.

During training, convolutional batch normalization computes statistics per channel across the batch and spatial positions. At inference, it typically uses running estimates. Normalization adjusts the center and spread of the activations. It does not guarantee a bell-shaped distribution. The scale and shift are learned during backpropagation. (Slides 140–142, [56:18](session-2-transcript.md#5618--batch-normalization))

### Why ResNet adds a shortcut

On slide 147, the 56-layer plain network has higher **training** error than the 20-layer network. This is the clue that optimization itself is difficult. Adding layers has made it harder to fit even the examples used in training.

A residual block computes $H(x)=x+F(x)$. If the desired output is close to the input, the learned branch only has to produce a small change. If $x=8$ and we want 9, the branch can learn a correction of 1. If the input is already right, a correction of zero preserves it. The shortcut also gives the gradient a direct route back.

Adding the two paths requires matching shapes. A block that changes resolution or channel count can use a projection on its shortcut. See the [Crooked Scanner lab](../day-02/lab-crooked-scanner.md) for a concrete example. (Slides 145–157, [1:05:41](session-2-transcript.md#10541--building-deeper-networks)) [ResNet paper](https://arxiv.org/abs/1512.03385)

## What can a model learn by reconstructing an image?

An **encoder** turns a picture into a representation. A **decoder** turns that representation back into an image. The code between them is called a latent representation. The design of the task determines which details the model has an incentive to keep.

| Method | What the model does |
| --- | --- |
| Autoencoder | Reconstructs the input from a code. An unrestricted model can learn to copy. |
| Denoising autoencoder | Receives a damaged image and tries to reconstruct the clean version. |
| Variational autoencoder (VAE) | Learns a distribution of codes for each input. Training balances reconstruction with a penalty for drifting away from a reference distribution. |
| Vector-quantized VAE (VQ-VAE) | Replaces each encoder vector with the nearest entry from a learned codebook. The indices can be used as discrete tokens. |

Imagine a codebook with points $(0,0)$, $(2,0)$ and $(0,2)$. A code of $(1.8,0.2)$ is closest to $(2,0)$. We can store its index instead of the two coordinates. This is quantization. (Slides 159–163, [1:17:27](session-2-transcript.md#11727--what-should-an-autoencoder-learn)) [VQ-VAE paper](https://arxiv.org/abs/1711.00937) · [Day 2 autoencoder lab](../day-02/lab-autoencoders.md)

## Learning without class labels

**Self-supervised learning** uses the data to construct training targets. Rotate an image by 90° and ask a model to predict the angle. We know the answer because we applied the rotation. Other examples include filling a missing patch, putting shuffled pieces in order and predicting colors from a grayscale picture.

This first assignment is a **pretext task**. We use it to pretrain an encoder. A **downstream task** is a later use, such as classifying an image. A model can be good at the first task and still miss the features the second requires. (Slides 165–172, [1:25:15](session-2-transcript.md#12515--where-the-supervision-comes-from))

### Which changes should we ignore?

For a photo of a cat, shifting the photo should leave its class label unchanged. This is **invariance**. A feature map that moves with the cat is **equivariant** to the shift. Predicting the angle of a rotated character requires information about orientation. A representation that discards that information cannot recover the angle on its own. (Slide 164) [Day 3 symmetry notes](../day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs)

### Two views of the same image

Make two crops of one cat photo. Pass them through an encoder and compare the resulting vectors, called **embeddings**. We want the two views to be close. But suppose the encoder returns $(1,1)$ for *every* photo. The two crops match perfectly, and so do the cat, a dog and a tree. This failure is called **representation collapse**.

In SimCLR, two views of the same source image form a **positive pair**. Views of other source images provide **negative pairs**. Different photos of cats can count as negatives because the comparison uses image identity. The model learns to rank the matching view above the alternatives.

Cosine similarity compares the directions of two nonzero vectors. For $(1,0)$ and $(3,0)$ it is 1. For $(1,0)$ and $(0,1)$ it is 0. The **InfoNCE** loss compares the matching score with all candidate scores. A negative that scores almost as highly as the match can be especially informative. (Slides 173–179, [1:38:45](session-2-transcript.md#13845--what-makes-a-negative-example-useful)) [SimCLR](https://arxiv.org/abs/2002.05709)

| Method | How it learns |
| --- | --- |
| SimCLR | Uses other images in the batch as negatives. More comparisons can require more memory. |
| MoCo | Keeps a queue of earlier representations and updates the encoder for the queue slowly. |
| BYOL | A student predicts the teacher’s representation of another view. The teacher follows a moving average of the student’s weights. The student has an extra predictor and gradients stop at the teacher. |
| I-JEPA | Predicts the representations of hidden image regions using visible context and the target positions. |

In I-JEPA, the target is a vector describing a region. Think of a missing patch of grass. The exact arrangement of blades may be impossible to guess, while the surrounding scene can give clues about what the region contains. The target representation can retain the useful information and omit some fine detail. (Slides 180–185) [BYOL](https://arxiv.org/abs/2006.07733) · [I-JEPA](https://arxiv.org/abs/2301.08243)

## From what is here to what happens next

A **world model** estimates what will happen from a current state and an action. Imagine a ball beside a wall. Pushing left may move the ball freely. Pushing right may set it against the wall. The starting image is the same, so predicting the next state requires knowing which action we chose.

The lecture compares models that predict a future code from a history of observations with models that predict future features from video and actions. Dreamer uses imagined sequences to learn behavior. V-JEPA 2 and DINO-WM illustrate how learned visual features can support planning. (Slides 186–193, [1:51:55](session-2-transcript.md#15155--learning-how-a-world-responds-to-actions))

**The closing example.** The lecturer used a 3D molecular representation to illustrate rotation as an action. The goal was to predict a standard orientation from a rotated, noisy representation. The rotation information determines how the network scales and shifts features, a technique called feature-wise linear modulation (FiLM). This connects back to the scale and shift in normalization. (Slides 194–200)

[Try the exercises](session-2-practice.md) · [See why the wall matters in Day 3’s two-room example](../day-03/afternoon.md#planning-in-two-rooms) · [Read about world models on Day 5](../pre-reads.md#day-5--reinforcement-learning-and-world-models)
