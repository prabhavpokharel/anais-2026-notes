# January 2 · Session 1 practice

[Study notes](01-reinforcement-learning.md) · [Edited transcript](transcript.md) · [Lecture slides](slides/01-reinforcement-learning.pdf)

Try each question before opening the answer. The first seven work on paper. The last uses the Python example in the notes. The numerical examples extend the lecture.

## 1. Trace a route

Use the grid on slide 37. The robot starts at $(2,0)$ and the diamond is at $(0,3)$. A wall blocks $(1,1)$, and the fire is at $(1,3)$. A blocked move leaves the robot in place.

1. Trace the actions up, right, up, right, right, right.
2. Which action wasted a step? Could you reach the diamond in fewer moves?
3. If each nonterminal move costs 0.04 and the diamond gives +1, what is the undiscounted return?

[Review the grid](01-reinforcement-learning.md#start-with-the-grid)

<details>
<summary>Show the answer</summary>

The positions after the actions are $(1,0)$, $(1,0)$, $(0,0)$, $(0,1)$, $(0,2)$ and $(0,3)$.

The first right move hits the wall. Remove it and the route takes **five moves**. This is shortest because we need two upward moves and three rightward moves.

The original route earns $1-5(0.04)=0.80$. The shorter route earns $1-4(0.04)=0.84$.

</details>

## 2. Choose lunch with epsilon-greedy

You have tried three restaurants. Your ratings out of ten are A with 6 and 8, B with 9 and 9, and C with 4 and 6.

1. Find the average for each restaurant. Which one would exploitation choose?
2. Use $\epsilon=0.3$ and explore by choosing uniformly from all three. What is the probability of visiting each restaurant?
3. Why might you still want to explore?

[Review the restaurant example](transcript.md#exploration-and-exploitation)

<details>
<summary>Show the answer</summary>

The averages are **7, 9 and 5**. Exploitation chooses B.

The random branch contributes $0.3/3=0.1$ to each choice. B also gets the 0.7 greedy probability. The probabilities are **0.1 for A, 0.8 for B and 0.1 for C**.

Two visits per restaurant give limited evidence. A few more visits could change the estimated ranking.

</details>

## 3. Read a stochastic transition

On slide 39, choosing up gives a 0.1 chance of moving left, 0.8 of moving up and 0.1 of moving right. The left square contains fire.

1. What is the chance of moving somewhere other than the intended square?
2. Suppose fire gives −1 and both other outcomes give −0.04. What is the expected immediate reward?
3. If the policy chooses up half the time, what is the probability of choosing up **and** landing in fire?

[Review the transition function](transcript.md#grid-world-and-uncertain-actions)

<details>
<summary>Show the answer</summary>

The chance of a sideways move is $0.1+0.1=0.2$.

The expected reward for choosing up is $0.1(-1)+0.8(-0.04)+0.1(-0.04)=-0.136$.

The joint probability is $0.5(0.1)=0.05$. This counts only cases where the agent chose up. Other actions might also lead to fire.

</details>

## 4. Design a state for a store

A shop has five books on the shelf. A second shop also has five books, but ten more will arrive tomorrow. Both managers must decide whether to place a new order.

1. Why might stock on hand alone be an inadequate state?
2. What information would you add?
3. Suggest an action and a reward that accounts for both sales and unsold stock.

[Review MDPs](01-reinforcement-learning.md#what-belongs-in-a-state)

<details>
<summary>Show the answer</summary>

The shops have the same current stock but different likely stock tomorrow. Record pending orders and arrival times. If demand depends on the day of the week, include that information too.

An action could be ordering 0, 5 or 10 books. One possible reward is sales revenue minus ordering costs and the cost of holding leftover stock. Test whether that rule leads to sensible choices when demand is low and when it is high.

</details>

## 5. Compare two routes

A shortcut gives 4 points immediately and ends. A longer route gives 0, then 0, then 8 points.

1. Calculate the longer route’s return at $\gamma=0.9$ and $\gamma=0.5$.
2. Which route wins in each case?
3. At what discount factor do the routes tie?

[Review discounted rewards](transcript.md#why-discount-future-rewards)

<details>
<summary>Show the answer</summary>

The longer route gives $8\gamma^2$. At 0.9 it gives **6.48**, so it wins. At 0.5 it gives **2**, so the shortcut wins.

Solve $8\gamma^2=4$. The tie occurs at $\gamma=\sqrt{0.5}\approx0.707$. The third reward is two steps beyond the first, so it gets two factors of $\gamma$.

</details>

## 6. Choose a speed for the robot car

Use the warm state on slide 43. Driving slowly gives +1 and leads to cool or warm with equal probability. Driving fast gives −10 and ends the episode in the overheated state.

Suppose the current estimates of the best future returns are 6 for cool and 4 for warm. Use $\gamma=0.9$.

1. Calculate the Bellman target for slow, averaging over both outcomes.
2. Calculate the target for fast.
3. If a policy chooses slow 80% of the time, what is its expected score for this first decision using these targets?

[Review the Bellman equation](01-reinforcement-learning.md#how-does-the-bellman-equation-connect-decisions)

<details>
<summary>Show the answer</summary>

The expected next value for slow is $0.5(6)+0.5(4)=5$. The target is $1+0.9(5)=5.5$.

Fast leads to a terminal state, so the target is **−10**. The weighted score is $0.8(5.5)+0.2(-10)=2.4$. This calculation uses the supplied future estimates after the first action.

</details>

## 7. Update a Q-value twice

A state-action entry starts at 0.4. Use $\alpha=0.5$ and $\gamma=0.9$.

1. The agent receives 0.1 and the best value in the next state is 1.0. Find the target, error and new entry.
2. On a later visit, the same state and action lead to a terminal state with reward −1. Update the entry again.
3. Why is the second target different?

[Review one table update](01-reinforcement-learning.md#update-one-entry-in-a-q-table)

<details>
<summary>Show the answer</summary>

The first target is $0.1+0.9(1)=1$. The error is $1-0.4=0.6$, giving $0.4+0.5(0.6)=0.7$.

The second target is −1. The error is $-1-0.7=-1.7$. The updated entry is $0.7+0.5(-1.7)=-0.15$.

There is no continuation after the terminal reward. A stochastic environment can give different outcomes for the same choice.

</details>

## 8. Train and inspect a policy

Run the [Python grid example](01-reinforcement-learning.md#train-the-robot-in-python). Then set epsilon to zero and run it again from the beginning.

1. How many moves does the learned policy need in the original run?
2. Does the robot still reach the diamond with zero exploration? Inspect the route.
3. If a DQN learned from the same grid, what would it store in replay after entering the diamond from $(0,2)$?

<details>
<summary>Show the answer</summary>

With the original settings the robot takes **five moves**. It goes up twice and right three times.

With zero exploration, the robot still reaches the diamond. It goes right twice, up twice and right once. The negative step cost lowers the value of moves that fail to make progress. Try making the step cost zero as well. With both changes, the robot keeps choosing up at the top-left corner because that action remains tied for the highest value.

For the last transition, store state $(0,2)$, action right, reward +1, next state $(0,3)$ and a terminal flag. The training target is +1 without a future value.

</details>

[Return to the notes](01-reinforcement-learning.md) · [Continue to the world model readings](../pre-reads.md#day-5--reinforcement-learning-and-world-models)
