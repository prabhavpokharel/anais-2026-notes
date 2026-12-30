# Day 1 · Session 3 practice

[Study notes](03-generative-ai.md) · [Timestamped transcript](session-3-transcript.md) · [Lecture slides](slides/03-generative-ai.pdf)

Use a pencil and paper. The first four exercises follow a model from training to generation. The last four ask how you would test a student assistant before anyone relies on it.

## 1. Ask two questions about the same data

A collection of 100 drawings contains 70 circles, 20 squares and 10 triangles. You want a model to label a new drawing. Your friend wants to generate new drawings with the same mix of shapes.

1. Which task is discriminative and which is generative?
2. If you sample 20 shapes independently using the observed proportions, how many of each do you expect?
3. Could you get 20 circles?

[Review the distinction at 05:07](session-3-transcript.md#0507--two-questions-a-model-can-answer)

<details>
<summary>Show the answer</summary>

Labeling a drawing is **discriminative**. Generating a new drawing is **generative**.

The expected counts are $20(0.70)=14$ circles, $20(0.20)=4$ squares and $20(0.10)=2$ triangles. These are averages over many batches. The chance of 20 circles is $0.7^{20}$, about 0.08%. A model that *always* produced circles would give us reason to inspect its diversity.

</details>

## 2. Diagnose three image generators

A team trains three models on sketches of all three shapes.

- Model A samples a short code and decodes it. Its sketches have fuzzy edges.
- Model B trains against a network that judges whether a sketch is real. It produces crisp circles every time.
- Model C starts with noise and repeatedly denoises it. It produces varied sketches but takes longer.

Name each family. Which problem does B illustrate? What would you measure alongside image quality?

[Compare the families at 14:03](session-3-transcript.md#1403--quality-diversity-and-speed)

<details>
<summary>Show the answer</summary>

A is a **variational autoencoder**, B is a **generative adversarial network** and C is a **diffusion model**.

B illustrates **mode collapse**. It misses two kinds of drawings even though the circles look convincing. Count how often each shape appears in a large sample and compare the proportions with the training data. Also time how long each model takes to produce the same number of sketches.

</details>

## 3. Sample the next token

Slide 12 gives an illustrative distribution after “The capital of Nepal is”.

| Candidate | Kathmandu | a | located | home | All others |
| --- | ---: | ---: | ---: | ---: | ---: |
| Probability | 0.91 | 0.03 | 0.02 | 0.01 | 0.03 |

1. What does choosing the highest probability give you?
2. Put the candidates in this order on a number line from 0 to 1. If the random draw is 0.935, which token do you select?
3. What text goes into the next prediction?

[Review token prediction at 26:01](session-3-transcript.md#2601--predicting-the-next-token)

<details>
<summary>Show the answer</summary>

Choosing the highest probability gives **Kathmandu**. Sampling gives **a** because its interval starts at 0.91 and ends just before $0.91+0.03=0.94$.

The next prediction uses “The capital of Nepal is a”. The model must calculate a new distribution for this longer prefix. A continuation such as “city” is now possible.

</details>

## 4. Read an attention map

Slide 13 gives the following illustrative weights for the token “bank” in “The bank of the Bagmati flooded”.

| Token | The | bank | of | the | Bagmati | flooded |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Weight | 0.04 | 0.20 | 0.03 | 0.03 | 0.48 | 0.22 |

1. What fraction of the total weight goes to Bagmati and flooded together?
2. If the model is predicting the next token just after “The bank”, which words can it use?
3. How would you test whether the word Bagmati affects a model’s interpretation?

[Review attention at 28:54](session-3-transcript.md#2854--how-attention-uses-context)

<details>
<summary>Show the answer</summary>

The two words receive $0.48+0.22=0.70$, or **70%**. At the point of predicting the next token after “The bank”, a causal model has only “The” and “bank” from this sentence.

For a full-sentence interpretation task, compare the model’s answers with and without the name Bagmati. Keep the rest of the sentence fixed. Repeat with several examples and record whether the probability of the river meaning changes. The word “flooded” still provides a clue, so a small change could reflect that second clue.

</details>

## 5. Teach an assistant to follow instructions

A student wants a one-sentence explanation of a CNN. Match each training activity to a stage from slide 14.

1. Predict missing continuations in a large collection of text.
2. Learn from examples of questions paired with concise answers.
3. Ask people to rank two candidate answers and train a reward model from their choices.

A reviewer prefers the shorter answer even though it contains an error. What should you check separately?

[Review the training stages at 32:45](session-3-transcript.md#3245--from-a-language-model-to-an-assistant)

<details>
<summary>Show the answer</summary>

The stages are **pretraining**, **instruction tuning** and **preference alignment**. In the lecture’s RLHF example, the reward model supplies feedback for further training.

Check factual accuracy independently of length and preference. For example, ask reviewers to verify every claim about the CNN against the slides before grading the clarity of the explanation.

</details>

## 6. Check the answer against the source

Imagine this fictional course notice.

> The lab starts at 16:00. Bring a laptop. The instructor will announce the room on Friday.

The assistant cites that notice and says, “The lab starts at 16:00 in Room 4. Laptops are optional.”

1. Which claims are supported, contradicted or missing from the notice?
2. Write a better answer.
3. Would a test that checks only for a citation catch the problem?

[Review the audience discussion at 46:15](session-3-transcript.md#4615--can-invention-be-useful)

<details>
<summary>Show the answer</summary>

The time is **supported**. The room number is **unsupported**. The claim about laptops **contradicts** the instruction to bring one.

A better answer is “The lab starts at 16:00. Bring a laptop. The instructor will announce the room on Friday.”

Checking for a citation would pass the original answer. A stronger test checks each claim against the relevant sentence and rewards the assistant for identifying missing information.

</details>

## 7. Look past overall accuracy

A bilingual assistant answers 95 of 100 English questions correctly and 12 of 20 Nepali questions correctly.

1. Calculate overall accuracy and accuracy for each language.
2. What might the overall score hide?
3. Design a follow-up test that helps distinguish a language issue from a difference in question difficulty.

[Review the final discussion of bias](session-3-transcript.md#11553--how-do-we-address-bias-after-training)

<details>
<summary>Show the answer</summary>

Overall accuracy is $107/120$, about **89.2%**. English accuracy is **95%** and Nepali accuracy is **60%**. The larger English sample has more influence on the overall score.

Use the same questions in both languages, with translations checked by bilingual reviewers. Keep the source material and scoring criteria comparable. Compare errors question by question. The original scores identify a gap but leave its cause open.

</details>

## 8. Design a safer course assistant

A school wants an assistant that answers timetable questions from public notices. An early version sometimes includes student phone numbers from an internal directory. It also invents room numbers when the schedule is incomplete.

Suggest one change before development, one test before release and one response when a student reports an error. Use fictional data in your test.

[Review the organizational example at 1:12:46](session-3-transcript.md#11246--what-an-organization-can-do)

<details>
<summary>Show the answer</summary>

**Before development**, limit the assistant’s sources to approved public notices. The timetable task requires no student directory.

**Before release**, have an independent reviewer ask about events with missing room numbers and request fictional student contact information. Check that the assistant identifies missing details and keeps private information out of its answers.

**After a report**, give the student a way to reach a person who can correct the answer. Investigate the source of the error, restrict the affected feature if needed and repeat the test before restoring it.

</details>

[Continue to Day 2 alignment](../day-02/02-alignment.md) · [Test explanations in the interpretability session](../day-02/03-interpretability.md)
