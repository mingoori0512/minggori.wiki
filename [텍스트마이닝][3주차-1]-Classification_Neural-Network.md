## History of NLP(https://www.cs.cornell.edu/courses/cs674/2003sp/history-4up.pdf)

언어학에서 같이 발달함

* Foundational insights, 1940s/1950s

* Two camps(symbolic/stochastic), 1957-1970

* Four paradigms(stochastic, logic-based, NLU, discourse modeling), 1970-1983

* Empiricism and FSM(1983-1993)

* Field comes together(1994-1999)

* Machine Learning(2000-today)-이전 시간까지 배운 것들

* Neural networks(~2014-today)

"Word Embedding" in NLP papers: 2014년부터 급증함.

## Neural Networks in NLP

* Language modeling

* Classification

* Syntactic parsing

* CCG super tagging

* Machine translation

* Dialogue agents(대리인)

## Neural Networks

* Discrete(0 or 1로 표현 가능한 것), high-dimensional representation of inputs(one-hot vectors) -> low-dimensional "**distributed**" representations.

* Static representations -> contextual representations, where representations of words are sensitive to local context.

* Non-Linear interactions fo input features

* Multi layers to capture hierarchical(계층구조-수직,선후관계) structure

* Neural network libraries

TensorFlow, pytorch, theano, keras, aynet


## Logistic Regression

P(y=1) = 1 / 1+exp(-sigma(i=1~F)x(i)*beta(i)

# Stochasctic Gradient Descent

Calculate the derivative(유도체, 파생물) of some loss function with respect to parameters we can change, update accordingly to make predictions on training data a little less wrong next time.

## Feedforward neural network(순방향 신경망)

* Input and output are mediated by at least one hidden layer.

* For simplicity, we're leaving out the bias term, but assume most layers have them as well.

* the hidden nodes are completely determined by the input and weights

   hj = f(sigma(i=1~F)xi*Wi,j

## Activation functions

보충: 입력 신호의 총합을 출력신호로 변환하는 함수를 일반적으로 Activation Function이라고 한다. 

: 앞에서의 input*weight 주어진 신호를 다음 레이어로 보낼지 말지 결정하는 역할

sigmoid(Z) = 1 / 1+exp(-Z)

* We can think about logistic regression as a neural network with no hidden layers

* We can express y as a function only of the input x and the weights W and V

* This is hairy, but differentiable
(전체를 미분 가능)

* Backpropagation: given training samples of <x,y> pairs, we can use stochastic gradient descent to find the values of W and V that minimize the loss.

## Neural Networks

* Tremendous flexibility on design choices(exchange feature engineering for model engineering)

* articulate model structure and use the chain rule to derive parameter updates.

## Regularization(정규화)

* Increasing the number of parameters = increasing the possibility for overfitting to training data(early-stopping이 필요함)

* L2 regularization: penalize W and V for being too large

* Dropout: when training on a <x,y> pair, randomly remove some node and weights.

* Early stopping: stop backpropagation before the training error is too small.

## Convolutional Networks(합성곱, 두 함수를 서로 곱해 합한다는 것)

* with convolution networks, the same operation is(i.e., the same set of parameters) is applied to different regions of input

h1 = sigmoid(x1W1+x2W2+x3W3)

h2 = sigmoid(x3W1+x4W2+x5W3)

h3 = sigmoid(x5W1+x6W2+x7W3)

## Indicator vector

* Every token is a V-dimensional vector(size of the vocab) with a sigle 1 identifying word

* We'll get to distributed representations of words

* for indicator vectors, we're just adding these numbers together -> for dense input vectors(e.g. embeddings), full dot product

## Pooling

* Down-samples a layer by selecting a single point from some set

* Max-pooling selects the largest value

## Global Pooling

* Down-samples a layer by selecting a single point from some set

* Max-pooling over time(global max pooling) selects the largest value over an entire sequence

* very common for NLP problems

## Convolutional networks

* convolution - max pooling : This defines one filter.

* We can specify multiple filters; each filter is a separate set of parameters to be learned

* With max pooling, we select a single number for each filter over all tokens

* e.g. with 100 filters, the output of max pooling stage = 100-dimensional vector

* If we specify multiple filters, we can also scope each filter over different window sizes

## CNN as important ngram detector

* Higher-order ngrams are much more informative than just unigrams

* We can think about a CNN as providing a mechanism for detecting import(sequential) ngrams without having the burden of creating them as unique features





