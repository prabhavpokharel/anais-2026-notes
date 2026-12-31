# Generative modeling · Day 4 Session 4

Alexander Tong · ANAIS 2026 · December 31 · 14:00–15:30

[Study notes](04-generative-modeling.md) · [Lecture slides](slides/04-generative-modeling.pdf) · [Eight exercises](session-4-practice.md) · [Day 4 lab](lab-graph-foundation-models.md)

This edited transcript follows the supplied text from the opening through the final questions about noise and faster sampling. It paraphrases the lecture and condenses the exchanges with the audience. Repetition, background conversation and interruptions have been removed. The source has no timestamps. Headings and PDF page ranges are editorial guides. The slides clarify technical names and notation. The lecture uses $t=0$ for noise and $t=1$ for data.

## Why learn a distribution?

*Pages 1–5*

Thank you for having me. We can type some text and generate an image or a video. What goes into a system that can do this? I’ll focus on the main techniques and why we might choose one for a particular problem.

Generative modeling is about learning probability distributions. Given a question, we might want a distribution over answers. Given a caption, we want a distribution over images. Other examples include weather, robotics and biology, where we might want to generate proteins or predict how cells behave.

In many regression problems we look for a single best answer. Here we want to understand the range of possible answers. We have examples from an unknown distribution and want to build a model that can reproduce its patterns.

## Density estimation and sampling

*Pages 6–10*

There are two basic tasks. First, how much density does the distribution assign to a point? We want to evaluate that for new points too. We often fit a model by maximizing the likelihood of the observed data.

Second, how can we draw new samples? A common approach is to start with simple noise, often Gaussian, and transform it into data.

Different models offer different kinds of access to the distribution. A generative adversarial network makes sampling easy. Evaluating its density is difficult. An energy-based model gives us a way to compare the relative density of points, but sampling can be hard. Other methods offer both.

## Autoregressive models and masked diffusion

*Pages 11–16*

An autoregressive model predicts one token after another. If we can order the data, we can write the probability of the whole sequence as a product of conditional probabilities.

The network outputs scores called logits. Softmax turns them into probabilities over the possible tokens. We use cross-entropy to train the model to put probability on the observed next token.

This gives us a direct way to evaluate a sequence and a way to sample it. The cost is that each new token depends on the preceding tokens. Generating a long sequence can require many successive calls to the network.

Masked diffusion offers another approach. We give the model a sequence with some positions hidden and ask it to predict what belongs there. It can fill positions in different orders and potentially make several predictions in one pass.

## Turning noise into samples

*Pages 17–19*

For continuous data we can start with a simple distribution and learn a transformation. In one dimension, we could draw a uniform number between zero and one and apply the inverse cumulative distribution function of the target.

Usually we start with Gaussian noise. The generator takes one noise sample and produces a point in the data space. The operation that carries one distribution into another is called a pushforward. The question now is how to train that generator.

## Generative adversarial networks

*Pages 20–24*

In a GAN we have two networks. The discriminator tries to distinguish real data from generated samples. The generator tries to make that distinction difficult. Ideally, the generated distribution matches the data and the discriminator cannot tell the two apart.

In practice, training can be unstable. Suppose the data have two clusters and the generator produces samples from only one. This is mode collapse. The discriminator can recognize examples from the missing cluster, but the generator receives feedback at the points it actually produces.

A trained generator can be fast. We can give it noise and get a sample in one pass. If we start with a particular data point, we have no general recipe for evaluating its density under that generator.

## Variational autoencoders

*Pages 25–33*

A variational autoencoder, or VAE, has an encoder and a decoder. The encoder describes a distribution over latent codes for a given example. The decoder maps a code back into the data space.

To calculate the likelihood of a data point we would have to integrate over all the codes that could produce it. That is difficult. We can optimize a lower bound on the log likelihood called the evidence lower bound, or ELBO.

The objective rewards reconstruction and penalizes departures from a simple prior over codes. If the latent space is too wide, the model may learn to copy the data. Compressing the representation and adjusting the regularization help us control the information that passes through.

We can sample a code from the prior and decode it. In image applications, samples can be blurry. A common approach is to use the VAE to learn a useful latent space, then train a more powerful generator in that space.

## Normalizing flows and changes of density

*Pages 34–40*

Imagine moving probability mass along a line. Where the transformation stretches the line, the same mass occupies a wider interval. The density goes down. Where the transformation compresses the line, the density goes up.

In one dimension, divide the original density by the absolute slope of the transformation. In higher dimensions, use the absolute determinant of the Jacobian. It tells us how the transformation changes local volume.

If we can invert the transformation, we can start with a data point, find the noise point that produced it and evaluate its density. If the map folds over itself, several inputs may contribute to the same output. That makes the calculation harder.

## Designing an invertible network

*Pages 41–49*

We need an expressive transformation that is easy to invert and has a determinant we can compute cheaply.

One option is to make each output depend only on the current input coordinate and earlier ones. This gives a triangular Jacobian. Its determinant is the product of the diagonal entries. We can invert the map one coordinate at a time.

Another option is a coupling layer. Split the variables into two groups. Keep one group fixed and use it to determine how to transform the other. We can stack these layers and change which coordinates play each role. The log determinants add across layers.

## Continuous normalizing flows

*Pages 50–54*

Imagine making many small changes until the transformation becomes continuous. We describe motion using a velocity field. Given a point and a time, the network tells us how the point should move.

Integrate the ordinary differential equation, or ODE, forward from noise to data. Under suitable regularity conditions we can reverse the motion. The velocity network itself need not be invertible.

