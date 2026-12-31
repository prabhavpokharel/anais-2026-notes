# Day 4 · Session 1 practice

[Study notes](01-graph-foundation-models.md) · [Edited transcript](transcript.md) · [Lecture slides](slides/01-graph-foundation-models.pdf)

Use paper and pencil. The examples are practice problems based on the lecture. Try each one before opening the solution.

## 1. Decide what changed

A model learns to classify papers in a citation network. Each paper has four features and one of two possible subject labels. You test it on a new citation network with eight features per paper and three possible subjects. Both networks use the same kind of directed citation edge.

1. Which parts of the six-part change signature vary?
2. Can an ordinary GNN with a four-feature input layer and a two-class output layer run as it is?
3. If another model accepts the new graph, what would you measure to check for transfer?

[Review the change signature](01-graph-foundation-models.md#what-can-change)

<details>
<summary>Show the answer</summary>

The structure, features and labels vary. The relation vocabulary, graph type and task stay fixed. In the slide order, the signature is **(●, ●, ●, ○, ○, ○)**.

The ordinary GNN expects four input values and produces two scores. Both interfaces would need to change. A model that accepts the new dimensions is adaptable to this setting.

To check transfer, compare predictions on held-out papers with a baseline that did not train on the first network. Give both methods the same information about the new network. Report the difference in accuracy.

</details>

## 2. Reorder the score table

A classifier produces these scores.

| Node | Red | Blue |
| --- | ---: | ---: |
| A | 0.8 | 0.2 |
| B | 0.3 | 0.7 |

You list B before A, swap the two feature columns at every node and list blue before red. What should the new table look like under the three symmetries on slide 41? Which class wins for B?

[Review the three rules](01-graph-foundation-models.md#read-the-three-rules-on-slide-41)

<details>
<summary>Show the answer</summary>

| Node | Blue | Red |
| --- | ---: | ---: |
| B | 0.7 | 0.3 |
| A | 0.2 | 0.8 |

Node equivariance moves B’s row to the top. Feature invariance leaves the scores alone. Label equivariance moves the blue column to the left. **Blue** still wins for B.

</details>

## 3. Why must feature swaps be global?

Two connected nodes have measurements $A=(2,9)$ and $B=(5,7)$. Calculate the sum of the absolute differences between matching measurements.

1. What is the result as written?
2. What happens if you reverse both pairs?
3. What happens if you reverse only B?
4. Why would sorting each pair separately hide the last change?

[Review feature alignment](01-graph-foundation-models.md#keep-measurements-aligned)

<details>
<summary>Show the answer</summary>

The original sum is $|2-5|+|9-7|=3+2=5$. Reversing both pairs gives $|9-7|+|2-5|=5$.

Reversing only B gives $|2-7|+|9-5|=5+4=9$. Now the first value at A is compared with the second measurement at B.

Sorting each pair separately always gives $(2,9)$ and $(5,7)$. It loses the information about which values belong to corresponding measurements.

</details>

## 4. Count the dimensions

A triple symmetry GNN has 12 nodes, four feature columns and two label columns. Each scalar becomes a vector of length 8. The model keeps the feature and label channels together as on slides 43–51.

1. What is the shape of the resulting array in node × channel × internal width order?
2. What if the next graph has 20 nodes, seven features and three labels?
3. Which dimension stays fixed? Why does that help?

[Review the channel-wise update](transcript.md#how-a-triple-symmetry-gnn-works)

<details>
<summary>Show the answer</summary>

The first shape is **12 × 6 × 8** and the second is **20 × 10 × 8**. The channel count is the number of features plus the number of label columns.

The width stays at 8. A learned function that processes each eight-number vector can be reused across all the channels. The model still needs a way to combine information from different channels.

</details>

## 5. Give a link predictor a source

Take the undirected path A–B–C–D. Every node starts with the same feature. A node encoder respects permutations and gives B and C equal vectors.

1. Why must a decoder using only the two endpoint vectors give the same score to A–B and A–C?
2. Mark A with 1 and every other node with 0. Now let each node replace its value with the sum of its neighbors’ previous values. What are the four values after one round? After two?
3. What information did the source marker add?

[Review conditional message passing](01-graph-foundation-models.md#why-does-a-link-need-two-nodes)

<details>
<summary>Show the answer</summary>

Both decoder calls have the same first vector, for A. The second vectors are equal, so the inputs to the decoder are identical.

| Round | A | B | C | D |
| --- | ---: | ---: | ---: | ---: |
| Start | 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 1 | 0 |

B receives the signal after one round. C receives it after two. Marking A lets the computation distinguish candidates by their position relative to A. This simple rule counts walks of a given length.

</details>

## 6. Build a graph of relations

Use the triple convention where a head is the start of an arrow and a tail is the end. Here are four observed facts.

```text
A --r--> B
A --s--> C
B --t--> D
C --t--> D
```

1. What are the nodes in the meta-graph?
2. Classify the interactions for the ordered pairs $(r,s)$, $(r,t)$ and $(t,s)$.
3. Add another copy of the same pattern on four new entities. What changes in a meta-graph that records only the presence of each interaction?

[Review ULTRA](01-graph-foundation-models.md#how-can-a-model-learn-a-new-relation)

<details>
<summary>Show the answer</summary>

The nodes are the three relation types **r, s and t**.

- $(r,s)$ is head–head because both start at A.
- $(r,t)$ is tail–head because r ends at B and t starts there.
- $(t,s)$ is head–tail because t starts at C and s ends there.

The extra copy changes the number of occurrences. It adds no new relation type or interaction, so the presence-only meta-graph stays the same.

</details>

## 7. Find the missing motif

Compare these two graphs.

```text
Graph A
1 --p--> 2 --q--> 3 --r--> 4

Graph B
1 --p--> 2 --q--> 3
4 --q--> 5 --r--> 6
```

1. Which ordered pairs of distinct relations form two-edge paths in each graph?
2. Which three-edge path appears in only one graph?
3. How could a meta-graph keep that extra information?

[Review MOTIF](01-graph-foundation-models.md#what-can-a-pair-of-relations-miss)

<details>
<summary>Show the answer</summary>

Both graphs contain the two-edge paths $(p,q)$ and $(q,r)$. Only **Graph A** contains the continuous path $(p,q,r)$.

In Graph B the two paths use different q edges. A hyperedge recording the ordered triple $(p,q,r)$ distinguishes these examples. A list of the two-edge paths alone leaves out this distinction.

</details>

## 8. Anonymize a walk

Give each new node the next number starting at 1. Give each new relation the next Greek letter starting at α. Reuse the same symbol on a repeat.

```text
Walk A   Kathmandu --r--> Nepal --s--> Asia --t--> Nepal
Walk B   X         --p--> Y     --q--> Z    --w--> Y
Walk C   X         --p--> Y     --q--> Z    --p--> X
```

1. Write the anonymous sequence for each walk.
2. What information survives the renaming?
3. If two independent runs on renamed graphs sample different walks, does that alone violate equivariance in probability?

[Review Flock](01-graph-foundation-models.md#what-can-a-random-walk-tell-us)

<details>
<summary>Show the answer</summary>

```text
A   1 --α--> 2 --β--> 3 --γ--> 2
B   1 --α--> 2 --β--> 3 --γ--> 2
C   1 --α--> 2 --β--> 3 --α--> 1
```

A and B return to their second node and use three distinct relations. C returns to its starting node and repeats the first relation. The sequence preserves these patterns.

Different draws are expected. Equivariance in probability requires the distribution of outcomes to correspond after renaming. Compare many runs with the node and relation names mapped back to the same order.

</details>

[Read the lecture](transcript.md) · [Try the Day 3 random walk example](../day-03/afternoon.md#try-the-three-step-walk-by-hand)
