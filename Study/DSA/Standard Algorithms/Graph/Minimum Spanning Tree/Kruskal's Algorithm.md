---
author: Arihant Bedagkar
title: kruskals-algorithm
created on: 29-11-2023, 11:35 PM
tags:
  - graph
  - minimum_spanning_tree
  - greedy
  - disjoint_set
---
## Problem Statement

Given an undirected, connected graph with weighted edges, the task is to find the Minimum Spanning Tree (MST).

>*The MST is a subset of the edges that forms a tree connecting all vertices with the minimum possible total edge weight.*

**Input:**
$n=5$
$edges=[[0,1,2],[0,2,1],[1,2,1],[2,3,3],[2,4,2],[3,4,1]]$

**Output:** $[[0,2,1],[1,2,1],[3,4,1],[2,4,2]]$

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

<iframe width="560" height="315" src="https://www.youtube.com/embed/DMnDM_sxVig?si=hYmvpLuegxGCQ2uZ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Kruskal's Algorithm** is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected, undirected graph.

The algorithm operates by sorting all the edges in non-decreasing order of their weights and then adding them to the MST one by one while ensuring that no cycle is formed. The disjoint set data structure, often implemented with Union-Find, is commonly used to efficiently detect cycles during the process.

## Code

```python
class KruskalAlgorithm:
	def __init__(self, n: int, edges: List[List[int]]) -> None:
		self.n: int = n
		self.edges: List[List[int]] = edges
		self.disjoint_set = DisjointSet(n)
		self.mst: List[List[int]] = []

	def find_mst(self) -> List[List[int]]:
		self.edges.sort(key=lambda x: (x[2], x[0], x[1]))

		for parent, node, weight in self.edges:
			if self.disjoint_set.find(node) != self.disjoint_set.find(parent):
				self.mst.append([parent, node, weight])

				# Union by size is also fine
				self.disjoint_set.union_rank(node, parent)

		return self.mst
```

## Complexity Analysis

- Time: $O(E\log(E))$
- Space: $O(V+E)$

## Application

- **Network Designing:** Kruskal's Algorithm is commonly used in network design, where the goal is to connect a set of nodes with the minimum total edge weight to minimize infrastructure costs. It is also used in wireless sensor networks, circuit design, and various other applications where finding the minimum spanning tree is essential.