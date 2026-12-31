# Graph foundation models through the lens of priors · Day 4 Session 2

Louis Tichelman · ANAIS 2026 · December 31 · 10:30–12:00

[Study notes](02-graph-foundation-models-priors.md) · [PowerPoint slides](slides/02-graph-foundation-models-priors.pptx) · [Eight exercises](session-2-practice.md) · [Session 1](transcript.md)

This edited transcript follows Louis Tichelman’s talk from the opening recap to the closing summary. The supplied text has no timestamps. Slide ranges follow the PowerPoint deck, including successive slides that build a diagram. The wording is paraphrased. Repetitions, background conversation and presentation logistics have been removed. The slides clarify model names and figures. Questions are condensed where the exchange was fragmented.

## What counts as structured data?

*Slides 1–10*

Today we’ll look at graph foundation models through the lens of priors. We’ll also talk about structured data more broadly. A table has a predefined schema. Several related tables can form a relational database. A social network is an example of a graph. In a knowledge graph we have different kinds of relations between entities.

In each case we want to predict a missing piece. That might be a value in a table, a node label or a link of a particular type. We want to do this on a dataset we haven’t seen during training.

The previous lecture focused on architecture. If we rename the nodes, the predictions should follow the renaming. Similarly, if we reorder rows in a table where row order has no meaning, the predictions should stay attached to the same examples.

Today I want to focus on the objective. What should the model predict, which training task should we use and what data should we train on?

## What should the model predict?

*Slides 11–17*

Imagine a graph with some red and some blue labels. A few nodes have no label yet. One reasonable prediction is to continue the pattern of red nodes on the left and blue nodes on the right. But there are other possible completions.

Suppose the complete graph comes from a distribution over graphs. Before looking at this example, that distribution is our prior. The visible graph and labels give us evidence. Conditioning on that evidence gives us a posterior distribution over possible completions.

We want the model to predict the posterior expectation. For a binary label, we can represent red by 1 and blue by 0. The expectation is then the probability of red. For a missing edge, it is the probability that the edge exists under our assumptions. For a numerical cell in a table, we might predict the expected value.

This is one way to understand in-context learning. The model sees part of the dataset and uses it to infer the missing part. We have to make assumptions about which complete datasets are more likely. An arbitrary graph could have been constructed in many ways.

## A dataset becomes a training example

*Slides 18–31*

How do we train a model to make those predictions? Sample a dataset from the prior, hide part of it and ask the model to predict what we hid. With an appropriate loss, the optimal prediction for that training distribution is the quantity we want.

These models are called prior-data fitted networks, or PFNs. At inference time we can give the model a new dataset with some answers visible and others unknown.

Think of ordinary supervised learning. We give a model an input, compare its prediction with a known target and update its weights. Here the input is a dataset with part of it hidden. The target is the hidden part. The same training logic applies.

**Student.** How many datasets do you need?

**Lecturer.** We want a lot of diversity. With a synthetic prior we can generate a fresh dataset at each training step. Hundreds of thousands of steps can give us hundreds of thousands of datasets.

**Student.** Is the collection of examples in the diagram just a batch?

**Lecturer.** Think of each graph as one training example. To predict its missing labels we need to use the labels that are visible on that same graph. We can batch several such examples together, but each contains its own context.

