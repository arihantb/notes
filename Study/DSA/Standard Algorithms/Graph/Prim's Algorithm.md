---
author: Arihant Bedagkar
title: prims-algorithm
created on: 29-11-2023, 11:35 PM
tags:
  - graph
  - minimum_spanning_tree
  - greedy
---
## Problem Statement

Given an undirected, connected graph with weighted edges, the task is to find the Minimum Spanning Tree (MST).

>*The MST is a subset of the edges that forms a tree connecting all vertices with the minimum possible total edge weight.*

**Input:**
$n=5$
$edges=[[0,1,2],[0,2,1],[1,2,1],[2,3,3],[2,4,2],[3,4,1]]$

**Output:** $[[0,2,1],[2,1,1],[2,4,2],[4,3,1]]$

**Explanation:** Following is the graph:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)

	id1 --2--- id2
	id1 --1--- id3
	id2 --1--- id3
	id3 --3--- id4
	id3 --2--- id5
	id4 --1--- id5
```

Following is the MST:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)

	id1 --1--- id3
	id3 --1--- id2
	id3 --2--- id5
	id5 --1--- id4
```

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/mJcZjjKzeqk?si=h24Zp8J62DQWuPaf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Prim's Algorithm** is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected, undirected graph.

The algorithm starts with an arbitrary node and grows the MST one vertex at a time by selecting the edge with the smallest weight that connects a vertex in the MST to a vertex outside the MST. This process continues until all vertices are included in the MST.

## Code

```python
class PrimAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)
        self.visited = [False] * self.n
        self.mst = []

        self.__init_graph(edges)

    def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end, weight in edges:
            self.graph[start].append((end, weight))
            self.graph[end].append((start, weight))

    def find_mst(self) -> List[List[int]]:
        heap = [(0, 0, -1)]

        while heap:
            weight, node, parent = heappop(heap)

			# First check if not visited then append to mst list
            if parent != -1 and not self.visited[node]:
                self.mst.append([parent, node, weight])

			# Then mark as visited
            self.visited[node] = True

            for neighbor, neighbor_weight in self.graph[node]:
                if not self.visited[neighbor]:
                    heappush(heap, (neighbor_weight, neighbor, node))

        return self.mst
```

## Complexity Analysis

- Time: $O(E\log(E))$
- Space: $O(V)$

## Application

- **Network Designing:** Prim's Algorithm is commonly used in network design, where the goal is to connect a set of nodes with the minimum total edge weight to minimize infrastructure costs. It is also used in wireless sensor networks, circuit design, and various other applications where finding the minimum spanning tree is essential.