---
author: Arihant Bedagkar
title: selection-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - selection_sort
  - unstable_sort
---
## Problem Statement

Given an $arr$ of integers. Sort them in ascending order.

**Input:**
$arr=[64,25,12,22,11]$

**Output:** $[11,12,22,25,64]$

## Introduction

**Selection Sort** is a simple comparison-based sorting algorithm that repeatedly selects the minimum element from an unsorted portion of the list and places it at the beginning of the sorted portion.

The default implementation of selection sort is *unstable*, i.e., two objects with equal or same keys <u>do not</u> appear in the same order in sorted output as they appear in the input array to be sorted.

Any comparison based sorting algorithm which is not stable by nature can be modified to be stable by changing the key comparison operation so that the comparison of two keys considers position as a factor for objects with equal key or by tweaking it in a way such that its meaning doesn’t change and it becomes stable as well.

Selection sort can be made *stable* if instead of swapping, the minimum element is placed in its position without swapping i.e. by placing the number in its position by pushing every element one step forward (shift all elements to left by $1$). 
In simple terms use a technique like [[Insertion Sort]] which means inserting element in its correct place.
## Code

```python
def selection_sort(arr: List[int]) -> List[int]:
	n = len(arr)

	for i in range(n):
	    minimum_index = i

	    for j in range(i + 1, n):
	        if arr[minimum_index] > arr[j]:
	            minimum_index = j

	    arr[i], arr[minimum_index] = arr[minimum_index], arr[i]

	return arr
```

**Stable Selection Sort**:

```python
def selection_sort(arr: List[int]) -> List[int]:
	n = len(arr)

	for i in range(n):
        minimum_index = i

        for j in range(i + 1, n):
            if arr[minimum_index] > arr[j]:
                minimum_index = j

        key = arr[minimum_index]

        while minimum_index > i:
	        arr[minimum_index] = arr[minimum_index - 1]
            minimum_index -= 1

        arr[i] = key

	return arr
```

## Complexity Analysis

- Time: $O(n^2)$
- Space: $O(1)$

## Applications

Being not the most efficient sorting algorithm, it can be useful in certain situations. Here are some applications:
- **Small Datasets:** I can be suitable for sorting small lists or arrays where the overhead of more complex algorithms like quick sort or merge sort might not be justified.
- **Partially Sorted Dataset:** When dealing with data that is already partially sorted, selection sort can perform relatively well because it always makes the same number of comparisons regardless of the input order.
- **Embedded Systems:** In resource-constrained environment such as microcontrollers or embedded systems with limited memory and processing power, selection sort's simplicity may make it a practical choice for sorting small datasets.

However, for most practical applications with large datasets, more efficient sorting algorithms like quick sort, merge sort or heap sort are preferred, as they have better average and worst-case time complexities.