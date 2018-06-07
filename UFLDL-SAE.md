In this exercise, we were tasked with training a sparse autoencoder on 10000 8x8 patches of 512x512 natural images. Here are two examples of those images:

[[/images/dl-sae/ex1.png|ex1]]
[[/images/dl-sae/ex2.png|ex2]]

Here some examples of the patches extracted from those images:

[[/images/dl-sae/examples.png|examples]]

The autoencoder was trained with a hidden layer of 25 neurons. After approximately 750 iterations of CG, the optimal weights were found. Here are those weights visualized:

[[/images/dl-sae/weights.png|weights]]

The decoded patches were not visualized since the images are so small that slight variations lead to images that look very dissimilar even though that are similar.