---
author: Arihant Bedagkar
title: sorting-summary
created on: 20-09-2023, 07:58 PM
tags:
  - sorting
  - time_complexity
  - standard_problems
---
## Time Complexity Chart

$n$: the length of the list of numbers to be sorted

| Name                     | Best Case      | Average Case   | Worst Case     | Memory       | Stable | Method Used         |
| ------------------------ | -------------- | -------------- | -------------- | ------------ | ------ | ------------------- |
| [[Quick Sort]]           | $\Omega(n*\log(n))$ | $\Theta(n*\log(n))$ | $O(n^2)$       | $O(\log(n))$ | No     | Partitioning        |
| [[Merge Sort]]           | $\Omega(n*\log(n))$ | $\Theta(n*\log(n))$ | $O(n*\log(n))$ | $O(n)$       | Yes    | Merging             |
| [[Heap Sort]]            | $\Omega(n*\log(n))$ | $\Theta(n*\log(n))$ | $O(n*\log(n))$ | $O(1)$       | No     | Selection           |
| [[Insertion Sort]]       | $\Omega(n)$         | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | Yes    | Insertion           |
| [[Tim Sort]]             | $\Omega(n)$         | $\Theta(n*\log(n))$ | $O(n*\log(n))$ | $O(n)$       | Yes    | Insertion & Merging |
| [[Selection Sort]]       | $\Omega(n^2)$       | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | No     | Selection           |
| [[Shell Sort]]           | $\Omega(n*\log(n))$ | $\Theta(n^{4/3})$   | $O(n^{3/2})$   | $O(1)$       | No     | Insertion           |
| [[Bubble Sort]]          | $\Omega(n)$         | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | Yes    | Exchanging          |
| [[Tree Sort]]            | $\Omega(n*\log(n))$ | $\Theta(n*\log(n))$ | $O(n*\log(n))$ | $O(n)$       | Yes    | Insertion           |
| [[Cycle Sort]]           | $\Omega(n^2)$       | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | No     | Selection           |
| [[Strand Sort]]          | $\Omega(n)$         | $\Theta(n^2)$       | $O(n^2)$       | $O(n)$       | Yes    | Selection           |
| [[Cocktail Shaker Sort]] | $\Omega(n)$         | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | Yes    | Exchanging          |
| [[Comb Sort]]            | $\Omega(n*\log(n))$ | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | No     | Exchanging          |
| [[Gnome Sort]]           | $\Omega(n)$         | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | Yes    | Exchanging          |
| [[Odd–even Sort]]        | $\Omega(n)$         | $\Theta(n^2)$       | $O(n^2)$       | $O(1)$       | Yes    | Exchanging          |

## Standard Problems

### Easy

