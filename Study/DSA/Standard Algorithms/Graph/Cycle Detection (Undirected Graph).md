---
author: Arihant Bedagkar
title: cycle-detection-undirected-graph
created on: 28-11-2023, 04:01 PM
tags:
  - graph
  - cycle_detection
  - breadth_first_search
  - depth_first_search
  - undirected_graph
---
## Problem Statement

Given an undirected graph, find if there exists a cycle.

**Input:**
$n=4$
$edges=[[0,1],[0,2],[1,2],[2,3],[3,0]]$

**Output:** $true$

**Explanation:** There are $3$ cycles in the given graph.
- $0\rightarrow1\rightarrow2\rightarrow3\rightarrow0$
- $0\rightarrow2\rightarrow3\rightarrow0$
- $0\rightarrow1\rightarrow2\rightarrow0$

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)

	id1 --- id2
	id1 --- id3
	id2 --- id3
	id3 --- id4
	id4 --- id1
```

## Introduction

The cycle can be detected in a graph either by DFS or BFS traversal. The graph can be disconnected and if any of the disconnected component has a cycle, then the graph is said to contain a cycle.

### BFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/BPlrALf1LDU?si=ru8Vj7HjdyPC1CBZ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Start from any node, keep traversing breadth-first, if we encounter any node which is already visited and is not the parent node of the current node, indicates the presence of a cycle in the graph.

### DFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/zQ3zgFypzX4?si=Elfy1jAfMFhVDCgr" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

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

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end in edges:
            self.graph[start].append(end)
            self.graph[end].append(start)

    def __reset(self) -> None:
        self.visited = [False] * self.n

    def __dfs(self, node: int, parent: int) -> bool:
        self.visited[node] = True

        for neighbor in self.graph[node]:
            if not self.visited[neighbor]:
	            # If cycle detected, immediately return True
                if self.__dfs(neighbor, node):
                    return True
            # If node is already visited and is not equal to parent node, then there is a cycle
            elif neighbor != parent:
                return True

        return False

    def __bfs(self, node: int) -> bool:
        self.visited[node] = True
        queue = deque([(node, -1)])

        while queue:
            node, parent = queue.popleft()

            for neighbor in self.graph[node]:
                if not self.visited[neighbor]:
                    queue.append((neighbor, node))
                    self.visited[neighbor] = True
                # If node is already visited and is not equal to parent node, then there is a cycle
                elif neighbor != parent:
                    return True

        return False

    def check_cycle_dfs(self) -> bool:
        self.__reset()

        for node in range(self.n):
	        # Immediately return True, if cycle detected
            if not self.visited[node] and self.__dfs(node, -1):
                return True

        return False

    def check_cycle_bfs(self) -> bool:
        self.__reset()

        for node in range(self.n):
	        # Immediately return True, if cycle detected
            if not self.visited[node] and self.__bfs(node):
                return True

        return False
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V)$

## Application

- **Compiler Optimization:** Detecting loops in code during compilation.
- **Networking:** Identifying and preventing routing loops.
- **Deadlock Detection:** Detecting cycles in resource allocation graphs to prevent deadlocks.
- **Data Validation:** Ensuring data integrity by avoiding circular dependencies.