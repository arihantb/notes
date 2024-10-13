---
author: Arihant Bedagkar
title: flood-fill
created on: 28-11-2023, 08:25 PM
tags:
  - graph
  - breadth_first_search
  - depth_first_search
  - flood_fill
---
## Problem Statement

Given a 2D grid, a starting point (pixel) in the grid, and a new color, the task is to perform the flood fill algorithm to color the connected region starting from the given point with the new color.

**Input:**
$grid=[[1,1,1,1],[1,1,0,0],[0,0,0,1],[1,1,1,1]]$
$start\_row=1$
$start\_col=1$
$new\_color=2$

**Output:** $[[2,2,2,2],[2,2,0,0],[0,0,0,1],[1,1,1,1]]$

**Explanation:**

| 1   | 1   | 1   | 1   |
| --- | --- | --- | --- |
| 1   | <span style="color:red">1</span>   | 0   | 0   |
| 0   | 0   | 0   | 1   |
| 1   | 1   | 1   | 1   |

Replace all the connected pixels to the pixel in red of color $1$ to the new color.

| 2   | 2   | 2   | 2   |
| --- | --- | --- | --- |
| 2   | 2   | 0   | 0   |
| 0   | 0   | 0   | 1   |
| 1   | 1   | 1   | 1   |

## Introduction

<iframe width="560" height="315" src="https://www.youtube.com/embed/C-2_uSRli8o?si=agcgrfUJk2T19zPq" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Flood-Fill Algorithm** is a technique used to fill connected regions in a 2D grid with a specified color. It starts from a given point and explores the neighboring pixels, recursively or iteratively updating their color until the entire connected region is filled.

## Code

```python
class FloodFill:
	def __init__(self, grid: List[List[int]]) -> None:
		self.n: int = len(grid)
		self.m: int = len(grid[0])
		self.grid: List[List[int]] = grid
		self.dx: List[int] = [0, 0, -1, 1]
		self.dy: List[int] = [-1, 1, 0, 0]

	def __reset(self) -> None:
		self.visited = set()

	def __dfs(self, row: int, col: int, old_color: int, new_color: int) -> None:
		self.grid[row][col] = new_color
		self.visited.add((row, col))

		for x, y in zip(self.dx, self.dy):
			new_row, new_col = row + x, col + y

			if 0 <= new_row < self.n and 0 <= new_col < self.m and (new_row, new_col) not in self.visited and self.grid[new_row][new_col] == old_color:
				self.__dfs(new_row, new_col, old_color, new_color)

	def flood_fill_dfs(self, start_row: int, start_col: int, new_color: int) -> List[List[int]]:
		self.__reset()
		self.__dfs(start_row, start_col, self.grid[start_row][start_col], new_color)
		return self.grid

	def flood_fill_bfs(self, start_row: int, start_col: int, new_color: int) -> List[List[int]]:
		self.__reset()
		old_color: int = self.grid[start_row][start_col]
		queue = deque([(start_row, start_col)])

		while queue:
			row, col = queue.popleft()
			self.grid[row][col] = new_color
			self.visited.add((row, col))

			for x, y in zip(self.dx, self.dy):
				new_row, new_col = row + x, col + y

				if 0 <= new_row < self.n and 0 <= new_col < self.m and (new_row, new_col) not in self.visited and self.grid[new_row][new_col] == old_color:
					queue.append((new_row, new_col))

		return self.grid
```

## Complexity Analysis

- Time: $O(m*n)$
- Space: $O(m*n)$

## Application

- **Image Editing:** Changing the color of a region in an image.
- **Computer Games:** Filling regions representing game maps.
- **Graphical User Interfaces (GUI):** Highlighting or modifying regions in a graphical interface.
- **Terrain Generation:** Modifying terrain features in simulation or game development.