For maximum likelihood training we solve the ODE backward from a data point and track how the density changes. We need the trace of the velocity Jacobian, which we can estimate using Hutchinson’s method. We also have to differentiate through the solution.

This can be expensive. Some trajectories require many solver steps. A flow that contracts strongly in one direction can be difficult to follow in reverse. Can we keep the flexible velocity field and avoid solving an ODE on each training example?

## Fix a path between noise and data

*Pages 55–58*

Diffusion and flow matching give us a way to do that. We choose a rule for constructing an intermediate point from a noise sample $x_0$ and a data sample $x_1$.

A simple choice is a straight line. At time $t$ the point is $x_t=(1-t)x_0+t x_1$. We can calculate it directly. At time zero we have noise and at time one we have data.

This defines a distribution at each intermediate time. We know how to generate training examples along the path. The model has to learn how to move from noise toward data.

## What should the network predict?

*Pages 59–67*

Given the intermediate point and time, where should we go on average? We can predict the expected clean data point. We can also ask where we came from and predict the expected noise.

A third choice is the score, the gradient of the log density at the current point. A fourth is the velocity. For a straight line the slope of the individual path is $x_1-x_0$.

**Student.** Could we use a different process to add noise?

**Lecturer.** Yes. The denoiser depends on that choice. Gaussian noise is convenient because adding independent Gaussian variables gives another Gaussian. That makes it easier to connect discrete steps and continuous time.

For training, draw a time, a data point and a noise point. Compute the intermediate point. Give the network that point and the time. Compare its prediction with the target using squared error. The targets can be expressed in terms of one another for the schedules we are discussing. We have turned the training problem into regression.

## Choosing a noise schedule

*Pages 68–71*

The linear schedule interpolates directly between the endpoints. A variance-preserving schedule chooses the coefficients so that their squares add to one. With independent inputs of equal variance, this keeps the variance constant.

A variance-exploding schedule keeps the data term and adds noise on a much larger scale.

**Student.** What if the data are a mixture of distributions?

**Lecturer.** Adding Gaussian noise to a mixture need not give an exact Gaussian. When the scale of the noise is much larger than that of the data, a Gaussian can be a useful approximation. This is one place where practice and the idealized calculation differ.

We can compare schedules by dividing by the coefficient on the data. The ratio of the noise coefficient to the data coefficient describes the relative noise level.

## Deterministic and random motion

*Pages 72–80*

The probability-flow ODE gives deterministic motion. Fix the initial noise and the velocity field and we have a trajectory.

We can also use a stochastic differential equation, or SDE. Add noise and a drift term involving the score. With the right coefficients, these terms balance at the distribution level. The points can follow different paths while the distribution at each time stays the same in the ideal model.

In practice, the network and the numerical solver are approximate. I often find that deterministic sampling is faster and that adding some randomness can help sample quality.

There are three choices to think about. How do we construct the path? What does the network predict? How do we sample? The slides compare DDPM, DDIM, score-based SDEs, EDM and flow matching in these terms. Many diffusion papers count time from data toward noise. Here we count from noise toward data.

## How can we sample in fewer steps?

*Pages 81–84*

To generate a sample, we start from noise and integrate the learned velocity. Even tens of network evaluations can be expensive.

A flow map takes a point and two times. It predicts where the point will be at the later time. We can train a model to take a large step that agrees with two smaller steps along the same trajectory. This idea of consistency can help us turn a many-step model into a few-step model.

## Putting the methods together in Wan 2.1

*Pages 85–90*

Consider the video model Wan 2.1. A three-dimensional VAE compresses video across time and space. This allows us to do the expensive generation work in a much smaller latent space.

Training a useful encoder and decoder is challenging. We want to reconstruct the input well. We can use a small KL penalty and an adversarial loss to help retain fine textures.

**Student.** When do you use the discriminator?

**Lecturer.** During training. Once we have the latent space, we can discard the discriminator. We generate latent codes with a flow model conditioned on text and use the decoder to turn them into video.

**Student.** Can we train the components separately?

**Lecturer.** That is the usual approach here. Train the VAE first, fix it and then train the flow model. In principle we could train them jointly. Separating the tasks makes the second stage easier to manage.

In latent space we take a noise point and an encoded data point, interpolate and predict the velocity. We also give the model the text condition. For classifier-free guidance, we sometimes omit that condition during training. At inference we compare the two predictions and strengthen the effect of the prompt.

The different model families each have a role. The VAE gives us a manageable space, adversarial training helps with texture, flow matching learns the distribution in that space and a transformer handles the conditioning.

## Closing questions

*Page 91 and discussion of pages 70 and 81–83*

**Student.** Could you explain why adding so much noise works?

**Lecturer.** In the variance-exploding case we have data plus noise. If we add only a little noise, the distribution still looks like the data. If the noise dominates, it looks close to a Gaussian. We can sample from that Gaussian even though there is a small mismatch with the actual noisy distribution.

With the linear schedule, the data coefficient is exactly zero at the noise endpoint. We can sample the initial distribution directly.

**Student.** Is reducing the number of steps the same as straightening the trajectories?

**Lecturer.** A straight trajectory with constant velocity would let us move from start to finish in one step. There is work on choosing the training pairs to encourage straighter paths.

A flow map can also learn the displacement between two points on a curved path. We can take a shortcut between them while the underlying trajectory remains curved. Both ideas can reduce the number of steps.

Thank you. Any other questions?

*The supplied text ends here. Pages 93–100 contain supplementary slides on energy-based models and references.*

[Return to the notes](04-generative-modeling.md) · [Practice with solutions](session-4-practice.md) · [Continue to the lab](lab-graph-foundation-models.md)
