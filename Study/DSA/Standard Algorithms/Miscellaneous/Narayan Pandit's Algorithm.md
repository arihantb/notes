---
author: Arihant Bedagkar
title: narayan-pandits-algorithm
created on: 01-10-2023, 03:09 PM
tags:
  - permutation
---
## Problem Statement

Given an array of integers $nums$, find the next permutation of $arr$.

**Input:**
$arr=[1,2,3]$

**Output:** $[1,3,2]$

**Explanation:** Next greater permutation of $123$ in lexicographical order is $132$.

## Introduction

The following algorithm generates the next permutation lexicographically after a given permutation. It changes the given permutation in-place.
1. Find the largest index $i$ such that $a[i]<a[i+1]$. If no such index exists, the permutation is the last permutation.
2. Find the largest index $j$ greater than $i$ such that $a[i]<a[j]$.
3. Swap the value of $a[i]$ with that of $a[j]$.
4. Reverse the sequence from $a[i+1]$ up to and including the final element $a[n]$.

**Note:** The next permutation of the last permutation in the sequence is the first permutation in the sequence.

## Code

```python
def next_permutation(arr: List[int]) -> List[int]:
	n = len(arr) - 1

    # Step 1
    for i in range(n - 1, -1, -1):
        if arr[i] < arr[i + 1]:
            break
    else:
        # This must be the last permutation
        return arr[::-1]

    # Step 2
    for j in range(n, i, -1):
        if arr[i] < arr[j]:
            break

    # Step 3
    arr[i], arr[j] = arr[j], arr[i]

    # Step 4
    arr[i + 1:] = arr[i + 1:][::-1]
    return arr
```

## Complexity Analysis

- Time: $O(n)$
- Space: $O(1)$