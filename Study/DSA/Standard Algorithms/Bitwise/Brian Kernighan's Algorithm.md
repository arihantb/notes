---
author: Arihant Bedagkar
title: brian-kernighans-algorithm
created on: 29-11-2023, 10:25 AM
tags:
  - bit_manipulation
  - bit_count
---
## Problem Statement

Given an integer, count the number of set bits in its binary representation.

**Input:**
$n=23$

**Output:** $4$

**Explanation:** The binary representation of $23$ is $10111$, and it contains $4$ set bits.

## Introduction

**Brian Kernighan's Algorithm** is a technique to efficiently count the number of set bits in a binary representation of an integer. The algorithm works by repeatedly turning off the rightmost set bit in the binary representation of the number.

## Code

**Implementation 1:**

```python
def bit_count(n: int) -> int:
	count = 0

	while n:
		count += n & 1
		n >>= 1

	return count
```

**Implementation 2 (Better):**

```python
def brian_kernighan(n: int) -> int:
	count = 0

    while n:
		n &= n - 1
		count += 1

	return count
```

Worst case time and space complexities of both the implementations are same. Though, the average performance of the implementation $2$ is better than $1$.

- **Fewer Iterations:** Implementation $2$ typically requires fewer iterations than Implementation $1$. This is because it directly turns off the rightmost set bit, so the loop runs only as many times as there are set bits.
- **Optimized for Sparse Populations:** Implementation $2$ is more optimized for numbers with a small number of set bits (sparse populations).
- **Constant Time per Set Bit:** The time complexity of Implementation $2$ is proportional to the number of set bits, making it more efficient on average.

## Complexity Analysis

- Time: $O(\log(n))$
- Space: $O(1)$

## Application

- **Network Programming:** It is used in IP address manipulation where counting the number of set bits might be required.
- **Image Processing:** In certain image processing tasks, the count of set bits is relevant, and this algorithm provides an efficient way to calculate it.
- **Data Compression:** In compression algorithms, counting the number of set bits can be useful for optimizing the compression ratio.