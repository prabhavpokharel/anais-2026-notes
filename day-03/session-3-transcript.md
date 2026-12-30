# Diffusion geometry · Session 3 edited transcript

Iolo Jones · ANAIS 2026 · December 30 · 14:00–15:30

[Study notes](afternoon.md) · [Slides](slides/03-diffusion-geometry.pdf) · [Exercises](session-3-practice.md) · [Session 2 transcript](session-2-transcript.md)

This reading transcript follows the supplied text in lecture order. It paraphrases the discussion, removes unrelated conversations and repeated phrases, and uses the slides to resolve unclear terminology. The headings, page references and equations are editorial additions. Where the words of a question were unclear, the discussion gives the substance of the answer without inventing a quotation.

## The geometry of a dataset

*Slides 2–7*

This morning we looked at the geometry of a single data point. For example, an image is a grid. We can act on it with transformations and design layers that respect those transformations.

I want to take a different perspective. Imagine the collection of all the images in a dataset. Each image is now one point. What kind of structure does the collection of points have?

Think about the weather. A satellite can record a huge number of measurements, but the temperatures and wind velocities at different places cannot vary independently in arbitrary ways. Physical laws constrain the possible observations.

Or consider a protein moving from a closed state to an open state. The atoms are connected. You cannot move each one wherever you like. The constraints on the possible configurations give the data a kind of geometry. If we can describe it, we can use it to build methods.

## Why a straight line can leave the data

*Slides 8–30*

Take a handwritten digit with 28 by 28 pixels. Pick all the pixel values randomly and you get noise. A digit has a recognizable pattern. Its pixels have to work together to form the strokes.

The manifold hypothesis is that meaningful data occupy a very small part of the space of possible observations. In a two-dimensional visualization of the digit images, you can see how different versions of a handwritten one might lie near a curved shape. We call that shape the data manifold. It can have far fewer dimensions than the space in which we describe the images.

Suppose the data lie on a plane in three dimensions. I can take two points and draw a straight line between them. All the intermediate points remain on the plane.

Now suppose the data lie on a curved surface. The starting point and the endpoint are good, but the straight line in between can leave the surface. How do we find a path that stays near the data?

You can see this in the images. A linear interpolation between two digits fades one into the other. In the middle we see both sets of strokes at once. What we would like is a path that changes the shape of the digit while keeping it meaningful. The same problem arises if we want to move between two configurations of a protein.

## Two ideas from calculus

*Slides 31–50*

How do we talk about the geometry of a curved space? There are two ideas that fit together.

First, curved spaces look flat when you zoom in. We live on the surface of the Earth. Locally we can treat it as a plane and measure angles and distances in the usual way. The sphere sits in three-dimensional space, but the surface itself is two-dimensional.

Second, a smooth function looks linear when you zoom in. Enlarge a small section of a curve until it looks like a line. The slope of that line is the derivative. In differential geometry we use both approximations at once. We linearize the space and we linearize the function.

Start with a function that gives a number at every point. The gradient gives an arrow pointing in the direction of steepest increase. A vector field is a choice of an arrow at every point. Start at one point and follow the arrows. The resulting path is a flow line. We can compute it by taking many small steps.

We can even describe a straight line to a target in this language. Take half the squared distance to a point $x_1$.

$$
f(x)=\tfrac12\|x-x_1\|^2
$$

Its gradient is $x-x_1$, which points away from the target. Follow the **negative** gradient and you move toward the target. This is a rather elaborate way to find a straight line in a plane, but the description will let us generalize the construction.

Another operation is divergence. Start with a vector field and ask how much the arrows spread out locally. Where the field spreads out the divergence is positive. Where it comes together the divergence is negative.

## Projecting onto a tangent space

*Slides 51–65*

A manifold of dimension $d$ looks locally like a $d$-dimensional flat space. The tangent space at a point is the best linear approximation there. A curve has a tangent line. A smooth surface has a tangent plane. The approximation gets better as we look closer to the point.