Ideally the prior should reflect the kinds of datasets we will see later. We should still evaluate on new datasets to find out how well the model generalizes. [Prior-data fitted networks](https://arxiv.org/abs/2112.10510)

## Where can we get enough data?

*Slides 32–38*

What would a distribution over real-world graphs look like? We could gather existing graphs. But many graph learning experiments use a relatively small collection of citation networks. If we train on all of them, what will we have left to test generalization?

TabPFN introduced a useful idea for tables. Train on synthetic datasets. To do this we need a way to generate plausible dependencies between columns.

A structural causal model uses a directed graph without cycles. Each node stands for a variable, such as the age of a customer or a preference for a product. An arrow indicates how one variable enters the computation of another. A row of the table is one realization of those variables.

Sample a graph of dependencies and functions for the variables. Draw random noise and pass it through the graph to produce a row. Repeat with fresh noise to obtain the rest of the table. The rows differ, but the generating process stays the same within that table. The model has to infer the dependencies from the examples it sees.

## What can synthetic data capture?

*Discussion of slides 34–38*

**Student.** What about chemistry, where the possible compounds are constrained by the elements involved?

**Lecturer.** We have to understand enough about the process we want to reproduce. We can build known constraints into the generator and randomize the parts that can vary. In biology, for example, it can be difficult to replace real data when the process itself is what we’re trying to learn.

**Student.** Could we train a generative adversarial network on existing tables and use it to generate more data?

**Lecturer.** That is a possibility. You would need examples from the distribution you want to reproduce. A learned generator might help augment a dataset.

**Student.** Where does the randomness come from? Do we use the same functions for every row?

**Lecturer.** We can draw new noise for every row. We use the same underlying process within a dataset and sample a new setup for another dataset. One implementation uses a randomly initialized multilayer perceptron. We can select some of its neurons to represent observed columns. There may be many intermediate variables we never observe.

## Two ways to generate a graph

*Slides 39–47*

For a graph with node features and labels, we want the data-generating process to account for the edges. Here are two approaches.

GraphPFN begins with a graph structure. It then uses a structural causal model to generate features and labels. At selected points in the computation, a variable can also depend on the corresponding variable at neighboring nodes. This introduces message passing into the generator.

NodePFN starts with a table. It generates features and labels and then samples edges. For example, nodes with the same label might have a higher probability of connecting than nodes with different labels.

Think about a social network. People may form connections because they share interests. People may also develop new interests through existing friendships. Both stories are plausible. We still need to understand which assumptions give us useful synthetic graphs.

**Student.** How far can these models generalize to larger problems?

**Lecturer.** There are two kinds of limits. The architecture may impose a maximum number of classes. Separately, a model trained on small graphs may struggle with a much larger graph even if the architecture can accept it.

There are also synthetic generators for relational databases. For knowledge graph foundation models, I’m less familiar with comparable synthetic training approaches. [GraphPFN](https://arxiv.org/abs/2509.21489) · [NodePFN](https://arxiv.org/abs/2604.19028)

## How TabPFN processes a table

*Slides 48–59*

Consider a table with labeled rows and test rows. A simple multilayer perceptron could map each row to one vector. But a fixed input layer expects a particular number of columns. Swapping age and gender could also change its output even though the data describe the same examples.

In the simplified picture of TabPFN v2, we keep an embedding for each cell. We use two kinds of attention. One operates across cells within a row. The other operates across rows within a column, using training rows as context.

**Student.** Why is the context attention useful?

**Lecturer.** Imagine the embedding for an unknown label. Within its row it can gather information about the features. A known label in another row can do the same. Now the unknown label can attend to that example. If the features are similar and the known label is red, that is a clue.

Repeat these operations for several layers. At the end we read the embeddings at the missing labels and turn them into predictions. The cell-based design also lets us add a column and apply the same operations. [TabPFN v2](https://www.nature.com/articles/s41586-024-08328-6)

## How GraphPFN uses the edges

*Slides 60–66*

If we remove the edges from a graph with node features, we have a table with a row per node. GraphPFN keeps an embedding for each node and feature pair. It uses the two attention operations we just discussed and adds a graph operation. Each feature can receive information from the corresponding feature at neighboring nodes.

The target is a node property. In the picture, red and blue circles stand for known classes. The white circles are the nodes whose labels we want to predict. We can also use the approach for regression.

**Student.** Why combine attention across rows with attention along graph edges? Would graph attention alone be enough?

**Lecturer.** Imagine nodes 1 and 6. Their features might be very similar, yet they are far apart in the graph. With only a few rounds of message passing, information from one might never reach the other. Attention across rows can connect them directly. Limited reach is a general issue for message passing.

**Student.** Why is there missing data if we generated the dataset ourselves?

**Lecturer.** We know the answer. We hide it from the model so that we have a target to compare with its prediction.

**Student.** Could we use one embedding per row?

**Lecturer.** Yes, if we design the embedding to respect the relevant permutations. Other tabular models do this. Keeping many embeddings gives us more room for computation, at a cost.

## Wander and a common interface for graphs

*Slides 67–71*

Could we combine node classification, link prediction on simple graphs and link prediction on knowledge graphs in one model? We also want to handle graphs that have both node features and typed edges. We might benefit from transfer between tasks.

For Wander, we use a training distribution that includes simple graphs with features and knowledge graphs. We train on node classification and link prediction.

Recall Flock from the previous lecture. We keep a state for each entity and each relation type. A random walk gives us a sequence. A sequence processor produces an update at each position. We send those updates back to the entities and relations visited.

Wander brings in ideas from TabPFN and GraphPFN. We keep states for node and feature pairs and for possible classes. We use attention within nodes and across nodes. To incorporate the graph structure, we sample walks and process the resulting sequences. This allows us to work with features and relation types together.

The theoretical result concerns the ability to approximate the target prediction under a chosen prior. We still need to test how well the trained model works. [Wander paper](https://arxiv.org/abs/2610.06694)

## What can change at inference time?

*Slides 72–78*

We evaluated the same pretrained model on three tasks. The slides show node classification, link prediction on simple graphs and knowledge graph link prediction.

During training, the model saw node features on simple graphs and typed edges on knowledge graphs. It had never seen both together. At inference time we gave it knowledge graphs with added node features. In the two examples shown, using both kinds of information improved the predictions.

We can also change how we sample walks. Consider a synthetic graph consisting of five disconnected grids. Each grid is 25 × 25 and represents one class. Only two nodes in each grid have visible labels. A test node can be far from the closest label.

With walks of length 4, the predictions are strongest near the labeled nodes. Length 8 gives better results. With length 64, accuracy reaches 96.6% in the experiment. If we keep only the length-64 walks that visit a labeled node, the reported accuracy is 100%.

The model weights are the same throughout. We change the computation to suit the problem. Perhaps a future model could decide for itself when it has gathered enough information.

## RelAgent and customer churn

*Slides 79–83*

Suppose we have a customer table and want to predict who will stop being a customer. The database also contains orders and products. We want to use the information across all the tables.

We could ask a language model for a prediction about each customer. That can be expensive and the answer can vary between runs. Instead, we use the language model to search for a solution that we can apply to many customers.

In the search phase the agent has three kinds of tools. It can explore the database and its schema. It can propose a set of SQL queries that compute features, such as a customer’s age or the total value of purchases last month. It also chooses a predictor, perhaps a regression model or boosted trees.

We fit the predictor on training examples and evaluate it on held-out validation examples. The agent can inspect previous trials and use the results to propose a better solution. At the end we take the solution with the best validation score and use it on the test set.

At prediction time we run the feature queries and the fitted model. We no longer need the language model. We can inspect the queries to understand what features the predictor receives.

The connection to priors is less direct here. The language model has preferences for possible solutions from its own pretraining. We might expect its understanding of table and column names to be especially helpful. In our experiments the approach still worked well when those names were removed. [RelAgent paper](https://arxiv.org/abs/2605.07840)

## Closing summary

*Slide 84*

We can view in-context learning as Bayesian inference. The model uses the visible data and the prior it acquired through training. Structural causal models offer one way to generate synthetic tables, and we can extend that idea to graphs.

Wander shows how one model can work across several tasks. Adjusting the computation at inference time, through random walks or an agent’s search, is a promising direction. Thank you.

[Return to the notes](02-graph-foundation-models-priors.md) · [Practice with solutions](session-2-practice.md) · [Continue to graph generation](session-3-transcript.md)
