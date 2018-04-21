Merkle trees are typically implemented as **binary trees**, as shown in the following image. However, a Merkle tree can be created as an _n_-nary tree, with _n_ children per node. <br />

![Binary Merkle Tree](https://ds055uzetaobb.cloudfront.net/image_optimizer/7bd6fe56d9088a8efe8d22aaf9e47cb10d18ba9d.png)
In this image, we see an input of data broken up into blocks labeled L1 though L4. Each of these blocks are hashed using some hash function. Then each pair of nodes are recursively hashed until we reach the root node, which is a hash of all nodes below it. <br />


## Benefits and Protocol
***
n various distributed and peer-to-peer systems, data verification is very important. This is because the same data exists in multiple locations. So, if a piece of data is changed in one location, it's important that data is changed everywhere. **Data verification is used to make sure data is the same everywhere.**

However, it is time-consuming and computationally expensive to check the entirety of each file whenever a system wants to verify data. So, this is why Merkle trees are used. Basically, we want to limit the amount of data being sent over a network (like the Internet) as much as possible. So, instead of sending an entire file over the network, **we just send a hash of the file to see if it matches**. The protocol goes like this:
1. Computer A sends a hash of the file to computer B.
2. Computer B checks that hash against the root of the Merkle tree.
3. If there is no difference, we're done! Otherwise, go to step 4.
4. **If there is a difference in a single hash**, computer B will request the roots of the two subtrees of that hash.
5. Computer A creates the necessary hashes and sends them back to computer B.
6. Repeat steps 4 and 5 until you've found the data blocks(s) that are inconsistent. It's possible to find more 1. than one data block that is wrong because there might be more than one error in the data. <br />

### Use Cases
Bitcoin is a popular online, anonymous currency. All transactions in bitcoin are stored in blocks on what is called the blockchain. This blockchain exists on every bitcoin user's computer. Leaves of the Merkle tree used in bitcoin are typically hashes of single blocks. Every time someone wants to alter the blockchain (for example by adding transactions), this change needs to be reflected everywhere. <br />

# Complexity
***
The important aspect in Merkel trees is in the **synchronization of data**, which will be a log2(n) operation as it is based on _traversal & search_. Worst case is when there are no nodes in common. <br />

|    | Average | Worst |
|----| ------- | ----- |
| Synchronization | O(log2(n)) | O(n) |
