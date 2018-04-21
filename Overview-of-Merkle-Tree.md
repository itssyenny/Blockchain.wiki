Merkle trees are typically implemented as **binary trees**, as shown in the following image. However, a Merkle tree can be created as an _n_-nary tree, with _n_ children per node. <br />

![Binary Merkle Tree](https://ds055uzetaobb.cloudfront.net/image_optimizer/7bd6fe56d9088a8efe8d22aaf9e47cb10d18ba9d.png)
In this image, we see an input of data broken up into blocks labeled L1 though L4. Each of these blocks are hashed using some hash function. Then each pair of nodes are recursively hashed until we reach the root node, which is a hash of all nodes below it.
