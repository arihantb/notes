---
author: Arihant Bedagkar
title: kosarajus-algorithm
created on: 27-11-2023, 11:52 PM
tags:
  - graph
  - strongly_connected_components
---
## Problem Statement

Given a directed graph, find and output all the strongly connected components.

**Input:**
$n=7$
$edges=[[0,1],[1,3],[2,3],[3,0],[3,4],[4,5],[5,6],[6,4]]$

**Output:** $[[2],[0,1,3],[4,5,6]]$

**Explanation:** There are $3$ strongly connected components.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	subgraph Component 1
		id3(2)
	end
	subgraph Component 2
		id1(0)
		id2(1)
		id4(3)
	end
	subgraph Component 3
		id5(4)
		id6(5)
		id7(6)
	end

	id1 --> id2
	id3 --> id4
	id4 --> id1
	id2 --> id4
	id4 --> id5
	id5 --> id6
	id6 --> id7
	id7 --> id5
```

## Introduction

**Kosaraju's Algorithm** is a two-pass algorithm used to find strongly connected components (SCCs) in a directed graph. The key intuition behind the algorithm lies in its ability to break down a complex graph into its fundamental building blocks, strongly connected components.

### How algorithm works?

<iframe width="560" height="315" src="https://www.youtube.com/embed/R6uoSjZ2imo?si=UY_YZhxomTfDGP2p" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### First Pass
1. DFS with Stack:
	- Perform a Depth-First Search (DFS) on the original graph while keeping track of the finishing times of each node.
	- During the DFS, push nodes onto a stack when they finish exploration (when there are no more outgoing edges).
2. Transpose the Graph:
	- Transpose the original graph by reversing the direction of all edges. The resulting graph is essentially the reverse of the original graph.

#### Second Pass
1. DFS on Transposed Graph:
	- Perform a DFS on the transposed graph, starting from the nodes with the highest finishing times (popped from the stack in the first pass).
	- This DFS identifies strongly connected components by exploring groups of nodes that can reach each other in the transposed graph.

#### Key Observations
- Finishing Times:
	- The nodes with the highest finishing times obtained in the first pass are part of the last DFS trees in the second pass.
	- These nodes correspond to the roots of the strongly connected components.
- Transposed Graph:
	- In the second pass, when the DFS explores a node in the transposed graph, it is effectively moving backward along an edge of the original graph.
	- This property allows the algorithm to identify strongly connected components, as it is exploring nodes that can reach each other in the original graph.

## Code

```python
class KosarajuAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)
        self.strongly_connected_components = []

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end in edges:
            self.graph[start].append(end)

    def __reset(self) -> None:
        self.visited = [False] * self.n
        self.stack = []

    def __first_pass_dfs(self, node: int) -> None:
        self.visited[node] = True

        for neighbor in self.graph[node]:
            if not self.visited[neighbor]:
                self.__first_pass_dfs(neighbor)

        self.stack.append(node)

    def __second_pass_dfs(self, node: int, component: List[int]) -> List[int]:
        self.visited[node] = True
        component.append(node)

        for neighbor in self.graph[node]:
            if not self.visited[neighbor]:
                self.__second_pass_dfs(neighbor, component)

        return component

    def find_strongly_connected_components(self) -> List[List[int]]:
        self.__reset()

		# Fill in the stack in order of their visiting time
        for node in range(self.n):
            if not self.visited[node]:
                self.__first_pass_dfs(node)

        transposed_graph = defaultdict(list)

        # Transpose the graph
        for node in self.graph:
            self.visited[node] = False

            for neighbor in self.graph[node]:
                transposed_graph[neighbor].append(node)

        self.graph = transposed_graph

		# Perform DFS in the order of stack
        while self.stack:
            node = self.stack.pop()

            if not self.visited[node]:
                strongly_connected_component = self.__second_pass_dfs(node, [])
self.strongly_connected_components.append(strongly_connected_component)

        return self.strongly_connected_components
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V+E)$

## Application

- **Compiler Optimization:** Identifying code blocks with interdependencies.
- **Network Analysis:** Identifying strongly connected components in a network.
- **Image Processing:** Identifying regions of connected pixels in an image.