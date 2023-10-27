---
author: Arihant Bedagkar
title: 0-1-knapsack
created on: 08-09-2023, 05:56 PM
tags:
  - aditya_verma
  - dynamic_programming
  - knapsack
---
## 0-1 Knapsack Problem

<iframe width="560" height="315" src="https://www.youtube.com/embed/l02UxPYRmCQ?si=wRfA0VioIIK9xWB7" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In a 0-1 knapsack problem, you will be given the weights ($w$) and value ($v$) array and a bag with some maximum capacity ($C$). The goal is to pick as many items from the array to fit in the bag within its maximum capacity such that the profit ($P$) is maximum. For the given input,
$w=[1,3,4,5]$
$v=[1,4,5,7]$
$C=7$

The optimal solution is to choose the items with weights, $w_1=3$ and $w_2=4$, then the total weight $=7<=C$ and the maximum profit $=v_1+v_2=4+5=9$.

## Approaches to Solve 0-1 Knapsack Problem

The approach to solve the 0-1 knapsack problem is same as any other DP problem.

### Recursive Solution of 0-1 Knapsack

<iframe width="560" height="315" src="https://www.youtube.com/embed/kvyShbFVaY8?si=fl1L6EfnaKrlzqoJ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Steps to Solve the Problem Recursively

1. Create a **Choice Diagram**. It is a diagram which is like a tree where each leaf is a choice of take/discard and branch is a condition to arrive at that choice.
2. Create the recursive function with parameters. These parameters are dynamic and change with each function call. Let's call them **State Variables**.
3. Create the **Base Condition** by identifying the smallest valid input. Return value of the base condition is the answer of the problem for this smallest input.

**Choice Diagram**:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TD
	id1(w<sub>i</sub>)
	id2(w<sub>i</sub> <= c)
	id3(w<sub>i</sub> > c)
	id4("C - w[i]")
	id5(C)

	id1 --> id2
	id1 --> id3
	id2 --> id4
	id2 --> id5
	id3 --> id5
```

When weight ($w_i$) of the $i^{th}$ item $<=$ capacity ($c$), then we can either pick or discard it. If it is $>c$, then we have to discard it. When it is picked we evaluate the remaining $C-w[i]$ capacity. When it is discarded, the capacity remains unchanged.

**State Variables**:
On each function call, the things that would change are the number of the items ($n$) and the bag capacity ($C$). The recursive function returns the profit for the chosen items and the remaining bag capacity.
So, the function definition could look like,

```python
def recursive(n: int, C: int) -> int
```

**Base Condition**:
The smallest valid input can be either there are no items available or the maximum capacity of the bag is $0$. In that case, the maximum profit is $0$.
The base condition can be written as,

```python
if n == 0 or C == 0:
	return 0
```

Code structure including all three steps:
```python
def recursive(state_variables):
	base_condition
	choice_diagram
```

Let's code the choice diagram. The idea is to traverse the items and for each item make a recursive call based on its decision from choice diagram.
Let's say we pick an item $k$. Then we can add it to knapsack only if its weight ($w_k$) $<=c$.

**Case 1:** $w_k<=C$.
- If it is added to the knapsack, then we make a function call with $C=C-w_k$, and $v_k$ is added to the profit.
- If it is not added to the knapsack, then we make a function call with $C$ and profit remains as it is.
We want the maximum profit out of the above two choices.

```python
if w[n - 1] <= C:
	return max(v[n - 1] + recursive(n - 1, C - w[n - 1]), recursive(n - 1, C))
```

**Case 2:** $w_k>C$.
There is only one option to discard the item, then we make a function call with $C$ and profit remains as it is.

```python
if w[n - 1] > C:
	return recursive(n - 1, C)
```

#### Final Code

```python
def recursive(n: int, C: int) -> int:
	if n == 0 or C == 0:
		return 0

	if w[n - 1] <= C:
		return max(v[n - 1] + recursive(n - 1, C - w[n - 1]), recursive(n - 1, C))
	else:
		return recursive(n - 1, C)
