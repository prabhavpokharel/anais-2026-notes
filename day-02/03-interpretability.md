# LLM interpretability

Mar Gonzàlez I Català · Day 2, session 3

[Lecture slides · Interpretability of LLMs](slides/03-interpretability.zip) · 29 MB ZIP with videos

Download and extract the entire archive. Open `Interpretability of LLMs - slides/index.html` in Chrome or Edge. Keep the images and `figures/` folder beside it. Press the right arrow or Space to advance, including through video steps. Press G to jump to a slide.

## Which input mattered?

Imagine a model predicts “Paris” from a question about France. Did it rely on the word “France”, a hint elsewhere in the question, or a familiar sentence pattern? **Interpretability** asks how the model reached that answer. Start by changing one part of the question and checking how the prediction changes.

Occlusion removes or replaces a piece of the input and measures the change in an output score. Gradient saliency measures local sensitivity to a small change in the input representation. An attention map shows where a head assigns weight. Each gives a different kind of evidence.

## Where does the model carry information?

A **probe** learns to predict a property from internal activations. Successful prediction shows that the property is recoverable there. To test whether the model uses it, intervene in the computation.

The **logit lens** projects intermediate representations into vocabulary scores. Tracking the leading tokens across layers gives a picture of when an answer becomes visible to the output decoder.

## What would a causal test look like?

A study example for **activation patching** follows the lecture’s discussion of circuits.

1. Run a prompt that asks for the capital of France and record the score for Paris.
2. Change France to Italy and measure how that score changes.
3. Copy one internal activation from the original run into the altered run. Check how much of the original score returns.
4. Repeat across positions and layers. Compare with an unrelated activation as a control.

A restored score identifies a candidate part of the computation under this intervention. A circuit explanation also needs evidence about how the parts interact.

## How can a model represent many concepts?

With **superposition**, a model can represent more features than it has individual neurons by sharing directions in activation space. A sparse autoencoder tries to reconstruct those activations using a small number of active features per input. Steering tests what changes when we deliberately amplify or suppress a candidate feature.

**Question to revisit.** If a model writes a plausible chain of thought, what happens when a hidden hint changes its answer? Compare the change in the answer with whether the explanation mentions the hint.

[Lecturer’s pre-reads](../pre-reads.md#interpretability) · [Transformers](https://www.3blue1brown.com/lessons/gpt/) · [Attention](https://www.3blue1brown.com/lessons/attention/) · [Explore features on Neuronpedia](https://www.neuronpedia.org/)
