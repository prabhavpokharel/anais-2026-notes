# Tensor computing for machine learning

Prof. Yipeng Liu · Day 2, Session 1 · December 29, 2026

[Lecture slides · 125 pages](slides/01-tensors.pdf) · [Edited transcript with timestamps](transcript.md) · [Eight exercises with solutions](practice.md)

**One camera stops recording. Can we recover its view from the others?** Start by asking what the measurements share. A building’s outline might appear in several images, while its brightness depends on the camera. Tensor methods let us model the shared pattern and the differences separately.

[Axes](#what-does-each-axis-mean) · [Products](#how-do-we-combine-values) · [Decompositions](#three-ways-to-represent-structure) · [Missing data](#missing-data-and-side-information) · [Prediction](#how-does-a-tensor-make-a-prediction)

## What does each axis mean?

Think of a single temperature as a number, a day of hourly readings as a list, and a week of readings as a table with one row per day. Now keep a table for each weather station. The result is a **tensor**, an array indexed by station, day and hour. To locate one reading you need all three indices.

The **order** of a tensor counts its axes, also called **modes**. A vector has order one. A matrix has order two. An RGB video has order four if we index it by height, width, color and time. Its **shape** gives the length of each axis. (Slides 3–5, [03:15](transcript.md#0315--from-vectors-to-video))

### Read the 3 × 4 × 2 example

Imagine two images of the same scene, each with three rows and four columns. The third axis tells us which wavelength band we are looking at. Slide 6 uses these values.

```text
Band 1           Band 2
1   4   7  10    13  16  19  22
2   5   8  11    14  17  20  23
3   6   9  12    15  18  21  24
```

Use one-based indices. The entry $X_{2,3,1}=8$ is in row 2, column 3 of band 1. Fix the band and you see a whole **slice**. Fix the row and column and you get a **fiber** running through the bands, here $[8,20]$.

**Unfolding** makes a matrix by putting fibers into columns. For each choice of mode, that mode determines the number of rows. Multiply the remaining lengths to get the number of columns.

| Mode that varies | First column | Matrix shape |
| --- | --- | --- |
| Row | 1, 2, 3 | 3 × 8 |
| Column | 1, 4, 7, 10 | 4 × 6 |
| Band | 1, 13 | 2 × 12 |

All three matrices contain the same 24 numbers. The band unfolding puts the two measurements from each pixel together. That makes it convenient to study how the bands vary together. (Slides 6–7, [08:07](transcript.md#0807--flattening-and-unfolding))

## How do we combine values?

| Operation | What to do | Example |
| --- | --- | --- |
| Inner product | Multiply matching entries and sum | $[1,2]$ and $[3,4]$ give $1(3)+2(4)=11$ |
| Outer product | Keep every pair of indices | The same vectors give a matrix with rows $[3,4]$ and $[6,8]$ |
| Mode product | Apply a matrix along one axis | Average the two bands at every pixel |
| Contraction | Sum over shared indices | Compare every image patch with every filter |

For the band average, use the one-row matrix $U=[0.5,0.5]$. The mode-3 product $X\times_3 U$ changes the shape from 3 × 4 × 2 to 3 × 4 × 1. At row 2, column 3, it gives $0.5(8)+0.5(20)=14$. The same rule applies at every pixel. (Slide 8, [12:53](transcript.md#1253--which-product-do-we-need))

### Connect contraction to a CNN

Suppose $A$ holds $I$ patches, each with $J$ rows and $K$ columns. Let $B$ hold $L$ filters of the same size. The score of patch $i$ against filter $\ell$ is

$$
C_{i\ell}=\sum_{j=1}^{J}\sum_{k=1}^{K} A_{ijk}B_{jk\ell}.
$$

The row and column indices disappear into the sum. The patch and filter indices remain, giving an $I\times L$ matrix of scores. Slide 9 uses a patch with rows $[1,2]$ and $[3,4]$ and a filter with rows $[1,0]$ and $[0,2]$. The score is $1(1)+4(2)=9$. This is the same multiply-and-add operation you used in [Day 1’s filter example](../day-01/02-computer-vision.md#from-pixels-to-feature-maps). (Slides 9–10, [16:00](transcript.md#1600--contraction-and-network-diagrams))

### Prepare the data for the question

Overlapping windows turn a signal $[2,4,6,8]$ into rows $[2,4,6]$ and $[4,6,8]$. This is a **Hankel matrix**. The same reading appears along an anti-diagonal. Such an arrangement makes repeated patterns easy to compare.

Centering can change what a model learns. Two sensors record $[10,12]$ and $[20,22]$. Subtract each sensor’s own average and both become $[-1,1]$. We kept the change over time and lost the difference in baseline. Decide which information matters for the prediction. (Slides 16–19, [22:41](transcript.md#2241--how-should-we-build-a-tensor))

## Three ways to represent structure

| Model | Representation | What the rank controls |
| --- | --- | --- |
| Tucker | A core tensor and a factor matrix for each mode | The dimension kept along each mode |
| CP | A sum of outer products, each using one vector per mode | The number of rank-one terms |
| Tensor train (TT) | A chain of cores joined by shared indices | The size of each connection between cores |

### CP and Tucker on the same image

Suppose the brightness of a scene varies with row, column and wavelength. A single **CP component** uses three vectors. For row weights $a=[1,2,3]$, column weights $b=[1,2,3,4]$ and band weights $c=[1,2]$, the entry at $(2,3,2)$ is $a_2b_3c_2=2(3)(2)=12$. The second band is twice the first everywhere. This is a rank-one tensor.

The example uses 9 numbers to describe 24 entries. Add another component to represent a second pattern. The **CP rank** is the smallest number of such terms needed for an exact fit. A model with fewer terms can approximate the data. (Slides 29–34, [32:53](transcript.md#3253--cp-decomposition-and-an-eeg-example))

**Tucker** uses a small core to mix patterns across modes. For a 3 × 4 × 2 image with ranks $(2,2,1)$, the factor matrices have shapes 3 × 2, 4 × 2 and 2 × 1. The core has shape 2 × 2 × 1. We store $6+8+2+4=20$ numbers. One band pattern means both images share the same spatial pattern up to scaling. (Slides 21–28, [29:07](transcript.md#2907--from-matrix-svd-to-tucker-decomposition))

### Why the order of the axes matters

A **tensor train** links small arrays in a chain. Each link needs enough capacity to represent the relationships across that cut. Try a tensor with four indices, each running from 1 to 8. An entry is 1 when $i=j$ and $k=l$, and 0 otherwise.

Group $(i,j)$ as the row index and $(k,l)$ as the column index. The two equality tests are independent, so the matrix is an outer product and has rank 1. Group $(i,k)$ against $(j,l)$ instead. Every row has a single 1 in its matching column. That gives a 64 × 64 identity matrix, which needs rank 64. The same data can require very different middle link sizes. (Slides 20 and 45, [39:48](transcript.md#3948--tensor-networks))

When choosing a model, compare the error on measurements you held out and the number of parameters you used. A larger model can fit the training data better while giving worse predictions on new entries. (Slide 52, [43:05](transcript.md#4305--choosing-a-decomposition))

## Missing data and side information

**Tensor completion** fits a model to observed entries and uses it to estimate the missing ones. A missing movie rating means we have no score from that user. Treating it as a zero would tell the model the user disliked the movie. (Slides 60–64, [47:50](transcript.md#4750--completing-a-partially-observed-tensor))

Slide 65 compares two images with 36 missing entries out of 108. With scattered gaps, each band can still have observations to constrain its weights. If an entire band is missing, its weights are undetermined in the CP example. An auxiliary sensor can help when it shares spatial structure with the target image. Misaligned sensors can put a reconstructed edge in the wrong place. (Slides 65–68, [51:00](transcript.md#5100--when-an-entire-view-is-missing))

**Transfer question.** In a user × movie × month ratings tensor, which factor could a movie × genre matrix help estimate? The movie factor is shared across both datasets. Match the movie IDs before combining the data. (Slide 66)

### What if a value is present but wrong?

Robust principal component analysis models $X=L+E$. The low-rank part $L$ captures repeated structure. The sparse part $E$ describes changes at a small number of positions. In a fixed-camera video, a mostly static background can form $L$ while a person walking through the frame contributes to $E$. A moving camera or a crowded scene can break these assumptions. (Slides 69–80, [55:02](transcript.md#5502--lighting-motion-and-noisy-images))

## How does a tensor make a prediction?

Return to [Day 1’s fare model](../day-01/01-machine-learning.md). A linear model multiplies each input by a weight, adds the products and adds a bias. With a tensor input $X$ and matching weights $W$, the same rule gives $\hat y=b+\langle X,W\rangle$.

Flattening both arrays in the same order gives exactly the same score. The savings come from **restricting the weights**. Slide 93 compares three ways to store a 32 × 24 × 50 coefficient tensor.

| Model | Calculation | Weights |
| --- | --- | ---: |
| Dense | 32 × 24 × 50 | 38,400 |
| CP with five terms | 5 × (32 + 24 + 50) | 530 |
| Tucker with ranks (5, 5, 5) | 530 + 5 × 5 × 5 | 655 |

The counts exclude the bias. A smaller model has fewer weights to learn. It also limits the patterns it can represent. Test the prediction error before deciding how much to compress. (Slides 87–105, [1:02:42](transcript.md#10242--regression-with-tensor-inputs-and-outputs))

For **classification**, the sign of the score can select one of two classes. For a **neural layer**, apply a nonlinear activation after the weighted sum. The lecture shows how a tensor train can reduce a 256 × 256 weight matrix from 65,536 numbers to 640. The same idea extends to convolution kernels and transformer attention weights. (Slides 106–123, [1:13:57](transcript.md#11357--tensor-operations-in-neural-networks))

[Try the eight exercises](practice.md) · [Lecturer’s readings](../pre-reads.md#tensor-computing) · [Continue to LLM alignment](02-alignment.md) · [Explore graphs on Day 3](../day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs)
