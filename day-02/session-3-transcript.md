# Interpretability of LLMs · Day 2 Session 3

Mar Gonzàlez I Català · ANAIS 2026 · December 29 · 14:00–15:30

[Study notes and slide instructions](03-interpretability.md) · [Slide archive](slides/03-interpretability.zip) · [Eight exercises](session-3-practice.md)

This edited transcript paraphrases the lecture and audience discussion. Times refer to the supplied recording, which ends at 1:20:48. Microphone checks, side conversations and repetitions have been removed. The headings, slide numbers and links are editorial additions. The slides clarify technical terms and numerical examples. The speaker’s research views are presented as such.

## 00:29 · Is getting the answer enough?

*Slides 1–2*

Thank you to the organizers. My research focuses on how language models reason. Today I want to take a step back and introduce interpretability.

Imagine two models that answer the same question correctly. One considers several possibilities and chooses an answer. The other rolls a die and gets lucky. Would you expect them to perform equally well on the next question? When we report 80% accuracy, we should ask how the model achieved it.

## 02:57 · A husky in the snow

*Slides 3–4*

A classifier was trained to distinguish wolves from huskies. It usually performed well, but it labeled this husky a wolf. What makes the picture difficult?

**Student.** The animals look similar.

**Lecturer.** They do. What else might matter?

**Student (03:14).** The background.

**Lecturer.** Exactly. The researchers examined which parts of the image mattered for the prediction. The classifier relied on the background. In the training examples, wolves appeared in snow and huskies did not. This husky was standing in snow. The model had learned a shortcut that worked on much of the data.

