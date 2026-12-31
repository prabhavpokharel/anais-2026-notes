# Graph foundation models through the lens of priors

Louis Tichelman · Day 4, Session 2 · December 31, 2026 · 10:30–12:00

[PowerPoint · 84 slides](slides/02-graph-foundation-models-priors.pptx) · [Edited transcript by slide range](session-2-transcript.md) · [Eight exercises with solutions](session-2-practice.md)

Download the PowerPoint and open it in slideshow mode for the animation on slide 71. The numbered references below count each slide in the file.

**A graph has three nodes in a line. The first is red, the last is blue and the middle is unknown. What color should we predict?** The graph gives us evidence. To use it, we need some idea of how the labels were generated.

[Bayesian prediction](#what-is-a-prior) · [PFN training](#how-does-a-model-learn-from-whole-datasets) · [Synthetic data](#how-can-we-generate-a-training-table) · [Attention](#how-does-tabpfn-read-a-table) · [Wander](#how-far-can-a-walk-reach) · [RelAgent](#how-does-relagent-use-a-database)

## What is a prior?

In [Session 1](01-graph-foundation-models.md), we asked what happens when we rename the nodes. A model should give the same predictions for the same nodes after renaming. This session asks how we choose the predictions in the first place.

A **prior** gives probabilities to possible explanations before we see the current example. **Evidence** is the part we observe. The **posterior** gives updated probabilities after we take that evidence into account. The lecture applies this idea to whole datasets. (Slides 1–17)

### Work through a prediction

Here is a small practice example. Imagine a generator that chooses one of two rules for the middle node.

| Rule | Prior probability | Chance of seeing a red first node and a blue last node under this rule | Middle node |
| --- | ---: | ---: | --- |
| A | 0.75 | 0.20 | Red |
| B | 0.25 | 0.60 | Blue |

Multiply each prior by the chance of the evidence under that rule.

- Rule A gives $0.75(0.20)=0.15$.
- Rule B gives $0.25(0.60)=0.15$.

The evidence is three times as likely under B. That cancels A’s threefold advantage in the prior. Divide each result by the total, $0.30$. The posterior gives each rule probability **0.5**, so the middle node has a 50% chance of being red.

The numbers are invented to illustrate Bayes’ rule. Change the prior or the likelihoods and the answer can change. [Day 1’s worked probability example](../day-01/practice.md#3-reverse-a-conditional-probability) · [Lecture discussion](session-2-transcript.md#what-should-the-model-predict)

### What does posterior expectation mean?

Write the observed data as $D$ and the missing value as $Y$. The **posterior predictive distribution** describes possible values of $Y$ given $D$. The **posterior expectation** is their probability-weighted average.

- For a missing edge, use 1 for present and 0 for absent. If the probability of an edge is 0.7, the expectation is $1(0.7)+0(0.3)=0.7$.
- For several classes, give each class its own indicator. The expected indicators are the class probabilities.
- For a numerical target, suppose the possible answers are 10 and 20 with probabilities 0.6 and 0.4. The expected value is $10(0.6)+20(0.4)=14$.

The loss matters. Squared error favors the conditional mean. Cross-entropy favors the conditional class probabilities. A trained model approximates these quantities under the distribution used for training.

## How does a model learn from whole datasets?

A **prior-data fitted network** (PFN) learns to make predictions from examples supplied in its input. This is **in-context learning**. The model can use a new dataset’s visible labels without updating its weights on that dataset. (Slides 18–31) [PFN paper](https://arxiv.org/abs/2112.10510)

| Hours studied | Practice problems solved | Passed? |
| ---: | ---: | --- |
| 1 | 2 | No |
| 3 | 6 | Yes |
| 4 | 8 | Yes |
| 3 | 7 | ? |

One training example is the **entire table**. The first three rows supply context. The final row supplies the question.

1. Sample a complete table from a generator. Keep a copy of the last answer.
2. Hide that answer from the model. This is called **masking**.
3. Ask the model to predict it using the rest of the table.
4. Compare the prediction with the saved answer and update the weights.
5. Repeat with other tables, varying the relationships between columns.

At inference time, the last answer is genuinely unknown. The model can use the three visible examples to infer what matters in this table. A different table might have a different relationship between practice and passing.

## How can we generate a training table?

A **structural causal model** (SCM) specifies how variables are generated. Its arrows point from inputs to the variables they help produce. The graph has no directed cycle, so we can calculate each variable after its inputs. (Slides 32–38)

For a toy table, choose a number of hours $H$ and a noise value $E$. Generate a practice count $P=2H+E$. Set the label to Yes if $P\geq 6$.

| Hours $H$ | Noise $E$ | Problems $P$ | Passed? |
| ---: | ---: | ---: | --- |
| 1 | 0 | 2 | No |
| 3 | 1 | 7 | Yes |
| 3 | −1 | 5 | No |

The model sees hours, problems and the visible labels. The noise can stay hidden. Each row gets a fresh draw, but the rule stays fixed within the table. For another table, we could change the multiplier, the threshold or the dependency graph.

The generator defines the prior. If every generated table uses the same threshold, the model can learn a shortcut that fails on tables with different rules. The lecture’s chemistry question illustrates why domain knowledge matters when choosing which constraints to build in.

### Which comes first, edges or features?

| Generator | First step | Second step |
| --- | --- | --- |
| GraphPFN | Sample the graph structure. | Generate features and labels with some variables influenced by graph neighbors. |
| NodePFN | Generate features and labels as a table. | Sample edges using a rule such as a higher connection probability within a class. |

A friendship network helps explain both choices. Friends may influence each other’s interests. People with shared interests may also become friends. The generator determines which patterns the model gets to practice. (Slides 39–47) [GraphPFN](https://arxiv.org/abs/2509.21489) · [NodePFN](https://arxiv.org/abs/2604.19028)

## How does TabPFN read a table?

An **embedding** is a vector of numbers that represents an input. The simplified TabPFN v2 diagram keeps one vector per cell. That makes it possible to process different numbers of columns with shared operations. (Slides 48–59) [TabPFN v2](https://www.nature.com/articles/s41586-024-08328-6)

Return to the study table. The unknown label can gather information in two ways.

1. **Within a row**, the label cell can use the hours and practice count of that student.
2. **Across rows within a column**, the label cell can attend to known examples. Their label vectors already carry information about their own rows.

After several layers, the model reads the vector for the missing label and produces a prediction. The test row with three hours and seven problems might draw useful evidence from the known row with three hours and six problems.

**GraphPFN adds a third operation.** Think of a node as a row. A feature at one node can gather information from the same feature at its graph neighbors. Attention across rows can also compare nodes that are far apart. On slide 66, nodes 1 and 6 are three edges apart along 1–4–5–6. Two rounds of local message passing cannot carry a signal from 1 to 6. (Slides 60–66) [Student question about attention](session-2-transcript.md#how-graphpfn-uses-the-edges)

## How far can a walk reach?

**Wander** uses a common model for predicting node classes and links. It combines attention over node features with random walks that carry information about graph structure and relations. The sequence processor reads each walk and sends updates back to the nodes and relations it visited. This builds on [Flock from Session 1](01-graph-foundation-models.md#what-can-a-random-walk-tell-us). (Slides 67–71)

The model learned about features on simple graphs and about edge types on knowledge graphs. Slide 73 tests both together. On ConceptNet100k, the mean reciprocal rank rises from 0.258 with edge types alone to 0.334 with both. This metric rewards placing the correct entity near the top of a ranked list. A correct answer in second place contributes $1/2$.

### The five-grid experiment

Each of five disconnected 25 × 25 grids represents one class. Only two nodes per grid have visible labels. That is 10 labels for 3,125 nodes. The test nodes are about 11 steps from a visible label on average.

| Walks used at inference | Test accuracy across all five grids |
| --- | ---: |
| Length 4 | 56.6% |
| Length 8 | 81.3% |
| Length 64 | 96.6% |
| Length 64, keeping only walks that visited a visible label | 100% |

The model weights stayed fixed. A longer walk can reach a more distant label, although it may wander away. Filtering uses the visible context labels. It works particularly well here because every node in a connected component has the same class. The result belongs to this synthetic experiment. (Slides 74–78) [Wander paper](https://arxiv.org/abs/2610.06694)

## How does RelAgent use a database?

**Churn** means a customer stops using a service. Slide 79 asks us to predict churn using three linked tables. A customer ID connects customers to orders. A product ID connects orders to prices.

Take customer C1. The orders table lists P2 and P3. The products table gives prices of €90 and €250. A useful feature might be total spending, **€340** in this example. We can calculate it for every customer by joining the tables and adding the prices for each customer.

RelAgent uses a language model to search for useful SQL queries and a predictive model. It fits candidate models on training examples, checks them on validation examples and uses those results to propose new candidates. Once it selects a solution, the queries and fitted predictor can run on new customers without calling the language model. (Slides 79–84) [RelAgent paper](https://arxiv.org/abs/2605.07840)

**A check for your own project.** If you predict churn on May 10, C1’s May 12 purchase is still in the future. Using it would leak information into the prediction. At that cutoff the recorded spending is €90. Keep the test set separate from the search for a good solution.

[Try the eight exercises](session-2-practice.md) · [Read the lecture](session-2-transcript.md) · [Review graph symmetries](01-graph-foundation-models.md) · [Continue to graph generation](03-discrete-graph-generation.md) · [Try the graph priors lab](lab-graph-foundation-models.md)
