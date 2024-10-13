---
author: Arihant Bedagkar
title: hierholzers-algorithm
created on: 01-12-2023, 12:25 PM
tags:
  - eulerian_path
  - eulerian_circuit
---
## Problem Statement

Given an undirected graph find the Eulerian path or circuit in the graph.

>*An Eulerian Path is a path of edges that visits all the edges in a graph exactly once. Vertices can be visited any number of times.*

>*An Eulerian Circuit is an Eulerian Path which starts and ends on the same vertex.*

**Input:**
$n=6$
$edges=[[0,1],[0,2],[1,2],[1,3],[1,4],[2,3],[2,4],[3,4],[3,5],[4,5]]$

**Output:** $[1,4,2,1,3,4,5,3,2,0,1]$

**Explanation:** The following is one of the Eulerian Path/Circuit in the graph:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)
	id6(5)

	id2 --- id5
	id5 --- id3
	id3 --- id2
	id2 --- id4
	id4 --- id5
	id5 --- id6
	id6 --- id4
	id4 --- id3
	id3 --- id1
	id1 --- id2
```

Starting at vertex $1$:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)
	id6(5)

	id2 --> id5
	id5 --> id3
	id3 --> id2
	id2 --> id4
	id4 --> id5
	id5 --> id6
	id6 --> id4
	id4 --> id3
	id3 --> id1
	id1 --> id2
```

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/xR4sGgwtR2I?si=LQMNJLgY5BWjIY2Y" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Hierholzer's Algorithm** is a classical algorithm for solving the Eulerian path or circuit problem in a graph. The algorithm works for both directed and undirected graphs. The key idea is to visit edges in such a way that each edge is removed from the graph after being traversed, and the traversal continues until no more edges are left.

### Conditions for Valid Eulerian Path/Circuit

#### Implicit Condition

All vertices with non-zero degree must belong to a single connected component. In other words, graph containing singleton nodes may contain Eulerian path/circuit. Example,

- Graph containing valid Eulerian Path/Circuit:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)

	id2 --- id3
	id3 --- id4
	id4 --- id2
```

- Graph containing invalid Eulerian Path/Circuit:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)
	id6(5)
	id7(6)

	id1 --- id2
	id2 --- id3
	id3 --- id4
	id4 --- id1
	id5 --- id6
	id6 --- id7
	id7 --- id5
```

#### Explicit Condition

|                      | **Eulerian Circuit**                               | **Eulerian Path**                                                                                                                                                                          |
| -------------------- | -------------------------------------------------- |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Undirected Graph** | Every vertex has an even edge                      | Either every vertex has an even degree or exactly two vertices have an odd degree                                                                                                          |
| **Directed Graph**   | Every vertex has an equal in-degree and out-degree | At most one vertex has $\text{out-degree}-\text{in-degree}=1$ and at most one vertex has $\text{in-degree}-\text{out-degree}=1$ and all other vertices have equal in-degree and out-degree |

### Steps to Find Eulerian Path/Circuit

1. Determine if an Eulerian path/circuit exists in the graph. Based on the conditions for Eulerian path/circuit discussed previously, we can determine if such a path/circuit exists.
2. Find the valid start node. The start node is the one which has $\text{out-degree}-\text{in-degree}=1$. The end node is the one which has $\text{in-degree}-\text{out-degree}=1$. If all the vertices have equal in-degree and out-degree, indicates a presence of Eulerian circuit and we can start at any node with non-zero degree.
3. Perform DFS and before returning from DFS call, add the current vertex to the solution.

## Code

```python
class HierholzerAlgorithm:
	def __init__(self, n: int, edges: List[List[int]], is_directed=False) -> None:
		self.n: int = n
		self.m: int = len(edges)
		self.is_directed: bool = is_directed
		self.graph = defaultdict(list)
		self.in_degree: List[int] = [0] * self.n
		self.out_degree: List[int] = [0] * self.n
		self.path_circuit: List[int] = []

		if self.is_directed:
			self.__init_directed_graph(edges)
		else:
			self.__init_undirected_graph(edges)

	def __init_directed_graph(self, edges: List[List[int]]) -> None:
		for start, end in edges:
			self.graph[start].append(end)
			self.in_degree[end] += 1
			self.out_degree[start] += 1

	def __init_undirected_graph(self, edges: List[List[int]]) -> None:
		for start, end in edges:
			self.graph[start].append(end)
			self.graph[end].append(start)
			self.in_degree[start] += 1
			self.in_degree[end] += 1
			self.out_degree[start] += 1
			self.out_degree[end] += 1

	def __check_for_path_circuit(self) -> bool:
		self.start_node = -1
		start_node_count = end_node_count = 0

		for node in range(self.n):
			if self.out_degree[node] - self.in_degree[node] > 1 or self.in_degree[node] - self.out_degree[node] > 1:
				return False

			if self.out_degree[node] - self.in_degree[node] == 1 and self.start_node == -1:
				self.start_node: int = node
				start_node_count += 1
			elif self.in_degree[node] - self.out_degree[node] == 1:
				end_node_count += 1

			if self.start_node == -1 and self.out_degree[node] > 0:
				self.start_node = node

		return start_node_count == end_node_count == 0 or start_node_count == end_node_count == 1

	def __dfs(self, node: int) -> None:
		while self.graph[node]:
			next_node: int = self.graph[node].pop()

			# Remove the reverse edge to avoid processing it again for undirected graph
			if not self.is_directed:
				self.graph[next_node].remove(node)

			self.__dfs(next_node)

		self.path_circuit.append(node)

	def find_path_circuit(self) -> List[int]:
		if not self.__check_for_path_circuit():
			return []

		self.__dfs(self.start_node)

		if len(self.path_circuit) == self.m + 1:
			return self.path_circuit[::-1]

		return []
```

## Complexity Analysis

- Time: $O(E)$
- Space: $O(V+E)$

## Application

- **Network Design:** Designing optimal routes for communication networks.
- **DNA Sequencing:** Assembling DNA sequences based on overlapping fragments.
- **Circuit Design:** Planning optimal paths for electrical circuits.
- **Computer Graphics:** Tracing paths in image segmentation or video processing.
- **Transportation Planning:** Finding optimal routes for transportation networks.