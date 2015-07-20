# Soletta Machine Learning (SML)

SML is an open source machine learning library for development of IoT devices. It provides APIs to handle with client side AI and an easy to use flow-based Soletta module.

Initially supporting neural networks and fuzzy logic learning, using well established open source libraries it could be easily extended to support others.

See [[Getting Started on SML]] for a tutorial.

# Introduction to Machine Learning

## Neural Networks

## Fuzzy Logic

# Introduction to Soletta Machine Learning

## Engines Comparison

### Neural Networks
#### Pros:
* Better when interpolation is needed
* Low memory consumption
* Prediction is faster
* For neural network previously trained and where there is no need for retraining, memory consumption is even lower.
* Always provide a prediction, even if the state is completely new

#### Cons:
* Training takes longer and training time is unpredictable
* It does not work while not collect enough data
* Tends to forget old events

### Fuzzy Logic
#### Pros:
* Better results when using id fields as inputs or outputs
* Training is faster
* Start to provide prediction just after first read

#### Cons:
* Higher memory consumption
* Tends to forget non recurring events
* only it provides prediction when the state is similar to state already previously read. This is only a problem when there is a need for prediction in all iterations.

# Code

Code is hosted at [GitHub](https://github.com/solettaproject/soletta-machine-learning) under BSD 3-clauses license.