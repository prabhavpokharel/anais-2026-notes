# Day 4 · Session 3 practice

[Study notes](03-discrete-graph-generation.md) · [Edited transcript](session-3-transcript.md) · [Lecture slides](slides/03-discrete-graph-generation.pdf)

Draw the graphs on paper. Unless stated otherwise, use simple undirected graphs and assume each action adds one edge. The examples are for practice.

## 1. Count the choices

Four nodes A, B, C and D start with no edges.

1. How many different edges can you add?
2. Why does the adjacency matrix have twice that many off-diagonal entries?
3. How many additions does it take to build a tree if each addition joins two separate components?

[Review the four-node example](03-discrete-graph-generation.md#build-a-tree-on-four-nodes)

<details>
<summary>Show the answer</summary>

The six possible edges are **AB, AC, AD, BC, BD and CD**. An undirected edge appears twice in the matrix, once in each direction. There are 12 off-diagonal entries.

Each legal addition reduces the number of components by one. Going from four components to one takes **three** additions.

</details>

## 2. Mask the actions

The graph has edges AB and BC. The model proposes AC with probability 0.4, AD with 0.1, BD with 0.2, CD with 0.1 and stop with 0.2.

1. Which actions should you forbid if you want a tree on all four nodes?
2. What probabilities remain after renormalization?
3. If you choose BD, what is the only legal next action?

[Review masking](03-discrete-graph-generation.md#how-does-masking-work)

<details>
<summary>Show the answer</summary>

Forbid AC because it creates a cycle. Forbid stop because D is still isolated. The remaining mass is $0.1+0.2+0.1=0.4$.

The new probabilities are **AD 0.25, BD 0.50 and CD 0.25**. After BD, all four nodes are connected and any additional edge would make a cycle. The only legal action is **stop**.

</details>

## 3. Test a fixed order

A generator starts with three isolated nodes and always selects the first possible edge in the order AB, AC, BC. Rename A to C and C to A.

1. What is the first edge if you generate and then rename?
2. What is the first edge if you rename and then run the same rule?
3. Would uniform sampling over the three edges respect this renaming in distribution?

[Review the ordering problem](session-3-transcript.md#what-does-a-fixed-order-cost)

<details>
<summary>Show the answer</summary>

The first edge AB becomes **CB**, which is the same undirected edge as BC. If we rename first, the fixed rule still selects **AB**. The rule fails the equivariance test.

Uniform sampling assigns $1/3$ to every edge. Renaming permutes the three possibilities and preserves the distribution. Two independent draws can still differ.

</details>

## 4. Check two changes together

The current graph has edges 1–4 and 2–3. A denoising sampler proposes 4–2 and 4–3 in the same time interval.

1. Does either proposal alone produce a tree?
2. What happens if both are accepted?
3. How can you prevent this error while still allowing either proposal?

[Review PDF page 17](session-3-transcript.md#what-can-go-wrong-in-one-time-step)

<details>
<summary>Show the answer</summary>

Either edge alone joins the two components without creating a cycle. Together they form the cycle **2–3–4–2**.

Choose one edge, update the graph and check the second against the updated state. Its endpoints are now connected, so the second action must be rejected. You can also check the entire proposed group before accepting it.

</details>

## 5. Sample a shortest path

A target graph has edges AB, BC and CD. Start with four isolated nodes. Choose a shortest edge-addition sequence uniformly and then stop.

1. How many sequences are possible?
2. What is the probability that BC comes first?
3. Given that BC came first, what is the probability that CD comes next?
4. What is the probability of the complete order BC, CD, AB?

[Review path selection](03-discrete-graph-generation.md#choose-paths-from-finished-examples)

<details>
<summary>Show the answer</summary>

There are $3\times2\times1=6$ orders. Two start with BC, so the first probability is $2/6=1/3$. With BC chosen, either remaining edge is equally likely. The chance of CD next is $1/2$.

The last addition and stop are forced. The path probability is $(1/3)(1/2)(1)(1)=1/6$.

</details>

## 6. Learn when to stop

A model sees a partial graph 20 times across its training paths. It stops there five times, adds AC nine times and adds BC six times. All three actions are allowed in this task.

1. Estimate the probabilities of the three actions using the visit counts.
2. A particular path reaches this state with probability 0.4 and then stops. What probability does the model assign to that complete path?
3. Calculate the negative log probability using natural logs.

[Review the current-state rule](03-discrete-graph-generation.md#why-can-the-current-graph-be-enough)

<details>
<summary>Show the answer</summary>

Divide by 20. The probabilities are **stop 0.25, AC 0.45 and BC 0.30**.

The probability of the specified path including stop is $0.4(0.25)=0.10$. The loss is $-\log(0.10)\approx2.30$. Stopping is part of the path, so leaving it out would give the wrong probability.

</details>

## 7. Read a benchmark

On PDF page 30, the QM9 negative log-likelihoods for Kill Matching and the autoregressive baseline are 13.50 and 16.37 with 1,000 training molecules. With 10,000 molecules they are 12.37 and 13.14. Lower is better.

1. Calculate the gap at each training size.
2. Which setting shows a larger advantage for Kill Matching?
3. If a model generates the same valid molecule 100 times, what are the validity and uniqueness rates when uniqueness counts distinct samples divided by valid samples?

[Review the results](03-discrete-graph-generation.md#how-do-we-read-the-results)

<details>
<summary>Show the answer</summary>

The gaps are $16.37-13.50=2.87$ and $13.14-12.37=0.77$. Kill Matching has the larger advantage at **1,000 training molecules** in this comparison.

All 100 samples are valid, giving **100% validity**. There is one distinct sample among 100 valid samples, giving **1% uniqueness**. The two metrics answer different questions.

</details>

## 8. Choose a large independent set

A graph is a path A–B–C–D–E. Choose nodes so that no two chosen nodes are adjacent. Each choice rules out its neighbors.

1. What happens if you choose B and then D?
2. Can you choose a larger valid set?
3. Why does masking alone fail to guarantee the largest set?

[Review the application on PDF page 32](03-discrete-graph-generation.md#how-do-we-read-the-results)

<details>
<summary>Show the answer</summary>

Choosing B rules out A and C. Choosing D also rules out E. The set **{B, D}** is valid and cannot be extended.

The set **{A, C, E}** has three nodes. It is largest because we can choose at most one node from each adjacent pair A–B and C–D, plus E.

A mask keeps every choice legal. It cannot undo an early legal choice that leaves fewer options later. A set that cannot be extended is called *maximal*. A largest set is called *maximum*.

</details>

[Review graph symmetries](01-graph-foundation-models.md) · [Return to Day 4](../README.md#day-4--december-31)
