> How do we find the best h(x) to approximate the true maaping?

1. rule based

   ex) if x has characters in unicode point range 0370-03FF: h(x) = greek

2. supervised learning(지도학습)

   given training data in the form of <x,y> pairs, learn h(x)



> Text categorization problems

language ID

spam classification

authorship attribution

genre classification

sentiment analysis



> Sentiment Analysis

* Sentiment Dictionaries

   General Inquirer(1966)

   MPQA subjectivity lexicon

   LIWC

   AFINN

   NRC Word-Emotion Association Lexicon(EmoLex)

* Hard: requires deep world + contextual knowledge


> Supervised Learning

components

   1. the formal structure of the learning method(what's the relationship between the input and output?)

      -> Naive Bayes, Logistic Regression, convolutional neural network, etc.
   
   2. the representation of the data(X 벡터의 숫자의 나열)

_> Representation for Sentiment Analysis_

   _1. Only positive/negative words in MPQA_

   _2. Only words in isolation(bag of words)_

   _3. Conjunctions of words(sequential, skip ngrams, other non-linear combination)_

   _4. Higher-order linguistic structure(ex. syntax)_

* Bag of words: representation of text only as the counts of words that it contains

> Naive Bayes

   * Given access to <x,y> pairs in training data, we can train a model to estimate the class probabilities for a new review.
 
   * With a bag of words representation(in which each word is independent of the other), we can use Naive Bayes

   * 특징: Probabilistic model; not as accurate as other models(see next two classes) but fas to train and the foundation for many other probabilisitc techniques.

> Random variable

   A variable that can take values within a fixed set(discrete-분류) or within some range(continous-회귀)

> P(X=x)

   probability that the random variable X takes the value x(ex. 1)
   
   2개의 조건

   1. Between 0 and 1

   2. Sum of all probabilities = 1

   We want to infer the probability distribution that generated the data we see.

> Independence

   * Two random variables are independent if:
   P(A, B) = P(A) X P(B) -> 각각의 확률이 서로의 확률에 영향을 미치지 X

   * Information about one random variable (B) gives no information about the value of another (A)
   P(A) = P(A|B), P(B) = P(B|A)

> Data Likelihood

   The likelihood gives us a way of discriminating between possible alternative parameters, but also a strategy for picking a single best parameter among all possibilities

> Maximum Likelihood Estimate

   This is a maximum likelihood estimate for P(X); the parameter values for which the data we observe (X) is most likely

> Conditional Probability(조건부 확률)

   P(X=x|Y=y)
   
   Probability that one random variable takes a particular value given the fact that a different variable takes another

   P(Xi=hate|Y=+)

> Aside: use logs

   Multiplying lots of small probabilities(all are under 1) can lead to **numerical underflow**(converging to 0)

> A simple classifier

   The classifier we just specified is a maximum likelihood classifier, where we compare the likelihood of the data under each class and choose the class with the highest likelihood

   - Likelihood: probability of data(here, under class y)  P(X=xi....xn|Y=y) [y라는 조건 하에서 X의 곱들이 나올 확률)

   - Prior probability of class y P(Y=y)

   P(Y=y|X=x) = P(Y=y)P(X=x|Y=y) / Sigma y P(Y=y)P(X=x|Y=y)
   
   P(Y=y|X=x): Posterior belief that Y=y given that X=x
   
   P(Y=y): Prior belief that Y=y(before you see any data)

   P(X=x|Y=y): Likelihood of the data given that Y=y

   Sigma y P(Y=y)P(X=x|Y=y): This sum ranges over p=positive + y=negative (so that is sums to 1)

> Priors
  
   Priors can be informed(reflecting expert knowledge) but in practice, but in priors in Naive Bayes are often simply estimated from training data

   P(Y=+) = + / total tests

> Smoothing

   Maximum likelihood estimates can fail miserably when features are never observed with a particular class.

   solution 1. add a little probability mass to every element.

   # Maximum likelihood estimate

   P(xi|y) = ni,y / ny

   # Smoothed estimates

   P(xi|y) = ni,y+alpha / ny +V*alpha (same alpha for all xi)
   
   P(xi|y) = ni,y+alpha(i) / ny +sigmaV*alpha(j) (possibly different alpha for each xi)

   ni,y = count of word in class y
   
   ny = number of words in y

   V = size of vocabulary

> Naive Bayes training

   P(Y=y|X=x) = P(Y=y)P(X=x|Y=y) / Sigma y P(Y=y)P(X=x|Y=y)

   At test time, use those estimated probabilities to calculate the posterior probability of each class y and select the class with the highest probability

   P(Y=y)P(X=x|Y=y): Training a Naive Bayes classifier consists of estimating these two quantities from training data for all classes y






   

   



   



