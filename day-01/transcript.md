# From Math to Machine Learning · Day 1 Session 1

Sushant Gautam · ANAIS 2026 · December 28 · Opening lecture

[Study notes](01-machine-learning.md) · [Slides](slides/01-machine-learning.pdf) · [Exercises](practice.md)

This edited transcript follows the supplied recording text. Times are elapsed from its beginning. The text starts during the introduction and ends during a question at 1:08:18. The lecture is paraphrased for readability. Background chatter, equipment checks and repeated phrases have been removed. The slide deck supplies the spelling of technical terms and resolves several numerical slips. The headings and equations are editorial additions.

## 00:00 · Opening and audience poll

The introduction welcomed Sushant Gautam back to the school where he had been a scholarship student. It highlighted his work on multimodal AI safety and open datasets.

Namaste and good morning. I have the pleasure of opening the lectures. I was a student like you at the first AI school in Nepal, when it was called the Winter School. Now I’m here as a speaker.

Let’s take a poll. How many of you have used a machine learning library? Keep your hands up if you have written a training loop. How many have customized a loss function? There’s quite a range in the room. Some of you are starting from scratch, and others have already changed parts of the training process. By the end, I want you to be able to look at one equation and explain what each symbol does.

## 03:09 · What would a seven-kilometre ride cost?

*Slides 5–7*

Think about booking a motorbike ride in Kathmandu. Here are three rides. Two kilometres cost NPR 100, four cost NPR 150 and six cost NPR 200. What would you expect to pay for seven kilometres?

Many of you said 225. How did you arrive at that number? An extra two kilometres costs 50 rupees, so each extra kilometre adds 25. Add that to 200.

You made several choices without being asked to. You chose distance as the important feature. You assumed a straight line. You left out traffic and rain. You assumed the next ride would follow the same pattern. In machine learning we make these choices explicit and let a computer find the numbers.

Predicting a number is called regression. We have examples with known answers, so this is supervised learning. We can also learn from examples without labels, for instance by clustering them. Today we’ll focus on supervised learning.

## 05:40 · One equation for the whole lecture

*Slides 7 and 46*

We’ll take five steps together. Represent the ride, handle uncertainty, learn a rule, test whether it works on new rides and go beyond a straight line when necessary.

Start inside the equation. The features of ride $i$ are $x_i$. The actual fare is $y_i$. The function $f_\theta$ is our rule for making a prediction. The parameters $\theta$ are the adjustable knobs of that rule.

The loss $\ell$ tells us how bad one prediction was. One ride is too little to establish a pattern, so we average the losses across the rides. The expression *arg min* asks which parameter values make that average smallest.

$$
\theta^*=\underset{\theta}{\arg\min}\ \frac{1}{n}\sum_{i=1}^{n}\ell(f_\theta(x_i),y_i)
$$

The function and loss can be very different for a language model, but this general process is still familiar.

## 08:28 · Representing a ride as numbers

*Slides 8–10*

A seven-kilometre ride that takes twenty minutes can be a list of two numbers, $(7,20)$. That’s a vector. On a graph the point moves if the time changes to forty minutes. What if we also include passenger count, hour, rain and whether it’s a weekend? We may have trouble picturing six dimensions. The computer can work with the numbers.

Which features would you keep? Distance and travel time could help. The rider’s shirt color probably won’t. What about the amount you finally paid? That’s the answer we’re trying to predict.

An image can also be represented as a list. Take a grid where a one means ink and a zero means blank. Place each row after the preceding row. The 7 × 7 image becomes a vector of 49 numbers. Images, video and medical scans can all be represented numerically.

## 11:53 · Turning the vector into a price

*Slides 11–12*

Multiply each feature by a weight, add the products and add a starting value called the bias. Think of the slope and intercept in a straight-line equation.

For the seven-kilometre, twenty-minute ride, use weights 25 and 0.5 and a bias of 40. The dot product is $25(7)+0.5(20)=185$. Add 40 and the prediction is NPR 225. I chose those weights by hand. We need a way to find them automatically for more complicated problems.

What if we have many rides? Make a table with one ride per row and one feature per column. Multiply the table by a column of weights. Three rides with six features each give a $3\times6$ matrix. With a $6\times1$ weight column, the result has shape $3\times1$. With a million rides, we get a million predictions. This is one reason matrix multiplication on GPUs is so useful.

## 16:24 · Why the same trip can cost different amounts

*Slides 13–15*

