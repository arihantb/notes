---
author: Arihant Bedagkar
title: tarjans-algorithm
created on: 26-11-2023, 08:57 PM
tags:
  - graph
  - strongly_connected_components
  - bridges
  - articulation_points
---
## Problem Statement

Given a directed graph, find and output all the strongly connected components.

**Input:**
$n=7$
$edges=[[0,1],[1,3],[2,3],[3,0],[3,4],[4,5],[5,6],[6,4]]$

**Output:** $[[2],[0,1,3],[4,5,6]]$

**Explanation:** There are $3$ strongly connected components. The two bridges are $[[2,3],[3,4]]$. The two articulation points are $[3,4]$.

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

**Tarjan's Algorithm** is a graph algorithm used to find strongly connected components (SCCs) in a directed graph.

>*An SCC is a subgraph in which there is a directed path from every vertex to every other vertex.*

We can also use Tarjan's algorithm to find the bridges in a graph.

>*Bridges in a graph are those edges whose removal splits the component into two disconnected components.*

>*Articulation points in a graph are those vertices whose removal splits the component into two disconnected components.*

Also, it can be used to find the articulation points in a graph as well. Bridges are for edges, whereas articulation points are for nodes/vertices.

**Note:** SCCs are for only directed graphs, whereas bridges and articulation points can be for both directed as well as undirected graphs.

### How to find the strongly connected components?

<iframe width="560" height="315" src="https://www.youtube.com/embed/wUgWX0nc4NY?si=ijoRCXE3fb13lli4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In the algorithm, we maintain three lists:
- `current_time`: the time of a node when visited for the first time during DFS traversal.
- `lowest_time`: the earliest visiting time of a node and its adjacent nodes excluding the parent node.
- `on_stack`: to keep track of nodes that are part of the current DFS traversal path.

When performing DFS, encountering a node that is already on the stack implies the presence of a back edge in the graph.

>*A back edge is an edge that connects a node to one of its ancestors in the DFS tree.*

In the context of strongly connected components, **a back edge indicates the existence of a cycle**.

We perform the DFS traversal for all the unvisited nodes, because, a node can be the root of a strongly connected component. The first step in DFS traversal is to update the `current_time` and mark the node as visited. Then for all the adjacent nodes to this current node:
- If the adjacent node is not already visited, then, we perform the DFS on this adjacent node, and, update the `lowest_time` of the current node.
- If the adjacent node is already visited and is on the stack, then, we update the `lowest_time` for the current node, which is equal to the <u>minimum of <code>lowest_time</code></u> for all adjacent nodes.

### How to find the bridges?

<iframe width="560" height="315" src="https://www.youtube.com/embed/qrAub5z8FeA?si=910StwsDn55My4wH" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In the algorithm, we maintain two lists:
- `current_time`: the time of a node when visited for the first time during DFS traversal.
- `lowest_time`: the earliest visiting time of a node and its adjacent nodes excluding the parent node.

We start the DFS traversal from any given node, because, the bridge is independent of the nodes. The first step in DFS traversal is to update the `current_time` and mark the node as visited. Then for all the adjacent nodes to this current node:
- If the adjacent node is not already visited, then, we perform the DFS on this adjacent node, and, update the `lowest_time` of the current node. Then, we check if this adjacent node and the current node can form a bridge. If the `lowest_time` of the adjacent node is <u>greater than</u> the `current_time` of the current node, meaning, there no possible way to reach the current node from the adjacent node, then, the edge between these two nodes constitutes a bridge.
- If the adjacent node is already visited, then, we update the `lowest_time` for the current node, which is equal to the <u>minimum of <code>lowest_time</code></u> for all adjacent nodes.

**Note:** In the adjacent nodes, we don't consider the parent node of the current node.

### How to find the articulation points?

<iframe width="560" height="315" src="https://www.youtube.com/embed/j1QDfU21iZk?si=KBXW2bJ7XpvEqTZR" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In the algorithm, we maintain two lists and one counter:
- `current_time`: the time of a node when visited for the first time during DFS traversal.
- `lowest_time`: the earliest visiting time of a node and its adjacent nodes excluding the parent node and the already visited nodes.
- `child_nodes`: the count of child nodes for the given node.

We perform the DFS traversal for all the unvisited nodes, because, there is a possibility that when a node is considered as the root node, it could be the articulation point. The first step in DFS traversal is to update the `current_time` and mark the node as visited.
- If the node is not already visited then, we perform the DFS on this adjacent node, and, update the `lowest_time` of the current node. Then, we check if this adjacent node could be an articulation point. If the `lowest_time` of the adjacent node is <u>greater than or equal to</u> the `current_time` of the current node, meaning, there no possible way to reach the current node from the adjacent node, then, the edge between these two nodes constitutes a bridge. Also, we maintain the count of child components.
- If the adjacent node is already visited, then, we update the `lowest_time` for the current node, which is equal to the <u>minimum of <code>current_time</code></u> for all adjacent nodes.
- If the current node is the root node, i.e. the parent node is $-1$, and the `child_nodes` is greater than $1$, then this node is the articulation point.

