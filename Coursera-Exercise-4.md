In this exercise, we are asked to implement the backpropagation algorithm for computing the gradient of a neural network's cost.

Testing the accuracy of the network on the training set (of 5000) yielded tremendous accuracy (~99%) initially. However, when the network was trained on the dataset of 60000 28x28 images and tested on 10000 separate images, the accuracy was horrendous (~10%). After debugging, I realized that since the initial dataset was sorted into 1,1,1,...,1 (500), 2,2,2...,2 (500), that the model was simply learning this pattern of labels.  

My solutions was twofold: to first split the toy dataset into a training set of 4000 and a testing set of 1000 and then shuffle both sets. I also increased lambda to reduce the probability of overfitting. Once I did this, I achieved an accuracy of 98.4% on the test set after ~300 iterations of scipy's convergent gradient minimization.

For each number 0-9, I selected a random index and displayed the model's probability that the image at that index was the correct digit. Here are those results:

* n = 0: 0.828341
* n = 1: 0.994228
* n = 2: 0.999045
* n = 3: 0.996443
* n = 4: 0.989770
* n = 5: 0.996123
* n = 6: 0.967674
* n = 7: 0.908072
* n = 8: 0.990679
* n = 9: 0.997378

I also created a confusion matrix for the accuracy of the model:

[[/images/c-ex4/confusion_mat.png|conf_mat]]

For each digit, I also calculated the most common false positive for that digit and its occurrences:

* 0: (8, 1)
* 1: (2, 1)
* 2: (4, 2)
* 3: (7, 4)
* 4: (1, 2)
* 5: (3, 3)
* 6: (0, 2)
* 7: (1, 2)
* 8: (0, 2)
* 9: (3, 2)

A random one of these false positives for each digit was then displayed:

[[/images/c-ex4/wrong_digits.png|wrong_dig]]

The last visualization I did was to try and visualize the hidden layer of the network. Since the hidden layer had 25 neurons, I created a vector of length 25 and for each element, I set that element very close to 1 and the others very close to 0. I then took the inverse of the theta matrix for the first layer and displayed the resulting 20x20 image:

[[/images/c-ex4/hidden_activs.png|hid_act]]