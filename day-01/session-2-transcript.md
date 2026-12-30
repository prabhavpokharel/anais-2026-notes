# Deep learning for computer vision · Day 1 Session 2

Anirban Ray · ANAIS 2026 · December 28 · 10:30–12:30

[Study notes](02-computer-vision.md) · [Slides](slides/02-computer-vision.pdf) · [Eight exercises](session-2-practice.md) · [Session 1 transcript](transcript.md)

This edited transcript follows the supplied text from 00:00 to 1:59:45. Times are relative to the start of the recording. The wording is paraphrased. The edit removes background conversation, timing checks and repeated phrases. It retains the technical questions and uses the slides to clarify names, notation and numerical examples. Where a question is incomplete, the discussion follows the lecturer’s answer. The section headings and slide references are editorial additions.

## 00:00 · How computer vision developed

*Slides 1–37*

Computer vision is everywhere, from robotic surgery to games and generative models. Three ingredients helped modern AI scale up. We have neural networks, large datasets and GPUs that can do many calculations in parallel. Much of the introductory material here draws on Stanford’s computer vision course.

Think about how much we learn from visual cues. In the experiments by Hubel and Wiesel, researchers measured how cells in a cat’s visual cortex responded to visual stimuli. Some cells responded to edges. An individual cell sees only a small region of the visual field. This is its receptive field. As information passes through a hierarchy, later stages can respond to more complicated patterns.

Early computer vision researchers worked on detecting edges, recovering three-dimensional structure from views and recognizing objects. One eye gives a two-dimensional view. Having two views gives us information about depth. For tasks like edge detection, researchers designed specialized filters, such as the ones used in the Canny edge detector.

There were parallel developments in neural networks. Simple classifiers could not learn the XOR pattern we saw in the previous lecture. Fukushima introduced the Neocognitron. Work on backpropagation gave us a way to train networks by propagating errors backward. LeCun and collaborators developed convolutional networks such as LeNet.

The available datasets were a limitation. ImageNet changed the scale of the problem. Its classification challenge involved over a million images and a thousand classes. In 2012, AlexNet showed what could be achieved with a stack of convolutional layers followed by fully connected layers. Later, residual connections in ResNet made it possible to train much deeper networks.

## 08:16 · What do we want to predict?

*Slides 38–59*

Start with image classification. Is there a cat in the image? For object detection, we want to know where the objects are. We can draw bounding boxes around the animals.

For semantic segmentation, assign a class to every pixel. These pixels belong to the cat, these to the grass, these to a tree and these to the sky. Instance segmentation also distinguishes individual objects. We can locate each animal and give it its own mask.

With a video we can ask whether somebody is running or jumping. We need information across time. One way is to use a convolutional network for individual frames and a recurrent network for the sequence. Other tasks include image captioning, generating images, combining vision with language and reasoning about three-dimensional structure.

We’ll concentrate on convolutional networks and how to scale them. Later we’ll ask how to learn useful representations without class labels and how to use them in a world model.

## 14:00 · What a hidden layer does

*Slides 60–78*

Recall the score function, the loss and gradient descent from the previous session. A linear classifier can separate some points with a line. What if the two classes are arranged so no line can separate them?

Take a weighted sum of the inputs, apply an activation and feed the result into another weighted sum. The activation supplies the nonlinearity. If we leave it out, the result still has a linear decision boundary.

In a two-layer network there is one hidden layer and one output layer. In a three-layer network there are two hidden layers. Each stage takes the output of the previous one as its input.

## 16:22 · From the input to the output

*Slides 80–82*

Imagine predicting the price of a house. Inputs could include the area and number of rooms. Let the number of input features be $p$, the number of hidden units be $M$ and the number of outputs be $K$.

For hidden unit $m$, take a dot product with its input weights $\alpha_m$, add the bias and apply an activation $\sigma$. The resulting hidden value is $z_m$. The output layer combines the hidden values using another set of weights, denoted by $\beta$.

For regression, the final activation can be the identity. For a two-class problem we can use a sigmoid and one output. Once we know the probability of the first class, the probability of the other is one minus that value. For several mutually exclusive classes we usually use one score per class and softmax.

**Discussion · Is this a stack of perceptrons?** The output of one unit feeds into later units. We can add more layers. What matters for the nonlinear boundary is the activation between the weighted sums.

