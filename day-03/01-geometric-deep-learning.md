# Geometric deep learning

Michael Bronstein · Day 3 · December 30, 2026 · Teaching assistants Manuel Lecha and Francesco Ruscio

[Lecture slides · 323 pages](slides/01-geometric-deep-learning.pdf) · [Lecturers’ pre-reads](../pre-reads.md#day-3--geometric-deep-learning)

| Session | Notes | Transcript | Practice |
| --- | --- | --- | --- |
| 08:30–10:00 | [Symmetry, sets and graphs](#a--symmetry-sets-and-graphs) | [Session 1](transcript.md) | [Six exercises](practice.md) |
| 10:30–12:30 | [From tokens to diffusion](#b--from-tokens-to-diffusion) | [Session 2](session-2-transcript.md) | [Eight exercises](session-2-practice.md) |

**Start with a cat in a photo.** Slide the photo to the right. The answer to “Is there a cat?” should stay the same. The answer to “Where is the cat?” should move right. The image changed in exactly the same way in both cases. What we want the model to do depends on the question.

This is the starting point for geometric deep learning. A model can use what we already know about a task to decide which changes to ignore and which to track. We’ll use this idea to go from an image to a collection of points and finally to a network of connected objects.

*Sources.* Both sessions draw on the transcripts, slides and lecture guide. Page numbers count from the first PDF page. The small numerical examples and practice questions are study aids.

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

**Where Session 1 ends.** If two graphs produce the same messages at every step, can we tell them apart? The next block tackles that question. [Read the closing discussion](transcript.md#what-can-message-passing-distinguish) · [Practice Part A](practice.md)

## B · From tokens to diffusion

[Session 2 transcript](session-2-transcript.md) · [Eight exercises with solutions](session-2-practice.md) · [Lecture slides](slides/01-geometric-deep-learning.pdf)

**Start with a question.** If every person in a group has exactly two friends, does that tell you whether everyone belongs to one circle of friends? This is the problem that opens the second session. It leads to a broader question about what information survives when a model combines messages.

The block numbers follow the timetable. The lecture took up heat diffusion before grids and Fourier transforms, so B8 appears before B5 here. The numerical examples are study aids.

### B1 · What message passing misses

Imagine two drawings of the same friendship network. In one, A is in the middle of the page. In the other, A is at the edge. If every friendship is preserved, the drawings describe the same graph.

Two graphs are **isomorphic** if we can match their nodes one-to-one so that two nodes are connected in one graph exactly when their partners are connected in the other. A matching of a graph to itself is an **automorphism**. Swapping the ends of the path A — B — C is one example. (pp. 157–165)

The **expressive power** of a graph model concerns the distinctions it can make. If two graphs always receive the same representation, no classifier using only that representation can separate them.

#### How to compare graphs with colors

The one-dimensional Weisfeiler–Leman test (**1-WL**) assigns each node a label, called a color. Start with a single color for every node. In each round, record the node’s current color and the **multiset** of neighbor colors, including repeated colors. Give identical records the same new color and different records different colors. Use the same rule for both graphs. (pp. 172–183)

Try a four-node path and a four-node star. Both have four nodes and three edges.

```text
Path    A —— B —— C —— D

Star         A
             |
        B —— C —— D
```

| After one round | Path | Star |
| --- | ---: | ---: |
| Nodes with one neighbor | 2 | 3 |
| Nodes with two neighbors | 2 | 0 |
| Nodes with three neighbors | 0 | 1 |

The counts differ, so the graphs cannot be isomorphic. If counts agree, continue refining until no color group splits. Even then, matching counts may leave the question open.

**A limit.** A ring of six people and two separate triangles both give each person two neighbors. Starting with identical features, each person receives two identical messages in every round. A standard message-passing network with a shared update and invariant graph readout cannot tell these cases apart. Yet only the ring lets a message reach every person. [Try the six-node example](practice.md#5-can-more-layers-tell-these-graphs-apart).

**Why the aggregation rule matters.** The mean of one red message and the mean of two identical red messages are the same. An **injective** rule gives different outputs for distinct inputs. A sum of color-count vectors can preserve these multiplicities. Under suitable assumptions about the features, injective aggregation, updates and readout allow a message-passing network to match 1-WL. A plain sum of arbitrary numbers can still lose information. [How Powerful are Graph Neural Networks?](https://arxiv.org/abs/1810.00826)

#### When a message gets squeezed

Imagine two busy groups with a single person on each side relaying all messages between them. Many distant signals have to fit through that one connection. This is **oversquashing**. The lecture described measuring it by changing a distant input slightly and checking how much the output changes. Adding selected communication edges is called **rewiring**. It changes the routes the model can use. [Graph bottlenecks and curvature](https://arxiv.org/abs/2111.14522)

[Transcript · color refinement](session-2-transcript.md#refining-the-colors) · [Exercise 1](session-2-practice.md#1-refine-the-colors-twice)

### B2 · Transformers and position

In full self-attention, each token can receive a message from every token, including itself. The receiving token’s **query** describes what it is looking for. Each candidate’s **key** helps determine its weight, and its **value** supplies the information to combine. The weights depend on the input. (pp. 189–197)

For a toy example, suppose one token receives values 2, 4 and 8, with weights 0.5, 0.25 and 0.25. It gets $0.5(2)+0.25(4)+0.25(8)=4$. A different token can assign different weights to exactly the same values.

Consider “Dog bites man” and “Man bites dog.” Without position information or a mask, swapping tokens simply swaps the corresponding outputs. The model needs some way to learn who did what.

- **Change the connections.** A causal mask lets each position read itself and earlier tokens. Position 2 can see positions 1 and 2, but cannot read position 3.
- **Change the features.** Add a position-dependent pattern to the token features. The original transformer used sines and cosines. Rotary position embeddings (RoPE) rotate pairs of query and key coordinates so the comparison depends on relative position.

In a molecule, a file’s row order is arbitrary. Useful positional information there might include how many triangles touch an atom, or how likely a random walk is to return to it. [Transcript · position in sentences and graphs](session-2-transcript.md#discussion--position-in-a-sentence-and-position-in-a-graph) · [Attention walkthrough](https://www.3blue1brown.com/lessons/attention/)

### B3 · Geometric graphs in 3D

A molecular graph can include atom types, bonds and coordinates. Imagine turning the entire molecule through 90° counterclockwise about the vertical axis. Use the horizontal plane for this example. (pp. 198–217)

| Feature | Before | After rotation | After moving everything 5 units right |
| --- | --- | --- | --- |
| Atom type | Oxygen | Oxygen | Oxygen |
| Position | $(2,1)$ | $(-1,2)$ | $(7,1)$ |
| Force vector | $(3,0)$ | $(0,3)$ | $(3,0)$ |
| Distance to a second atom | 4 | 4 | 4 |

Each transformation starts from the original. The atom’s position depends on our choice of origin. A force has a direction and magnitude, so it rotates but does not pick up a translation. A model predicting a scalar energy should be invariant to rigid motions. A model predicting forces should be equivariant to rotations.

**Why treat vectors differently?** A list of three numbers could describe a color or a direction. Rotating the molecule changes the direction, but the color channels need no such rotation. [Try rotating a vector before and after ReLU](session-2-practice.md#4-test-a-vector-operation).

### B4 · Distances, angles and orientation

SchNet uses distances between pairs of atoms. DimeNet also uses angles between triples. These quantities survive a common translation or rotation. A mirror reflection preserves them too, which can be a problem when handedness matters. (pp. 216–225)

**Try this with your hands.** Your left and right hands are mirror images. You can turn one around, but you cannot make the two coincide with both palms facing the same way and all the fingers aligned. A distance-only description cannot see the difference between a shape and its reflection.

There is another limitation. Imagine two rigid triangles sharing an edge. Fold one triangle around the shared edge like a book cover. The lengths and angles *within each triangle* stay the same, but the relative orientation changes. The lecture’s chair and boat example on p. 223 illustrates why local scalar summaries can lose information about a whole structure.

An equivariant model such as PaiNN can pass directional features alongside scalar ones. It can use an invariant number, such as a distance-dependent weight, to scale a vector without changing how the vector rotates. Keeping directions can help with relative orientation. Distinguishing mirror images also requires a model that can use handedness. [PaiNN paper](https://arxiv.org/abs/2102.03150) · [Transcript · geometric messages](session-2-transcript.md#how-much-geometry-survives-a-message)

### B8 · Heat diffusion on graphs

Picture each node as a particle whose position is its feature vector. A network layer moves the particles a little. The graph tells us which particles can interact. In this view, a layer resembles a small step in time. (pp. 233–241)

Return to A — B — C with temperatures $(2,5,2)$. B is hotter than both neighbors. How fast should it cool? The lecture uses a neighbor-average rule. The earlier practice example uses a sum of differences. Comparing them makes the role of the degree clear.

| Rule | A | B | C |
| --- | ---: | ---: | ---: |
| Current temperature | 2 | 5 | 2 |
| Average of neighbors | 5 | 2 | 5 |
| Rate from neighbor average minus own value | +3 | −3 | +3 |
| Rate from the sum of differences | +3 | −6 | +3 |

B has two neighbors. In the sum rule it loses 3 to each. In the average rule it divides the total change by two. With a step size of one quarter, the average rule gives $(2.75,4.25,2.75)$ and the sum rule gives $(2.75,3.5,2.75)$. [Work through both rules](session-2-practice.md#5-compare-two-heat-rules).

#### What gets lost when everything becomes similar?

A **graph gradient** records differences across edges. For the path, the two temperature gaps have magnitudes 3 and 3. **Divergence** collects the signed flows at a node. Combining these operations gives a graph Laplacian, with the sign depending on the convention.

The **Dirichlet energy** measures variation across edges. Count each undirected edge once and use half the sum of squared differences. Here the energy is $(3^2+3^2)/2=9$. After the quarter-step using the sum rule, each gap is 0.75 and the energy falls to 0.5625. This is the idea of a **gradient flow**, where the features evolve in a direction that lowers an energy. (pp. 242–246)

- **Oversmoothing** happens when repeated mixing makes node features too similar to tell apart. **Oversquashing** is the bottleneck problem from B1.
- **Homophily** means neighbors tend to be similar. If we keep known labels fixed, averaging can help fill in missing ones. **Heterophily** means neighbors tend to differ. In a graph where every red node is linked only to blue ones, averaging may erase the distinction we need.

The lecture’s gradient-flow example uses a learned matrix to mix feature channels. Some directions can bring features together while others push them apart. This can prevent oversmoothing under suitable conditions. [Understanding convolution on graphs via energies](https://arxiv.org/abs/2206.10991)

#### Why a blurred image leads back to attention

Imagine a row of pixels with brightness values $(10,10,90,90)$. A fixed average of the three values around the second pixel changes it from 10 to about 37. The edge becomes less sharp. A rule that gives the bright neighbor less weight can preserve the boundary. (pp. 250–257)

A bilateral filter uses a fixed rule based on spatial and color differences. Attention can learn how much to weight each neighbor. If the weights sum to 1 and we take a unit step, adding the weighted differences to the current value gives a weighted average of the neighbor values. [Transcript · filters and attention](session-2-transcript.md#discussion--what-does-a-filter-know-about-the-image)

### B5 · Why convolution uses shared weights

Take a row of four values and connect the last back to the first. This **ring** has periodic boundaries. Every node has a left and right neighbor. A general graph usually gives us an unordered collection of neighbors. (pp. 258–277)

Let the rule be “read the value to my left.” For $(1,2,3,4)$ the output is $(4,1,2,3)$. The first position reads the last one because the ring wraps around. Apply the same rule at every position and the result shifts whenever the input shifts.

The lecture asks why this property forces a particular matrix structure. Let $S$ shift a signal by one place and $C$ be a linear operation. If $CS=SC$, then applying $C$ to a shifted input gives the shifted output. Test this on a signal with a single 1 and zeros elsewhere. Moving that 1 through all the positions reveals the columns of $C$. Each must be a shifted copy of the previous column. Such a matrix is **circulant** and describes circular convolution.

The symmetry leaves $N$ independent numbers for a ring of size $N$, compared with $N^2$ for an arbitrary matrix. A local three-position filter needs just three weights per input-output channel pair. [Exercise 7 · build a filter](session-2-practice.md#7-check-a-circular-filter)

### B6 · Fourier transform

A Fourier transform describes a signal by how much of each wave pattern it contains. Think of an equalizer that can change the bass and treble separately. On a circular grid, convolution changes each Fourier mode by its own multiplier. (pp. 278–280)

Take the signal $(3,1,3,1)$. It is the sum of two patterns.

- A constant level $(2,2,2,2)$.
- An alternating pattern $(1,-1,1,-1)$.

Average each value with the one to its left. The constant level survives, while each alternating pair cancels. The result is $(2,2,2,2)$. This filter multiplies the constant mode by 1 and the alternating mode by 0.

For a general circular convolution, transform the signal and filter, multiply matching coefficients, then transform back. A fast Fourier transform (FFT) takes order $N\log N$ operations on a regular grid. A short filter can be cheaper to apply directly. [Transcript · Fourier modes](session-2-transcript.md#why-fourier-transforms-help)

### B7 · The graph Laplacian

On a graph, we can build patterns that play the role of waves. Let $A$ be the adjacency matrix and $D$ the diagonal matrix of degrees. The unnormalized Laplacian $L=D-A$ measures the sum of the differences between each node and its neighbors.

For the path, the degrees are $(1,2,1)$. A vector that the Laplacian scales without changing its pattern is an **eigenvector**. The multiplier is its **eigenvalue**.

| Pattern on A — B — C | Result of applying $L$ | Eigenvalue |
| --- | --- | ---: |
| $(1,1,1)$ | $(0,0,0)$ | 0 |
| $(1,0,-1)$ | $(1,0,-1)$ | 1 |
| $(1,-2,1)$ | $(3,-6,3)$ | 3 |

The last pattern changes most sharply between neighbors. Its larger eigenvalue means it decays faster under heat diffusion. In the unnormalized heat equation $\dot x=-Lx$, a mode with eigenvalue $\lambda$ is scaled by $e^{-t\lambda}$ after time $t$.

For the neighbor-average rule, the corresponding operator is $D^{-1}L$ for nodes with positive degree. On our connected path the sum rule approaches the ordinary mean 3. The average rule approaches the degree-weighted mean $(2+2(5)+2)/4=3.5$. Both smooth the signal, but they preserve different totals. [Graphs chapter](https://geometricdeeplearning.com/book/graphs.html) · [Exercise 8](session-2-practice.md#8-find-the-graph-frequency)

### Closing discussion · From states to processes

A photograph of a pendulum at the bottom of its swing cannot tell you which way it is moving. A second photograph can help. The lecture made the same point about proteins. In the imatinib example, similar-looking bound structures can hide differences in how readily two proteins reach the shape that binds the molecule. (pp. 281–296) [Study of binding preferences](https://pmc.ncbi.nlm.nih.gov/articles/PMC2859544/)

**What does this mean for a model?** We might need to learn which transitions are likely, which details are hidden by the measurement, and how to work with incomplete observations. This connects the morning session to [Diffusion Geometry](afternoon.md) and the later [world model readings](../pre-reads.md#day-5--reinforcement-learning-and-world-models).

[Read the closing discussion](session-2-transcript.md#closing-discussion) · [Try all eight Session 2 exercises](session-2-practice.md)
