# Tensor computing for machine learning · Day 2 Session 1

Prof. Yipeng Liu · ANAIS 2026 · December 29 · 08:30–10:00

[Study notes](01-tensors.md) · [Lecture slides](slides/01-tensors.pdf) · [Eight exercises](practice.md)

This edited transcript paraphrases the lecture. Times refer to the recording, which ends at 1:22:12. The edit removes repeated phrases, connection checks and closing logistics. Headings, slide references and links are editorial additions. The slides clarify technical names and formulas. The opening fragment starts mid-sentence.

## 00:00 · Introduction

**Host.** It’s my pleasure to introduce Professor Yipeng Liu from the University of Electronic Science and Technology of China. His research focuses on tensor optimization for machine learning. His books include *Tensor Computation for Data Analysis* and *Tensor Regression*.

**Lecturer (01:21).** Thank you to the organizers. I had hoped to be with you in person, but the weather forced my flight back to Chengdu. Today I’ll introduce tensor operations, data preparation and decomposition, then show how to apply these ideas to machine learning.

## 03:15 · From vectors to video

*Slides 3–5*

You already know vectors and matrices from linear algebra. A vector arranges numbers along one direction. A matrix has rows and columns. Add a third direction and you can picture a box of numbers. These are tensors of orders one, two and three.

Look at this video meeting. We have height, width, color and time. A color video is naturally a fourth-order tensor. A hyperspectral image has two spatial directions and a wavelength axis. In a brain recording we might have electrodes, frequency, time and trial. In wireless sensing we might have transmitting antennas, receiving antennas, subcarriers and packets.

Each direction has a meaning. We can use that meaning when we choose how to analyze the data.

## 08:07 · Flattening and unfolding

*Slides 5–7*

We often turn signals into vectors or matrices because we have good tools for matrix computation. To make a vector, we can take the columns one after another. To make a matrix, we can put slices side by side.

Take the 3 × 4 × 2 example. The first two frontal slices are each 3 × 4. Putting them side by side gives a 3 × 8 matrix. We can also arrange the data so the columns are the original row fibers or the tubes running through the slices.

Two entries that were neighbors in the original array may end up far apart in a vector. We can recover their positions if we know the ordering. The question is whether we can work directly with the relationships along each direction.

## 12:53 · Which product do we need?

*Slide 8*

Addition and subtraction work entry by entry. Multiplication gives us several choices. For an inner product, multiply corresponding entries and add all the products. For an outer product, keep the indices of both inputs. Combining tensors of orders $P$ and $Q$ this way gives order $P+Q$.

A mode product applies a matrix in one direction. In a third-order tensor we can choose any of three directions. The rows of the matrix tell us which linear combinations of slices to form. Each direction can have its own matrix.

## 16:00 · Contraction and network diagrams

*Slides 9–10*

Suppose $A$ has indices $i,j,k$ and $B$ has indices $j,k,\ell$. Match the two shared directions, multiply and sum over $j$ and $k$. The result has indices $i,\ell$. This is a tensor contraction.

We can draw an array as a node with one line for each index. A scalar has no lines, a vector has one and a matrix has two. Join two lines to indicate a sum over a shared index. The lines left free give the output dimensions.

Ordinary matrix multiplication is one example. The diagram also lets us see what happens when a matrix acts on one mode of a larger tensor.

## 20:20 · Structured tensors and the t-product

*Slides 11–15*

We can define diagonal, symmetric and Hankel tensors. There are also products that work through a transform. The t-product for three-way data uses circular convolution along the third direction. With this product we can define an identity tensor, a transpose and orthogonality.

For today, concentrate on the mode product and contraction. These will help you follow the decomposition examples.

## 22:41 · How should we build a tensor?

*Slides 16–18*

The simplest way is to keep the measured axes. A series of three-dimensional magnetic resonance volumes gives us a fourth axis for time.

Sometimes we can expose a useful pattern by adding an axis. Take a speech signal and form overlapping windows. Arrange the windows into a matrix with Hankel structure. We can also transform signals before stacking them, for example by making a spectrogram for each channel.

For images, we can arrange pixels by spatial scale or extract patches. Find patches that look similar, group them and stack them into a small tensor. We can denoise each group together. This is related to the idea behind BM3D image denoising.

## 27:34 · The order of the modes

*Slides 19–20*

When we prepare data, the way we center the observations can affect the information we keep. The ordering of modes also matters, especially for tensors with four or more directions. Different orders can give different results when we fit a model. Think about which directions belong together before choosing an order.

## 29:07 · From matrix SVD to Tucker decomposition

*Slides 21–28*

Think of the singular value decomposition of a matrix. We write the matrix using two orthogonal factors and a diagonal matrix of singular values. These smaller pieces are useful in principal component analysis and other signal processing tasks.

For a third-order tensor, we can use a core tensor $G$ and three factor matrices, one for each direction. This is the Tucker model. We apply the matrices to the core using mode products.

Higher-order singular value decomposition, or HOSVD, gives us a way to compute the factors. We can then use higher-order orthogonal iteration, or HOOI, to improve the fit by updating one factor at a time.

## 32:53 · CP decomposition and an EEG example

*Slides 29–34*

You may see the names CANDECOMP, PARAFAC or canonical polyadic decomposition. We use CP or CPD for this model. Start with three vectors. Their outer product gives a rank-one tensor. Add a few such tensors to approximate a larger one.

Collect the vectors for each direction into a matrix. Each component uses one column from each matrix. We can update one matrix while keeping the others fixed.

A useful property is that under suitable conditions we can identify the components up to reordering and rescaling. That matters when we want to interpret the factors.

Consider an EEG recording. One component might have a spatial pattern, a time course and a spectrum. These three vectors describe one contribution to the recording. A few components can represent different patterns in the data.

