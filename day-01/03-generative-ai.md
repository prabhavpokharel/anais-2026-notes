# Generative AI and governance

Dr. Jie-Huang Zhang · Day 1, session 3

[Lecture slides · Generative AI](slides/03-generative-ai.pdf) · 31 pages

## How does a model produce a new example?

Imagine asking a text model to finish “The capital of Nepal is”. It assigns probabilities to possible next pieces of text, called **tokens**. Once it chooses a token, the longer text becomes the input for the next prediction. The model can learn common facts this way, but a high probability measures how well the continuation fits the context. It does not verify the fact.

A generator learns patterns in a training distribution. Its output depends on how the model represents that distribution and how we sample from it. (pp. 4–14)

| Family | How generation works |
| --- | --- |
| Variational autoencoder | Sample a latent code and decode it into an example. |
| Generative adversarial network | Train a generator against a discriminator that distinguishes generated examples from real ones. |
| Diffusion model | Start with noise and apply learned denoising steps. |
| Autoregressive language model | Sample a token conditioned on the preceding tokens, append it and repeat. |

Self-attention gives each token a way to draw information from other tokens. Pretraining teaches next-token prediction. Instruction tuning and preference feedback shape the responses a user sees. See [Day 2 alignment](../day-02/02-alignment.md) for the training methods.

## From a design choice to a risk

The lecture connects five risks to model behavior (pp. 17–25).

- **Bias.** A model can reproduce uneven patterns in its training data. Compare performance across groups and inspect the examples behind the differences.
- **Hallucination.** A likely continuation can contain a false claim. Check whether a supporting source actually establishes the claim.
- **Privacy.** Memorized examples can reappear in outputs. Examine what sensitive data enters training and test for leakage.
- **Opacity.** A fluent explanation can hide how the model arrived at the answer. [Interpretability experiments](../day-02/03-interpretability.md) can test specific hypotheses.
- **Misuse.** Cheap, realistic generation makes imitation easier. Consider who can access the system and how recipients can identify generated material.

## Governance in the lecture

The slides compare risk-based legal duties in the EU, voluntary frameworks and testing tools in Singapore, and institution building and skills development in Nepal’s national policy. The organizational example follows a system from impact assessment and data documentation through independent evaluation, oversight and incident reporting. (pp. 26–29)

**Study question.** A chatbot cites a real document that contradicts its answer. Which evaluation would catch this failure before release?

[Lecturer’s pre-reads](../pre-reads.md#day-1--generative-ai) · [GPT introduction](https://www.3blue1brown.com/lessons/gpt/) · [Attention walkthrough](https://www.3blue1brown.com/lessons/attention/)
