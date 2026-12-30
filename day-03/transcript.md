# Geometric deep learning · Edited transcript

Michael Bronstein · ANAIS 2026 · December 30 · 08:30–10:00

[Study notes](01-geometric-deep-learning.md) · [Practice with solutions](practice.md) · [Pre-reads](../pre-reads.md)

This edited transcript follows the supplied text from the discussion of Rosenblatt to the tea break. It starts mid-session and ends during a question. The transcription software assigned every line to one account, so the speaker labels were removed. The wording is paraphrased throughout. The edits condense repetitions and digressions, clarify terminology against the slides and correct apparent errors in names, dates and mathematical statements. Brackets mark incomplete exchanges. Section headings and math formatting are editorial additions.

## From perceptrons to the search for principles

Frank Rosenblatt was interested in pattern recognition. His work was funded by a military research agency. Optical character recognition was an important problem. There was also military interest in automatic navigation. That seemed like science fiction. Rosenblatt showed that a neural network could learn simple patterns from data.

The picture from his book gives a sense of the early excitement. A *New Yorker* article portrayed the perceptron as a rival to the human brain. That sounds funny now, given how little this small network could do. We have no idea what amounts to thought in a biological brain, let alone in this kind of small architecture. The journalists took some artistic license.

People also underestimated the complexity of the field. At MIT in the 1960s, there was the Summer Vision Project. The hope was to simulate visual perception on a computer connected to a camera in a single summer. It took much longer. Years later, Andrew Ng compared the impact of machine learning to that of electricity.

There was criticism too. Ali Rahimi spoke at the 2017 NeurIPS conference. He was concerned that we didn’t really understand how deep learning worked. He was responding to the excitement around breakthroughs in deep neural networks. His alternative metaphor was alchemy, the semi-magical precursor of chemistry. Today I want to talk about the principles that underlie deep learning architectures.

Claude Adrien Helvétius made the point that knowing principles can compensate for missing facts. Once you understand the principles, you can derive a lot of things from these principles rather than memorizing some details. And this is exactly the approach I would like to take. If we understand principles that guide us in the design of neural network architectures, we can design new ones, and we can understand how things are connected. And we would like to offer a geometric perspective for this.

## Why symmetry matters

One important concept is symmetry. What does symmetry have to do with machine learning? Let’s start with its role in science.

Hermann Weyl wrote about symmetry as an idea that helps us understand order, beauty and perfection. It goes back to ancient Greeks. So Plato, for example, believed that all the universe is composed of tiny symmetric polyhedra. Nowadays we call them platonic solids. All the matter around us is somehow built of these tiny shapes. At that time it sounded almost like a crazy idea, how could you even verify it. But nowadays we understand that it's not completely crazy. Crystals do have symmetric arrangements of matter.

Johannes Kepler, famous for his laws of planetary motion, proposed a connection between the shape of crystals and the arrangement of matter. One New Year’s Eve, he was thinking about a gift for a friend and patron. He thought about how ice crystals form. He wrote a short work in Latin about the six-sided snowflake. He proposed that ice crystals might arise from a packing problem. Imagine packing tiny spheres. What is the best packing we can achieve in three dimensions? This turns out to be a difficult mathematical problem. In higher dimensions this is far from trivial. Maryna Viazovska’s work on sphere packing is one example.

## Klein’s view of geometry

It's far from trivial. But back to geometry. Geometry was considered the most important science for the Greeks. The same Plato, according to a legend, had this inscription on the entrance to his academy.

Translated from Greek it says that nobody who is not skilled in geometry is allowed to enter. And this actually appears on the entrance to the Institute of Mathematics at Oxford. They're very restrictive. Everybody has to be skilled in geometry otherwise they will throw you out.

