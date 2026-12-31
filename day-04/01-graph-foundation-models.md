# Graph foundation models through the lens of symmetries

İsmail İlkan Ceylan · Day 4, Session 1 · December 31, 2026

[Lecture slides · 85 pages](slides/01-graph-foundation-models.pdf) · [Edited transcript by slide range](transcript.md) · [Eight exercises with solutions](practice.md)

**Can a model trained on one graph make useful predictions on another?** Imagine training on a network of research papers and testing on a network of people. The new graph may have different measurements, different labels and even different kinds of edges. Which parts of the model can we reuse?

Start with [Day 3’s graph example](../day-03/practice.md#4-reorder-the-graph) if you’re new to graph neural networks (GNNs). The small numerical examples here are for practice. Slide numbers count from the first PDF page.

[What can change?](#what-can-change) · [Three symmetries](#why-do-we-need-three-symmetries) · [Link prediction](#why-does-a-link-need-two-nodes) · [ULTRA](#how-can-a-model-learn-a-new-relation) · [MOTIF](#what-can-a-pair-of-relations-miss) · [Flock](#what-can-a-random-walk-tell-us)

## What can change?

A **foundation model** learns from a broad collection of data and can be adapted to many tasks. The lecture asks a specific question about graphs. How much can change while we keep one set of trained weights?

A graph has **nodes** such as papers or cities and **edges** connecting them. A **feature** describes a node, such as the number of words in a paper. A **label** is a category we want to predict, such as the paper’s subject. A **relation** describes what an edge means, such as “cites” or “capital of”.

Slide 8 gives three examples.

| Dataset | What the model sees | Prediction |
| --- | --- | --- |
| Cora | One citation network with 1,433 features per paper | One of seven subjects for each paper |
| FB15k-237 | A knowledge graph with typed edges | Whether a particular relation connects two entities |
| MUTAG | 188 molecular graphs with seven features per node | One of two classes for each whole graph |

The lecturer calls the list of allowed changes a **change signature**, written $\Delta$. A filled dot means that part may vary. An open dot means it stays fixed in the setting under discussion. (Slides 10–16, 29 and 64–66)

| Setting | Structure | Features | Labels | Relations | Graph type | Task |
| --- | --- | --- | --- | --- | --- | --- |
| Standard GNN in the example | ● | ○ | ○ | ○ | ○ | ○ |
| Triple symmetry GNN for node classification | ● | ● | ● | ○ | ○ | ○ |
| Knowledge graph model for link prediction | ● | ○ | ○ | ● | ○ | ○ |

**Adaptability** means the model can accept the new problem. **Transferability** asks whether learning from the first problem improves predictions on the second. To test that, hold out a graph and compare performance with a baseline that had no access to the first graph. A model can accept a new graph and still perform poorly on it.

*Reading the deck.* Slides 81–83 place the second filled dot under labels. The table follows the spoken explanation and slides 64–66, where the varying vocabulary is the set of relations.

## Why do we need three symmetries?

A **symmetry** tells us what should happen when we describe the same problem in a different order. If the answer stays the same, we call it **invariance**. If the answer moves with the things we rearrange, we call it **equivariance**.

### Start with the neighbors

A node receives messages from its neighbors. Suppose B sends 2 and C sends 5 to A. The sum is 7 whichever message arrives first. If both send 2, the sum is 4 because both messages count. This is why the lecture calls the neighbors a **multiset**, a collection that allows repetitions.

A GNN uses the messages and A’s current state to update A. It repeats the same rule at every node. Reordering the nodes moves the predictions with them. Summing the final representations into one graph score makes that score independent of node order. (Slides 17–28)

### Keep measurements aligned

Imagine two neighboring stations measuring temperature and humidity. Use the same units at both stations.

| Station | Temperature | Humidity |
| --- | ---: | ---: |
| A | 20 | 60 |
| B | 24 | 50 |

The temperature difference from A to B is 4. Swapping the two columns **everywhere** preserves that comparison. Swapping them at B alone makes the first column compare 20 with 50. A model that sorts the two values independently at every node would lose the information needed to tell these cases apart.

A conventional layer with four input features and 16 hidden coordinates uses a $4\times16$ weight matrix. Eight features require eight rows. A fixed two-class output head has the same problem when a third class appears. (Slides 29–40)

### Read the three rules on slide 41

Suppose two nodes have scores for two classes.

| Node | Red | Blue |
| --- | ---: | ---: |
| A | 0.8 | 0.2 |
| B | 0.3 | 0.7 |

- **Node equivariance.** List B first and its row moves to the top.
- **Feature invariance.** Reorder the input measurements consistently at every node. The score table stays the same.
- **Label equivariance.** List blue before red and the two score columns swap.

The slide writes all three rules in one equation. Let $A$ be the adjacency matrix, $X$ the features and $Y$ the known labels. The matrices $P_N$, $P_F$ and $P_L$ reorder nodes, features and labels. The left side runs the model on the reordered inputs. The right side reorders the original scores.

$$
f_\theta(P_N A P_N^\top, P_N X P_F^\top, P_N Y P_L^\top)
= P_N f_\theta(A,X,Y) P_L^\top
$$

Notice that $P_F$ appears only on the input side. There is no feature column in the output.

### How does the model handle more columns?

A **triple symmetry GNN** gives each scalar measurement a vector of fixed width. It does the same for the label entries with a separate shared function. If we have 10 nodes, 4 features, 3 label columns and an internal width of 16, the resulting array has shape $10\times7\times16$. Adding features changes the middle dimension. The learned operations can keep working on vectors of length 16.

Each layer combines two kinds of information.

1. **Within a channel**, compare a node’s temperature with its neighbors’ temperatures.
2. **Across channels**, summarize information from other measurements and labels so that the update can use context.

A shared scoring rule can produce one score for each candidate class. The model uses observed labels as context. Keep the labels you want to predict hidden. (Slides 42–53) [Triple symmetry GNN paper](https://arxiv.org/abs/2506.14291) · [Day 2 on tensor axes](../day-02/01-tensors.md#what-does-each-axis-mean)

## Why does a link need two nodes?

In a **knowledge graph**, a fact is a triple such as $(\text{Kathmandu},\text{capitalOf},\text{Nepal})$. The head is the source, the relation names the connection and the tail is the destination. Link prediction might ask which entity completes $(\text{Kathmandu},\text{capitalOf},\ ?)$.

A relational GNN uses the edge type when it creates a message. A decoder can score a proposed link using the two node vectors and the relation. What if the two candidate destinations have identical vectors?

Consider the undirected path A–B–C–D, with identical initial features. Reversing the path exchanges B and C. A node encoder that respects this symmetry gives B and C equal vectors. A decoder seeing only the vectors for A and B or A and C must give both pairs the same score. Yet B is one step from A and C is two steps away.

A **conditional GNN** marks the source and includes the query relation in the computation. Starting from A, the first round of messages can reach B. The second can reach C. The representation $h_{v\mid u,q}$ describes candidate $v$ relative to source $u$ and query $q$. One run can score every candidate for that source and query. (Slides 54–60) [Conditional message passing](https://arxiv.org/abs/2302.02209)

## How can a model learn a new relation?

A model may recognize the structure of a new geography graph if it already knows the relation types. A graph about people and friendships introduces new types. How can it work without a separate learned vector for every relation name?

**ULTRA** builds a second graph in which the nodes are relation types. This is a **meta-graph**. The edges describe how relations meet. Use the graph from slide 69.

```text
e1 --r--> e3
e1 --s--> e2
e2 --w--> e3
e2 --w--> e4
```

| Interaction | What the two triples share | Example |
| --- | --- | --- |
| Head–head | Both start at the same entity | r and s start at e1 |
| Tail–tail | Both end at the same entity | r and w end at e3 |
| Head–tail | The first starts where the second ends | w starts where s ends at e2 |
| Tail–head | The first ends where the second starts | s ends where w starts at e2 |

The last two rows describe the same meeting in opposite orders. In this construction, one shared entity is enough to record the interaction. The basic graph records its presence even if it occurs many times.

*Reading the arrows.* Slide 70 uses the arrowhead for “head”. The table uses the ULTRA paper’s triple convention, where the head is the source. Follow the start and end of each arrow to translate between the two.

1. Build the meta-graph from the observed triples.
2. Use a GNN to learn representations of relations relative to the query relation.
3. Use those representations in the original graph to compute entity representations and score the candidate links.

Renaming a relation moves its representation and the corresponding predictions with it. The four interaction types still have the same meanings. This is **relation equivariance**. (Slides 61–74) [ULTRA paper](https://arxiv.org/abs/2310.04562)

## What can a pair of relations miss?

A **motif** is a small pattern, such as a path or a star. Imagine two datasets. In the first, the edges form one path.

```text
A --r--> B --s--> C --t--> D
```

In the second, the two shorter paths occur in separate parts of the graph.

```text
A --r--> B --s--> C
E --s--> F --t--> G
```

Both have an r–s meeting and an s–t meeting. Only the first has a continuous r–s–t path. A summary of pairwise meetings cannot tell whether the same s edge participates in both.

**MOTIF** can record the three relations together using a **hyperedge**, a connection that can join more than two nodes. In the lecture’s example, the path $(r_2,r_3,r_1)$ exists and $(r_1,r_3,r_2)$ does not. This breaks a symmetry that the pairwise graph missed. More expressive patterns can be expensive to find. (Slides 75–79) [MOTIF paper](https://proceedings.mlr.press/v267/huang25a.html)

## What can a random walk tell us?

A **random walk** follows a sequence of edges chosen by a sampling rule. **Flock** records each walk with temporary names. Assign numbers to entities and Greek letters to relations in order of first appearance. Reuse a name when the same entity or relation appears again.

```text
A --r--> B --s--> C --r--> A
1 --α--> 2 --β--> 3 --α--> 1
```

The sequence preserves the return to the starting node and the repeated relation. It also works if the graph uses entirely different names. Flock processes each sequence and combines the resulting information for the original entities and relations.

**What changes when we sample?** With exact equivariance, a consistent renaming must give the corresponding output every time. With **equivariance in probability**, the distribution of outputs must transform consistently. Two independent samples can give different answers. We can increase the number or length of walks at inference time to explore more of the graph. (Slides 80–84) [Flock paper](https://arxiv.org/abs/2510.01510)

## How would you test transfer?

Train a model on several graphs and hold out a whole graph for testing. First rename its nodes and relation types consistently, including the query. Check that the scores follow the renaming. For a randomized model, compare results over repeated runs.

Then test predictive accuracy on genuinely new examples. Compare with a simple baseline and report which parts of the problem changed. The first experiment tests symmetry. The second tests whether the model learned something useful for the new graph.

[Try the eight exercises](practice.md) · [Read the lecture](transcript.md) · [Continue to priors](02-graph-foundation-models-priors.md) · [Explore the Day 3 GNN notebook](../day-03/afternoon.md#16001800--gdl-lab)