Suppose I have a function defined in three-dimensional space and I want to know how it changes along a surface. I can take its gradient and project that vector onto the tangent plane. This gives the intrinsic gradient, the gradient along the surface.

Consider a torus, the surface of a doughnut. Take the height as our function. The gradient in the surrounding three-dimensional space points straight up. If we follow that arrow, we can leave the surface. Project the arrow into the tangent plane at each point and we get a field pointing along the torus.

**Discussion on projection.** Once we have fixed the tangent plane, the orthogonal projection is unique. Think of the shadow cast by the arrow onto that plane. A component perpendicular to the plane disappears.

Can the projection be zero? Yes. At the top of the torus, the height gradient points straight out of the surface. Its projection vanishes. That is what we expect at a maximum of the height. The tangent plane is still two-dimensional.

## Following the surface toward a target

*Slides 66–72*

We can return to the interpolation problem. Use the same function measuring the squared distance to the target. At every point, project the direction toward the target into the tangent space. If the path is $\gamma$, the equation becomes

$$
\gamma'(t)=P_{\gamma(t)}(x_1-\gamma(t)).
$$

Here $P_{\gamma(t)}$ is the projection at the current point. In a flat space the projection is the identity, so we recover the straight path. On a curved surface, the projection changes as we move.

This gives us a way of finding an intrinsic path. There can be obstructions on complicated spaces. A projected direction may vanish before we arrive. In a numerical calculation we take small steps, and there is also the question of how closely those steps follow the surface.

We can generalize other operations in the same way. On the torus, a field can spread out in one region and come together in another. We can measure this with divergence. The geometry enters these constructions through the projections.

## What if we only have samples?

*Slides 73–78*

So far we have described the theory. How can we turn it into a method that works with data?

Calculus involves zooming in. On a smooth surface I can keep looking closer and closer. With data there are gaps. If I zoom in far enough on a sample, all I see is that one point. Where can I get the tangent space from?

Imagine starting at a point and taking random steps along the surface. This is related to Brownian motion and to the spread of heat. Look at the positions that the particles reach after a short time. Their covariance matrix tells us how they spread.

In three-dimensional space, the cloud spreads in three directions. On a surface, it looks locally like a flat disc. On a curve, it looks like a thin line. The local spread reveals the directions in which the data can move.

**Discussion on the limit.** Why should the covariance recover the tangent directions? Think again of walking on the Earth. Over a long distance the curvature matters. Over a very short distance the walk is almost entirely in the tangent plane. On a curve it is almost entirely along the tangent line.

The dimension we want is the intrinsic dimension. A curve, a surface and a solid region can all be represented using three coordinates. Their local spreads have different numbers of directions.

The important restriction is that these random steps are taken *on the manifold*. Adding arbitrary noise to the coordinates would not give us that. We still need a way to obtain the right steps from samples.

## The carré du champ

*Slides 79–86*

The object we want is called the **carré du champ**, or CDC. In the convention used here, start a particle at $p$ and let it move for a short time $t$. Divide the covariance of its position by $2t$ and look at the limit as time goes to zero.

$$
\Gamma(p)=\lim_{t\to 0}\frac{\operatorname{Cov}(X_t\mid X_0=p)}{2t}.
$$

In flat Euclidean space this gives the identity. On a smooth manifold it gives the projection onto the tangent space. We can use it to compute the gradient along the manifold.

How do we get it from the data? We can borrow a technique from classical manifold learning.

1. Take a point $y$ and evaluate a Gaussian heat kernel between it and each sample $x_j$. The weight is $p_t(y,x_j)=\exp(-\|y-x_j\|^2/(4t))$.
2. Divide each weight by the sum of the weights for this starting point. The row now sums to one. These are the probabilities for one random step in a Markov chain.
3. Take the weighted average of the outer products of the displacements from $y$, with the same factor $1/(2t)$.

$$
\widehat{\Gamma}_t(y)=\frac{1}{2t}\sum_j\widehat p_t(y,x_j)(x_j-y)(x_j-y)^\top.
$$

The result is a matrix at every point. In the picture of the circle, the ellipses show the local directions of spread. We have a practical way of estimating the tangent structure from the samples.

