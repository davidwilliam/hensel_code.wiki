The theory of Hensel codes is derived from the theory of p-adic numbers proposed by Kurt Hensel in 1908. Studying Hensel codes in isolation was a proposition that gained traction due to the work of Edayathumangalam Krishnamurthy, T. Mahadeva Rao, K. Subramanian, and E. Alparslan, among others. They concluded that the finite-segment p-adic arithmetic, that is, the part of the theory of p-adic numbers that only deals with finite p-adic expansions, was an efficient solution for error-free computation, which is the term they used to refer to the type of computation that is free from rounding errors (no rounding error is introduced at the time that operations are performed).

Simply put, the theory of Hensel codes is composed of a set of techniques that aims to replace rational arithmetic with equivalent computations over a finite set of positive integers with the goal of eliminating rounding errors at the time of computation. This can be accomplished in multiple ways. 

Efficient solutions for computing the inverse mapping (from integers back to rational numbers) were possible due to fundamental contributions to this field such as those by Robert Todd Gregory in the late 1970s, early 1980s. Gregory studied the boundaries for correctly and uniquely mapping rational numbers to integers and back, followed by efficient algebraic algorithms such as the one proposed by Alfonso Miola in 1984.

## Farey Fractions

In order to correctly map rationals to integers and back, we need to consider a particular subset of the rational numbers referred to as the set of order-N Farey fractions:

![\Large](https://quicklatex.com/cache3/5b/ql_04bb238b71dc411c28bb0cbf08d8235b_l3.png)

where

![\Large](https://quicklatex.com/cache3/38/ql_f108eb4b9fe2456727f3d1d905d57d38_l3.png)

The p-adic number theory allows us to represent a rational &nbsp; ![\Large](https://quicklatex.com/cache3/8f/ql_15df41fa8423bf671d6dc36b0936108f_l3.png) as

![\Large](https://quicklatex.com/cache3/d4/ql_b78cd4890b7fef4f499c1bae39e5fdd4_l3.png)

where &nbsp; ![\Large](https://quicklatex.com/cache3/fc/ql_14aabc6ba055e69bd52e0ea66afb61fc_l3.png)

A r-segment p-adic representation truncates the above sum after &nbsp; ![\Large](https://quicklatex.com/cache3/7f/ql_44c6564fe2c070105eea57b97cc2aa7f_l3.png).

It is well known that each element in &nbsp; ![\Large](https://quicklatex.com/cache3/21/ql_3200e5282c7d3b9e45c980bdc3b5f721_l3.png) has a unique representation in &nbsp; ![\Large](https://quicklatex.com/cache3/90/ql_037f2a4263fb7689987cb71c476a3d90_l3.png) defined by the mapping 

![\Large](https://quicklatex.com/cache3/94/ql_c7422c645efdedb08bf1b35d54cf8694_l3.png)

We refer to the result of the above mapping as the truncated finite p-adic expansion of &nbsp; ![\Large](https://quicklatex.com/cache3/8f/ql_15df41fa8423bf671d6dc36b0936108f_l3.png) or simply truncated p-adic Hensel code.

![\Large](https://quicklatex.com/cache3/06/ql_d7917f3a3857e97e1a1494f13e8dbd06_l3.png)

where MEEA stands for modified extended Euclidean algorithm.
