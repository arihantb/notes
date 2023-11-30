---
author: Arihant Bedagkar
title: eventual-safe-states
created on: 28-11-2023, 06:32 PM
tags:
  - graph
  - depth_first_search
  - breadth_first_search
  - cycle_detection
  - safe_states
---
## Problem Statement

Given a directed graph, the task is to identify the vertices that are part of **eventual safe states**.

>*An eventual safe state is a state where, no matter what choices are made, the system will eventually reach a point where no outgoing edges exist.*

**Input:**
$n=8$
$edges=[[0,1],[0,2],[1,2],[1,3],[2,5],[3,0],[4,5],[7,1]]$

**Output:** $[2,4,5,6]$

**Explanation:** If we start from any node except $2$, $4$, $5$ and $6$, we will end up in a cycle.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TB
	id1(0)
	id2(1)
	id3(2)
	id4(3)
	id5(4)
	id6(5)
	id7(6)
	id8(7)

	id1 --> id2
	id1 --> id3
	id2 --> id3
	id2 --> id4
	id3 --> id6
	id4 --> id1
	id5 --> id6
	id8 --> id2
```

## Introduction

Concepts:
- **Terminal Node:** A terminal node refers to a vertex in the directed graph that has no outgoing edges. In other words, it is a node with an out-degree of $0$. Terminal nodes are considered **safe** because, regardless of the choices made at each step, there are no further transitions from these nodes.
- **Safe Node:** A safe node is a vertex in the graph that is guaranteed to be part of an eventual safe state. A node is considered safe if, no matter what choices are made in the subsequent steps, the system will eventually reach a point where there are no outgoing edges from that node.

### DFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/uRbJ1OF9aYM?si=dzh234IrcLv_qmZA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

We run DFS traversal for each of the node, this is because, the graph could be disconnected.
Once, the DFS traversal is complete, we check if we encountered a cycle. If yes, then this is not a safe node, otherwise it is a safe node.

For cycle detection, we will use same algorithm used here, [[Cycle Detection (Directed Graph)]].

### BFS

<iframe width="560" height="315" src="https://www.youtube.com/embed/2gtg3VsDGyc?si=lKD2XiUdkYi9Cq7V" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

We transpose the graph, i.e. reverse all the edges and process the nodes whose in-degree is $0$.
Remove these nodes from queue and update the in-degree of the adjacent nodes.

## Code

```python
class SafeStates:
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

	def __reset(self) -> None:
		self.safe_states = [False] * self.n

	def __dfs(self, node: int) -> bool:
		self.visited[node] = 2

		for neighbor in self.graph[node]:
			if not self.visited[neighbor]:
				if self.__dfs(neighbor):
					return True
			elif self.visited[neighbor] == 2:
				return True

		self.visited[node] = 1

		# Mark the node as safe post DFS
		self.safe_states[node] = True
		return False

	def __transpose_graph(self) -> None:
		transposed_graph = defaultdict(list)

        # Transpose the graph
        for node in self.graph:
            self.visited[node] = False

            for neighbor in self.graph[node]:
                transposed_graph[neighbor].append(node)
                self.in_degree[node] += 1

        self.graph = transposed_graph

	def find_safe_states_dfs(self) -> List[int]:
		self.__reset()

		for node in range(self.n):
			if not self.visited[node]:
				self.__dfs(node)

		# Doing like this to get safe states in ascending order in linear time
		return [node for node in range(self.n) if self.safe_states[node]]

	def find_safe_states_bfs(self) -> List[int]:
		self.__reset()

        self.__transpose_graph()
    
        # Push the nodes with in degree 0 initially
        queue = deque([node for node in range(self.n) if not self.in_degree[node]])

        while queue:
            node = queue.popleft()
            self.safe_states[node] = True

            for neighbor in self.graph[node]:
                self.in_degree[neighbor] -= 1

                # If the in degree of the node becomes 0, push it onto the queue
                if not self.in_degree[neighbor]:
                    queue.append(neighbor)

		# Doing like this to get safe states in ascending order in linear time
        return [node for node in range(self.n) if self.safe_states[node]]
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V)$

## Application

- **System Stability:** Ensuring that certain states in a system will not lead to undesirable outcomes.
- **Resource Management:** Determining safe states in resource allocation graphs to avoid deadlock.
- **Process Termination:** Identifying processes that can be terminated safely in a dependency graph.
- **Workflow Planning:** Ensuring safe states in task scheduling to prevent infinite loops.