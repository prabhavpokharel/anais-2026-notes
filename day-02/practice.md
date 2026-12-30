# Day 2 · Session 1 practice

[Study notes](01-tensors.md) · [Timestamped transcript](transcript.md) · [Lecture slides](slides/01-tensors.pdf)

Use pencil and paper. The first three exercises use the 3 × 4 × 2 image from slide 6. Count rows, columns and bands starting at 1.

## 1. Find a slice and a fiber

```text
Band 1           Band 2
1   4   7  10    13  16  19  22
2   5   8  11    14  17  20  23
3   6   9  12    15  18  21  24
```

1. Find $X_{3,2,2}$.
2. List the fiber at row 1, column 4 across both bands.
3. What is the shape of the slice at column 2? Write its values with rows down the page and bands across it.

[Review the axes at 03:15](transcript.md#0315--from-vectors-to-video)

<details>
<summary>Show the answer</summary>

1. Row 3, column 2 of band 2 is **18**.
2. The fiber is **[10, 22]**. Only the band index changes.
3. Fixing the column leaves the row and band indices free. The slice has shape **3 × 2**.

```text
4  16
5  17
6  18
```

</details>

## 2. Unfold the image

You want a matrix where each column contains all measurements from one pixel.

1. Which mode should you unfold along? What is the matrix shape?
2. Write the first three columns when you move down the first image column before going right.
3. If you add a third band, how does the shape change?

[Review unfolding at 08:07](transcript.md#0807--flattening-and-unfolding)

<details>
<summary>Show the answer</summary>

Choose **mode 3**, the band axis. Each of the 12 pixels contributes a column with two values. The shape is **2 × 12**.

```text
 1   2   3
13  14  15
```

A third band adds one measurement per pixel. The new matrix has shape **3 × 12**, with 36 entries.

</details>

## 3. Mix the bands

Apply this matrix along mode 3 of the original image.

```text
U = [ 0.5  0.5 ]
    [  -1    1 ]
```

1. What does each row of $U$ calculate?
2. Find both outputs at row 3, column 2.
3. What is the shape of the result? What pattern do you expect in the second output slice?

[Review the mode product at 12:53](transcript.md#1253--which-product-do-we-need)

<details>
<summary>Show the answer</summary>

The first row averages the two bands. The second subtracts band 1 from band 2. At row 3, column 2 the inputs are 6 and 18. The outputs are $(6+18)/2=12$ and $18-6=12$.

The shape is **3 × 4 × 2** because $U$ produces two values per pixel. Every entry in the second slice is 12. A single difference describes the relationship between the two images.

</details>

## 4. Score two patches with two filters

The arrays below each have two rows and two columns. Compute the score of each patch against each filter by multiplying matching entries and adding.

```text
Patch A   Patch B   Filter 1   Filter 2
1  2      4  3       1  0      -1  1
3  4      2  1       0  2      -1  1
```

Write the result as a matrix with patches as rows and filters as columns. Which indices disappear during the contraction?

[Review contraction at 16:00](transcript.md#1600--contraction-and-network-diagrams) · [Day 1 edge exercise](../day-01/session-2-practice.md#3-find-an-edge)

<details>
<summary>Show the answer</summary>

Filter 1 gives $1+2(4)=9$ for A and $4+2(1)=6$ for B. Filter 2 adds the differences between the right and left entries of each row. It gives $(2-1)+(4-3)=2$ for A and $(3-4)+(1-2)=-2$ for B.

```text
     Filter 1   Filter 2
A       9          2
B       6         -2
```

The row and column indices inside each patch disappear into the sum. Patch and filter identities remain.

</details>

## 5. Reconstruct a rank-one tensor

A CP component uses $a=[1,2,3]$, $b=[1,2,3,4]$ and $c=[1,2]$. Its entries are $X_{ijk}=a_i b_j c_k$.

1. Calculate $X_{3,4,1}$ and $X_{3,4,2}$.
2. Can this component describe a second band that is twice the first everywhere except at one pixel?
3. How many numbers do you store for one component? What about two?

[Review CP at 32:53](transcript.md#3253--cp-decomposition-and-an-eeg-example)

<details>
<summary>Show the answer</summary>

The entries are $3(4)(1)=12$ and $3(4)(2)=24$. Every location has the same scaling between bands, so this component cannot describe the exception.

One component stores $3+4+2=9$ numbers. Two store **18**. A second component could isolate the exceptional pixel by using row and column vectors with a single nonzero entry each and a band vector with zero in band 1.

</details>

## 6. Try two orders for a tensor train

Each of four indices $i,j,k,\ell$ can be 1 or 2. Set $X_{ijk\ell}=1$ when $i=j$ and $k=\ell$. Set it to zero otherwise.

Group the first two indices as the row of a matrix and the last two as the column. Use the pair order 11, 12, 21, 22.

1. Write the matrix for order $i,j,k,\ell$.
2. Write it again for order $i,k,j,\ell$.
3. Which order uses a smaller middle link in an exact tensor train?

[Review the larger example on slide 20](01-tensors.md#why-the-order-of-the-axes-matters)

<details>
<summary>Show the answer</summary>

For the first order, a row or column can contain a 1 only when its two indices match. For the second order, the row pair has to match the column pair.

```text
(i,j) vs (k,l)    (i,k) vs (j,l)
1  0  0  1        1  0  0  0
0  0  0  0        0  1  0  0
0  0  0  0        0  0  1  0
1  0  0  1        0  0  0  1
```

The first matrix has just one independent row, so its rank is **1**. The identity matrix has four independent rows, so its rank is **4**. Keeping the matched indices together gives the smaller middle link.

</details>

## 7. Recover a missing band

A rank-one model says band 2 is a constant multiple of band 1. Band 1 has rows $[1,2]$ and $[3,4]$. The only observed value in band 2 is 6 at row 1, column 2.

1. What multiplier fits the observation? Estimate the missing values.
2. What happens if the entire second band is missing?
3. What could a second sensor contribute?

[Review the broken-camera example at 51:00](transcript.md#5100--when-an-entire-view-is-missing)

<details>
<summary>Show the answer</summary>

At the observed pixel, the multiplier is $6/2=3$. The completed second band has rows **[3, 6]** and **[9, 12]** under the model.

With no observations in band 2, any multiplier fits the available data. An aligned sensor could supply a matching measurement or a known relationship between bands. Shared outlines alone leave the brightness scale unknown.

</details>

## 8. Choose a weight budget

A model predicts one number from a 32 × 24 × 50 tensor. Ignore the bias. You have room for 600 weights.

1. Can you fit a dense coefficient tensor?
2. How many CP terms fit if each term has one vector per axis?
3. Can Tucker ranks $(5,5,5)$ fit? What about $(5,5,4)$?
4. How would you choose between two models that fit the budget?

[Review the regression example](01-tensors.md#how-does-a-tensor-make-a-prediction)

<details>
<summary>Show the answer</summary>

The dense model needs $32(24)(50)=38,400$ weights. Each CP term needs $32+24+50=106$. Five terms need **530** weights and six need **636**, so five fit.

Tucker ranks $(5,5,5)$ need $530+125=655$ weights. Ranks $(5,5,4)$ need $32(5)+24(5)+50(4)+5(5)(4)=580$, which fits.

Train the two candidates on the same data and compare prediction errors on a separate validation set. The best choice depends on which structure the data supports.

</details>

[Continue to Day 2 alignment](02-alignment.md) · [Explore graph structure on Day 3](../day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs)
