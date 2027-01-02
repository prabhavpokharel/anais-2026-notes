# World Models · Session 2

Dr. Loris Bazzani · University of Verona · ANAIS 2026 · Saturday, January 2, 2027 · 10:30–12:30

[Timetable](../schedule.md) · [Session 1 on reinforcement learning](transcript.md) · [Speaker guide](../speakers.md)

This edited transcript covers the opening overview through the question about transferring video models to robotics. It paraphrases the lecture, condenses audience questions and removes background conversation. The recording text has no timestamps, so the headings follow the topics in order.

[Seeing with images and language](#seeing-with-images-and-language) · [Reasoning about images and video](#reasoning-about-images-and-video) · [Predicting the effects of actions](#predicting-the-effects-of-actions) · [Closing question on robotics](#closing-question-on-robotics)

## Seeing with images and language

### What does multimodal mean?

A modality is a way of receiving information. Think of the illustration of people trying to identify an elephant while blindfolded. One person touches a tusk and describes a spear. Another touches an ear and describes a fan. Each person has some evidence, but each has access to only a small part of the animal. Seeing the whole elephant changes the answer.

We explore the world through several senses. An AI system can also combine different sources of information, including signals that human senses cannot pick up directly.

I want to take you through three stages. First, how can we learn a representation that connects what we see with what we say? Then, how can we ask a model to reason about what it sees? Finally, how can we predict what will happen when we act on the world?

### How do we represent language and vision?

Start with language. Give a decoder-only transformer the words “Once upon a time” and ask it to predict the next token. During training, causal attention lets the model use what came before each prediction. After pretraining on a large collection of text, we can teach it to follow instructions and adapt its responses to human preferences. The size of the model depends on the application.

For vision, divide an image into a grid. Each patch becomes a token through a learned linear projection. In the original vision transformer, an encoder processes these tokens and a classification head predicts the image category. We train it using the error in that prediction.

Now we have two ways to turn inputs into vectors. How do we teach the vectors to carry related information?

### From image labels to image–text pairs

One approach was to train a classifier on labeled images from a dataset such as ImageNet. If you wanted to classify land cover in aerial photographs, you could then fine-tune the network using labeled aerial images.

Another approach was to hide parts of an image and ask the network to recover them. The image itself supplies the training target. You could still use labeled examples for the final task.

CLIP, short for Contrastive Language–Image Pretraining, changed what we could do with the trained model. We can collect images and their descriptions from the web. A caption might tell us that a cat is sitting among trees. That gives us more information than the label “cat” alone.

### What does the contrastive loss do?

Take a batch of images, each with a caption. An image encoder produces a vector for each image and a text encoder produces a vector for each caption. We call these vectors embeddings.

Compare every image with every caption using the dot product of their embeddings. Arrange the scores in a table with images down the rows and captions across the columns. If we keep the pairs in the same order, the correct matches lie on the diagonal.

For a picture of a dog, we want the score for its own caption to be higher than the score for a caption about a cat. We also want the caption about the dog to pick out the correct image. That gives us two losses. One normalizes scores along each row and the other along each column. The other candidates in the batch supply negative examples.

This lets us learn from many image–text pairs without having to generate each caption word by word.

### Classification and retrieval with the same embeddings

Suppose you want to identify an animal in a photograph. Write a prompt for each possible class, such as “a photo of a cat” and “a photo of a dog.” Encode the prompts once. Now encode the photograph and choose the prompt with the highest similarity. This is zero-shot classification because we can do it without training a new classifier for these classes.

You can also build an index of image embeddings. If you ask for a basketball court surrounded by grass, encode the description and rank the images by similarity to it. You can reverse the search and use a picture to find a caption.

### What can the original CLIP miss?

Consider “a red car and a blue truck” and “a blue car and a red truck.” The words are the same, but the colors belong to different objects. A model can give these descriptions similar scores. It can also struggle with left and right, negation and fine details.

**Question.** Does CLIP actually turn the sentence into a bag of words?

**Answer.** The text encoder can use word order. The problem is that the learned representation can behave as if the words were interchangeable. The training task may reward recognizing the objects and colors even when the model misses which color belongs to which object.

**Question.** Would teaching the model the relationships help?

**Answer.** Yes. You can connect parts of the sentence to regions in the image, for instance by linking an object description to its bounding box. Training on object detection or segmentation gives the model more information about where things are.

Language also lets us ask for objects beyond a fixed list of classes. We call this open-vocabulary detection or segmentation. It gets difficult when we ask for very small parts. Finding a mug is easier than outlining just its handle.

### Learning by masking and captioning

Take the sentence “The cat is very cute.” Hide the last word and ask the model to recover it from the context. This is the idea behind masked language modeling in BERT. For images, we can hide patches and train the model to recover the missing visual information, as in BEiT.

With paired images and text, we can mask parts of both and combine the two reconstruction losses. FLAVA is an example of this approach.

Another option is to generate a caption. The text decoder uses cross-attention to draw on the image features as it generates words. CoCa combines this captioning objective with a contrastive objective, so it learns both to describe an image and to match it with text.

**Question.** Should we hide the word “cat” and the part of the picture containing the cat at the same time?

**Answer.** That makes the example harder. If you hide only the word, you can still see the cat. If you hide only the image region, the caption can help. I would want a mixture of difficulties. The choice of what to mask can have a big effect on learning.

### How can a user change a search result?

Much of my work has involved feedback from the person using the system. Imagine you like a dress but want a similar one with a floral pattern. The picture tells us what you want to keep. Your instruction tells us what to change.

In another example, we start with a shoe and ask to replace its wedge heel with a block heel. A learned module combines the reference image embedding with the instruction embedding. It might be a small neural network or a transformer. The resulting vector should be close to the target shoe and its description. We can use contrastive training with other possible matches as negatives.

We then rank the catalog images. In our experiments we looked at the ten closest results and marked the known target. The point of the interaction is to let someone refine a search when the first result is close to what they want.

### Can one retrieval model handle many tasks?

Our early systems focused on particular domains such as fashion. With a broader collection of training examples, we can ask the same system to handle different kinds of requests.

Take UniIR. You might give it a photograph of a bicycle and ask which model it is. You could also give it an image alone and ask for similar images, or use a text query alone. The system learns to represent the query and the candidate results so that it can match them. A large part of the work went into bringing together datasets and instructions for different tasks.

**Question.** What does universal multimodal retrieval mean here?

**Answer.** Universal refers to the range of tasks and domains. Multimodal means we can use different kinds of input. Retrieval means we select an existing answer from a collection. A generative model produces an answer token by token.

**Question.** Do fine spatial details require a different training objective?

**Answer.** You can make progress within contrastive learning by changing the data and the architecture. Larger multimodal models can also help with reasoning, but they are expensive to run. I would look at the task and see whether a smaller specialist model already solves it.

**Question.** What about social bias?

**Answer.** Web data contain biases that models can learn. In our work on large multimodal models we found biases across the systems we examined. My interest has been in understanding how these biases emerge. Other researchers work on interventions to reduce them.

## Reasoning about images and video

### How does a language model take an image as input?

We can ask a model to locate an object, explain a diagram, reason about a math problem in an image or write a post about several photographs. It can also answer questions about a video or a user interface.

Start with a pretrained image encoder, perhaps one trained with CLIP, and a pretrained language model. The language model expects vectors in a particular input space. We add a trainable adapter that converts the visual features into vectors the language model can use. We can then train it to generate the answer one token at a time.

### Flamingo and LLaVA

Flamingo uses a Perceiver Resampler. A video can supply far more visual tokens than a single image. The resampler learns to summarize a variable number of input features into a fixed number of output vectors. Cross-attention lets the language model use that visual information as it generates text.

LLaVA illustrates a simpler connection. A lightweight projector maps the image features into the language model’s input space. In the first training stage, we freeze the image encoder and language model and train the projector using image captions. In the second stage, we train the model to follow visual instructions.

**Question.** What if the order of events in a video matters?

**Answer.** It depends on what you ask. A description of the whole video may be enough for one task. For another, you might want to know what happened during a particular interval. In video localization, we can train on examples that associate time intervals with descriptions. Then the model can locate a segment or describe each part of the video.

### What can each token attend to?

When we predict the tenth token of an answer, we can use the first nine tokens. A causal mask prevents the model from seeing the future text during training.

The input image is already available. Each answer token can use information from the whole image. This distinction matters when we decide how to apply attention masks to visual inputs and generated text.

### Fine-tuning with limited compute

Training these models from scratch is expensive. Parameter-efficient fine-tuning, or PEFT, lets us adapt a small part of a pretrained model. We might train an adapter for a new input such as audio, learn a prompt or use low-rank adaptation, known as LoRA.

Suppose a layer has a pretrained weight matrix $W_0$. Keep it fixed and train two much smaller matrices, $A$ and $B$. In the simplified form, the adapted weight is $W_0 + BA$.

The first matrix projects the input down to a small dimension $r$. The second projects it back up. This bottleneck keeps the number of trainable parameters small. For some tasks, a fraction of a percent of the original parameter count can be enough.

**Question.** Will a specialized model outperform a general one?

**Answer.** I would start with a pretrained model and test it on the actual application. What accuracy do you need? Which cases does it miss? If the results fall short, collect examples of those cases, fine-tune and test again.

Specialization can teach a model a capability it lacks. In my own work, for instance, it can be difficult to ask about a specific moment in a first-person video. There is also a risk of forgetting earlier capabilities. If those matter, include general examples alongside the specialist data and check both sets of tasks.

**Question.** How do you design a model when you are unsure how it will behave?

**Answer.** Start with the inputs, the output you need and the data you can obtain. Try an existing model first. A concrete failure gives you a much better starting point for deciding which architectural change to try.

## Predicting the effects of actions

### Why do we need a world model?

Here is a test for a multimodal model. Ask a question about a picture, then remove the picture and ask the same question. Sometimes the model can still answer from the language alone. That tells us something about how much it relies on the image.

For spatial intelligence, we want to connect perception with action. Look at the interactive video example from Genie. You can choose a direction and see how the scene changes. Or imagine a robot arm moving an object. Before the robot acts, can we predict what the world will look like afterward?

I’m using a narrow definition today. A predictive world model learns the dynamics of an environment and can take an action as input. Some researchers aim for a detailed simulation that renders the scene. I’ll focus on models that predict a compact representation of the next state.

The model should respond to each action and preserve the important geometry and physical relationships over time. Some applications also require a response fast enough for real-time control.

### What information should a prediction preserve?

Yann LeCun and others have argued that we may be able to learn spatial intelligence without predicting every pixel. Think about imagining how to move through a room. How much detail do you actually need?

I’m open to the idea, but it remains a research question. We want a representation small enough to use efficiently and rich enough to capture what matters for the next step. The challenge is to learn how that representation changes over time.

### Energy and uncertain futures

An energy function gives a low score to compatible inputs and a higher score to incompatible ones. Let $X$ be a sequence of video frames up to frame 100 and $Y$ a possible future frame. The energy tells us how well that future fits the past.

Imagine a car approaching a junction. Will it turn left or right? From the picture alone, you may have no way to tell. We can introduce a latent variable $Z$ for information we do not observe directly. In this example it can take two values, one for each turn. In practice it can also be continuous.

Now we can ask how compatible $X$ and $Y$ are for a given value of $Z$. Different values let us represent different possible futures.

### How does JEPA work?

JEPA stands for Joint Embedding Predictive Architecture. In the video example, we encode the observed frames $X$ and the future frames $Y$ in a common representation space. During training we have both.

A predictor takes the representation of $X$ and, in this example, the latent variable $Z$. It predicts the representation of $Y$. We compare that prediction with the embedding obtained from the actual future frames. A small transformer can serve as the predictor.

**Question.** Do the two sides share an encoder?

**Answer.** In the basic diagram they share the encoding scheme. The two representations need to be comparable. The way the encoder weights are updated can differ between the two branches, as we’ll see next.

### When a low loss hides a failure

Suppose the encoder maps every input to the same vector. The predictor can always return that vector and obtain zero prediction error. It has learned nothing about where the car will go. This is representation collapse.

Look at the embeddings across examples. If they all cluster near one point and their variance is very small, check for collapse even if the training loss looks good.

One approach is to stop gradients through the target branch. We update the target encoder using an exponential moving average of the online encoder’s weights. My intuition is that a slowly changing target helps stabilize learning. I’m less certain about the full explanation for why this works.

Another approach, used in LeJEPA, is the Sketched Isotropic Gaussian Regularizer, or SIGReg. Imagine a cloud of points in two dimensions. Choose a random direction and project every point onto that line. Compare the resulting one-dimensional distribution with a Gaussian. Repeat this with several directions.

The regularizer penalizes deviations from the desired distribution. It encourages the embeddings to spread out in every direction, making collapse less attractive.

**Question.** How can we tell whether the representation preserves the physics needed for planning?

**Answer.** The hope is that predicting future video frames in representation space will teach the model about geometry and physical behavior. I’m unsure whether more video alone will be enough. I would also explore ways of including geometric information or parts of a physical model explicitly. What matters depends on the task.

### Why start a lecture on world models with CLIP?

Both approaches learn by comparing vectors. In CLIP, we match two modalities, such as a photograph and a caption. We can view high similarity as low energy. The negative pairs help keep the representations distinct.

In the JEPA example, we compare two parts of a signal, such as the past and future of a video. A learned predictor maps from the first representation toward the second. The prediction error in that space can serve as the energy.

One way to connect the two is to imagine a predictor that simply passes its input through unchanged. That gives us an analogy with CLIP, where we compare the embeddings directly. If we considered only matching pairs, CLIP could also collapse. The negative examples are important.

### How does an action change the prediction?

So far we have used a latent variable to represent a possible future. We can also give the model an observable input, the action $A$. In LeWorldModel, we keep the encoder and predictor and condition the prediction on the action.

Suppose a robot can move toward a target. The same starting observation should lead to different predictions depending on the direction it moves. One way to do this is adaptive layer normalization, or AdaLN. The model converts the action into scale and shift values that modify the features inside the transformer.

The output is still an embedding. To answer a particular question about the predicted state, we may need an additional model that reads those features.

### Planning a route to the door

Imagine the robot starts here in the room and the goal is to get through the door. We have an initial observation and an observation of the goal. Which sequence of actions will take us from one to the other?

We can use the predictor repeatedly. Start with a candidate sequence, predict the state after the first action and use that prediction to simulate the next action. Compare the final predicted representation with the goal.

The cross-entropy method gives us a way to search without trying every possible sequence. Sample a group of sequences, evaluate how close each one gets to the goal, and use the best ones to update the distribution we sample from. Then try again.

We began by learning to see, then used language to reason about what we see. Now we can use predictions to choose how to act. Each of these topics goes much deeper. If one interests you, look at the different ways people approach it and test them on an application you care about.

## Closing question on robotics

**Question.** Can we train a world model on publicly available internet videos and transfer it to a robot whose actions have physical consequences?

**Answer.** One approach is to pretrain a video model such as V-JEPA to predict future representations without action labels. Then we can reuse the encoder and predictor, add a way to condition them on actions and fine-tune on robot data.

Whether it works depends on the application. If the robot’s sensors are very different from the inputs seen during pretraining, we may need another way to connect them to the learned representation. Having robotic data in pretraining could help. We need to test that transfer in practice. It is still an open question.
