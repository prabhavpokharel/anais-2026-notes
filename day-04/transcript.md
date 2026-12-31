# Graph foundation models through the lens of symmetries · Day 4 Session 1

İsmail İlkan Ceylan · ANAIS 2026 · December 31 · 08:30–10:00

[Study notes](01-graph-foundation-models.md) · [Lecture slides](slides/01-graph-foundation-models.pdf) · [Eight exercises](practice.md)

This edited transcript follows the supplied recording text from the opening remarks to the invitation for questions before tea. The source has no timestamps. The headings and PDF page numbers are editorial guides. The wording is paraphrased, with repeated phrases and background interruptions removed. The slides clarify names and technical terms. Questions are condensed where the exchange was fragmented.

## What would a foundation model for graphs look like?

*Slides 1–5*

Thank you to the organizers for inviting me back. This morning we have three talks on foundation models for structured data. I’ll start with graph foundation models through the lens of symmetries. After the break, Louis Tichelman will discuss priors and the question of when knowledge transfers. Kacper Wyrwal will introduce discrete methods for graph generation.

What is a foundation model? The description keeps evolving. A widely used definition from Stanford emphasizes training on broad data and adapting to many downstream tasks. Here we’ll ask how far we can go with a single set of trained weights.

Images have a shared spatial grid. We can break an image into patches of pixels. Language has tokens, often pieces of words, that we can combine into new words. We can use the same vocabulary across many tasks and frame many of them as predicting the next token. Audio has waveforms.

What is the equivalent of a token or a pixel for a graph? What about a table or a relational database? We’ll build on Michael Bronstein’s geometric deep learning lectures from yesterday and ask which assumptions can help us design a generalist model.

## One set of weights for many tasks

*Slides 6–8*

A typical graph learning system starts with a graph. An encoder maps each node to a vector. A decoder, sometimes called the prediction head, uses these vectors to make predictions. We may need a prediction for one node, for a pair of nodes or for the whole graph.

Consider three datasets. Cora has a citation graph with 1,433 features per node. We want to assign each paper to one of seven classes. FB15k-237 has a knowledge graph with different kinds of relations. We want to predict links. MUTAG has 188 graphs with seven-dimensional features. The task is to put each whole graph into one of two classes.

Which collections of graphs should we train on? How do we divide graphs into smaller pieces when there is no natural ordering of nodes? What if the number of output classes changes at inference time? These are challenges even before we ask for a model that works across tasks.

## What can change?

*Slides 9–14*

Poincaré emphasized the relations among objects. In a graph, the names of the nodes can be arbitrary. If two descriptions preserve the connections and other relevant information, they should describe the same object for our purposes.

Let’s be more precise about what we want to change. We might give the model a new graph of the same type. We might change the features, perhaps from 128 to 256 measurements per node. We might change the labels, the relation types, the kind of graph or the downstream task.

I use $\Delta$ to describe these six choices. They tell us what the model must accommodate. From there we can look for an inductive bias, a principle we build into the model, and then an architecture that implements it. There can be several ways to do this.

There is an important distinction. A model may be able to accept a new problem. Whether what it learned will help on that problem is a stronger question. Symmetry alone cannot guarantee transfer.

I’ll discuss two restricted settings. First, homogeneous graphs with changes to structure, features and labels. Then knowledge graphs with changes to structure and relations.

## The familiar case of message passing

*Slides 15–28*

Take a simple, undirected graph with features on its nodes. We initialize each node with its features. For node A, we collect messages from neighbors B and C. We use them and A’s current representation to update A. We repeat this for several layers. The decoder reads the final representations.

The neighbors form a multiset. We can count repeated values without assigning an order to the neighbors. If we reorder the nodes consistently, the representations move with them. This property is called permutation equivariance. When we combine node representations into a single graph prediction using an order-independent readout, we get permutation invariance.

This lets us apply a trained graph neural network to a new graph with a compatible input and output format. Where does it fall short?

## When features and labels change

*Slides 29–41*

