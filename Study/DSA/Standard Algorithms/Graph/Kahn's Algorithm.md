---
author: Arihant Bedagkar
title: kahns-algorithm
created on: 28-11-2023, 01:36 PM
tags:
  - graph
  - topological_sort
  - cycle_detection
  - breadth_first_search
  - depth_first_search
---
## Problem Statement

Given a directed acyclic graph (DAG), the task is to perform a topological sorting of its vertices.

>*Topological sorting is a linear ordering of vertices such that for every directed edge u-v, vertex u comes before v in the ordering.*

**Input:**
$n=7$
$edges=[[0,1],[1,2],[1,4],[2,3],[2,5],[3,4],[3,6],[5,6]]$

**Output:** $[0,1,2,3,5,4,6]$

**Explanation:** There are many topological sorts for the given graph. This is another answer, $[0,1,2,5,3,6,4]$.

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

	id1 --> id2
	id2 --> id3
	id2 --> id5
	id3 --> id4
	id3 --> id6
	id4 --> id5
	id4 --> id7
	id6 --> id7
```

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/cIBFEhD77b4?si=YBQweuVBmSKiH_2I" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/73sneFXuTEg?si=gCaacGpr8UeyWG9c" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Note:** Topological Sorting for a graph is not possible if the graph is not a DAG.

**Kahn's Algorithm** is used to find the topological ordering of the vertices. It can be implemented using DFS or BFS traversal.
- If implemented using DFS traversal, then we need to maintain a list of visited nodes.
- If implemented using BFS traversal, then we need to maintain a list of in-degree of the nodes and processes those nodes from the queue which have in-degree $=0$.

### Cycle Detection

<iframe width="560" height="315" src="https://www.youtube.com/embed/iTBaI90lpDQ?si=PLfGVKPkf05aD0np" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

It can also be used to detect a cycle in a graph.
- **DFS:** We maintain a list of visited nodes. The list contains three values:
	- $0$: indicating that the node has not been visited yet.
	- $1$: indicating that the node is already visited but is not in the path of the current DFS traversal.
	- $2$: indicating that the node is already visited and is in the path of the current DFS traversal.
	So, when we encounter a node whose visited value is $2$, indicates a cycle in the graph.
- **BFS:** If after processing all the nodes with in-degree $0$, there are still some nodes left to be processed or if the topological sort list doesn't contain all the nodes, indicates a cycle in the graph.

## Code

```python
class KahnAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)

        # Used only for BFS
        self.in_degree = [0] * n

        # Used only for DFS
        self.visited = [0] * n

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end in edges:
            self.graph[start].append(end)
            self.in_degree[end] += 1

    def __reset(self) -> None:
        self.topological_sort = []

    def __dfs(self, node) -> None:
        # Mark as visited and in the current path
        self.visited[node] = 2

        for neighbor in self.graph[node]:
            if not self.visited[neighbor]:
                if self.__dfs(neighbor):
	                return True
            # Node is in the current DFS path, indicating a cycle
            elif self.visited[neighbor] == 2:
                return True

        # Post DFS, append the node
        self.topological_sort.append(node)

        # Mark as visited and not in the current path
        self.visited[node] = 1
        return False

    def find_topological_sort_dfs(self) -> List[int]:
        self.__reset()

        for node in range(self.n):
            if not self.visited[node]:
                if self.__dfs(node):
	                print('Cycle detected')
		            return []

        return self.topological_sort[::-1]

    def find_topological_sort_bfs(self) -> List[int]:
        self.__reset()

        # Push the nodes with in degree 0 initially
        queue = deque([node for node in range(self.n) if not self.in_degree[node]])

        while queue:
            node = queue.popleft()
            self.topological_sort.append(node)

            for neighbor in self.graph[node]:
                self.in_degree[neighbor] -= 1

                # If the in degree of the node becomes 0, push it onto the queue
                if not self.in_degree[neighbor]:
                    queue.append(neighbor)

        if len(self.topological_sort) != self.n:
            print('Cycle detected')
            return []

        return self.topological_sort
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V)$

## Application

- **Task Scheduling:** Determining the order of tasks to be executed given their dependencies.
- **Build Systems:** Resolving build dependencies in software projects.
- **Course Scheduling:** Planning the sequence of courses based on prerequisites in educational systems.