Take the same trip from home to school on different days. Even at the same time, the fare may go up or down. Traffic, rain and demand can all affect the price. We can think of the observed fare as a pattern plus a random part, which we call noise.

Can we draw a straight line through every observation? Suppose we find a complicated curve that goes through all the points. A new ride can still fall far from that curve. If we fit the noise, we risk overfitting. We’ll come back to this.

One way to describe the spread is a Gaussian, or normal distribution. Its mean $\mu$ gives the center and its standard deviation $\sigma$ gives the spread. What is the area under the curve? One. If we decrease $\sigma$, the curve becomes narrower. Its area is still one.

## 20:41 · A die, a coin and the average loss

*Slide 16*

If values keep changing, what can we rely on? Take an average over many observations. The expectation of a fair die roll is 3.5. You will never see 3.5 on a single roll.

For a fair coin, write one for heads and zero for tails. The expectation is 0.5. Let’s try the simulation. Tails. Tails again. And again tails. So far the share of heads is zero.

The proportion can jump around a lot at the beginning. As we keep tossing, the running average tends toward 0.5. In machine learning, the average loss on examples we have serves as an estimate of how the model will perform on the wider population of rides.

## 23:34 · A rider who has been still for three minutes

*Slides 17–19*

You’ve booked a ride and are waiting by the road. The rider hasn’t moved for three minutes. You need to get here on time. Will the rider cancel?

Suppose 5% of rides are canceled. Among riders who cancel, 80% sit still. Among riders who come, 20% also sit still, perhaps because they are in traffic. We know the chance of being still given cancellation. We want the chance of cancellation given that the rider is still.

Imagine 10,000 rides. Five hundred cancel and 9,500 come. In the first group, 400 sit still. That 80% figure describes only this branch. We also have 1,900 riders in the other group who sit still but come.

Of all the riders who sit still, how many cancel? It’s $400/(400+1900)$, about 17%. Bayes’ theorem expresses these same steps in one line.

The original 5% is the prior. The 80% describes the likelihood of observing stillness among those who cancel. The updated probability is the posterior. Suppose it rains and the cancellation rate rises to 20%. If we keep the two stillness rates fixed, the same clue now gives a 50% chance of cancellation.

## 29:11 · What should a mistake cost?

*Slides 20–22*

A fare is a number, so we use regression. Whether a rider accepts or declines is a classification problem. So is choosing among bike, taxi and bus. The task determines the output and the loss.

Suppose the fare is 140. Three models predict 130, 120 and 150. Taking the actual value minus the prediction gives errors of 10, 20 and −10. If we average signed errors, a guess that’s too high can cancel one that’s too low.

We can take absolute values or square the errors. Why square them? Look at the second model. Its error is twice as large as the first model’s, but its squared error is four times as large. This puts more pressure on large mistakes.

## 32:09 · How to move the line

*Slides 23–28*

There are three parts to training. We need a model with adjustable parameters, a loss to measure the prediction and an optimizer to update the parameters.

For the fare line, the parameters are the slope and the bias. We can move the line by hand, watch the mean squared error and try to bring it down. How do we make the computer do that when we have many parameters and layers?

The gradient tells us how much the loss changes when we change a parameter slightly. First make a prediction in the forward pass. Compare it with the actual value. Then calculate the gradients and update the parameters.

The learning rate $\eta$ controls the size of the step. For the toy loss $L(w)=(w-2.5)^2$, start at $w=-2$. The gradient is −9. With a learning rate of 0.2, the new weight is $-2-0.2(-9)=-0.2$.

What happens if we increase the step size? With a very small step, progress is slow. A larger step can carry us across the minimum. If it is too large, we can keep moving farther away. The right size depends on the problem.

## 37:42 · Batches, momentum and Adam

*Slides 29–30*

If we have billions of examples, calculating a full gradient before every update is expensive. Pick a small random group, a mini-batch. Compute the average gradient for this group and update the parameters. The estimate is noisy, like the first few coin tosses. One pass through all the training data is an epoch.

In the optimizer demonstration, the curved lines connect points with the same loss. The valley is narrow because the loss changes much faster in one direction than in the other. Ordinary gradient descent can zigzag across it.

Momentum remembers part of the previous direction, like a rolling ball retaining velocity. RMSProp adapts the step size for each parameter. Adam combines ideas from both. In this demonstration, Adam reached the center quickly. The order can change on other problems.

## 42:48 · Will the rider accept?

*Slides 31–35*