**Note:** In the adjacent nodes, we don't consider the parent node of the current node and the already visited nodes.

## Code

```python
class TarjanAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)
        self.strongly_connected_components = []
        self.bridges = []
        self.articulation_points = [False] * n

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end in edges:
            self.graph[start].append(end)

    def __reset(self) -> None:
        self.visited = [False] * self.n
        self.on_stack = [False] * self.n
        self.current_time = [0] * self.n
        self.lowest_time = [0] * self.n
        self.visiting_time = 1

    def __strongly_connected_components_dfs(self, node: int, stack: List[int]) -> None:
        self.visited[node] = True
        self.current_time[node] = self.lowest_time[node] = self.visiting_time
        self.visiting_time += 1
        self.on_stack[node] = True
        stack.append(node)

        for neighbor in self.graph[node]:
            # Perform the DFS if not already visited
            if not self.visited[neighbor]:
                self.__strongly_connected_components_dfs(neighbor, stack)

                # Update the lowest_time post DFS
                self.lowest_time[node] = min(self.lowest_time[node], self.lowest_time[neighbor])
            # Update the lowest_time if already visited and the adjacent node is on stack
            elif self.on_stack[neighbor]:
                self.lowest_time[node] = min(self.lowest_time[node], self.lowest_time[neighbor])

        # Keeping track of the root of the strongly connected component
        root = -1
        strongly_connected_component = []

        # If the node is the root of the strongly connected component
        if self.lowest_time[node] == self.current_time[node]:
            # Add the node until it becomes equal to the root node
            while root != node:
                root = stack.pop()
                self.lowest_time[root] = self.current_time[node]
                self.on_stack[root] = False
                strongly_connected_component.append(root)

            self.strongly_connected_components.append(strongly_connected_component)

    def __bridge_dfs(self, node: int, parent: int) -> None:
        self.visited[node] = True
        self.current_time[node] = self.lowest_time[node] = self.visiting_time
        self.visiting_time += 1

        for neighbor in self.graph[node]:
            # We ignore the parent node from the list of adjacent nodes
            if neighbor != parent:
                # Perform the DFS if not already visited
                if not self.visited[neighbor]:
                    self.__bridge_dfs(neighbor, node)

                    # Update the lowest_time post DFS
                    self.lowest_time[node] = min(self.lowest_time[node], self.lowest_time[neighbor])

                    # Check for possibility of bridge post updating the lowest_time
                    if self.lowest_time[neighbor] > self.current_time[node]:
                        self.bridges.append([node, neighbor])
                # Update the lowest_time if already visited
                else:
                    self.lowest_time[node] = min(self.lowest_time[node], self.lowest_time[neighbor])

    def __articulation_point_dfs(self, node: int, parent: int) -> None:
        self.visited[node] = True
        self.current_time[node] = self.lowest_time[node] = self.visiting_time
        self.visiting_time += 1
        child_nodes = 0

        for neighbor in self.graph[node]:
            # We ignore the parent node from the list of adjacent nodes
            if neighbor != parent:
                # Perform the DFS if not already visited
                if not self.visited[neighbor]:
                    self.__articulation_point_dfs(neighbor, node)

                    # Update the lowest_time post DFS
                    self.lowest_time[node] = min(self.lowest_time[node], self.lowest_time[neighbor])

                    # Check for possibility of articulation point post updating the lowest_time
                    if self.lowest_time[neighbor] >= self.current_time[node] and parent != -1:
                        self.articulation_points[node] = True

                    # Increment the count of child nodes
                    child_nodes += 1
                # Update the lowest_time if already visited
                else:
                    self.lowest_time[node] = min(self.lowest_time[node], self.current_time[neighbor])

        # Check if the root has multiple child nodes
        if child_nodes > 1 and parent == -1:
            self.articulation_points[node] = True

    def find_strongly_connected_components(self) -> List[List[int]]:
        self.__reset()

        for node in range(self.n):
            if not self.visited[node]:
                self.__strongly_connected_components_dfs(node, [])

        return self.strongly_connected_components

    def find_bridges(self) -> List[List[int]]:
        self.__reset()

		for node in range(self.n):
			if not self.visited[node]:
		        self.__bridge_dfs(node, -1)

        return self.bridges

    def find_articulation_points(self) -> List[int]:
        self.__reset()

        for node in range(self.n):
            if not self.visited[node]:
                self.__articulation_point_dfs(node, -1)

        return [node for node in range(self.n) if self.articulation_points[node]]
```

## Complexity Analysis

- Time: $O(V+E)$
- Space: $O(V+E)$

## Application

- **Compiler Optimization**: Identifying strongly connected components in a program's call graph can lead to efficient code generation and optimization.
- **Network Analysis**: Identifying connected components in a network of interconnected nodes.