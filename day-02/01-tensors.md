# Tensor computing for machine learning

Prof. Yipeng Liu · Day 2, session 1

[Lecture slides · Tensor Computing for Machine Learning](slides/01-tensors.pdf) · 125 pages

## What does each axis mean?

Think of a single temperature as a number, a day of hourly readings as a list, and a week of readings as a table with one row per day. Now keep a table for each weather station. The result is a **tensor**, an array indexed by station, day and hour. To locate one reading you need all three indices.

A multispectral image has rows, columns and wavelength bands. Each axis is a **mode**. Fix two indices and vary the third to get a fiber. Fix just the band to get a two-dimensional slice. Unfolding turns the tensor into a matrix by grouping indices. The entries survive the reshape, but the choice of grouping affects which relationships are easy to model. (pp. 3–10)

For a 3 × 4 × 2 tensor, the three single-mode unfoldings have shapes 3 × 8, 4 × 6 and 2 × 12. A contraction pairs axes across tensors and sums over the paired indices. Matrix multiplication is the familiar case.

## Three ways to represent structure

| Model | Representation | What the rank controls |
| --- | --- | --- |
| Tucker | A core tensor and a factor matrix for each mode | The dimension kept along each mode |
| CP | A sum of outer products, each using one vector per mode | The number of rank-one terms |
| Tensor train (TT) | A chain of cores joined by shared indices | The size of each connection between cores |

Tucker can use a different number of components for space and wavelength. CP ties the components together by index. In both cases, an iterative fit can update one factor while holding the rest fixed. (pp. 21–33, 45)

**Why axis order matters.** For $X_{ijkl}=\delta_{ij}\delta_{kl}$, each index runs from 1 to 8. Grouping $(i,j)$ against $(k,l)$ gives an outer product of two vectors, so the middle unfolding has rank 1. Grouping $(i,k)$ against $(j,l)$ gives a 64 × 64 identity matrix. The same tensor now needs a middle TT rank of 64. (p. 20)

## Missing data and side information

With scattered missing entries, each wavelength band can still have observations to constrain its factor weights. If an entire band is missing, those weights are undetermined in the CP example. An auxiliary sensor can help when it shares spatial structure with the target image. Misaligned sensors can put a reconstructed edge in the wrong place. (pp. 65–68)

**Transfer question.** In a user × movie × month ratings tensor, which factor could a movie × genre matrix help estimate? The movie factor is shared across both datasets. (p. 66)

[Lecturer’s readings on tensor computing](../pre-reads.md#tensor-computing) · [Next: how the same idea appears in graphs](../day-03/01-geometric-deep-learning.md#a--symmetry-sets-and-graphs)
