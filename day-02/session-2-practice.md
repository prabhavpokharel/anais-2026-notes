# Day 2 · Session 2 practice

[Study notes](02-alignment.md) · [Timestamped transcript](session-2-transcript.md) · [Lecture slides](slides/02-alignment.pdf)

Start with the training stages and the maze. Then use the same ideas to compare language model responses. A calculator helps with the sigmoid in exercise 4.

## 1. Identify the training stage

A team wants a tutoring assistant that explains equations clearly. Match each activity to pretraining, mid-training, supervised fine-tuning or preference optimization.

1. Predict the next token across a large collection of books and websites.
2. Continue training on a curated collection of math problems and worked solutions.
3. Show examples of students asking for hints and tutors giving one hint at a time.
4. Ask reviewers to choose between two hints for the same problem, then train the assistant using their choices.

[Review the training stages](02-alignment.md#from-text-prediction-to-preferences)

<details>
<summary>Show the answer</summary>

1. **Pretraining** builds broad language skills.
2. **Mid-training** focuses the next-token task on selected material.
3. **Supervised fine-tuning** teaches the assistant what a useful response to an instruction looks like.
4. **Preference optimization** uses comparisons to favor one kind of answer over another.

The last two activities are both post-training. The third provides a demonstration. The fourth provides a judgment about alternatives.

</details>

## 2. Choose a route through the maze

A shortcut earns 3 points and ends the game. A longer path earns 0, then 0, then 8 points. Use $G=r_1+\gamma r_2+\gamma^2r_3$.

1. Which path has the higher return when $\gamma=0.9$?
2. What changes when $\gamma=0.5$?
3. Why might an agent that always takes the shortcut fail to discover the other route?

[Review discounted return at 30:57](session-2-transcript.md#3057--reward-return-and-value)

<details>
<summary>Show the answer</summary>

The shortcut gives **3** under either discount factor. With $\gamma=0.9$, the long path gives $0+0+0.9^2(8)=6.48$. With $\gamma=0.5$, it gives $0.5^2(8)=2$. The agent prefers the longer path in the first case and the shortcut in the second.

The first move on the longer path pays nothing. Without exploration the agent may never see the later reward.

</details>

## 3. Calculate value and advantage

At a fork, the policy goes left with probability 0.75 and right with probability 0.25. The expected returns after those choices are 2 and 6.

1. Calculate the state value $V$.
2. Calculate the advantage $Q-V$ for each action.
3. What is the probability-weighted average advantage?

[Review the student question at 38:06](session-2-transcript.md#3530--policy-action-value-and-advantage)

<details>
<summary>Show the answer</summary>

The value is $V=0.75(2)+0.25(6)=3$. The left advantage is $2-3=-1$ and the right advantage is $6-3=3$.

The weighted average is $0.75(-1)+0.25(3)=0$. This happens because we subtracted the policy’s own average from each action value. Left has a positive expected return and a negative advantage.

</details>

## 4. Turn scores into a preference

A reward model scores answer A at 3 and answer B at 1. The Bradley–Terry model gives $P(A\succ B)=1/(1+e^{-(s_A-s_B)})$.

1. Estimate the probability that a reviewer prefers A.
2. What happens if both scores go up by 10?
3. What happens if the scores tie?
4. Does a high predicted preference establish that A is correct?

[Review Bradley–Terry at 1:06:22](session-2-transcript.md#10622--the-bradleyterry-model)

<details>
<summary>Show the answer</summary>

The gap is $3-1=2$. The probability is $1/(1+e^{-2})\approx0.881$, about **88.1%**. Scores of 13 and 11 give the same gap and probability. A tie gives $1/(1+1)=0.5$.

The prediction concerns a reviewer’s preference. To check correctness, compare the answer with evidence or an independent solution.

</details>

## 5. Learn from a ranking

A reviewer ranks four answers in the order A, C, B, D, from best to worst.

1. List all the chosen and rejected pairs.
2. A second reviewer prefers B to C. What does that tell you?
3. What extra information could you ask for if the two answers are close?

[Review rankings at 1:16:48](session-2-transcript.md#11648--from-rankings-to-comparisons)

<details>
<summary>Show the answer</summary>

The six pairs, with the preferred response first, are **(A, C), (A, B), (A, D), (C, B), (C, D), (B, D)**. There are $4(4-1)/2=6$ comparisons in one ranking.

The reviewers disagree on B and C. Preserve both judgments and inspect the criteria they used. Ask how strongly each person prefers their choice and whether they consider the responses tied. A forced choice alone can hide a small difference.

</details>

## 6. Check the answer and the steps

A bat and a ball cost ₹110 altogether. The bat costs ₹100 more than the ball. A model writes the following solution.

1. Let the ball cost $x$ and the bat cost $x+100$.
2. So $2x+100=110$.
3. Subtract 100 to get $2x=20$.
4. Therefore $x=5$.

What would a verifier checking only the final ball price report? Which steps should a process evaluator flag? Repair the solution.

[Review the audience question at 1:26:33](session-2-transcript.md#12410--process-rewards-and-the-bat-and-ball-problem)

<details>
<summary>Show the answer</summary>

The final price **₹5** passes the outcome check. Steps 1 and 2 are valid. Step 3 subtracts incorrectly, since $110-100=10$. Step 4 does not follow from step 3, since $20/2=10$.

The repaired solution is $2x=10$, then $x=5$. The bat costs ₹105. Check both conditions with $105+5=110$ and $105-5=100$.

</details>

## 7. See what PPO clips

A sampled action had probability 0.20 under the old policy. Its advantage is +2. The clipping parameter is $\epsilon=0.2$. For this positive advantage, compare the ordinary contribution $rA$ with the clipped contribution $\min(r,1+\epsilon)A$, where $r$ is the new probability divided by the old probability.

1. Calculate both contributions when the new probability is 0.22.
2. Repeat for 0.30.
3. Does clipping force the new probability to stay at or below 0.24?

[Review PPO at 1:46:38](session-2-transcript.md#14638--why-ppo-clips-the-objective)

<details>
<summary>Show the answer</summary>

At 0.22 the ratio is $0.22/0.20=1.1$. Both contributions are $1.1(2)=2.2$.

At 0.30 the ratio is 1.5. The ordinary contribution is $1.5(2)=3$. The clipped contribution is $1.2(2)=2.4$.

The objective stops rewarding further increases for this example beyond the threshold. Other examples and shared parameters can still change the probability. Clipping does not impose a hard limit on it.

</details>

## 8. Compare a policy with its reference

Two answers have the following probabilities for the same prompt. Other possible answers account for the remaining probability.

| Answer | Reference policy | New policy |
| --- | ---: | ---: |
| Chosen | 0.10 | 0.15 |
| Rejected | 0.20 | 0.10 |

1. By what factor did each answer’s probability change?
2. Divide the chosen factor by the rejected factor. What does this tell you about the direction of the preference update?
3. What training inputs does DPO need here? What additional component would the lecture’s RLHF pipeline train?

[Review DPO at 1:50:36](session-2-transcript.md#15036--direct-preference-optimization)

<details>
<summary>Show the answer</summary>

The chosen answer’s factor is $0.15/0.10=1.5$. The rejected answer’s factor is $0.10/0.20=0.5$. Their ratio is $1.5/0.5=3$. The odds in favor of the chosen answer have tripled relative to the reference. The corresponding log difference is $\log(3)>0$.

DPO uses the prompt, the labeled pair and the probabilities under the current and reference policies. The lecture’s RLHF pipeline also trains a separate reward model and uses its scores to guide reinforcement learning.

</details>

[Continue to interpretability](03-interpretability.md) · [Review Day 1’s discussion of hallucination](../day-01/03-generative-ai.md#when-is-invention-a-mistake)
