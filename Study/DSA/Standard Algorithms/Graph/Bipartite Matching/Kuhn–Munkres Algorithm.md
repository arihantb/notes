---
author: Arihant Bedagkar
title: kuhn–munkres-algorithm
created on: 01-12-2023, 12:33 PM
tags:
  - graph
  - bipartite_matching
---
## Problem Statement

Given a bipartite graph where each edge has an associated weight, the task is to find the maximum-weight matching, ensuring that each vertex is matched with at most one vertex in the other part of the graph.

**Input:**
$graph=[[40,60,15],[25,30,45],[55,30,25]]$

**Output:** $70$

**Explanation:** The optimal assignment is as following:

| 40  | 60  | <span style="color:red">15</span>  |
| --- | --- | --- |
| <span style="color:red">25</span>  | 30  | 45  |
| 55  | <span style="color:red">30</span>  | 25  |

The total cost is $15+25+30=70$.

## Introduction

**Kuhn-Munkres Algorithm** is an efficient algorithm for solving the assignment problem in weighted bipartite graphs.

### Key Steps

<iframe width="560" height="315" src="https://www.youtube.com/embed/cQ5MsiGaDY8?si=DQol4uMOEXAwxlDV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

1. **Row Reduction:**
    - Find the smallest value in each row.
    - Subtract the smallest value from all numbers in the respective row.
    - This step ensures that each row has at least one zero.
2. **Column Reduction:**
    - Perform a similar process as in row reduction but for each column.
    - Find the smallest value in each column.
    - Subtract the smallest value from all numbers in the respective column.
    - This step ensures that each column has at least one zero.
3. **Draw Minimum Coverage Lines:**
    - Draw lines (horizontal or vertical) to cover as many zeros as possible without repeating rows or columns.
    - The goal is to cover all zeros while minimizing the number of lines drawn.
4. **Check Number of Lines:**
    - If the number of lines drawn equals n (the matrix size), proceed to the next step.
    - Otherwise, follow these steps:
	1. **Find Smallest Uncovered Value:**
		- Identify the smallest value among the uncovered (unmarked) matrix elements.
		- Uncovered elements are those not covered by the lines drawn in the previous step.
	2. **Shift Zeros:**
		- Subtract the smallest uncovered value from all uncovered elements.
		- Add the smallest value to the intersection of lines (where horizontal and vertical lines cross).
		- Remove lines drawn in step 3.
	3. **Return to Step 3:**
		- Go back to step 3 and redraw lines.
5. **Choose n Zeros:**
    - Choose n zeros in the matrix such that each row and each column contains only one zero.
    - These zeros represent the optimal assignment.

The final solution represents the maximum-weight matching in the bipartite graph. Replace the chosen zeros with the corresponding weights to get the optimal assignment cost.

## Code

```python
class HungarianAlgorithm:
	def __init__(self, cost_matrix: List[List[int]]) -> None:
		self.cost_matrix: List[List[int]] = cost_matrix
		self.matrix: List[List[int]] = [row[:] for row in cost_matrix]
		self.covered_rows: List[int] = []
		self.covered_columns: List[int] = []
		self.n: int = len(self.matrix)
		self.m: int = len(self.matrix[0])

	def __row_reduction(self) -> None:
		for i in range(self.n):
			minimum_row_value: int = min(self.matrix[i])

			for j in range(self.m):
				self.matrix[i][j] -= minimum_row_value

	def __column_reduction(self) -> None:
		for j in range(self.m):
			minimum_column_value: int = min(list(zip(*self.matrix))[j])

			for i in range(self.n):
				self.matrix[i][j] -= minimum_column_value

	def __min_zero_row(self, zero_bool_matrix, marked_zeros):
		min_row = [inf, -1]

		for row_num in range(len(zero_bool_matrix)):
			if any(zero_bool_matrix[row_num]) and min_row[0] > sum(zero_bool_matrix[row_num]):
				min_row = [sum(zero_bool_matrix[row_num]), row_num]

		zero_index = next(i for i, val in enumerate(zero_bool_matrix[min_row[1]]) if val)
		marked_zeros.append((min_row[1], zero_index))
		zero_bool_matrix[min_row[1]] = [False] * len(zero_bool_matrix[min_row[1]])

		for row in zero_bool_matrix:
			row[zero_index] = False

		return zero_bool_matrix, marked_zeros

	def __draw_coverage_lines(self):
		zero_bool_matrix: List[List[bool]] = [[not val for val in row] for row in self.matrix]
		marked_zeros: List[Tuple[int, int]] = []

		while any(any(row) for row in zero_bool_matrix):
			zero_bool_matrix, marked_zeros = self.__min_zero_row(zero_bool_matrix, marked_zeros)

		return marked_zeros

	def __choose_n_zeros(self, marked_zeros):
		zero_bool_mat: List[List[bool]] = [[not val for val in row] for row in self.matrix]
		marked_zeros_row = [item[0] for item in marked_zeros]
		marked_zeros_column = [item[1] for item in marked_zeros]

		non_marked_row = list(set(range(self.n)) - set(marked_zeros_row))
		check_switch = True

		while check_switch:
			check_switch = False

			for i in range(len(non_marked_row)):
				row_array = zero_bool_mat[non_marked_row[i]]
				for j in range(len(row_array)):
					if row_array[j] and j not in self.covered_columns:
						self.covered_columns.append(j)
						check_switch = True

			for row_num, col_num in marked_zeros:
				if row_num not in non_marked_row and col_num in self.covered_columns:
					non_marked_row.append(row_num)
					check_switch = True

		self.covered_rows = list(set(range(self.n)) - set(non_marked_row))
		return marked_zeros

	def __find_smallest_uncovered_value(self) -> int:
		min_num: float = inf

		for i in range(self.n):
			if i not in self.covered_rows:
				for j in range(self.m):
					if j not in self.covered_columns:
						min_num = min(min_num, self.matrix[i][j])

		return min_num

	def __shift_zeros(self, min_num: int) -> None:
		for i in range(self.n):
			if i not in self.covered_rows:
				for j in range(self.m):
					if j not in self.covered_columns:
						self.matrix[i][j] -= min_num

		for i in self.covered_rows:
			for j in self.covered_columns:
				self.matrix[i][j] += min_num

	def maximum_matching(self) -> List[Tuple[int, int]]:
		self.__row_reduction()
		self.__column_reduction()

		coverage: int = 0
		choices = []

		while coverage < self.n:
			marked_zeros: List[Tuple[int, int]] = self.__draw_coverage_lines()
			coverage: int = len(self.covered_rows) + len(self.covered_columns)

			# If coverage of zeros is less than n, shift zeros
			if coverage < self.n:
				min_num: int = self.__find_smallest_uncovered_value()
				self.__shift_zeros(min_num)

			self.__choose_n_zeros(marked_zeros)

		return choices
```

## Complexity Analysis

- Time: $O(n^3)$
- Space: $O(m+n)$

## Application

- **Resource Allocation:** Assigning tasks to workers, minimizing the total cost.
- **Job Assignment:** Matching applicants to job positions based on qualifications and preferences.
- **Graph Matching:** Finding the optimal matching in computer vision tasks, such as feature matching between images.
- **Transportation Planning:** Optimizing the assignment of resources to destinations with varying costs.