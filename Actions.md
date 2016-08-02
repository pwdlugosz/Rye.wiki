#Actions
Expressions return something, actions do something. Below are Rye's built in actions. The user had the ability to build custom native actions which can be run within Rye (called structure methods).

###Assignment
* Scalar to Scalar: X = Y will assign the value of Y to X.
* Matrix to Matrix: A[] = B[] will assign the value of B to A.
* Scalar to Matrix: A[] = X will assign all values of A to X.
* Matrix to Scalar: X = A[c,d] will assign X to the c x d element of A.

Increment and decrement work similar to assignment:
* A += B sets A to A + B.
* A -= B sets A to A - B.
* A++ add 1 to A (nulls out strings, blobs and Booleans)
* A-- subtracts 1 from A

The same operations above apply to matrices.

###For Loop
Coming soon...