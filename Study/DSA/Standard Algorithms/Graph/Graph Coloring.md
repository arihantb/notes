---
author: Arihant Bedagkar
title: graph-coloring
created on: 29-11-2023, 11:50 AM
tags:
  - graph
  - coloring
  - breadth_first_search
  - depth_first_search
  - chromatic_number
---
## Problem Statement

Given an undirected graph, the task is to assign colors to the vertices in such a way that no two adjacent vertices have the same color. Find if the graph can be colored using at most $m$ colors.

**Input:**
$n=5$
$m=4$
$edges=[[0,1],[0,2],[0,3],[1,2],[1,3],[2,3],[3,4]]$

**Output:** $true$

**Explanation:** The graph requires a minimum of $4$ colors so that no two adjacent vertices have the same color.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	classDef r stroke:#f00
	classDef g stroke:#0f0
	classDef b stroke:#00f
	classDef y stroke:#ff0

	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)

	id1:::r --- id2 & id3 & id4
	id2:::g --- id3 & id4
	id3:::b --- id4
	id4:::y --- id5:::r
```

## Introduction

**Graph Coloring** is a fundamental problem in graph theory where the goal is to assign colors to the vertices of a graph in such a way that no two adjacent vertices share the same color.

>*The minimum number of colors required to color a graph without adjacent vertices having the same color is known as the chromatic number.*

The problem of finding the chromatic number of an arbitrary graph is known to be **NP-Complete**.

A concrete counterexample is the [Petersen's Graph](https://en.wikipedia.org/wiki/Petersen_graph). The greedy algorithm computes the chromatic number as $4$, regardless of where we start, but the graph's chromatic number is $3$.

![Petersen's Graph](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/Petersen1_tiny.svg/300px-Petersen1_tiny.svg.png)

The [Petersen's Graph](https://en.wikipedia.org/wiki/Petersen_graph) is a classical counterexample for many greedy attempts at graph problems, and also for conjectures in graph theory.

There is no known polynomial-time algorithm to find the chromatic number of an arbitrary graph. We can only identify if the graph can be colored using at most $m$ colors.

## Code

```python
class GraphColoring:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)
        self.color = [-1] * self.n

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end in edges:
            self.graph[start].append(end)
            self.graph[end].append(start)

    def __is_safe(self, node: int, color: int) -> bool:
        for neighbor in self.graph[node]:
            if self.color[neighbor] == color:
                return False

        return True

    def __backtrack(self, node: int, m: int) -> None:
        if not self.graph[node]:
            return True

        for color in range(m):
            if self.__is_safe(node, color):
                self.color[node] = color
                
                if self.__backtrack(node + 1, m):
                    return True

                self.color[node] = -1

        return False

    def color_graph(self, m: int) -> bool:
		# Components can be disconnected
        for node in range(self.n):
            if self.color[node] == -1:
                if not self.__backtrack(node, m):
                    return False

        return True
```

## Complexity Analysis

- Time: $O(m^V)$
- Space: $O(V)$

## Application

- **Register Allocation:** In compiler design, graph coloring is used for register allocation in computer programs.
- **Scheduling:** In job scheduling problems, graph coloring can be applied to schedule tasks without conflicts.
- **Map Coloring:** In cartography, graph coloring is used to color regions of a map in such a way that no two adjacent regions have the same color.
- **Frequency Assignment:** In wireless communication, graph coloring is used for frequency assignment to avoid interference.