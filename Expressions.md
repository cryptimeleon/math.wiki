# Expressions

The expression system of the math library offers a way to do group and boolean algebra with the goal of allowing for optimizations such as the use of multi-exponentiation algorithms or rewriting algebraic terms to be more efficiently computable.

Expressions differ from the usual use of functions such as `pow()` or `op()` in that the result is not calculated immediately. Instead, an expression tree is built up which, when evaluated, will compute the result of the expression. This has several advantages:

* The whole expression is evaluated as a single entity. This allows for automatic detection of multi-exponentiations which enables the use of efficient multi-exponentiation algorithms. These can greatly improve performance compared to performing every exponentiation on its own.
* The expression can be precomputed. Since it may contain variables whose value may not be known at that point in time, this precomputation can optimize the expression to allow for more efficient evaluation later, e.g. by caching powers for exponentiation algorithms.

In this document we show how expressions work and what kind of optimizations are supported.

## Group Expressions
To showcase group expressions, we want to use them to implement a concrete cryptographic scheme. We have chosen
Pointcheval and Sanders single-message signature scheme from [1] for this as it uses all possible group expression types and it is available in the CRACO library already.

Their signature scheme signs a message $`m \in \mathbb{Z}_p`$ using the following algorithms:



[1]: David Pointcheval and Olivier Sanders. Short Randomizable Signatures. In Kazue Sako, editor, *Topics in Cryptology - CT-RSA 2016*, pages 111-126. Springer International Publishing, 2016.
## Exponent Expressions

## Boolean Expressions