The Greeks formalized geometry. We still teach Euclid’s postulates in schools. For over two millennia, one of these postulates stood out. It concerned parallel lines. Mathematicians tried for centuries to derive it from the others. In the nineteenth century they realized that they could build consistent geometries without assuming it. And this created a zoo of different geometries that were called non-Euclidean, departing from this 2,000-year-old tradition. And it required a new organizing principle.

Felix Klein, a German mathematician, proposed a new way to organize geometry using algebra.

What do we mean by geometry? Klein looked at properties that remain invariant. His definition of geometry was space plus a group of transformations. The transformations of a shape can form a group.

In Euclidean geometry the transformations include translations, rotations and reflections. They preserve distances, angles, volumes and parallelism.

Instead of, for example, considering the Euclidean group, you can consider the affine group, the projective group. The projective group actually appeared to be important in physics. The Beltrami–Klein model of hyperbolic geometry uses a projective construction. This was really a fundamental change in geometry. It also had a big philosophical impact on mathematics. This idea that you can consider some constructions from the perspective of what remains unchanged.

## Symmetry in physics

The impact on physics was profound. Emmy Noether showed how continuous symmetries give rise to conservation laws. For example, invariance under shifts in time leads to conservation of energy.

Hermann Weyl introduced the idea of gauge symmetry in physics. These ideas play a role in the Standard Model. Physicists talk about external symmetries of space-time.

The Poincaré group describes symmetries of Minkowski space-time. Quantum fields also have internal symmetries. These groups of symmetries provide a starting point for describing physics.

And it was Philip Anderson, Nobel laureate in physics, was saying that it's only slightly overstating to say that physics is the study of symmetry. Everything is symmetry.

## What do neural networks have in common?

What does this have to do with machine learning? We have many kinds of neural network architectures developed for different problems and types of data. Convolutional networks, transformers, recurrent networks and graph networks seem to have little in common.

Deep learning was often treated as a kind of witchcraft. Here is your problem, here is your data. That’s the kind of architecture that is useful for this data. Use it and don’t ask questions. I'm exaggerating of course. But geometry, as I will try to convince you, is really the common denominator. And that's exactly what we are going to discuss today.

We call this geometric deep learning. Think of Klein’s Erlangen programme. Can we use the same principles to explain why popular deep learning architectures were designed the way they were? Can we use them to design new ones?

## Can a network learn to distinguish cats and dogs?

Supervised binary classification. You have as inputs some patterns, let's say images of cats and dogs, and you want to classify them into these two classes, cats and dogs. How do we approach this problem? We think of our images as high-dimensional vectors. We can stack all the pixels into a vector of d dimensions. We feed this into a neural network.

A perceptron takes a weighted sum of the inputs. The weights are learned. We pass that sum through a nonlinear function, such as a sigmoid. The output can help us decide between a cat and a dog. A single such unit has limited expressive power.

With a hidden layer and a suitable activation function, we have a universal approximation property. On a compact domain we can approximate continuous functions to any desired accuracy. It's not a single result. It's a class of results. One way to picture this is to think of a pair of neurons approximating a step. In one dimension we can approximate a continuous function with a sequence of steps and control the error. The number of neurons depends on the complexity of the function and the accuracy we want.

It's an existence result. It doesn't tell you how to do it. It doesn't tell you how many neurons you need to have. It doesn't tell you how to find the weights. Other results concern networks of bounded width or depth.

## How many examples do we need?

From the perspective of approximation theory, how many examples do I need? I have a class of functions I want to represent. How efficient is the approximation? And here the problem is that it really depends. What exactly does it depend on?

It depends on the dimension. Consider a Lipschitz continuous function. For a Lipschitz function we can write a bound. How does the number of samples depend on the error and the dimension? As the dimension increases, the sample requirement can grow exponentially. This is an example of the curse of dimensionality. In this case the number of samples scales like $\varepsilon^{-d}$. Here $\varepsilon$ is the error I’m willing to allow and $d$ is the dimension.

Even small pictures of cats and dogs have thousands of pixel values. A phone photo might have 20 million pixels. A bound that grows exponentially in that dimension quickly becomes astronomical.