Imagine the same graph with four features per node during training and eight during testing. A learned matrix that projects four features into a space of dimension $d$ has shape $4\times d$. We now need eight rows. A similar problem appears when a decoder trained to predict red or blue has to predict dog, cat or fox.

Consider node 4 and its neighbors 2, 5 and 7. We can reorder the nodes and the outputs will follow. A standard GNN can still treat the first feature differently from the second. It can also attach a fixed meaning to each output position.

Could we simply treat each node’s features as a multiset? That would allow us to rearrange the features independently at each node. We would lose the correspondence between measurements made at different nodes. If we exchange the first and third feature, we want to do it everywhere.

For labels, we can learn representations and use the same scoring function for each node and candidate label. If there are five labels, we score five pairs. If there are ten, we score ten. When we reorder the labels, their scores should move with them.

We want three properties together. Node order changes the order of predictions. A shared change in feature order leaves predictions unchanged. Label order changes the order of the scores.

## How a triple symmetry GNN works

*Slides 42–53*

Start with the adjacency matrix, the feature matrix and the partially observed label matrix. We keep feature and label coordinates and add a third dimension. A shared function takes each feature value and turns it into a vector. We do something similar for labels. The model’s learned operations can work on this new, fixed-width dimension.

Now return to node 4. First we update its first feature using the first feature of each neighbor. Then we do the same for the second feature and so on. We call this a channel-wise update.

That alone would give us too little interaction between features. We also summarize the other features and labels using an order-independent aggregation. Each update can use this summary while retaining correspondence across nodes.

**Lecturer.** What do we gain by allowing different feature and label spaces?

**Student.** We can work with different numbers of features.

**Lecturer.** Yes. We can also train on a much wider collection of node classification datasets. If there are shared patterns, this gives the model an opportunity to learn them.

