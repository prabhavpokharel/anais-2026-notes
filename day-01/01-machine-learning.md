# Introduction to machine learning

Sushant Gautam · Day 1, Session 1 · December 28, 2026

[Lecture slides · From Math to Machine Learning](slides/01-machine-learning.pdf) · [Edited transcript with timestamps](transcript.md) · [Eight exercises with solutions](practice.md)

**How much should a seven-kilometre motorbike ride cost?** Start with the three examples from the lecture. All prices are in Nepalese rupees (NPR).

| Distance | Fare |
| ---: | ---: |
| 2 km | 100 |
| 4 km | 150 |
| 6 km | 200 |

Try a prediction before reading on. If the pattern continues, two extra kilometres cost 50 rupees. One more kilometre costs 25, so a seven-kilometre ride should cost **NPR 225**.

You just made a model. You chose distance as the input, assumed a constant price per kilometre and expected the next trip to follow the same pattern. What if the next ride takes twice as long? The lecture builds up machine learning from this question. (Slides 5–7, [03:09](transcript.md#0309--what-would-a-seven-kilometre-ride-cost))

[Represent a ride](#1-represent-a-ride) · [Measure uncertainty](#2-measure-uncertainty) · [Learn from errors](#3-learn-from-errors) · [Test on new rides](#4-test-on-new-rides) · [Go beyond straight lines](#5-go-beyond-straight-lines)

## 1. Represent a ride

A **feature** is an input the model can use. A **label** is the answer we want it to learn to predict. Learning from examples with known labels is called **supervised learning**. Predicting a number is **regression**. Predicting a category is **classification**.

A ride of 7 km taking 20 minutes can be written as the vector $x=(7,20)$. A vector is an ordered list of numbers. The order matters because each number has a job. If you know the weather before predicting the fare, you could add a rain indicator. The amount finally paid is the label. Including it as an input would give the model the answer in advance, a problem called **data leakage**. (Slides 8–10)

### From two numbers to one fare

A **weight** says how much each feature contributes. The **bias** is a starting amount. For the two-feature example on slide 11, the weight for distance is 25 and the weight for time is 0.5. The bias is 40.

$$
\hat y = 25(7) + 0.5(20) + 40 = 225
$$

Read $\hat y$ as “y-hat,” the prediction. Multiplying corresponding entries and adding them is a **dot product**. With weight vector $w$, the rule is $\hat y=w\cdot x+b$.

The opening distance-only rule was $25x+50$. Both rules predict 225 for the 20-minute ride. If it takes 40 minutes, the first rule still says 225 and the second says 235. A single matching prediction tells us little about whether we have the right model.

To predict several rides at once, put each ride in one row of a matrix $X$. Three rides with six features give a $3\times6$ table. Multiplying by a $6\times1$ column of weights gives three scores. Add the bias to each score. (Slide 12, [11:53](transcript.md#1153--turning-the-vector-into-a-price))

## 2. Measure uncertainty

The same four-kilometre trip might cost 142, 163 or 148 rupees on different days. The model can learn a typical price even when it cannot predict every fluctuation. The lecture calls unexplained variation **noise**. A Gaussian distribution is one possible model for it. Its mean $\mu$ locates the center and its standard deviation $\sigma$ measures the spread. A smaller spread makes the bell narrower. Its total area stays one. (Slides 13–15)

**Why average?** The live coin demonstration began with three tails, so the observed fraction of heads was zero. The expected fraction for a fair coin is still 0.5. With more independent flips, the observed fraction tends to settle near that value. Likewise, a model’s average error over many representative examples tells us more than its error on one ride. (Slide 16, [20:41](transcript.md#2041--a-die-a-coin-and-the-average-loss))

### Will the rider cancel?

The rider has been stationary for three minutes. Suppose 80% of riders who eventually cancel sit still. Does that mean your rider has an 80% chance of canceling?

The lecture’s hypothetical numbers make the difference visible. Start with 10,000 rides. Assume 5% are canceled and 20% of riders who complete the ride also sit still.

| Outcome | All rides | Riders who sit still | Riders who move |
| --- | ---: | ---: | ---: |
| Cancel | 500 | 400 | 100 |
| Complete | 9,500 | 1,900 | 7,600 |
| Total | 10,000 | 2,300 | 7,700 |

We know the rider is still, so look only at the middle column. Of these 2,300 riders, 400 cancel. The chance is **400 ÷ 2,300 ≈ 17.4%**. The 80% used a different denominator, the 500 cancellations.

This is Bayes’ rule. The **prior** is the cancellation rate before seeing the clue. The **likelihood** here is the probability of the clue among cancellations. The **posterior** is the updated cancellation probability. If the prior rises to 20% on a rainy evening and the two stillness rates stay fixed, the posterior rises to 50%. (Slides 17–19, [23:34](transcript.md#2334--a-rider-who-has-been-still-for-three-minutes))

## 3. Learn from errors

A **model** makes a prediction, a **loss** scores the mistake, and an **optimizer** changes the model’s parameters. These three pieces appear again when we train a neural network.

### Choosing a loss for a number

If the actual fare is 140 and the prediction is 130, the error is 10. A prediction of 150 gives −10 under the same convention. Averaging these signed errors would give zero despite both predictions missing the fare.

| Prediction | Absolute error | Squared error |
| ---: | ---: | ---: |
| 130 | 10 | 100 |
| 120 | 20 | 400 |
| 150 | 10 | 100 |

Mean absolute error (MAE) averages the middle column over examples. Mean squared error (MSE) averages the last column. Doubling a miss doubles its absolute error and quadruples its squared error. (Slides 20–22)

### Updating a weight

The **gradient** tells us how a small change in each parameter would change the loss. Gradient descent steps in the opposite direction. The learning rate $\eta$ determines the size of that step.

Slide 27 uses a toy loss $L(w)=(w-2.5)^2$. Its lowest point is at $w=2.5$. At $w=-2$ the gradient is $2(-2-2.5)=-9$. With $\eta=0.2$ the update is

$$
w_{\text{new}}=-2-0.2(-9)=-0.2.
$$

The loss falls from 20.25 to 7.29. A larger step can cross the minimum and land farther away. [Try different step sizes](practice.md#4-take-one-gradient-step).

For large datasets, a **mini-batch** is a small group of examples used for one update. With a million examples and batches of 100, a full pass or **epoch** takes 10,000 updates. This is mini-batch stochastic gradient descent (SGD). Momentum remembers some of the previous direction. RMSProp adapts steps to the scale of each parameter’s recent gradients. Adam combines both ideas. (Slides 23–30, [37:42](transcript.md#3742--batches-momentum-and-adam))

### Choosing a loss for a probability

**Logistic regression** turns a score $z$ into a probability using the sigmoid $1/(1+e^{-z})$. A score of zero gives a 50% chance. Large positive scores approach 100% and large negative scores approach zero.

Suppose two models predict the chance that a rider accepts your offer. For a declined ride, subtract the acceptance probability from one to find the probability assigned to the actual outcome.

| Offer and outcome | A predicted acceptance | B predicted acceptance | A’s probability of what happened | B’s probability of what happened |
| --- | ---: | ---: | ---: | ---: |
| NPR 100, declined | 0.20 | 0.50 | 0.80 | 0.50 |
| NPR 200, accepted | 0.90 | 0.60 | 0.90 | 0.60 |
| NPR 250 in rain, declined | 0.95 | 0.65 | 0.05 | 0.35 |

A looks better after two rides. Then it assigns just 0.05 to the third outcome. The loss for that single event is $-\ln(0.05)\approx 3.00$. Over all three rides, A’s total loss is about 3.32 and B’s is 2.25. The confident mistake reverses their ranking. Slide 34 shows 3.33 for A because it adds the rounded losses $0.22+0.11+3.00$. Rounding only at the end gives $-\ln(0.036)\approx 3.32$. (Slides 31–34, [42:48](transcript.md#4248--will-the-rider-accept))

For three choices such as bike, taxi or bus, **softmax** converts the scores to probabilities that sum to one. Scores $(2,1,0)$ become roughly $(0.67,0.24,0.09)$. If you take the taxi, the loss depends on its probability, about 0.24. This is the same cross-entropy idea. (Slide 35)

## 4. Test on new rides

Imagine studying for an exam by memorizing last year’s answers. The questions change, and the score falls. **Generalization** means the rule works on examples it has never seen.

| Split | Exam analogy | What it is for |
| --- | --- | --- |
| Training | Homework | Fit weights and biases. |
| Validation | Mock exam | Choose settings such as the learning rate or number of layers. |
| Test | Final exam | Evaluate the chosen model on data held back from those decisions. |

A flat line that misses even the training pattern **underfits**. A complicated curve that follows every training fluctuation but fails on new rides **overfits**. If you keep changing the model after checking the test results, the test set has become part of model selection.

**Regularization** adds a cost for complexity. L1 penalizes the sum of absolute weights and can set some to zero. L2 penalizes the sum of squared weights and encourages smaller values. Dropout randomly switches off units during training. The lecture shows these ideas in an interactive network. (Slides 36–38, [51:13](transcript.md#5113--the-exam-analogy))

## 5. Go beyond straight lines

The lecture’s XOR example puts blue points at $(1,1)$ and $(-1,-1)$, and orange points at $(1,-1)$ and $(-1,1)$. The two colors alternate around a square. A single straight line cannot separate them.

A **hidden layer** builds new features. The activation ReLU, short for rectified linear unit, keeps positive numbers and replaces negative ones with zero. For these four inputs, the slide uses two hidden units:

$$
h_1=\max(0,x_1+x_2),\qquad h_2=\max(0,-x_1-x_2)
$$

| Input | Hidden features $(h_1,h_2)$ | Score $h_1+h_2-1$ |
| --- | --- | ---: |
| $(1,1)$ | $(2,0)$ | 1 |
| $(-1,-1)$ | $(0,2)$ | 1 |
| $(1,-1)$ | $(0,0)$ | −1 |
| $(-1,1)$ | $(0,0)$ | −1 |

Now one line in the new feature space separates the classes. Without the nonlinear activation, stacking linear layers still gives an affine rule. The lecturer illustrated this with a [spiral experiment in TensorFlow Playground](https://playground.tensorflow.org/#problem=classification&dataset=spiral&regDataset=reg-plane&activation=relu&networkShape=8,8,8,8&learningRate=0.03&regularization=none&regularizationRate=0&noise=0&percTrainData=70&batchSize=10&showTestData=false&discretize=false&x=true&y=true). Try changing ReLU to linear and comparing the boundary. (Slides 39–44)

### One training step in a neural network

On slide 45, two active hidden units output 3 and 1. Their output weights are 1 and 3. Two other units output zero.

1. **Forward pass.** The prediction is $1(3)+3(1)=6$.
2. **Loss.** The target is 10, so the squared error is $(6-10)^2=16$.
3. **Backward pass.** The loss changes by $2(6-10)=-8$ per small change in the prediction. The first output weight controls the prediction through a hidden value of 3, so its gradient is $-8(3)=-24$. Backpropagation uses the chain rule to carry this calculation back through the layers.
4. **Update.** With learning rate 0.005, the first output weight becomes $1-0.005(-24)=1.12$. After updating all the weights, the slide’s prediction is about 8.45 and the loss about 2.4.

[Read the walkthrough at 1:04:45](transcript.md#10445--one-training-update) · [Work through the update](practice.md#8-follow-one-weight-through-backpropagation)

## The whole lecture in one equation

$$
\theta^*=\underset{\theta}{\arg\min}\ \frac{1}{n}\sum_{i=1}^{n}\ell(f_\theta(x_i),y_i)
$$

Read it from the inside out. For ride $i$, the rule $f_\theta$ turns features $x_i$ into a prediction. The loss $\ell$ compares it with the label $y_i$. Sum the losses and divide by the number of examples $n$. The *arg min* asks which choice of parameters $\theta$ makes that average smallest. This is **empirical risk minimization**. The validation and test sets tell us how well that choice transfers to new rides.

[Practice with solutions](practice.md) · [Lecturer’s interactive slides](https://ml-foundations.sushant.no/) · [Next: how a network learns from pixels](02-computer-vision.md)
