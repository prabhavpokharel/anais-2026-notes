# Day 4 · Session 2 practice

[Study notes](02-graph-foundation-models-priors.md) · [Edited transcript](session-2-transcript.md) · [PowerPoint slides](slides/02-graph-foundation-models-priors.pptx)

Try each question before opening the answer. The probabilities in the first exercises are practice values. The five-grid results and customer records come from the lecture slides.

## 1. Update a prior

Two possible rules generate a graph. Rule A has prior probability 0.8 and makes the hidden node red. Rule B has prior probability 0.2 and makes it blue. The visible labels are twice as likely under B as under A. Specifically, their likelihoods are 0.3 under A and 0.6 under B.

1. Calculate the probability of each rule after seeing the labels.
2. What is the predicted probability of blue?
3. Why can blue become more likely than it was initially and still be the less likely answer?

[Review the worked example](02-graph-foundation-models-priors.md#work-through-a-prediction)

<details>
<summary>Show the answer</summary>

The two weights are $0.8(0.3)=0.24$ and $0.2(0.6)=0.12$. Their sum is 0.36. Divide by the sum to get **$2/3$ for A** and **$1/3$ for B**.

The chance of blue rises from 0.2 to **$1/3$**. The evidence favors B by a factor of two, but A started with four times the prior probability. A still has twice the posterior probability of B.

</details>

## 2. Predict a missing value

A missing number can be 2 with probability 0.25 or 10 with probability 0.75. You must give one prediction and will be scored by squared error.

1. Find the posterior expectation.
2. Compare the expected squared error of predicting the mean with that of predicting 10.
3. If the task were to choose the exact value most likely to occur, what would you choose?

[Review posterior expectation](02-graph-foundation-models-priors.md#what-does-posterior-expectation-mean)

<details>
<summary>Show the answer</summary>

The mean is $0.25(2)+0.75(10)=8$.

Predicting 8 gives $0.25(8-2)^2+0.75(8-10)^2=12$. Predicting 10 gives $0.25(10-2)^2+0.75(10-10)^2=16$.

Choose **8** for squared error and **10** for the highest chance of an exact match. The scoring rule determines which prediction is useful.

</details>

## 3. Make one PFN training example

You generate the following table. You want the model to predict the label of row C using A and B as context.

| Row | Hours | Problems | Passed? |
| --- | ---: | ---: | --- |
| A | 1 | 2 | No |
| B | 4 | 8 | Yes |
| C | 3 | 6 | Yes |

1. What should the model see? What should the loss calculation see?
2. Why would training on row C alone change the problem?
3. At inference time, how can the model use a new table without changing its weights?

[Review PFN training](session-2-transcript.md#a-dataset-becomes-a-training-example)

<details>
<summary>Show the answer</summary>

Show A and B in full. Show C’s features, 3 and 6, with its label masked. Save **Yes** as the target for the loss.

Row C alone gives no examples of how hours and problems relate to passing in this table. A PFN learns to use the other rows as evidence. At inference, give it the new table’s known labels and the query row together in one input.

</details>

## 4. Generate a table with shared rules

Use $P=2H+E$ and mark a row Yes when $P\geq 6$. The pairs $(H,E)$ are $(2,1)$, $(3,0)$ and $(4,-1)$.

1. Calculate the three values of $P$ and their labels.
2. Draw the arrows between hours, noise, problems and the label.
3. For a second table, change the threshold to 7. Which label changes?

[Review the structural causal model](02-graph-foundation-models-priors.md#how-can-we-generate-a-training-table)

<details>
<summary>Show the answer</summary>

The counts are $2(2)+1=5$, $2(3)+0=6$ and $2(4)-1=7$. The labels are **No, Yes, Yes**.

Hours and noise both point to problems. Problems point to the label. The graph is acyclic because following the arrows cannot bring us back to the starting variable.

With a threshold of 7, only the middle label changes. The new labels are **No, No, Yes**. The same row can have a different target in a different dataset.

</details>

## 5. Generate edges from labels

A toy NodePFN-style generator starts with two red nodes and two blue nodes. It independently connects each unordered pair with probability 0.8 if their labels match and 0.1 otherwise. There are no self-loops.

1. How many pairs have matching labels? How many have different labels?
2. What is the expected number of edges?
3. How does the order of generation differ in GraphPFN?

[Compare the two generators](02-graph-foundation-models-priors.md#which-comes-first-edges-or-features)

<details>
<summary>Show the answer</summary>

There is one red pair and one blue pair, giving **two matching pairs**. Each of the two red nodes can connect to either blue node, giving **four mixed pairs**.

The expected edge count is $2(0.8)+4(0.1)=2$. A particular graph can have more or fewer edges.

Here the labels help determine the edges. GraphPFN samples the graph structure first and uses neighbor information when generating features and labels.

</details>

## 6. Follow information across a graph

Use the graph on slide 66. The edges are 1–2, 1–4, 2–3, 2–5, 4–5 and 5–6. Nodes 1–4 have known labels. Node 6 has features similar to node 1.

1. Find a shortest path from 1 to 6.
2. Can node 1’s label reach node 6 in two rounds of local message passing, with one edge per round?
3. How could the table-style attention in GraphPFN help?

[Review the audience question](session-2-transcript.md#how-graphpfn-uses-the-edges)

<details>
<summary>Show the answer</summary>

One shortest path is **1–4–5–6**. Another is 1–2–5–6. Both take three steps, so two rounds cannot carry the signal from 1 to 6.

Attention within a row can combine a node’s features with its label representation. Attention across rows can then let the unknown label at 6 use information from the known example at 1. Similarity is a clue whose reliability depends on the dataset.

</details>

## 7. Interpret the five-grid experiment

Wander sees five disconnected 25 × 25 grids with two visible labels per grid. Each grid has its own class. The test accuracy is 56.6% for walks of length 4 and 96.6% for walks of length 64. Filtering length-64 walks to those that visit a visible label yields 100%.

1. How many nodes are unlabeled?
2. How many percentage points does accuracy gain from length 4 to length 64?
3. Can a walk starting 11 edges from its nearest visible label reach that label in eight steps?
4. Why might filtering be less useful on a graph where neighboring nodes often have different labels?

[Review the experiment](02-graph-foundation-models-priors.md#the-five-grid-experiment)

<details>
<summary>Show the answer</summary>

There are $5(25\times25-2)=3,115$ unlabeled nodes. The gain is $96.6-56.6=40$ percentage points.

An eight-step walk cannot reach a node at distance 11. A longer walk can reach it, but the walk may take a different route.

In this experiment every node in a component has the same class. On a mixed graph, reaching a label may give weak or misleading evidence about the starting node. The reported 100% applies to the particular synthetic task.

</details>

## 8. Build a customer feature without looking ahead

Use the orders from slide 79. The lamp costs €40, the chair €90 and the desk €250.

| Customer | Product | Order date |
| --- | --- | --- |
| C1 | Chair | May 3 |
| C2 | Lamp | May 7 |
| C5 | Desk | May 9 |
| C1 | Desk | May 12 |
| C6 | Chair | May 20 |

You predict churn at the end of May 10. Use total spending through that date as a feature. Assume the table contains all orders up to the cutoff.

1. Calculate the feature for C1, C2, C5 and C6.
2. Why should the later orders be excluded?
3. Which data should the agent use to choose among feature programs? What runs on a new customer after the search?

[Review RelAgent](session-2-transcript.md#relagent-and-customer-churn)

<details>
<summary>Show the answer</summary>

C1 spent **€90**, C2 spent **€40**, C5 spent **€250** and C6 spent **€0** by the cutoff. The May 12 and May 20 orders were unavailable when the prediction was due.

Fit each candidate on training examples and compare candidates on validation examples. Reserve the test set for the final evaluation. For a new customer, execute the selected feature queries and pass their results to the fitted predictor.

</details>

[Review Session 1 on graph symmetries](practice.md) · [Return to Day 4](../README.md#day-4--december-31)
