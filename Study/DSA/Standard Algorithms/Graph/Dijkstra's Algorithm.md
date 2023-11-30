---
author: Arihant Bedagkar
title: dijkstras-algorithm
created on: 29-11-2023, 02:58 PM
tags:
  - graph
  - undirected_graph
  - shortest_distance
  - single_source_shortest_path
---
## Problem Statement

Given a weighted undirected graph, find the shortest distance from $src$ vertex to all other vertices in the graph.

**Input:**
$n=7$
$src=6$
$edges=[[0,1,2],[1,3,1],[2,3,3],[4,0,3],[4,2,1],[5,4,1],[6,4,2],[6,5,3]]$

**Output:** $[5,7,3,6,2,3,0]$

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
	id7(6)

	id1 --2--- id2
	id2 --1--- id4
	id3 --3--- id4
	id5 --3--- id1
	id5 --1--- id3
	id6 --1--- id5
	id7 --2--- id5
	id7 --3--- id6
```

## Introduction

**Dijkstra's Algorithm** is a widely used algorithm for finding the shortest distance between two nodes in a graph, especially for non-negative edge-weighted graphs. The algorithm guarantees the shortest path from a source node to all other nodes in the graph.

Dijkstra's Algorithm doesn't work for graphs with negative edge weights or negative edge weight cycles, because, it uses a min-heap to get the node with the smallest distance. If we store the negative weight in the min-heap, we will keep on minimizing the distances and the algorithm will infinitely.

### How does it work?

1. **Initialization:** Initialize the distance from the source to all other vertices as infinity and the distance from the source to itself as zero. Use a priority queue (min-heap) to maintain the vertices with their current distances.
2. **Relaxation:** Repeat the following steps until the priority queue is not empty:
    - Extract the vertex with the minimum distance from the priority queue (let's call it $u$).
    - For each neighbor $v$ of $u$, calculate the total distance from the source to $v$ through $u$. If this distance is less than the current distance to $v$, update the distance to $v$ in the priority queue.
3. **Path Reconstruction (Optional):** If you need to reconstruct the shortest paths, maintain an array to store the predecessor (parent) of each vertex during the relaxation step. Once the distances are finalized, follow the predecessor pointers from the destination back to the source to reconstruct the shortest paths.
4. **Termination:** The algorithm terminates when the priority queue is empty or when the destination vertex is reached.

### Using Priority Queue

<iframe width="560" height="315" src="https://www.youtube.com/embed/V6H1qAeB-l4?si=fLxQLbT8CoQrU9rZ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

We maintain a min-heap or a priority queue to get the node with the smallest distance first.
Usually, the Dijkstra's algorithm is implemented using BFS $+$ priority queue.

### Using Sorted Set

<iframe width="560" height="315" src="https://www.youtube.com/embed/PATgNiuTP20?si=xo0lX7h3coU3bPI9" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

We maintain a sorted set to get the node with the smallest distance first and to process the nodes only if we find a better distance node.

## Code

```python
class DijkstraAlgorithm:
    def __init__(self, n: int, edges: List[List[int]]) -> None:
        self.n = n
        self.graph = defaultdict(list)

		self.__init_graph(edges)

	def __init_graph(self, edges: List[List[int]]) -> None:
        for start, end, weight in edges:
            self.graph[start].append((end, weight))
            self.graph[end].append((start, weight))

    def __reset(self) -> None:
	    self.parent = list(range(self.n))
        self.distance = [inf] * self.n

    def shortest_distance_sorted_set(self, src: int) -> List[int]:
        self.__reset()
        self.distance[src] = 0
        sorted_set = SortedSet([(0, src)], key=lambda x: -x[0])

        while sorted_set:
            distance, node = sorted_set.pop()

            for neighbor, weight in self.graph[node]:
                if distance + weight < self.distance[neighbor]:
                    # Remove previously computed distance which is greater than the current computed distance to avoid redundant computations in future
                    if self.distance[neighbor] != inf:
                        sorted_set.remove((self.distance[neighbor], neighbor))

	                self.parent[neighbor] = node
                    self.distance[neighbor] = distance + weight
                    sorted_set.add((distance + weight, neighbor))

        return self.distance

    def shortest_distance_priority_queue(self, src: int) -> List[int]:
        self.__reset()
        self.distance[src] = 0
        heap = [(0, src)]

        while heap:
            distance, node = heappop(heap)

            # Avoid processing duplicate node, if better result already exists
            if self.distance[node] < distance:
                continue

            for neighbor, weight in self.graph[node]:
                if distance + weight < self.distance[neighbor]:
	                self.parent[neighbor] = node
                    self.distance[neighbor] = distance + weight
                    heappush(heap, (distance + weight, neighbor))

        return self.distance

	def print_shortest_path(self, src: int, dest: int) -> List[int]:
        # Generate the parent list for this src node
        self.shortest_distance_priority_queue(src)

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

- Time:
	- Queue: $O(E*V)$
	- Priority Queue: $O(E*\log(V))$
	- Sorted Set: $O(E*\log(V))$
- Space:
	- Queue: $O(V)$
	- Priority Queue: $O(V+E)$
	- Sorted Set: $O(V)$

### Derivation of Time Complexity

$$\begin{flalign}
&=O(V*(\text{pop from min heap}+(\text{number of edges for each vertex}*\text{push to min heap})))\\
&=O(V*(\log(\text{heap size})+(V-1)*\log(\text{heap size})))\\
&=O(V*(V*\log(\text{heap size})))\\
&=O(V^2*\log(\text{heap size}))\\
&=O(V^2*\log(V^2))\\
&=O(V^2*2*\log(V))\\
&=O(V^2*\log(V))\\
&=O(E*\log(V))\\
\end{flalign}$$

## Application

- **Routing in Computer Networks:** It is extensively used in computer networking for determining the shortest path between routers or nodes in a network. It plays a crucial role in protocols like OSPF (Open Shortest Path First) and IS-IS (Intermediate System to Intermediate System).
- **GPS Navigation Systems:** GPS navigation systems rely on Dijkstra's algorithm to calculate the most efficient route between a starting point and a destination. This application is prevalent in car navigation, walking directions, and other location-based services.
- **Network Routing in the Internet:** The Internet uses Dijkstra's algorithm in its core routing protocols, such as the Border Gateway Protocol (BGP). It helps in determining optimal paths for data packets to traverse the network.
- **Traffic Engineering and Urban Planning:** Dijkstra's algorithm is used in traffic engineering to optimize traffic flow and minimize congestion in urban areas. It aids in designing efficient transportation networks and signal timing.
- **Resource Allocation in Cloud Computing:** Cloud computing platforms leverage Dijkstra's algorithm to optimize the allocation of resources (such as servers) to meet user demands. It helps minimize latency and improve overall system efficiency.