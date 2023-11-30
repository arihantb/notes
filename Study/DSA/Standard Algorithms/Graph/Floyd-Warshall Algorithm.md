---
author: Arihant Bedagkar
title: floyd-warshall-algorithm
created on: 29-11-2023, 09:58 PM
tags:
  - graph
  - directed_graph
  - shortest_distance
  - all_pair_shortest_path
---
## Problem Statement

Given a weighted directed graph, find the shortest distance between all the pairs of vertices in the graph.

**Input:**
$n=4$
$edges=[[0,1,2],[1,0,1],[1,2,3],[3,0,3],[3,1,5],[3,2,4]]$

**Output:** $[[0,2,5,inf],[1,0,3,inf],[inf,inf,0,inf],[3,5,4,0]]$

**Explanation:** Following is the graph.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1(0)
	id2(1)
	id3(2)
	id4(3)

	id1 --2--> id2
	id2 --1--> id1
	id2 --3--> id3
	id4 --3--> id1
	id4 --5--> id2
	id4 --4--> id3
```

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/YbY8cVwWAvw?si=hq5ujWnheO3SxioQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Floyd-Warshall Algorithm** is a dynamic programming technique used for finding the shortest paths between all pairs of vertices in a weighted graph. Like Bellman-Ford algorithm, the Floyd-Warshall algorithm works with graphs that may contain negative weight edges, as long as there are no negative cycles.

### How to detect negative cycles?

If the distance from $u$ to $u$ comes out to be negative, then, there exists a cycle.

## Code

```python
class FloydWarshallAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.child = [[-1] * self.n for _ in range(self.n)]
        self.distance = [[inf] * self.n for _ in range(self.n)]

		self.__init_distance(edges)

	def __init_distance(self, edges: List[List[int]]) -> None:
        for i in range(self.n):
            self.distance[i][i] = 0

        for start, end, weight in edges:
            self.distance[start][end] = weight
            self.child[start][end] = end

	def __negative_edge_cycle_detection(self) -> bool:
		for i in range(self.n):
            if self.distance[i][i] < 0:
                return True

		return False

    def shortest_distance(self) -> List[List[int]]:
        for k in range(self.n):
            for i in range(self.n):
                for j in range(self.n):
                    if self.distance[i][k] == inf or self.distance[k][j] == inf:
                        continue

                    if self.distance[i][k] + self.distance[k][j] < self.distance[i][j]:
                        self.child[i][j] = self.child[i][k]
                        self.distance[i][j] = self.distance[i][k] + self.distance[k][j]

		if self.__negative_edge_cycle_detection():
			print('Negative edge cycle detected')
			return []

        return self.distance

    def print_shortest_path(self, src: int, dest: int) -> List[int]:
        # Generate the child list for entire graph
        self.shortest_distance()

		# Destination unreachable
        if self.distance[src][dest] == inf:
            return []

        shortest_path = [src]
        node = src

        while node != dest:
            node = self.child[node][dest]
            shortest_path.append(node)

        return shortest_path
```

## Complexity Analysis

- Time: $O(V^3)$
- Space: $O(V^2)$

## Application

- **Network Routing:** The Floyd-Warshall algorithm is widely used in computer networking to find the shortest paths between all pairs of nodes in a network. This is crucial for efficient data packet routing and minimizing delays in communication.
- **Traffic Engineering:** In transportation systems, particularly in urban planning and traffic management, the algorithm helps optimize traffic flow by determining the most efficient routes between different locations, reducing congestion and travel times.
- **Robotics and Path Planning:** The algorithm is applied in robotics for path planning, ensuring that robots navigate through an environment using the shortest paths. This is essential for optimizing movement and resource utilization in autonomous systems.
- **Geographic Information Systems (GIS):** GIS applications leverage the Floyd-Warshall algorithm to calculate optimal routes on road networks, making it valuable in mapping, route planning, and location-based services. It aids in finding the shortest paths between geographic locations.
- **Game Development - Pathfinding:** In game development, the Floyd-Warshall algorithm is used for pathfinding, helping characters and entities navigate game environments efficiently. It ensures that game elements take optimal routes while considering obstacles and terrain features.