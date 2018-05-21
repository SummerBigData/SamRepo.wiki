Welcome to the StanfordExercise5-SL wiki!

In the first part of this exercise, we are given a dataset of seven training examples (with unknown interpretation). Here is the dataset plotted:

[[/images/ex5/data.png|data]]

We are then tasked with finding a fifth order polynomial that fits this data (i.e. find theta_0, theta_1,...,theta_5) with regularization parametrized by (lambda): 0, 1, and 10. The polynomial described by the learned coefficients was then plotted along with the dataset. Here is the plot for lambda = 0:

[[/images/ex5/data_linreg_0.png|lin_lambda0]]

for lambda = 1:

[[/images/ex5/data_linreg_1.png|lin_lambda1]]

and for lambda = 10:

[[/images/ex5/data_linreg_2.png|lin_lambda10]]

It can be seen that with no regularization (lambda = 0), since there are only seven training examples, the model is overfitting the data and unlikely to generalize well. When lambda = 10, the polynomial starts to approximate a straight line and therefore underfits the data. When lambda = 1, only the higher order terms are drastically suppressed and the model looks like a cubic function that may generalize well.

Then we are tasked with implementing logistic regression with regularization using Newton's Method. We are given 117 training examples each with a 2D x vector containing a "u value" and a "v value" with some values corresponding to y = 0 and some to y = 1. Here is the data visualized:

[[/images/ex5/data2.png|data2]]

As one can see, the decision boundary that makes the most sense is elliptical. 

Each x vector was then transformed into a 28-dimensional vector by creating a feature as such: [1, u, v, u^2, uv, v^2,...,u^5, u^4*v,...,v^5]. After ~5 iterations of Newton's Method, the norms of the the theta vector were found to be 1302.64949819, 4.23997933428, and 0.93837388343 for lambda equal to 0, 1, and 10 respectively. I could not get the decision boundaries correct however.