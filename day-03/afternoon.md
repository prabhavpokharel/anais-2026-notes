# Diffusion Geometry and GDL lab

Day 3 · December 30, 2026

## 14:00–15:30 · Diffusion Geometry

Iolo Jones · [Diffusion geometry: finding and using the structure of data](slides/03-diffusion-geometry.pdf) · [Edited transcript](session-3-transcript.md) · [Eight exercises with solutions](session-3-practice.md)

**Which goal is closer?** A ball can move freely inside two rooms connected by a single doorway. One goal is in the same room. The other is just across a wall. In the lecture’s example, the two goal images differ from the starting image by exactly the same amount. Reaching one takes 48 steps and reaching the other takes 237. What would a model need to learn to tell them apart?

The session builds an answer from a simple observation. If we watch how something spreads from a point, the directions it can move tell us about the shape of the space. The [morning lecture](01-geometric-deep-learning.md#b--from-tokens-to-diffusion) used a known graph to predict how heat would spread. Here we use the spread to learn the geometry.

[Data and paths](#one-image-is-one-point) · [Tangent directions](#which-way-can-we-move) · [Random walks](#how-random-walks-reveal-the-tangent-space) · [Learning from samples](#from-samples-to-a-matrix) · [World models](#planning-in-two-rooms)

### One image is one point

Look at the handwritten 3 on slide 4. Inside the image, neighboring pixels form a grid. Now put the entire image in a collection of handwritten digits. Each *image* is a point, and nearby points may represent similar handwriting.

A 28 × 28 grayscale image contains 784 numbers. If you choose each number independently at random, you usually get noise. Real digits have connected strokes. Moving a stroke a little can change many pixels at once while keeping the digit recognizable.

- **Ambient dimension** counts the coordinates used to describe an observation. Here it is 784.
- **Intrinsic dimension** counts the independent directions available locally. Imagine a collection made by sliding one fixed digit horizontally. One number, the horizontal offset, describes the whole collection, even though each image still takes 784 numbers to store.
- **Manifold hypothesis** is the idea that meaningful data often lie near a lower-dimensional shape, called a manifold. The shape can curve. A two-dimensional plot of the data is a visualization, not a measurement of its intrinsic dimension.

The lecture also uses weather and a protein opening and closing. Physical constraints limit which combinations of measurements can occur. (Slides 4–14, 29–30) [Read the opening discussion](session-3-transcript.md#the-geometry-of-a-dataset).

### Why averaging can give the wrong answer

An **interpolating path** connects a starting point $x_0$ to an endpoint $x_1$. The simplest version is a weighted average. At $s=0$ we start, at $s=1$ we finish, and at $s=1/2$ we take the midpoint.

$$
\gamma(s)=(1-s)x_0+s x_1
$$

Try two images of a handwritten 4, one tilted left and one tilted right. Averaging the pixels can produce two faint strokes. A writer changing the tilt of the 4 would instead move the stroke. Compare the two paths on slides 24 and 28.

**A calculation you can do on paper.** Draw the unit circle. Take the points $(1,0)$ and $(0,1)$. Their midpoint is $(0.5,0.5)$. Its squared distance from the center is $0.5^2+0.5^2=0.5$, so it lies inside the circle. The halfway point along the shorter arc is $(1/\sqrt{2},1/\sqrt{2})$. Its squared distance from the center is 1. Both paths have the same endpoints. Only the arc stays on the circle. [Try the interpolation exercise](session-3-practice.md#2-find-a-midpoint-that-stays-on-the-circle).

### Which way can we move?

Imagine standing on the Earth. Over a few steps the surface looks flat. The **tangent space** is the flat approximation at the point where we stand. A curve has a tangent line. A surface has a tangent plane. As we travel, that line or plane can turn. (Slides 32–36, 51–58)

| Tool | What it tells you | Example |
| --- | --- | --- |
| Gradient | Which way a quantity increases fastest | The steepest uphill direction on a hill |
| Vector field | Which arrow to follow at each point | Wind directions on a map |
| Flow | The path traced by following those arrows | A leaf moving in a stream |
| Divergence | Whether the field spreads out or comes together locally | Water spreading out from a fountain |

**Projection** keeps the part of an arrow that lies along the surface. Imagine a ramp and an arrow pointing straight upward. Part of that arrow points up the ramp. At the very top of the doughnut-shaped surface on slide 62, the tangent plane is horizontal. The upward arrow has no horizontal component. Its projection is zero, even though the tangent plane still has two dimensions.

For a numerical example, stand at $(1,0)$ on the unit circle and aim at $(0,1)$. The arrow to the target is $(-1,1)$. The tangent line here is vertical. Drop the horizontal part and you get $(0,1)$. That is the direction of the first step along the circle. [Read the projection discussion](session-3-transcript.md#projecting-onto-a-tangent-space).

#### From a direction to a path

Let $z$ be the current point and $g$ the goal. Half the squared distance to the goal is $f(z)=\frac12\|z-g\|^2$. Its gradient points away from the goal, so we follow the **negative** gradient, $g-z$. On the surface we project that arrow onto the tangent space using $P_z$.

$$
\frac{dz}{dt}=P_z(g-z)
$$

Read the equation as “at this point, move in the allowed part of the direction to the goal.” Recompute the direction as you move. A short straight step can drift off a curved surface, so a numerical approximation needs care. If the target is directly opposite the starting point on a circle, the projected direction is zero. The rule can stall. (Slides 44–48, 66–72)

### How random walks reveal the tangent space

A smooth surface lets us zoom in until we see a plane. A dataset has gaps. Zoom in far enough and all we see is one sample. How can we recover the directions of motion?

Imagine releasing many particles at one point and letting each take a short random walk. A cloud of endpoints in open space spreads in every direction. On a surface it spreads mostly along a plane. On a curve it spreads mostly along a line. This is the picture on slides 76–78.

The **covariance matrix** describes that spread. Its diagonal entries measure variation along each coordinate. Its off-diagonal entries measure whether coordinates tend to change together. If the cloud is long and thin, its leading eigenvector points along the long direction.

**Example.** Start at the origin. Four equally likely steps end at $(-2,0)$, $(-1,0)$, $(1,0)$ and $(2,0)$. The average endpoint is zero. The average squared horizontal displacement is $(4+1+1+4)/4=2.5$. There is no vertical spread. The covariance matrix has 2.5 in its first diagonal entry and zero everywhere else. Its main direction is horizontal.

The lecture calls the short-time limit of the scaled covariance the **carré du champ**. In its convention, we divide by $2t$ before taking the limit because even the spread along the surface shrinks as the time $t$ goes to zero.

$$
\Gamma(p)=\lim_{t\to0}\frac{\operatorname{Cov}(X_t\mid X_0=p)}{2t}
$$

For the Brownian motion in the lecture, this gives the tangent projection at a smooth point. The short-time limit is a theoretical result. With finitely many samples, we estimate the directions at a chosen scale. (Slides 73–82) [Transcript · the random walk idea](session-3-transcript.md#what-if-we-only-have-samples).

### From samples to a matrix

Suppose the only points we know are the observations $x_1,\ldots,x_N$. We want to estimate the local geometry at $y$. Slide 86 gives three steps.

1. **Assign weights.** A Gaussian heat kernel gives $w_j=\exp(-\|y-x_j\|^2/(4t))$. A closer sample receives more weight. A larger $t$ makes the weights fall off more slowly with distance.
2. **Turn weights into probabilities.** Divide each by the row total, $q_j=w_j/\sum_k w_k$. Now we can choose a random destination from the observed samples. Repeating this rule from each new point gives a Markov chain, where the next step depends on the current point.
3. **Measure the spread.** For each displacement $v_j=x_j-y$, form the matrix $v_jv_j^\top$. Average those matrices with the probabilities and divide by $2t$.

$$
\widehat\Gamma_t(y)=\frac{1}{2t}\sum_j q_j v_jv_j^\top
$$

**Try the weights first.** Suppose the unnormalized weights of three destinations are 1, 0.5 and 0.5. The total is 2, so the probabilities are 0.5, 0.25 and 0.25. The first destination is twice as likely as either of the other two.

**What is an outer product?** For a displacement $(a,b)$, the diagonal entries are $a^2$ and $b^2$. The other two entries are both $ab$. For $(2,1)$ the matrix has rows $(4,2)$ and $(2,1)$. For $(-2,-1)$ it is exactly the same. Opposite steps can cancel when we average the arrows, while their outer products still reveal the line they follow.

The finite-sample formula uses displacements from the **start** $y$. Ordinary covariance centers the endpoints on their **mean**. These agree when the mean displacement is zero. At a finite scale the matrix is an estimate, and it need not be an exact projection. If the neighborhood is too broad, it can mix different folds. If it is too narrow, an isolated sample can dominate. [Work through the full kernel calculation](session-3-practice.md#5-build-a-random-walk-from-distances).

Slides 87–91 show estimated gradients and divergence. The construction can also describe local spread when a dataset does not have a smooth tangent plane everywhere. [Computing Diffusion Geometry](https://arxiv.org/abs/2602.06006)

### Learning the local geometry

Computing every pairwise distance for 10,000 observations gives a table with 100 million entries. A neural network offers another route. The input is a point $Y$ and the output is a matrix $\Gamma_\theta(Y)$. (Slides 93–96)

Start with a data point $X$. Add Gaussian noise to obtain $Y$. The training target is the outer product of $Y-X$, divided by $2t$. The model minimizes the squared difference between its predicted matrix and the target.

**Why add noise here?** Imagine two clean points that can both produce the same noisy observation. The network sees only the noisy point. Under squared error, its best prediction is the average of the possible targets weighted by how likely each clean point was. With the Gaussian noise scale in the lecture, those relative weights have the heat-kernel form. This is how a training loss can learn the local matrix. [Read the lecture explanation](session-3-transcript.md#learning-the-matrix-with-a-neural-network).

On slides 97–102, the directions learned for a digit can shift its stroke by removing brightness on one side and adding it on the other. The lecture shows examples on letters outside the training set. It also compares a learned path between protein configurations with a straight interpolation and simulated configurations. A plausible path is a candidate for further investigation. The two endpoints alone do not establish the actual time course.

### Planning in two rooms

A **world model** predicts the next state from the current state and a proposed action. For a ball in a maze, the action might be a push to the right. Planning means using the model to choose a sequence of actions that reaches a goal. (Slides 103–107)

The lecture compares two goals on slides 108–111.

| Goal | Difference between images | Distance to travel |
| --- | ---: | ---: |
| A, in the same room | 24.9 | 48 |
| B, across the wall | 24.9 | 237 |

The ball disappears from one place and appears in another in both comparisons. The pixel difference misses the wall. Reaching B requires a detour through the doorway, nearly five times as far as reaching A.

The **latent space** is the internal representation a model learns. For planning, it helps if distances there reflect the effort needed to move between states. Slide 112 compares the maze layouts with the learned maps. Slide 113 reports a score of 99.9 for IsoWM on Two-Room and 17.6 on Push-T. These are results from the lecture’s examples. Moving an object into a target configuration poses a harder problem than finding a route.

[Transcript · world models](session-3-transcript.md#what-distance-should-a-world-model-learn) · [Day 5 world model readings](../pre-reads.md#day-5--reinforcement-learning-and-world-models) · [Practice with solutions](session-3-practice.md)

### Further reading

Slide 118 lists the research behind the lecture. For more detail on the mathematical ideas, start with [Manifold Diffusion Geometry](https://arxiv.org/abs/2411.04100). For the neural approach, see [Riemannian Metric Matching](https://arxiv.org/abs/2606.14334).

## 16:00–18:00 · GDL lab

**What can a GNN see?** · Francesco Ruscio and Manuel Lecha · [Student notebook](labs/gnn-tutorial.ipynb)

The lab takes up a question from [Session 2](01-geometric-deep-learning.md#b--from-tokens-to-diffusion). Can a graph neural network tell a six-node ring from two separate triangles? Draw both graphs before opening the notebook. Each has six nodes and six edges. Every node has two neighbors.

### Run the notebook

1. Download the [notebook](labs/gnn-tutorial.ipynb) and upload it to [Google Colab](https://colab.research.google.com/). A CPU runtime is enough. Run the setup cell first to install PyTorch Geometric.
2. Use **Shift + Enter** to run one cell at a time. The interactive diagrams start when you run their cells. Make a prediction before revealing the result.
3. In each exercise, replace the `...` placeholders, run the cell and then run its check. If you get stuck, the 🔑 cell loads the authors’ solution so you can continue.

The student copy keeps the original code, diagrams and eight exercises. Saved outputs were cleared, including a previous error in the first check.

### Follow the experiment

| Notebook section | What to try |
| --- | --- |
| Parts 1–2 · Graphs and color refinement | Rename the nodes. Which properties stay fixed? Run the Weisfeiler–Leman (WL) test and see why counting neighbors misses the triangles. |
| Parts 3–4 · Matrices and message passing | Shuffle the node order. Check that each node keeps its result when the feature rows and both adjacency axes move together. Compare GIN’s sum, GCN’s degree-based weights and GAT’s learned attention weights. |
| Part 5 · Predict paper topics | Cora contains 2,708 research papers linked by citations. The model uses the whole network but computes training loss on 140 labeled papers. Compare the model that ignores edges with the three graph layers. |
| Part 6 · Random walks | Record each node’s probability of returning home after 1, 2 and 3 steps. Use these probabilities as extra features and repeat the graph classification experiment. |
| Optional · Heat diffusion | Start with heat at one node. Compare what happens after 20 steps in the ring and in the two triangles. |

### Try the three-step walk by hand

At each step, choose one of the two neighbors with equal probability. After two steps, the chance of returning home is $1/2$ in both graphs. What happens after three?

<details>
<summary>Show the answer</summary>

On the ring, every step switches between even and odd positions. After three steps the walker cannot be back where it started. The probability is zero.

In a triangle, the walker can return by going all the way around in either direction. Each route has probability $(1/2)^3=1/8$. Together they give $1/4$. This third return probability lets a model distinguish the two graphs even when all nodes start with the same features.

</details>

For the optional diffusion exercise, the initial heat is concentrated on one node. This gives the nodes different starting values. In the long run the ring shares the heat across all six nodes. In the disconnected graph only the three nodes in the starting triangle receive heat. [Review graph diffusion](01-geometric-deep-learning.md#b8--heat-diffusion-on-graphs) · [Compare with the afternoon’s random walks](#how-random-walks-reveal-the-tangent-space)
