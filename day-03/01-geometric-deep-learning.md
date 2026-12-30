# Geometric deep learning

Michael Bronstein · Day 3, morning · Teaching assistants Manuel Lecha and Francesco Ruscio

*Sources: `Slides/Day_3/GDL_session.pdf` and the lecture guide. Times and block names follow the guide. The slide deck puts graph diffusion before grids. The notes follow the timetable.*

## A · Symmetry, sets and graphs

### A1 · 08:30 · What geometry brings to learning

Klein’s approach to geometry asks which properties survive a chosen group of transformations. For a learning problem, ask what can change in the input while preserving the target. Reordering atoms preserves a molecule’s energy. Rotating the molecule also preserves its energy, but a force vector must rotate with it. (pp. 18–41, 87–105)

### A2 · 08:45 · The curse of dimensionality

Sampling ten locations along each of $d$ axes requires $10^d$ points to cover a grid. Even a model that can represent the desired function may need far more data than we have to learn it. A geometric prior can reduce the number of independent patterns the learner must estimate.

Distinguish three sources of error. **Approximation** concerns what the model family can express. **Estimation** concerns what finite data can reveal. **Optimization** concerns how well training finds a solution within the family. (pp. 34–41)

### A3 · 09:00 · Invariance and equivariance

A group action describes how a transformation $g$ acts on an object. A representation describes that action on a vector space. The input and output may transform differently. (pp. 41–58)

- **Invariant** means $f(gx)=f(x)$. A translated image should keep its class label.
- **Equivariant** means $f(gx)=g f(x)$ when the same action applies on both sides. A translated image should shift its segmentation mask by the same amount.

The choice of symmetry depends on the task. The [scanner lab](../day-02/lab-crooked-scanner.md) needs a class prediction that survives rotation and an angle estimate that changes with it.

### A4 · 09:15 · Stability and scale

Exact symmetry handles transformations such as translations. A small local deformation can bend a stroke without changing the character. Stability asks for a small change in representation when the deformation is small.

The GDL blueprint builds up local patterns through shared equivariant operations and combines them at progressively larger scales. A final aggregation can give an invariant prediction for the whole object. (pp. 74–112)

### A5 · 09:30 · DeepSets

For an unordered collection, apply the same map to every element, aggregate the results and transform the aggregate. (pp. 117–124)

$$
f(X)=\phi\left(\sum_i \psi(x_i)\right)
$$

The sum is invariant to reordering. The per-element features before the sum are equivariant. Sum preserves the effect of multiplicity, mean normalizes by set size, and max retains the strongest response in each channel. Duplicating every element doubles the sum while leaving mean and max unchanged.

### A6 · 09:45 · Graphs and message passing

Let $X$ hold node features and $A$ record adjacency. A node permutation $P$ changes these to $PX$ and $PAP^\top$. Both axes of adjacency must follow the new ordering. A graph-level prediction should stay fixed. Node predictions should follow the permutation. (pp. 125–155)

A message-passing layer builds messages from neighboring nodes, aggregates them in an order-independent way and updates each node. With one-hop neighborhoods, two layers allow information to travel up to two edges.

## B · From tokens to diffusion

### B1 · 10:30 · What message passing misses

The Weisfeiler–Leman test repeatedly updates node labels from their current labels and the multiset of neighboring labels. Different label counts can establish that two graphs differ. Matching counts can leave the question unresolved. (pp. 161–190)

**Example.** A six-node cycle and two disjoint triangles each have six nodes of degree two. With identical initial features, every node receives the same pair of messages in every round. Standard message passing with a shared update and invariant pooling cannot distinguish the two graphs in this setup.

### B2 · 10:45 · Transformers and position

Self-attention can be viewed as message passing on a complete graph of tokens. A causal mask controls which earlier tokens a position can see. Positional features supply information about order. (pp. 190–197)

The guide also lists rotary position embeddings (RoPE). Rotating pairs of query and key coordinates by position-dependent angles makes their dot product depend on relative position. [Rotary embeddings](https://blog.eleuther.ai/rotary-embeddings/)

### B3 · 11:00 · Geometric graphs in 3D

A molecular graph can carry both a bond structure and coordinates. Relative distances are unchanged by translations and rotations. SchNet uses distance-based interactions. Equivariant models can also carry directional features that rotate with the molecule. (pp. 198–222)

### B4 · 11:15 · Distances, forces and frames

A mirror reflection preserves all pairwise distances. A model using distances alone cannot distinguish mirror images when handedness matters. Directional features and local frames offer ways to represent orientation. The deck illustrates the limits of scalar messages with chair and boat conformations of glucose. (pp. 223–232)

### B5 · 11:30 · Why convolution uses shared weights

On a periodic one-dimensional grid, shifting the input should shift the output. A linear local rule can use left, center and right weights at every position. Reusing those weights gives a convolution. The ordered offsets on a grid carry information that an unordered graph neighborhood lacks. (pp. 259–276)

### B6 · 11:45 · Fourier transform

The Fourier basis diagonalizes circular convolution. Transform the signal and filter, multiply their coefficients pointwise, then apply the inverse transform. An FFT speeds up the transforms. For small filters the cost of the transforms can outweigh the savings. (pp. 278–280 and the guide)

### B7 · 12:00 · The graph Laplacian

For an undirected graph, the unnormalized Laplacian is $L=D-A$, with degree matrix $D$. Its eigenvectors form a graph Fourier basis. Low eigenvalues correspond to signals that vary slowly across connected nodes. A spectral filter changes the strength of each mode. This block follows the guide’s spectral GNN topic. [Graphs chapter](https://geometricdeeplearning.com/book/graphs.html)

### B8 · 12:15 · Heat diffusion on graphs

For the unnormalized Laplacian, heat flow obeys $\dot{x}=-Lx$. Each node moves toward its neighbors. A mode with eigenvalue $\lambda$ decays by a factor $e^{-t\lambda}$, so high-frequency variation fades first. Repeated smoothing can make node representations hard to distinguish. The deck discusses how learned channel mixing can change that behavior. (pp. 233–258)

**Check.** On a connected graph, what survives after a long time under this heat equation? The constant component survives because its eigenvalue is zero. With the unnormalized Laplacian, its value is the initial mean.

[Geometric Deep Learning book](https://geometricdeeplearning.com/book/) · [Geometric graphs](https://geometricdeeplearning.com/book/geometricgraphs.html) · [Afternoon schedule](afternoon.md)
