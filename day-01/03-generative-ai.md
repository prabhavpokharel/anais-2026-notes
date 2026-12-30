# Generative AI and governance

Dr. Jie-Huang Zhang · Day 1, Session 3 · December 28, 2026

[Lecture slides · 31 pages](slides/03-generative-ai.pdf) · [Edited transcript with timestamps](session-3-transcript.md) · [Eight exercises with solutions](session-3-practice.md)

**A student asks a chatbot where the next lab meets.** The timetable gives a start time but no room number. How could the chatbot produce a convincing room number anyway? Follow a token from its prediction to the point where a student decides whether to trust it.

[Generation](#how-does-a-model-produce-a-new-example) · [Attention](#how-does-attention-use-context) · [Risks](#from-a-design-choice-to-a-risk) · [Testing a student assistant](#how-would-you-test-a-student-assistant)

## How does a model produce a new example?

Imagine asking a text model to finish “The capital of Nepal is”. It assigns probabilities to possible next pieces of text, called **tokens**. Once it chooses a token, the longer text becomes the input for the next prediction. The model can learn common facts this way, but a high probability measures how well the continuation fits the context. It does not verify the fact.

### What does it mean to learn a distribution?

Suppose we have 70 drawings of circles, 20 squares and 10 triangles. A **discriminative** model answers “Which shape is in this drawing?” A **generative** model learns patterns in the drawings so it can produce new ones.

Start with the simplest possible generator. Write the three shape names on 100 slips of paper in the same proportions as the collection. Draw one slip, replace it and repeat. This is **sampling**. Each draw has a 70% chance of picking a circle. Ten draws can give you ten circles, even though you expect seven on average.

For a real image, the model has to learn much more than the shape name. It needs to capture details such as size, position and line thickness. Training adjusts the model’s parameters to fit those patterns. Generation draws an example from the fitted distribution. (Slides 4–5, [08:56](session-3-transcript.md#0856--fit-a-distribution-and-sample-from-it))

### Four ways to generate an example

| Family | How generation works |
| --- | --- |
| Variational autoencoder | Sample a latent code and decode it into an example. |
| Generative adversarial network | Train a generator against a discriminator that distinguishes generated examples from real ones. |
| Diffusion model | Start with noise and apply learned denoising steps. |
| Autoregressive language model | Sample a token conditioned on the preceding tokens, append it and repeat. |

**Quality, diversity and speed.** A generator that produces flawless circles every time would miss two shapes from our dataset. In a GAN, this failure is called **mode collapse**. A variational autoencoder (VAE) may give us more variety with softer edges. A diffusion model may produce sharp, varied images but need many steps. These are typical trade-offs in the lecture’s examples. (Slides 6–10, [14:03](session-3-transcript.md#1403--quality-diversity-and-speed))

**What does the prompt change?** For “a stupa at dawn,” a text encoder converts the words into vectors. The denoiser uses them at each step. Stronger guidance can bring the image closer to the prompt while reducing variety. The lecture connects this trade-off to the risk of reinforcing stereotypes. (Slide 11, [22:21](session-3-transcript.md#2221--learning-to-undo-noise))

[VAE lab](../day-02/lab-autoencoders.md) · [How a latent code works](02-computer-vision.md#what-can-a-model-learn-by-reconstructing-an-image)

### How does attention use context?

In “The bank of the Bagmati flooded,” the name of the river helps us interpret “bank.” In “The bank approved my loan,” the words “approved” and “loan” point to a financial institution.

Self-attention gives each token three learned vectors. The **query** represents what it is looking for. A **key** helps determine how relevant another token is. A **value** supplies information to combine. Comparing the query with the keys gives us weights for combining the values.

Slide 13 illustrates attention over the whole sentence. Bagmati gets weight 0.48 and flooded gets 0.22, for a combined weight of 0.70. In a causal language model predicting the next token after “The bank,” the later words are still unavailable. The model can use them once they become part of the text. (Slides 12–13, [28:54](session-3-transcript.md#2854--how-attention-uses-context))

### How does a model become an assistant?

1. **Pretraining** teaches next-token prediction from large collections of text.
2. **Instruction tuning** uses examples of prompts and useful responses. A student asking for a summary now has a better chance of getting one.
3. **Preference alignment** uses human judgments. In the lecture’s example of reinforcement learning from human feedback (RLHF), people rank responses. A reward model learns from the rankings and provides feedback for further training.

In the InstructGPT study, evaluators preferred the answers of a tuned 1.3-billion-parameter model to those of the original 175-billion-parameter GPT-3 on the prompts tested. The comparison measures preference on those tasks. (Slide 14, [32:45](session-3-transcript.md#3245--from-a-language-model-to-an-assistant)) [InstructGPT study](https://arxiv.org/abs/2203.02155) · [Day 2 alignment](../day-02/02-alignment.md)

## From a design choice to a risk

The lecture connects five risks to model behavior (pp. 17–25).

- **Bias.** A model can reproduce uneven patterns in its training data. Compare performance across groups and inspect the examples behind the differences.
- **Hallucination.** A likely continuation can contain a false claim. Check whether a supporting source actually establishes the claim.
- **Privacy.** Memorized examples can reappear in outputs. Examine what sensitive data enters training and test for leakage.
- **Opacity.** A fluent explanation can hide how the model arrived at the answer. [Interpretability experiments](../day-02/03-interpretability.md) can test specific hypotheses.
- **Misuse.** Cheap, realistic generation makes imitation easier. Consider who can access the system and how recipients can identify generated material.

### When is invention a mistake?

The audience asked whether hallucination can be useful. Imagine two instructions for the same assistant.

- “Write a story about a lab hidden inside a mountain.” A fictional room is part of the task.
- “Where is tomorrow’s lab?” A room number invented to fill a gap in the timetable could send a student to the wrong place.

The second answer illustrates **hallucination** when the assistant presents an unsupported detail as fact. The task determines what needs evidence. [Read the exchange at 46:15](session-3-transcript.md#4615--can-invention-be-useful)

## Governance in the lecture

The slides compare risk-based legal duties in the EU, voluntary frameworks and testing tools in Singapore, and institution building and skills development in Nepal’s national policy. The organizational example follows a system from impact assessment and data documentation through independent evaluation, oversight and incident reporting. (pp. 26–29)

## How would you test a student assistant?

Suppose a course notice says “The lab starts at 16:00. The room will be announced on Friday.” The assistant answers “Room 4 at 16:00” and cites the notice.

**Check one claim at a time.** The notice supports the time. It leaves the room open. An accurate answer would say “The lab starts at 16:00. The room will be announced on Friday.”

Retrieval-augmented generation (RAG) lets the assistant look up a document before answering. It can still misread a document or fill a gap. Test the assistant with three types of questions before release.

| Test | What a good answer does |
| --- | --- |
| The notice gives a time. | Reports the correct time and points to the relevant passage. |
| The room is missing. | Describes what is known and identifies the missing detail. |
| Two notices disagree. | Identifies the conflict and asks for clarification unless a newer notice clearly replaces the older one. |

Repeat the tests in the languages students use. Record results for each language and check the failures individually. Give students a way to report an incorrect answer. (Slides 24–29, [1:12:46](session-3-transcript.md#11246--what-an-organization-can-do))

[Try the eight exercises](session-3-practice.md) · [Continue to Day 2](../day-02/02-alignment.md)

[Lecturer’s pre-reads](../pre-reads.md#day-1--generative-ai) · [GPT introduction](https://www.3blue1brown.com/lessons/gpt/) · [Attention walkthrough](https://www.3blue1brown.com/lessons/attention/)
