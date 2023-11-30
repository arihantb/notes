---
author: Arihant Bedagkar
title: bellman-ford-algorithm
created on: 29-11-2023, 08:09 PM
tags:
  - graph
  - directed_graph
  - shortest_distance
  - single_source_shortest_path
---
## Problem Statement

Given a negative-weighted directed graph, find the shortest distance from $src$ vertex to all other vertices in the graph.

**Input:**
$n=6$
$src=0$
$edges=[[0,1,5],[1,2,-2],[1,5,-3],[2,4,3],[3,2,6],[3,4,-2],[5,3,1]]$

**Output:** $[0,5,3,3,1,2]$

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

	id1 --5--> id2
	id2 --"-2"--> id3
	id2 --"-3"--> id6
	id3 --3--> id5
	id4 --6--> id3
	id4 --"-2"--> id5
	id6 --1--> id4
```

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/0vVofAhAYjc?si=Hll38dfJn2wpbOeT" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Bellman-Ford Algorithm** is an algorithm for finding the shortest distance between two nodes in a graph, especially for negative edge-weighted graphs. The algorithm guarantees the shortest path from a source node to all other nodes in the graph.

Bellman-Ford Algorithm works for graphs with negative edge weights or negative edge weight cycles (but for negative cycles, the distance will keep on decreasing).

### How does it work?

1. **Initialization:** Initialize the distance from the source to all other vertices as infinity and the distance from the source to itself as zero. Maintain an array to store the predecessor (parent) of each vertex.
2. **Relaxation:** Iterate through all edges for a total of $V-1$ times. For each edge ($u,v)$ with weight $w$, check if the distance from the source to $u$ plus $w$ is less than the current distance to $v$. If true, update the distance to $v$ and set the predecessor of $v$ to $u$.
3. **Detection of Negative Cycles:** After $V−1$ iterations, if there is still a vertex whose distance can be further reduced, it indicates the presence of a negative cycle in the graph.
4. **Path Reconstruction (Optional):** If you need to reconstruct the shortest paths, you can follow the predecessor pointers from the destination back to the source.

## Code

```python
class BellmanFordAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.edges = edges
        self.parent = list(range(self.n))
        self.distance = [inf] * self.n

	def __negative_edge_cycle_detection(self) -> bool:
		for node, neighbor, weight in self.edges:
            if self.distance[node] + weight < self.distance[neighbor]:
                return True

		return False

    def shortest_distance(self, src: int) -> List[int]:
        self.distance[src] = 0

        for _ in range(self.n - 1):
            for node, neighbor, weight in self.edges:
                if self.distance[node] + weight < self.distance[neighbor]:
                    self.parent[neighbor] = node
                    self.distance[neighbor] = self.distance[node] + weight

        if self.__negative_edge_cycle_detection():
	        print('Negative edge cycle detected')
	        return []

        return self.distance

    def print_shortest_path(self, src: int, dest: int) -> List[int]:
        # Generate the parent list for this src node
        self.shortest_distance(src)

		# Destination unreachable
        if self.distance[dest] == inf:
            return []

        shortest_path = []
        node = dest

        while self.parent[node] != node:
            shortest_path.append(node)
            node = self.parent[node]

        return [src] + shortest_path[::-1]
```

## Complexity Analysis

- Time: $O(E*V)$
- Space: $O(V)$

## Application

- **Arbitrage Detection in Financial Markets:** In finance, Bellman-Ford can be used to detect arbitrage opportunities by finding negative cycles in a graph representing currency exchange rates.
- **Traffic Engineering:** In transportation networks, Bellman-Ford can be employed for traffic engineering to determine the most efficient routes, considering factors like travel time or congestion.
- **Flight Itinerary Planning:** Bellman-Ford can assist in planning flight itineraries, optimizing routes and layovers based on factors like flight duration and costs.