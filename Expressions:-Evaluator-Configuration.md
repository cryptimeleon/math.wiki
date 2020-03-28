# Configuring the Expression Evaluator
The `OptGroupElementExpressionEvaluator` class is responsible for evaluating expressions when the `evaluate()` function is used (except for expressions over the group `LazyGroup`) and for precomputing when `precompute()` is used.

There are many ascepts of evaluation and precomputation that can be configured to your exact needs. The configuration of the evaluator is stored as an instance of the `OptGroupElementExpressionEvaluatorConfig` class inside the evaluator and can be retrieved using the `getConfig()` method. The config's setter and setter methods can then be used to change the config and with that the behaviour of the evaluator. The setters are generally named `setX`, where `X` is the name of the attribute to set, and the getters are either named `isX` or `getX`, depending on whether the attribute is a Boolean or not.

## Configuring the Multi-exponentiation Algorithms

The `OptGroupElementExpressionEvaluator` offers three different multi-exponentiation algorithms which are used automatically depending on the multi-exponentiation. These are an interleaved sliding algorithm, an interleaved WNAF algorithm, and a simultaneous algorithm. By setting the `forcedMultiExpAlgorithm` attribute you can force the evaluator to use a specific algorithm if you don't like the choice it makes for you.

By default, caching of odd powers (for the interleaved algorithms) and power products (for the simultaneous algorithm) is turned on. However, this can potentially reduce performance if you do not use the cached powers. This can happen if a base is only used in a single exponentiation. In that case you can either disable caching for each algorithm type individually by setting the `enableCachingInterleavedSliding`, `enableCachingInterleavedWnaf` and/or `enableCachingSimultaneous` attributes, or disable caching for all algorithms using the `enableCachingAllAlgs` attribute.
Even if you are not familiar with multi-exponentiation algorithms or even regular window-based single exponentiation algorithms, benchmarking your scheme with caching enabled and disabled can make a noticable difference in runtime.

```java
// let `expr` be some expression we want to evaluator without caching
OptGroupElementExpressionEvaluator evaluator = new OptGroupElementExpressionEvaluator();
evaluator.getConfig().setEnableCachingAllAlgs(false); // disable caching for this evaluator
expr.evaluate(evaluator); // evaluate with our configured evaluator
```

Furthermore, you can set the window size used for each algorithm depending on whether caching is turned on or not. For example, setting the window size of the interleaved sliding algorithm with caching enabled using the `windowSizeInterleavedSlidingCaching` attribute. Only use this if you are sure your computer can handle it, however, as increasing window size too much increases memory usage exponentially.

Once a multi-exponentiation contains too many bases, the simultaneous algorithm is not used anymore, instead an interleaved variant is used. This cutoff is set by the `simultaneousNumBasesCutoff` attribute. By default, it is set to `0` bases (0 means it is disabled currently, as interleaved sliding is actually faster). Above this threshold, the interleaved variants are used.
To decide whether to use the interleaved sliding or WNAF variant, the evaluator uses the `useWnafConstInversion` attribute. This is set to `0` by default, which means that if 100 inversions in the group cost as much as 0 group operations, the WNAF variant can be used (0 means it is disabled currently, as interleaved sliding is actually faster). A value of `50` would mean that inversions cost half as much as group operations.

## Configuring the Group Precomputation Phase

The `OptGroupElementExpressionEvaluator` does several things in its `precompute()` method for group expressions. First, it rewrites the expression to be more efficiently evaluatable. This phase can be disabled using the `enablePrecomputeRewriting` attribute. Then it evaluates as much of the expression as possible already, controlled by the `enablePrecomputeEvaluation` attribute. Lastly, it performs caching for the later application of a multi-exponentiation algorithm which can be disabled using the `enablePrecomputeCaching` attribute.

## Configuring the Boolean Precomputation Phase

In addition to precomputing group expressions, the evaluator also can precompute Boolean expressions. The exact optimizations that can be done are described [here](https://github.com/upbcuk/upb.crypto.math/wiki/Expressions#boolean-expressions). The rewriting can be disabled using `enablePrecomputeRewriting`, the Probabilistic AND Merging is controlled separately through the `enableProbabilisticAndMerging` attribute, it is disabled by default.

## A Note Regarding Efficient Caching
The standard way cached group elements are stored is via a hash map that maps the base to a list of cached powers for that base. This has the advantage that different `GroupElement` objects which represent the same underlying group element can always be mapped to their cached powers without having to always use the same `GroupElement` object. The disadvantage is that the computation of the hash code is computationally expensive and can, assuming you are using the efficient Mcl groups provided via *upb.crypto.mclwrap* take around 10% of the overall multi-exponentiation runtime. 

To fix this, the library also stores cached powers in the `GroupElement` objects themselves (as long as the implementing class extends `AbstractGroupElement`). This way, accessing the hash map can be avoided and with that the hash code computation. However, for this to work you need to reuse the same `GroupElement` object in your expressions.