We need to assume some regularity. Even Lipschitz continuity can be insufficient.

In statistical machine learning we use empirical risk minimization. I denote the empirical risk by $\hat R$. The ideal solution would require knowing the probability distribution of the data. We replace that distribution with a finite sample and get a different loss function. We also restrict the functions we can represent to a particular class.

The gap between the ideal solution and the best solution in this hypothesis class is the approximation error. Estimation error comes from the finite sample. The class of Lipschitz functions can be very large. Estimation error can then suffer from the curse of dimensionality. Consider another class, Sobolev functions, which have regularity conditions on their derivatives. If the class is too small, approximation error becomes the problem. The best function we can represent may still be far from the ideal one. Here too we encounter the curse of dimensionality.

## Images live on a grid

We need another notion of regularity. The one I want to propose comes from geometry, through geometric priors. And it's the idea that your signals are not just d-dimensional vectors. They do have structure.

Images live on a grid. What can we do to that grid? One natural transformation is translation. A group acting on the domain induces an action on the image pixels. I’ll denote that by $\rho(g)$.

How does the network interact with that group? Let $F$ be our neural network, a cat and dog classifier. How does it interact with the group? One property we would like to impose is invariance. In this case translation invariance. It is very logical and very important property.

If I want to recognize a cat in an image I don't care where the cat is located. If I move the cat a little bit it's still a cat. If the classifier gives one for a cat, it should still give one when I shift the image. You see it here. This is how we formulate invariance. For every transformation $g$ in the group we choose, the output should remain the same.

## One example and its orbit

Consider two input patterns, A and B. Suppose we care about rotations and translations. An invariant classifier gives the same prediction for any transformation in the group.

An ordinary classifier might misclassify a rotated A. It depends on the architecture and what the network learned. Invariance ties together the predictions for an entire orbit.

The orbit of an input is the collection of results of applying all the elements of the group to it. If one example is classified correctly and the model is invariant, we can guarantee that its transformations under this group will be classified the same way. It reduces dramatically the number of samples that I need. So I don't need to show all the instances of transformations.

This idea appeared in Minsky and Papert’s book *Perceptrons*. They introduced an early geometric approach to pattern recognition. They asked about the expressive power of perceptrons. What functions could a network represent if it had to be invariant to a group?

## The Picasso phenomenon

Computer vision took a different approach. People didn't want to use neural networks. It was kind of almost a bad term in the '90s.

What was popular in the late '90s and early 2000s was feature descriptors. The idea was that if you take an image you extract some interesting regions from it and then you try to describe the content of this image in a way that survives geometric transformations. When I look at an object from different viewpoints, it undergoes a perspective transformation. The affine group gives a local approximation.

Extract a region of pixels and put it into a standard form. This is called canonization. For example, map an elliptical region to a circle. Undo the rotation, describe the region with a feature vector and feed it to a classifier.

Support vector machines were popular in the 1990s. For face recognition we might extract the eyes, nose and mouth. If you rotate the face, you can try to undo the transformation through canonization.

Do you think it's a good idea?

The slide shows the difficulty. We usually think of a global transformation. So I rotate the entire face. We don't think of transformations like this. If I transform each part of the face individually, I can break the geometric relationships and end up with something that hardly looks like a face. A representation that makes each part independently invariant can miss this. In computer vision this is sometimes called the Picasso phenomenon.

Think of Picasso’s portraits, where the parts of a face can have different orientations.

We need a way to preserve geometric relationships between the parts.

## Let the features move with the image

The property we want is equivariance. Convolutional networks use it in intermediate representations. Take an input image, transform it and apply a layer of the network. That layer produces a feature map, possibly at a different resolution.

If I move the image in the input space, I want the output feature map to move with it. The feature map may have a different number of channels, but the features should move in the corresponding way. We’ll see why convolution follows from this requirement for a linear map that commutes with translations.