```

#### Complexity Analysis

For every item $k$, we make two recursive calls when $w_k<=C$, hence, the recursion tree will have $2$ branches at each level in worst case, resulting in $2^n$ leaves, where $n$ is the number of items.
The time complexity of the above solution is $O(2^n)$.
The space complexity is determined by the depth of the recursion tree, which in this case is equal to $n$, hence, the space complexity due to recursive call stack is $O(n)$.

### Memoization Solution of 0-1 Knapsack

<iframe width="560" height="315" src="https://www.youtube.com/embed/fJbIuhs24zQ?si=qmlZvoc241GYWzM4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In the recursive solution, there are two identical calls being made $f(n-1,C')$, hence the calls are overlapping. This means that in a recursion tree, some of the function calls are repeated.

In memoization solution, we will create a $dp$ matrix of dimensions $d$, where $d$ is the number of **state variables**. For 0-1 knapsack, the dimension of $dp$ matrix is $2$.

The size of each dimension is the maximum value of the corresponding parameter.
For 0-1 knapsack, the parameters are the remaining items ($n$) and the current bag capacity ($C$).
**Note:** We initialize the size of $dp$ to the maximum value + $1$ to keep the first row and first column reserved for initialization values. Will talk about this later in detail.

The value of the matrix can be initialized to any value which cannot be the possible answer. For 0-1 knapsack, any negative integer cannot be the possible answer as profit cannot be negative. Hence, the $dp$ matrix can be initialized to $-1$.

Hence, this can be written as,

```python
dp = [[-1] * (C + 1) for _ in range(n + 1)]
```

#### Steps to Memoize the Recursive Solution

1. Add the following line after base condition to check if we have already computed the result of the function call with the given parameters, if yes, then we return the already computed result stored in $dp[n][C]$.

```python
if dp[n][C] != -1:
	return dp[n][C]
```

2. Remove the return statement and assign the return value to $dp[n][C]$.

```python
if n == 0 or C == 0:
	dp[n][C] = 0

if w[n - 1] <= C:
	dp[n][c] = max(v[n - 1] + memoization(n - 1, C - w[n - 1]), memoization(n - 1, C))
else:
	dp[n][c] = memoization(n - 1, C)
```

3. Finally return the $dp[n][C]$ after computing the result of the function call if not already computed.

```python
return dp[n][C]
```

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
		dp[n][C] = max(v[n - 1] + memoization(n - 1, C - w[n - 1]), memoization(n - 1, C))
	else:
		dp[n][C] = memoization(n - 1, C)

	return dp[n][C]
```

#### Complexity Analysis

There are a total of $n$ different possible states for the number of items and $C$ different possible states for the capacity of the bag. Given the memoization, every state $(n,C)$ is solved just once. The time complexity is therefore $O(n*C)$.
The space complexity of the function depends on the $dp$ matrix. The size of the matrix is defined by the maximum value of $n$ and $C$. Thus, the space complexity is $O(n*C)$.

### Tabulation Solution of 0-1 Knapsack

<iframe width="560" height="315" src="https://www.youtube.com/embed/ntCGbPMeqgg?si=2Ueqdud4DgBmZJaR" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Since the previous approach makes recursive function calls, the size of the recursive stack may grow and overflow in some scenario. Hence, in this approach, we shall eliminate those recursive function calls.

In tabulation, we create the matrix of same size we created earlier in memoization approach.
Let's look at the matrix below for $n=4$ and $C=7$,

|     | 0   | 1   | 2   | 3   | 4         | 5   | 6   | 7         |
| --- | --- | --- | --- | --- | --------- | --- | --- | --------- |
| 0   | x   | x   | x   | x   | x         | x   | x   | x         |
| 1   | x   |     |     |     |           |     |     |           |
| 2   | x   |     |     |     | $p_{2,4}$ |     |     |           |
| 3   | x   |     |     |     |           |     |     |           |
| 4   | x   |     |     |     |           |     |     | $p_{4,7}$ |

Here, $p_{2,4}$ is a sub-problem which gives the profit for $n=2$ and $C=4$, similarly, $p_{4,7}$ is the profit for the given problem.
The cells marked in `x` are reserved for initialization.

#### Steps to Tabulate the Memoized Code

1. Replace the base condition with $dp$ matrix initialization.

|     | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |
| 1   | 0   |     |     |     |     |     |     |     |
| 2   | 0   |     |     |     |     |     |     |     |
| 3   | 0   |     |     |     |     |     |     |     |
| 4   | 0   |     |     |     |     |     |     |     |

```python
for i in range(n + 1):
	for c in range(C + 1):
		if i == 0 or c == 0:
			dp[i][c] = 0
```

2. Replace the function calls with $dp$.

