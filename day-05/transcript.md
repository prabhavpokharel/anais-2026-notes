# Foundations of reinforcement learning · Session 1

Dr. Manoj Shakya · Kathmandu University · ANAIS 2026 · Saturday, January 2, 2027 · 08:30–10:00

[Study notes](01-reinforcement-learning.md) · [Lecture slides](slides/01-reinforcement-learning.pdf) · [Eight exercises](practice.md)

This is Day 5 in the lecture guide and Day 6 counting the January 1 hike. The supplied text covers the introduction through the closing questions. It has no elapsed timestamps, so the headings use PDF page ranges. This reading transcript paraphrases the lecture, removes background conversation and repetition, and condenses audience questions. The slides clarify names, notation and numerical examples. Study clarifications are labeled separately.

## What does it mean to learn by trial and error?

*Slides 1–4*

I’m happy to be here. I work in the Department of Artificial Intelligence at Kathmandu University. The picture shows the central campus in Dhulikhel. I studied there and later worked on reinforcement learning during my PhD. My group now works with students on projects in data science and AI.

You may already know supervised learning from language processing or recommendation systems. You may have used unsupervised learning for clustering. Today we’ll look at a third approach, reinforcement learning, or RL. We’ll focus on the concepts you need to start solving problems.

## Where do we use reinforcement learning?

*Slides 5–12*

