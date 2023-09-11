---
author: Arihant Bedagkar
title: DP by Aditya Verma
created on: 08-09-2023, 05:31 PM
---

These notes are from the YouTube playlist of Aditya Verma: [Link](https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go&pp=iAQB)

<iframe width="560" height="315" src="https://www.youtube.com/embed/nqowUJzG-iM?si=VZfFaXqqVIOksk1g" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## How to identify DP questions?
- DP is enhanced recursion.
- Question asks to find an optimal solution (e.g., min, max, largest, smallest, etc.).
- There will be a choice for some element $e$, whether or not to include it in the solution set.
- When a function $f(n)$, makes recursive calls to $f(n-1)$ and $f(n-2)$, then there is a possibility of overlapping subproblem. DP may be used in this case.
- When a function $f(n)$, makes recursive calls to $f(n-1)$ only, then there is no overlapping subproblem. DP will not be used in this case.

## Approach to solve DP questions

Recursion $\rightarrow$ Top-down (Memoization) $\rightarrow$ Bottom-up (Tabulation) $\rightarrow$ Space Optimization

## Types of Problems

- [[0-1 Knapsack]]
- [[Unbounded Knapsack]]
- [[Fibonacci]]
- [[LCS]]
- [[LIS]]
- [[Kadane's Algorithm]]
- [[Matrix Chain Multiplication]]
- [[DP on Trees]]
- [[DP on Grid]]
- [[Others]]