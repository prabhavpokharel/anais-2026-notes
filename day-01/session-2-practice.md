# Day 1 · Session 2 practice

[Study notes](02-computer-vision.md) · [Timestamped transcript](session-2-transcript.md) · [Lecture slides](slides/02-computer-vision.pdf)

Try each question on paper before opening the answer. The first six exercises follow an image through a network. The last two ask what information the network should learn to keep.

## 1. Choose the task

A photo shows two cats sitting close together. Which vision task would give you each of these outputs?

1. A single label for the photo.
2. A rectangle around each cat.
3. A label of cat or background for every pixel.
4. The exact outline of each cat, with a separate identity for each one.

[Review the tasks at 08:16](session-2-transcript.md#0816--what-do-we-want-to-predict)

<details>
<summary>Show the answer</summary>

1. **Classification** gives the image a label.
2. **Object detection** gives each cat a bounding box and a class.
3. **Semantic segmentation** labels every pixel by class.
4. **Instance segmentation** gives each cat its own pixel mask. This matters when the cats touch. A single patch of cat pixels could belong to both animals.

</details>

## 2. Count the parameters and follow the gradient

A fully connected network takes two inputs, has three hidden units and produces two scores. Each hidden unit and output has its own bias.

1. How many weights and biases are there altogether?
2. One hidden unit feeds the scores through weights 3 and −2. The loss gradients at those scores are 2 and 5. What is the gradient of the loss with respect to this hidden unit’s output?

[Parameter counting](session-2-transcript.md#2441--counting-the-parameters) · [Backpropagation](session-2-transcript.md#3004--why-the-error-flows-backward)

<details>
<summary>Show the answer</summary>

The hidden layer has $3(2+1)=9$ parameters. The output layer has $2(3+1)=8$. That gives **17 parameters**.

A small increase in the hidden output raises the first score and lowers the second. Multiply along each path and add the results. The gradient is $3(2)+(-2)(5)=6-10=-4$. Near this point, increasing the hidden output slightly would lower the loss.

</details>

## 3. Find an edge

Use the filter below on each patch. Multiply matching entries and sum them. The bias is zero.

```text
Filter        Patch A       Patch B       Patch C
-1  0  1      0  0  1       1  0  0       1  1  1
-1  0  1      0  0  1       1  0  0       1  1  1
-1  0  1      0  0  1       1  0  0       1  1  1
```

What are the three scores? Which scores remain after ReLU? How could you detect the opposite edge direction too?

[Follow the filter at 37:23](session-2-transcript.md#3723--a-filter-sliding-across-an-image)

<details>
<summary>Show the answer</summary>

Each row contributes the right pixel minus the left pixel. The scores are **3, −3 and 0**. ReLU keeps the positive score and turns the negative score into zero, giving **3, 0 and 0**.

Add a second filter with rows $[1,0,-1]$. It gives patch B a score of 3. The two maps now indicate opposite directions of brightness change.

</details>

## 4. Track the shape of a CNN

Start with a 3 × 32 × 32 RGB image. The first layer has six 5 × 5 filters. The second has ten 5 × 5 filters. Both use stride 1, no padding and one bias per filter.

1. Write the shape after each layer in channels × height × width order.
2. Count each layer’s parameters.
3. Start again with the RGB image. Use one layer with ten 5 × 5 filters and two pixels of padding on every side. What shape and parameter count do you get?

[Check the shape rule](02-computer-vision.md#how-big-is-the-output)

<details>
<summary>Show the answer</summary>

The first layer has $32-5+1=28$ positions along each side. It produces **6 × 28 × 28** and learns $6(3\times5\times5+1)=456$ parameters.

The second layer reads all six maps. It has $28-5+1=24$ positions along each side. It produces **10 × 24 × 24** and learns $10(6\times5\times5+1)=1,510$ parameters.

With padding, the new input width is $32+2+2=36$. The output is **10 × 32 × 32**. Each filter reads three channels again, so the layer learns $10(3\times5\times5+1)=760$ parameters. The same weights are reused at every position.

</details>

## 5. Summarize and normalize

A 2 × 2 window contains the numbers 1, 3, 2 and 6. What do max pooling and average pooling return?

Now consider a batch of two examples with values 2 and 6 for one feature. For this hand calculation, ignore the tiny constant added for numerical stability. Subtract the batch mean and divide by the population standard deviation. Then multiply by 2 and add 3. What are the two final values?

[Review batch normalization at 56:18](session-2-transcript.md#5618--batch-normalization)

<details>
<summary>Show the answer</summary>

Max pooling picks **6**. Average pooling gives $(1+3+2+6)/4=3$.

The batch mean is 4. The deviations are −2 and 2, so the standard deviation is $\sqrt{(4+4)/2}=2$. Dividing the deviations by 2 gives −1 and 1. Scaling and shifting gives $2(-1)+3=1$ and $2(1)+3=5$.

Pooling summarizes a neighborhood. Batch normalization transforms each value using shared statistics. The learned scale and shift let the network adjust the resulting range.

</details>

## 6. Build a deeper network

Stack three 3 × 3 convolutions with stride 1. Assume one input and one output channel in each layer, with no biases.

1. How wide a region of the original image can influence one interior output after each layer?
2. How many weights does the stack use? Compare it with one 7 × 7 filter.
3. A residual block computes $x+F(x)$. What does it return when $F(x)=0$?

[Review the network designs at 1:05:41](session-2-transcript.md#10541--building-deeper-networks)

<details>
<summary>Show the answer</summary>

The first output sees a 3 × 3 region. Each subsequent layer extends that region by one pixel on each side. The widths are **3, 5 and 7**.

The stack uses $3(3\times3)=27$ weights. A single 7 × 7 filter uses **49**. The stack also allows us to put nonlinear activations between layers.

The residual block returns **$x$**. With matching shapes, the shortcut lets the block pass the input through while the learned branch supplies a correction.

</details>

## 7. Match two views

An encoder turns two crops of one photo into vectors $A=(1,0)$ and $B=(3,0)$. A crop from another photo gives $C=(0,1)$.

1. For the anchor $A$, which view is positive in SimCLR?
2. Compare the cosine similarities of $A$ with $B$ and $C$.
3. What goes wrong if the encoder returns $(1,0)$ for every image?

[Review the discussion at 1:38:45](session-2-transcript.md#13845--what-makes-a-negative-example-useful)

<details>
<summary>Show the answer</summary>

$B$ is positive because it came from the same photo. $C$ is negative because it came from a different photo.

Cosine similarity divides the dot product by the product of the vector lengths. For $A$ and $B$ it is $3/(1\times3)=1$. For $A$ and $C$ it is $0/(1\times1)=0$.

If every image produces the same vector, both similarities are 1. The model has lost the ability to distinguish the photos. This is **representation collapse**.

</details>

## 8. Predict the result of an action

A ball sits in cell 2 of a row of three cells. A wall blocks cell 3. Each action attempts to move the ball one cell. If the path is blocked, it stays put.

1. Predict the next position for a left move and a right move.
2. What information must a model keep to predict both outcomes?
3. A scanner rotates a character by 90° clockwise. What rotation would undo the change? Could a representation that gives every orientation the same code tell you which correction to apply?

[World models](session-2-transcript.md#15155--learning-how-a-world-responds-to-actions) · [Rotation example](session-2-transcript.md#15635--a-world-model-of-rotations)

<details>
<summary>Show the answer</summary>

Moving left puts the ball in **cell 1**. Moving right leaves it in **cell 2**. A predictor needs the ball’s position, the obstacle layout and the chosen action. A model that sees only the initial position cannot select between the two outcomes.

Rotate the character **90° counterclockwise**. If the code is identical for every orientation, the model needs extra information, such as the scanner’s rotation angle, to choose the correction.

</details>

[Try the Day 2 scanner lab](../day-02/lab-crooked-scanner.md) · [Explore the two-room maze on Day 3](../day-03/afternoon.md#planning-in-two-rooms) · [Continue to Session 3](03-generative-ai.md)
