# Expressions

The expression system of the math library offers a way to do group and boolean algebra with the goal of allowing for optimizations such as the use of multi-exponentiation algorithms or rewriting algebraic terms to be more efficiently computable.

Expressions differ from the usual use of functions such as `pow()` or `op()` in that the result is not calculated immediately. Instead, an expression tree is built up which, when evaluated, will compute the result of the expression. This has several advantages:

* The whole expression is evaluated as a single entity. This allows for automatic detection of multi-exponentiations which enables the use of efficient multi-exponentiation algorithms. These can greatly improve performance compared to performing every exponentiation on its own.
* The expression can be precomputed. Since it may contain variables whose value may not be known at that point in time, this precomputation can optimize the expression to allow for more efficient evaluation later, e.g. by caching powers for exponentiation algorithms.

In this document we show how expressions work and what kind of optimizations are supported.

## Group Expressions
To showcase group expressions, we want to use them to implement a concrete cryptographic scheme. We have chosen
Pointcheval and Sanders multi-message signature scheme from [1](Section 4.2) for this. It is available in the **upb.crypto.craco** library already.

We start with the verification algorithm:
```java
    // Given signature sigma = (sigma1, sigma2), message m = (m_0, ..., m_{r-1}), and public key pk, public parameters pp
    // and message length r
    if (sigma1.isNeutralElement())
        return false;

    // construct left side of equality check: e(sigma_1, \tilde{X} \cdot \prod{\tilde{Y}_j^{m_j}}
    GroupElementExpression leftSideG2 = pp.getBilinearMap().getG2().expr(); // neutral element of G2
    leftSideG2 = leftSideG2.op(pk.getTildeX());
    for (int j = 0; j < r; ++I) {
        // equivalent to leftSideG2 = leftSideG2.op(pk.getTildeYi()[j].pow(m_j));
        leftSideG2 = leftSideG2.opPow(pk.getTildeYi()[j], m[j]);
    }
    GroupElementExpression leftSide = pp.getBilinearMap().expr(sigma1, leftSideG2);

    // construct right side of equality check: e(sigma2, \tilde{g})
    GroupElementExpression rightSide = pp.getBilinearMap().expr(sigma2, pk.getTildeg());
    
    return leftSide.evaluate().equals(rightSide.evaluate());
```
As you can see, only when we return the result of the two pairings are actually evaluated through the `evaluate()` call. Before that, the expression tree is built. It is barely more complex than directly computing each intermediary result. You simply need to call `expr()` on a group element to get it as a group expression and can then use all the usual methods such as `pow()` or `op()` on it. There are even methods for usual combinations of operations such as `opPow()`. Calling `expr()` on a group itself will create an expression denoting the neutral element of that group.

Now, why are expressions useful here? As you can see in the code above, the for loop implements a multi-exponentiation. Without expressions, each exponentiation would be done as a single exponentiation. The expression evaluator, however, is able to automatically identify the multi-exponentiation and use an efficient multi-exponentiation algorithm to compute it. The evaluator chooses the specific algorithm to use depending on the number of different bases in the multi-exponentiation and cost of inversion in the group. 

We do not have to stop here, however. All implemented multi-exponentiation algorithms can make use of precomputed odd powers or power products (depending on the algorithm) of the bases within. We already know these bases during key generation, so it makes sense to do this precomputation there as verification will likely be executed more often than key generation.

The resulting key generation function may look as follows:
```java
    // given public parameter pp and message length r
    Group group2 = pp.getBilinearMap().getG2();
    Zp zp = new Zp(pp.getBilinearMap().getG1().size());
    GroupElement group2ElementTildeG = group2.getUniformlyRandomNonNeutral(); // \tilde{g} in paper
    ZpElement exponentX = zp.getUniformlyRandomNonNeutral(); // x in paper
    ZpElement[] exponentsYi = IntStream.range(0, r).mapToObj(a -> zp.getUniformlyRandomElement())
                .toArray(ZpElement[]::new); // r random elements from \mathbb{Z}_p, y_i in paper
    GroupElement group2ElementX = group2ElementTildeG.pow(exponentX); // \tilde{X} in paper
    // \tilde{Y_i} in paper
    GroupElement[] group2ElementsYi = 
                Arrays.stream(exponentsYi).map(group2ElementTildeG::pow).toArray(GroupElement[]::new);
  
    // Construct secret key
    PSSigningKey sk = new PSSigningKey(exponentX, exponentsYi);

    // Precompute odd powers/power products for multi-exponentiation
    leftSideG2 = leftSideG2.op(pk.getTildeX());
    for (int j = 0; j < r; ++I) {
        leftSideG2 = leftSideG2.opPow(pk.getTildeYi()[j], new ExponentVariableExpr("m_j");
    }
    leftSideG2.precompute();
    
    // Construct public key
    PSVerificationKey pk = new PSVerificationKey(group2ElementTildeG, group2ElementX, group2ElementsYi);
    
    return new SignatureKeyPair<>(pk, sk);
```
The `precompute` call on `leftSideG2` will recognize the multiexponentiation and precompute odd powers/power products which are used by the `evaluate` call during verification. However, this is not the only thing it does. It also returns a new expression (which we ignore in the code above) which is additionally optimized by:

* Rewriting the expression tree to be more efficiently computable, e.g. move pairing exponents into the pairing since exponentiation in the source groups is usually more efficient. If you want to use this, you will of course need to supply the precomputed expression to the methods that need it, in this case the verification method.
* Evaluating as much of the expression as possible already. This could even mean completely evaluating the expression if the expression contains no variables.

### Variable Substitution using Value Bundles

Lets assume we have placed the precomputed expression in the public key and want to use it in the verification method. It contains variables in the exponents, so we will need to substitute those by the actual values before
evaluation. There exists a class that makes this very simple, the `ValueBundle` class. It allows associating variable names with values. Giving such a value bundle and an expression containing variables, we can easily obtain a new expression where the variables have been replaced by their values from the value bundle. Let's see how this is done in the verification method we showed previously:

```java
    // Given signature sigma = (sigma1, sigma2), message m = (m_0, ..., m_{r-1}), and public key pk, public parameters pp
    // and message length r. The public key contains our precomputed expression `leftSideG2Expr`
    if (sigma1.isNeutralElement())
        return false;

    // construct left side of equality check: e(sigma_1, \tilde{X} \cdot \prod{\tilde{Y}_j^{m_j}}
    ValueBundle valueBundle = new ValueBundle();
    for (int j = 0; j < r; ++j) {
        valueBundle.put("m_" + j, m[j]); // store messages in value bundle
    }
    GroupElementExpression leftSideG2 = pk.getLeftSideG2Expr().substitute(valueBundle); // substitute variables with values
    GroupElementExpression leftSide = pp.getBilinearMap().expr(sigma1, leftSideG2);

    // construct right side of equality check: e(sigma2, \tilde{g})
    GroupElementExpression rightSide = pp.getBilinearMap().expr(sigma2, pk.getTildeg());
    
    return leftSide.evaluate().equals(rightSide.evaluate());
```

[1]: David Pointcheval and Olivier Sanders. Short Randomizable Signatures. In Kazue Sako, editor, *Topics in Cryptology - CT-RSA 2016*, pages 111-126. Springer International Publishing, 2016.
## Boolean Expressions


