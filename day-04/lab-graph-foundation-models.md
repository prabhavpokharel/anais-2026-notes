# Graph foundation models lab · Learning across graphs

Day 4 · December 31, 2026 · 16:00–18:00

[Student notebook](labs/gfm_practical.ipynb) · [Open in Colab](https://colab.research.google.com/github/prabhavpokharel/anais-2026-notes/blob/main/day-04/labs/gfm_practical.ipynb) · [Worked solution with saved outputs](labs/gfm_practical_solution.ipynb) · [Open solution in Colab](https://colab.research.google.com/github/prabhavpokharel/anais-2026-notes/blob/main/day-04/labs/gfm_practical_solution.ipynb)

**Does an edge mean two nodes probably share a label?** The answer depends on how the graph was generated. This lab keeps the model architecture fixed and changes the training distribution. It brings together [Session 1 on symmetry](01-graph-foundation-models.md) and [Session 2 on priors](02-graph-foundation-models-priors.md).

## Run the lab

Open the student notebook in Colab and save a copy. Run the two setup cells first. They install PyTorch Geometric and NetworkX and download [the course helper](https://raw.githubusercontent.com/louistichelman/anais-gfm-practical/main/gfm_utils.py) for loading the real datasets. The notebook chooses CUDA when available and otherwise uses the CPU. For a local run, put the helper beside the notebook and install the packages imported in the setup cells.

Complete the three cells marked `TODO` in order. The student notebook already includes the training loop. The solution notebook also asks you to implement that loop, so you can use it as an extra exercise. For a quick check, try a few training steps first. Restore the three 2,000-step runs for the full comparison.

## 1. Work out one prediction by hand

The **stochastic block model** (SBM) assigns labels and then samples edges. The probability of a connection is `p_same` for a pair in the same class and `p_diff` for a pair in different classes. With equally likely classes, the likelihoods of the observed edges and missing edges determine the posterior after normalization.

The first code example has three context nodes with labels `[0, 1, 1]`. The query node is linked to the first two and has no link to the third. Use the lists as written. The comment above them describes a different pattern.

| Candidate class | Edge to 0 | Edge to first 1 | No edge to second 1 | Likelihood |
| --- | ---: | ---: | ---: | ---: |
| 0 | 0.30 | 0.01 | 0.99 | 0.00297 |
| 1 | 0.01 | 0.30 | 0.70 | 0.00210 |

The first two columns contribute the same product in either order. The **absent edge** favors class 0. Divide each likelihood by their sum, 0.00507. The notebook should print about **0.59 for class 0** and **0.41 for class 1**.

## 2. Build the Mini-GFM

For each node and candidate class, the model needs two input flags. One flag says whether the node has that class and its label is visible. The other says whether any label is visible for that node.

| Node status | Input pair |
| --- | --- |
| Visible label matches the candidate | (1, 1) |
| Visible label belongs to another class | (0, 1) |
| Hidden label | (0, 0) |

Stack these flags into an array of shape `[N, C, 2]` for $N$ nodes and $C$ classes. The same weights process every candidate. After renaming the classes, the score columns should move with them. The saved solution reports a maximum error of zero for its example. For a stronger check, change the hidden labels while keeping the class count fixed. The predictions should stay the same.

## 3. Sample a graph

The practical sampler balances the classes and reveals about 20% of each class as context. It samples each unordered pair once. Store both directions of every accepted edge in `edge_index` so that each endpoint receives a message from the other. Check for self-loops and missing reverse edges before training.

## 4. Train three models

Each optimization step draws a fresh graph with 84 nodes and between two and seven classes. The loss uses only the labels hidden by the context mask.

- **Homophilic** graphs favor edges within a class.
- **Heterophilic** graphs favor edges between classes.
- **Mixed** training chooses one of those two regimes for each graph.

The heterophilic run uses a smaller learning rate. Keep that difference in mind when comparing the loss curves.

## 5. Change the test distribution

Compare accuracy and negative log-likelihood (NLL) across 50 new graphs per test setting. Accuracy counts correct choices. NLL also penalizes assigning low probability to the true class. Lower NLL is better.

The table below summarizes the **saved solution run**. Your values can vary.

| Training prior | Homophilic test accuracy | Heterophilic test accuracy |
| --- | ---: | ---: |
| Homophilic | 97.7% | 22.1% |
| Heterophilic | 14.0% | 46.0% |
| Mixed | 96.4% | 33.0% |

Which model would you choose if you knew the graph type? What if you had to use one model for both? The mixed model trades some accuracy on each specialist’s preferred setting for more balanced performance across the two.

## 6. Transfer to real graphs

The notebook evaluates the trained models on Cora, CiteSeer, Texas, Cornell and Wisconsin. It ignores the original node features to isolate the effect of structure and visible labels. Each dataset uses five context selections. This is a custom comparison using the lab’s splits.

The saved run shows the homophilic model leading on both citation networks and the heterophilic model leading on the three WebKB networks. The mixed model has the highest mean accuracy across the five datasets, **53.9%**. Each dataset has equal weight in that average.

**Try a follow-up.** The homophilic model still reaches 48.6% on Texas. Compare a node’s immediate neighbors with the nodes two steps away. Could a two-layer network learn useful patterns even when adjacent nodes often have different labels?

[Review the prior calculation](session-2-practice.md#1-update-a-prior) · [Review label permutations](practice.md#2-reorder-the-score-table) · [Day 3 GNN lab](../day-03/afternoon.md#16001800--gdl-lab)