This is the general notion of equivariance. Invariance is a special case. The group representation on the output can differ from the one on the input. If every transformation acts as the identity on the output, we get invariance. What does this give us?

Think of equivariance as generalization consistent with symmetry. Imagine two different styles of the letter A, and a layer that extracts features from each. Rotate both letters by 30 degrees. We want the features to transform consistently with the letters. Equivariance gives us that guarantee.

When we compose equivariant layers, the property persists. We can put an invariant layer at the end. This is how we can preserve geometric information along the way.

## From the visual cortex to convolution

Historically, the inspiration for convolutional networks came from neuroscience. David Hubel and Torsten Wiesel studied the organization of the visual cortex. Their early studies involved cats and later monkeys. This was a striking example of a result in neuroscience influencing neural network design.

In one experiment, they projected patterns on a screen and recorded the activity of neurons in a cat’s visual cortex. The responses they expected didn’t appear. They noticed something when they changed the slide in the projector.

The slide was transparent. It was the edge of the slide that elicited the response. The visual cortex responded to edges at particular positions and orientations. Hubel and Wiesel shared the Nobel Prize in Physiology or Medicine in 1981.

Kunihiko Fukushima developed the Neocognitron in the 1980s. He was interested in optical character recognition. He built an architecture with many features of modern deep networks. It was a deep network with nonlinear activations and pooling. He trained it without backpropagation. The design was inspired by the work of Hubel and Wiesel.

In 1989, Yann LeCun was applying backpropagation to neural networks. You have this shiny new tool. You want to apply it to many different things. At AT&T Bell Labs, researchers were developing hardware for signal processing. He simplified the architecture to work well on digital signal processors and showed that it could solve real problems in real time.

The name convolutional neural network came later. One application was reading handwritten digits for the US postal service. They even built specialized hardware for it. For more than a decade, this approach attracted little attention in computer vision.

## ImageNet and the bitter lesson

The breakthrough came in 2012 with the ImageNet classification benchmark, with over a million images in 1,000 classes. There were many breeds of cats and dogs, and objects like chairs and cucumbers. AlexNet, a convolutional architecture trained by Geoffrey Hinton’s group, outperformed the handcrafted feature methods. It changed the field dramatically.

Three things came together. First, large amounts of labeled data from ImageNet. Second, improvements to the existing CNN architecture. Third, GPUs were well suited to running this architecture.

LeCun, Bengio and Hinton received the Turing Award for their work on deep learning. The shift was a shock to the community. Many researchers had spent their careers developing handcrafted methods for vision and speech.

This brings us to Richard Sutton’s bitter lesson. He is one of the major figures in reinforcement learning. The idea is that simple methods that scale with available computing power can eventually outperform methods built around detailed human knowledge.

## The equation of a cat

Think about problems like predicting how drugs bind to proteins or forecasting tomorrow’s weather. We start with a model of the system. We express it in equations and turn those equations into instructions for a computer. The computer processes our data and produces the desired output.

Andrej Karpathy calls this Software 1.0. We program the computer by giving it explicit instructions. With Software 2.0 we use data. We provide examples of inputs and the behavior we want. The computation is now about learning from those examples. With enough computing power and a model with many adjustable parameters, we can get a system whose behavior is hard to explain but whose predictions are better. A human-designed rule can be a poor approximation of the problem.

For computer vision, consider how difficult it is to express the difference between a cat and a dog mathematically. The example comes from a story about David Mumford, a mathematician interested in pattern recognition. At a conference, people asked when automatic target recognition would be possible. Mumford’s response was that we could barely tell a cat from a dog.

In the 1980s and 1990s, researchers tried to construct an equation for a cat. How do you quantify what makes a cat look like a cat? One approach was to extract features that survive geometric transformations and feed them to a simple classifier. Another was to give a sufficiently flexible model millions of examples of cats and dogs. Instead of an equation for a cat, we had many examples of cats.

