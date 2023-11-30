---
author: Arihant Bedagkar
title: cycle-detection-directed-graph
created on: 28-11-2023, 04:01 PM
tags:
  - graph
  - cycle_detection
  - breadth_first_search
  - depth_first_search
  - directed_graph
---
## Problem Statement

Given a directed graph, find if there exists a cycle.

**Input:**
$n=4$
$edges=[[0,1],[0,2],[1,2],[2,3],[3,0]]$

**Output:** $true$

**Explanation:** There are $2$ cycles in the given graph.
- $0\rightarrow1\rightarrow2\rightarrow3\rightarrow0$
- $0\rightarrow2\rightarrow3\rightarrow0$

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)

	id1 --> id2
	id1 --> id3
	id2 --> id3
	id3 --> id4
	id4 --> id1
```

## Introduction

The cycle can be detected in a graph either by DFS or BFS traversal. The graph can be disconnected and if any of the disconnected component has a cycle, then the graph is said to contain a cycle.

### BFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/iTBaI90lpDQ?si=KVeDotGZT5I7hnJK" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Start from any node whose in-degree is $0$, keep traversing breadth-first, and keep a count of nodes visited, if after traversal, the count of nodes is not equal to the total number of nodes, indicates a presence of cycle.

### DFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/9twcmtQj4DU?si=owMQes7OvRbCxWqM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Start from any node, keep traversing depth-first mark the nodes as visited. This marking of visited can contain three values:
- $0$: indicating that the node has not been visited yet.
- $1$: indicating that the node has been visited already but is not in the path of the current DFS traversal.
- $2$: indicating that the node has been visited already and is in the path of the current DFS traversal.
If we encounter any such node during DFS traversal whose visited value is $2$, indicates a presence of cycle in the graph.

## Code

```python
class CycleDetection:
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

    def __dfs(self, node: int) -> bool:
        self.visited[node] = 2

        for neighbor in self.graph[node]:
            if not self.visited[neighbor]:
                # If cycle detected, immediately return True
                if self.__dfs(neighbor):
                    return True
            # If node is already visited and is in the current path of DFS traversal, then there is a cycle
            elif self.visited[neighbor] == 2:
                return True

        self.visited[node] = 1
        return False

    def check_cycle_dfs(self) -> bool:
        for node in range(self.n):
            # Immediately return True, if cycle detected
            if not self.visited[node] and self.__dfs(node):
                return True

        return False

    def check_cycle_bfs(self) -> bool:
        queue = deque([node for node in range(self.n) if not self.in_degree[node]])
        nodes_visited = 0

        while queue:
            node = queue.popleft()
            nodes_visited += 1

            for neighbor in self.graph[node]:
                self.in_degree[neighbor] -= 1

                # If the in degree of the node becomes 0, push it onto the queue
                if not self.in_degree[neighbor]:
                    queue.append(neighbor)

        return nodes_visited != self.n
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V)$

## Application

- **Compiler Optimization:** Detecting loops in code during compilation.
- **Networking:** Identifying and preventing routing loops.
- **Deadlock Detection:** Detecting cycles in resource allocation graphs to prevent deadlocks.
- **Data Validation:** Ensuring data integrity by avoiding circular dependencies.