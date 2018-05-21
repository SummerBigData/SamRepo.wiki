Welcome to the StanfordExercise3-SL wiki!

In this exercise, we are given a dataset about housing prices in Portland, Oregon. The data consists of 47 training examples where each example maps a living area in square feet and a number of bedrooms to a price in dollars. The goal is to predict the price of a new house given the information about square footage and bedrooms.

First, the data was normalized since living area had a much higher mean and standard deviation than the number of bedrooms. Then, learning rates of [0.5, 0.05, 0.005] were tested to see how the cost would converge over 50 iterations:

[[/images/ex3/cost.png|costs]]

It can be seen that the higher the learning rate, the faster the cost converges. Not shown in this plot, since it skewed the data, but if a learning rate greater than 2.5 was chosen, the cost diverges over 50 iterations.

The theta vector was then calculated analytically using the normal equation and [89597.9095428, 139.21067402, -8738.01911233] was obtained. And the price of a house with 1650 square feet and 3 bedrooms was predicted to be approximately $293081.464335.