---
author: Arihant Bedagkar
title: kadanes-algorithm
created on: 19-09-2023, 12:23 AM
tags:
  - array
  - dynamic_programming
  - kadanes_algorithm
---
## Problem Statement

Given an array of integers, $nums$. Find the contiguous subarray with the largest sum.

**Input:**
$nums=[-2,1,-3,4,-1,2,1,-5,4]$

**Output:** $6$

**Explanation:** The subarray $[4,-1,2,1]$ has the largest sum $6$.

## Introduction

**Kadane's Algorithm** is a dynamic programming technique used to efficiently find the maximum subarray sum in an array. It works by maintaining the maximum subarray sum ending at each position and updating it based on the current element and the previous maximum.

## Code

```python
def kadanes(nums: List[int]) -> int:
    running_sum = max_sum = -inf

    for num in nums:
        # Update running sum by adding the current element or starting a new subarray
        running_sum = max(num, running_sum + num)
        
        # Update the maximum sum if the running sum is greater
        max_sum = max(max_sum, running_sum)

    return max_sum
```

## Complexity Analysis

- Time: $O(n)$, where $n$ is the length of $nums$
- Space: $O(1)$