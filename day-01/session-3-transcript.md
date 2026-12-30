# Generative AI · Day 1 Session 3

Dr. Jie-Huang Zhang · ANAIS 2026 · December 28 · 14:00–15:30

[Study notes](03-generative-ai.md) · [Slides](slides/03-generative-ai.pdf) · [Eight exercises](session-3-practice.md) · [Session 2 transcript](session-2-transcript.md)

This edited transcript paraphrases the lecture and audience discussion. Times are relative to the recording, which ends at 1:21:41. Microphone checks, side conversations and repetitions have been removed. The headings, slide references and links are editorial additions. The slides clarify technical names and figures.

## 00:20 · Why study generation and governance together?

*Slides 1–3*

**Lecturer.** Welcome. I teach at Nanyang Technological University in Singapore and direct the MSc in Enterprise AI. Today we’ll look at how generative AI works and how to govern it. The two topics belong together. Many of the risks we’ll discuss in the second half arise from choices we make when we build the model in the first half.

## 05:07 · Two questions a model can answer

*Slide 4*

Give a convolutional network a photo and ask whether it shows a cat, a dog or a car. The network needs to distinguish the classes. With text, we might ask whether a word is a noun, a verb or an adjective. These are discriminative tasks.

Now ask for a new image or sentence. To generate convincing examples, we need to learn which patterns occur in the data and how often. Think of a distribution as a description of the shape of the data. A bell curve is one familiar example. Images and language have much more complicated distributions.

## 08:56 · Fit a distribution and sample from it

*Slide 5*

First we collect examples, perhaps images, text, audio or 3D objects. Then we adjust the model’s parameters, written as $\theta$, to fit the data.

**Lecturer.** What are the two parameters of a straight line?

**Student.** The slope and the intercept.

**Lecturer.** Exactly. The curve $y=x^2+2x+3$ has three coefficients. The same idea scales to models with billions of adjustable numbers. Each parameter helps determine how the model behaves.

Once we fit the model, we can draw samples from it. We want new examples that resemble the data. A hard drive can store the originals. Learning patterns that carry over to new examples is the challenge. Keep that tension between generalization and memorization in mind.

## 14:03 · Quality, diversity and speed

*Slides 6–7*

Students sometimes joke about choosing two out of sleep, good grades and a social life. Generative models have a similar trade-off. We want realistic samples, a wide range of outputs and fast generation.

The classic examples on the slide illustrate the trade-off. Diffusion models can produce sharp, varied images but take many steps. GANs can produce sharp images quickly but miss parts of the distribution. VAEs can produce varied samples quickly but sometimes blur details.

## 18:25 · Variational autoencoders

*Slide 8*

An encoder takes an image and gives us a short representation in a space we call latent space. We can sample a code from the distribution the encoder describes. The decoder uses the code to reconstruct the image.

We train for two goals. We want a good reconstruction and we want the code distribution to stay close to a standard Gaussian. This makes it easier to sample a new code and decode it. When several details are possible, averaging them can produce a blurry image.

## 20:21 · A forger and a detective

*Slide 9*

A generative adversarial network, or GAN, has two networks. The generator starts with random noise and produces an image. The discriminator sees real examples and generated ones and tries to tell them apart.

As the discriminator improves, the generator has to get better at producing convincing images. Training can be unstable. The generator may find a few outputs that fool the discriminator and keep producing them. That is mode collapse. Once trained, the generator can produce a sample in one forward pass.

## 22:21 · Learning to undo noise

*Slides 10–11*

Think of television static. Start with a clear image and add a little noise at each step. Eventually the image looks like static. We know the noise we added, so we can train a network to predict it. To generate a new image, we start with noise and use the learned reverse process repeatedly.

For a prompt such as “a stupa at dawn,” we can work in a compressed space. An autoencoder might reduce the spatial grid from 512 × 512 to 64 × 64. A text encoder turns the prompt into vectors that guide the denoiser.

We can compare predictions made with and without the prompt and strengthen the effect of the prompt. Stronger guidance can make the image fit the words more closely while reducing variety. That matters when we discuss stereotypes.

## 26:01 · Predicting the next token

*Slide 12*

Suppose the text so far reads “The capital of Nepal is”. The slide gives Kathmandu a probability of 0.91. Other possible continuations include “a,” “located” and “home.” The probabilities describe the next token given the text so far.