The same idea appeared in language processing. One approach was to try to hardwire grammar into a model. There was skepticism about how much language could be learned from statistics. Large language models changed the discussion. They showed how much can be learned from statistical patterns in data.

## Locality and shared weights

What can we learn from this? Imagine a fully connected layer with an output at every pixel. Every output is connected to every input. For $n$ pixels, we have a full matrix with $n^2$ weights. The work of Hubel and Wiesel suggested a different kind of connectivity. There is local connectivity. These local regions are called receptive fields.

With a fixed number of neighbors, the number of parameters now grows linearly with $n$.

And also I share the weights. In every position the weights are the same. The input might be different, and the output might be different. But the way I transform these inputs is the same. And this reduces the number of parameters. With shared weights and a fixed neighborhood, the parameter count is independent of the size of the input. That helps control the growth in the number of parameters.

## The hardware lottery

We often overlook the hardware when discussing network architectures. We think about the software and how it transforms our data.

The hardware matters too. Looking back at the history of computing, we often find that the ideas that work well are the ones that map well to the available hardware. Hardware and software evolve together. Some operations, including convolution, map particularly well to GPUs.

Parallel processors can apply the same operation to many pieces of data at once. A digital signal processor can perform a multiply-accumulate operation. Take two vectors, multiply their entries pairwise and add the results. That’s the basic computation in convolution and correlation.

Nvidia originally built graphics hardware. Its ability to run many operations in parallel made it useful for general-purpose computing too.

Sara Hooker called this the hardware lottery. A research idea may win because it fits the available hardware. Some ideas died out. This happened repeatedly.

I prefer to think of this as evolutionary pressure. An architecture that runs well on a GPU has an advantage.

Other ideas may return when suitable hardware becomes available. Some early neural networks were electromechanical. The knobs we talk about in a black box could be literal knobs. Later, CPUs and machines designed for Lisp became prominent in AI. Digital signal processors and then GPUs helped bring neural networks back.

## An orchestra and a soloist

Here’s a musical riddle. If 50 musicians play Beethoven in 30 minutes, how quickly can 100 musicians play it?

Doubling the size of the orchestra doesn’t halve the time. Think of the long short-term memory architecture, or LSTM, from Hochreiter and Schmidhuber in the 1990s. The computation is sequential. Each step depends on the previous step.

Then came the 2017 Transformer paper, *Attention Is All You Need*. Its operations are well suited to parallel hardware like GPUs and TPUs. If you have an orchestra, write a symphony. With a violin solo, the other musicians have to wait. This is the difficulty with sequential computations. That’s the hardware lottery. Let’s return to the principles.

## A blueprint for grids and graphs

What general blueprint can we draw from convolutional networks? Start with a domain, such as a grid, and transformations, such as translations.

An image lives on this grid. Translating the grid shifts the pixels. We want a linear operation that commutes with the shift. Shifting first and then applying the operation should give the same result as applying the operation and then shifting. In other words, $AB=BA$. That’s convolution. We’ll derive it from the symmetry requirement. Can we apply the same principle to other structures?

## The caffeine molecule

Here’s a graph of a caffeine molecule. We want to predict the properties of molecules on a computer. Testing molecules in the lab takes time and money. We’d like to screen many candidates before testing them experimentally. For example, will the compound be toxic? We might also want to know about solubility and bioavailability.

We can represent a molecule as a graph. Nodes are atoms and edges are chemical bonds. Each node has a feature vector. We can use these to predict properties of the whole molecule.

What transformation is natural here? We can order nodes arbitrarily. There’s no unique order for listing the carbon, oxygen and nitrogen atoms. The prediction should be independent of that order.

Graph neural networks share the same principles as convolutional networks. They operate by message passing. Every node receives information from its neighbors. The same rule applies at every node. This gives us locality and shared parameters. The message-passing layer is permutation equivariant.