We have been estimating a number. Now we want the probability that a rider accepts. With two classes we can use logistic regression. Take the weighted sum and bias as before, then pass that score through the S-shaped sigmoid function.

A large positive score gives a probability close to one. A large negative score gives a probability close to zero. In this simple model the boundary between the two decisions is still linear.

How do we score a probability? Ask how likely the model made the outcome that actually occurred.

You offer NPR 100 and the rider declines. Model A gave acceptance a probability of 0.2, so it gave the actual outcome a probability of 0.8. Model B gave it 0.5. Next you offer 200 and the rider accepts. A gave acceptance 0.9 and B gave it 0.6. So far A looks better.

Now you offer 250 in heavy rain and the rider declines. A was 95% confident the rider would accept. It gave the outcome that happened only a 5% chance. B was less confident about acceptance and assigned the decline a 35% chance.

For likelihood we multiply the probabilities of the observed outcomes. With negative log loss we add the losses. A very small probability for what actually happened makes the penalty large. One confident mistake has changed the ranking.

*Calculation note.* Slide 34 gives totals of 3.33 for A and 2.25 for B. Using the full probabilities and rounding at the end gives 3.32 for A and 2.25 for B.

For more than two choices we use softmax. We can keep the same inputs, change the output head and choose the loss that suits the task.

## 51:13 · The exam analogy

*Slides 36–38*

Is a low training loss enough? Imagine memorizing last year’s exam questions. When the teacher changes the questions, you need to understand the pattern.

Look at the blue training points and the diamonds for new examples. A flat model may miss the trend even in the training data. That’s underfitting. A wiggly curve can go through every training point and miss the diamonds. That’s overfitting.

Treat training as homework, validation as a mock exam and testing as the final exam. Fit the weights on the training set. Use validation to choose the model and its settings. Save the test set for the final evaluation.

We can collect more data, use augmentation, or switch off random units during training with dropout. We can also add a penalty to the loss. L2 uses squared weights and encourages smaller values. L1 uses absolute values and can drive some weights to zero. In the interactive demonstration, the thickness of a connection represents the size of its weight.

## 57:49 · When a straight line fails

*Slides 39–42*

Consider the four possible pairs of inputs where each value is either $+1$ or $-1$. In this example, points with matching signs are blue and points with opposite signs are orange. Can one straight line put the two colors on opposite sides?

This is the XOR pattern. The two classes occupy alternating corners. We need a way to bend the space. A hidden layer transforms the inputs into new features in which the classes can be separated.

The activation we use here is ReLU. Keep the value if it is positive and return zero otherwise. The slide uses weights chosen by hand. In training, the network learns its own weights.

Without a nonlinear activation, stacking linear layers still gives a linear decision boundary. In the demonstration we can change the number of hidden units and see how the network learns the pattern.

## 1:01:26 · From one hidden layer to a deep network

*Slides 42–44*

The output depends on the task. We used a linear output for the fare, a sigmoid for two choices and softmax for several classes. In hidden layers we can use ReLU, leaky ReLU or other activations such as tanh.

Add one hidden layer to our fare model and we have a multilayer perceptron. We can stack more layers. Each learns a new transformation of the features produced by the previous one.

Look at the spiral example in the playground. The setup has four hidden layers with eight neurons in each. As training proceeds, the network learns transformations that separate the two colors. Try changing the activation to linear. What happens to the boundary?

## 1:04:45 · One training update

*Slides 45–46*

Let’s return to the mathematics. Start with a forward pass. In this example we omit biases. The network predicts 6 and the true value is 10. The squared loss is $(6-10)^2=16$.

Now go backward. The derivative of the loss with respect to the prediction is $2(6-10)=-8$. We use backpropagation to work out the gradients for the weights behind that prediction. Multiply the gradients by the learning rate and subtract the results from the old weights.

Then repeat the forward pass, loss calculation, backward pass and update. This brings us back to the equation we started with. We want parameter values that give a small average loss over our examples.

## 1:07:22 · What about images?

*Slide 47*

We’ve worked with vectors of numbers. How can we extend the same idea to images? An image is a grid of pixels, possibly with red, green and blue values. Can we reuse the same weights at different positions in the image? The next lecture will explore this with convolutional neural networks.

*The supplied text ends at 1:08:18 as a question begins.*

[Continue to computer vision](02-computer-vision.md) · [Session 2 transcript](session-2-transcript.md) · [Try the Session 1 exercises](practice.md)
