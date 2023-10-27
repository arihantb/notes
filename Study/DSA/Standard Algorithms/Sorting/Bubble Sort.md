---
author: Arihant Bedagkar
title: bubble-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - bubble_sort
  - stable_sort
---
## Problem Statement

Given an $arr$ of integers. Sort them in ascending order.

**Input:**
$arr=[64,25,12,22,11]$

**Output:** $[11,12,22,25,64]$

## Introduction

**Bubble Sort** is the simplest sorting algorithm that works by repeatedly swapping the adjacent elements if they are in the wrong order.

## Code

```python
def bubble_sort(arr: List[int]) -> List[int]:
	n = len(arr)

	for i in range(n):
        swapped = False

        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        if not swapped:
            break

	return arr
```

## Complexity Analysis

- Time: $O(n^2)$
- Space: $O(1)$

## Applications

In practice, for any substantial sorting task, more efficient sorting algorithms as quick sort, merge sort or heap sort are preferred because they offer significantly between performance in terms of time complexity especially for larger datasets. Bubble sort's primary value lies in its educational aspects rather than practical use.