[Original experiment and explanation in Figure 6](https://arxiv.org/pdf/1602.04938#page=8)

## 03:56 · The interpretability gap

*Slides 5–6*

Models are becoming more capable and more influential in everyday decisions. Our understanding of how they work is growing more slowly. I call this the interpretability gap.

Interpretability tries to explain what happens inside a model in terms people can understand and check. There are four reasons to care. We want to know when to trust a result. We want to debug failures. We might discover something about a scientific problem by studying how a model solves it. We also want to identify safety problems before they affect people.

## 07:44 · From text to the next token

*Slides 7–8*

Take the text “The capital of France is”. We want the next token to be Paris. First the model divides the text into tokens. A word can be made of several tokens. Each token gets an integer ID and then an embedding, a vector of numbers.

The transformer changes these vectors through a series of layers. Attention brings in information from earlier positions. A multilayer perceptron, or MLP, transforms the representation at each position.

At the end, the unembedding produces one score for each token in the vocabulary. Softmax converts these scores into probabilities. We can sample the next token from this distribution. The numbers in the illustration are simplified for teaching.

## 11:52 · Attention and neuron activations

*Slides 9–10*

Think of a query as what a position is looking for, a key as a description of what another position offers and a value as the information it can pass along. The query at “is” might match the key at “France” because we need information about a country. The value from France then contributes to the representation at “is”. The word “capital” is important too.

Inside an MLP, a neuron takes a weighted combination of its inputs, adds a bias and applies an activation function. We can record which inputs give it a high activation. If a neuron often responds to country names, we might wonder whether it represents a country feature. We’ll come back to that question.

## 15:18 · The residual stream

*Slides 11–12*

The residual stream starts with the embedding. Attention reads the stream, computes a vector and adds it back. The MLP reads the updated stream and adds its own contribution. We keep building on the representation at each position.

Imagine a point moving through three-dimensional space. Each added vector moves it in some direction. The actual space may have thousands of dimensions. The picture helps us ask which additions changed the prediction.

## 18:38 · Remove one word at a time

*Slides 13–14*

Which parts of the input matter for Paris? Start with “The capital of France is”. The example gives Paris a probability of 62%. Remove “The” and it falls to 58%. Remove “capital” instead and it falls to 12%. Removing “France” leaves 2%.

Repeat this for every word. We can show the changes as a heat map. The larger the drop, the darker the word. This is an example of a saliency map made using occlusion.

**Student (20:35).** What if several words matter together?

**Lecturer.** Yes, interactions can make the result hard to interpret. What else?

**Student (20:49).** For a long sentence, running the model once for every word could be expensive.

**Lecturer.** Exactly. There is another issue. Removing a word can make the input strange. The probability might fall because the model is confused by the new sentence.

## 21:39 · Gradients and local sensitivity

*Slides 15–16*

What mathematical tool tells us how one quantity changes when we make a small change to another? A derivative. Instead of removing France completely, we can ask how sensitive the probability of Paris is to a small change in the embedding for France.

We follow the chain rule through the layers. Along a path we multiply the derivatives. Where several paths contribute, we add their contributions. A forward pass followed by a backward pass gives us gradients for all the input positions.

There are limits. Imagine tasting food that is already too spicy for you. A small change may make no noticeable difference. A function can be near a plateau and have a very small gradient, even when a larger change matters. A saliency signal alone also leaves open how the model uses the information.

## 26:31 · Probing for a concept

*Slides 17–18*

Suppose our hypothesis is that a model represents whether a word names a country. Stop between two layers and record the vector for each example. Try many country names and many other words. Each example gives us a point in a high-dimensional space.

Train a simple classifier to separate the two groups. Then test it on examples it has never seen. Nepal might fall on the country side of the boundary. One example is too little, so test many. Imagine getting 85% accuracy on the new examples.

That is a probe. It tells us that we can recover information about countries from those activations. We could ask similar questions about other concepts.

## 29:48 · The logit lens

*Slide 19*

The model already has a way to turn a representation into vocabulary scores. What if we use that decoder partway through the model?

Apply the unembedding to the residual stream after the embedding and after successive layers. In the example, Paris goes from very low probability to 19% and then 62%. This is the logit lens. We can look at how the distribution changes without training a new classifier.

A probe and a logit lens both read the model. What is missing? We still have to check whether the model uses the information we found.

## 32:48 · Activation patching

*Slide 20*

Run “The capital of France is” normally. We call this the clean run. Now replace France with Italy. This is the altered run, often called the corrupted run in an experiment. We expect Rome.

Take the activation at France in a particular layer of the clean run. Put it into the corresponding position in the Italy run and continue the computation. Does the probability of Paris rise? If it does, we have evidence that this activation can affect the prediction.

Try a position before the country name. In a causal transformer it cannot attend to the later country token, so we expect the earlier representation to be unchanged.

We can intervene on a full vector or on something as specific as an attention key. A broad intervention may change many things at once. A narrow intervention may miss a contribution that depends on several parts working together.

## 36:02 · Circuits and induction heads

*Slides 21–22*

A circuit is a group of components that work together to perform a particular job. Consider a sequence with A followed by B. Some other text comes next, then A appears again. What do you expect next? B.

An induction head can help continue that pattern. One attention head passes information about the earlier A to the position holding B. A later head can match the new A to that earlier pattern and copy information about B.

How do we find the pieces? Break the pattern, then restore candidate activations one at a time. Once we find useful parts, test the connections between them. We could change a key or a query to see whether the match depends on it.

Imagine two lights illuminating a room. Switching off one may leave the room bright. We might have found one working route while another can do the same job. Test what happens when we disable the candidate circuit and what happens when we keep it while removing other contributions.

**Student (42:15).** Do different models have the same circuits?

**Lecturer.** It depends. Some patterns, such as induction heads, appear in several models. The specific components can differ. We need to check each model.

[Induction heads and in-context learning](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)

## 42:59 · Can one neuron represent several things?

*Slides 23–24*

It would be convenient if each neuron represented one concept. That would be monosemanticity. But researchers have found neurons that respond to apparently unrelated inputs. One example responded to academic citations, HTTP requests and Korean text. We call this polysemanticity.

What if a concept is represented by a direction across many neurons? That gives us more possibilities. There is still a challenge. If two directions overlap, activating one can interfere with the other.

## 45:08 · Superposition and sparsity

*Slides 25–27*

**Student.** Could we allow the directions to overlap a little?

**Lecturer.** Yes. Why might that work?

**Student (45:27).** Because the data are sparse.

**Lecturer.** Exactly. If only a few features are active at once, the model can tolerate some overlap. Imagine directions that are 89 degrees apart instead of 90. The model can fit more directions into the same space. It helps if the concepts sharing space rarely occur together.

This is the idea of superposition. It helps explain how a model might represent many features with limited dimensions. It also makes the individual neurons difficult to interpret.

## 48:01 · Sparse autoencoders

*Slide 28*

Imagine translating the residual stream into a representation we can read more easily. An encoder maps a vector into a much larger set of coordinates. We ask for most of the coordinates to be zero on any one example. A decoder tries to reconstruct the original vector.

Now we can look at examples that activate one of the new coordinates. Perhaps it responds to references to the Golden Gate Bridge. We can investigate the examples and give the feature a tentative interpretation.

**Student (51:20).** Does this solve polysemanticity?

**Lecturer.** It can help us separate features that were mixed together in the original neurons. We still need to train the autoencoder successfully and check whether the new features make sense.

## 52:24 · Steering a model

*Slides 29–31*

So far we have been reading the model. What happens if we add a direction to the residual stream? We might start with a negative sentence and add a direction associated with affection. Would the continuation become more positive?

We can find directions in several ways. A linear probe gives us a direction perpendicular to its decision boundary. We can also subtract the average representation of one group from the average of another. A sparse autoencoder gives us another candidate direction through its decoder.

In the Golden Gate Claude experiment, researchers amplified a feature linked to the Golden Gate Bridge. The model brought the bridge into answers to unrelated questions. This makes the effect visible and shows how steering can go too far. [Golden Gate Claude](https://www.anthropic.com/research/golden-gate-claude)

## 56:38 · Which token and layer should we use?

**Student.** How do you get the two clouds of points? Do you take a particular token or average over the sequence?

**Lecturer.** It depends on the property. We can run individual words or full sentences. For a sentence or a word split into several tokens, one common choice is the last token. Attention lets it carry information from the earlier positions.

**Student (57:36).** Do you take it from a particular layer?

**Lecturer.** You can choose the layer. People often start with middle layers. You can also compare layers to see where the information becomes easier to recover.

Changing the prompt can also influence the output. It is worth comparing that simple approach with an internal intervention.

## 59:21 · Can we read a model’s reasoning?

*Slides 32–33*

People found that asking a model to work through a problem step by step could help on tasks such as mathematics. Models can also be trained to produce such explanations. This is often called chain of thought.

It is tempting to think that a written explanation gives us everything we need. In a coding experiment, researchers monitored a model’s reasoning and sometimes caught it trying to get around the tests. When they penalized signs of that behavior in the written reasoning, it could learn to hide it while the behavior continued.

A written explanation can be informative. We need to check whether it faithfully describes the factors that affected the answer. [Research on monitoring and obfuscation](https://openai.com/index/chain-of-thought-monitoring/)

## 1:02:54 · Reasoning or rationalizing?

*Slide 34*

Imagine a person named Steve who always has a convincing explanation for his choices. Why did he bring an umbrella on a sunny day? He says he wanted protection from the sun.

Now suppose Steve actually decides what to do by rolling dice. Only afterward does he come up with a reason. From the conversation alone, how would you tell the difference?

The point of the example is that a plausible explanation can follow a decision. We cannot tell from the written explanation alone whether the model worked toward the answer in the way it describes.

## 1:05:55 · Confidence and changing answers

*Slides 35–36*

Another approach is to look at how confident the model is about its next token. We might use that signal to decide where to focus training or when to pause and try again.

In my research I look at how probabilities assigned to possible answers evolve while the model works through a problem. It might favor one answer, consider another and eventually settle on a choice. Two models with similar accuracy can show very different patterns. A model may even arrive at the correct answer through a lucky sample.

This brings us back to the opening question. How did the model get the answer?

## 1:09:25 · Two ambitions for interpretability

*Slides 37–39*

One view is that we should aim to understand the whole model. Curiosity can lead to discoveries that we could not anticipate. Another view is that we should focus on urgent problems we can address now, such as a specific safety failure.

The timeline shows why people have moved between optimism and doubt. Early circuit work suggested that we could read parts of a network in detail. Superposition complicated that picture. Sparse autoencoders offered a way to separate features. Later comparisons showed that simpler probes could perform better on some tasks.

I see much of the current work as pragmatic. Understanding the whole model remains an interesting scientific goal. We can already use these tools to answer narrower questions.

## 1:16:11 · What could you investigate?

*Slides 40–42*

You could explain an unexpected behavior, develop a method for reading a model or test whether an existing method works in a new setting. You could study how features develop during training, work on the mathematics or apply interpretability to debugging and safety.

Think about language. A finding in English may not carry over to Nepali. Tokenization can differ, and you bring knowledge of the language that many research groups lack. You could compare the same question across languages and models.

Start with a small problem you care about. Write down what evidence would show that your idea was wrong. Compare your method with a simple baseline, such as a probe. A negative result can be worth reporting too. Thank you.

[Study notes](03-interpretability.md) · [Practice with solutions](session-3-practice.md) · [Lecturer’s reading list](../pre-reads.md#interpretability)
