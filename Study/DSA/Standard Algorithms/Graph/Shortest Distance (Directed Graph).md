---
author: Arihant Bedagkar
title: shortest-distance-directed-graph
created on: 29-11-2023, 02:58 PM
tags:
  - graph
  - directed_graph
  - shortest_distance
  - topological_sort
---
## Problem Statement

Given a weighted directed acyclic graph, find the shortest distance from $src$ vertex to all other vertices in the graph.

**Input:**
$n=7$
$src=6$
$edges=[[0,1,2],[1,3,1],[2,3,3],[4,0,3],[4,2,1],[5,4,1],[6,4,2],[6,5,3]]$

**Output:** $[5,7,3,6,2,3,0]$

**Explanation:** Following is the graph.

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

	id1 --2--> id2
	id2 --1--> id4
	id3 --3--> id4
	id5 --3--> id1
	id5 --1--> id3
	id6 --1--> id5
	id7 --2--> id5
	id7 --3--> id6
```

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/ZUFQfFaU-8U?si=OCidwh8OAlwyyQEu" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

1. Find the topological sort of the DAG. This can be done using DFS or BFS traversal.
2. For each node in the topological order, relax the edge weights.

## Code

```python
class ShortestDistance:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)

        # Used only for BFS
        self.in_degree = [0] * self.n

        # Used only for DFS
        self.visited = [False] * self.n

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end, weight in edges:
            self.graph[start].append((end, weight))
            self.in_degree[end] += 1

    def __reset(self) -> None:
        self.topological_sort = []
        self.distance = [inf] * self.n

    def __topological_sort_dfs(self, node: int) -> None:
        self.visited[node] = True

        for neighbor, _ in self.graph[node]:
            if not self.visited[neighbor]:
                self.__topological_sort_dfs(neighbor)

        self.topological_sort.append(node)

    def __shortest_distance(self) -> List[int]:
        while self.topological_sort:
            node = self.topological_sort.pop()

            for neighbor, weight in self.graph[node]:
                # Relax the edge weights
                self.distance[neighbor] = min(self.distance[neighbor], self.distance[node] + weight)

        return self.distance

    def shortest_distance_dfs(self, src: int) -> List[int]:
        self.__reset()
        self.distance[src] = 0

        for node in range(self.n):
            if not self.visited[node]:
                self.__topological_sort_dfs(node)

        return self.__shortest_distance()

    def shortest_distance_bfs(self, src: int) -> List[int]:
        self.__reset()
        self.distance[src] = 0
        queue = deque([node for node in range(self.n) if not self.in_degree[node]])

        while queue:
            node = queue.popleft()
            self.topological_sort.append(node)

            for neighbor, _ in self.graph[node]:
                self.in_degree[neighbor] -= 1

                if not self.in_degree[neighbor]:
                    queue.append(neighbor)

        self.topological_sort.reverse()
        return self.__shortest_distance()
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V)$