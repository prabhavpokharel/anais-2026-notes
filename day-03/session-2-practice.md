# Day 3 · Session 2 practice

[Study notes](01-geometric-deep-learning.md#b--from-tokens-to-diffusion) · [Edited transcript](session-2-transcript.md) · [Slides](slides/01-geometric-deep-learning.pdf) · [Session 1 practice](practice.md)

Try these eight exercises on paper. Open each answer after you have made a prediction. Exercises 1–4 focus on what a model can distinguish. Exercises 5–8 follow a signal as it moves across a graph or a grid.

## 1. Refine the colors twice

Draw the path A — B — C — D — E. Give every node the same initial color. In each round, use a node’s current color and the unordered list of its neighbors’ colors to assign the next color.

Which nodes share a color after round one? Which share a color after round two? Would another round split any groups?

<details>
<summary>Show the answer</summary>

In round one, A and E have one neighbor each. B, C and D have two each. Call the first group green and the second yellow.

| Node | Current color | Neighbor colors |
| --- | --- | --- |
| A, E | Green | Yellow |
| B, D | Yellow | Green and yellow |
| C | Yellow | Yellow and yellow |

Round two separates C from B and D. The groups are now {A, E}, {B, D} and {C}. A third round cannot split either pair because reversing the path exchanges A with E and B with D while preserving every edge.

</details>

## 2. Spot the information that disappears

A node receives one of these three bags of messages.

- A receives 2 and 4.
- B receives 2, 4, 2 and 4.
- C receives 3 and 3.

Compute the sum and mean for each bag. Can you distinguish all three using both statistics? What changes if you also keep the sum of the squares?

<details>
<summary>Show the answer</summary>

| Bag | Sum | Mean | Sum of squares |
| --- | ---: | ---: | ---: |
| A | 6 | 3 | 20 |
| B | 12 | 3 | 40 |
| C | 6 | 3 | 18 |

The mean loses the difference between all three. A and C also have the same sum. Adding a squared feature distinguishes this particular set of examples. That does not prove the rule can distinguish every possible bag.

</details>

## 3. Mask a future token

A model reads three tokens in order. For the second token, the unmasked attention weights are $(0.2,0.3,0.5)$. The values are $(10,20,100)$.

Find the weighted average. Then apply a causal mask, setting the last weight to zero and dividing the remaining weights by their sum. What is the new result? Could changing the third value affect it?

<details>
<summary>Show the answer</summary>

Full attention gives $0.2(10)+0.3(20)+0.5(100)=58$.

The remaining weights add to 0.5. Dividing them by 0.5 gives $(0.4,0.6,0)$. The new result is $0.4(10)+0.6(20)=16$. The third value has weight zero. In a transformer the mask is normally applied to the scores before softmax, which produces this renormalization.

</details>

## 4. Test a vector operation

Let $v=(1,0)$ represent a force. Rotate it 180° to get $Rv=(-1,0)$. ReLU sets negative coordinates to zero.

Compare applying ReLU before the rotation with applying it after. Does coordinate-wise ReLU respect this rotation? What if we multiply the vector by its length instead?

<details>
<summary>Show the answer</summary>

ReLU first gives $(1,0)$, which rotates to $(-1,0)$. Rotation first gives $(-1,0)$, which ReLU changes to $(0,0)$. The two results differ, so the operation fails this equivariance test.

Rotation preserves length. Scaling by length therefore gives the same rotated result in either order. In this example the length is 1. For any vector, the reason is that the scalar multiplier stays the same while the vector rotates.

</details>

## 5. Compare two heat rules

Start with the path A — B — C and temperatures $(2,5,2)$. Use a time step of one quarter. Compute every update from the original temperatures.

- **Sum rule.** Add a quarter of the sum of the differences between each neighbor and the current node.
- **Average rule.** Add a quarter of the difference between the neighbors’ average and the current node.

Which rule keeps the ordinary total fixed? For the other rule, check the total when B counts twice.

<details>
<summary>Show the answer</summary>

Each endpoint has one neighbor, so both rules add $3/4$ there.

B has two neighbors. The sum rule adds $(-3-3)/4=-1.5$. The average rule adds $(2-5)/4=-0.75$.

| Rule | New temperatures | Ordinary total | Degree-weighted total |
| --- | --- | ---: | ---: |
| Before the step | $(2,5,2)$ | 9 | 14 |
| Sum | $(2.75,3.5,2.75)$ | 9 | 12.5 |
| Average | $(2.75,4.25,2.75)$ | 9.75 | 14 |

For the sum rule, each transfer across an edge cancels in the ordinary total. For the average rule, multiplying each change by the node’s degree cancels the division by that degree. The weighted total stays fixed.

</details>

## 6. Keep an image edge sharp

A pixel with brightness 10 has neighbors of brightness 10 and 90. Compare two ways to update it.

1. Give all three pixels equal weight.
2. Give the first two pixels weight 0.45 each and the bright pixel weight 0.10.

Which result keeps the dark side closer to its original brightness? What is the trade-off if the bright pixel is actually noise?

<details>
<summary>Show the answer</summary>

The uniform average is $(10+10+90)/3=110/3$, about 36.7. The weighted average is $0.45(10)+0.45(10)+0.10(90)=18$.

The second rule better preserves the dark side of the boundary. If the bright pixel is an error, downweighting it helps this dark pixel, but the same rule may also prevent the bright pixel itself from being corrected by its dark neighbors. Whether to smooth across a boundary depends on what the difference represents.

</details>

## 7. Check a circular filter

Take a ring with values $(1,2,3,4)$. At every position, produce the current value minus the value immediately to the left. The left neighbor of the first position is the last one.

Compute the result. Now shift the input right by one place and repeat. Does the output shift in the same way?

<details>
<summary>Show the answer</summary>

The first result is $(1-4,2-1,3-2,4-3)=(-3,1,1,1)$.

The shifted input is $(4,1,2,3)$. The result is $(4-3,1-4,2-1,3-2)=(1,-3,1,1)$. This is exactly the original output shifted right by one. The shared filter is equivariant to this shift.

**Extension.** The outputs always add to zero because every input appears once with a plus sign and once with a minus sign. This filter removes a constant offset.

</details>

## 8. Find the graph frequency

On A — B — C, the unnormalized Laplacian takes a signal $(a,b,c)$ to $(a-b,2b-a-c,c-b)$. Apply it to the patterns $(1,1,1)$ and $(1,-2,1)$. Which one changes more quickly under heat diffusion?

Now write the temperature signal $(2,5,2)$ as a constant level plus a multiple of the second pattern. What remains after a long time?

<details>
<summary>Show the answer</summary>

For the constant pattern the result is $(0,0,0)$. For the second pattern it is $(3,-6,3)$, exactly three times the input. Their eigenvalues are 0 and 3 respectively. The second pattern decays while the constant stays fixed.

$$
(2,5,2)=3(1,1,1)-(1,-2,1)
$$

The part that varies across edges fades away, leaving $(3,3,3)$. The original total was 9, so the common value must be 3 under this rule.

</details>

[Return to Session 2](01-geometric-deep-learning.md#b--from-tokens-to-diffusion) · [Session 3 notes on diffusion geometry](afternoon.md)
