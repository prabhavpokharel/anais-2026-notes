# Geometric deep learning

Michael Bronstein · Day 3 · December 30, 2026 · Teaching assistants Manuel Lecha and Francesco Ruscio

[Lecture slides · 323 pages](slides/01-geometric-deep-learning.pdf) · [Edited transcript](transcript.md) · [Practice with solutions](practice.md) · [Lecturers’ pre-reads](../pre-reads.md#day-3--geometric-deep-learning)

**Start with a cat in a photo.** Slide the photo to the right. The answer to “Is there a cat?” should stay the same. The answer to “Where is the cat?” should move right. The image changed in exactly the same way in both cases. What we want the model to do depends on the question.

This is the starting point for geometric deep learning. A model can use what we already know about a task to decide which changes to ignore and which to track. We’ll use this idea to go from an image to a collection of points and finally to a network of connected objects.

*Sources.* Part A follows the supplied transcript and the slides. The text begins during the introduction and ends at the tea break. Part B comes from the slides and lecture guide. Page numbers count from the first PDF page. The timed blocks follow the guide. The examples with small numbers and the practice questions are study aids.

## A · Symmetry, sets and graphs

### A1 · 08:30 · What geometry brings to learning

Draw a triangle and turn the page. Its position changes, but the lengths of its sides and its angles stay the same. Stretch the page in one direction and those lengths can change. To say what you mean by *the same shape*, you first need to decide which changes are allowed.

Felix Klein’s Erlangen programme organized geometry around a space and a group of transformations. A **group** is a collection of operations that includes doing nothing, lets you undo each operation, and lets you combine operations without leaving the collection. Rotations of a plane are an example. (pp. 14–25)

The lecture began with Rosenblatt’s perceptron and the early optimism about computer vision. Why did recognizing ordinary objects take so long? One difficulty is that a computer receives numbers, while a person already knows that an object can move without changing identity. [Read the opening discussion](transcript.md#from-perceptrons-to-the-search-for-principles).

### A2 · 08:45 · Why more pixels make learning difficult

A **perceptron** combines inputs using learned weights and uses the result to make a decision. A network with a suitable nonlinear activation and enough hidden units can approximate a continuous function on a compact domain arbitrarily closely. This is the idea behind universal approximation. It guarantees that suitable weights exist. How many examples will teach us those weights? (pp. 28–37)

Try measuring the temperature at ten evenly spaced positions along a line. That takes ten readings. On a square grid with ten positions per axis, it takes 100. In a cube, 1,000. With ten axes it takes **10 billion**. This growth is one form of the **curse of dimensionality**.

An image can have thousands of pixel values. Treating each as an independent axis makes this kind of search impractical. But the pixels belong to a two-dimensional grid. Nearby pixels can form a stroke, and the same stroke can appear in many places. A **geometric prior** is a useful assumption about this structure that we build into a model. (pp. 38–41)

| Where a prediction can go wrong | Example |
| --- | --- |
| Approximation | A straight line cannot fit the four XOR labels in the [Day 1 example](../day-01/01-machine-learning.md). |
| Estimation | A flexible classifier sees only upright letters and learns a rule that fails on rotated letters. |
| Optimization | The model can express a good rule, but the training procedure fails to find it. |

### A3 · 09:00 · Invariance and equivariance

Think of a **function** as a rule that takes an input and returns an output. Write $x$ for an image, $f$ for the rule and $g$ for a transformation such as shifting the image. The expression $f(gx)$ means “shift first, then run the model.”

| Task | What should happen after a shift? | Rule |
| --- | --- | --- |
| Classify the image | The label stays the same. This is **invariance**. | $f(gx)=f(x)$ |
| Mark the cat’s pixels | The mask shifts with the cat. This is **equivariance**. | $f(gx)=g f(x)$ |

The second formula uses the same action on the image and mask. More generally, the output has its own rule for how it transforms. A **representation** specifies how a group acts on a vector space. For instance, a rotation acts on an arrow by rotating its coordinates. (pp. 41–48, 56–58)

**The orbit of a letter.** Take an A and rotate it by every allowed angle. All those versions form its orbit. An invariant classifier gives them one answer. If it gets the original A right, it gets the entire orbit right. If it gets the original wrong, the error also repeats. Check the assumption first. A 180° rotation can turn a 6 into a 9.

**The Picasso example.** Imagine a system that identifies two eyes, a nose and a mouth. It turns each part upright and discards its position and angle. Now rearrange the parts. The system can still return the same list, even though the face looks different. The missing information is how the parts fit together. Keeping a spatial feature map through intermediate layers lets the model use these relationships before producing one label. (pp. 50–58) [Read the example](transcript.md#the-picasso-phenomenon).

### A4 · 09:15 · From a picture to a model

The lecture traced a path from visual neurons responding to edges through early convolutional networks to AlexNet. The practical lesson is to learn a small detector and reuse it wherever the pattern could occur. (pp. 59–77)

Imagine a strip of 100 pixels with one output for each pixel. Ignore biases and use wraparound at the ends.

| Rule for each output | Learned weights |
| --- | ---: |
| Read all 100 pixels with separate weights at each position | 100 × 100 = 10,000 |
| Read left, center and right with separate weights at each position | 100 × 3 = 300 |
| Read left, center and right with the same weights everywhere | 3 |

**Locality** limits how much of the input one step sees. **Weight sharing** reuses the same rule at every position. Together they give a convolution on this grid. A convolution can track a shift because the detector moves across the grid in the same way everywhere. Exact shift behavior depends on boundaries and stride. [Review the CNN example](../day-01/02-computer-vision.md).

The lecture’s orchestra riddle asks whether 100 musicians can play a 30-minute piece twice as quickly as 50. The duration depends on the sequence of notes. Similarly, a recurrent model waits for the previous state at each step. A transformer can process many positions in parallel during training. Available hardware influences which designs scale well. (pp. 78–83) [Read the analogy](transcript.md#an-orchestra-and-a-soloist).

**The blueprint.** Choose the domain, decide which transformations matter, then build a shared rule that respects them. Combine local information over larger regions and choose an output suited to the task. A slight bend in a handwritten stroke is a deformation. *Stability* means that a small deformation should cause only a small change in the features. The guide introduces this alongside the idea of combining fine details into larger shapes.

### A5 · 09:30 · Learning from a set of points

A 3D scanner gives a **point cloud**, a collection of points with features such as position and color. A different order in the file describes the same scene. A **permutation** is a reordering. For three points there are six possible orders. For ten there are 3,628,800. (pp. 113–120)

A DeepSets model has three steps. Apply one shared rule to each element, combine the results, then use the combined information to make a prediction. (pp. 121–124)

| Step | Example with input values 2, 1, 3 |
| --- | --- |
| Apply the same rule to each item | Square each value to get 4, 1, 9. |
| Aggregate, meaning combine into one result | Sum the squares to get 14. |
| Produce a prediction | Return “large” if the sum exceeds 10. |

Reordering the inputs changes the order of the squares. The sum and prediction stay the same. In a real network the two rules can be learned. The formula below uses $\psi$ for the first rule and $\phi$ for the last.

$$
f(X)=\phi\left(\sum_i \psi(x_i)\right)
$$

The choice of aggregation matters. For readings 2 and 4 the sum is 6, the mean is 3 and the maximum is 4. Repeat both readings and the sum becomes 12. The mean and maximum stay the same. A model that needs to count repeated observations can lose that information with a mean.

**Why just two kinds of weights?** For a linear rule on one number per item, a matrix entry tells us how much one item contributes to another. If every reordering is allowed, any diagonal entry can move to any other diagonal position. The same holds for off-diagonal entries. The weights therefore have two roles, one for the item itself and one for all the other items. A graph adds a third possibility, a neighbor. [Read the derivation](transcript.md#which-linear-maps-respect-every-permutation).

### A6 · 09:45 · Graphs and message passing

The lecture used caffeine as an example. Draw each atom as a **node** and each chemical bond as an **edge**. Together these make a graph. A list of atom types alone loses the bonds. Two molecules can have the same types and counts of atoms but different connections. A **graph neural network (GNN)** learns from both the node features and the connections. (pp. 84–93, 125–140)

Start with three people on a path. A knows B, B knows C, and A and C are strangers. The numbers are features, such as the number of books each person owns.

```text
A (2) —— B (5) —— C (2)
```

In one round of **message passing**, everyone sends their number to each neighbor. Each recipient adds the numbers received. Everyone uses the old values for this round.

| Person | Messages received | New value |
| --- | --- | ---: |
| A | 5 from B | 5 |
| B | 2 from A and 2 from C | 4 |
| C | 5 from B | 5 |

B receives two copies of 2. A collection that keeps repeated values is a **multiset**. The order in which B receives the messages makes no difference, but counting both messages matters. A second round can carry information from C to A through B. (pp. 141–147)

**What if we list B first?** The output list changes from $(5,4,5)$ to $(4,5,5)$. That’s equivariance. The total stays 14. That’s invariance. A model identifying a spam account needs a prediction for each node. A model predicting the solubility of a molecule needs a single result for the graph.

**Read the matrix notation.** Put the three numbers into the rows of a feature matrix $X$. In the adjacency matrix $A$, a one means two nodes are connected. For this example, the first row reads “only B is my neighbor.”

$$
A=\begin{pmatrix}0&1&0\\1&0&1\\0&1&0\end{pmatrix},
\qquad X=\begin{pmatrix}2\\5\\2\end{pmatrix},
\qquad AX=\begin{pmatrix}5\\4\\5\end{pmatrix}
$$

A permutation matrix $P$ reorders the rows of $X$ to give $PX$. The adjacency matrix needs the same reordering on both axes, giving $PAP^\top$. Otherwise a connection can end up attached to the wrong person. [Try the reordering exercise](practice.md#4-reorder-the-graph).

| Graph layer | How it forms messages |
| --- | --- |
| Convolutional | Mix each node’s features with shared weights $W$, then combine neighbors using fixed graph weights. A simple layer is $\sigma(AXW)$, where $\sigma$ is an activation function. |
| Attentional | Use features of the sender and receiver to decide how much weight to give each message. |
| General message passing | Learn a function of both nodes’ features to form each message, then aggregate and update. |

When neighbors tend to be similar, called **homophily**, averaging can smooth out noise. When neighbors tend to differ, called **heterophily**, their differences may carry useful information. The choice of graph operation and how channels are mixed both matter. (pp. 148–156)

**Where the transcript ends.** If two graphs produce the same messages at every step, can we tell them apart? The next block tackles that question. [Read the closing discussion](transcript.md#what-can-message-passing-distinguish) · [Practice Part A](practice.md)

## B · From tokens to diffusion

*From the slides and lecture guide, starting at 10:30.* The transcript ends before this block. You can follow the examples using the three-person graph above.

### B1 · 10:30 · What message passing misses

Two graphs are **isomorphic** if we can rename their nodes to make the connections match exactly. The Weisfeiler–Leman test tries to tell graphs apart. Start by giving each node a color. In each round, give two nodes the same new color if their old colors match and they received the same multiset of colors from their neighbors. Use the same rule on both graphs. Different color counts prove the graphs differ. Matching counts can leave the question unresolved. (pp. 161–190)

**Example.** A six-node cycle and two disjoint triangles each have six nodes of degree two. With identical initial features, every node receives the same pair of messages in every round. Standard message passing with a shared update and invariant pooling cannot distinguish the two graphs in this setup.

### B2 · 10:45 · Transformers and position

The sentences “Dog bites man” and “Man bites dog” contain the same words. A model that only counts words loses who did what. A transformer treats pieces of text, called **tokens**, as nodes. In full self-attention each token can receive information from every other token. A causal mask restricts a position to itself and earlier tokens. Positional features give the model information about order. (pp. 190–197)

The guide also lists rotary position embeddings (RoPE). Rotating pairs of query and key coordinates by position-dependent angles makes their dot product depend on relative position. [Rotary embeddings](https://blog.eleuther.ai/rotary-embeddings/)

### B3 · 11:00 · Geometric graphs in 3D

A molecular graph can carry both a bond structure and coordinates. Imagine rotating a molecule in your hand. Its energy stays the same, while an arrow representing a force on an atom rotates with it. Distances between atoms stay the same under translation and rotation. SchNet uses distance-based interactions. Equivariant models can also carry directional features that rotate with the molecule. (pp. 198–222)

### B4 · 11:15 · Distances, forces and frames

A mirror reflection preserves all pairwise distances. A model using distances alone cannot distinguish mirror images when handedness matters. Directional features and local frames offer ways to represent orientation. The deck illustrates the limits of scalar messages with chair and boat conformations of glucose. (pp. 223–232)

### B5 · 11:30 · Why convolution uses shared weights

On a periodic one-dimensional grid, shifting the input should shift the output. A linear local rule can use left, center and right weights at every position. Reusing those weights gives a convolution. The ordered offsets on a grid carry information that an unordered graph neighborhood lacks. (pp. 259–276)

### B6 · 11:45 · Fourier transform

A Fourier transform describes a signal as a mixture of waves. A slowly changing row of pixel values mostly needs low frequencies. Alternating black and white pixels need a high frequency. On a grid with wraparound, convolution becomes multiplication of matching wave coefficients. Transform the signal and filter, multiply the coefficients, then transform back. A fast Fourier transform (FFT) speeds this up. For small filters the cost of the transforms can outweigh the savings. (pp. 278–280 and the guide)

### B7 · 12:00 · The graph Laplacian

The **degree** of a node is its number of neighbors. Put the degrees on the diagonal of a matrix $D$. The unnormalized graph Laplacian is $L=D-A$. For the three-person path, the degrees are 1, 2 and 1. At B, the Laplacian gives $2(5)-2-2=6$. This measures how much B’s value differs from its neighbors.

The graph has its own versions of waves. These are the Laplacian’s eigenvectors, patterns that the Laplacian scales without changing their shape. The scale factor is the eigenvalue. Low eigenvalues correspond to patterns that vary slowly across connected nodes. A spectral filter changes the strength of each pattern. [Graphs chapter](https://geometricdeeplearning.com/book/graphs.html)

### B8 · 12:15 · Heat diffusion on graphs

Imagine the three values 2, 5 and 2 are temperatures. Heat flows from B to both endpoints. The rate of change is $-Lx=(3,-6,3)$, so each endpoint warms up while B cools down. The sum of these rates is zero. Heat moves between nodes and the total stays fixed.

The equation $\dot{x}=-Lx$ describes this continuous change. A pattern with eigenvalue $\lambda$ decays by a factor $e^{-t\lambda}$, so high-frequency variation fades first. Repeated smoothing can make node representations hard to distinguish. The deck discusses how learned channel mixing can change that behavior. (pp. 233–258)

**Check.** On a connected graph, what survives after a long time under this heat equation? The constant component survives because its eigenvalue is zero. With the unnormalized Laplacian, its value is the initial mean.

[Practice with solutions](practice.md) · [Geometric Deep Learning book](https://geometricdeeplearning.com/book/) · [Geometric graphs](https://geometricdeeplearning.com/book/geometricgraphs.html) · [Afternoon schedule](afternoon.md)
