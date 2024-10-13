---
author: Arihant Bedagkar
title: disjoint-set
created on: 01-12-2023, 09:02 AM
tags:
  - graph
  - path_compression
  - union_by_rank
  - union_by_size
  - inverse_ackermann_function
---
## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/aBxjDBC4M1U?si=cH-ttZ4Lys61CGPQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Union-Find**, also known as **Disjoint Set** or **Merge-Find**, is a data structure that maintains a collection of disjoint sets. This data structure is particularly useful for efficiently answering connectivity queries and performing union operations on sets of elements.
The primary operations supported by Union-Find are:
- determining whether two elements belong to the same set
- merging (union) two sets
- finding the representative (root) element of a set

### Key Operations:

1. **Find Operation:** Given an element, this operation returns the representative (root) element of the set to which the element belongs.
2. **Union Operation:** This operation merges two sets into a single set. It involves finding the representatives of the two sets and making one of them the parent of the other.

### Optimizations:

1. **Union by Rank:** Each set (tree) is assigned a rank, which is an upper bound on the height of the tree. During a union operation, the tree with the smaller rank is attached to the root of the tree with the larger rank. This helps prevent the trees from becoming excessively tall, improving the overall efficiency.
2. **Union by Size:** Each node in the set has an associated size, representing the number of elements in the set rooted at that node. During a union operation, the tree with the smaller size is attached to the root of the tree with the larger size. Balancing the sizes helps maintain relatively balanced trees, leading to improved performance.
3. **Path Compression:** During the find operation, the path from the queried element to the root is compressed by making each traversed node point directly to the root. This optimization significantly reduces the height of the trees, making subsequent find operations faster.

### Why do we attach smaller set to larger set?

Attaching the smaller set to the larger set is a heuristic to optimize the structure of the disjoint set data structure, balancing the heights of the trees and improving the efficiency of find operations.

## Code

```python
class DisjointSet:
    def __init__(self, n) -> None:
        self.parent: List[int] = list(range(n))
        self.rank: List[int] = [0] * n
        self.size: List[int] = [1] * n

    def find(self, x) -> int:
        if self.parent[x] != x:
            # Path compression
            self.parent[x] = self.find(self.parent[x])

        return self.parent[x]

    def union_rank(self, x: int, y: int) -> None:
        parent_x: int = self.find(x)
        parent_y: int = self.find(y)

        if parent_x != parent_y:
            # Union by rank
            if self.rank[parent_x] < self.rank[parent_y]:
                self.parent[parent_x] = parent_y
            elif self.rank[parent_x] > self.rank[parent_y]:
                self.parent[parent_y] = parent_x
            else:
                self.parent[parent_x] = parent_y
                self.rank[parent_y] += 1

    def union_size(self, x: int, y: int) -> None:
        parent_x: int = self.find(x)
        parent_y: int = self.find(y)

        if parent_x != parent_y:
            # Union by size
            if self.size[parent_x] < self.size[parent_y]:
                self.parent[parent_x] = parent_y
                self.size[parent_y] += self.size[parent_x]
            else:
                self.parent[parent_y] = parent_x
                self.size[parent_x] += self.size[parent_y]
```

## Complexity Analysis

- Time: $\alpha(n)$ is [Inverse Ackermann function](https://en.wikipedia.org/wiki/Ackermann_function#Inverse)
	- Find: $O(\alpha(n))$
	- Union by Rank: $O(\alpha(n))$
	- Union by Size: $O(\alpha(n))$
- Space: $O(n)$

## Application

- **Kruskal's Minimum Spanning Tree Algorithm:** Used to find the minimum spanning tree of a graph efficiently.
- **Connected Components in Graphs:** Identifying connected components in an undirected graph.
- **Image Segmentation:** Separating an image into distinct regions or segments based on certain criteria.
- **Dynamic Connectivity Problems:** Addressing problems involving connectivity that changes over time, such as in network design.