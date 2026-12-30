# LLM alignment and safety

Prof. Ashutosh Modi · Day 2, session 2

[Lecture slides · LLM Alignment](slides/02-alignment.pdf) · 324 pages

## From text prediction to preferences

An LLM is a large language model. **Alignment** here means shaping its behavior to match the instructions and preferences people give it. Imagine a student who has read many textbooks. Demonstrations show the student how to answer a particular kind of question. Comparing two answers gives feedback about which qualities the reader values.

Pretraining teaches a model to predict tokens from context. Supervised fine-tuning (SFT) teaches it to imitate example responses. Preference optimization uses comparisons between responses to shape which ones the model produces. (pp. 7–22, 101–121)

Consider two answers to a question. One confidently guesses a missing fact. The other explains what evidence is missing. A preference label tells us which answer a reviewer favored. The training method determines how that comparison changes the model.

## Reinforcement learning from human feedback

In the RLHF setup, the **policy** is the language model. Its state includes the prompt and generated prefix. Choosing a token is an action. A reward signal evaluates the resulting response. A value function estimates expected future return, and an advantage estimates how much better an action is than the baseline. (pp. 31–81, 191–231)

A common pipeline starts with SFT, collects ranked responses, fits a reward model and then optimizes the policy against that model. A penalty for drifting from a reference policy can constrain the update. (pp. 101–131)

The Bradley–Terry model turns the score difference into a preference probability. If the chosen answer scores 2 and the rejected answer scores 1, the predicted probability is $\sigma(2-1) \approx 0.73$. Adding the same constant to both scores leaves the probability unchanged. (pp. 131–151)

## Where does the feedback come from?

- **Outcome reward** scores the completed answer. A correct result can hide a faulty intermediate step.
- **Process reward** scores individual steps. It can locate the first error, but gathering reliable step labels takes work. (pp. 161–181)

## Comparing policy updates

| Method | How it uses feedback |
| --- | --- |
| REINFORCE with a baseline | Centers the reward to reduce variance in the gradient estimate. |
| Proximal policy optimization (PPO) | Compares how likely an action is under the new and old policies. It limits the benefit of making a large change in that probability. |
| Group relative policy optimization (GRPO) | Compares rewards within a group of responses to the same prompt. A response can earn a positive advantage by scoring above the group average. |
| Direct preference optimization (DPO) | Uses chosen and rejected responses directly. It compares their probabilities under the current model and a reference model without training a separate reward model. |

See pp. 231–251, 261–291 and 301–321.

**Safety question.** If reviewers consistently reward confident wording, how could a policy score improve while factual accuracy falls? Compare the reward with an independent check of the claims. This connects to [Day 1’s discussion of hallucination](../day-01/03-generative-ai.md).
