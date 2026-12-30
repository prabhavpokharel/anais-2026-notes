# Day 3 · Session 3 practice

[Diffusion geometry notes](afternoon.md) · [Edited transcript](session-3-transcript.md) · [Slides](slides/03-diffusion-geometry.pdf)

Try these eight questions with a pencil. The first four build intuition for curved spaces. The next three use the heat-kernel method on slide 86. The last uses the two-room example. The small datasets are practice examples.

## 1. Count the directions

A camera records a 28 × 28 grayscale image of a dot. The dot can slide horizontally and vertically, and its brightness can vary independently. Its shape and size stay fixed.

How many numbers describe a full image? How many independent controls describe the dot? What happens to the second count if the dot must stay on a circular track and its brightness is fixed?

<details>
<summary>Show the answer</summary>

The image has $28\times28=784$ pixel values. The dot has three independent controls, horizontal position, vertical position and brightness. If these vary smoothly and independently, the local dimension is three.

On the track, with brightness fixed, one angle specifies where the dot is. The local dimension is one. The image still has 784 values. This illustrates the difference between the ambient and intrinsic dimensions from slides 8–14.

</details>

## 2. Find a midpoint that stays on the circle

A point travels on the unit circle from $(1,0)$ to $(0,1)$. Find the midpoint of the straight path. Then find the midpoint of the shorter arc. Which one satisfies $x^2+y^2=1$?

**Hint.** Both midpoints have equal horizontal and vertical coordinates.

<details>
<summary>Show the answer</summary>

The straight midpoint is $(1/2,1/2)$. Its squared radius is $1/4+1/4=1/2$. It falls inside the circle.

For the arc midpoint, write the point as $(a,a)$. Then $2a^2=1$, giving $a=1/\sqrt2$ on the positive arc. The point $(1/\sqrt2,1/\sqrt2)$ lies on the circle. This is the same issue as the two paths between handwritten digits on slides 24–28.

</details>

## 3. Project the arrow

Stand at $(1,0)$ on a unit circle. The tangent line points vertically. Your target is $(0,1)$.

1. Subtract your position from the target to get the arrow toward it.
2. Keep only the tangent component. What arrow remains?
3. Take a straight step of length 0.1 along that arrow. Are you still exactly on the circle?
4. What happens if the goal is $(-1,0)$ instead?

<details>
<summary>Show the answer</summary>

The arrow is $(-1,1)$. Its vertical component is $(0,1)$. Taking the step gives $(1,0.1)$, whose squared radius is $1+0.01=1.01$. The tangent gives a direction for an infinitesimal step. A finite straight step can drift away from the surface.

For the opposite goal the arrow is $(-2,0)$. Its tangent component is zero. A path exists along either semicircle, but the projected rule in slide 68 stalls at the start.

</details>

## 4. Which way does a cloud spread?

Four equally likely displacements are $(1,1)$, $(-1,-1)$, $(2,2)$ and $(-2,-2)$. What is their mean? What line contains all the endpoints? Calculate the average of $x^2$, $y^2$ and $xy$.

<details>
<summary>Show the answer</summary>

The mean is $(0,0)$ because opposite steps cancel. Every endpoint lies on the line $y=x$. For each of the three quantities the average is $(1+1+4+4)/4=2.5$.

The covariance matrix has 2.5 in every entry. Multiplying it by $(1,1)$ gives $(5,5)$. Multiplying it by $(1,-1)$ gives $(0,0)$. The direction $(1,1)$ captures the spread. The perpendicular direction has no spread. Compare this with the thin line on slide 78.

</details>

## 5. Build a random walk from distances

Start at $y=0$ and allow three destinations, $-1$, $0$ and $1$. Use the heat-kernel weight $w(x)=\exp(-(x-y)^2/(4t))$. Choose $t=1/(4\ln 2)$ so that a point one unit away has weight $1/2$.

1. Find the three weights and normalize them to probabilities.
2. What is the chance of staying at zero?
3. Compute the expected squared displacement and divide it by $2t$ as on slide 86.

<details>
<summary>Show the answer</summary>

The weights are $(1/2,1,1/2)$. Their sum is 2. The probabilities are $(1/4,1/2,1/4)$, so the chance of staying at zero is one half.

The expected squared displacement is $(1/4)(1)+(1/2)(0)+(1/4)(1)=1/2$. Dividing by $2t$ gives $1/(4t)=\ln 2$, about 0.693. This finite-sample estimate need not equal the ideal one-dimensional projection of 1.

</details>

## 6. What changes when the neighborhood grows?

Use the same three destinations as in Exercise 5. Increase $t$ until the two neighbors each have weight $3/4$. The center still has weight 1.

What probability does the walk now assign to moving away from zero? How does this compare with Exercise 5? If the data lie on a folded sheet, what could go wrong with a very broad neighborhood?

<details>
<summary>Show the answer</summary>

The total weight is $3/4+1+3/4=5/2$. Each neighbor has probability $3/10$. Together they have probability $3/5$, or 60%, compared with 50% in Exercise 5.

Increasing $t$ makes distant observations more competitive. Two points on different folds can be close in the surrounding space even when a path along the sheet between them is long. A broad kernel can mix these folds and give a misleading local direction.

</details>

## 7. Why does the network learn an average?

A network sees the same noisy input on several training examples. For one matrix entry, the target is 1 on three examples and 5 on one example. It must make the same prediction $m$ each time.

Compare the mean squared errors for $m=1$, $m=2$ and $m=3$. Which prediction is best? How does this relate to slides 94–96?

<details>
<summary>Show the answer</summary>

| Prediction | Sum of squared errors | Mean squared error |
| --- | ---: | ---: |
| 1 | $3(1-1)^2+(5-1)^2=16$ | 4 |
| 2 | $3(1-2)^2+(5-2)^2=12$ | 3 |
| 3 | $3(1-3)^2+(5-3)^2=16$ | 4 |

The best prediction is the average $(1+1+1+5)/4=2$. In general the error here is $(m-2)^2+3$, so 2 minimizes it over all possible values. The lecture applies this idea entry by entry to the matrix of displacement products. A target that occurs more often contributes more to the average.

</details>

## 8. Choose a goal in the two-room world

The image difference is 24.9 for each goal. The travel distances are 48 for A and 237 for B. Assume the agent can cover one unit of distance per action, has a budget of 100 actions, and follows a shortest available route.

Which goal can it reach? How many more actions does B need than A? What would a model need to learn to avoid suggesting a path straight through the wall?

<details>
<summary>Show the answer</summary>

A is reachable with 52 actions to spare. B needs 137 more actions than the budget permits. The difference between the routes is $237-48=189$ actions. The identical image differences give no way to make this choice.

The model needs information about possible transitions, including where the wall blocks movement and where the doorway permits it. A sequence of observations and actions can reveal that structure. Compare the world and learned maps on slide 112.

</details>

[Return to the study notes](afternoon.md) · [Read the transcript](session-3-transcript.md) · [GDL lab prompts](afternoon.md#16001800--gdl-lab)
