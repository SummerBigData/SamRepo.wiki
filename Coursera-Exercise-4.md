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

Then I trained the classifier on the full MNIST dataset of 60000 28x28 training images with 10000 test images. I tried plotted the cost and accuracy for each model trained while varying regularization, sample size, and hidden layer size. Here is the comparison for varying sample size:

[[/images/c-ex4/svar.png|svar]]

for lambda (regularization):

[[/images/c-ex4/lvar.png|lvar]]

and for hidden layer size:

[[/images/c-ex4/hvar.png|hvar]]

I ended up settling on a model with lambda = 3 and 2 hidden layers with sizes 50 and 25. Here is the confusion matrix for the model:

[[/images/c-ex4/confusion_mat.png|confmat]]

Testing the accuracy of this model yields 96.42% accuracy on the test set. For each digit:

Accuracy for 0: 0.981633
n = 0: 0.988381

Accuracy for 1: 0.989427
n = 1: 0.999713

Accuracy for 2: 0.962209
n = 2: 0.999781

Accuracy for 3: 0.973267
n = 3: 0.997528

Accuracy for 4: 0.968432
n = 4: 0.985129

Accuracy for 5: 0.946188
n = 5: 0.999890

Accuracy for 6: 0.966597
n = 6: 0.999810

Accuracy for 7: 0.957198
n = 7: 0.999423

Accuracy for 8: 0.950719
n = 8: 0.999907

Accuracy for 9: 0.941526
n = 9: 0.998749

Here is a histogram of the confidence (probability) of the predicted digit when the model is correct:

[[/images/c-ex4/pred_corr.png|pc]]

and for the predicted digit when the model is incorrect:

[[/images/c-ex4/pred_wrong.png|pw]]

I also calculated the most common false negative (the digit that each number was incorrectly classified as) for each digit:

    (FP, Count)
* n=0: (9, 5)
* n=1: (8, 5)
* n=2: (3, 7)
* n=3: (5, 8)
* n=4: (9, 16)
* n=5: (3, 14)
* n=6: (0, 8)
* n=7: (2, 15)
* n=8: (3, 8)
* n=9: (4, 19)

and here is an example of one false positive for each digit:

[[/images/c-ex4/wrong_digits.png|wd]]