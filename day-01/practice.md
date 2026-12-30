# Day 1 · Session 1 practice

[Study notes](01-machine-learning.md) · [Timestamped transcript](transcript.md) · [Lecture slides](slides/01-machine-learning.pdf)

Try each question before opening the answer. A pencil and a calculator are enough. The first examples use the lecture’s Kathmandu rides. The later questions extend them with small practice cases.

## 1. Find the fare rule

The rides in the opening example cost NPR 100 for 2 km, 150 for 4 km and 200 for 6 km. Assume a straight line $\hat y=wx+b$.

1. What does each additional kilometre cost?
2. What starting charge makes the line fit the first ride?
3. Predict the cost of a 7 km trip. What assumption are you making about the next ride?

<details>
<summary>Show the answer</summary>

The rate is $(150-100)/(4-2)=25$ rupees per kilometre. The first ride gives $100=25(2)+b$, so $b=50$. The rule is $\hat y=25x+50$.

A 7 km trip costs an estimated $25(7)+50=225$. We assume the same pattern continues beyond 6 km and that distance alone is enough for this estimate. Other circumstances could change the fare. (Slides 5–6)

</details>

## 2. Choose features before the trip

A model predicts the fare before you pay. You have the distance, estimated travel time, the rider’s shirt color and the final amount paid. Which two could help? Which one would leak the answer?

Use the two-feature model from slide 11 with weights $(25,0.5)$ and bias 40. Compare a 7 km ride taking 20 minutes with a 7 km ride taking 40 minutes.

<details>
<summary>Show the answer</summary>

Distance and estimated time are available when you make the prediction. The shirt color is unlikely to help. The final amount paid is the target, so including it would leak the answer.

The first prediction is $25(7)+0.5(20)+40=225$. The second is $25(7)+0.5(40)+40=235$. The extra 20 minutes add 10 rupees. The distance-only rule in Exercise 1 assigns both trips the same fare.

</details>

## 3. Reverse a conditional probability

Suppose 5% of rides are canceled. Of the riders who cancel, 80% have been stationary for three minutes. Of the riders who complete the trip, 20% have been stationary.

Imagine 10,000 rides. Count the stationary riders in each group. What fraction of stationary riders cancel? Repeat with a 20% cancellation rate, keeping the two stationary rates fixed.

<details>
<summary>Show the answer</summary>

| Cancellation rate | Stationary and cancel | Stationary and complete | Chance of cancellation given stillness |
| --- | ---: | ---: | ---: |
| 5% | $500(0.8)=400$ | $9500(0.2)=1900$ | $400/2300\approx17.4\%$ |
| 20% | $2000(0.8)=1600$ | $8000(0.2)=1600$ | $1600/3200=50\%$ |

The denominator includes everyone who was stationary. The 80% figure uses only the cancellation group. This difference is the point of the probability tree on slides 18–19.

</details>

## 4. Take one gradient step

Use $L(w)=(w-2.5)^2$ and start at $w=-2$. The gradient there is −9. Calculate the new weight and loss for learning rates 0.05, 0.5 and 1.1. Which rate reaches the minimum in one step?

<details>
<summary>Show the answer</summary>

Use $w_{\text{new}}=-2-\eta(-9)$. The initial loss is 20.25.

| Learning rate | New weight | New loss |
| ---: | ---: | ---: |
| 0.05 | −1.55 | 16.4025 |
| 0.5 | 2.5 | 0 |
| 1.1 | 7.9 | 29.16 |

The rate 0.5 reaches the minimum for this particular curve. The rate 1.1 crosses the minimum and ends up farther away than the start. (Slides 27–28)

</details>

## 5. Compare two ways of scoring mistakes

Two models predict three fares. Model A has absolute errors of 0, 0 and 30 rupees. Model B misses each fare by 12 rupees. Compare their mean absolute error and mean squared error. Which model would you choose if a single large miss is especially costly?

<details>
<summary>Show the answer</summary>

A has MAE $30/3=10$ and MSE $900/3=300$. B has MAE 12 and MSE $12^2=144$. A wins on absolute error. B wins on squared error, which gives the large miss more weight. For the stated goal, B is the better choice. This extends the comparison on slide 22.

</details>

## 6. Score the event that happened

Two models predict acceptance probabilities of 0.95 and 0.65. The rider declines. What probability did each model give the observed outcome? Compute the negative log loss using the natural logarithm. Which model pays a larger penalty?

<details>
<summary>Show the answer</summary>

The observed event is a decline. Its probabilities are $1-0.95=0.05$ and $1-0.65=0.35$. The losses are $-\ln(0.05)\approx3.00$ and $-\ln(0.35)\approx1.05$. The first model pays more because it gave the observed event less chance.

Check the full three-ride example on slide 34. Before this ride, A had a lower total loss. After it, B has the lower total.

</details>

## 7. Choose a model without using the test set

You fit three models on the same training set. The numbers are mean squared errors.

| Model | Training | Validation |
| --- | ---: | ---: |
| Flat line | 90 | 95 |
| Straight line | 12 | 15 |
| Flexible curve | 0 | 85 |

Which model would you select? Which looks like underfitting and which looks like overfitting? When do you use the test set?

<details>
<summary>Show the answer</summary>

The straight line has the lowest validation error. The flat line struggles even on training data, suggesting underfitting. The flexible curve fits training exactly but performs poorly on validation, suggesting overfitting.

After choosing the model and its settings, use the untouched test set for a final estimate. If you choose the model using test scores, those scores no longer give an independent check. (Slides 36–38)

</details>

## 8. Follow one weight through backpropagation

The network on slide 45 takes inputs $(2,1)$. Its first two hidden units use weights $(1,1)$ and $(1,-1)$, with ReLU and no bias. The other two hidden units are inactive. The output weights for the active units are 1 and 3. The target is 10.

1. Compute the two active hidden values and the prediction.
2. Find the squared loss and its derivative with respect to the prediction.
3. Multiply that derivative by the first hidden value to get the gradient for the first output weight. Update it using learning rate 0.005.

<details>
<summary>Show the answer</summary>

The hidden values are $\max(0,2+1)=3$ and $\max(0,2-1)=1$. The prediction is $1(3)+3(1)=6$. The loss is $(6-10)^2=16$ and its derivative with respect to the prediction is $2(6-10)=-8$.

The first output weight has gradient $-8(3)=-24$, so its new value is $1-0.005(-24)=1.12$.

**Optional check.** Updating all the active weights together gives hidden weight pairs $(1.08,1.04)$ and $(1.24,-0.88)$, with output weights 1.12 and 3.04. The new hidden values are 3.2 and 1.6. The prediction is $1.12(3.2)+3.04(1.6)=8.448$. The new loss is about 2.41. All gradients for this step use the original forward pass.

</details>

[Return to the notes](01-machine-learning.md) · [Continue to computer vision](02-computer-vision.md)
