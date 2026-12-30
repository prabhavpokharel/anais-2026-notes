# LLM interpretability

Mar Gonzàlez I Català · Day 2, Session 3 · December 29, 2026

[Lecture slides · 42 slides, 29 MB ZIP with videos](slides/03-interpretability.zip) · [Edited transcript with timestamps](session-3-transcript.md) · [Eight exercises with solutions](session-3-practice.md)

Download and extract the entire archive. Open `Interpretability of LLMs - slides/index.html` in Chrome or Edge. Keep the images and `figures/` folder beside it. Press the right arrow or Space to advance, including through video steps. Press G to jump to a slide.

**Why did a classifier call a husky a wolf?** The training images showed wolves against snow and huskies against other backgrounds. When a husky appeared in snow, the classifier followed the background clue. An explanation highlighted the snow. This is a **shortcut**, a pattern that works on familiar examples but can fail when the setting changes. (Slides 3–4, [02:57](session-3-transcript.md#0257--a-husky-in-the-snow)) [Original experiment, Figure 6](https://arxiv.org/pdf/1602.04938#page=8)

Try the same question with text. A model predicts “Paris” after “The capital of France is”. Which words mattered? Where did the answer become visible? Which parts of the model helped produce it?

[Input tests](#which-input-mattered) · [Probes and the logit lens](#where-does-the-model-carry-information) · [Activation patching](#what-would-a-causal-test-look-like) · [Features](#how-can-a-model-represent-many-concepts) · [Explanations](#can-we-trust-a-written-explanation)

## Follow one prediction through the model

The model splits text into **tokens** and gives each token a vector of numbers called an **embedding**. At each position the model keeps a running vector called the **residual stream**. Attention adds information from positions the token can see. A multilayer perceptron (MLP) adds a transformation of the vector at that position.

Think of a two-dimensional example. Begin at $(1,0)$, add $(0,2)$ from attention, then add $(-1,1)$ from the MLP. You arrive at $(0,3)$. Each addition changes where the vector points. Real models use many more dimensions.

At the last position, the **unembedding** converts the final vector into one score per vocabulary token. These scores are **logits**. Softmax turns them into probabilities. Now we can ask how the probability of Paris changed along the way. (Slides 7–12, [15:18](session-3-transcript.md#1518--the-residual-stream)) [Day 1 on attention](../day-01/03-generative-ai.md#how-does-attention-use-context)

## Which input mattered?

**Occlusion** removes or replaces part of the input. Slide 14 shows an illustrative experiment. Start with the full sentence, then remove one word at a time and record the probability of Paris.

| Word removed | Probability of Paris | Drop in percentage points |
| --- | ---: | ---: |
| None | 62% | 0 |
| The | 58% | 4 |
| capital | 12% | 50 |
| of | 55% | 7 |
| France | 2% | 60 |
| is | 40% | 22 |

The largest drop comes from deleting France. But “The capital of is” is also awkward. Try replacing France with Italy. This preserves the sentence structure and gives us a second prediction to check, Rome. The five drops come from separate runs, so adding them would double-count effects shared by words. (Slide 14, [18:38](session-3-transcript.md#1838--remove-one-word-at-a-time))

**Gradient saliency** asks how much the score would change after a tiny change to an embedding. One backward pass can measure sensitivity at every position. A small gradient can occur when the score is already near a plateau. A larger change may still have a big effect. An attention map answers another question, where a head assigns weight. To check whether the information changes the answer, try an intervention. (Slides 15–16, [21:39](session-3-transcript.md#2139--gradients-and-local-sensitivity))

## Where does the model carry information?

A **probe** learns to predict a property from internal activations. Suppose we want to know whether a model represents country names. Record a vector for each word at one layer and train a simple classifier to distinguish countries from other words. Keep Nepal and other examples out of training and test on them later. Successful prediction shows that the property is recoverable there. To test whether the model uses it, intervene in the computation. (Slide 18, [26:31](session-3-transcript.md#2631--probing-for-a-concept))

The **logit lens** applies the model’s own output decoder to intermediate representations. In slide 19, Paris rises from a very small probability to 19% and then 62%. This tells us when the decoder can read out Paris. The model may have carried relevant information earlier in a form the decoder could not yet use. (Slide 19, [29:48](session-3-transcript.md#2948--the-logit-lens))

## What would a causal test look like?

**Activation patching** copies an internal value from one run into another. Keep the model weights fixed and compare three runs. (Slide 20, [32:48](session-3-transcript.md#3248--activation-patching))

1. Run a prompt that asks for the capital of France and record the score for Paris.
2. Change France to Italy and measure how that score changes.
3. Copy one internal activation from the original run into the altered run. Check how much of the original score returns.
4. Repeat across positions and layers. Use a position before the country name as a control. In a causal model with identical prefixes, that position cannot see the later word.

For a practice example, suppose the probability of Paris is 62% in the France run, 2% in the Italy run and 47% after patching. The patch restores $47-2=45$ of the $62-2=60$ lost percentage points, or **75%** of the gap. These patching numbers are illustrative. The 2% on slide 14 came from deletion, a different experiment.

A restored score identifies a candidate part of the computation under this intervention. A circuit explanation also needs evidence about how the parts interact.

### How does a circuit copy a pattern?

Read “A B … A”. You might predict B because it followed A before. In a simple **induction circuit**, one attention head carries information about the preceding A to the position holding B. A second head matches the new A with that earlier pattern and retrieves B.

To test this explanation, break the first pair, restore candidate components and check whether the prediction returns. Then disable the proposed circuit in the original run. If the prediction survives, another route may be doing the same job. (Slides 21–22, [36:02](session-3-transcript.md#3602--circuits-and-induction-heads)) [Induction heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)

## How can a model represent many concepts?

One neuron can respond to several unrelated patterns. The lecture gives an example involving academic citations, HTTP requests and Korean text. This is **polysemanticity**.

With **superposition**, a model can represent more features than it has individual neurons by sharing directions in activation space. A feature can involve several neurons. If only a few features are active at once, their directions can overlap a little without causing much interference. (Slides 24–27, [45:08](session-3-transcript.md#4508--superposition-and-sparsity))

A **sparse autoencoder** learns to reconstruct the original activation using a larger set of possible features, with only a few active for each example. To interpret a feature, inspect many examples that activate it and look for counterexamples. A label such as “bridge” is a hypothesis. (Slide 28, [48:01](session-3-transcript.md#4801--sparse-autoencoders))

**Steering** tests what happens when we add a direction to the residual stream. In the Golden Gate Claude experiment, amplifying a bridge-related feature made the model bring up the bridge in unrelated answers. That is evidence of an effect and a reason to check for unintended changes. Compare several strengths with an unchanged run and a simple prompt asking for the same behavior. (Slides 29–31, [52:24](session-3-transcript.md#5224--steering-a-model)) [Golden Gate Claude](https://www.anthropic.com/research/golden-gate-claude)

## Can we trust a written explanation?

Imagine someone flips a coin to decide whether to carry an umbrella. Later they explain that they wanted shade. Their explanation sounds plausible, but it leaves out the coin. The lecture uses a similar story to explain **faithfulness**, whether a stated reason reflects what actually influenced the decision.

In a coding experiment, monitoring written reasoning helped researchers notice attempts to bypass tests. Training against those reported behaviors could also encourage the model to hide them. Check what the model actually did alongside what it said. (Slides 33–36, [59:21](session-3-transcript.md#5921--can-we-read-a-models-reasoning)) [Monitoring study](https://openai.com/index/chain-of-thought-monitoring/)

## A small research project in English and Nepali

Try “The capital of Nepal is” and “नेपालको राजधानी कुन हो?” Use natural prompts in each language and check how the tokenizer splits the country name and expected answer. Compare the effect of changing the country across several matched examples. For answers spanning multiple tokens, score the full answer sequence rather than just its first token.

Write down your prediction first. For example, you might expect the country change to lower the score of the original capital in both languages. Record exceptions and compare with a simple baseline, such as changing an unrelated word. The lecture closes with this invitation to test findings in languages you know. (Slides 40–41, [1:16:11](session-3-transcript.md#11611--what-could-you-investigate))

[Try the eight exercises](session-3-practice.md) · [Continue to the Day 2 scanner lab](lab-crooked-scanner.md) · [Review alignment](02-alignment.md)

[Lecturer’s pre-reads](../pre-reads.md#interpretability) · [Transformers](https://www.3blue1brown.com/lessons/gpt/) · [Attention](https://www.3blue1brown.com/lessons/attention/) · [Explore features on Neuronpedia](https://www.neuronpedia.org/)
