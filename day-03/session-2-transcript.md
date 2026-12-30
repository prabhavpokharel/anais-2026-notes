# Geometric deep learning · Session 2 edited transcript

Michael Bronstein · ANAIS 2026 · December 30 · 10:30–12:30

[Session 1 transcript](transcript.md) · [Study notes](01-geometric-deep-learning.md#b--from-tokens-to-diffusion) · [Slides](slides/01-geometric-deep-learning.pdf) · [Exercises](session-2-practice.md)

This reading transcript follows the lecture from graph isomorphism through the final discussion. It condenses repeated explanations and removes background conversations, room logistics and unrelated asides. The wording is paraphrased, with terminology checked against the slides. Speaker labels in the supplied text change during the lecture. The discussion sections preserve the substance of the exchanges without assigning names to individual questions. The headings and slide references are editorial additions.

## Which graphs can a network distinguish?

*Slides 157–165*

With message passing, we are interested in the expressive power of graph neural networks. For simplicity, let’s consider graph classification. Can the neural network tell whether two graphs are the same?

We need a definition of “the same” for structured objects. Two graphs are **isomorphic** if we can get from one to the other by renaming or reordering the nodes. There has to be a one-to-one correspondence that preserves the edges.

Is this correspondence unique? A graph can have internal symmetries, called automorphisms. There may be several different ways to match up the nodes while preserving all the connections.

Why are we interested in graph isomorphism? Think about universal approximation. We want to represent functions of a graph that are invariant to the ordering of its nodes. Suppose two different graphs always get the same representation. We can never use that representation to compute a function that assigns them different values.

There are technical assumptions in the result on the slide, including the restriction on node features. Continuous features require more care. Under the assumptions, the ability to distinguish non-isomorphic graphs is tied to the ability to represent arbitrary permutation-invariant functions.

Imagine the collection of all graphs. Color every graph that is a renumbering of the same graph with the same color. A message-passing architecture gives those graphs the same representation by construction. The difficult direction is the converse. Two graphs with different structures may also receive the same representation. Which distinctions does the architecture miss?

## Why chemists needed a graph test

*Slides 166–171*

The word *graph* in this sense has a connection to chemistry. A chemical formula gives the composition of a molecule. How many carbon atoms are there? How many hydrogen atoms? To describe the structure, we also need to know how the atoms are connected. Think of Kekulé’s description of the benzene ring.

Chemistry had very large collections of data before digital computers. If you wanted to patent a new compound, you needed to know whether someone had already described it. People used punched cards and had to find ways to represent a graph as a sequence of symbols. This is part of the history of molecular fingerprints.

The chemist G. Vlăduţ posed a question about recognizing structural similarity. Boris Weisfeiler and Andrei Leman credited him with the problem in their 1968 paper. This was very early in the development of computational complexity. The question of how efficiently we can test graph isomorphism has a long history of its own.

## Refining the colors

*Slides 172–183*

What does the Weisfeiler–Leman test do? Start with every node the same color. By color we mean a discrete label, such as a number.

Look at the neighborhoods in the diagram. We have nodes with three neighbors and nodes with two. Use an injective rule, one that gives different results for different inputs. Assign yellow to the nodes with three neighbors and green to the nodes with two.

Now repeat. How many types of neighborhoods are there?

- A green node with one yellow and one green neighbor becomes gray.
- A green node with two yellow neighbors becomes violet.
- A yellow node with two green neighbors and one yellow neighbor becomes orange.

We keep refining until the groups of nodes stop splitting. Count how many nodes have each color. The histogram is a description of the graph’s structure.

If two graphs give different color distributions under the same refinement rule, they are non-isomorphic. What if the distributions agree? We may still have no answer.

Look at the example where one graph has two cycles and the other has one. Every node in both graphs has exactly two neighbors. If you follow the neighbors of the neighbors and unfold what each node sees into a tree, the trees look the same. The test cannot tell the graphs apart.

We could introduce extra information, even random features. Random initial colors can help distinguish graphs, but a particular random assignment may not be reproducible. Some methods recover permutation invariance in expectation over the randomness.

More generally, take two graphs with the same number of nodes and the same degree at every node. One can have a square and the other can lack it. With uniform initial labels, the basic test misses the difference. The irony is that the problem came from chemistry, where different arrangements of cycles can correspond to very different molecules.

Why does this test matter for graph neural networks? It does something very similar to message passing. It updates a node from its own color and the multiset of colors in its neighborhood. A message-passing network also collects information from its neighbors in an order-independent way and updates the node.

The message function and aggregation rule determine what the network can distinguish. Ordinary message passing is bounded by the one-dimensional Weisfeiler–Leman test. Under suitable assumptions, injective aggregation and updates let it match that test. A sum of suitably encoded features can help retain multiplicities. The assumptions about the feature space matter here.

## Changing what the graph lets us see

*Slides 184–188*

There is a hierarchy of more expressive tests, called the $k$-WL hierarchy. We can construct networks related to these tests. Their computational and memory costs can make them difficult to use in practice.

There is another problem. Imagine sending information from a node to a distant node. On the way, the message mixes with information from many other nodes. How much of the original signal arrives?

We can measure this by perturbing a feature at one node and looking at how much the output at another node changes after several layers. The derivative gives a measure of sensitivity. We can relate this sensitivity to graph structure, including a discrete notion of curvature. Certain negatively curved edges can act as bottlenecks.

One possibility is to change the graph used for communication. Add or remove selected edges to ease the bottleneck. This is called **graph rewiring**. The original graph describes the problem, while the graph used to compute the answer can be different.

There are other ways to add structure. Give nodes positional information. Work with subgraphs. Add higher-dimensional structures such as faces to a collection of nodes and edges. A geometric graph can carry coordinates. A grid comes with an order for its neighbors.

At the other extreme, we can disregard connectivity and work with a set, as in DeepSets or PointNet. Or allow communication between every pair of nodes. This brings us to transformers.

## A transformer as a graph neural network

*Slides 189–197*

Think of the tokens of a sentence as nodes in a complete graph. If we simply average the features of every node, each node receives the same information. Attention lets us use a different weighted combination for each receiving node.

The weights depend on the features. We can think of them as a learned adjacency matrix. The task determines what information should travel from one node to another. Some tasks require information from distant nodes. Others can use the original graph’s local connections.

Why did transformers become so prominent? Think back to the hardware lottery. The main operations in attention are two dense matrix multiplications. They map well to GPUs when the computation fits in memory.

In a graph convolution $AXW$, the multiplication $AX$ often uses a sparse adjacency matrix. Whether sparse or dense computation is faster depends on the hardware and the amount of sparsity. Dense matrix operations can be very efficient even when many entries are zero.

Now consider the sentences “Dog bites man” and “Man bites dog.” The words are the same, but the meaning changes. One might make the news. If we treat the words as an unordered collection, we lose the distinction.

The complete graph has permutation symmetry. How can we introduce the order we need? One way is to attach extra features to each token. The original transformer used sines and cosines. Rotary position embeddings use rotations in the feature space. Another way is to change the graph of allowed interactions. A causal mask allows a token to use the context up to its current position.

We chose an architecture that maps well to the hardware. We then had to supply the structure that makes it appropriate for language.

## When a node has a position in space

*Slides 198–212*

A geometric graph has two kinds of transformations to consider. We can reorder the nodes, and we can change the positions of the atoms in space.

In a standard graph network each node may have many feature channels. Each channel can represent a scalar. Now add three-dimensional coordinates. We may also have velocities or forces. We need to take the different types of features seriously.

What is a vector? We often draw it as an arrow or write it as an array of numbers. A vector space gives us addition and multiplication by a scalar. To express a vector in coordinates, we choose a basis. An inner product adds a way to measure lengths and angles.

A physicist asks how the object transforms. Rotate a molecule. Oxygen remains oxygen. Its position and the direction of a force on it transform with the rotation. Translate the molecule and every position shifts by the same amount. The force vectors do not pick up that translation.

We can remove the effect of translation by centering the coordinates. In chemistry, we often need to distinguish reflections because of chirality, the handedness of a molecule.

Suppose we want to predict the potential energy of a molecule. We want the same prediction after a rigid motion or a renumbering of atoms. A vector output, such as a force, should rotate appropriately. A sum over neighbors handles their ordering. The message function must also respect the way the geometric features transform.

## How much geometry survives a message?

*Slides 213–232*

We can organize geometric networks by the kinds of features they use and the number of bodies involved in an interaction. A pair of points gives a distance. Three points let us form an angle.

One way to work with coordinates is to compute distances and use the resulting scalars in ordinary message passing. This gives invariance to global translations and rotations. We can also use angles, as in DimeNet.

Now ask the same question we asked about graph isomorphism. Can we distinguish two different arrangements? What does the network actually see? It sees atom types, distances and angles in its local neighborhoods. Sometimes those local descriptions agree even when the arrangements are different.

This is the Picasso phenomenon from the first session. Making each piece invariant separately can destroy the relationships between pieces. The chair and boat example in the slides illustrates what can be lost when the network uses only these local scalar features.

One solution is to keep separate messages for scalars and vectors. Atom types are scalar features. Forces and relative positions are vector features. We need to choose the operations carefully. Applying ReLU independently to the coordinates of a vector generally breaks rotation equivariance.

We can multiply a vector by a scalar. We can take the inner product of two vectors to obtain a scalar. We can also form tensor products and work with higher-order features.

Think about an image intensity, a magnetic field and an ellipsoid describing diffusion in tissue. They give examples of different transformation rules. A second-order tensor represented by a matrix $T$ transforms under rotation as $RTR^\top$. Tensor field networks and architectures such as MACE use these kinds of features.

## Discussion · Position in a sentence and position in a graph

In language, the order of tokens matters. In a molecule, the order in which we write down the atoms is arbitrary. We still care about their spatial arrangement.

For a graph, positional information can describe the structure around a node. If the basic WL test misses cycles, we can supply a cycle count. We can also use information from random walks, such as how long it takes to return to a node. The eigenvectors of a graph Laplacian play a role analogous to sinusoids on a grid.

How much does the choice of symmetry affect performance? It depends on the task. In molecular problems, the information carried by vector features can be important. Some transformations can be learned from examples obtained by rotating the data. Learning arbitrary permutations from examples can be much harder.

## A graph network as a system that evolves

*Slides 233–238*

In the afternoon you will hear about diffusion geometry. The way heat spreads across a surface or a graph depends on the geometry. By studying the propagation, we can learn something about the underlying domain.

For now, imagine every node as a particle in feature space. The row of the feature matrix corresponding to that node gives the coordinates of the particle. As we apply the network, the particles move along trajectories.

Write the feature matrix as $X(t)$. Its time derivative describes how fast the features change. The graph tells us which particles interact. We can sample the evolution at time $t$, then $t+\tau$, and so on. Think of these samples as layers of the network.

What kind of evolution should we consider? A simple example is diffusion. Newton’s law of cooling says that the rate at which a hot object loses heat depends on the difference between its temperature and that of its surroundings.

Put a temperature at every node. For a graph with unit edge weights, one version of the rule moves each temperature toward the average of its neighbors. A node hotter than its surroundings cools. A colder one warms up. The temperatures become more similar.

## Gradient, divergence and the Laplacian

*Slides 239–243*

Start with temperatures at the nodes. On each edge, form the difference between the temperatures at its two ends. This is the graph gradient. It takes a quantity defined on nodes and gives us a quantity defined on edges. Reverse the edge and the difference changes sign.

Now collect the contributions of the edges meeting a node. This is the graph analogue of divergence. It describes the net flow at the node.

Combining gradient and divergence gives the Laplacian, with a sign depending on the convention. We often choose the sign that gives a positive semidefinite operator. The geometric idea is the difference between a node and its surroundings. The Laplacian also appears in wave equations and many other equations of physics.

There is another way to view heat diffusion. Consider the **Dirichlet energy**, built from squared differences across edges. It measures how smooth the features are. If neighbors have identical values, the differences vanish. When neighbors have very different values, the energy is large.

Heat diffusion reduces this energy. We can describe it as a gradient flow. Here the gradient is taken with respect to the values of the node features in the energy function. Earlier we used the graph gradient to take differences across edges.

If we keep smoothing a connected graph, the features can collapse to the same value. In a network, this is the problem of oversmoothing.

## When neighbors are different

*Slides 244–249*

Suppose we know the labels at some nodes and want to predict the others. Keep the known labels fixed as boundary conditions and let information spread. This is label propagation. It can work well if neighbors tend to have similar labels.

What if the graph is heterophilic? Imagine that every blue node is connected only to red nodes, and every red node only to blue nodes. Simply averaging the neighbors can be a poor rule. Does that mean convolutional graph networks cannot handle this situation?

One approach is to learn the evolution rule directly. Another is to learn an energy and derive the evolution from its gradient. This restricts the possible dynamics, but lets us reason about what the dynamics can do.

Consider a generalized energy with a channel-mixing matrix $W$. Along some feature directions the interaction can bring particles closer. Along other directions it can push them apart. For a symmetric matrix, the signs of the eigenvalues determine these attractive and repulsive directions in the example.

When we analyze the network, we need to account for both the graph operator and the channel mixing. With the right choice of weights, a linear graph diffusion model can sharpen differences and avoid oversmoothing. The experiment on the slide varies the degree of homophily and compares this approach with a conventional graph convolutional network and a model that uses node features alone.

## From image smoothing to attention

*Slides 250–257*

Consider heat diffusion on an image grid. With uniform diffusion, we can describe the result using a Gaussian filter. It smooths noise, but it also blurs edges.

What if the amount of mixing depends on the image? At a boundary between dark and bright regions, we may want to reduce the flow across the edge. We can use the size of the local gradient to control diffusion. The rule now depends on the features themselves, so the evolution becomes nonlinear.

There is a connection to total variation and to earlier methods in image processing that designed an energy and evolved the image to reduce it. The difficult part is choosing an energy that captures what we want an image to look like.

We can learn the rule governing how much information to take from each neighbor. This is the connection to attention. In the example on the slide, normalized weights and a unit time step give a weighted neighbor sum of the kind used in graph attention networks.

## Discussion · What does a filter know about the image?

A fixed Gaussian filter uses the same kernel everywhere. It does not look at whether the colors on either side of an edge are very different. A bilateral filter considers both the spatial distance between pixels and the difference in their colors.

Think of each pixel as a point with coordinates $x,y,r,g,b$. The image describes a surface in this five-dimensional space. Two pixels may be close in the image and far apart in the color coordinates.

The analogy with attention is that we can give less weight to neighbors that differ in important ways. The bilateral filter uses a prescribed rule. Attention learns weights, and the weight from one node to another need not equal the weight in the reverse direction. That distinction matters if we want to interpret the dynamics as a gradient flow.

Diffusion is a mathematical model of information propagation. Its continuous version can assign a nonzero influence arbitrarily far away after a very short time. The analogy has physical limits.

Can we learn symmetries from data? There is research on discovering symmetry groups. With limited data, as in some scientific applications, known symmetries can be particularly valuable.

## A grid is a graph with ordered neighbors

*Slides 258–277*

We started with sets, which we can view as graphs without edges. Now consider a grid. For simplicity, take a one-dimensional grid with periodic boundary conditions. The last position connects back to the first. We have a ring.

Number the positions from zero to $N-1$. Shifting by $k$ positions means adding $k$ modulo $N$. We know which neighbor comes before and which comes after. In two dimensions we can distinguish above, below, left and right.

For a general graph we aggregated a multiset of neighbors. Here the order is given. A linear local rule can have the form

$$
y_i=a x_{i-1}+b x_i+c x_{i+1}.
$$

Write this operation as a matrix. Each column is a cyclic shift of the preceding column. This is a circulant matrix.

Ordinary matrix multiplication depends on order. Circulant matrices commute with one another. In particular, they commute with the cyclic shift $S$. Shifting left and then right brings us back to the original signal.

The converse also holds. If a matrix $C$ satisfies $CS=SC$, then it must have this circulant structure. I invite you to work through the proof. This is how convolution emerges from translation symmetry.

Compare the number of independent weights. An arbitrary linear operation on $N$ values has $N^2$ entries. A circulant matrix is fixed by one column with $N$ entries. A convolutional network usually adds locality, using a fixed-size window such as a three-by-three filter. With fixed channel counts, the number of learned filter weights is independent of the size of the image.

## Why Fourier transforms help

*Slides 278–280*

What does the Fourier transform do to convolution? It turns convolution into multiplication of corresponding entries.

The reason goes back to commutativity. All the circulant matrices share a basis in which they are diagonal. We can find the basis by looking at the shift operator. Its eigenvectors are complex exponentials, the Fourier modes.

Different convolutions act differently on those modes. Each filter has its own set of multipliers. Think of an equalizer that changes how much of each frequency passes through.

We can multiply by the circulant matrix directly. Alternatively, transform the signal, multiply each frequency coefficient by the corresponding filter coefficient, and transform back. The fast Fourier transform uses the structure of the grid to do this in order $N\log N$ operations. A general dense matrix multiplication would take order $N^2$.

On graphs there are related ways to define a convolution. We can use powers of the adjacency matrix to combine information from different numbers of steps away. We can also take the eigenvectors of the Laplacian and use them as a graph Fourier basis. On the ring these operators share Fourier modes. On a general graph the choice matters.

Some familiar intuitions from signal processing change on graphs. For example, under certain graph structures a signal can be concentrated on a small set of nodes and also on a small set of graph frequencies.

## From predicting a structure to modeling a process

*Slides 281–296*

A prominent application of geometric learning is protein structure prediction. Predicting how a protein folds and designing a new protein are different problems. Generative methods have also made substantial progress in design.

Look at the evolution of the methods. Earlier approaches tried to model the forces between atoms. AlphaFold 2 made explicit use of geometry through local frames and invariant point attention. AlphaFold 3 uses a different approach, including diffusion on atomic coordinates and random rotations of the training examples.

Does this mean geometry has disappeared? The physical symmetries are still there. We can use them in the architecture, in the training data or in other procedures that encourage approximate equivariance. The ease of implementing these operations on available hardware matters.

Now consider a harder problem. We may be able to predict a protein’s structure, but how does it move? Biological systems change over time. We need to understand the process as well as the state.

The lecture example compares imatinib binding to two kinases, Abl and Src. The bound structures look similar, yet the binding preferences differ. Looking at the dynamics tells us something a static structure can hide. The proteins can face different energetic costs in reaching the shape that accommodates the molecule.

What would a world model for biology have to do? It would need to describe how a system interacts with its environment and how it changes through its life cycle.

I see four ingredients for using geometry to model processes.

1. Describe the geometry of the process. Some transitions are much more likely than others.
2. Separate the process from the way we observe it. Our measurements can be partial and lossy.
3. Learn from the kinds of transition data we can obtain at scale, even when the underlying mechanism is hidden.
4. Make these methods efficient on the hardware available to us.

This is where diffusion geometry connects to the afternoon lecture.

## Closing discussion

The analysis of how information travels through a graph can also suggest ways to study information flow in language models. There is no single solution to all these problems. Geometry gives us tools for understanding a problem and designing a solution.

Equivariance is one of those tools. Think about the manifold hypothesis. Data can be represented in a high-dimensional space while having a much lower intrinsic dimension. A generative model might use this structure to choose directions in which to perturb an example.

Geometry can also guide the design of a latent space for planning. One idea is to preserve a relevant notion of distance between states. The goal is to capture the structure needed for the task, even if the model does not reconstruct every observation.

In chemistry, equivariant architectures are common. In other fields large pretrained models are widespread. In scientific applications where data are scarce, specialized models can still have an advantage. How this will develop remains an open question.

[Continue with the study notes](01-geometric-deep-learning.md#b--from-tokens-to-diffusion) · [Try the exercises](session-2-practice.md) · [Session 3 transcript](session-3-transcript.md)
