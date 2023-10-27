---
author: Arihant Bedagkar
title: binary-search-pattern
created on: 01-10-2023, 09:26 PM
tags:
  - binary_search
  - patterns
---
## Introduction

Binary Search can be used to search over either arrays or the result. As long as our boolean *condition* function is **monotonic** on our range, $[low,high]$, binary search can be applied.

> *Monotonic boolean function is in the form of all False then all True or vice versa)*

The most common questions when implementing a binary search algorithm are:
1. When to exit the loop?
	Should we use $low<high$ or $low<=high$ as the while loop condition?
2. How to initialize the boundary variables, $low$ and $high$?
3. How to update the boundary variables?
	How to choose the appropriate combination from $low=middle$ or $low=middle+1$ and $high=middle$ or $high=middle-1$?

We will look at two templates and using these we should be able to answer the above questions.

## Templates

### Searching Minimum

The goal is to search for the **minimum** possible value in the range $[low,high]$.

Monotonic Boolean Function (non-decreasing):
$$FFF…FFFTTT…TTT$$

**Solution:** First $T$ after all the $F$’s.

**Template:**
```python
def binary_search_minimum(...):
	def condition(middle) -> bool:
        pass

	low, high = min(search_space), max(search_space)

	while low < high:
		middle = low + ((high - low) >> 1)
		
		if condition(middle):
			high = middle
		else:
			low = middle + 1

	return low if condition(low) else no_solution
```

The above implementation is same as that of the Python's inbuild function, `bisect.bisect_left`.

### Searching Maximum

The goal is to search for the **maximum** possible value in the range $[low,high]$.

Monotonic Boolean Function (non-increasing):
$$TTT…TTTFFF…FFF$$

**Solution:** Last $T$ before all the $F$’s.

**Template:**
```python
def binary_search_maximum(...):
	def condition(middle) -> bool:
		pass

	low, high = min(search_space), max(search_space)

	while low < high:
		middle = low + ((high - low + 1) >> 1)

		if condition(middle):
			high = middle - 1
		else:
			low = middle

	return low if condition(low) else no_solution
```

The above implementation is same as that of the Python's inbuilt function, `bisect.bisect_right`.

### Complexity Analysis

The time complexities of both the templates is same, $O(\log(high-low))$.
The space complexities are also the same, $O(1)$.

## Notes

1. Initialize $low$ and $high$ variables correctly to the exact range of values to be searched over. $[low,high]$ $=$ the search space. For arrays, often $low=0$ and $high=n-1$, where $n$ is the length of the array.
2. $middle=low+((high-low)>>1)$ instead of $middle=(low+high)>>1$ to handle integer overflow during addition, as it is possible for $low+high$ to be $>$ maximum range of integer data type.
3. $middle$ value is slightly different in **maximum** and **minimum** search templates to handle infinite loop.
4. After the while loop, $low$ and $high$ are same, so we can return either $low$ or $high$.
5. Reason for why $low$ and $high$ are set to different values in both the templates:
	- Minimum case, $…FFFTTT…$: If `condition(middle)` is true, and we want to find the minimum $T$, so, $middle$ may be the answer but we should still check to the left in case there are smaller $T$ values. Hence, $high=middle$. Otherwise if `condition(middle)` is false, then, we should definitely search on the right side for the minimum $T$. Hence, $low=middle+1$.
	- Maximum case, $…TTTFFF…$: If `condition(middle)` is true, and we want to find the maximum $T$, so, $middle$ may be the answer but we should still check to the right in case there are larger $T$ values. Hence, $low=middle$. Otherwise if `condition(middle)` is false, then, we should definitely search on the left side for the maximum $T$. Hence, $high=middle-1$.

We should now be able to characterize any binary search problem in the point form description of:

1. Identify **minimum** or **maximum** template.
2. Identify **range**, $[low,high]$.
3. Identify **condition function**, condition(middle).
4. Perhaps some pre/post processing of array.