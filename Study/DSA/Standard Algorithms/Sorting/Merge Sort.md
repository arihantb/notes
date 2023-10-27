---
author: Arihant Bedagkar
title: merge-sort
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

**Merge Sort** is defined as a sorting algorithm that works by dividing an array into smaller subarrays, sorting each subarray, and then merging the sorted subarrays back together to form the final sorted array.

Let $T(n)$ be the total time to sort the $arr$ of length $n$, then $T(n)$ is defined as the following recurrence relation:
$$
T(n)=2*T(\frac n 2)+O(n)
$$

## Code

```python
def merge_sort(arr: List[int]) -> List[int]:
	n = len(arr)

	if n > 1:
        middle = n >> 1
        left = merge_sort(arr[:middle])
        right = merge_sort(arr[middle:])
        i = j = k = 0

        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                arr[k] = left[i]
                i += 1
            else:
                arr[k] = right[j]
                j += 1

            k += 1

        arr[k:] = left[i:] + right[j:]

	return arr
```

## Complexity Analysis

- Time: $O(n*\log(n))$
- Space: $O(n)$

## Applications

Merge sort is a popular sorting algorithm known for its efficiency and stability. Its divide-and-conquer approach makes it suitable for various applications where sorting is a fundamental operation. here are some applications of merge sort:
- **Large Datasets:** Merge sort performs well on large datasets. It's often used for sorting massive amounts of data efficiently.
- **External Sorting:** When dealing with data too large to fit into memory, merge sort can be adapted for external sorting. It divides the data into manageable chunks, sorts them in memory and then merges these sorted chunks efficiently.
- **File and Database Management:** For sorting and organizing data records, files or database entries.
- **Network Routing Algorithms:** Some network routing algorithms, which determine the optimal path for data packets to travel through a network, require sorting large lists of routing tables. Merge sort can be applied here to efficiently sort these tables.
- **Inversion Counting:** Merge sort can be used count inversions in an array. An inversion occurs when two elements are out of order with respect o their relative positions. This is useful in applications like analyzing the similarity between two ranked lists.
- **Parallel Processing:** Merge sort can be parallelized easily by dividing the array into smaller parts and sorting them concurrently. This makes it suitable for parallel and distributed computing environments.
- **Collaborative Filtering:** In recommendation systems, merge sort can be used to merge and sort use preference lists, helping to generate personalized recommendations.
- **Graphics and Multimedia Processing:** Merge sort can be used in various image and audio processing applications that require sorting large datasets, such as image filtering or audio signal processing.

While merge sort is not always the fastest sorting algorithm for small datasets due to its recursive nature, its efficiency and stability make it a valuable choice in various applications, especially when dealing with large or complex datasets.