**Discussion · What does the network actually learn?** Imagine that the training pairs were generated by $y=\sin x$. We could give the network the pairs and train it to approximate that relationship. We need not give it the formula that generated the values.

## 24:41 · Counting the parameters

*Slide 82*

How many numbers do we have to learn? Each hidden unit has $p$ input weights and one bias. There are $M$ units, so the first layer has $M(p+1)$ parameters. Each output uses $M$ hidden features and one bias, giving $K(M+1)$ parameters in the next layer.

Now choose a training example $i$. The symbol $z_{mi}$ is the value of hidden unit $m$ for this example. Collect those values into a vector $z_i$. The forward pass gives the outputs for that sample. We repeat this for the examples in the training set.

For regression we can use squared error. For classification we can use cross-entropy. At inference, for a single-label classification problem, we choose the class with the largest predicted probability. The softmax gives us the probabilities. The maximum tells us which class to select.

## 30:04 · Why the error flows backward

*Slides 83–85*

We want the gradient with respect to every weight. There are weights from the hidden layer to the output and weights from the input to the hidden layer. Start at the output and work backward.

The derivation here uses squared error and separate output functions. For an output weight, follow its effect through the score, the output activation and the loss. The chain rule gives us three factors. How much the loss changes with the prediction, the slope of the activation, and the hidden value entering that weight.

The earlier weights are more interesting. One hidden value can feed several outputs. To find its effect on the loss, add the contributions coming back from all the outputs that use it. Then include the derivative of the hidden activation and the input value feeding that weight.

The notation on the slide groups these factors so the calculation becomes local. Once we have the error signal at a unit, the gradient for an incoming weight is that signal multiplied by the input arriving along the connection. One forward pass and one backward pass give us all the gradients we need.

## 37:23 · A filter sliding across an image

*Slides 87–110*

Consider a 32 by 32 image with three color channels. A fully connected layer would stretch that into a list of 3,072 values. A convolutional layer keeps the spatial structure.

Take a filter, also called a kernel, that spans a 5 by 5 region and all three channels. Multiply the filter weights by the corresponding pixel values in the patch. Sum the products and add a bias. That is one number. Shift the filter sideways and repeat the operation.

The stride tells us how far to shift. With stride one we move one pixel at a time. One filter produces one activation map. Apply six different filters to the same image and we have six maps. Without padding, each is 28 by 28.

**Discussion · Is the filter taking a maximum?** The filter computes a dot product and adds a bias. Taking a maximum is a different operation, which we’ll see in pooling.

**Discussion · Are the filters applied one after another?** The six filters in the first layer read the same image. Their six maps together form the input to the next layer. A filter in that layer has to span all six input channels. The number of filters determines how many output channels we get.

If we process two images at once, we have a batch of two sets of feature maps. The batch size counts images, while the channel count describes the features for each image.

## 43:43 · What happens at the corners?

*Slides 115–139*

A question came up about the boundary. What happens if the filter reaches the edge of the picture and there are no pixels outside it?

We can add padding, usually zeros, around the image. That lets us center a filter on a corner and control the spatial size of the output. The added values affect the computation. The network learns its weights in the presence of the padding.

How large should the filter be? Think about how much of the image one output needs to see. This is its receptive field. A small filter can respond to a local edge. As we stack layers, the network can combine local features into larger patterns.

We often apply ReLU after convolution. We can also use pooling. In a small region, take the maximum or the average. A 2 by 2 pooling window with stride two halves the height and width on an even-sized input. It leaves the channel count unchanged.

## 49:32 · Who decides which features matter?

*Slides 111–114*

How do we know that the final representation contains important information? The filters themselves are learned. The network changes their weights to improve performance on the task. We can examine what the filters respond to and evaluate whether the resulting features help the task.

In older methods we might design a filter specifically to detect an edge. In a convolutional network we choose the size and number of filters. Training determines the values inside them. First layers often respond to edges or color contrasts. Later layers can respond to larger arrangements of features.

**Discussion · How do we initialize the weights?** Random initialization is common. The values we start from depend on the distribution we choose. They are a starting point for training, and backpropagation updates them. The question will come up again when we discuss reuse of filters.

## 56:18 · Batch normalization

*Slides 140–142*

