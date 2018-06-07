In this exercise, we are given 100,000 8x8x3 (RGB) patches from 64x64x3 natural images. Here are two examples of those images:

[[/images/dl-lsae/ex1.png|ex1]]
[[/images/dl-lsae/ex2.png|ex2]]

We are tasked with implementing a linear sparse autoencoder to encode these patches. The only difference between a linear SAE and a normal SAE is that the activation function for the output layer is the identity function rather than the sigmoid function.

After performing mean normalization and ZCA whitening on the patches, the linear SAE was trained to learn 400 features. Here are the input 8x8x3 patches that maximally activate each of those 400 features:

[[/images/dl-lsae/weights.png|weights]]