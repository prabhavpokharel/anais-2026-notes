# Practice · Geometric deep learning

[Day 3 study notes](01-geometric-deep-learning.md) · [Edited transcript](transcript.md) · [Pre-reads](../pre-reads.md#day-3--geometric-deep-learning)

You need a pencil and about 20 minutes. Try each question before opening its answer. The exercises use small examples based on the lecture. The last one connects the first session to the slides after the break.

## 1. Which output should move?

A photo shows a handwritten character. The scanner shifts the photo three pixels to the right without cropping it.

- A classifier returns the character name. What should it return after the shift?
- A second model returns the character’s center at column 8. What should it return now?
- A classifier always predicts the same character for every image. Is it invariant? Is it useful?

<details>
<summary>Show the answer</summary>

The character name should stay the same. This is **invariance**. The center should move from column 8 to column 11. This is **equivariance**.

The constant classifier is invariant because every transformation leaves its answer unchanged. It will fail on every other class. Symmetry controls how predictions relate to each other. Accuracy still depends on learning the right predictions.

</details>

## 2. Count the weights

Picture a row of 20 pixels. Each output uses the pixel itself and its two neighbors. At the ends, wrap around to the other side. Ignore biases.

How many weights do we need for a fully connected layer, a local layer with separate weights at each position, and a local layer with shared weights? What changes if the row grows to 40 pixels?

<details>
<summary>Show the answer</summary>

| Rule | 20 pixels | 40 pixels |
| --- | ---: | ---: |
| Every input to every output | 20 × 20 = 400 | 40 × 40 = 1,600 |
| Three weights per position | 20 × 3 = 60 | 40 × 3 = 120 |
| One shared group of three weights | 3 | 3 |

The last layer processes more positions when the row grows. It learns the same three numbers.

</details>

## 3. Can a model count?

Two bags contain the readings 2, 4 and 2, 4, 2, 4 respectively. Compute the sum, mean and maximum for each. Which operation can distinguish these bags? How could a DeepSets model count items even if some readings are zero?

<details>
<summary>Show the answer</summary>

The sums are 6 and 12. Both means are 3 and both maxima are 4. Only the sums distinguish this pair.

Map every item to 1 and add. This counts two items in the first bag and four in the second. To keep both the total and the count, map each value $x$ to the pair $(x,1)$ and sum each column.

</details>

## 4. Reorder the graph

Three nodes form the path A — B — C, with values 2, 5 and 2. Each node adds its neighbors’ values. The input list is ordered A, B, C.

1. Write the outputs in that order.
2. Now list the nodes B, A, C. Write the new feature list and adjacency matrix.
3. Compute the new outputs. What goes wrong if you reorder the feature list alone?

<details>
<summary>Show the answer</summary>

The original outputs are $(5,4,5)$. With B first, B has two neighbors and the other nodes have one each.

$$
X'=\begin{pmatrix}5\\2\\2\end{pmatrix},
\qquad A'=\begin{pmatrix}0&1&1\\1&0&0\\1&0&0\end{pmatrix},
\qquad A'X'=\begin{pmatrix}4\\5\\5\end{pmatrix}
$$

The output follows the new order. Keeping the old adjacency matrix would give $(2,7,2)$. That calculation wrongly treats A as the center of the path.

</details>

## 5. Can more layers tell these graphs apart?

Draw a ring of six nodes. Next to it draw two separate triangles. Give every node the value 1. In both graphs, each node has two neighbors.

Suppose each round replaces a node’s value with the sum of its neighbors’ values. What happens after one round? After two? Would summing all node values let you tell the graphs apart?

<details>
<summary>Show the answer</summary>

Every node receives $1+1=2$ in the first round and $2+2=4$ in the second. The total is 12 after one round and 24 after two, in both graphs.

The same reasoning repeats indefinitely. Each node always sees two identical messages. A shared update with identical starting features has no way to discover which graph it is in from those messages. A method that can explicitly count triangles could distinguish the graphs.

</details>

## 6. Watch heat spread

Return to the path A — B — C. The temperatures are 2, 5 and 2. For one small step, let each node gain one quarter of the difference between each neighbor’s temperature and its own. Compute all three updates from the original temperatures. Does the total change?

<details>
<summary>Show the answer</summary>

A gains $(5-2)/4=0.75$. C gains the same amount. B loses $0.75$ to each neighbor. The new temperatures are $2.75, 3.5, 2.75$. They sum to 9, just like the original values.

This is one discrete step of graph heat diffusion. With repeated steps of this size, these three temperatures approach the common mean of 3.

</details>

[Return to the session](01-geometric-deep-learning.md) · [Find the next session](../schedule.md)
