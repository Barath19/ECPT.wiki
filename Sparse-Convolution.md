Computational Pipeline
* Sparse output (im2col)
* Submanifold output (Rulebook)



With regular 3x3 convolutions, the set of active (non-zero) sites grows rapidly:

![Regular convolution](https://github.com/btgraham/SparseConvNet/raw/master/img/i.gif)

With Submanifold Sparse Convolutions, the set of active sites is unchanged. Active sites look at their active neighbors (green); non-active sites (red) have no computational overhead:

![Submanifold sparse convolution](https://github.com/btgraham/SparseConvNet/blob/master/img/img.gif)



References:
1. [How does sparse convolution work?](https://towardsdatascience.com/how-does-sparse-convolution-work-3257a0a8fd1)
2. [Facebook Research](https://github.com/facebookresearch/SparseConvNet)
3. [Sparse Convolution Explained](https://rancheng.github.io/Sparse-Convolution-Explained/)