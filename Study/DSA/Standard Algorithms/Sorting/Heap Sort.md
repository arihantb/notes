---
author: Arihant Bedagkar
title: heap-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - heap_sort
  - unstable_sort
---
## Problem Statement

Given an $arr$ of integers. Sort them in ascending order.

**Input:**
$arr=[64,25,12,22,11]$

**Output:** $[11,12,22,25,64]$

## Introduction

**Heap Sort** is a comparison-based sorting technique based on binary heap data structure. It is similar to the selection sort where we first find the minimum element and place the minimum element at the beginning. Repeat the same process for the remaining elements.

## Code

```python
def heap_sort(arr: List[int]) -> List[int]:
	def heapify(arr: List[int], arr_size: int, parent_index: int) -> int:
		largest = parent_index
		left = (parent_index << 1) + 1
		right = (parent_index << 1) + 2

		if left < arr_size and arr[largest] < arr[left]:
			largest = left

		if right < arr_size and arr[largest] < arr[right]:
			largest = right

		if largest != parent_index:
			arr[parent_index], arr[largest] = arr[largest], arr[parent_index]
			heapify(arr, arr_size, largest)

	n = len(arr)

	for index in range((n << 1) - 1, -1, -1):
		heapify(arr, n, index)

	for index in range(n - 1, 0, -1):
		arr[index], arr[0] =  arr[0], arr[index]
		heapify(arr, index, 0)

	return arr
```

## Complexity Analysis

- Time: $O(n*\log(n))$
- Space: $O(1)$

## Applications

Heap sort is a comparison-based sorting algorithm that is often used in various applications where a stable and efficient sorting method is needed. Some applications of heap sort:
- **Operating Systems:** Heap sort can be used for memory management, process scheduling and job scheduling in operating systems.
- **Priority Queues:** Heap sort can be applied to efficiently maintain a priority queue, where elements with higher priorities are processed before those with lower priorities. This is used in various applications like task scheduling and network routing.
- **Heap Data Structure:** Heap sort is closely related to the heap data structure. It's used in applications where efficient insertion and deletion of elements with the highest priority are required, such as Dijkstra's algorithm for finding the shortest path in graphs.
- **Selection Algorithms:** Heap sort is used in various selection algorithms to find the $k^{th}$ smallest or largest element in a list.
- **External Sorting:** In scenarios where data does not fit entirely in memory, heap sort can be adapted for external sorting by breaking down the data into smaller chunks, sorting those chinks in memory, and then merging them.
- **Event Simulation:** In event-driven simulation, where events occur at different times and need to be processed in order, heap sort can help maintain the event queue.
- **Game Development:** Game engines often use heap sort for rendering objects based on their depth or Z-buffer values to achieve correct layering in a 3D scene.
- **Parallel and Distributed Computing:** Heap sort can be parallelized and distributed across multiple processor or nodes, making it suitable for high performance computing environments.
- **External Memory Sorting:** In scenarios where data exceeds the available RAM, heap sort can be used for external memory sorting by dividing the data into manageable blocks, sorting then in memory, and merging them on disk.

While heap sort is not the most commonly used sorting algorithm in every situation dur to its relatively slower performance compared to quicksort or merge sort, it has specific applications where its characteristics such as in-place sorting and priority queue maintenance, make it a valuable choice.