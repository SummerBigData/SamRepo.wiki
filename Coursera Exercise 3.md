Welcome to the CourseraExercise3-SL wiki!

In this exercise, we are asked to classify the MNIST dataset which consists of 5000 20x20 grayscale images, each labeled 1-10. Here is a random image of each digit displayed:

[[/images/examples.png|examples]]

First, we are tasked with creating a model using logistic regression to classify these digits. Therefore, 10 different sets of weights must be learned to distinguish every digit. Four different methods of cost minimization we tested: Newton's method (as in exercise 5) exiting when cost converges (self), Newton's method exiting after 15 iterations (self_long), CG, and BFGS. Each of these methods was also tested with regularization. 

Below are the total accuracy of prediction of all models:

`Total Accuracy for CG: 0.982200.
Total Accuracy for LONG_SELF: 0.893000.
Total Accuracy for SELF: 0.893000.
Total Accuracy for BFGS_REG: 0.944600.
Total Accuracy for LONG_SELF_REG: 0.874400.
Total Accuracy for SELF_REG: 0.874400.
Total Accuracy for CG_REG: 0.944600.
Total Accuracy for BFGS: 0.973000.`

As one can see, the most accurate method was CG (Convergent Gradient) with just over 98% accuracy!

I also plotted the bar charts displaying the accuracy of each model according to digit (the first plot has no regularization while the second does):

[[/images/acc_unreg.png|acc_unreg]]

[[/images/acc_reg.png|acc_reg]]

It can be seen that the models I implemented myself had quite a bit of trouble classifying 5's for some reason.
Next, for each model, I took the digit that it was the worst at classifying and plotted the first example of that digit that it incorrectly classified:

[[/images/incorrect.png|incorrect]]

Apparently, the most common mistake is to classify a 3 as a 5 or vice versa.

Finally, we are given the weights for a neural network with a hidden layer of 25 neurons. This model achieved just over 97.5% accuracy; very good but not quite as good as Convergent Gradient. With more hidden neurons or more hidden layers, it is likely the neural network would outperform the logistic regression approach.