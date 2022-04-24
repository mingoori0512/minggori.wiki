## 비교

Hidden Markov Models: label dependency-Markov assumption, rich features?-no

MEMM: label dependency-Markov assumption, rich features?-yes

CRF: label dependency-pairwise through entire sequence, rich features?-yes

RNN(최근 동향): label dependency-none, rich features?-distributed 

* The information that's passed between states is not the categorical choice(VBZ) but a hidden state that generated the distribution

* Recurrent neural network

   * RNNs allow arbitarily-sized conditioning contexts and condition on the entire sequence history.

   * RNNs for language modeling are already performing a kind of sequence labeling: at each time step, predict the word from V conditioned on the context

   * For POS tagging, predict the tag from y conditioned on the context

## RNNs for POS

* To make a prediction for y(t), RNNs condition on all input seen through time t(x1,...,xt)

* But knowing something about the future can help(x(t+1),...xn)

## Bidirectional RNN

* A powerful alternative is make predictions conditioning both on the past and future.   

* Two RNNs

   * One running left-to-right

   * One right-to-left

* Each produces an output vector at each time step, which we concatenate

## Training BiRNNs

* Given this definition of an BiRNN:

* We have 8 sets of parameters to learn(3 for each RNN + 2 for the final layer)

## Subword information

* We saw subword information used for creating embeddings(FastText-Python lib)

* Another alternative is to use standard word embeddings(vector 1) and reason about subword information(vector 2) within a model.  

BiLSTM for each word; concatenate final state of forward LSTM, backward LSTM, and word embedding as representations for a word.

Character CNN for each word; concatenate character CNN output and word embedding as representation for a word.

(character embeddings -> convolution -> max pooling)

## RNNs for POS(*******)

error가 처음 혹은 먼 output까지 전달될 수 있는가?

먼 정보도 전달을 효과적으로 할 수 있다?

1.prediction: can the information from far away get to the time step that needs it?(x->y)

2. training: Can error reach that far back during backpropagation?(error 전달/parameter update)        

## RNNs

* Recurrent networks are deep in that they involve one "layer" for each time step(e.g., words in sentence)

* Vanishing gradient problem: as error is back propagated through the layers of a deep network, they tend toward 0. -> deep layer에서 처음 발생시킨 error가 0에 수렴하는 현상(SGD)

## Long short-term memory network(LSTM) + GRU

LSTM: RNN의 변형(업그레이드)

* Designed to account for the vanishing gradient problem

* Basic idea: split the s(state-각각의 input마다 state가 존재) vector propagated(전파하다) between time steps into a memory component and a hidden state component           

## LSTMs: 추가연산 gating 방식

## Gates

* LSTMs gates control the flow of information

* A sigmoid squashes(억지로 밀어넣다) its input to between 0 and 1

* By multiplying the output of a sigmoid elementwise with another vector, we forget information in the vector(if multiplied by 0) or allow it to pass(if multiplied by 1)

(중요하지 않으면 prediction에 반영되지 않도록 정보를 잊는 것)

* Forget gate: as a function of the previous hidden state and current input, forget information in the memory

* Input gate(but forget some information about the current observation)

* Update the memory(but forget some information about the current observation)

* The memory passes directly to the next state

* Output gate: forget some information to send to the hidden state

* The hidden state is updated with the current observation and new context.

## How much context?

* For language modeling, LSTMs are aware of about 200 words of context(through memory gate)

* Ignores word order beyond 50 words

## GRU

* A gated recurrent unit adopts the same gating mechanism as an LSTM, but **reduces the number of parameters** to learn.

* Only one context vector(not a separate memory and hidden state vector) gets passed between timesteps.

* 2 gates(reset and update) instead of 3.(LSTM보다 더 간단함)

## Neural sequence labeling

* Large design space for exploration in these models:

   * RNN/LSTM/GRU

   * Stakcing

   * Hidden dimension size

   * Training with dropout and other forms of regularization

## LSTM/RNN

* Is an RNN the same kind of sequence labeling model as an MEMM or CRF?

* It doesn't use nearby labels in making predictions!(More like logistic regression in this respect)

## Recurrent neural network

* How could we incorporate nearby label information into a single-direction RNN?

## BERT

* Transformer-based model(Vaswani et al. 2017) to predict masked word using bidirectional context + next sequence prediction

* Generates multiple layers of representations for each token sensitive to its context of use.(Attention 기반 language model)

- Each token in the input starts out represented by token and position embeddings

- The value for time step j at layer i is the result of attention over all time steps in the previous layer i-1.(Attention 고려)

(next sequence를 고려하는 것이 BERT)

- At the end of this process, we have one representation for each layer for each token

## BERT

* BERT can be used not only as a language model to generate contextualized word representations, but also as predictive model(task: classification) whose parameters are fine-tuned to a task.

* Pre-training: train BERT through masked language modeling and next-sentence prediction to learn the parameters of BERT layers. Trained on Wikipedia + BookCorpus

* Task fine-tuning: add additional linear transformation + softmax to get distribution over output space. Trained on annotated(주석이 달린) data.


           