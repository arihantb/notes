---
author: Arihant Bedagkar
title: pattern-searching-summary
created on: 20-09-2023, 09:22 PM
tags:
  - pattern_searching
  - time_complexity
  - standard_problems
---
## Time Complexity Chart

$n$: the length of the text string
$m$: the length of the pattern string
$z$: the number of matches
$|\Sigma|$: the size of the alphabet

| Name                   | Best Case      | Average Case   | Worst Case     | Memory            |
| ---------------------- | -------------- | -------------- | -------------- | ----------------- |
| [[Rabin-Karp]]         | $\Omega(m+n)$       | $\Theta(m+n)$       | $O(m*n)$       | $O(1)$            |
| [[Knuth–Morris–Pratt]] | $\Omega(n)$         | $\Theta(n)$         | $O(m+n)$       | $O(m)$            |
| [[Z]]                  | $\Omega(m+n)$       | $\Theta(m+n)$       | $O(m+n)$       | $O(m+n)$          |
| [[Finite Automata]]    | $\Omega(m+n)$       | $\Theta(m+n)$       | $O(m+n)$       | $O(m*\|\Sigma\|)$ |
| [[Boyer Moore]]        | $\Omega(n)$         | $\Theta(n)$         | $O(m*n)$       | $O(\|\Sigma\|)$   |
| [[Aho-Corasick]]       | $\Omega(m+n+z)$     | $\Theta(m+n+z)$     | $O(m+n+z)$     | $O(m+\|\Sigma\|)$ |
| [[Suffix Array]]       | $\Omega(m*\log(n))$ | $\Theta(m*\log(n))$ | $O(m*\log(n))$ | $O(n)$            |
| [[Kasai]]              | $\Omega(n)$         | $\Theta(n)$         | $O(n)$         | $O(n)$            |
| [[Ukkonen]]            | $\Omega(m)$         | $\Theta(m)$         | $O(m)$         | $O(n)$            |

## Standard Problems

1. [Pattern Searching using C++ library](https://www.geeksforgeeks.org/pattern-searching-using-c-library/)
2. [Anagram Substring Search (Or Search for all permutations)](https://www.geeksforgeeks.org/anagram-substring-search-search-permutations/)
3. [Pattern Searching using a Trie of all Suffixes](https://www.geeksforgeeks.org/pattern-searching-using-trie-suffixes/)
4. [Dynamic Programming | Wildcard Pattern Matching | Linear Time and Constant Space](https://www.geeksforgeeks.org/dynamic-programming-wildcard-pattern-matching-linear-time-constant-space/)
5. [Longest prefix which is also suffix](https://www.geeksforgeeks.org/longest-prefix-also-suffix/)
6. [Count of number of given string in 2D character array](https://www.geeksforgeeks.org/find-count-number-given-string-present-2d-character-array/)
7. [Find all the patterns of “1(0+)1” in a given string (General Approach)](https://www.geeksforgeeks.org/find-all-the-patterns-of-101-in-a-given-string-general-approach/)
8. [Maximum length prefix of one string that occurs as subsequence in another](https://www.geeksforgeeks.org/maximum-length-prefix-one-string-occurs-subsequence-another/)
9. [Wildcard Pattern Matching](https://www.geeksforgeeks.org/wildcard-pattern-matching/)
10. [Search a Word in a 2D Grid of characters](https://www.geeksforgeeks.org/search-a-word-in-a-2d-grid-of-characters/)
11. [String matching where one string contains wildcard characters](https://www.geeksforgeeks.org/wildcard-character-matching/)
12. [Suffix Tree Application 1 – Substring Check](https://www.geeksforgeeks.org/suffix-tree-application-1-substring-check/)