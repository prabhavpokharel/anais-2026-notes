# Introduction to machine learning

Sushant Gautam · Day 1, session 1

*Source: `Slides/Day_1/From Math to Machine Learning_with_clicks.pdf`. Reconstructed from slides.*

## What determines a motorbike fare?

A ride in Kathmandu can be represented by a vector of distance, travel time and passenger count. A linear model multiplies each feature by its weight, adds the results and includes a bias. With distance alone, the weight is the fare per kilometre and the bias is the starting fare. Two rides with identical features can still have different prices. (pp. 5–17)

A conditional probability narrows the population to cases that match a clue. Bayes’ rule lets us reverse the question. Knowing how often a clue appears under a hypothesis helps us update the probability of that hypothesis after seeing the clue. (pp. 18–21)

## Choosing a loss

| Task | Output | Training loss |
| --- | --- | --- |
| Estimate the fare | A number | Squared error |
| Predict acceptance | A sigmoid probability | Binary cross-entropy |
| Predict bike, taxi or bus | Softmax probabilities | Multiclass cross-entropy |

For classification, the loss for one observation is the negative log of the probability assigned to the actual outcome. In the slides’ rain example, a model assigns a 95% chance of acceptance. The offer is declined, so the loss is $-\log(0.05) \approx 3.00$. That one mistake reverses the ranking of two models across three rides. (pp. 31–35)

## Training and generalization

A forward pass produces a prediction. Backpropagation applies the chain rule to find how each weight affects the loss. Gradient descent moves the weights against that gradient. A mini-batch estimates the gradient from a subset of examples. (pp. 23–30, 45)

Use training examples to fit weights, validation examples to choose settings and the test set for a final check. A curve that passes through every training point can still predict new fares poorly. L2 regularization penalizes large weights and L1 can drive weights to zero. (pp. 36–38)

**Check your understanding.** Why does stacking linear layers fail to solve XOR? Their composition is still linear. A ReLU hidden layer can map the four inputs into a space where one line separates the classes. (pp. 39–44)

[Next: how a network learns from pixels](02-computer-vision.md)
