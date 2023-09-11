---
author: Arihant Bedagkar
title: Number Theory
created on: 05-09-2023, 07:47 PM
tags:
  - math
  - modular_arithmetic
---
# Modular Arithmetic

Following are the formulae for modular arithmetic:
1. $(a+b)\%m=((a\%m)+(b\%m))\%m$
2. $(a*b)\%m=((a\%m)*(b\%m))\%m$
3. $(a-b)\%m=((a\%m)-(b\%m)+m)\%m$
4. $(a/b)\%m=((a\%m)*(b^{-1}\%m))\%m$

**Note:**
- In 3, we add $m$ to make the $(a\%m)-(b\%m)$ term positive. Here, $m$ doesn't make any difference because after expansion, $m\%m$ is 0.
- In 4, $b^{-1}$ is the multiplicative inverse of $b$.

### Why do we do modulo with $10^{9}+7$?
- It is very close to integer's maximum range.
- It is hard to find modulo multiplicative inverse of non-prime numbers, because this is a prime number, its modulo multiplicative inverse is easy to calculate.

### What is Modulo Multiplicative Inverse (MMI)?
The modulo multiplicative inverse of a number $y$ is $z$ if $(z*y)\%m=1$.