Suppose one feature varies on a very different scale from another. Optimization can move quickly in one direction and slowly in another. Normalizing the input data can help. Why not apply a similar idea to the outputs of hidden layers?

We still have a batch of examples at each layer. For a convolutional network we also have spatial dimensions and channels. Batch normalization uses statistics from a mini-batch. Compute the mean and variance, then normalize the activations.

There are two learnable parameters, $\gamma$ and $\beta$. One scales the normalized value and the other shifts it. The network can adjust them for the task.

**Discussion · Are those hyperparameters?** They are learned through backpropagation. We will see another use for scale and shift later, when we want to supply extra information to the network.

**Discussion · Where do we normalize?** We can normalize the input data at the start and use normalization at multiple points in the network. Batch normalization can make optimization easier and reduce sensitivity to the initial weights. There are other choices, including layer, instance and group normalization.

## 1:05:41 · Building deeper networks

*Slides 143–157*

AlexNet helped launch the modern interest in deep learning for vision. Look at the architectures that followed it. VGG uses many small 3 by 3 filters. We want to stack more layers to increase what a network can represent.

Look carefully at the training error of the 20-layer and 56-layer plain networks. Adding 36 layers has made the training error worse. This is an optimization problem. If the deeper model were simply overfitting, we would expect a good fit to the training data and a larger error on new data.

Imagine that the shallower model is already doing a good job. In principle the extra layers could pass the input through unchanged. How can we make that easier to learn?

Write the target mapping as $H(x)=x+F(x)$. Instead of asking the extra layers to learn the entire mapping, ask them to learn the difference $F(x)$. If the best mapping is close to the identity, that difference is close to zero. The shortcut passes the input forward and gives the gradient a direct route backward.

**Discussion · Why start the shortcut after some pooling?** Pooling reduces the resolution and can discard information. Where to put a skip connection is a design choice. We want features that help the eventual task.

**Discussion · Why not keep the same kernel?** The kernel contains the weights that we learn through backpropagation. When we slide a filter across an image we reuse its weights. When we update it and run the model again, it uses the updated values. Different layers can learn different filters for different kinds of features.

## 1:17:27 · What should an autoencoder learn?

*Slides 158–163*

An encoder takes an image and produces a representation. A decoder tries to reconstruct the image. If the model can simply copy the input, it can solve the reconstruction task without learning much about the structure we care about.

A denoising autoencoder receives a corrupted image and has to recover the clean version. The amount of corruption matters. Removing a little noise from an existing image is a different problem from generating an image starting with noise. Diffusion models use a sequence of noise levels.

A variational autoencoder, or VAE, predicts a distribution over latent codes for each input. We sample a code and decode it. The objective balances reconstruction with a penalty that encourages the distribution to stay close to a prior, often a standard Gaussian.

What if we want discrete tokens, like the ones used by a language model? A vector-quantized VAE has a learned codebook. The encoder produces a continuous vector. We find the nearest entry in the codebook and use its index. A model can then learn to predict sequences of these indices.

## 1:23:48 · Invariance and equivariance

*Slide 164*

Apply a transformation to the input and then run the encoder. Compare that with the result of running the encoder on the original input.

If the output stays the same, we have invariance. If the output transforms in a corresponding way, we have equivariance. Think of a class label that stays the same when a cat moves, and a feature map that moves with the cat. Michael Bronstein will go into this in more detail.

## 1:25:15 · Where the supervision comes from

*Slides 165–172*

So far we have concentrated on classification with labels. Suppose we want a pretrained encoder that we can use for different tasks. Can we learn a representation from the data itself?

In a language model we might give a sequence of tokens and ask it to predict the next token. Another possibility is to hide a token and ask the model to recover it. The data supply the target.

In vision we call this a **pretext task**. We design a task that might teach the model useful features. Pretraining is the stage where we learn these features. The downstream task is what we ultimately want to do with them, such as classification, detection or segmentation.

**Discussion · What is a simple example?** Hide part of an image and ask the model to complete it. We can also rotate the image and ask for the angle, shuffle the pieces of a jigsaw puzzle, or ask for the colors of a grayscale image.

The choice matters. Predicting the next token during training is closely related to predicting it during generation. Reconstructing an image and classifying its contents are different tasks. We have to ask what transfers.