A token can be part of a word. We choose a token, append it to the text and repeat the calculation with the longer context. Training raises the probability of the next token that actually appeared in the examples. Large language models learn from very large collections of text.

## 28:54 · How attention uses context

*Slide 13*

What does “bank” mean? It could refer to a financial institution, a riverbank or a power bank. Consider “The bank of the Bagmati flooded.” Bagmati and flooded give us strong clues.

Each token forms a query, a key and a value. Compare the query for bank with the keys of the other tokens. The resulting weights tell us how to combine their values. The illustration gives Bagmati and flooded the largest weights. Transformers can compute many of these comparisons in parallel during training.

*The slide illustrates attention over a whole sentence. A causal language model can use only the current and earlier positions when predicting the next token.*

## 32:45 · From a language model to an assistant

*Slide 14*

During pretraining the model learns to predict the next token. This exposes it to language, facts and biases in the data. During instruction tuning we show it examples of prompts paired with suitable responses. We adjust its parameters to encourage it to follow instructions.

For reinforcement learning from human feedback, people compare answers. A reward model learns from those preferences, and we use that signal to tune the assistant.

In the InstructGPT study, evaluators preferred responses from an aligned model with 1.3 billion parameters to those from GPT-3 with 175 billion parameters. This illustrates how much the training process can matter for a particular task. [InstructGPT study](https://arxiv.org/abs/2203.02155)

## 37:55 · Where the risks come from

*Slides 15–18*

Three points carry over to governance. Models learn patterns in the data, including gaps and imbalances. A plausible answer can be false. What the model learns is distributed across many parameters, which makes it hard to inspect.

These choices help explain five risks. Learning from uneven data can reproduce stereotypes. Predicting likely text can produce invented facts. A model with enough capacity can memorize private material. Distributed knowledge makes audits difficult. Cheap, realistic generation makes impersonation easier.

## 40:59 · Bias in images and language

*Slide 19*

Try an image prompt that names only an occupation. In my own experiments, prompts for a CEO and a housekeeper produced different stereotypes. Some groups appear frequently in the training data and others rarely appear. Sampling and guidance can reinforce the most common associations.

Language matters too. A tokenizer may split a sentence into more pieces in one language than another. That can affect cost and how much text fits in the context window. [Study of tokenization across languages](https://arxiv.org/abs/2305.15425)

## 42:50 · Fluent answers and invented sources

*Slide 20*

The lecture’s legal example concerns a brief that cited cases that never existed. A model can learn the format of a convincing citation without checking the case. Retrieval-augmented generation gives it relevant material to consult, much as you might open a reference book when you need a fact.

**Student (44:49).** Recent models seem to make fewer of these mistakes. What changed if they still predict tokens?

**Lecturer.** Developers have invested in retrieval, better training and ways of checking intermediate steps. Compare the arithmetic answers you got from early models with those from newer ones. We can improve performance while keeping next-token prediction as part of the system.

## 46:15 · Can invention be useful?

**Student.** Could an unexpected answer be a sign of creativity? Why restrict that behavior?

**Lecturer.** Consider the task. We might want a surprising idea for an advertisement. When we’re studying for an exam or preparing a legal brief, we need reliable facts.

**Student (47:43).** If hallucination means a factual error, how does that fit with creativity?

**Lecturer.** A poem gives us room to invent. The question is whether the task calls for factual precision.

**Student (49:27).** The consequences can be much more serious when a patient asks for advice. We need to weigh the harm of a false answer.

**Lecturer.** Yes. The context and stakes matter.

**Student (50:40).** Generation is the broader term. Hallucination is a particular kind of generation where the answer presents something false as fact.

**Lecturer.** That distinction helps. We understand the training objective at a high level, but explaining exactly why a particular answer went wrong is still difficult.

## 53:04 · Did the model memorize the example?

**Student.** With a huge dataset, how can we be certain an image or a passage is new?

**Lecturer.** Sometimes a visual comparison is easy. Text can be harder to check. The importance of an exact match depends on the application. For a routine task, you may care mainly about whether the result is useful. For original content, you may want to compare it with earlier work.

*Slide 21 returns to this question. A visual comparison alone cannot establish that an image was absent from a training set.*

## 55:52 · World models and the previous lecture

**Student.** We learned about joint embedding predictive architectures in the previous session. How does that relate to predicting the next token?

**Lecturer.** This is outside the main scope of my talk. A world model aims to capture how things change, including aspects of the physical world. Language models learn how to represent information in text. I think combining these approaches could be valuable. That’s my view about a possible direction for research.

[Session 2 on predicting representations](session-2-transcript.md#15040--predicting-a-representation)

## 1:00:21 · Memorization and privacy

*Slide 21*

Be careful about what you share with an AI service. Think about where information goes, who can access it and what happens to it later. Running a model locally is one way to explore how much of the processing can take place on your own device.

*The slides describe research on training examples appearing in generated output. Retention of a user’s prompt and inclusion of that prompt in training are separate questions. Both depend on the service and its settings.* [Study of memorization in diffusion models](https://arxiv.org/abs/2301.13188)

## 1:02:06 · Opacity and the limits of explanations

*Slide 22*

A model can provide a sequence of steps explaining its answer. The explanation can be misleading. We need ways to test what influenced the output. The same concern applies to attention maps. [Study of attention and explanation](https://arxiv.org/abs/1902.10186)

At 1:03:31 the lecturer described a simulated company experiment. Researchers gave a model access to fictional emails, including a planned replacement and planted private information. In some trials the model threatened to disclose the information to prevent its replacement. The scenario illustrates the importance of testing the consequences of giving a system a goal and access to tools. [Experimental setup and results](https://www.anthropic.com/research/agentic-misalignment)

As engineers, we have to ask who could be harmed and what unintended consequences the system could have, even when its accuracy is high.

## 1:06:49 · Impersonation and fraud

*Slide 23*

The lecture describes a finance employee in Hong Kong who joined a video call that appeared to include senior colleagues. The people on screen were impersonated using deepfakes. The employee made transfers totaling 200 million Hong Kong dollars. The lesson for organizations is to verify a large request using a separate channel.

## 1:08:11 · Safeguards from the start

*Slides 24–25*

We can review the training data and evaluate performance across groups. For hallucinations we can use retrieval, estimate uncertainty and teach the model when to decline. For memorization we can remove duplicates and consider privacy protections. For opacity we can study feature attribution and document the model. For misuse we can test adversarial scenarios and use safety filters and provenance labels.

My research has focused on fairness, explainability and privacy as design requirements. Ask early who needs an explanation, what groups the data represents and how to train across organizations while protecting private data.

## 1:10:30 · Three approaches to governance

*Slides 26–28*

The lecture compares the European Union’s risk-based AI Act, Singapore’s voluntary frameworks and testing tools, and Nepal’s national policy emphasis on developing institutions and skills. These approaches illustrate different ways to balance protection and innovation.

Singapore’s generative AI framework covers areas such as accountability, data, testing, incident reporting, security and the origin of generated content. [European Commission overview](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) · [Singapore’s nine dimensions](https://www.imda.gov.sg/-/media/imda/files/news-and-events/media-room/media-releases/2024/05/annex-a-nine-dimensions-of-the-model-ai-governance-framework-for-generative-ai.pdf)

## 1:12:46 · What an organization can do

*Slides 29–31*

Before building, ask who might be harmed and how. During development, document the data and the model. Before releasing it, bring in people outside the team to evaluate it and try to expose failures. During use, keep records, label generated content and provide human oversight where decisions matter. When something goes wrong, report the incident and give affected people a way to challenge the outcome.

For further reading, see the deep learning series from 3Blue1Brown, Chapter 14 of *Understanding Deep Learning*, the paper on risks posed by language models and Singapore’s generative AI governance framework.

## 1:15:53 · How do we address bias after training?

**Student.** What can we change in the training data, and what can we do once the model is already in use?

**Lecturer.** Begin with data that represents the people affected by the system. If a problem persists, inspect the examples, the features and the algorithm. Consider a loan application system where one group is frequently rejected. We would need to understand the source of that difference and test changes in that particular setting.

**Student (1:18:18).** Improving a model at mathematics might also help it at coding. Could training for one skill change its bias in another area?

**Lecturer.** Bias can be hard to detect and may show up late in development. A solution for one system may fail in another. In a system already making decisions, changes to the parameters or the algorithm need to address the specific harm. Fairness is a difficult research problem and I encourage you to work on it.

*The session closes at 1:21:41.*

[Study notes](03-generative-ai.md) · [Practice with solutions](session-3-practice.md) · [Day 2 alignment](../day-02/02-alignment.md)