Think of AlphaGo. A game requires a strategy, and a machine can learn to play at a very high level. Think about the story of Move 37. The system combined learned predictions with search to choose its moves. [AlphaGo and Move 37](https://deepmind.google/blog/10-years-of-alphago/)

We can also use reinforcement learning for control. How should a system adjust the currents in magnetic coils to control a plasma? How should a robot move? How should a data center manage cooling? These are problems involving decisions over time. [Plasma control example](https://deepmind.google/blog/accelerating-fusion-science-through-learned-plasma-control/)

Another example is using feedback to improve a language model’s responses. There are applications in networking, recommendation, industrial control and research on clinical trial design. My own work started with inventory optimization.

## The ideas we need

*Slides 13–15*

**Lecturer.** What equation lies at the foundation of much of reinforcement learning?

**Student.** The Bellman equation.

**Lecturer.** Yes. We’ll look at what its symbols mean and how it connects to Q-learning. Before applying an algorithm, we need to express the problem as a Markov decision process. We’ll discuss values, exploration, exploitation and deep reinforcement learning.

Richard Sutton and Andrew Barto wrote the textbook I use when teaching this subject. I also learned a great deal from lectures by researchers such as Balaraman Ravindran. [Sutton and Barto’s textbook](https://www.incompleteideas.net/book/bookdraft2018mar21.pdf)

## The agent and its environment

*Slides 16–25*

There are two participants in the basic picture. The agent makes decisions. The environment supplies information about the situation, which we call the state. The agent takes an action. The environment responds with a new state and a reward.

Repeat this interaction over many episodes. The agent learns which actions tend to work well in different states. You may see the agent drawn as a brain or a robot. The same pattern appears in diagrams for games and electricity systems.

Imagine a board with a target. The state might tell us where the agent is. The agent can move left, right, up or down. Whether moving left helps depends on where it is and what lies in that direction.

The reward is a number. Who decides how to calculate it? In a designed environment, we do. For example, we could give −1 for a move, −100 for stepping into fire and +100 for reaching the target. Think carefully about the feedback. The agent learns from the reward we actually provide.

## How do we describe a control problem?

*Slides 26–31*

For a vehicle, actions could include steering, braking or accelerating. Some problems use discrete choices. Others use continuous quantities. The state can also be discrete or continuous.

**Lecturer.** What is the objective in CartPole?

**Student.** Balance the pole.

**Lecturer.** Yes. We have a pole on a movable cart. We need to know the pole’s angle and angular speed, the cart’s position and its horizontal velocity. We can apply a horizontal force to the left or right. The example gives one point for each time step the pole stays upright.

**Student.** Do we discretize the movement? Could we move one meter or one centimeter?

**Lecturer.** The cart’s movement is continuous. How far it moves depends on the situation. In this example the decision is which way to push. The motion that follows depends on the dynamics.

For a walking robot, we might use the angles and positions of the joints and apply torques. We want the robot to stay upright and move forward. In Atari, the input can be pixels, the actions are game controls and the reward comes from changes in score. In Go, we can use the result of the game as the reward.

## The multi-armed bandit

*Slides 32–33*

Imagine three machines. Each has a lever. Pull a lever and you receive a reward. Each machine has its own reward distribution. Initially you don’t know which one gives the highest average reward.

You have a limited number of turns. You might try each machine several times, estimate how well it pays and then use the one that looks best. But trying a machine uses up a turn. How should you divide your time?

The same uncertainty appears in reinforcement learning. At first, the agent may have no idea which movement will give it a good result. It has to learn from experience.

## Exploration and exploitation

*Slides 34–36*

Suppose I arrive in Milan and want to find a good place for lunch. I try one restaurant, then another, then a third. That’s exploration. Once I find that I like the third restaurant best, I can return to it. That’s exploitation.

How long should I keep trying new places? That is a real challenge. An agent that always uses its current favorite may miss a better option.

One method is epsilon-greedy. With probability $\epsilon$ we explore. With probability $1-\epsilon$ we use the best action we know. We can reduce epsilon over time. Other methods include upper confidence bounds and Thompson sampling.

A policy tells the agent how to choose actions. If I want to reach the screen, I might turn left and walk forward. In a grid, the choice depends on the square I’m in.

## Grid world and uncertain actions

*Slides 37–40*

Look at the grid with three rows and four columns. The robot starts in the bottom left. It wants the diamond. There’s a blocked square and a dangerous square.

Now consider a smaller grid. Suppose the robot chooses up. In a deterministic setting, it moves up. In the stochastic example there are three possible outcomes. It can move left into the fire, move up or move right.

The diagram gives the three probabilities as 0.1, 0.8 and 0.1. These are transition probabilities. The transition function describes the possible next states for each state and action.

## A Markov decision process

*Slides 41–43*

To solve a problem with RL, start by translating it into a Markov decision process, or MDP. The current state should contain the information we need to predict the consequences of an action.

We specify five things. There is a set of states, a set of actions, a reward rule, transition probabilities and a discount factor. A board game can have an enormous number of states even when the possible moves are easy to describe.

**Lecturer.** What does $P$ stand for?

**Student.** Transition probability.

**Lecturer.** Exactly. We can use a model of the transitions to plan. Sometimes we don’t have such a table. Q-learning is an example of a model-free method that learns from experience.

Look at the robot car. It can be cool, warm or overheated. Driving fast can give us a larger reward, but if the car is already warm it can overheat. Slow driving can let it cool down. Draw the states and the transitions to understand the problem.

## Why discount future rewards?

*Slides 44–46*

Suppose I need ten or fifteen steps to reach my goal. One step may give me a small negative reward, yet it may help me reach the goal later. I want to consider the rewards along the whole route.

We can give future rewards less weight. A common example is a discount factor of 0.9. Give the first reward full weight, multiply the next one by 0.9 and multiply the third by the square of 0.9.

The resulting sum is the return, also called utility in the diagram.

## How good is a state or an action?

*Slides 47–49*

A state value tells us how good it is to be in a state. An action value tells us how good it is to take a particular action in that state. In both cases we consider the rewards we expect to receive over time.

Suppose one student solves a problem using Q-learning and another uses SARSA. How could we compare their results? Look at the returns the agents achieve. You can also track how returns change as the agents learn.

## Bellman’s equation and Q-learning

*Slides 50–52*

Start with the expected return. We can split it into the immediate reward and the discounted return from the next state. This gives us the Bellman equation.

Suppose I’m in state $s$ and move left. The environment gives me a reward and a new state $s'$. What is the value of that action? For the optimal action-value equation, we use the best action value available in the next state.

Q-learning compares the resulting target with the value we had stored. The difference is an error. We use it to adjust our estimate. The learning rate determines how much of the error we use in the update.

Where do we store the values? Think of a spreadsheet. The rows represent states and the columns represent actions. Each entry is a Q-value.

## From a table to a deep Q-network

*Slides 53–54*

What changes when we use deep learning? We can use a neural network to estimate Q-values. Give it the state and it returns values for the actions. We use those values to choose a move. Deep Q-networks, or DQNs, were used to learn Atari games.

Two important ideas are the target network and experience replay. What does the replay buffer store? Think about what happens when the agent takes a step. We have the state, the action, the reward and the next state. We can store the experience and sample it later for training.

We also keep a second network. At intervals we copy the trained weights and biases into it. This gives us a reference for the learning updates.

*Study clarification.* In standard DQN the online Q-network supplies the action scores for the behavior policy. The target network supplies the next-state estimate for the training target. The replay buffer also needs to distinguish terminal transitions. [DQN update and replay](https://arxiv.org/pdf/1509.06461#page=2)

## Supply chains and open problems

*Slides 55–59*

Reinforcement learning has been applied to inventory decisions. In the newsvendor problem, we choose how much stock to order when demand is uncertain. The Beer Game is a supply chain example. You could just as well imagine ordering books. The slide shows a DQN acting as a retailer.

There are still challenges. A problem can have too many states and actions to handle with a table. Designing a useful reward is difficult, particularly when feedback is sparse or delayed. Real trials can be expensive, so we care about sample efficiency. We also want to understand why a learned system makes a decision.

The algorithm diagram separates model-based methods from model-free methods. Q-learning is in the latter group. Policy optimization, including PPO, is another approach.

## Where should you begin?

*Slides 60–62*

Look for a problem that needs a sequence of decisions. Define the environment and the rewards. Start with a simple instance and implement tabular Q-learning. Once you understand that, move on to DQN.

I’ve used PyTorch in my work. The slides also point to Stable Baselines3 and OpenAI Gym. My students have explored CPU scheduling and software-defined networking. Read Sutton and Barto’s book and try a small problem yourself.

## Audience questions

**Student.** How does reinforcement learning relate to agentic AI?

**Lecturer.** Both can involve a goal. An agentic system might divide the goal into subtasks. The parts could use supervised learning, unsupervised learning or reinforcement learning. RL describes a way to train a system through interaction and feedback.

**Student.** What is the difference between the Q-network and the target network? Could one network learn through backpropagation?

**Lecturer.** Yes, you can train a single network. In the DQN diagram we sample experiences and train the Q-network. Its weights change. We update the second network periodically. We can compare the current estimate with a target calculated using the other network. That comparison enters the loss.

**Student.** How is exploitation different from reward hacking?

**Lecturer.** Exploitation means using what we have learned to select an action. If our Q-values are good, that can work well. With reward hacking, the system may appear to be doing well according to the reward while failing at the intended task.

There is also the problem of incomplete exploration. In one of my early experiments I spent two nights training and had filled less than a fifth of the table. Many possible experiences were still missing.

*Study clarification.* Incomplete exploration can leave estimates inaccurate. Reward hacking can occur even with accurate estimates if the reward favors behavior that misses the intended goal. [Examples of specification gaming](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/)

Thank you. I hope you enjoyed yesterday’s hike.

[Return to the notes](01-reinforcement-learning.md) · [Practice with solutions](practice.md) · [World model readings](../pre-reads.md#day-5--reinforcement-learning-and-world-models)