The construction builds on Deep Sets. It targets functions that satisfy all three symmetries. The paper gives details about the conditions for representing this class of functions. [Triple symmetry GNNs](https://arxiv.org/abs/2506.14291)

## What is a relational graph?

*Slides 54–55*

Now consider a knowledge graph. Often we have no features on the nodes. The edges have types. When we collect messages from neighbors, we want the message function to take account of the type of edge it comes through.

**Student.** Is a relational graph just a directed graph without features?

**Lecturer.** It is a directed graph with a relation type on each edge. For example, Alice is a friend of Bob.

**Student.** Are these types numbers? Could we think of them as categorical features?

**Lecturer.** They are categories. You can think of them as categorical edge features. In the earlier example we had features on nodes.

A link prediction question asks whether relation $q$ holds from node $u$ to node $v$. A conventional relational GNN encodes the two nodes separately. The decoder uses both representations to score the proposed link.

## Why encode the source and query together?

*Slides 56–60*

The task concerns a pair, but the encoder describes each node individually. Look at the example with four vertices. With the same initial features, the representations of $v_2$ and $v_3$ can be identical. The decoder then gets the same inputs for the pairs $(v_1,v_2)$ and $(v_1,v_3)$. It has to give them the same score even if their shortest path distances differ.

One possibility is to encode every pair jointly. That becomes expensive because the number of pairs grows quadratically. A useful compromise, inspired by Neural Bellman–Ford Networks, is to condition the representation on a source node and a query.

We write the representation of a candidate $v$ as $h_{v\mid u,q}$. The initialization marks the source and incorporates the query. After message passing, the decoder can score the resulting vector directly. The information about the pair is already in the vector. [Relational and conditional message passing](https://arxiv.org/abs/2302.02209)

## New entities and new relations

*Slides 61–66*

Suppose we train on a graph containing Nairobi, Kenya and Africa. At test time we see Kathmandu, Nepal and Asia. These are new entities, but the relations such as capital of and located in are familiar. A relational GNN can operate in this setting.

Now imagine a graph about people who visit cities, live in cities and have friends. The relation types are new as well. A model with a separate set of learned parameters for each training relation has a problem.

Could two different vocabularies have similar structure? A relation called “provide” might play a similar role to “supply” in a different graph. A triangle involving one relation in one domain might have an analogue in another. We want the option to learn from those similarities.

When we rename entities or relation types consistently, the predictions should follow the renaming. We need both node and relation equivariance.

## ULTRA and the graph of relations

*Slides 67–74*

We learned about nodes by looking at their neighbors. Can we learn about relations by looking at how they interact with other relations?

Make a new graph with one node for each relation type. Two relations can share their starting points, their endpoints or the start of one can coincide with the end of the other. These are four possible interactions. They give us a common vocabulary for the new graph, which we call a meta-graph.

Apply a GNN to the meta-graph. Its node representations now describe relations in the original graph. We can use those representations in a second GNN to encode the original entities. ULTRA uses conditional networks for these two stages.

**Student.** If two relations share an endpoint, should we also include the reverse direction?

**Lecturer.** That depends on the implementation. We often augment the graph with inverse edges.

**Student.** Where is the computational gain if we still have many possible pairs?

**Lecturer.** Once we condition on a source, we can read off predictions for all candidate destinations in parallel. If we need all sources, the overall number of pairs can still be quadratic.

**Student.** Do we need representations of nodes or of edges? Are the two graphs trained separately?

**Lecturer.** We need representations of both entities and relation types. The graphs are separate, but we train the whole system end to end.

**Student.** Does the meta-graph keep track of how many nodes the relations share?

**Lecturer.** The basic construction drops the count. It records whether an interaction exists. There are extensions that include counts.

[ULTRA paper](https://arxiv.org/abs/2310.04562)

## What do pairwise interactions miss?

*Slides 75–79*

We can think of these four interactions as small patterns, or motifs. Why stop at pairs? We might look for paths of length three or for star-shaped patterns.

The example on the slide shows two relations that ULTRA cannot distinguish. Its meta-graph makes them look the same. A longer path can reveal a difference.

The MOTIF framework allows us to choose a set of patterns. A pattern involving three relations can become a hyperedge connecting all three in the meta-graph. We can then follow the same general plan of encoding relations and using them to encode entities.

The theoretical results give a hierarchy of expressive power as we use longer paths or wider stars. There is a practical cost. In our experiments, working with these larger interactions became difficult to scale. [MOTIF and expressive power](https://proceedings.mlr.press/v267/huang25a.html)

## Flock and probabilistic symmetry

*Slides 80–84*

So far we have used exact symmetries. Imagine a graph where swapping the roles of “like” and “dislike” along with a suitable rearrangement of the nodes leaves the structure unchanged. A deterministic equivariant relation encoder must give these two relations the same representation.

Can we preserve the symmetry in probability? Flock uses random walks. We sample walks on a knowledge graph and record them with anonymous names for the nodes and relations. We care about the pattern, including which names repeat.

A sequence processor, such as a gated recurrent unit, processes the walks. We combine the information from the walks to update the representations of entities and relations. This approach uses a sequence model instead of graph message passing.

Because we sample only some walks, individual runs can differ. The symmetry concerns the distribution of the results under renaming. This gives us a different way to handle the limitations of deterministic encoders.

We can change how much work we do at inference time. For a sparse graph, a small number of walks may be enough. We can sample more walks or longer ones for a larger problem. This gives us a way to explore more distant connections. There is a cost, and Flock can be slower than ULTRA. [Flock paper](https://arxiv.org/abs/2510.01510)

## What should we learn from?

*Slide 85*

Start with the change signature. What do we want to vary? Which symmetries should hold? We can use those questions to guide the architecture.

We still need to know which training problems will teach a model to use what it has learned on a new graph. Louis will address that question from a Bayesian perspective, drawing on tabular foundation models.

We have mainly discussed predictive tasks such as node classification and link prediction. Can we also frame these as generation problems? A generative approach could let us produce graphs as well as predict parts of them. Kacper will discuss graph generation.

Thank you. I’m happy to take questions before the tea break.

[Return to the study notes](01-graph-foundation-models.md) · [Practice with solutions](practice.md) · [Continue to Session 2](session-2-transcript.md) · [Day 3 graph neural network lab](../day-03/afternoon.md#16001800--gdl-lab)
