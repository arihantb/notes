---
author: Arihant Bedagkar
title: ford-fulkerson-algorithm
created on: 01-12-2023, 12:15 PM
tags:
  - network_flow
---
## Problem Statement

Given a flow graph with a source and a sink vertex and an infinite input source. Find how much flow can we push through the network given that each edge has a certain capacity.

>*A flow graph is a directed graph where each edge has a certain capacity which can receive a certain amount of flow. The flow running through an edge must be less than or equal to the capacity.*

**Input:**
$n=9$
$edges=[[0,3,2],[0,4,4],[1,4,5],[1,5,6],[2,3,4],[2,7,8],[3,6,7],[3,7,1],[4,5,8],[4,6,3],[4,8,3],[5,8,3]]$
$s=[[0,7],[1,2],[2,1]]$
$t=[[6,1],[7,3],[8,4]]$

**Output:** $7$

**Explanation:** The graph with maximum flow is as follows:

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
	id8(7)
	id9(8)
	id10(s)
	id11(t)

	id10 --4/7--> id1
	id10 --2/2--> id2
	id10 --1/1--> id3
	id1 --2/2--> id4
	id1 --2/4--> id5
	id2 --1/5--> id5
	id5 --2/8--> id6
	id2 --1/6--> id6
	id3 --0/4--> id4
	id4 --1/7--> id7
	id4 --1/1--> id8
	id3 --1/8--> id8
	id5 --0/3--> id7
	id5 --1/3--> id9
	id6 --3/3--> id9
	id7 --1/1--> id11
	id8 --2/3--> id11
	id9 --4/4--> id11
```

Maximum flow at sink is $1+2+4=7$.

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/LdOnanfc5TM?si=vZ0xQnUSsKqwMyZ_" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Ford-Fulkerson Algorithm** calculates the maximum flow between the source and the sink nodes by repeatedly finding the augmenting paths through the residual graph and augments the flow until no more augmenting paths can be found.

>*An augmenting path is a path of edges in the residual graph with unused capacity greater than zero from the source node to the sink node.*

>*The bottleneck value is the smallest edge on the augmenting path.*

>*Augmenting the flow means updating the flow value of the edges along the augmenting path using the bottleneck value.*

>*A residual edge is a reversed edge with negative augmenting flow along an augmenting path.*

>*A residual graph is a graph containing residual edges. A flow graph can sometimes be called as a residual graph.*


## Code

```python
```

## Complexity Analysis

- Time: $O(f*E)$, where $f$ is the maximum flow of the graph
- Space: $O(V)$

## Application

- **Transportation Planning:** Optimize the flow of goods through road or rail networks.
- **Network Communication:** Maximize data transfer efficiency in computer networks.
- **Circulation Problems:** Model cyclic resource flow in systems like blood circulation.
- **Image Segmentation:** Find optimal cuts for separating regions in images.
- **Bipartite Matching:** Determine maximum connections between two sets of elements.
- **Telecom Network Planning:** Optimize information flow in telecommunication networks.
- **Job Scheduling:** Efficiently assign jobs to machines respecting capacity.
- **Baseball Elimination:** Determine playoff elimination in sports scheduling.