## 36:30 · When a rank-one term is too restrictive

*Slides 35–40*

Sometimes a single outer product cannot describe the feature we want. We can let a component have more than one pattern along a direction. In a block term decomposition, each component can have its own small core and factors.

Now imagine an RGB camera and an infrared camera with different resolutions. Their data may have different numbers of features. An irregular block term model can link the views through the samples they share while allowing each view its own feature dimensions.

## 39:48 · Tensor networks

*Slides 41–51*

For a tensor with many directions, we can arrange the factors in a tree. Another option is a tensor train, where the factors form a chain. The middle cores have a link to each neighbor and one free index. The end cores have just one neighbor.

We can carry out a large computation by contracting small factors in sequence. This can save considerable work. Other arrangements include rings, grids and networks with connections learned from the data. Each additional connection has a cost.

## 43:05 · Choosing a decomposition

*Slides 52–59*

Which decomposition is suitable? It depends on the structure of your data and how much computation you can afford. A CP model may be a good starting point when speed matters. A ring or a more connected network may give more flexibility when approximation accuracy matters.

Compare the results on the brain data in the slides. Different kinds of data can favor different models. There are also transform-based methods such as the t-SVD, along with hierarchical tensor rings and other extensions.

## 45:24 · A connection to graphs

In a graph course you may encounter the graph Laplacian and its eigenvectors. What if a connection involves several vertices at once? A hypergraph gives us a way to describe such relationships. Tensor methods offer another way to study the resulting structure and extract features.

## 47:50 · Completing a partially observed tensor

*Slides 60–64*

Imagine a table of users and movies. Each user has rated only a few films. We want to estimate the missing ratings to help make recommendations. A low-rank model can capture common preferences. We can add another direction for the month of the rating.

The same idea applies to images. Choose a model such as CP or Tucker and fit it to the observed entries. The model supplies estimates for the missing ones. The slides show examples where very few image entries were available and the recovered images still retained much of the structure.

## 51:00 · When an entire view is missing

*Slides 65–68*

Suppose we have three cameras in a classroom and one breaks down. We have no measurements from that camera. That is different from losing scattered pixels in each view.

We can look for another source of information. An infrared image or a depth map might tell us where objects and edges are. We can use shared structure to help estimate the missing view. With multispectral images, some wavelength bands can help us recover others.

## 53:11 · Robust principal component analysis

*Slides 69–74*

We can split a matrix into a low-rank part and a sparse part. The low-rank part captures relationships between rows or columns. The sparse part contains a small number of nonzero entries. Even a few large errors can interfere with an ordinary low-rank approximation.

We can extend this idea to a tensor. Write the data as $X=L+E$, where $L$ has low rank and $E$ is sparse. We can use tensor decompositions to estimate the two parts.

## 55:02 · Lighting, motion and noisy images

*Slides 75–80*

Take photographs of a person under different lighting conditions. We can stack the images and try to separate common facial appearance from lighting effects. The lecture’s examples show how this can improve detection of facial features.

In a video, we may want to track moving objects. A background that changes little across frames can be modeled by a low-rank component. When moving objects occupy a small part of the image, they can appear in the sparse component.

Another example shows an image whose small perturbations change a neural network’s prediction. A preprocessing step can extract principal structure before classification. The slides also show online methods for processing a sequence of frames.

## 1:01:17 · Grouping images without labels

*Slides 81–86*

Suppose we have many photographs and want to group those of the same person. Subspace clustering is an unsupervised approach. We can express one sample using other samples and learn a matrix that describes these relationships. With tensors we can learn relationships along several modes. We then use the resulting similarities for clustering.

## 1:02:42 · Regression with tensor inputs and outputs

*Slides 87–105*

In ordinary regression we use training data to estimate coefficients that relate an input to a response. What if the input is a tensor? What if the response is a tensor too?

We can contract the input $X$ with a coefficient tensor $W$. For a scalar prediction we sum over all input directions. For a tensor response we keep the output directions free.

A large coefficient tensor can be expensive. If we decompose it, we can work with small factors instead of building the full array. This is the main idea to remember from the diagrams. The examples include forecasting and predicting human motion from recorded trajectories.

## 1:08:24 · Classification

*Slides 106–116*

A linear classifier separates two groups using a score such as $w^\top x+b$. We can extend this to tensors by applying a projection along each direction. The resulting score can also be written as an inner product with a coefficient tensor.

This gives us tensor versions of logistic regression, discriminant analysis and support vector machines. For nonlinear problems we can transform the input first. Examples in the slides include classifying fMRI recordings, using EEG connectivity and analyzing speech from several vowels.

## 1:13:57 · Tensor operations in neural networks

*Slides 117–123*

A typical neural layer forms a linear combination and applies a nonlinear activation. With a matrix input we can use two linear maps, one along each direction. With a third-order tensor we can use three. The resulting tensor becomes the input to the next layer.

We can also compress the weight arrays. A fully connected layer can use tensor train cores. A convolutional layer can use a CP decomposition of its kernels. Recurrent networks can factor their input projections, and attention heads in a transformer can share Tucker factors.

The aim is to reduce storage and computation by working directly with those smaller factors.

## 1:18:07 · Further reading and research

*Slides 124–125*

For the basic operations, start with *Tensor Computation for Data Analysis*. For machine learning applications, see *Tensor Regression*. The edited collection on tensors for data processing brings together several research groups.

My group works on efficient training, interpretable models and applications in imaging, robotics and healthcare. I hope this introduction helps you recognize where tensor methods might be useful in your own work.

[Lecturer’s reading list](../pre-reads.md#tensor-computing) · [Practice with solutions](practice.md) · [Continue to Day 2 Session 2](02-alignment.md) · [Session 2 transcript](session-2-transcript.md)
