This exercise builds off the previous exercise where we built a Linear Sparse Autoencoder. We are given the full images that those patches were taken from and the weights learned by the encoder part. We then took each of the 400 8x8x3 features learned by the autoencoder and convolved them over the 64x64x3 input images, resulting in 400 57x57 feature vectors. Mean pooling was then done using a window size of 19 to downsample to 400 3x3 features. After convolution and pooling, I was able to achieve a little less than 80% accuracy.

Convolution was very slow on large datasets and required a large amount of memory. To counteract this, I parallelized the operation on batches to increase speed and memory profile. To parallelize the operation, I used the multiprocessing package in python. Here are the two imports required:

    import multiprocessing as multproc
    from contextlib import contextmanager

I then required a procedure to manage the context for all the processes I was creating:

    @contextmanager
    def poolcontext(*args, **kwargs):
        pool = multproc.Pool(*args, **kwargs)
        yield pool
        pool.terminate()

Then I simply split my dataset into batches and mapped those batches onto a separate process to convolve them:

    ...
    with poolcontext(processes=num_proc) as p:
        batches = [X[i*batch_size : (i+1)*batch_size] for i in range(batch_group, batch_group+num_batch)]
        batches = [(batch, W, b, Z, mu) for batch in batches]
        batches = p.map(conv_pool_unpack, batches)

where `conv_pool_unpack` is defined as:

    def conv_pool_unpack(args):
        pid, X = convolve(*args)
        return (pid, pool(X))

The multiprocessing map only access tuples as arguments, so I created a wrapper function that unpacks the tuple passed and passes it to my convolution function. W and b are needed by `convolve` to perform the actual convolution and Z and mu are needed for preprocessing.

I also return the PID from `convolve`. This is because the operating system's scheduler may not run every process spawned at the same time. Therefore, our data would be out of order and match up to the wrong labels. If we return the PID from `convolve`, we can use that information one all processes are done to order the data since lower number PID
s were spawned earlier.