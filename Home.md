Welcome to the Rye wiki!

Rye is a light weight data manipulation language. It's designed to crunch numbers quickly and perform many common query operations (joining two tables, aggregating a table, updating/deleting records, sorting data). Future versions of Rye will include support for more complex data mining models, such as multiple regression, generalized linear models, non-linear regression, clustering, and neural networks.

If you're interested in contributing, below is my current wish list:
* Implementing a hash-table based joining algorithm
* Adapting Rye's current nested loop and sort merge join algorithms to allow for more than two join operations in a single query.
* Tune up the sorting algorithm for tables, specifically the n x (n - 1) extent merging step
* Implement a parallel sorting algorithm for tables


