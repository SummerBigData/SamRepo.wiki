Welcome to the StanfordExercise4-SL wiki!

In this exercise, we are given the score on two exams and whether or not they were admitted to college for 40 students. The goal being to use logistic regression to predict whether or not a student will be admitted given their test scores. First, I plotted the data with a red marker corresponding to a student being admitted and a blue marker representing the opposite:

[[/images/data.png|data]]

Then using Newton's Method to learn the parameters of the model and claiming that convergence occurs when the gradient it near zero, after 1962 iterations, theta was determined to be [-16.378740, 0.148341, 0.158908]. Plotting the decision boundary:

[[/images/data_logreg.png|data_logreg]]

it can be seen that this set of parameters does a good job of splitting the dataset. I also plotted the cost over time:

[[/images/cost.png|cost]]

Finally, the exercise asked to compute the probability that a student with exam scores of 20 and 80 would not be admitted to college. This was computed as 0.667995.