Permuting nodes in the input permutes the outputs in the same way. A single number like solubility should be invariant. We can sum the intermediate features to get an invariant readout. We can distinguish the node itself, its neighbors and everyone else. With fixed feature dimensions, the number of learned parameters can be independent of the number of nodes.

The domain here is a graph. The transformations are permutations of nodes, represented by permutation matrices. Which operation commutes with these permutations? Message passing is one family of such operations.

We can apply the same principle to graphs, meshes and grids. Many architectures can be understood through symmetry. This is why we think of geometric deep learning as a kind of Erlangen programme for machine learning. The principle is to derive architectures from symmetry.

## From graphs to surfaces

We popularized the term in a position paper and then wrote a book. The early version appeared in 2021. The field has changed quite dramatically since. You can find it at [geometricdeeplearning.com](https://geometricdeeplearning.com/book/).

The geometric deep learning blueprint starts with a domain and a symmetry group. For example images with translation give you convolutional networks. Graphs with permutation give you graph neural networks. For surfaces, the choice of local reference frame can be arbitrary. Local rotations give us another symmetry to consider when designing networks for meshes.

These ideas have been used to build three-dimensional avatars. We can also think of proteins as surfaces. We can use geometric networks to predict how those surfaces interact. We worked with the group of Bruno Correia at EPFL on protein interactions and the design of protein binders.

## What can the blueprint predict?

For years, people asked a question about geometric deep learning. You can explain design choices after the fact. Can you do something new with it? New architectures emerged from these principles.

Examples include equivariant transformers and equivariant graph neural networks. Think of a molecule as a graph. In a geometric graph, a node has features like atom type and also continuous coordinates. Each node has $x$, $y$ and $z$ coordinates in three-dimensional space. We can change how the molecule is positioned in space.

This is a symmetry of the domain. There’s also the symmetry of the data, such as how we order the atoms in a molecule. We can combine these two symmetries in one architecture. We can permute the nodes and rotate the molecule.

We may exclude reflections because of chirality. A molecule and its mirror image can have different physical properties. We can design geometric message passing that respects both symmetries. An example is invariant point attention in AlphaFold 2.

## Protein structure

Predicting protein structure from an amino acid sequence has been a major problem since the 1970s. The idea associated with Christian Anfinsen is that under suitable conditions, the sequence determines how the protein folds.

CASP, the Critical Assessment of Structure Prediction, is a competition where groups predict structures that have yet to be made public. In 2018, DeepMind’s team made a big impression. In 2020, at CASP14, AlphaFold 2 made another leap. For some targets, its predictions reached accuracy comparable to experimental measurements.

This changed the field. Experiments can be very expensive. Now we could generate predictions on a computer much faster. The 2024 Nobel Prize in Chemistry recognized David Baker for computational protein design and Demis Hassabis and John Jumper for protein structure prediction.

## Point clouds and sets

Let’s turn to graphs and grids. Iolo will talk about manifolds in a different context.

Start with a graph without edges. This gives us a set of nodes. It already has the basic structure we need. We can analyze it with very few assumptions.

A point cloud is a set. Here’s a three-dimensional scan of part of Oxford. Each point can have coordinates, color and a surface normal. These data can come from lidar sensors. What property matters for learning on sets?

## What happens when we reorder the rows?

A set is unordered. If I reorder its elements, a function that predicts a label for the whole set should give the same answer.

Represent the elements by $d$-dimensional vectors. Put them in an $n$ by $d$ matrix, where $n$ is the number of elements. Every row is an element and every column is one feature. What does it mean for this label function to be permutation invariant?

Let $P$ be a permutation matrix. I want the label to stay the same when I reorder the rows. This is permutation invariance. What does equivariance mean?

An intermediate layer can produce a matrix with the same number of rows as the input. The number of columns can change to $d'$. If the input is permuted by $P$, the output should be permuted by $P$ as well. In symbols, $F(PX)=PF(X)$.

A permutation matrix represents a permutation of the elements. It has exactly one entry equal to one in every row and every column, with zeros elsewhere. It is orthogonal. The inverse permutation is given by the transpose. We have $P^\top P=PP^\top=I$. Permuting and then undoing the permutation gets us back to the same place.

How many permutations are there? There are $n!$. This is a huge space. If we leave the symmetry out of the architecture, the network has to learn it from examples. That can be very difficult in practice.

## Which linear maps respect every permutation?

Which linear operations are permutation equivariant? Let $M$ be a matrix acting on a vector $x$. We want $PMx=MPx$. The two matrices commute. For every permutation this is equivalent to $PMP^\top=M$.

What must such a matrix look like? A swap can move the entry at $(1,1)$ to $(2,2)$. All diagonal entries must therefore be equal. A permutation can also map any off-diagonal pair to any other off-diagonal pair. All off-diagonal entries must be equal.

The only distinction is between the diagonal and the off-diagonal, between myself and everybody else. We can combine the original value with a sum or average over the elements.

Now allow a different number of channels. If we go from $d$ channels to $d'$ channels, we can use two sets of parameters, $\Theta_1$ and $\Theta_2$. One term acts on $X$ itself. The other acts on the sum. The matrix $\mathbf{1}\mathbf{1}^\top$ has ones everywhere. It sums the rows and repeats that sum at every position. The normalization can be absorbed into the parameters. This gives the general form in the linear case.

## DeepSets and the role of relationships

Now consider DeepSets and PointNet. Apply a shared function $\psi$ to every element of the set. Then aggregate with a permutation-invariant operation like sum, mean or maximum. The order of the inputs doesn’t affect the result. This maps efficiently to a GPU. The shared operation can use a single batched matrix multiplication.

Graphs inherit this permutation symmetry. They also have local connectivity through edges. This calls for another operation, message passing. Understanding sets will help us understand graphs.

**Question from the room.** [The supplied text is unclear here. The discussion turns to relationships between elements.]

In a set there are no explicit relations between the elements. The only distinction in the linear map is between me and everyone else. In a graph, you have relationships. A set has no edges telling us which elements are neighbors.

## Representing a graph

Let’s talk about graphs. Graphs are a general way to represent relationships and interactions. Examples include molecules, brain networks and social networks. They can also describe financial transactions.

What are the key properties of graphs? Graphs can be directed or undirected. We can represent a graph using two kinds of information. Consider an undirected graph where each node has a $d$-dimensional feature vector. We can also have attributes on the edges but for the time being I am assuming that edges just represent whether two things are connected or not. Just the binary way.

The feature matrix is $n$ by $d$. Each row represents one node.

The additional structure is the adjacency matrix. It is $n$ by $n$. The entry at $(i,j)$ is one if nodes $i$ and $j$ are connected. For an undirected graph, this matrix is symmetric. In a directed graph we can distinguish outgoing and incoming edges.

## Renumbering the nodes

The ordering of the rows is arbitrary. I could label a node one or two.

If I change the order of the nodes, I must permute the rows of the feature matrix. For adjacency, I must reorder both rows and columns. For the adjacency matrix we multiply by $P$ on the left and $P^\top$ on the right.

Why does this work? The same permutation acts on two different objects. Each column of the feature matrix is a vector indexed by nodes. For the adjacency matrix, both indices refer to nodes. Again, there are $n!$ possible orderings.

What should our functions on graphs do under this change? One case is permutation invariance. For instance, a molecule’s solubility should be independent of the atom ordering. The function takes both the node features and the adjacency matrix as input. For an invariant prediction we require $f(PX,PAP^\top)=f(X)$.

Suppose instead I want to predict who is sending spam in a social network. This is a node classification task. The outputs should be permuted in the same way as the input. That’s permutation equivariance.

## What a node sees

What are graph neural networks? Graph neural networks use layers of permutation-equivariant operations to produce intermediate representations, or node embeddings. For a graph-level property like water solubility, we can pool these representations in an invariant way to produce a single number.

Each node looks at its neighbors. In an undirected graph, these are the nodes connected to it by an edge. In a directed graph we can distinguish incoming and outgoing neighborhoods. The node sees its own features and those of its neighbors.

Two different neighbors can have identical features. A feature value can appear more than once. We call this a bag or multiset. The double braces on the slide denote the multiset of features of the neighbors of node $i$.

We keep the features of the node itself distinct from those of its neighbors. The neighbors have no preferred ordering. We can apply a DeepSets-like operation to the neighborhood at every node.

We can now distinguish the node itself, its neighbors and the rest of the graph. A set corresponds to a graph without edges. We apply the local function at every node to produce a new feature matrix. The local function $\phi$ is invariant to the ordering of the neighbors. The output of the layer across all nodes is permutation equivariant.

## Convolutional graph networks

Different architectures process the neighborhood in different ways. How do we choose the function $\phi$?

The first type is a convolutional GNN. It uses linear aggregation of neighboring features. Apply $\psi(x_j)$ to each neighbor’s features, then sum the transformed features. The entries $a_{ij}$ can come from a weighted adjacency matrix.

The node-wise transformation is learnable. The matrix $W$ acts on each node separately. Then we aggregate the information.

The feature matrix $X$ is $n$ by $d$. We multiply it on the right by $W$. This shared operation mixes channels. The size of $W$ can be $d$ by $d'$ if we want a different number of channels. This operation alone doesn’t mix information between nodes. To do that, we multiply by the $n$ by $n$ matrix $A$ on the left. It can be the adjacency matrix or a related matrix. This is how information passes from one node to another. We call this a diffusion matrix because it describes how information spreads. The construction is simple and can scale well. This kind of matrix multiplication has been used on graphs with billions of nodes. We also used graph neural networks at Twitter.

## When are neighbors similar?

You sometimes hear that these methods only work on graphs with homophily. Homophily means neighbors are similar to one another. For node classification, neighbors often have the same label. For example, suppose my neighbors and I have roughly the same salary.

Averaging neighbors acts like a low-pass filter. With homophily, we’re averaging similar values. With heterophily, neighbors are different. It can look like averaging apples and oranges.

But convolutional graph networks can work with both homophily and heterophily. The point is to consider both the graph operator $A$ and the channel mixing $W$. With appropriate choices, the network can also sharpen differences. We’ll return to this later.

## Attention and general message passing

Consider a different kind of GNN.

We can still take a linear combination of neighbors, but now the weights depend on the features. A typical example is attention. Attention assigns a weight to each neighbor. For example, we might look at the difference between the neighbor and me. If the difference is large, we might give that neighbor less weight. We might choose to avoid averaging apples and oranges.

Think of edge-preserving image filtering, such as bilateral filters. Attention is a learnable version of a related idea, nonlinear or edge-aware diffusion. In attention the matrix is a function of the features. In the convolutional case the matrix $A$ depends on the graph structure. Here the weights can depend on the features too. In general message passing we can use a function of both the sender’s and the receiver’s features. This can be a nonlinear function of $X$.

## What can message passing distinguish?

What kinds of functions can we represent with message passing? We know that it is permutation equivariant by construction. What can it distinguish? Does it lose information?

We want to understand its expressive power. Under certain assumptions, including injective aggregation, the expressive power of message-passing GNNs can match the Weisfeiler–Leman test. There is a limit to what they can distinguish, and we’ll characterize it next.

Let’s take a break and continue at 10:30.

**Discussion at the break.** [The question concerns the expressive power of different aggregation functions.] [The supplied transcript ends before the full response.]

[Continue with the slide-based notes on expressive power and the Weisfeiler–Leman test](01-geometric-deep-learning.md#b--from-tokens-to-diffusion)
