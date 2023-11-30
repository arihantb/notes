---
author: Arihant Bedagkar
title: bipartite-graph
created on: 28-11-2023, 09:51 PM
tags:
  - graph
  - bipartite
  - breadth_first_search
  - depth_first_search
---
## Problem Statement

Given an undirected graph, determine if it is bipartite.

>*A bipartite graph is a graph whose vertices can be divided into two disjoint sets such that no two vertices in the same set are adjacent.*

**Input:**
$n=9$
$edges=[[0,1],[1,2],[2,3],[3,4],[3,7],[4,5],[5,6],[6,1],[7,8]]$

**Output:** $true$

**Explanation:** The graph can be colored as following such that no two adjacent vertices have same color. Hence, it is a bipartite graph.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	classDef r stroke:#f00
	classDef g stroke:#0f0

	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)
	id6(5)
	id7(6)
	id8(7)
	id9(8)

	id1:::r --- id2
	id2:::g --- id3
	id3:::r --- id4
	id4:::g --- id5
	id4:::r --- id8
	id5:::r --- id6
	id6:::g --- id7
	id7:::r --- id2
	id8:::r --- id9:::g
```

## Introduction

We can use [[Graph Coloring]] technique to identify if a graph is Bipartite.

In the context of identifying bipartite graphs, we can use a 2-coloring approach, where we aim to color the vertices with two colors (commonly denoted as $0$ and $1$) in a way that no adjacent vertices share the same color. Here's how the process works:

1. **Start with an Uncolored Graph:** Initially, all vertices are uncolored.
2. **Choose a Starting Vertex:** Choose any uncolored vertex as the starting point.
3. **Color the Starting Vertex:** Assign color $0$ to the starting vertex.
4. **Color Adjacent Vertices:** For each uncolored neighbor of the current vertex, assign the opposite color. If the current vertex is colored $0$, assign color $1$ to its neighbors, and vice versa.
5. **Repeat the Process:** Repeat steps $3$ and $4$ for all uncolored vertices in the graph, considering connected components if the graph is not fully connected.
6. **Check for Contradictions:** During the coloring process, if at any point we encounter a vertex that has already been colored, ensure that its color is consistent with the color we are trying to assign. If a contradiction is found (i.e., a vertex has conflicting colors), the graph is not bipartite.
7. **Graph is Bipartite:** If all vertices are successfully colored without contradictions, the graph is bipartite.

### BFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/-vu34sct1g8?si=GUycRopFfLOS0C8Z" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

### DFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/KG5YFfR0j8A?si=VQKx9fC0tZOaKtq1" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## Code

```python
class BipartiteGraph:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)

        self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end in edges:
            self.graph[start].append(end)
            self.graph[end].append(start)

    def __reset(self) -> None:
        self.color = [-1] * self.n

    def __dfs(self, node: int) -> None:
        for neighbor in self.graph[node]:
            if self.color[neighbor] == -1:
                self.color[neighbor] = not self.color[node]

				# If contradiction, return immediately
                if not self.__dfs(neighbor):
                    return False
            elif self.color[neighbor] == self.color[node]:
                return False

        return True

	def __bfs(self, node: int) -> bool:
		queue = deque([node])
        self.color[node] = 0

        while queue:
            node = queue.popleft()

            for neighbor in self.graph[node]:
                if self.color[neighbor] == -1:
                    self.color[neighbor] = not self.color[node]
                    queue.append(neighbor)
                elif self.color[neighbor] == self.color[node]:
                    return False

        return True

    def is_bipartite_dfs(self) -> bool:
        self.__reset()

		# Components can be disconnected
		for node in range(self.n):
			if self.color[node] == -1 and not self.__dfs(node):
				return False

		return True

    def is_bipartite_bfs(self) -> bool:
        self.__reset()

		# Components can be disconnected
		for node in range(self.n):
			if self.color[node] == -1 and not self.__bfs(node):
				return False

		return True
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V)$

## Application

- **Network Design:** Bipartite graphs can represent compatibility relationships between two different types of entities in network design.
- **Scheduling:** In job scheduling problems, bipartite graphs can model tasks and resources, ensuring that incompatible tasks are not scheduled simultaneously.
- **Circuit Design:** In electronic circuit design, bipartite graphs can represent connections between components, ensuring that certain components do not connect directly.
- **Matching Problems:** Bipartite graphs are used in matching problems where the goal is to find a maximum cardinality matching.