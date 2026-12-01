[Reference](ml/README.md)

Logistic Regression solves the problem of binary classification using
probability theory.

Typical binary classification problems:

1. Is the email spam
2. Will the customer default on the loan
3. Will it rain tomorrow

Bernoulli distribution is a probabilistic distribution for a random variable
that takes exactly two possible values. The PMF is used to calculate its mean
and variance. Mean value is the probability of success.

Success Predictors -> Logistics Regression Model -> Bernoulli Distribution

Success Predictors are variables in a linear equation. Since the output can be
any real number, equate it to the log of odds. Now equate the log of odds to
a real number z. After some math you get the logistic function ( sigmoid
function ).

Properties of the sigmoid function are ...
