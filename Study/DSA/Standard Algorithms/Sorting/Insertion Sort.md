---
author: Arihant Bedagkar
title: insertion-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - insertion_sort
  - stable_sort
---
## Problem Statement

Given an $arr$ of integers. Sort them in ascending order.

**Input:**
$arr=[64,25,12,22,11]$

**Output:** $[11,12,22,25,64]$

## Introduction

**Insertion Sort** is a simple sorting algorithm that works similar to the way you sort playing cards in your hands. The array is virtually split into a sorted and an unsorted part. Values from the unsorted part are picked and placed at the correct position in the sorted part.

## Code

```python
def insertion_sort(arr: List[int]) -> List[int]:
	n = len(arr)

	for i in range(1, n):
        key = arr[i]
        j = i - 1

        while j >= 0 and key < arr[j]:
			arr[j + 1] = arr[j]
			j -= 1

        arr[j + 1] = key

	return arr
```

## Complexity Analysis

- Time: $O(n^2)$
- Space: $O(1)$

## Applications

Here are some applications where insertion sort can be useful:
- **Small Datasets:** Insertion sort is particularly efficient for sorting small datasets because of its simplicity and low overhead.
- **Streaming Data:** In situations where data is continuously arriving and needs to be sorted on the fly, insertion sort can be good choice as it can efficiently insert new elements into a partially sorted list.
- **Adaptive Sorting:** Insertion sort is adaptive, meaning it performs well on partially sorted data. If a list is mostly sorted or has a small number of unsorted elements, insertion sort can be faster than other sorting algorithms.
- **Stable Sorting:** Insertion sort is a stable sorting algorithm, meaning it preserves the relative order of equal elements. This property can be important in certain applications like sorting a list of people's names where you want to maintain the original order for individuals with the same name.

However, for larger datasets or situations where speed is critical, more advanced sorting algorithms like quick sort, merge sort or heap sort are generally preferred dur to their better average and worst-case time complexities.