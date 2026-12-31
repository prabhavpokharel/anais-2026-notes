# Discrete methods for graph generation

Kacper Wyrwal · Day 4, Session 3 · December 31, 2026 · 12:00–12:30

[Lecture slides · 35 PDF pages](slides/03-discrete-graph-generation.pdf) · [Edited transcript](session-3-transcript.md) · [Eight exercises with solutions](session-3-practice.md)

**Can we build a tree one edge at a time and guarantee that it stays valid?** Start with four nodes. The model needs to choose a legal edge, know when to stop and avoid depending on the names we gave the nodes.

[Tree example](#build-a-tree-on-four-nodes) · [Masking](#how-does-masking-work) · [Denoising](#what-can-go-wrong-with-a-clock) · [Kill Matching](#how-does-kill-matching-work) · [Results](#how-do-we-read-the-results)

The small calculations below are study examples. Page numbers count from the PDF cover. From page 17 onward, the printed number is one higher.

## Build a tree on four nodes

A **tree** is a connected graph without cycles. Connected means we can reach any node from any other. A cycle is a route that returns to its starting point without repeating an edge. Here we use simple undirected graphs with no self-loops.

Start with four isolated nodes. Each added edge joins two components, which are groups of mutually reachable nodes.

```text
Start         A    B    C    D
Add AB        A — B    C    D
Add CD        A — B    C — D
Add BC        A — B — C — D
Stop          One connected component, no cycle
```

There are three decisions to make in any construction process. Where do we start? Which action comes next? When can we stop? The lecture compares three ways to answer them. (PDF pages 1–4)

| Method | Start | Next action | Stop |
| --- | --- | --- | --- |
| Autoregressive | Empty construction | Predict from the history of earlier decisions | Learn when to stop |
| Discrete denoising | Noisy graph | Use the current graph and time | Reach the end of the schedule |
| Kill Matching | Initial state such as an empty graph | Use the current state | Sample a learned stop action |

For a simple graph the adjacency matrix contains zeros and ones. A probability of 0.6 for adding an edge describes a choice. After sampling, the edge is either present or absent.

## How does masking work?

A **mask** prevents the model from choosing certain actions. For a tree with a fixed set of nodes, forbid edges whose endpoints are already connected. Allow stopping only when the graph is connected.

Suppose we have added AB and BC. D is still isolated. The model gives the following probabilities to the remaining edges and the stop action.

| Action | Original probability | Reason | After masking |
| --- | ---: | --- | ---: |
| AC | 0.30 | Would close the cycle A–B–C–A | 0 |
| AD | 0.10 | Connects D | 0.20 |
| BD | 0.25 | Connects D | 0.50 |
| CD | 0.15 | Connects D | 0.30 |
| Stop | 0.20 | D is still disconnected | 0 |

The legal actions have total probability $0.10+0.25+0.15=0.50$. Divide each surviving probability by 0.50 to make them sum to one again. This is **renormalization**.

Whichever edge we choose, we now have a tree. Every further edge would create a cycle, so stop is the only legal action. This works because every unfinished forest on these four nodes has an available way to connect components. For other constraints, check whether a legal move could lead to a dead end. (PDF pages 9–10) [Audience questions](session-3-transcript.md#audience-questions-about-masking)

## Why does the order matter?

An **autoregressive** model predicts the next action from the sequence so far. GraphRNN, for example, adds a node and then predicts its connections to earlier nodes. (PDF pages 5–12) [GraphRNN paper](https://proceedings.mlr.press/v80/you18a.html)

Consider two histories.

- Add AB, then BC.
- Add BC, then AB.

The current graph is identical. A history-based model can give different probabilities to the next action. If only the current graph matters, we can share the prediction across both histories.

There is also a separate issue with node names. Suppose a rule always adds the first available edge in alphabetical order. Rename A to D and D to A. The first edge in the original graph, AB, becomes DB. Running the alphabetical rule on the renamed graph would still choose AB.

**Permutation equivariance** means that renaming the inputs also renames the predicted actions. **Invariance** means that a graph-level quantity stays the same. For example, the probability of generating a tree should stay the same when we rename the nodes. [Day 4 Session 1 on symmetry](01-graph-foundation-models.md#why-do-we-need-three-symmetries)

## What can go wrong with a clock?

Discrete denoising starts with noise and learns to clean up node or edge labels. In the lecture’s continuous-time example, the network predicts rates for changes and the clock sets the stopping time. An equivariant network can work with different node orders. (PDF pages 13–19) [DiGress paper](https://arxiv.org/abs/2209.14734)

Look at PDF page 17. The current edges are 1–4 and 2–3.

- Add 4–2 alone and we get the path 1–4–2–3.
- Add 4–3 alone and we get the path 1–4–3–2.
- Add both and we get the cycle 2–3–4–2.

Each addition looks legal when checked against the original state. After the first addition, the second becomes illegal. A sampler that makes several changes together needs to check their combined effect. The clock can also finish while the graph is still disconnected.

## How does Kill Matching work?

In probability, **killing** a process means stopping it. A **Markov chain** chooses the next state using the current state. Kill Matching learns a distribution over actions, including stop, from construction paths. (PDF pages 20–29)

### Choose paths from finished examples

Suppose the training graph has edges AB, BC and CD. Starting with four isolated nodes and adding one edge at a time, every shortest construction uses three additions. There are $3!=6$ orders. If we have no preference, choose each order with probability $1/6$ and then stop.

This is the **maximum-entropy** choice among the six orders. It spreads probability evenly over the available options. The lecture’s result connects the average length of the learned paths to the average length of the training paths.

### Learn the next action

The model multiplies the probabilities of successive actions to obtain the probability of a path, including the final stop. If those probabilities are 0.5, 0.4, 0.8 and 1, the path probability is $0.5(0.4)(0.8)(1)=0.16$.

The loss for this path is $-\log(0.16)\approx1.83$ using natural logarithms. Averaging the negative log probabilities over training paths gives **path cross-entropy**. The logarithm turns a product into a sum, so we can train by adding the losses for individual actions. [Day 1 on scoring a prediction](../day-01/practice.md#6-score-the-event-that-happened)

### Why can the current graph be enough?

Imagine that training paths visit the same partial graph ten times. On six visits the next action is AD, on three it is BD and on one it is CD. The fitted probabilities for this state are 0.6, 0.3 and 0.1. The lecture’s formula uses expected transition counts divided by expected visits. In practice these counts can be estimated from examples.

The result on PDF page 24 concerns the **distribution at stopping**. Under the stated construction, the best current-state chain can recover the target distribution of completed graphs even when the original paths depend on history. It can take different routes to those results. A graph representation that merges states requiring different decisions can lose this property.

Randomizing the training order helps avoid an arbitrary preference. The network still needs to respect node permutations, and the allowed actions must transform consistently when we rename nodes.

## How do we read the results?

PDF page 30 compares Kill Matching with an autoregressive model on QM9. Lower negative log-likelihood (NLL) is better. Fréchet ChemNet Distance (FCD) measures how far the generated and reference collections are apart in a learned representation. Lower is better there too.

| Training molecules | Kill Matching NLL | Autoregressive NLL | Kill Matching FCD | Autoregressive FCD |
| ---: | ---: | ---: | ---: | ---: |
| 1,000 | 13.50 | 16.37 | 0.626 | 2.158 |
| 10,000 | 12.37 | 13.14 | 0.115 | 0.201 |

These are the central values from the slide. The NLL gap is 2.87 with 1,000 molecules and 0.77 with 10,000. The difference is larger in the smaller training set.

PDF page 31 reports 100% validity for the Kill Matching variants on the shown benchmarks. Validity refers to the checks used in the experiment. A model could repeatedly generate the same valid object, so the table also measures uniqueness and novelty. The diagram shows how adding larger pieces can reduce twelve individual steps to three.

**Try the idea outside molecules.** On a fixed graph, choose as many nodes as possible without choosing adjacent nodes. Each time you select a node, mask its neighbors. That preserves the constraint. Whether you end up with the largest possible set depends on your choices. (PDF page 32)

[Try the eight exercises](session-3-practice.md) · [Read the lecture](session-3-transcript.md) · [Review priors from Session 2](02-graph-foundation-models-priors.md) · [Continue to generative modeling](04-generative-modeling.md)
