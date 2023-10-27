---
author: Arihant Bedagkar
title: unbounded-knapsack
created on: 11-09-2023, 10:28 AM
tags:
  - aditya_verma
  - dynamic_programming
  - unbounded_knapsack
---
## Unbounded Knapsack Problem

<iframe width="560" height="315" src="https://www.youtube.com/embed/aycn9KO8_Ls?si=mB47Ob2kO_WsHhWw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In an unbounded knapsack problem, you will be given the weights ($w$) and value ($v$) array and a bag with some maximum capacity ($C$). The goal is to pick as many items from the array **with repetition** to fit in the bag within its maximum capacity such that the profit ($P$) is maximum. For the given input,
$w=[1,3,4,5]$
$v=[1,4,4,7]$
$C=7$

The optimal solution is to choose the items with weights, $w_1=3$, $w_1=3$ and $w_0=1$, then the total weight $=7<=C$ and the maximum profit $=v_1+v_1+v_0=4+4+1=9$.

## Approaches to Solve Unbounded Knapsack Problem

The approach to solve the unbounded knapsack problem is same as any other DP problem.

### Recursive Solution of Unbounded Knapsack

The recursive solution of unbounded knapsack is similar to that of the [recursive solution of 0-1 knapsack](0-1%20Knapsack.md#Recursive%20Solution%20of%200-1%20Knapsack).

The only difference is this function call:

```python
recursive(n - 1, C - w[n - 1])
```

For unbounded knapsack, this will change to:

```python
recursive(n, C - w[n - 1])
```

**Explanation:** If an item is decided to be picked, then it can be picked again (problem allows repetition), hence, the number of items $n$ will remain same if an item is picked.

#### Final Code

```python
def recursive(n: int, C: int) -> int:
	if n == 0 or C == 0:
		return 0

	if w[n - 1] <= C:
		return max(v[n - 1] + recursive(n, C - w[n - 1]), recursive(n - 1, C))
	else:
		return recursive(n - 1, C)
```

#### Complexity Analysis

The time and space complexity is exactly same as that of the recursive solution of 0-1 knapsack.
Hence, the time complexity is $O(2^n)$ and the space complexity due to recursive call stack is $O(n)$.

### Memoization Solution of Unbounded Knapsack

Similar to [memoization solution of 0-1 knapsack](0-1%20Knapsack.md#Memoization%20Solution%20of%200-1%20Knapsack).

#### Final Code

```python
# Here it is assumed that `n` and `C` are set before the declaration of the matrix.
dp = [[-1] * (C + 1) for _ in range(n + 1)]

def memoization(n: int, C: int) -> int:
	if n == 0 or C == 0:
		dp[n][C] = 0

	if dp[n][C] != -1:
		return dp[n][C]
	
	if w[n - 1] <= C:
		dp[n][C] = max(v[n - 1] + memoization(n, C - w[n - 1]), memoization(n - 1, C))
	else:
		dp[n][C] = memoization(n - 1, C)

	return dp[n][C]
```

#### Complexity Analysis

The time and space complexity is exactly same as that of the memoized solution of 0-1 knapsack.
Hence, the time complexity is $O(n*C)$ and the space complexity due to recursive call stack is $O(n*C)$.

### Tabulation Solution of Unbounded Knapsack

Similar to [tabulation solution of 0-1 knapsack](0-1%20Knapsack.md#Tabulation%20Solution%20of%200-1%20Knapsack).

#### Final Code

```python
def tabulation(n: int, C: int) -> int:
	dp = [[0] * (C + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for c in range(C + 1):
			if i == 0 or c == 0:
				dp[i][c] = 0

	for i in range(1, n + 1):
		for c in range(1, C + 1):
			if w[i - 1] <= c:
				dp[i][c] = max(v[i - 1] + dp[i][c - w[i - 1]], dp[i - 1][c])
			else:
				dp[i][c] = dp[i - 1][c]

	return dp[n][C]
```

#### Complexity Analysis

The time and space complexity is exactly same as that of the tabulation solution of 0-1 knapsack.
Hence, the time complexity is $O(n*C)$ and the space complexity due to recursive call stack is $O(n*C)$.
There are no recursive function calls, hence no additional recursive call stack space.

### Space Optimized Solution of Unbounded Knapsack

Similar to [space optimized solution of 0-1 knapsack](0-1%20Knapsack.md#Space%20Optimized%20Solution%20of%200-1%20Knapsack).

#### Final Code

```python
def space_optimized(n: int, C: int) -> int:
	# Initialization step has been simplified
	dp_previous = [0] * (C + 1)

	# Range of `i` has been simplified
	for i in range(n):
		dp_current = [0] * (C + 1)
	
	    for c in range(1, C + 1):
	        if w[i] <= c:
	            dp_current[c] = max(v[i] + dp_current[c - w[i]], dp_previous[c])
	        else:
	            dp_current[c] = dp_previous[c]
	                
	    dp_previous = dp_current

	return dp_previous[C]
```

A bit more optimized version of the above code:

```python
def space_optimized(n: int, C: int) -> int:
	dp = [0] * (C + 1)

	for i in range(n):
		for c in range(w[i], C + 1):
			dp[c] = max(v[i] + dp[c - w[i]], dp[c])

	return dp[C]
```

- Since the knapsack is unbounded, we can choose the same item multiple times. Hence, the inner loop starts at $w[i]$ and iterates upwards, allowing us to potentially use the current item multiple times.
- Since we start the inner loop from $w[i]$, there's no need to check if $w[i]<=c$ anymore. By definition, $c$ will always be greater than or equal to $w[i]$ because of the loop's range.

#### Complexity Analysis

The time complexity is $O(n*C)$.
The space complexity is $O(C)$.

## List of Problem Variations

- [Rod Cutting](Unbounded%20Knapsack.md#Rod%20Cutting): [CodingNinjas](https://www.codingninjas.com/studio/problems/rod-cutting-problem_800284)
- [Coin Change I](Unbounded%20Knapsack.md#Coin%20Change%20I): [Leetcode](https://leetcode.com/problems/coin-change-ii/)
- [Coin Change II](Unbounded%20Knapsack.md#Coin%20Change%20II): [Leetcode](https://leetcode.com/problems/coin-change/)

### Rod Cutting

<iframe width="560" height="315" src="https://www.youtube.com/embed/SZqAQLjDsag?si=Cnz6NzXLrcpWVrHu" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a rod of length $n$ and a list of cost $c$ that contains cost $c_{i-1}$ of cutting a piece of size $i<=n$. Find the maximum cost obtained by cutting up the rod in any integral number of pieces.

**Input:**
$n=8$
$c=[1,5,8,9,10,17,17,20]$

**Output:** $22$

**Explanation:** The maximum obtainable cost is $22$ by cutting the rod into two pieces of lengths $2$ and $6$.

#### Similarity to Unbounded Knapsack

In unbounded knapsack problem, there are two lists of items, $w$ and $v$, weight and value of the items respectively, and there is a bag with maximum capacity ($C$).
Here, $c$ is analogous to $v$ and $n$ is analogous to $C$, and similarly, the maximum profit is analogous to the maximum cost.

#### Code Variation

Since there is no list of $w$, we shall assume that the rod can be cut into any piece of length $1<=l<=n$.
Using this we will initialize the $w$.

```python
w = list(range(1, n + 1))
```

```python
def rod_cutting(n: int) -> int:
	# Initialization step has been simplified
	dp_previous = [0] * (n + 1)

	# Range of `i` has been simplified
	for i in range(n):
		dp_current = [0] * (n + 1)
	
	    for j in range(1, n + 1):
	        if w[i] <= j:
	            dp_current[j] = max(c[i] + dp_current[j - w[i]], dp_previous[j])
	        else:
	            dp_current[j] = dp_previous[j]
	                
	    dp_previous = dp_current

	return dp_previous[n]
```

```python
def rod_cutting(n: int) -> int:
	dp = [0] * (n + 1)

	for i in range(n):
		for j in range(w[i], n + 1):
			dp[j] = max(c[i] + dp[j - w[i]], dp[j])

	return dp[n]
```

#### Complexity Analysis

The time complexity is similar to the unbounded knapsack solution, which is $O(n^2)$.
The space complexity is $O(n)$.

### Coin Change I

<iframe width="560" height="315" src="https://www.youtube.com/embed/I4UR2T6Ro3w?si=9H8ynY0F_rsdJpPR" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a value $n$, if we want to make change for $n$ cents, and we have infinite supply of each $S=[s_1,s_2,...,s_m]$ valued coins, then in how many ways can we make the change? The order of coins doesn’t matter.

**Input:**
$n=4$
$S=[1,2,3]$

**Output:** $4$

**Explanation:** There are $4$ ways to make the change:
- $[1,1,1,1]$
- $[1,1,2]$
- $[2,2]$
- $[1,3]$

#### Similarity to Unbounded Knapsack and Count of Subsets with a Given Sum

This problem is similar to the count of subsets with a given sum problem, just that in this problem, the subset can contain multiple occurrences of same element.

Rest of the logic is exactly same as that of the unbounded knapsack.

#### Code Variation

Initialization is similar to [Count of Subsets with a Given Sum](0-1%20Knapsack.md#Count%20of%20Subsets%20with%20a%20Given%20Sum#Code%20Variation).

```python
def coin_change_i(n: int, S: List[int]) -> int:
	# Initialization step has been simplified
	dp_previous = [1] + [0] * n

	# For loop has been simplified
	for s in S:
		dp_current = [1] + [0] * n
	
	    for j in range(1, n + 1):
	        if s <= j:
	            dp_current[j] = dp_current[j - s] + dp_previous[j]
	        else:
	            dp_current[j] = dp_previous[j]
	                
	    dp_previous = dp_current

	return dp_previous[n]
```

```python
def coin_change_i(n: int, S: List[int]) -> int:
	dp = [1] + [0] * n

	for s in S:
		for j in range(s, n + 1):
			dp[j] += dp[j - s]

	return dp[n]
```

#### Complexity Analysis

The time complexity is $O(n*c)$, where $c$ is the number of coins.
The space complexity is $O(n)$.

### Coin Change II

<iframe width="560" height="315" src="https://www.youtube.com/embed/I-l6PBeERuc?si=uXVcYj3E6KD9kmwA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a value $n$, if we want to make change for $n$ cents, and we have infinite supply of each $S=[s_1,s_2,...,s_m]$ valued coins, then what are the minimum number of coins required to make the change?

**Input:**
$n=4$
$S=[1,2,5]$

**Output:** $2$

**Explanation:** The minimum number of coins required are $[2,2]=2$.

#### Similarity to Unbounded Knapsack

This problem is similar to unbounded knapsack as each coin can be chosen multiple times.
The catch here is that we have to find the minimum size of the subset instead of the count of the subsets, which we have been doing till now.

#### Code Variation

**Initialization:** Create a matrix for $n=4$ and $a=3$, where $a$ is the size of the $S$.

|     | 0   | 1        | 2        | 3        | 4        |
| --- | --- | -------- | -------- | -------- | -------- |
| 0   | 0   | $\infty$ | $\infty$ | $\infty$ | $\infty$ |
| 1   | 0   |          |          |          |          |
| 2   | 0   |          |          |          |          |
| 3   | 0   |          |          |          |          |

- When $n$ is $0$ and $S$ is of any length, then it is always possible to have $n=0$ by choosing $0$ coins.
- When $n$ is any number and $S$ is of size $0$, then it is never possible to have $n=k$, where $k$ is any integer, by choosing any number of coins, because we don't have any available coin. Hence, minimum coins required are $\infty$.

```python
def coin_change_ii(n: int, S: List[int]) -> int:
	# Initialization step has been simplified
	dp_previous = [0] + [inf] * n

	# For loop has been simplified
	for s in S:
		dp_current = [0] + [inf] * n
	
	    for j in range(1, n + 1):
	        if s <= j:
	            dp_current[j] = min(1 + dp_current[j - s], dp_previous[j])
	        else:
	            dp_current[j] = dp_previous[j]
	                
	    dp_previous = dp_current

	return dp_previous[n]
```

```python
def coin_change_ii(n: int, S: List[int]) -> int:
	dp = [0] + [inf] * n

	for s in S:
		for j in range(s, n + 1):
			dp[j] = min(1 + dp[j - s], dp[j])

	return dp[n]
```

The code will return $\infty$ when none of the coin is a factor of $n$.

#### Complexity Analysis

The time complexity is $O(n*a)$, where $a$ is the length of $S$.
The space complexity is $O(n)$.