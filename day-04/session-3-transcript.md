# Discrete methods for graph generation · Day 4 Session 3

Kacper Wyrwal · ANAIS 2026 · December 31 · 12:00–12:30

[Study notes](03-discrete-graph-generation.md) · [Lecture slides](slides/03-discrete-graph-generation.pdf) · [Eight exercises](session-3-practice.md)

This edited transcript follows the supplied text from the opening discussion of graph generation through the audience questions. The wording is paraphrased. Background conversation, interruptions and repetitions have been removed. The recording text has no timestamps. References count PDF pages from the cover because the printed numbering skips 17. The headings and links are editorial additions.

## Why is generating a graph difficult?

*PDF pages 1–4*

Many objects can be represented as graphs, including molecules, circuits and neural architectures. Let’s look at how we can generate them with discrete methods.

There are three challenges. First, consider an adjacency matrix. What would half an edge mean? In a simple graph we need a zero or a one for each possible connection.

Second, graphs often have validity constraints. A tree cannot have a cycle. Adding just one edge can make a valid tree invalid. A molecule also has rules governing which bonds are allowed.

Third, we have to assign node IDs to represent a graph on a computer. The graph itself may have no preferred order. We need to think about what should happen if we permute those IDs.

One approach is to work in a continuous space and project the result back to a discrete object. Today I’ll focus on methods that operate directly on discrete states.

Imagine a diagram where each state is a graph. An arrow represents an operation such as adding an edge. We could start with four nodes and no edges. We need to decide where to start, which step to take next and when to stop.

For learning we also need target paths and a loss. Sometimes we have construction recipes. Often we only have the finished objects.

## Autoregressive construction

*PDF pages 5–8*

In language modeling we use the sequence so far to predict the next item. We can apply the same idea to graphs. Start from nothing and let the network choose the next action and whether to stop, based on the history.

In a sentence we have a natural reading order. With graphs, why should we add one edge before another? One solution is to assign an order to the nodes and use it to choose one construction path. We then train the model to predict the next step with cross-entropy. [GraphRNN](https://proceedings.mlr.press/v80/you18a.html)

## How can we keep a tree valid?

*PDF pages 9–10*

Suppose we have a star and we attach a new node with one edge. If we add another edge between that node and a node already connected to it by a path, we create a cycle. We can mask that action so the model cannot select it.

Now imagine building a tree on four nodes. Start with all four nodes and no edges. We also need to prevent the model from stopping too early. A disconnected collection of trees is a forest. We can mask the stop action until the graph is connected.

## What does a fixed order cost?

*PDF pages 11–12*

Imagine generating an edge and then permuting the nodes. Compare that with permuting the nodes first and then generating the edge. If the decoder still follows the same fixed index order, the two operations can give different results.

We can allow multiple orders. But if the model sees the whole history, it can treat two routes to the same graph differently. There is no built-in requirement for the next-step probabilities to agree. The model may spend effort learning differences that we do not need.

## Denoising with a clock

*PDF pages 13–16*

In the denoising approach we start from a noisy graph. A clock runs from zero to one and determines when we stop. The network uses the current graph and the time to decide how to change it.

In a continuous-time formulation we predict a rate for a transition. Over a very small time interval, the probability of that transition is approximately the rate multiplied by the interval length.

The changes can occur in different orders. With a permutation-equivariant network, renaming nodes also renames the corresponding predictions. [DiGress](https://arxiv.org/abs/2209.14734)

## What can go wrong in one time step?

*PDF pages 17–19*

When we sample, we use finite time increments. Several changes may occur within one increment. That can be efficient, but it can also break a constraint.

Look at the tree example. We have two separate edges. Either of two proposed additions would connect the components and give us a tree. If we make both additions together, we create a cycle.

The clock can also run out while the graph is still disconnected. We may have added only two of the three edges needed for a tree on four nodes.

## Kill Matching and the path loss

*PDF pages 20–23*

Can we start from the graph generation problem itself and derive a framework? Our approach is called Kill Matching. In stochastic processes, killing a process means stopping it.

First assume we have examples of construction paths. We want to choose a model and a learning objective that let us recover the distribution of final objects.

We impose four requirements on the loss. The true distribution of paths should uniquely minimize it. We should be able to estimate it by averaging losses over sampled paths. The loss for an individual path should depend only on the probability assigned to that path. It should also be differentiable in that probability.

Under these requirements we get path cross-entropy, up to a positive scaling and an additive constant.

## How much information do we need?

*PDF page 24*

An autoregressive model can use the entire history. The denoising model we discussed uses the current state and time. Can we drop the time as well?

Our result says that the best chain using only the current state can reproduce the distribution of objects at the moment of stopping. We decide where to go and whether to stop using the current graph. This is a killed Markov chain.

If we lose enough information to confuse distinct current states, there are examples where we cannot recover the desired final distribution.

## What if we only have finished graphs?

*PDF pages 25–29*

Now suppose we have a collection of molecules and no construction paths. Sample a final object and then sample a path that reaches it.

The model that minimizes the loss takes the same number of steps on average as the training paths. This gives us a reason to prefer short paths. If we have no reason to prefer one shortest path over another, choose uniformly among them. This maximizes entropy over those choices.

For an edge-by-edge construction, take the edges of the target graph in a random order and then stop. Train by predicting the next step from the current state. During generation, sample an action from the model and repeat until it chooses to stop.

We can recover an autoregressive setting by including the history in the state. Here we use the current graph and avoid fixing a construction order. With the appropriate network symmetry, this gives us equivariance under node permutations.

## What do the experiments show?

*PDF pages 30–33*

On the molecular generation benchmarks, dropping the fixed order and the history helped, particularly when we had less training data. The results on QM9 illustrate this difference.

The reported samples meet the validity checks by construction. We can also reduce the number of calls to the model by adding larger pieces of a molecule in one step. The slide illustrates a construction with twelve individual additions or three larger pieces.

The same idea can apply to other objects that we build step by step. One example is selecting a set of nodes with no two adjacent, aiming for as many nodes as possible.

The references are on PDF pages 34–35. Thank you.

## Audience questions about masking

**Student.** How do you enforce validity at each step?

**Lecturer.** We mask actions that would break the rule. For molecules we can check the allowed bonds and prevent stopping too early. For planar graphs we can check whether a proposed addition would break planarity and reject it if necessary.

**Student.** Some conditions look difficult to express as a mask.

**Lecturer.** Yes. Checking a condition can be expensive. Some properties concern the whole graph, and we might have to pass through a state that lacks the property before we can reach a valid result. The approach is especially natural for constraints we can check as we build.

**Student.** Can you give a concrete example? Is a mask a matrix?

**Lecturer.** Take the tree example. If adding the edge from 5 to 2 would create a cycle, we exclude that action. We can still choose to leave that edge out or stop if the tree is complete. By masking I mean setting the probability of the forbidden action to zero and renormalizing the remaining probabilities.

**Student.** Is this done during training or when we select the training data?

**Lecturer.** You can use masks during training. For the validity guarantee, apply the constraint when sampling at inference time. You could train on different families of graphs and select a constraint for generation.

**Student.** What happens if the model proposes an invalid action?

**Lecturer.** Drop that option and renormalize. In the setting we studied, we can show that the procedure preserves the desired distribution at stopping.

*Study clarification.* The final answer refers to the lecture’s construction assumptions. Applying an arbitrary new mask to an arbitrary model can change the distribution of final graphs.

[Return to the notes](03-discrete-graph-generation.md) · [Practice with solutions](session-3-practice.md) · [Continue to Session 4](session-4-transcript.md)
