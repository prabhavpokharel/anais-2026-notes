# LLM alignment and safety

Prof. Ashutosh Modi · Day 2, Session 2 · December 29, 2026

[Lecture slides · 324 pages](slides/02-alignment.pdf) · [Edited transcript with timestamps](session-2-transcript.md) · [Eight exercises with solutions](session-2-practice.md)

**A bat and a ball cost ₹110 together. The bat costs ₹100 more than the ball. How much does the ball cost?** A chatbot answers ₹10. Another answers ₹5 and checks both prices. How can a reviewer’s preference for the second answer change what a model generates next time?

[Training stages](#from-text-prediction-to-preferences) · [The maze](#how-does-an-agent-learn-in-a-maze) · [RLHF](#reinforcement-learning-from-human-feedback) · [Reward models](#where-does-the-feedback-come-from) · [Policy updates](#comparing-policy-updates)

## From text prediction to preferences

An LLM is a large language model. **Alignment** here means shaping its behavior to match the instructions and preferences people give it. Imagine a student who has read many textbooks. Demonstrations show the student how to answer a particular kind of question. Comparing two answers gives feedback about which qualities the reader values.

| Stage | What the model sees | What it learns |
| --- | --- | --- |
| Pretraining | Large collections of text | Predict the next token from the preceding text. |
| Mid-training | Selected material such as worked problems or multilingual text | Develop specific capabilities using continued next-token prediction. |
| Supervised fine-tuning (SFT) | Instructions paired with example answers | Follow a request and respond in the expected format. |
| Preference optimization | Comparisons between answers to the same question | Favor responses that meet the reviewers’ criteria. |

The lecture groups SFT and preference optimization under **post-training**. For example, an SFT demonstration might show how to solve the bat-and-ball puzzle in three lines. A preference example might rank a checked solution above a fluent guess. Both can teach the model how to respond. (Slides 7–24, [09:29](session-2-transcript.md#0929--turning-a-model-into-an-assistant))

In a conversation, we can give the model the full prompt as context and calculate the loss only on the assistant’s reply. One way to reduce the number of weights we train is **low-rank adaptation (LoRA)**. It learns a small factored update to a weight matrix while the original weights stay fixed. This connects to [Session 1 on compressed weights](01-tensors.md#how-does-a-tensor-make-a-prediction). (Slides 101–113, [56:43](session-2-transcript.md#5643--instruction-tuning-in-practice))

## How does an agent learn in a maze?

In the lecture, an agent searches for treasure. A **state** describes the current situation. An **action** is a move. A **policy** gives the probabilities of the available moves. A **reward** is the feedback after one move. The **return** combines rewards over the rest of the game.

Suppose a shortcut gives one point immediately and ends the game. A longer route gives zero now and ten points on the next move. With discount factor $\gamma=0.9$, the longer route gives $0+0.9(10)=9$. The first move can be valuable even when its immediate reward is zero. (Slides 25–66, [14:56](session-2-transcript.md#1456--learning-to-navigate-a-maze))

### What makes an action better than average?

Suppose the policy chooses each route half the time. The **action value** $Q$ is the expected return after choosing a particular move and then following the policy. The **state value** $V$ averages those action values using the policy’s probabilities.

| Move | Probability | Action value | Advantage $Q-V$ |
| --- | ---: | ---: | ---: |
| Shortcut | 0.5 | 1 | −4 |
| Longer route | 0.5 | 9 | +4 |

The state value is $0.5(1)+0.5(9)=5$. The shortcut earns a positive reward but has a negative **advantage** because it performs worse than the policy’s average. This distinction helps explain how a model learns which answers to favor. (Slides 67–76, [35:30](session-2-transcript.md#3530--policy-action-value-and-advantage))

## Reinforcement learning from human feedback

In **reinforcement learning from human feedback (RLHF)**, the policy is the language model. We can describe it at two scales. At the token level, the state includes the prompt and the text generated so far. The next token is the action. For a single scored reply, the lecture treats the whole answer as one action given the prompt. (Slides 83–94, [50:34](session-2-transcript.md#5034--a-prompt-as-a-decision-problem))

1. **Demonstrate.** Use SFT to teach the model how to answer a question.
2. **Compare.** Ask reviewers to rank candidate answers. Train a reward model to predict those preferences from the prompt and response.
3. **Improve.** Sample new answers, score them and update the policy to favor better responses.

The **reference model** is a fixed starting point. A penalty based on Kullback–Leibler (KL) divergence discourages large changes in the policy’s distribution relative to that reference. The reward model estimates what reviewers would favor. The reference model helps measure how far the policy has moved. (Slides 114–121, [1:03:01](session-2-transcript.md#10301--training-a-reward-model))

### From two scores to a preference

The **Bradley–Terry model** turns a score difference into a probability. If the checked solution scores 2 and the guess scores 1, the predicted probability of preferring the checked solution is

$$
\sigma(2-1)=\frac{1}{1+e^{-1}}\approx 0.73.
$$

Scores of 12 and 11 give the same probability. Two equal scores give 0.5. This is a prediction about a reviewer’s choice. We still need to check the arithmetic to establish the answer. (Slides 122–138, [1:06:22](session-2-transcript.md#10622--the-bradleyterry-model))

If a reviewer ranks four answers, we can extract six pairwise comparisons. A model such as **Plackett–Luce** can instead assign a probability to the whole ranking. A margin loss can also use a reviewer’s judgment about how strongly they prefer one response. (Slides 139–155, [1:16:48](session-2-transcript.md#11648--from-rankings-to-comparisons))

## Where does the feedback come from?

### Solve the bat-and-ball puzzle

Let the ball cost $x$. The bat costs $x+100$. Together they cost $x+(x+100)=110$, so $2x=10$ and $x=5$. Check both conditions. The prices ₹105 and ₹5 add to ₹110 and differ by ₹100.

Now imagine an answer that says “The bat costs ₹100. The ball costs ₹5.” The final ball price is correct, but the explanation fails both checks.

| Feedback | What the evaluator checks |
| --- | --- |
| Pairwise preference | Which of two answers a reviewer prefers. |
| Outcome reward | Whether the final ball price matches the verified answer. |
| Process reward | Whether each step is valid, including the price assigned to the bat. |

The outcome verifier could accept ₹5. A process evaluator can flag the incorrect bat price. In the lecture’s outcome model, the same final label is applied to every token during training. That still gives only one judgment about the outcome. (Slides 156–173, [1:24:10](session-2-transcript.md#12410--process-rewards-and-the-bat-and-ball-problem))

An LLM can also judge responses against a rubric. Check its judgments against examples reviewed by people, especially when the criteria are subjective. A judge that rewards confident wording may favor a polished error. [Day 1 on invented facts](../day-01/03-generative-ai.md#when-is-invention-a-mistake)

## Comparing policy updates

| Method | How it uses feedback |
| --- | --- |
| REINFORCE with a baseline | Subtracts a baseline from the return to reduce variance in the gradient estimate. |
| Proximal policy optimization (PPO) | Compares how likely an action is under the new and old policies. It limits the benefit of making a large change in that probability. |
| Group relative policy optimization (GRPO) | Compares rewards within a group of responses to the same prompt. A response can earn a positive advantage by scoring above the group average. |
| Direct preference optimization (DPO) | Uses chosen and rejected responses directly. It compares their probabilities under the current model and a reference model without training a separate reward model. |

### How much should the policy change?

In **PPO**, compare the probability of the same action under the current policy and the old policy that collected the data. Suppose the old probability was 0.20 and the new probability is 0.30. The ratio is $0.30/0.20=1.5$.

For a positive advantage and clipping parameter $\epsilon=0.2$, the objective stops rewarding increases in this ratio beyond 1.2. The probability itself can still exceed 0.24. Clipping changes the training objective. The old policy used for this ratio can change between batches, while the reference model used for the KL penalty stays fixed. (Slides 255–281, [1:46:38](session-2-transcript.md#14638--why-ppo-clips-the-objective)) [PPO paper](https://arxiv.org/abs/1707.06347)

**GRPO** appears in the slides after PPO. Imagine four solutions with rewards 1, 1, 0 and 0. The group mean is 0.5. The first two solutions score above the mean and the others below it. GRPO uses the group to estimate advantages, typically scaling the differences by the group’s standard deviation. (Slides 282–289)

### How does DPO use the same pair directly?

Suppose the reference model gives the chosen answer probability 0.10 and the rejected answer 0.20. The updated model gives them 0.20 and 0.10. The chosen answer became twice as likely, while the rejected answer became half as likely. The relative change in favor of the chosen answer is $2/0.5=4$.

**Direct preference optimization (DPO)** uses this comparison on a log scale. It trains directly on the chosen and rejected responses. The reference probabilities matter because they tell us where the two answers started. (Slides 300–315, [1:50:36](session-2-transcript.md#15036--direct-preference-optimization)) [DPO paper](https://arxiv.org/abs/2305.18290)

**Safety question.** If reviewers consistently reward confident wording, how could a policy score improve while factual accuracy falls? Compare the reward with an independent check of the claims. This connects to [Day 1’s discussion of hallucination](../day-01/03-generative-ai.md).

[Try the exercises](session-2-practice.md) · [Day 5 reinforcement learning and Q-learning](../day-05/01-reinforcement-learning.md) · [Nathan Lambert’s RLHF book](https://rlhfbook.com/) · [Continue to interpretability](03-interpretability.md)