```python
if w[n - 1] <= C:
	dp[n][C] = max(v[n - 1] + dp[n - 1][C - w[n - 1]], dp[n - 1][C])
else:
	dp[n][C] = dp[n - 1][C]
```

3. Remove the computed result check.
4. Write the choice diagram code inside the `for` loop nested up to $d$ dimensions of the matrix. Also, replace the variables accordingly.

```python
for i in range(1, n + 1):
	for c in range(1, C + 1):
		if w[i - 1] <= c:
			dp[i][c] = max(v[i - 1] + dp[i - 1][c - w[i - 1]], dp[i - 1][c])
		else:
			dp[i][c] = dp[i - 1][c]
```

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
				dp[i][c] = max(v[i - 1] + dp[i - 1][c - w[i - 1]], dp[i - 1][c])
			else:
				dp[i][c] = dp[i - 1][c]

	return dp[n][C]
```

#### Complexity Analysis

The time and space complexity are exactly same as that of the memoization approach. Hence, the time complexity is $O(n*C)$ and space complexity is $O(n*C)$.
There are no recursive function calls, hence no additional recursive call stack space.

### Space Optimized Solution of 0-1 Knapsack

<iframe width="560" height="315" src="https://www.youtube.com/embed/tyB0ztf0DNY?si=9OO7J4zU-kK35dKi&amp;start=1624" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In the tabulation approach, the state variable $i$ of the $dp$ array was determined by the previous $i-1^{th}$ value. Hence, there is a scope of improvement in space utilization.

#### Steps to Space Optimize the Tabulated Code

1. Identify the invariant state variables. Here the invariancy is how the $k^{th}$ row is dependent on previous rows. For 0-1 knapsack tabulation solution, the invariant state variable is $i$ and invariancy is that $i^{th}$ row is dependent only on $i-1^{th}$ row.
2. Create a $dp$ matrix of dimension $d-1$ for each row the $i^{th}$ row is dependent on. Here, the `current` row $i$ is only dependent on the `previous` row $i-1$ row.

```python
dp_previous = [0] * (C + 1)
dp_current = [0] * (C + 1)
```

3. Replace the $dp[i]$ with $dp\_current[c]$ and $dp[i-1]$ with $dp\_previous[c]$ and update the previous row to the current row and reset the current row.

```python
for i in range(1, n + 1):
	dp_current = [0] * (C + 1)

    for c in range(1, C + 1):
        if w[i - 1] <= c:
            dp_current[c] = max(v[i - 1] + dp_previous[c - w[i - 1]], dp_previous[c])
        else:
            dp_current[c] = dp_previous[c]
                
    dp_previous = dp_current
```

#### Final Code

```python
def space_optimized(n: int, C: int) -> int:
	dp_previous = [0] * (C + 1)

	# Range of `i` has been simplified
	for i in range(n):
		dp_current = [0] * (C + 1)
	
	    for c in range(1, C + 1):
	        if w[i] <= c:
	            dp_current[c] = max(v[i] + dp_previous[c - w[i]], dp_previous[c])
	        else:
	            dp_current[c] = dp_previous[c]
	                
	    dp_previous = dp_current

	return dp_previous[C]
```

**Note:** Always return the value from `dp_previous` instead of `dp_current`, because in case when size of $arr$ or $n=0$, then `dp_current` will not get initialized.

A bit more optimized version of the above code:

```python
def space_optimized(n: int, C: int) -> int:
	dp = [0] * (C + 1)
	
	for i in range(n):
		for c in range(C, w[i] - 1, -1):
			dp[c] = max(v[i] + dp[c - w[i]], dp[c])
			
	return dp[C]