1. [Sort elements by frequency](https://www.geeksforgeeks.org/sort-elements-by-frequency/)
2. [Sort an array of 0s, 1s and 2s](https://www.geeksforgeeks.org/sort-an-array-of-0s-1s-and-2s/)
3. [Sort numbers stored on different machines](https://www.geeksforgeeks.org/sort-numbers-stored-on-different-machines/)
4. [Sort an array in wave form](https://www.geeksforgeeks.org/sort-array-wave-form-2/)
5. [Check if any two intervals overlap among a given set of intervals](https://www.geeksforgeeks.org/check-if-any-two-intervals-overlap-among-a-given-set-of-intervals/)
6. [How to sort an array of dates in C/C++?](https://www.geeksforgeeks.org/how-to-sort-an-array-of-dates-in-cc/)
7. [Sorting Strings using Bubble Sort](https://www.geeksforgeeks.org/sorting-strings-using-bubble-sort-2/)
8. [Find missing elements of a range](https://www.geeksforgeeks.org/find-missing-elements-of-a-range/)
9. [Sort an array according to count of set bits](https://www.geeksforgeeks.org/sort-array-according-count-set-bits/)
10. [Sort even-placed elements in increasing and odd-placed in decreasing order](https://www.geeksforgeeks.org/sort-even-placed-elements-increasing-odd-placed-decreasing-order/)
11. [Sort an array when two halves are sorted](https://www.geeksforgeeks.org/sort-array-two-halves-sorted/)
12. [Sorting Big Integers](https://www.geeksforgeeks.org/sorting-big-integers/)
13. [Sort a linked list of 0s, 1s and 2s](https://www.geeksforgeeks.org/sort-a-linked-list-of-0s-1s-or-2s/)

### Medium

1. [Inversion count in Array using Merge Sort](https://www.geeksforgeeks.org/inversion-count-in-array-using-merge-sort/)
2. [Find the Minimum length Unsorted Subarray, sorting which makes the complete array sorted](https://www.geeksforgeeks.org/minimum-length-unsorted-subarray-sorting-which-makes-the-complete-array-sorted/)
3. [Sort a nearly sorted (or K sorted) array](https://www.geeksforgeeks.org/nearly-sorted-algorithm/)
4. [Sort n numbers in range from 0 to n^2 – 1 in linear time](https://www.geeksforgeeks.org/sort-n-numbers-range-0-n2-1-linear-time/)
5. [Sort an array according to the order defined by another array](https://www.geeksforgeeks.org/sort-array-according-order-defined-another-array/)
6. [Find the point where maximum intervals overlap](https://www.geeksforgeeks.org/find-the-point-where-maximum-intervals-overlap/)
7. [Find a permutation that causes worst case of Merge Sort](https://www.geeksforgeeks.org/find-a-permutation-that-causes-worst-case-of-merge-sort/)
8. [Sort Vector of Pairs in ascending order in C++](https://www.geeksforgeeks.org/sort-vector-of-pairs-in-ascending-order-in-c/)
9. [Minimum swaps to make two arrays identical](https://www.geeksforgeeks.org/minimum-swaps-to-make-two-array-identical/)
10. [Chocolate Distribution Problem](https://www.geeksforgeeks.org/chocolate-distribution-problem/)
11. [Permute two arrays such that sum of every pair is greater or equal to K](https://www.geeksforgeeks.org/permute-two-arrays-sum-every-pair-greater-equal-k/)
12. [Bucket Sort To Sort an Array with Negative Numbers](https://www.geeksforgeeks.org/bucket-sort-to-sort-an-array-with-negative-numbers/)
13. [Sort a Matrix in all way increasing order](https://www.geeksforgeeks.org/sort-matrix-way-increasing-order/)
14. [Convert an Array to reduced form using Vector of pairs](https://www.geeksforgeeks.org/convert-an-array-to-reduced-form-using-vector-of-pairs/)
15. [Smallest Difference Triplet from Three arrays](https://www.geeksforgeeks.org/smallest-difference-triplet-from-three-arrays/)
16. [Check if it is possible to sort an array with conditional swapping of adjacent allowed](https://www.geeksforgeeks.org/check-possible-sort-array-conditional-swapping-adjacent-allowed/)

### Hard

1. [Find Surpasser Count of each element in array](https://www.geeksforgeeks.org/find-surpasser-count-of-each-element-in-array/)
2. [Count distinct occurrences as a subsequence](https://www.geeksforgeeks.org/count-distinct-occurrences-as-a-subsequence/)
3. [Count minimum number of subsets (or subsequences) with consecutive numbers](https://www.geeksforgeeks.org/count-minimum-number-subsets-subsequences-consecutive-numbers/)
4. [Chose k array elements such that difference of maximum and minimum is minimized](https://www.geeksforgeeks.org/k-numbers-difference-maximum-minimum-k-number-minimized/)
5. [Minimum swap required to convert binary tree to binary search tree](https://www.geeksforgeeks.org/minimum-swap-required-convert-binary-tree-binary-search-tree/)
6. [K-th smallest element after removing some integers from natural numbers](https://www.geeksforgeeks.org/k-th-smallest-element-removing-integers-natural-numbers/)
7. [Maximum difference between frequency of two elements such that element having greater frequency is also greater](https://www.geeksforgeeks.org/maximum-difference-between-frequency-of-two-elements-such-that-element-having-greater-frequency-is-also-greater/)
8. [Minimum swaps to reach permuted array with at most 2 positions left swaps allowed](https://www.geeksforgeeks.org/minimum-swaps-reach-permuted-array-2-positions-left-swaps-allowed/)
9. [Find whether it is possible to make array elements same using one external number](https://www.geeksforgeeks.org/find-whether-possible-make-array-elements-using-one-external-number/)
10. [Sort an array after applying the given equation](https://www.geeksforgeeks.org/sort-array-applying-given-equation/)
11. [Print array of strings in sorted order without copying one string into another](https://www.geeksforgeeks.org/print-array-strings-sorted-order-without-copying-one-string-another/)