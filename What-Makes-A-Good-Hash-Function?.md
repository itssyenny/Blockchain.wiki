> Copyright©mcmonster <br />

What makes a good hash function? The desired properties of a hash function are:
* Runs in O(1) time
* Uniformly distributed among the universe of keys
* Deterministic
* Keys derived independently of any patterns in the input data

***

Types of hash functions:
* Division Method
* Multiplication Method
* Universal Hashing

Division method
* h(k) = k mod m where k = key, m = some prime number
* Divide by a prime number far away from any power of two in order to ensure all bits in the input data contribute to the calculation of the key

Multiplication method
* h(k) = floor(m * (kA mod 1)) where k = key, m = size of the container, A = R in (0.0, 1.0)
* Pick m = 2^p so that the key is the p most significant bits of the resulting fraction calculated by (kA mod 1). This operation can be performed extremely quickly using p shift operations.

Universal Hashing
* In the event that an adversary can pick the keys, they can pick the keys in such a way as to map all values into the same location achieving n time search performance
* Universal hashing involves selecting a hash function at random from a family of hash function
* I need to investigate this further, I don't really understand how the randomly chosen hash function is tracked

***

Hash functions are used to map a larger domain to a smaller domain. As the number of items mapped by a hash function increase, eventually two values with map to the same location. This is known as a collision. How can collisions be handled?
* Chaining
* Probing

Chaining
* Collisions are resolved by allocating a linked list into each hash bucket
* Colliding values are simply appended to the linked list in the hash bucket

Probing
* When a collision is detected, perform the hash function again in such a way that the function hashes to a new location
* A probing hash function should eventually hash to every hash bucket given enough evaluations

Linear Probing
* h(k,i) = (h'(k) + i) mod m
* Each iteration increases the pre-mod value of the key by one
* Causes primary clustering in which values with the same initial probe result in long runs of collisions, damaging performance

Quadratic Probing
* h(k,i) = (h'(k) + c1 * i + c2 * i^2) mod m
* Causes secondary clustering in which values with the same initial probe result is a distributed number of smaller clusters. The performance cost of secondary clustering is milder than primary clustering because the clustering is split into a number of smaller clusters rather than one large stretch of adjacent locations

Double Hash Probing
* h(k,i) = (h'(k) + i * h''(k)) mod m
* Achieves a pseudo-random distribution of probe location is the two hash functions are properly selected. For example, h'(k) and h''(k) are division hash functions such that the modulo values are relatively prime.
