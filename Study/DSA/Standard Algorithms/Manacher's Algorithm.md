---
author: Arihant Bedagkar
title: manachers-algorithm
created on: 16-09-2023, 10:44 AM
tags:
  - string
  - palindrome
  - manachers_algorithm
---
## Problem Statement

Given a string $s$, find the longest palindromic substring in $s$.

**Input:**
$s=babad$

**Output:** $bab$

**Explanation:** $aba$ is also acceptable.

## Introduction

**Manacher's Algorithm** is a linear time algorithm used to find the longest palindromic substring in a given string. It efficiently exploits the symmetry of palindromes to achieve linear time complexity. The algorithm works by dynamically expanding around each character as the center. The algorithm efficiently updates the starting index and maximum length of the palindromic substring during the process. The final result is the longest palindromic substring found in the input string.

## Code

```python
def manachers(s: str) -> str:
	n = len(s)
	start = 0
	max_length = 1

	for index in range(n):
		left = right = index

		# Handle odd-length palindromes by expanding around the index
		while left >= 0 and right < n and s[left] == s[right]:
			if right - left + 1 > max_length:
				start = left
				max_length = right - left + 1

			left -= 1
			right += 1

		left = index
		right = index + 1

		# Handle even-length palindromes by expanding around the index
		while left >= 0 and right < n and s[left] == s[right]:
			if right - left + 1 > max_length:
				start = left
				max_length = right - left + 1

			left -= 1
			right += 1

	return s[start:start + max_length]
```

## Complexity Analysis

- Time: $O(|s|)$
- Space: $O(1)$