## Calculus from data

*Slides 87–91*

We started with the gradient and divergence in a flat space. We defined them on a manifold. Now we can estimate them from a collection of points.

The table summarizes the construction. In flat space we use the identity. On a manifold we use the tangent projector. In the data setting we replace that projector with the estimate from the heat kernel. We can also use this for the interpolating path.

There are convergence results behind this construction. Diffusion also makes sense in more general spaces. We can compute a carré du champ even where a smooth manifold description is unavailable.

## Learning the matrix with a neural network

*Slides 92–98*

The kernel method has limitations. We have to evaluate distances between points. The cost increases with the size of the dataset, and distances can be problematic in high dimensions. We would also like to evaluate the geometry at new points.

Can we train a neural network to output the matrix directly? Take a data point $X$ and add Gaussian noise to get $Y$. Ask a network to predict a matrix from $Y$. Compare the prediction with the outer product of the displacement $Y-X$, divided by $2t$.

The training objective is a squared error. The best prediction for a given input is the average of the targets associated with that input. This recovers the weighted local matrix we wanted. There is a connection to the way other methods, such as flow matching, turn a quantity defined by an average into a training objective.

What can we read from the network’s output? Look at the leading eigenvectors of the matrix. These tell us directions in which the image can change. For the digit one, a direction that adds brightness on the right and subtracts it on the left corresponds to shifting the stroke slightly to the right.

## Interpolating digits and proteins

*Slides 99–102*

We can now return to the problem that motivated the lecture. Define the flow toward the target as before, but use the learned projection at each step. Compare the straight paths that fade one digit into another with the paths that follow the learned geometry.

The examples also include letters outside the training distribution. A network trained on digits can be evaluated on these letters without additional training. The examples show how the learned directions can transfer.

Now take the open and closed configurations of a protein. In the principal component visualization, the simulated configurations lie along a curved region. The straight path cuts across it. The path using the learned geometry follows the region more closely and gives a plausible way of connecting the two configurations.

## What distance should a world model learn?

*Slides 103–113*

Imagine an agent moving in a maze. We see images of the system and observe actions. A world model predicts what happens next when an action is taken from the current state. Given a starting point and a goal, we can use the model to plan a sequence of actions.

Think of this as another interpolation problem. In a two-room environment, there is a wall between the rooms. The agent needs to find the doorway. In an object manipulation task such as Push-T, the agent has to move an object into a target configuration.

Which of the two goals on the slide is closer? The difference between the current image and either goal image is 24.9. In each case the ball disappears from one location and appears somewhere else.

But the distance to travel is 48 for Goal A and 237 for Goal B. To get to B the agent must go up through the doorway and back down on the other side. We want a representation in which distance reflects how far the agent has to travel.

The examples show how the local geometry estimate can help shape the world model. The top row shows the environment. The bottom row shows the learned space. The paths through the corridors are reflected in that space.

The planning results shown here are particularly strong on the navigation examples. Object manipulation is more difficult. The idea is to preserve the structure of the world in a form the model can use for planning.

## Closing discussion

*Slides 114–118 and questions after the talk*

The geometry we have been discussing belongs to the dataset as a whole. It can describe what a digit can look like, how a protein can move or what transitions are possible in a world. Tangent projections give us a way to do calculus on curved spaces. Diffusion gives us a way to estimate those projections. Neural networks let us learn the resulting geometry.

**What information does the model start with?** In the navigation examples we have video frames. The model has to learn which changes matter. The observations alone do not tell us in advance which part of the scene to focus on.

**How can a heat kernel know about the manifold?** The Gaussian formula measures ordinary distances. The next step turns weights on the observed points into a probability distribution. We can move only to the points we have sampled. If the samples lie on a surface, the possible destinations reflect that surface. The local structure comes from the data and the way we use them to define the random walk.

[Return to the study notes](afternoon.md) · [Try the exercises](session-3-practice.md) · [GDL lab prompts](afternoon.md#16001800--gdl-lab)
