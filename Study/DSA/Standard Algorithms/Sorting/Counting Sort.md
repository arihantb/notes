---
author: Arihant Bedagkar
title: counting-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - counting_sort
  - stable_sort
---
## Problem Statement

Given an $arr$ of integers. Sort them in ascending order.

**Input:**
$arr=[64,25,12,22,11]$

**Output:** $[11,12,22,25,64]$

## Introduction

**Counting Sort** is a non-comparison based sorting algorithm. It is particularly efficient when the range of input values is small compared to the number of elements to be sorted. The basic idea behind counting sort is to count the frequency of each distinct element in the input array and use that information to place the elements in their correct sorted positions.

## Code

```python
def counting_sort(arr: List[int]) -> List[int]:
	n = len(arr)
	m = max(arr)
	sorted_arr = [0] * n
	counting_arr = [0] * (m + 1)

	for num in arr:
		counting_arr[num] += 1

	for index in range(1, m + 1):
		counting_arr[index] += counting_arr[index - 1]

	for index in range(n - 1, -1, -1):
		sorted_arr[counting_arr[arr[index]] - 1] = arr[index]
		counting_arr[arr[index]] -= 1

	return sorted_arr
```

## Complexity Analysis

- Time: $O(n+m)$
- Space: $O(n+m)$

## Applications

Counting sort is an efficient non-comparative and stable sorting algorithm that has specific applications in scenarios where its characteristics are advantageous. Some common applications of counting sort:
- **Integer Sorting:** Counting sort is particularly well-suited for sorting integers within a known, limited range. It can efficiently handle situations where the range of input values is small compared to the number of elements.
- **Character Sorting:** It can be also used to sort characters in strings efficiently, making it valuable for sorting strings of equal length or identifying anagrams.
- **Data with Limited Range:** Counting sort is useful for sorting data with a known limited range, such as ages, grades, or scores, where the number of distinct values is relatively small.
- **Histogram Generation:** It is used to generate histograms of data for data analysis and visualization. It counts the occurrences of values in a dataset, helping to understand data distribution.
- **Discrete Probability Distribution:** Counting sort can be used to sort data that represents probability distributions, such as discrete probability functions or frequency distributions.
- **File Content Analysis:** Counting sort can be applied to analyze and sort the content of files, such as counting and sorting words, characters, or lines in a text file.
- **Frequency Analysis:** It can be used in cryptographic applications for frequency analysis to determine the most frequent letters or symbols in ciphertext.
- **Digital Image Processing:** Counting sort can help process and sort pixel values in images based on color intensities or gray levels.
- **Bucket Sort:** Counting sort is often used as a subroutines within other sorting algorithms like bucket sort to sort elements within individual buckets.
- **Data Compression:** In some data compression algorithms, counting sort can be employed to sort and process data efficiently.

It's important to note that counting sort is most efficient when the range of values is relatively small and does not work well when the range is too large, making it unsuitable for general-purpose sorting. it is a valuable tool in specific situations where its linear time complexity in the best and average cases can be leveraged.