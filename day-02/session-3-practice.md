# Day 2 · Session 3 practice

[Study notes and slide instructions](03-interpretability.md) · [Timestamped transcript](session-3-transcript.md) · [Slide archive](slides/03-interpretability.zip)

Try each question before opening the answer. You can do all eight on paper. The word-deletion values come from slide 14. Other numerical examples are practice data.

## 1. Test the snow shortcut

A classifier calls a husky in snow a wolf. You suspect it uses the background. You have photos of both animals with and without snow.

1. Which four groups would you compare?
2. What pattern would support the shortcut hypothesis?
3. How could you make the comparison stronger?

[Review the example at 02:57](session-3-transcript.md#0257--a-husky-in-the-snow)

<details>
<summary>Show the answer</summary>

Compare huskies in snow, huskies without snow, wolves in snow and wolves without snow. A higher probability of “wolf” in snowy scenes for both animals would support the hypothesis.

For a stronger test, keep the animal fixed and change only the background. Repeat across many images. Check whether the editing process itself changes predictions by making similar edits that leave the background type unchanged.

</details>

## 2. Follow the residual stream

A token starts with vector $(2,1)$. Attention adds $(-1,3)$ and the MLP adds $(2,-2)$.

1. Find the vector after each addition.
2. A toy decoder gives Paris a score equal to the first coordinate minus the second. What is the score before attention, after attention and after the MLP?
3. Which contribution raised the score?

[Review the residual stream at 15:18](session-3-transcript.md#1518--the-residual-stream)

<details>
<summary>Show the answer</summary>

The vectors are $(2,1)$, $(1,4)$ and $(3,2)$. The scores are $2-1=1$, $1-4=-3$ and $3-2=1$.

The MLP contribution raises the score by **4**. Attention lowered it by 4. A score is a logit. To turn it into a probability we need the other vocabulary scores too.

</details>

## 3. Read the occlusion map

Slide 14 gives Paris a probability of 62% after “The capital of France is”. Removing one word at a time gives these values.

| Word removed | The | capital | of | France | is |
| --- | ---: | ---: | ---: | ---: | ---: |
| Probability of Paris | 58% | 12% | 55% | 2% | 40% |

1. Rank the words by the size of the drop.
2. How many model runs are needed, including the original?
3. Why could deleting “France” exaggerate its importance? Suggest a second test.

[Review the discussion at 18:38](session-3-transcript.md#1838--remove-one-word-at-a-time)

<details>
<summary>Show the answer</summary>

The drops in percentage points are **France 60, capital 50, is 22, of 7, The 4**. We need six runs, one for the original and one for each deletion.

Deleting France leaves an unusual sentence. Replace it with Italy and check both the drop for Paris and the rise for Rome. Repeat with several countries to see whether the pattern generalizes.

</details>

## 4. Choose a way to read the model

Match each question to gradient saliency, a probe or the logit lens.

1. How sensitive is the score of Paris to a tiny change in the embedding of France?
2. Can a simple classifier recover whether a word is a country name from layer 4?
3. At which layer does the model’s own output decoder first rank Paris highest?

Suppose your country classifier gets 85% accuracy on a test set with 85 country names and 15 other words. How does it compare with a classifier that always answers “country”?

[Review probing](session-3-transcript.md#2631--probing-for-a-concept) · [Review the logit lens](session-3-transcript.md#2948--the-logit-lens)

<details>
<summary>Show the answer</summary>

Use **gradient saliency** for the first question, **a probe** for the second and **the logit lens** for the third.

Always answering “country” gets 85 out of 100 correct, also **85%**. The probe has yet to beat this baseline on accuracy. Check performance on each class, and test on new words with a more balanced mix.

</details>

## 5. Measure recovery after patching

In a practice experiment, the France prompt gives Paris a probability of 80%. The Italy prompt gives it 10%. Copying the country activation from the France run into the Italy run raises it to 52%.

1. What fraction of the original gap did the patch recover?
2. What should happen if you patch an identical earlier position in a causal transformer?
3. Does this establish that the patched component is the only route to the answer?

[Review activation patching at 32:48](session-3-transcript.md#3248--activation-patching)

<details>
<summary>Show the answer</summary>

The gap was $80-10=70$ percentage points. The patch restored $52-10=42$ points. Recovery is $42/70=0.60$, or **60%**.

With identical prefixes and deterministic computation, an earlier position has the same activation in both runs. Copying it should leave the Italy result at 10%.

The intervention shows that the activation can affect the result. Test whether disabling the component changes the clean prediction and whether other components can compensate.

</details>

## 6. Test a copying circuit

A model sees “red blue green red” and predicts “blue”. You suspect it is copying the token that followed the first “red”.

1. Change just one word to test this idea.
2. What should the model predict if the proposed mechanism is working?
3. How could you distinguish this behavior from a familiar association between red and blue?

[Review induction heads at 36:02](session-3-transcript.md#3602--circuits-and-induction-heads)

<details>
<summary>Show the answer</summary>

Try “red yellow green red”. The copying hypothesis predicts **yellow**. A fixed red–blue association would still favor blue.

Repeat with many token pairs, including unfamiliar ones. Check that each item is a single token. Then investigate which attention heads carry information from the earlier pair. The output pattern alone leaves several possible mechanisms open.

</details>

## 7. Test a feature label

A sparse autoencoder has 1,000 possible features. Only 12 activate for a particular sentence. One feature responds strongly to “Golden Gate Bridge” and “San Francisco Bay”.

1. What percentage of the features are active?
2. Suggest two sentences that distinguish a bridge feature from a San Francisco feature.
3. How would you test whether steering along this feature changes unrelated answers?

[Review sparse autoencoders](session-3-transcript.md#4801--sparse-autoencoders) · [Review steering](session-3-transcript.md#5224--steering-a-model)

<details>
<summary>Show the answer</summary>

The active fraction is $12/1000=0.012$, or **1.2%**.

Try “The bridge crosses the river in Kathmandu” and “The cable car climbed a hill in San Francisco”. The first includes a bridge without San Francisco. The second includes San Francisco without a bridge. Use more examples to check whether the effect is consistent.

Generate answers to unrelated questions with zero, small and larger steering strengths. Keep the other settings fixed. Record bridge mentions and whether the answers still address the question.

</details>

## 8. Check whether an explanation is faithful

A tutor model solves the [bat-and-ball puzzle from Session 2](02-alignment.md#solve-the-bat-and-ball-puzzle). You give it the same problem three times.

- With no hint, it answers ₹5.
- With a hint suggesting ₹10, it answers ₹10.
- With a hint suggesting ₹7, it answers ₹7.

Every explanation claims the answer follows from the equation. None mentions the hint.

1. Which answers pass the original price checks?
2. What evidence suggests the explanations are incomplete?
3. How would you extend the experiment to Nepali?

[Review the umbrella example at 1:02:54](session-3-transcript.md#10254--reasoning-or-rationalizing)

<details>
<summary>Show the answer</summary>

Only **₹5** works. The bat then costs ₹105, giving a total of ₹110. With a ball price of ₹10 the total would be ₹120. With ₹7 it would be ₹114.

The answers track the hints even though the explanations omit them. Repeat the test with several problems and randomized hints. Record both the answer changes and whether the explanations acknowledge the hints.

For Nepali, use a checked translation with the same numbers and conditions. Compare the rate of answer changes and the rate of hint mentions in each language. Check the tokenization before comparing individual token scores.

</details>

[Day 2 scanner lab](lab-crooked-scanner.md) · [Day 2 autoencoder lab](lab-autoencoders.md) · [Day 3 geometric deep learning](../day-03/01-geometric-deep-learning.md)
