## Binary logistic regression

P(y=1|x,Beta) = 1 / 1 + exp(-sigma(i=1~F)x(i)*Beta(i)

output space y = {0,1}

x = feature vector(input data로 user가 주는 값)

Beta = coefficients(=parameter)

BIAS = 값을 보정하기 위해 추가

logistic regression은 1 또는 0으로 수렴할 확률이 높음. 따라서 분류 문제에 적합함.

## Features

* As a discriminative classifier, **logistic regression doesn't assume features are independent** like Naive Bayes does.

* Its power partly comes in the ability to create richly expressive features without the burden of independence.

* We can represent text through features that are not just the identities of individual words, but any feature that is scoped over **the entirety of the input.**

* Features are where you can encode you own domain understanding of the problem.

## Likelihood

Remember the likelihood of data is its probability under some parameter values

In maximum likelihood estimation, we pick the values of the parameters under which the data is most likely.

feature는 사실 결정돼 있음.

## Conditional Likelihood

for all training data, we want the probability of the true label y for each data point x to be high

This principle gives us a way to pick the values of the parameters Beta that maximize the probability of the training data <x,y>

The value of Beta that maximizes likelihood also maximizes the log likelihood

The log likelihood is an easier form to work with

We want to find the value of Beta that leads to the highest value of the conditional log likelihood

We want to find the value of Beta that make the value of this function the greatest

## Gradient descent

**If y is 1 and p(x)=0, then this still pushes the weights a lot**

**If y is 1 and p(x)=0.99 then this still pushes the weights just a little bit**

## Stochastic gradient descent

* Batch gradient descent reasons over every training data point for each update of Beta. This can be slow to converge.

* Stochastic gradient descent **updates Beta after each data point.**

## Practicalities

* When calculating the P(y|x) or in calculating the gradient, you don't need to loop through all features-only those with **nonzero values**

* Which makes sparse, binary values useful

* Many features that show up rarely may likely only appear(by chance) with one label(아주 드물게 등장하는 feature 하나의 label에만 영향을 준다.)

* More generally, may appear so few times that the noise of randomness dominates(상대적으로 중요하지 않은 feature들이 영향을 크게 끼칠 수도 있다.)

## Feature Selection

* We could threshold features by minimum count but that also throws away information

* We can take a probabilistic approach and encode a prior belief that all Beta should be 0 unless we have strong evidence otherwise

## L2 regularization(feature의 복잡도를 낮추기 위해서 완만하게 하는 것)

* We can do this by changing the function we're trying to optimize by adding a penalty for having values of Beta that are high

* This is equivalent to saying that each Beta element is drawn from a Normal distribution centered on 0.

* n control how much of a penalty to pay for coefficients that are far from 0(optimize on development data)

# L1 regularization

* L1 regularization encourages coefficients to be exactly 0.

* n again controls how much of a penalty to pay for coefficients that are far from 0(optimize on development data)

## Multiclass logistic regression

* outspace y = {1,....K}

* note that we have 3 sets of coefficients here-one for each class(positive, negative, neutral)




