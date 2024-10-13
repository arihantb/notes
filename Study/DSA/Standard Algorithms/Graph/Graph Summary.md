---
author: Arihant Bedagkar
title: graph-summary
created on: 29-11-2023, 04:03 PM
tags:
  - graph
  - summary
  - time_complexity
  - standard_problems
---
## Time Complexity Chart

$n$: the length of the list of numbers to be searched for

| Name                                     | Best Case | Average Case | Worst Case | Memory |
| ---------------------------------------- | --------- | ------------ | ---------- | ------ |
| [[Bipartite Graph]]                      |           |              |            |        |
| [[Cycle Detection (Directed Graph)]]     |           |              |            |        |
| [[Cycle Detection (Undirected Graph)]]   |           |              |            |        |
| [[Flood Fill]]                           |           |              |            |        |
| [[M Coloring]]                       |           |              |            |        |
| [[Kahn's Algorithm]]                     |           |              |            |        |
| [[Kosaraju's Algorithm]]                 |           |              |            |        |
| [[Eventual Safe States]]                 |           |              |            |        |
| [[Shortest Distance (Directed Graph)]]   |           |              |            |        |
| [[Dijkstra's Algorithm]] |           |              |            |        |
| [[Tarjan's Algorithm]]                   |           |              |            |        |

## Important Observations

1. Graph can be connected/disconnected.
2. Almost every problem can be solved either by DFS or BFS traversal.
3. Graphs can be directed or undirected.
4. Directed graphs can be cyclic or acyclic.
5. Undirected graphs can be cyclic or linear (trees).
6. Graph coloring is an NP-Complete problem, hence can't be solved using Greedy algorithm. Instead we have $m$-coloring of graph.
7. Topological sort can only be applied to DAGs.
8. Dijkstra's algorithm is for cyclic or acyclic graphs. For acyclic graphs, we use topological sort $+$ edge relaxation instead of Dijkstra's algorithm.
9. Both, Bellman-Ford and Floyd-Warshall are for negative-edge weighted directed graphs. They can be used to detect negative cycles as well.
10. Both, Bellman-Ford and Floyd-Warshall can be applied for undirected graphs as well. Just add a reverse edge with same weight.
11. To reconstruct the path in Dijkstra and Bellman-Ford, we use predecessors, whereas in Floyd-Warshall, we use successors.
12. Tarjan's algorithm can also be used to find bridges and articulation points in a graph.
13. Kosaraju's algorithm only gives the strongly connected components.
14. SCCs are for directed graphs only, whereas bridges and articulation points are for both directed/undirected graphs.
15. Dijkstra's Algorithm can be optimized for sparse graphs using Fibonacci Heap.


| Algorithm                    | Directed Cyclic | Undirected Cyclic | Directed Acyclic | Undirected Acyclic (Trees) |
| ---------------------------- | --------------- | ----------------- | ---------------- | -------------------------- |
| [[Hierholzer's Algorithm]]   |                 |                   |                  |                            |
| [[Kuhn–Munkres Algorithm]]   |                 |                   |                  |                            |
| [[M Coloring]]               |                 |                   |                  |                            |
| [[Eventual Safe States]]     |                 |                   |                  |                            |
| [[Binary Lifting]]           |                 |                   |                  |                            |
| [[Sparse Table]]             |                 |                   |                  |                            |
| [[Kruskal's Algorithm]]      |                 |                   |                  |                            |
| [[Prim's Algorithm]]         |                 |                   |                  |                            |
| [[Dinic's Algorithm]]        |                 |                   |                  |                            |
| [[Edmond-Karp Algorithm]]    |                 |                   |                  |                            |
| [[Ford-Fulkerson Algorithm]] |                 |                   |                  |                            |
| [[A-Star Algorithm]]         |                 |                   |                  |                            |
| [[Bellman-Ford Algorithm]]   |                 |                   |                  |                            |
| [[Dijkstra's Algorithm]]     |                 |                   |                  |                            |
| [[Floyd-Warshall Algorithm]] |                 |                   |                  |                            |
| [[Kosaraju's Algorithm]]     |                 |                   |                  |                            |
| [[Tarjan's Algorithm]]       |                 |                   |                  |                            |
| [[Kahn's Algorithm]]         |                 |                   |                  |                            |                             |                 |                   |                  |                            |

## Standard Problems

### Easy

1. [Find the largest three elements in an array](https://www.geeksforgeeks.org/find-the-largest-three-elements-in-an-array/)
2. [Find the Missing Number](https://www.geeksforgeeks.org/find-the-missing-number/)
3. [Find the first repeating element in an array of integers](https://www.geeksforgeeks.org/find-first-repeating-element-array-integers/)
4. [Find the missing and repeating number](https://www.geeksforgeeks.org/find-a-repeating-and-a-missing-number/)
5. [Search, insert and delete in a sorted array](https://www.geeksforgeeks.org/search-insert-and-delete-in-a-sorted-array/)
6. [Count 1’s in a sorted binary array](https://www.geeksforgeeks.org/count-1s-sorted-binary-array/)
7. [Two elements whose sum is closest to zero](https://www.geeksforgeeks.org/two-elements-whose-sum-is-closest-to-zero/)
8. [Find a pair with the given difference](https://www.geeksforgeeks.org/find-a-pair-with-the-given-difference/)
9. [k largest(or smallest) elements in an array](https://www.geeksforgeeks.org/k-largestor-smallest-elements-in-an-array/)
10. [Kth smallest element in a row-wise and column-wise sorted 2D array](https://www.geeksforgeeks.org/kth-smallest-element-in-a-row-wise-and-column-wise-sorted-2d-array/)
11. [Find common elements in three sorted arrays](https://www.geeksforgeeks.org/find-common-elements-three-sorted-arrays/)
12. [Ceiling in a sorted array](https://www.geeksforgeeks.org/ceiling-in-a-sorted-array/)
13. [Floor in a Sorted Array](https://www.geeksforgeeks.org/floor-in-a-sorted-array/)
14. [Find the maximum element in an array which is first increasing and then decreasing](https://www.geeksforgeeks.org/find-the-maximum-element-in-an-array-which-is-first-increasing-and-then-decreasing/)
15. [Given an array of of size n and a number k, find all elements that appear more than n/k times](https://www.geeksforgeeks.org/given-an-array-of-of-size-n-finds-all-the-elements-that-appear-more-than-nk-times/)

### Medium

1. [Find all triplets with zero sum](https://www.geeksforgeeks.org/find-triplets-array-whose-sum-equal-zero/)
2. [Find the element before which all the elements are smaller than it, and after which all are greater](https://www.geeksforgeeks.org/find-the-element-before-which-all-the-elements-are-smaller-than-it-and-after-which-all-are-greater-than-it/)
3. [Find the largest pair sum in an unsorted array](https://www.geeksforgeeks.org/find-the-largest-pair-sum-in-an-unsorted-array/)
4. [K’th Smallest/Largest Element in Unsorted Array](https://www.geeksforgeeks.org/kth-smallest-largest-element-in-unsorted-array/)
5. [Search an element in a sorted and rotated array](https://www.geeksforgeeks.org/search-an-element-in-a-sorted-and-pivoted-array/)
6. [Find the minimum element in a sorted and rotated array](https://www.geeksforgeeks.org/find-minimum-element-in-a-sorted-and-rotated-array/)
7. [Find a peak element](https://www.geeksforgeeks.org/find-a-peak-in-a-given-array/)
8. [Maximum and minimum of an array using minimum number of comparisons](https://www.geeksforgeeks.org/maximum-and-minimum-in-an-array/)
9. [Find a Fixed Point in a given array](https://www.geeksforgeeks.org/find-a-fixed-point-in-a-given-array/)
10. [Find the k most frequent words from a file](https://www.geeksforgeeks.org/find-the-k-most-frequent-words-from-a-file/)
11. [Find k closest elements to a given value](https://www.geeksforgeeks.org/find-k-closest-elements-given-value/)
12. [Given a sorted array and a number x, find the pair in array whose sum is closest to x](https://www.geeksforgeeks.org/given-sorted-array-number-x-find-pair-array-whose-sum-closest-x/)
13. [Find the closest pair from two sorted arrays](https://www.geeksforgeeks.org/given-two-sorted-arrays-number-x-find-pair-whose-sum-closest-x/)
14. [Find three closest elements from given three sorted arrays](https://www.geeksforgeeks.org/find-three-closest-elements-from-given-three-sorted-arrays/)
15. [Binary Search for Rational Numbers without using floating point arithmetic](https://www.geeksforgeeks.org/binary-search-for-rational-numbers-without-using-floating-point-arithmetic/)

### Hard

1. [Median of two sorted arrays](https://www.geeksforgeeks.org/median-of-two-sorted-arrays/)
2. [Median of two sorted arrays of different sizes](https://www.geeksforgeeks.org/median-of-two-sorted-arrays-of-different-sizes/)
3. [Search in an almost sorted array](https://www.geeksforgeeks.org/search-almost-sorted-array/)
4. [Find position of an element in a sorted array of infinite numbers](https://www.geeksforgeeks.org/find-position-element-sorted-array-infinite-numbers/)
5. [Given a sorted and rotated array, find if there is a pair with a given sum](https://www.geeksforgeeks.org/given-a-sorted-and-rotated-array-find-if-there-is-a-pair-with-a-given-sum/)
6. [K’th Smallest/Largest Element in Unsorted Array | Worst case Linear Time](https://www.geeksforgeeks.org/kth-smallest-largest-element-in-unsorted-array-worst-case-linear-time/)
7. [K’th largest element in a stream](https://www.geeksforgeeks.org/kth-largest-element-in-a-stream/)
8. [Best First Search (Informed Search)](https://www.geeksforgeeks.org/best-first-search-informed-search/)