## 1:32:31 · Two views and the collapse problem

*Slides 173–175*

Start with one image and make two views. We can crop it, change the colors or blur it. Pass both views through the encoder, also called the backbone. We get two embeddings, which are vectors representing the views.

We want the embeddings to be similar for the two views of the same image. Why choose the transformations carefully? A crop can remove part of the image. We want the model to retain what matters for the task.

But there is a simple way to make the two embeddings match. Map every image to the same vector. Then all pairs agree, and there is no useful information left for distinguishing images. This is called representation collapse.

## 1:38:45 · What makes a negative example useful?

*Slides 176–179*

In a contrastive method, two views of the same source image are a positive pair. Views of different source images give negative pairs. We compare them in the embedding space.

**Discussion · Does negative mean a different image?** Yes, in this setup. Suppose we have a picture of a cat and two altered views of it. Those views form a positive pair. A picture of a dog or a tree can give a negative example.

Now imagine the model has placed the cat and the tree very close together in its representation space. That is a mistake it has to work on. A negative example that is already far away may contribute much less. Looking for informative nearby negatives is called hard negative mining.

We compare embeddings using cosine similarity, the inner product divided by the product of their lengths. In the InfoNCE objective the positive pair competes with other examples. We want to give the match a high score relative to the alternatives.

SimCLR uses other examples in the batch as negatives. A large batch gives many comparisons, but it also needs memory. MoCo keeps a queue of representations from previous batches and uses a slowly updated encoder to keep them comparable.

## 1:47:47 · Learning from a teacher without negatives

*Slides 180–182*

Can we work with only two views of the same image? In self-distillation there is a student branch and a teacher branch. We build the teacher from the student as training goes along.

The student learns by backpropagation. The teacher’s weights are updated as an exponential moving average of the student’s weights. This gives us a target that changes more slowly. In BYOL, the student also has a predictor, and gradients do not pass through the teacher branch. The branches play different roles.

This avoids the need for a large collection of negatives. Related methods include DINO and iBOT. Some combine a teacher signal with masking parts of the image.

## 1:50:40 · Predicting a representation

*Slides 183–185*

JEPA stands for joint-embedding predictive architecture. We still have two representations, but now we put a predictor between them. We want to predict the representation of one part of the data from another.

In the image example, the visible part provides context. The model receives the target locations and predicts the embeddings for the missing regions. The loss compares these predictions with the target embeddings. We work in feature space, where the model can omit some unpredictable pixel-level detail.

We can extend this idea to video. That brings us to world models.

## 1:51:55 · Learning how a world responds to actions

*Slides 186–193*

We want a model of state transitions. Given the current state and an action, what comes next? An agent can use the model to explore possible sequences before acting in the environment. This is useful when real interactions are expensive.

In the World Models example by Ha and Schmidhuber, a VAE turns an image into a compact representation. A recurrent model predicts how the representation evolves, and a controller chooses actions.

In the work from PlaNet to Dreamer, we can learn a world model from experience, then use predicted sequences to learn how to act. In Dreamer, the actor chooses actions and the critic estimates the value of a state.

In V-JEPA 2, actions can be supplied to the predictor. If we want a robot to move, we need to give the model information about the action being considered. We can learn from previously collected sequences of states and actions. DINO-WM is another example, using visual features from a pretrained DINOv2 encoder.

## 1:56:35 · A world model of rotations

*Slides 194–200*

The final example is from my work on three-dimensional molecular representations. A rotation changes an object’s orientation. Can a model understand how its representation should change under that rotation?

Think of an initial state that has been rotated and perturbed. The target is the representation in a standard orientation. The model needs information about the rotation to predict the transition back to that orientation.

This takes us back to the scale and shift parameters we saw in normalization. With feature-wise linear modulation, or FiLM, the action can influence how the network scales and shifts its features. In this example the modulation is applied with group normalization.

The slides show results on the training domain and on a different dataset, followed by examples of generated structures. The connection I wanted to highlight is that a transformation, such as a rotation, can be treated as an action in a learned world model.

[Return to the notes](02-computer-vision.md) · [Practice with solutions](session-2-practice.md) · [Day 2 scanner lab](../day-02/lab-crooked-scanner.md) · [Continue to Session 3](session-3-transcript.md)
