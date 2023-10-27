---
author: Arihant Bedagkar
title: dynamic-programming-by-aditya-verma
created on: 08-09-2023, 05:31 PM
tags:
  - aditya_verma
  - dynamic_programming
---
These notes are from the YouTube playlist of Aditya Verma: [Link](https://www.youtube.com/playlist?list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go)

<iframe width="560" height="315" src="https://www.youtube.com/embed/nqowUJzG-iM?si=VZfFaXqqVIOksk1g" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## Identifying Dynamic Programming Problems
- Dynamic Programming is enhanced recursion.
- Problem asks to find an optimal solution (e.g., min, max, largest, smallest, etc.).
- There will be a choice for some element $e$, whether or not to include it in the solution set.
- When a function $f(n)$, makes recursive calls to $f(n-1)$ and $f(n-2)$, then there is a possibility of overlapping subproblem. DP may be used in this case.
- When a function $f(n)$, makes recursive calls to $f(n-1)$ only, then there is no overlapping subproblem. DP will not be used in this case.

## Approach to Solve Dynamic Programming Problems

$Recursion \rightarrow Memoization \rightarrow Tabulation \rightarrow Space\ Optimization$.

**Note:** **Memoization** is also known as **Top-Down** and **Tabulation** as **Bottom-Up**.

For each of the following types of problems, we will look at these 4 steps.

## Types of Problems

- [[0-1 Knapsack]]
- [[Unbounded Knapsack]]
- [[Fibonacci]]
- [[Longest Common Subsequence]]
- [[Longest Increasing Subsequence]]
- [[Kadane's Algorithm]]
- [[Matrix Chain Multiplication]]
- [[Dynamic Programming on Trees]]
- [[Dynamic Programming on Grid]]
- [[Others]]

## Types of Knapsack Problems

1. **Fractional Knapsack**: In fractional knapsack, let's say, if a $10kg$ bag is filled up to $9kg$, and we have an item of weight $2kg$ and cost ₹$20$. Then, we can add $1kg$ of the same item with cost ₹$10$. In short, fractional quantity of items are allowed. ==This is purely a **Greedy** problem.==
1. **[[0-1 Knapsack]]**: In 0-1 knapsack, fractional quantity of items are not allowed. There is a choice, whether to remove a smaller weight item to put in a bigger weight item or to discard the bigger weight item. The quantity of items is limited to $1$.
2. **[[Unbounded Knapsack]]**: In unbounded knapsack, unlike the 0-1 knapsack, there is no restriction on the quantity of item. One item can be inserted multiple times.

## Identifying Knapsack as a Dynamic Programming Problem

For a problem to be solved using DP, there are two conditions:
- **Choice**: Items have a choice, whether to pick it or discard it.
- **Optimal**: Find min, max, smallest, largest, etc..

Here in knapsack,
- **Choice**: Each item has a choice of whether to put in the bag or discard it. If the item is put in the bag, its value is counted towards the profit.
- **Optimal**: Goal is to find the maximum profit.