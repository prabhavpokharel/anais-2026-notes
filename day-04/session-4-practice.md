# Day 4 · Session 4 practice

[Study notes](04-generative-modeling.md) · [Edited transcript](session-4-transcript.md) · [Lecture slides](slides/04-generative-modeling.pdf)

Try the questions on paper before opening the answers. Use the lecture’s convention of noise at time 0 and data at time 1. The numerical examples are for practice.

## 1. Choose a model for the task

A team wants to generate new examples quickly. Another team wants to evaluate the density of a given example under its model. A third wants to compress video before generating it.

Which of a GAN, a normalizing flow and a VAE would you investigate first for each task? Give one reason for each choice.

[Review the model families](04-generative-modeling.md#what-do-we-need-from-a-model)

<details>
<summary>Show the answer</summary>

A **GAN** can produce a sample in one pass. Check whether it covers the variety of examples you need.

A **normalizing flow** can evaluate density by inverting the transformation and accounting for the change in volume.

A **VAE** can learn a compact representation and a decoder that turns it back into video. Check which details survive the compression.

</details>

## 2. Score a sequence

A model gives “the” probability 0.5 at the start of a sentence. Given “the”, it gives “red” probability 0.4. Given “the red”, it gives “door” probability 0.25.

1. What is the probability of the three-token prefix “the red door”?
2. What is its negative log probability using natural logs?
3. If the last conditional probability doubles, what happens to the prefix probability?

[Review autoregressive generation](session-4-transcript.md#autoregressive-models-and-masked-diffusion)

<details>
<summary>Show the answer</summary>

The prefix probability is $0.5(0.4)(0.25)=0.05$. Its negative log probability is $-\log(0.05)\approx2.996$.

Doubling the last probability doubles the product to **0.10**. We are scoring a prefix, so we do not need a stop probability.

</details>

## 3. Stretch a distribution

Draw $z$ uniformly from 0 to 1. Set $x=3z+2$.

1. What interval can $x$ occupy?
2. Which value of $z$ produces $x=3.5$?
3. What is the density of $x$ inside the interval? What is the probability that $x$ lies between 3 and 4?

[Review the density formula](04-generative-modeling.md#how-does-a-flow-change-density)

<details>
<summary>Show the answer</summary>

The endpoints map to 2 and 5. Inverting the map gives $z=(3.5-2)/3=0.5$.

The slope is 3, so the density is $1/3$ throughout the interval. The interval from 3 to 4 has width 1, so its probability is **$1/3$**. The full interval has width 3 and total probability 1.

</details>

## 4. Invert a two-dimensional flow

A layer maps $(z_1,z_2)$ to $(x_1,x_2)$ using $x_1=2z_1$ and $x_2=z_1+3z_2$.

1. Recover the input when the output is $(4,11)$.
2. The Jacobian has rows $[2,0]$ and $[1,3]$. What is its determinant?
3. If the starting density at the recovered point is 0.12, what is the output density?

[Review invertible layers](session-4-transcript.md#designing-an-invertible-network)

<details>
<summary>Show the answer</summary>

The first equation gives $z_1=4/2=2$. Substitute it into the second to get $z_2=(11-2)/3=3$.

The triangular Jacobian has determinant $2(3)=6$. The transformation spreads local probability mass over six times the area. The density is $0.12/6=0.02$.

</details>

## 5. Make a flow-matching training example

A noise sample is $x_0=-2$ and a data sample is $x_1=6$. Use the straight-line path and time $t=0.25$.

1. What point does the model receive?
2. What velocity should this training example teach it?
3. What squared error results if the model predicts 5?
4. Using the prediction of 5, estimate the clean endpoint.

[Review the regression example](04-generative-modeling.md#how-can-regression-generate-data)

<details>
<summary>Show the answer</summary>

The point is $x_t=0.75(-2)+0.25(6)=0$. The target velocity is $6-(-2)=8$.

The squared error is $(5-8)^2=9$. The predicted clean endpoint is $0+(1-0.25)(5)=3.75$. The model has underestimated the displacement to the data.

</details>

## 6. When two paths meet

At time 0.5, two equally likely paths pass through zero. One goes from −3 to 3. The other goes from 1 to −1.

1. What are the two target velocities?
2. Which single prediction minimizes average squared error at this point?
3. Compare its average error with that of always predicting the first velocity.

[Review the conditional mean](04-generative-modeling.md#why-the-learned-path-can-curve)

<details>
<summary>Show the answer</summary>

The velocities are 6 and −2. Their average is **2**. The network receives the same time and position in both cases, so it has to give one prediction.

At 2, the mean squared error is $((2-6)^2+(2+2)^2)/2=16$. At 6, it is $(0^2+8^2)/2=32$. The average velocity is the better prediction for this loss.

</details>

## 7. Take one step or two

A toy velocity field is $v(t,x)=2t$. Start at $x_0=0$ and use Euler’s method, evaluating the velocity at the beginning of each step.

1. Where do you end up after one step of length 1?
2. Where do you end up after two steps of length 0.5?
3. The exact displacement is the area under the line from $t=0$ to $t=1$. What is it? Why might a learned flow map help?

[Review sampling and flow maps](session-4-transcript.md#how-can-we-sample-in-fewer-steps)

<details>
<summary>Show the answer</summary>

One step uses the initial velocity of zero, so the result is **0**.

Two steps use velocities 0 and 1. The result is $0.5(0)+0.5(1)=0.5$.

The exact area is a triangle with base 1 and height 2, giving **1**. A flow map can learn the displacement over the entire interval. That lets it account for changes in velocity that one Euler step misses.

</details>

## 8. Compress and guide a video

Use a toy clip with 16 frames of size 64 × 64 and three color channels. Apply the nominal compression factors on slide 86. Divide time by 4 and each spatial dimension by 8. Use 16 latent channels.

1. How many numbers are in the original and compressed representations?
2. What is the compression ratio?
3. At one position, the velocity without a prompt is 2 and the velocity with a prompt is 6. Calculate the guided velocity at scales 1 and 1.5 using $v_{\text{guided}}=v_{\text{empty}}+s(v_{\text{prompt}}-v_{\text{empty}})$.

[Review the video example](04-generative-modeling.md#how-do-the-pieces-fit-together-in-a-video-model)

<details>
<summary>Show the answer</summary>

The original has $16\times64\times64\times3=196,608$ numbers. The compressed representation has $4\times8\times8\times16=4,096$. The ratio is **48 to 1**.

At scale 1, the guided velocity is $2+1(6-2)=6$. At scale 1.5 it is $2+1.5(6-2)=8$. The larger scale extends the change in the direction associated with the prompt.

</details>

[Continue to the graph foundation models lab](lab-graph-foundation-models.md) · [Return to Day 4](../README.md#day-4--december-31)
