# Foundations of reinforcement learning

Dr. Manoj Shakya · Kathmandu University · January 2, 2027 · 08:30–10:00

**Session 1 · Day 5 in the lecture guide · Day 6 counting the hike**

[Lecture slides · 62 pages](slides/01-reinforcement-learning.pdf) · [Edited transcript by slide range](transcript.md) · [Eight exercises with solutions](practice.md)

**A robot can move one square at a time. How can it learn to reach a diamond without being given directions?** We’ll use the grid on slide 37 to follow one decision, calculate its value and train a small agent.

[The grid](#start-with-the-grid) · [Exploration](#when-should-the-agent-try-something-new) · [MDPs](#what-belongs-in-a-state) · [Bellman equation](#how-does-the-bellman-equation-connect-decisions) · [Q-learning](#update-one-entry-in-a-q-table) · [Run the example](#train-the-robot-in-python) · [Deep Q-learning](#why-use-two-networks)

## Start with the grid

**Reinforcement learning (RL)** teaches an agent to make decisions through interaction. In supervised learning, a training example might give the correct move. Here the environment gives feedback about the consequences of a move. A move can cost a point now and still help the agent reach a better outcome later. (Slides 16–25)

The grid has three rows and four columns. We number both from zero for the Python example.

```text
          Column 0    Column 1    Column 2    Column 3
Row 0        .           .           .        Diamond
Row 1        .          Wall         .          Fire
Row 2      Start         .           .           .
```

- **Agent** — the robot’s decision maker.
- **Environment** — the grid and the rules that determine what happens after each action.
- **State** — the robot’s location, initially $(2,0)$.
- **Action** — choose up, down, left or right.
- **Reward** — a number returned after the move. The diamond gives +1 and the fire gives −1.
- **Policy** — the rule for choosing actions in each state. It can assign probabilities to several actions.
- **Episode** — one run from the start until the robot reaches a terminal square or the run is cut short.

The wall blocks movement. For our study example, a blocked move leaves the robot in place. Every nonterminal move costs 0.04 points. This small cost encourages shorter routes. The slide supplies the grid and terminal rewards. The step cost and boundary rule are practice choices.

## When should the agent try something new?

The lecture’s restaurant example is a **multi-armed bandit**. Imagine a limited number of lunches in a new city. Trying a new restaurant is **exploration**. Returning to the one with the highest average rating so far is **exploitation**. You learn about each option from the rewards you observe. In a grid, your choice also changes where you can go next. (Slides 32–36)

With **epsilon-greedy** selection, explore with probability $\epsilon$ by drawing uniformly from the available actions. Otherwise choose an action with the highest estimated value. If $\epsilon=0.2$ and there are four actions with one clear favorite, the chance of choosing that favorite is $0.8+0.2/4=0.85$. Random exploration can select it too.

**Reward hacking** is a different problem. Suppose we reward the robot for moving and forget to reward reaching the diamond. It might circle the grid to collect points. It has learned a way to score well that misses our goal. Check the behavior as well as the score. [Audience discussion](transcript.md#audience-questions) · [Examples of specification gaming](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/)

## What belongs in a state?

A **Markov decision process (MDP)** describes a sequence of decisions using five ingredients. (Slides 37–43)

| Symbol | Meaning | Grid example |
| --- | --- | --- |
| $S$ | Possible states | All traversable squares |
| $A$ | Actions | Four directions at each nonterminal square |
| $P$ | Transition probabilities | Where the robot might land after a move |
| $R$ | Reward rule | +1 for the diamond, −1 for fire, −0.04 otherwise |
| $\gamma$ | Discount factor | 0.9 in our example |

The **Markov property** says that the current state and action provide enough information to predict the distribution of the next state and reward. Earlier history adds nothing once we know them.

In a fixed grid, position can be enough. In CartPole, a pole leaning slightly left might be falling further left or swinging back toward upright. Its angle alone cannot tell us which. Include angular speed, cart position and cart velocity. The two actions choose a force direction even though the state variables are continuous. (Slide 28)

**An action can have several outcomes.** In the smaller grid on slide 39, choosing up leads left with probability 0.1, up with 0.8 and right with 0.1. Those numbers describe the environment. The policy describes how likely the robot is to *choose* up. A model-based method can use known or learned transition rules to plan. Model-free Q-learning updates values using observed outcomes. [RL concepts](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)

## How does the Bellman equation connect decisions?

A **reward** is the feedback from one step. A **return** is the sum of rewards from the current decision onward, with future rewards discounted. The lecture uses $U_t$ on slide 46 and $G_t$ on slide 50 for this quantity.

$$
G_t=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots
$$

With $\gamma=0.9$, the rewards $-1,-1,+10$ give $-1-0.9+0.81(10)=6.2$. The first step costs a point, but the whole route earns a positive return.

**State value** $V^\pi(s)$ is the expected return starting at $s$ and following policy $\pi$. **Action value** $Q^\pi(s,a)$ is the expected return if we first take action $a$ and then follow that policy. [Day 2’s maze example](../day-02/02-alignment.md#what-makes-an-action-better-than-average)

Split the return into the first reward and the rest. The Bellman equation on slide 50 takes the average over actions and outcomes under the policy.

$$
V^\pi(s)=\mathbb E_\pi[R_{t+1}+\gamma V^\pi(S_{t+1})\mid S_t=s]
$$

For the **best achievable action value** on slide 51, choose the highest value in the next state. The star means optimal.

$$
Q^*(s,a)=\mathbb E[R_{t+1}+\gamma\max_{a'}Q^*(S_{t+1},a')\mid S_t=s,A_t=a]
$$

The expectation averages over possible outcomes. A terminal state has no future reward. [Bellman equations and optimal values](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)

## Update one entry in a Q-table

A Q-table has one row per state and one column per action. Q-learning uses one observed transition to revise a single entry. On slide 52, $\alpha$ is the learning rate. It determines how far to move toward the target. The discount $\gamma$ determines how much future rewards count.

Imagine the robot goes up from the start. It receives −0.04 and lands at $(1,0)$. Its current estimate for going up is 0.20. The largest value in the new row is 0.60. Use $\gamma=0.9$ and $\alpha=0.5$.

| Calculation | Result |
| --- | ---: |
| Target $r+\gamma\max Q(s',a')$ | $-0.04+0.9(0.60)=0.50$ |
| Error $\text{target}-Q(s,a)$ | $0.50-0.20=0.30$ |
| New estimate $Q(s,a)+\alpha\,\text{error}$ | $0.20+0.5(0.30)=0.35$ |

A terminal transition uses the reward alone as the target. The update on a single experience estimates the Bellman equation’s expectation over time.

## Train the robot in Python

Copy this example into a Python 3 file or a notebook cell. It uses the standard library. The grid is deterministic so you can trace each update by hand. The timer cuts off long episodes after 50 moves. The evaluation uses the learned policy without exploration.

```python
from random import Random

rng = Random(7)
start, goal, fire, wall = (2, 0), (0, 3), (1, 3), (1, 1)
moves = {"up": (-1, 0), "right": (0, 1), "down": (1, 0), "left": (0, -1)}
states = [(r, c) for r in range(3) for c in range(4) if (r, c) != wall]
q = {s: {a: 0.0 for a in moves} for s in states}

def step(s, action):
    dr, dc = moves[action]
    nxt = (s[0] + dr, s[1] + dc)
    if nxt not in q:
        nxt = s
    reward = 1 if nxt == goal else -1 if nxt == fire else -0.04
    return nxt, reward, nxt in (goal, fire)

def greedy(s):
    return max(q[s], key=q[s].get)

alpha, gamma, epsilon = 0.2, 0.9, 0.2
for episode in range(500):
    state = start
    for _ in range(50):
        action = rng.choice(list(moves)) if rng.random() < epsilon else greedy(state)
        nxt, reward, done = step(state, action)
        future = 0 if done else max(q[nxt].values())
        target = reward + gamma * future
        q[state][action] += alpha * (target - q[state][action])
        if done:
            break
        state = nxt

# Evaluate without exploration or updates.
state = start
route = [state]
for _ in range(12):
    state, reward, done = step(state, greedy(state))
    route.append(state)
    if done:
        break
print(route)
print("Reached the diamond:", state == goal)
```

With the given seed, the robot goes up twice and right three times. It reaches the diamond in five moves. Try changing the step cost or setting $\epsilon=0$. Watch what happens when the initial action values tie. [Practice with the same grid](practice.md#1-trace-a-route)

## Why use two networks?

A large state space can make a table impractical. A **deep Q-network (DQN)** uses a neural network to estimate action values from the state. Slide 54 shows two mechanisms that help it learn.

- **Experience replay** stores transitions. A training batch can reuse earlier experiences. In addition to state, action, reward and next state, record whether the transition ended the episode.
- **The online network** estimates the current Q-values and supplies scores for action selection. Training updates its weights.
- **The target network** supplies the next-state estimate for the training target. Copy the online weights into it periodically. Between copies, the same transition has a stable target.

The target network helps avoid chasing a target that changes with every update. The two networks have different jobs during training. [DQN and experience replay](https://arxiv.org/pdf/1509.06461#page=2)

The lecture closes with inventory decisions. An order may arrive several days after it is placed. If you only record stock on hand, you miss the orders already on their way. Choosing a useful state and reward matters even when the algorithm is powerful. (Slides 55–60)

[Try the eight exercises](practice.md) · [Read the lecture](transcript.md) · [Sutton and Barto’s textbook](https://www.incompleteideas.net/book/bookdraft2018mar21.pdf) · [World model readings](../pre-reads.md#day-5--reinforcement-learning-and-world-models)
