Welcome to the StanfordExercise2-SL wiki!

This repository contains the code for exercise for the Stanford Machine Learning course. The data for this exercise consists of two arrays, each of 50 elements. The first array is the age in years of 50 people. The second is each of their corresponding heights in meters. The goal is to predict a new person's height based on their age using linear regression. Plotting the data:

[[/images/ex2/data.png|data]]

it can be seen that there is most likely a linear relationship between the two variables. Running gradient descent  starting with the theta vector as [0, 0], the final theta vector was computed as [0.749000, 0.064093] after about 900 iterations. It was deemed that the cost was converging when the gradient of the cost was near zero (specifically when the sum of dJ/dT_0 and dJ/dT_1 were less than an arbitrary value of 0.0001). Plotting the data, now with the learned regression line:

[[/images/ex2/data_linreg.png|data_linreg]]

it is clear that these parameters are a good fit for the data. Lastly, I created a contour plot of the cost function given a 100x100 matrix of theta values with T_0 ranging from -3 to 3 and T_1 ranging from -1 to 1. The corresponding plot is:

[[/images/ex2/cost_contour.png|cost_contour]]
