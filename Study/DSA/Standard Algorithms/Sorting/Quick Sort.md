---
author: Arihant Bedagkar
title: quick-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - quick_sort
  - unstable_sort
---
## Problem Statement

Given an $arr$ of integers. Sort them in ascending order.

**Input:**
$arr=[64,25,12,22,11]$

**Output:** $[11,12,22,25,64]$

## Introduction

**Quick Sort** is a sorting algorithm based on the divide and conquer algorithm that picks an element as a pivot and partitions the given array around the picked pivot by placing the pivot in its correct position in the sorted array.

The worst-case Scenario for quick sort occurs when the pivot at each step consistently results in highly unbalanced partitions. When the array is already sorted and the pivot is always chosen as the smallest or largest element. To mitigate this worst-case scenario, various techniques are used such as choosing a good pivot (e.g. median of three) and using randomized algorithm (randomized quicksort) to shuffle the element before sorting.

Pivot can be chosen randomly using three techniques:
- Lomuto Partitioning
- Hoare Partitioning
- Random Function Pivoting

## Code

```python
def quick_sort(arr: List[int]) -> List[int]:
	def partition(arr: List[int], low: int, high: int) -> int:
		pivot = arr[high]
	    i = low - 1

		for j in range(low, high):
	        if arr[j] <= pivot:
	            i += 1
	            arr[i], arr[j] = arr[j], arr[i]

	    arr[i + 1], arr[high] = arr[high], arr[i + 1]
		return i + 1

	def quick_sort_util(arr: List[int], low: int, high: int) -> List[int]:
	    if low < high:
	        middle = partition(arr, low, high)
	        quick_sort_util(arr, low, middle - 1)
	        quick_sort_util(arr, middle + 1, high)

		return arr

	n = len(arr)
	return quick_sort_util(arr, 0, n - 1)
```

## Complexity Analysis

- Time: $O(n^2)$
- Space: $O(1)$

## Applications

Quick sort is a highly efficient and widely used sorting algorithm that finds applications in various fields. Here are some of its key applications:
- **Database Management Systems:** Quick sort is employed in database management systems to sort large volumes of data quickly for query optimization and reporting.
- **Language Compilers:** Quick sort can be used for optimizing compiler implementations, where sorting is a common operation during the compilation process.
- **Operating Systems:** File systems and memory management in operating systems can benefit from quick sort for efficiently organizing and managing data structures.
- **Web Applications:** Quick sort is used in various web applications to sort and search data, such as search engines and e-commerce platforms for sorting product listings.
- **Numerical Analysis:** In scientific and engineering simulations, quick sort is utilized to sort large arrays of data, particularly in numerical computations.
- **Parallel Processing:** Quick sort can be parallelized effectively making it suitable for distributed computing and high-performance computing environments.
- **Image and Signal Processing:** Quick sort can be applied in image processing for tasks like image filtering, edge detection and histogram equalization. It can also be used in signal processing applications for efficient filtering and analysis of signals.
- **Streaming Data:** In situations where data is continuously arriving, quick sort can be adapted to maintain a sorted list efficiently.
- **Gaming:** Quick sort is used in various gaming applications for tasks like collision detection, spatial data organization and rendering optimizations.
- **File and Data Manipulation:** Quick sort is used for organizing and sorting files, directories and data records in file systems and data storage systems.

Quick sort's efficiency and ability to handle large datasets make it a versatile sorting algorithm applicable in a wide range of computational and data processing scenarios.