```

- The inner loop goes from $C$ to $w[i]-1$ in reverse order. The reason is to ensure that we don't double count the value of a single item. By iterating backward, we're effectively using the old value (i.e., without the current item) before it's updated for the current item.
- By iterating in this way, we implicitly ensure that $w[i]<=c$ because we start at the maximum capacity and decrease until we hit the weight of the current item.
#### Complexity Analysis

The time complexity is unchanged and is $O(n*C)$.
The space complexity is reduced from $O(n*C)$ to $O(C)$.

## List of Problem Variations

- [Subset Sum](0-1%20Knapsack.md#Subset%20Sum): [InterviewBit](https://www.interviewbit.com/problems/subset-sum-problem/)
- [Equal Sum Partition](0-1%20Knapsack.md#Equal%20Sum%20Partition): [Leetcode](https://leetcode.com/problems/partition-equal-subset-sum/)
- [Count of Subsets with a Given Sum](0-1%20Knapsack.md#Count%20of%20Subsets%20with%20a%20Given%20Sum): [CodingNinjas](https://www.codingninjas.com/studio/problems/count-subsets-with-sum-k_3952532)
- [Minimum Subset Sum Difference](0-1%20Knapsack.md#Minimum%20Subset%20Sum%20Difference): [Leetcode](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference/)
- [Count of Subsets with a Given Difference](0-1%20Knapsack.md#Count%20of%20Subsets%20with%20a%20Given%20Difference): [CodingNinjas](https://www.codingninjas.com/studio/problems/partitions-with-given-difference_3751628)
- [Target Sum](0-1%20Knapsack.md#Target%20Sum): [Leetcode](https://leetcode.com/problems/target-sum/)

### Subset Sum

<iframe width="560" height="315" src="https://www.youtube.com/embed/_gPcYovP7wc?si=yiNmFEp2uGsoBpJl" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a list of numbers $arr$ and a value $sum$, return `True` if there exists a subset of $arr$ whose sum is equal to the given $sum$, else return `False`.

**Input:**
$arr=[2,3,7,8,10]$
$sum=11$

**Output:** `True`

**Explanation:** There is only one subset $[3,8]$ whose sum $=11$.

#### Similarity to 0-1 Knapsack

In 0-1 knapsack problem, there are two lists of items, $w$ and $v$, weight and value of the items respectively, and there is a bag with maximum capacity ($C$).
Here, $arr$ is analogous to $w$ and $sum$ is analogous to $C$, and similarly, instead of finding the maximum profit, the problem asks us to state whether it is possible to choose items such that the bag is at full capacity, analogous to subset whose sum is equal to given sum.

#### Code Variation

**Initialization:** Create a matrix for $n=4$ and $s=11$, where $n$ is the size of the $arr$ and $s$ is the given $sum$.

|     | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | T   | F   | F   | F   | F   | F   | F   | F   | F   | F   | F   | F   |
| 1   | T   |     |     |     |     |     |     |     |     |     |     |     |
| 2   | T   |     |     |     |     |     |     |     |     |     |     |     |
| 3   | T   |     |     |     |     |     |     |     |     |     |     |     |
| 4   | T   |     |     |     |     |     |     |     |     |     |     |     |

- When $sum$ is $0$ and $arr$ is of any length, then it is always possible to construct a subset of $arr$ whose sum is $0$. There is only one such subset which is an empty subset ($\phi$).
- When $sum$ is any number and $arr$ is of size $0$, then it is never possible to construct a subset whose sum is equal to given $sum$, except when size of $arr$ is $0$.

```python
def subset_sum(arr: List[int], S: int) -> bool:
	n = len(arr)
	dp = [[-1] * (S + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for s in range(S + 1):
			if i == 0:
				dp[i][s] = False

			if s == 0:
				dp[i][s] = True

	for i in range(1, n + 1):
		for s in range(1, S + 1):
			if arr[i - 1] <= s:
				dp[i][s] = dp[i - 1][s - arr[i - 1]] or dp[i - 1][s]
			else:
				dp[i][s] = dp[i - 1][s]

	return dp[n][S]
```

**Space Optimization:** The code is refactored and simplified.

```python
def subset_sum(arr: List[int], S: int) -> bool:
	n = len(arr)
	
	# Initialization has been simplified
	dp_previous = [True] + [False] * S

	for a in arr:
		dp_current = [True] + [False] * S
	
		for s in range(1, S + 1):
			if a <= s:
				dp_current[s] = dp_previous[s - a] or dp_previous[s]
			else:
				dp_current[s] = dp_previous[s]

		dp_previous = dp_current

	return dp_previous[S]
```

```python
def subset_sum(arr: List[int], S: int) -> bool:
	n = len(arr)
	dp = [True] + [False] * S
	
	for a in arr:
		for s in range(S, a - 1, -1):
			dp[s] |= dp[s - a]
			
	return dp[S]
```

#### Complexity Analysis

The time complexity is exactly same as that of the tabulation approach of knapsack problem.
Hence, the time complexity is $O(n*S)$, where $n$ is the size of $arr$ and the space complexity is $O(S)$.

### Equal Sum Partition

<iframe width="560" height="315" src="https://www.youtube.com/embed/UmMh7xp07kY?si=rdQIt3IcdAKUsdVf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a list of numbers $arr$, return `True` if the $arr$ can be partitioned into two parts such that their sum is equal, else return `False`.

**Input:**
$arr=[1,5,11,5]$

**Output:** `True`

**Explanation:** There is only one way to partition the $arr$, $[1,5,5]$ and $[11]$, both the partitions have a sum of $11$.

#### Similarity to Subset Sum

In subset sum problem, there was a list of items, $arr$, and a given $sum$.
Here, there is no $sum$ given in the problem explicitly, but can be derived easily. The problem asks to divide the subset into two partitions with equal sum, hence, the problem statement can be modified as to find if there exists a partition in $arr$ whose sum is equal to $\frac {sum(arr)} 2$.
If there exists such a partition whose sum is equal to $\frac {sum(arr)} 2$, then it is implicit that the sum of other partition is equal to this partition, as the sum of two partitions should be equal to the sum of $arr=\frac {sum(arr)} 2+\frac {sum(arr)} 2$.
**Note:** It is impossible to split the $arr$ into two partitions if the sum of $arr$ is odd, given that the partition can contain only integers.

#### Code Variation

**Initialization:** Create a matrix for $n=4$ and $s=\frac {sum(arr)} 2=11$, where $n$ is the size of the $arr$ and $s$ is the derived $sum$.

|     | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | T   | F   | F   | F   | F   | F   | F   | F   | F   | F   | F   | F   |
| 1   | F   |     |     |     |     |     |     |     |     |     |     |     |
| 2   | F   |     |     |     |     |     |     |     |     |     |     |     |
| 3   | F   |     |     |     |     |     |     |     |     |     |     |     |
| 4   | F   |     |     |     |     |     |     |     |     |     |     |     |

Only when $sum$ of $arr$ is $0$ and the size of $arr$ is $0$, the $arr$ can be partitioned into two empty subsets ($\phi$).

```python
def equal_sum_partition(arr: List[int]) -> bool:
	n = len(arr)
	S = sum(arr)

	if S & 1:
		return False

	S //= 2
	dp = [[-1] * (S + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for s in range(S + 1):
			if i == 0 or s == 0:
				dp[i][s] = False

			if i == 0 and s == 0:
				dp[i][s] = True

	for i in range(1, n + 1):
		for s in range(1, S + 1):
			if arr[i - 1] <= s:
				dp[i][s] = dp[i - 1][s - arr[i - 1]] or dp[i - 1][s]
			else:
				dp[i][s] = dp[i - 1][s]

	return dp[n][S]
```

**Space Optimization:** The code is refactored and simplified.

```python
def equal_sum_partition(arr: List[int]) -> bool:
	n = len(arr)
	S = sum(arr)

	if S & 1:
		return False

	S //= 2
	
	# Initialization has been simplified
	dp_previous = [True] + [False] * S

	for a in arr:
		dp_current = [False] * (S + 1)
	
		for s in range(1, S + 1):
			if a <= s:
				dp_current[s] = dp_previous[s - a] or dp_previous[s]
			else:
				dp_current[s] = dp_previous[s]

		dp_previous = dp_current

	return dp_previous[S]
```

```python
def equal_sum_partition(arr: List[int]) -> bool:
	n = len(arr)
	S = sum(arr)

	if S & 1:
		return False

	S //= 2
	
	# Initialization has been simplified
	dp = [True] + [False] * S

	for a in arr:
		for s in range(S, a - 1, -1):
			dp[s] |= dp[s - a]

	return dp[S]
```

```python
def equal_sum_partition(arr: List[int]) -> bool:
	n = len(arr)
	S = sum(arr)

	if S & 1:
		return False

	return subset_sum(n, S // 2)
```

#### Complexity Analysis

The time and space complexity is same as that of the subset sum problem.
Time complexity is $O(n*S)$, where $n$ is the size of the $arr$ and $S$ is the sum of the $arr$.
Space complexity is $O(n*S)$.

### Count of Subsets with a Given Sum

<iframe width="560" height="315" src="https://www.youtube.com/embed/F7wqWbqYn9g?si=uizV3Vv-tAsFs8Fj" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a list of numbers $arr$ and a value $sum$, return the count of subsets of $arr$ whose sum is equal to the given $sum$.

**Input:**
$arr=[2,3,5,6,8,10]$
$sum=10$

**Output:** $3$

**Explanation:** There are $3$ subsets with sum $=10$, $[2,3,5]$, $[2,8]$, $[10]$.

#### Similarity to Subset Sum

In subset sum problem, there was a list of items, $arr$, and a given $sum$ and the problem asked if there exists such a subset whose sum is equal to the given $sum$.
Here, instead of finding whether there is any such subset, we have to find the number of subsets whose sum is equal to the given $sum$.

#### Code Variation

**Initialization:** Create a matrix for $n=6$ and $s=10$, where $n$ is the size of the $arr$ and $s$ is the given $sum$.

|     | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | 1   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |
| 1   | 1   |     |     |     |     |     |     |     |     |     |     |
| 2   | 1   |     |     |     |     |     |     |     |     |     |     |
| 3   | 1   |     |     |     |     |     |     |     |     |     |     |
| 4   | 1   |     |     |     |     |     |     |     |     |     |     |
| 5   | 1   |     |     |     |     |     |     |     |     |     |     |
| 6   | 1   |     |     |     |     |     |     |     |     |     |     |

- When $sum$ is $0$ and $arr$ is of any length, then it is always possible to construct a subset of $arr$ whose sum is $0$. There is only one such subset which is an empty subset ($\phi$).
- When $sum$ is any number and $arr$ is of size $0$, then it is never possible to construct a subset whose sum is equal to given $sum$, except when size of $arr$ is $0$.

Since we have to find the count of subsets, we just replace the `or` condition with $+$ to count the total subsets for each choice.

```python
def count_of_subsets_with_a_given_sum(arr: List[int], S: int) -> int:
	n = len(arr)
	dp = [[-1] * (S + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for s in range(S + 1):
			if i == 0:
				dp[i][s] = 0

			if s == 0:
				dp[i][s] = 1

	for i in range(1, n + 1):
		for s in range(1, S + 1):
			if arr[i - 1] <= s:
				dp[i][s] = dp[i - 1][s - arr[i - 1]] + dp[i - 1][s]
			else:
				dp[i][s] = dp[i - 1][s]

	return dp[n][S]
```

**Space Optimization:** The code is refactored and simplified.

```python
def count_of_subsets_with_a_given_sum(arr: List[int], S: int) -> int:
	# Initialization has been simplified
	dp_previous = [1] + [0] * S

	for a in arr:
		dp_current = [1] + [0] * S
	
		for s in range(1, S + 1):
			if a <= s:
				dp_current[s] = dp_previous[s - a] + dp_previous[s]
			else:
				dp_current[s] = dp_previous[s]

		dp_previous = dp_current

	return dp_previous[S]
```

```python
def count_of_subsets_with_a_given_sum(arr: List[int], S: int) -> int:
	dp = [1] + [0] * S

	for a in arr:
		for s in range(S, a - 1, -1):
			dp[s] += dp[s - a]

	return dp[S]
```

#### Complexity Analysis

The time and space complexity is exactly same as that of the subset sum problem.
Hence, the time complexity is $O(n*S)$, where $n$ is the size of $arr$ and the space complexity is $O(S)$.

### Minimum Subset Sum Difference

<iframe width="560" height="315" src="https://www.youtube.com/embed/-GtpxG6l_Mc?si=_XYY0VU6PA6INhQt" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a list of numbers $arr$, return the minimum absolute difference of the sum of two partitions of the $arr$.

**Input:**
$arr=[1,6,11,5]$

**Output:** $1$

**Explanation:** The two partitions are $[1,6,5]$ and $[11]$, the absolute difference of sum of partitions is $1$. This is the minimum possible difference.

#### Similarity to Equal Sum Partition

In equal sum partition problem, there was a list of items, $arr$, and the $sum$ was derived from the sum of the $arr$.
In that problem, the goal was to find two partitions for which sum $s_1=s_2=\frac {sum(arr)} 2$, or $s_1-s_2=0$. 
Here, the goal is to find the minimum absolute value of $s_1-s_2$.
We know that $s_1+s_2=s$, so, $s_1=s-s_2$, substituting the value of $s_1$ in above equation, gives $s-2s_2$.
Hence, we have to find the value of $|s-2s_2|$.

If $s_2$ < $\frac s 2$, then $s-2s_2\ge0$. Hence, the minimum value will occur for the largest possible $s_2$ smaller than $\frac s 2$.

#### Code Variation

**Initialization:** We only require the last row of the $dp$ matrix of subset sum, as this will give us the candidate values for $s_2$.

|     | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4   | T   | T   | F   | F   | F   | T   | T   | T   | F   | F   | F   | T   |

The most suitable candidate is the last `True` column.

```python
def minimum_subset_sum_difference(arr: List[int]) -> int:
	n = len(arr)
	S = sum(arr)
	S_half = S // 2
	dp = [[-1] * (S_half + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for s in range(S_half + 1):
			if i == 0:
				dp[i][s] = False

			if s == 0:
				dp[i][s] = True

	for i in range(1, n + 1):
		for s in range(1, S_half + 1):
			if arr[i - 1] <= s:
				dp[i][s] = dp[i - 1][s - arr[i - 1]] or dp[i - 1][s]
			else:
				dp[i][s] = dp[i - 1][s]

	for index, value in enumerate(dp[n]):
		if value:
			s_1 = index
	
	return S - 2 * s_1
```

**Space Optimization:** The code is refactored and simplified.

```python
def minimum_subset_sum_difference(arr: List[int]) -> int:
	S = sum(arr)
	S_half = S // 2

	# Initialization has been simplified
	dp_previous = [True] + [False] * S_half

	for a in arr:
		dp_current = [True] + [False] * S_half
	
		for s in range(1, S_half + 1):
			if a <= s:
				dp_current[s] = dp_previous[s - a] or dp_previous[s]
			else:
				dp_current[s] = dp_previous[s]

		dp_previous = dp_current

	for index, value in enumerate(dp_previous):
		if value:
			s_1 = index
	
	return S - 2 * s_1
```

```python
def minimum_subset_sum_difference(arr: List[int]) -> int:
	S = sum(arr)
	S_half = S // 2
	dp = [True] + [False] * S_half

	for a in arr:
		for s in range(S_half, a - 1, -1):
			dp[s] |= dp[s - a]

	for index, value in enumerate(dp):
		if value:
			s_1 = index
	
	return S - 2 * s_1
```

#### Complexity Analysis

The time complexity is same as that of the subset sum and with the additional for loop it is, $O(n*S)+O(S)=O(n*S)$.
The space complexity is unchanged and is $O(S)$.

### Count of Subsets with a Given Difference

<iframe width="560" height="315" src="https://www.youtube.com/embed/ot_XBHyqpFc?si=MXMezLX02Ta0MMga" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a list of numbers $arr$ and a value $diff$, return the number of ways to choose two partitions of $arr$ whose difference is equal to the given $diff$.

**Input:**
$arr=[1,1,2,3]$
$diff=1$

**Output:** $3$

**Explanation:** There are only $3$ possible ways to choose the two partitions whose $diff$ is $1$.
- $[1,2]$ and $[1,3]$.
- $[1,1,2]$ and $[3]$.
- $[1,1,3]$ and $[2]$.

#### Similarity to Minimum Subset Sum Difference and Count of Subsets with a Given Sum

In minimum subset sum difference problem, it was asked to find the minimum difference between any two subsets. Here, the difference is given already and is asked to find the count of such possible partition with the given difference.

Instead of finding the minimum absolute value of $s_1-s_2$, we have to find $s_1$ and $s_2$ such that $|s_1-s_2|=diff$.
We know that $s_1+s_2=s$, so, $s_1=s-s_2$, substituting the value of $s_1$ in above equation, gives $s-2s_2=diff$. Rearranging the equation gives, $s_2=\frac {s-diff} 2$.

Hence, the goal is to find the count of partition with sum $=\frac {s-diff} 2$.
This is exactly same as finding the count of subsets with a given sum problem.

#### Code Variation

**Initialization:** Since $s$ can range from $0$ to $\frac {s-diff} 2=\frac {7-1} 2=3$, create a matrix for $n=4$ and $s=3$, where $n$ is the size of the $arr$.

|     | 0   | 1   | 2   | 3   |
| --- | --- | --- | --- | --- |
| 0   | 1   | 0   | 0   | 0   |
| 1   | 1   |     |     |     |
| 2   | 1   |     |     |     |
| 3   | 1   |     |     |     |
| 4   | 1   |     |     |     |

- When $sum$ is $0$ and $arr$ is of any length, then it is always possible to construct a subset of $arr$ whose sum is $0$. There is only one such subset which is an empty subset ($\phi$).
- When $sum$ is any number and $arr$ is of size $0$, then it is never possible to construct a subset whose sum is equal to given $sum$, except when size of $arr$ is $0$.

```python
def count_of_subsets_with_a_given_diff(arr: List[int], diff: int) -> int:
	n = len(arr)
	S = (sum(arr) - diff) // 2
	dp = [[-1] * (S + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for s in range(S + 1):
			if i == 0:
				dp[i][s] = 0

			if s == 0:
				dp[i][s] = 1

	for i in range(1, n + 1):
		for s in range(1, S + 1):
			if arr[i - 1] <= s:
				dp[i][s] = dp[i - 1][s - arr[i - 1]] + dp[i - 1][s]
			else:
				dp[i][s] = dp[i - 1][s]

	return dp[n][S]
```

**Space Optimization:** The code is refactored and simplified.

```python
def count_of_subsets_with_a_given_diff(arr: List[int], diff: int) -> int:
	n = len(arr)
	S = (sum(arr) - diff) // 2
	
	# Initialization has been simplified
	dp_previous = [1] + [0] * S

	for a in arr:
		dp_current = [1] + [0] * S
	
		for s in range(1, S + 1):
			if a <= s:
				dp_current[s] = dp_previous[s - a] + dp_previous[s]
			else:
				dp_current[s] = dp_previous[s]

		dp_previous = dp_current

	return dp_previous[S]
```

```python
def count_of_subsets_with_a_given_diff(arr: List[int], diff: int) -> int:
	S = (sum(arr) - diff) // 2
	return count_of_subsets_with_a_given_sum(arr, S)
```
#### Complexity Analysis

The time and space complexity is exactly same as that of the count of subsets with a given sum problem.
Hence, the time complexity is $O(n*S)$, where $n$ is the size of $arr$ and the space complexity is $O(S)$.

### Target Sum

<iframe width="560" height="315" src="https://www.youtube.com/embed/Hw6Ygp3JBYw?si=l_O4VmT1cw9PvmI7" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a list of non-negative integers, $arr$, and a target sum $target$. You have two symbols $+$ and $-$. For each integer, you should choose one from $+$ and $-$ as its sign. Find out the number of ways to assign these symbols to make sum of integers equal to $target$.

**Input:**
$arr=[1,1,1,1,1]$
$target=3$

**Output:** $5$

**Explanation:** There are only $5$ ways to assign symbols to make the sum of $arr$ be $target=3$.
- $-1+1+1+1+1=3$
- $+1-1+1+1+1=3$
- $+1+1-1+1+1=3$
- $+1+1+1-1+1=3$
- $+1+1+1+1-1=3$

#### Similarity to Count of Subsets with a Given Difference

The idea is to split the $arr$ into two groups, one group containing integers with $+$ symbol and the other group containing integers with $-$ symbol.

Hence, this problem is now reduced exactly to count of subsets with a given difference problem.

#### Code Variation

The code exactly same as that of the count of subsets with a given difference problem.

```python
def target_sum(arr: List[int], target: int) -> int:
	n = len(arr)
	S = (sum(arr) - target) // 2
	dp = [[-1] * (S + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for s in range(S + 1):
			if i == 0:
				dp[i][s] = 0

			if s == 0:
				dp[i][s] = 1

	for i in range(1, n + 1):
		for s in range(1, S + 1):
			if arr[i - 1] <= s:
				dp[i][s] = dp[i - 1][s - arr[i - 1]] + dp[i - 1][s]
			else:
				dp[i][s] = dp[i - 1][s]

	return dp[n][S]
```

**Space Optimization:** The code is refactored and simplified.

```python
def target_sum(arr: List[int], target: int) -> int:
	n = len(arr)
	S = (sum(arr) - target) // 2
	
	# Initialization has been simplified
	dp_previous = [1] + [0] * S

	for a in arr:
		dp_current = [1] + [0] * S
	
		for s in range(1, S + 1):
			if a <= s:
				dp_current[s] = dp_previous[s - a] + dp_previous[s]
			else:
				dp_current[s] = dp_previous[s]

		dp_previous = dp_current

	return dp_previous[S]
```

```python
def target_sum(arr: List[int], target: int) -> int:
	return count_of_subsets_with_a_given_diff(arr, target)
```
#### Complexity Analysis

The time and space complexity is exactly same as that of the count of subsets with a given difference problem.
Hence, the time complexity is $O(n*S)$, where $n$ is the size of $arr$ and the space complexity is $O(S)$.