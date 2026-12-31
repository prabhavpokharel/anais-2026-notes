# Generative modeling

Alexander Tong · Day 4, Session 4 · December 31, 2026 · 14:00–15:30

[Lecture slides · 100 pages](slides/04-generative-modeling.pdf) · [Edited transcript by page range](session-4-transcript.md) · [Eight exercises with solutions](session-4-practice.md)

**A weather model predicts a 50% chance of 10 mm of rain and a 50% chance of 30 mm.** The average is 20 mm. If we only report the average, we lose the two possible outcomes. A generative model learns a distribution so we can ask how likely an outcome is or draw examples from it.

[Model families](#what-do-we-need-from-a-model) · [Normalizing flows](#how-does-a-flow-change-density) · [Flow matching](#how-can-regression-generate-data) · [Sampling](#how-do-we-turn-velocity-into-a-sample) · [Video](#how-do-the-pieces-fit-together-in-a-video-model)

## What do we need from a model?

**Density estimation** asks where probability is concentrated. For a continuous variable, the probability of an interval is the area under its density curve. **Sampling** asks us to produce a new example. A model can make one task easy and the other expensive. (Pages 3–10 and 84)

| Family | How to draw a sample | What we can evaluate |
| --- | --- | --- |
| Autoregressive | Predict one token at a time. | The probability of a sequence as a product of conditional probabilities. |
| Generative adversarial network (GAN) | Pass noise through a generator. | A discriminator can judge samples. The generator usually gives no tractable density. |
| Variational autoencoder (VAE) | Draw a latent code and decode it. | A lower bound on the log likelihood. |
| Normalizing flow | Apply an invertible transformation to noise. | Density using the inverse and the change in volume. |
| Diffusion or flow matching | Follow a sequence of learned updates. | Density through an appropriate continuous flow, with a numerical cost. |
| Energy-based model | Use a sampling procedure such as a Markov chain. | Relative density from energy. Normalization can be difficult. |

The energy-based model discussion is in the supplementary slides on pages 93–98. The following examples use small numbers for practice.

### Predict a sequence

Suppose a model gives “red” probability 0.6 and then gives “door” probability 0.5 given “red”. The probability of this two-token sequence is $0.6(0.5)=0.3$. The second prediction depends on the first. Training uses cross-entropy to reward probability assigned to the observed tokens.

Masked diffusion can predict several hidden positions from the visible context. It gives us more freedom in the order of generation. [Review tokens on Day 1](../day-01/03-generative-ai.md#how-does-attention-use-context) · [Compare graph construction orders](03-discrete-graph-generation.md#why-does-the-order-matter)

### Learn a generator or a latent space

A GAN trains a generator against a discriminator. If the data have two clusters and the generator produces examples from only one, we have **mode collapse**. Individual examples can look realistic while the collection lacks variety. (Pages 17–24)

A VAE uses an encoder to describe possible codes for a data point and a decoder to reconstruct it. Its **evidence lower bound** (ELBO) rewards reconstruction and penalizes a mismatch between the encoder’s distribution and a simple prior. The penalty uses KL divergence. A strong penalty can discard useful detail. A weak penalty can make it difficult to sample good codes directly from the prior. (Pages 25–33) [Day 2 autoencoder lab](../day-02/lab-autoencoders.md)

## How does a flow change density?

Imagine a uniform distribution on the interval from 0 to 1. Its density is 1. A generator doubles every input, $x=2z$. The new interval runs from 0 to 2. The total probability is still 1, so the new density is $1/2$.

A **normalizing flow** makes this calculation possible by using an invertible map. In one dimension, find $z=G^{-1}(x)$ and divide the starting density by the absolute slope.

$$
p_X(x)=\frac{p_Z(z)}{|G'(z)|}
$$

In several dimensions, the **Jacobian** is the matrix of local derivatives. The absolute value of its determinant tells us how much the map stretches volume. A triangular Jacobian makes this easy to calculate because its determinant is the product of its diagonal entries. (Pages 34–49)

### From a transformation to motion

A continuous normalizing flow describes motion with a **velocity field**. Imagine arrows on a map telling each point where to move. The arrows can change with time. An ordinary differential equation (ODE) describes that motion.

$$
\frac{dx_t}{dt}=v_\theta(t,x_t)
$$

With a sufficiently regular field, we can follow the trajectory backward to recover the starting point. Maximum likelihood training can require solving the ODE and tracking density changes for every example. Flow matching replaces that training calculation with a regression problem. (Pages 50–54)

## How can regression generate data?

The lecture uses **time 0 for noise** $x_0$ and **time 1 for data** $x_1$. Some diffusion papers use the opposite convention. (Pages 55–67)

1. Draw a noise point and a data point.
2. Draw a time $t$ between 0 and 1.
3. Compute the point on the straight line between them, $x_t=(1-t)x_0+t x_1$.
4. Give the model only $t$ and $x_t$. Ask it to predict the velocity $x_1-x_0$.
5. Use squared error to compare the prediction with that target.

For $x_0=2$, $x_1=10$ and $t=0.25$, the intermediate point is $0.75(2)+0.25(10)=4$. The target velocity is 8. A prediction of 6 gives squared error $(6-8)^2=4$.

### Why the learned path can curve

Imagine two training pairs that both pass through 4 at time 0.5. One goes from 0 to 8 and the other from 6 to 2. Their velocities are 8 and −4. If the two pairs are equally likely, the best squared-error prediction there is their average, 2.

The model sees the same point and time in both cases. It learns the **conditional mean** of the velocities. That average can change as the point moves. Straight training segments can therefore produce curved trajectories during generation. [Review the conditional mean](session-2-practice.md#2-predict-a-missing-value)

### Four ways to express the target

At a given time and position, the model can estimate the clean point, the noise, the **score** or the velocity. The score is the gradient of the log density. It points toward a local increase in density.

For the linear path, a predicted velocity $v$ gives estimates $\hat x_0=x_t-tv$ and $\hat x_1=x_t+(1-t)v$. With independent standard Gaussian noise, the score is $-\hat x_0/(1-t)$ for $0<t<1$. These conversions use the known schedule. Different training losses can still give different results with finite models. (Pages 59–67) [Flow matching guide](https://arxiv.org/abs/2412.06264)

## How do we turn velocity into a sample?

Start from noise. For a small time step $\Delta t$, one simple update is

$$
x_{t+\Delta t}\approx x_t+\Delta t\,v_\theta(t,x_t).
$$

If the velocity is 3 and the step is 0.1, move 0.3 units. Then ask the model for a new velocity. This is Euler’s method. The model can train without integrating a trajectory, while sampling still requires following one. (Pages 72–83)

### Three design choices

| Choice | What to ask |
| --- | --- |
| Path | How much data and noise should we mix at each time? |
| Prediction | Should we estimate clean data, noise, a score or velocity? |
| Sampling | Should the path be deterministic or include random changes? |

The **linear schedule** uses weights $t$ and $1-t$. At the midpoint, two independent inputs of variance 1 give variance $0.5^2+0.5^2=0.5$. A **variance-preserving** schedule uses weights whose squares sum to one. A **variance-exploding** schedule adds noise on a large scale. The starting Gaussian can then be an approximation to the noisy data distribution. (Pages 68–71)

An ODE follows the learned velocity. A stochastic differential equation (SDE) adds randomness and a matching score correction. With exact fields and the appropriate correction, the two can have the same distribution at each time even though individual trajectories differ. (Pages 72–80) [Flows and diffusions](https://arxiv.org/abs/2303.08797)

### Can we take a shortcut?

A **flow map** takes a point at time $s$ and predicts its position at time $t$. A useful training check is whether one long step agrees with two shorter ones. This can reduce the number of network calls even if the underlying path curves. [Closing discussion](session-4-transcript.md#closing-questions)

## How do the pieces fit together in a video model?

The lecture uses **Wan 2.1** to show what each method contributes. (Pages 85–90)

1. A video VAE compresses space and time. An adversarial training loss helps preserve texture.
2. A text encoder represents the prompt. A transformer uses that representation to condition the velocity prediction.
3. Flow matching generates a video representation in the compressed space.
4. The decoder turns the representation into video frames.

The slide’s compression factors are 4 in time and 8 along each spatial axis. The latent representation has 16 channels instead of 3 color channels. The nominal reduction in scalar count is $4\times8\times8\times3/16=48$. Actual frame counts can require rounding.

**Classifier-free guidance** combines a prediction with the prompt and a prediction without it. If the two velocities are 4 and 2, a guidance scale of 1.5 gives $2+1.5(4-2)=5$. This strengthens the difference associated with the prompt. [Wan technical report](https://arxiv.org/abs/2503.20314)

[Try the eight exercises](session-4-practice.md) · [Read the transcript](session-4-transcript.md) · [Continue to the graph foundation models lab](lab-graph-foundation-models.md)
