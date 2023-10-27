---
author: Arihant Bedagkar
title: radix-sort
created on: 22-09-2023, 03:46 PM
tags:
  - sorting
  - radix_sort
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
def radix_sort(arr: List[int]) -> List[int]:
	def counting_sort(arr: List[int], exp: int) -> List[int]:
		n = len(arr)
		m = max(arr)
		sorted_arr = [0] * n
		counting_arr = [0] * (m + 1)

		for num in arr:
			counting_arr[(num // exp) % 10] += 1

		for index in range(1, 10):
			counting_arr[index] += counting_arr[index - 1]

		for index in range(n - 1, -1, -1):
			sorted_arr[counting_arr[(arr[index] // exp) % 10] - 1] = arr[index]
			counting_arr[(arr[index] // exp) % 10] -= 1

		return sorted_arr

	m = max(arr)
	exp = 1

	while m / exp >= 1:
		arr = counting_sort(arr, exp)
		exp *= 10

	return arr
```

## Complexity Analysis

- Time: $O(d*(n+b))$, where $d$ is the maximum number of digits and $b$ is the base of the number system
- Space: $O(n+b)$

## Applications

Radix sort is a non-comparative stable sorting algorithm that is particularly well-suited for sorting data with multiple keys or digits, such as integers or strings. Some applications where radix sort can be valuable:
- **Integer Sorting:** Radix sort is often used to sort integers, especially when the range of values is limited. It can efficiently sort integers based on their individual digits or binary representation.
- **String Sorting:** Radix sort can be applied to sort strings based on individual characters, making it useful for organizing words or names alphabetically.
- **Data with Multiple Keys:** In databases or data structures with records containing multiple keys, radix sort can be used to sort and search these records based on one or more keys.
- **Digital Image Processing:** Radix sort can help sort and process image data, especially when working with pixel values represented as multi-digit numbers.
- **Linguistic Analysis:** In linguistics and natural language processing, radix sort can be used to sort and analyze words or morphemes based on their characters or phonemes.
- **IP Address Sorting:** In networking applications, radix sort can be used to sort IP addresses based on individual octets, making it easier to manage and analyze network data.
- **Data Compression:** Some data compression algorithms use radix sort to process and sort data efficiently.
- **String Matching:** In text search and pattern matching applications, radix sort can be used to sort strings, which aids in faster searching and retrieval of matching patterns.
- **Computer Graphics:** Radix sort is valuable for rendering and processing graphics data, as it can sort and optimize elements such as polygons based on their coordinates.
- **Digital Libraries:** In libraries or content management systems, radix sort can be used for sorting and organizing book titles, author names, or content based on alphabetical order.
- **Database Indexing:** Radix sort can be applied in database management systems to efficiently maintain indexes on columns or fields of data.

It's important to note that radix sort is most efficient when the data being sorted has a fixed or bounded number of keys or digits. It may not be the best choice for general-purpose sorting, but it excels in applications where data can eb efficiently divided into subsets based on their digit values.