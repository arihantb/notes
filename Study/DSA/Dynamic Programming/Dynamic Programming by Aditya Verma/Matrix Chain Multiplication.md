---
author: Arihant Bedagkar
title: matrix-chain-multiplication
created on: 13-09-2023, 11:43 PM
tags:
  - aditya_verma
  - dynamic_programming
  - matrix_chain_multiplication
---
## Matrix Chain Multiplication Problem

<iframe width="560" height="315" src="https://www.youtube.com/embed/D7AFvtnDeMU?si=orPD_tvrtUR15E4P" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Given the dimension of a sequence of matrices in an array $arr$, where the dimension of the $i^{th}$ matrix is $arr[i-1]*arr[i]$. Find the most efficient way to multiply these matrices together such that the total number of element multiplications is minimum.

**Input:**
$arr=[40,20,30,10,30]$

**Output:** $23000$

**Explanation:** There are $4$ matrices of dimensions $A=40×20$, $B=20×30$, $C=30×10$, $D=10×30$.  
The minimum number of multiplications are obtained by putting parenthesis in following way $(A(BC))D$.
$BC=20*30*10=6000$
$(A(BC))=40*20*10=8000$
$(A(BC))D=40*10*30=12000$
The minimum is $6000+8000+12000=26000$.

## Approaches to Solve Matrix Chain Multiplication Problem

**General Format:** We will look into the explanation later.

```python
# The problem may give an array or a string
def general_format_for_mcm_problems(arr: List[int]) -> int:
	n = len(arr)

	# Initialization dp of size n x n
	dp = [[0] * (n + 1) for _ in range(n + 1)]

	# `i` should be traversed from bottom to top
	# The range of `i` is fixed but the boundary values may change
	for i in range(n, -1, -1):
		# `j` should be traversed from `i + 1` to `n - 1`
		# The range of `j` is fixed but the boundary values may change
		for j in range(i + 1, n):
			# The initial value may change depending on the problem
			dp[i][j] = inf

			# `k` should be traversed from `i` to `j - 1`
			# The range of `k` is dependent on the question
			for k in range(i, j):
				# dp[i][k] + dp[k + 1][j] is fixed
				# `cost_fn` is the function of calculating the smallest valid input
				# The final result, dp[i][j], is aggregated based on some function
				dp[i][j] = min(dp[i][j], dp[i][k] + dp[k + 1][j] + cost_fn)

	# The return value is of the format dp[end_value_of_i][end_value_of_j]
	# `end_value_of_i` denotes the last value of `i` in its for loop
	# `end_value_of_j` denotes the last value of `j` in its for loop
	return dp[0][n - 1]
```

### Recursive Solution of Matrix Chain Multiplication

<iframe width="560" height="315" src="https://www.youtube.com/embed/kMK148J9qEE?si=rmfOLyn-ZbvvaQb3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Steps to Solve the Problem Recursively

1. Choose two indices, $i$ towards the left end and $j$ towards the right end. Find the smallest valid value of $i$ and largest valid value of $j$.
2. Write a base condition with the smallest invalid input.
3. Introduce a new index $k$, where, $i<=k<j$ and break the problem of $f(i,j)$ into $f(i,k)$ and $f(k+1,j)$.
4. Calculate the result of $f(i,k)$ and $f(k+1,j)$ function calls and the actual result of the smallest valid input. Let's call this as *intermediate result*.
6. Update the global `result` variable based on this *intermediate result*.

#### Final Code

```python
def recursive(arr: List[int], i: int, j: int) -> int:
	if i == j:
		return 0

	result = inf

	for k in range(i, j):
		result = min(result, recursive(arr, i, k) + recursive(arr, k + 1, j) + arr[i - 1] * arr[k] * arr[j])
		
	return result
```

#### Complexity Analysis

Let $T(n)$ be the total number of ways to place parentheses in the matrix chain, where $T(n)$ is defined as
$$T(n)=\begin{cases}\displaystyle\sum_{i=1}^{n−1} ​T(i)+T(n−i)&n\ge2\\1&n=1\end{cases}$$
On solving the above recurrence relation, we get $T(n)=O(2^n)$ which grows at an exponential rate. Hence, the time complexity is $O(2^n)$.

For space complexity, the main consideration is the recursive function call stack, which will have a maximum depth of $n$. Therefore, the space complexity is $O(n)$.

### Memoization Solution of Matrix Chain Multiplication

<iframe width="560" height="315" src="https://www.youtube.com/embed/9uUVFNOT3_Y?si=5l8O_1fsIBrHcW5G" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Steps to Memoize the Recursive Solution

Add the following line after base condition to check if we have already computed the result of the function call with the given parameters, if yes, then we return the already computed result stored in $dp[i][j]$.

```python
if dp[i][j] != -1:
	return dp[i][j]
```

2. Replace the global `result` variable with $dp[i][j]$.

```python
if i >= j:
	dp[i][j] = 0

dp[i][j] = inf

for k in range(i, j):
	dp[i][j] = min(dp[i][j], memoization(arr, i, k) + memoization(arr, k + 1, j) + arr[i - 1] * arr[k] * arr[j])

return dp[i][j]
```

#### Final Code

```python
memo = {}

def memoization(arr: List[int], i: int, j: int) -> int:
	if i == j:
		memo[(i, j)] = 0

	if memo[(i, j)] != -1:
		return memo[(i, j)]

	memo[(i, j)] = inf

	for k in range(i, j):
		memo[(i, j)] = min(memo[(i, j)], memoization(arr, i, k) + memoization(arr, k + 1, j) + arr[i - 1] * arr[k] * arr[j])

	return memo[(i, j)]
```

#### Complexity Analysis

In the function we are iterating from $1$ to $n-1$ which costs $O(n)$ and in each iteration, it takes $O(n^2)$ time to calculate the answer of left and right sub-problems. Hence, the overall time complexity is $O(n^3)$.
The space complexity of the function depends on the $dp$ matrix. The size of the matrix is defined by the maximum value of $n$. Thus, the space complexity is $O(n^2)$.

### Tabulation Solution of Matrix Chain Multiplication

In tabulation, we create the matrix of same size we created earlier in memoization approach.
Let's look at the matrix below for $n=5$,

|     | 0   | 1   | 2   | 3   | 4         | 5         |
| --- | --- | --- | --- | --- | --------- | --------- |
| 0   | -   | -   | -   | -   | -         | -         |
| 1   | -   | x   |     |     |           | $p_{1,5}$ |
| 2   | -   | -   | x   |     | $p_{2,4}$ |           |
| 3   | -   | -   | -   | x   |           |           |
| 4   | -   | -   | -   | -   | x         |           |
| 5   | -   | -   | -   | -   | -         | x         |

Here, $p_{2,4}$ is a sub-problem which gives the minimum cost of multiplication for $i=2$ and $j=4$, similarly, $p_{1,5}$ is the minimum cost of multiplication for the given problem.
The cells marked in `x` are reserved for initialization.

#### Steps to Tabulate the Memoized Code

1. Replace the base condition with $dp$ matrix initialization.

|     | 0   | 1   | 2   | 3   | 4   | 5   |
| --- | --- | --- | --- | --- | --- | --- |
| 0   | -   | -   | -   | -   | -   | -   |
| 1   | -   | 0   |     |     |     |     |
| 2   | -   | -   | 0   |     |     |     |
| 3   | -   | -   | -   | 0   |     |     |
| 4   | -   | -   | -   | -   | 0   |     |
| 5   | -   | -   | -   | -   | -   | 0   |

```python
for i in range(n + 1):
	dp[i][i] = 0
```

2. Replace the function calls with $dp$.

```python
dp[i][j] = min(dp[i][j], dp[i][k] + dp[k + 1][j] + arr[i - 1] * arr[k] * arr[j])
```

3. Remove the computed result check.
4. Write the choice diagram code inside the `for` loop nested up to $d$ dimensions of the matrix. Also, replace the variables accordingly.

```python
for i in range(n, 0, -1):
	for j in range(i + 1, n):
		dp[i][j] = inf

		for k in range(i, j):
			dp[i][j] = min(dp[i][j], dp[i][k] + dp[k + 1][j] + arr[i - 1] * arr[k] * arr[j])
```

**Note:** Since the value $dp[k+1][j]$ is dependent on the next row's value, the outer for loop should be traversed in reverse, i.e. the bottom rows should be filled prior to filling the top rows.

#### Final Code

```python
def tabulation(arr: List[int]) -> int:
	n = len(arr)
	dp = [[0] * (n + 1) for _ in range(n + 1)]

	for i in range(n, 0, -1):
		for j in range(i + 1, n):
			dp[i][j] = inf
	
			for k in range(i, j):
				dp[i][j] = min(dp[i][j], dp[i][k] + dp[k + 1][j] + arr[i - 1] * arr[k] * arr[j])

	return dp[1][n]
```

#### Complexity Analysis

The time and space complexity are exactly same as that of the memoization approach. Hence, the time complexity is $O(n^3)$ and space complexity is $O(n^2)$.
There are no recursive function calls, hence no additional recursive call stack space.

**Note:** Here further space optimization is not possible, because $i^{th}$ row is dependent on $k^{th}$ row, where $k$ ranges between $[i, j)$.

## List of Problem Variations

- [Palindrome Partitioning](Matrix%20Chain%20Multiplication.md#Palindrome%20Partitioning): [Leetcode](https://leetcode.com/problems/palindrome-partitioning-ii/)
- [Evaluate Expression to True](Matrix%20Chain%20Multiplication.md#Evaluate%20Expression%20to%20True): [CodingNinjas](https://www.codingninjas.com/studio/problems/problem-name-boolean-evaluation_1214650?leftPanelTab=0)
- [Egg Drop](Matrix%20Chain%20Multiplication.md#Egg%20Drop): [Leetcode](https://leetcode.com/problems/super-egg-drop/)

### Palindrome Partitioning

<iframe width="560" height="315" src="https://www.youtube.com/embed/szKVpQtBHh8?si=qaTogw3FtsFsba8Z" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/fOUlNlawdAU?si=wYNv3mOqgyu3uDw9" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a string $s$, find the minimum number of partitions such that every string after the partition is a palindrome.

**Input:**
$s=madame$

**Output:** $1$

**Explanation:** The string can be partitioned as $madam|e$, hence the minimum number of partitions required are $3$.

#### Similarity to MCM

In MCM problem, we had to find the cost of multiplication of matrices. The elements of the $arr$ were the dimension of the matrix. Here, instead of the cost of multiplication, we have to find the minimum number of partitions to make the partitioned substrings palindrome.

The general idea of MCM problem is to break the problem from $f(i,j)$ to $f(i,k)$ and $f(k+1,j)$ and accumulate the result of both the subproblems. Here, the result of each subproblem will tell us the minimum partitions for that string. Example, $f(i,k)$ will return the minimum partitions for string $s[i:k+1]$.

#### Code Variation

**Recursive Code:**

```python
def palindrome_partitioning(s: str) -> int:
	def recursion(i: int, j: int) -> int:
		if s[i:j + 1] == s[i:j + 1][::-1]:
			return 0

		result = inf

		for k in range(i, j):
			result = min(result, recursion(i, k) + recursion(k + 1, j) + 1)
	
	    return result

	return recursion(0, len(s) - 1)
```

**Memoized Code:**

```python
def palindrome_partitioning(s: str) -> int:
	def memoization(i: int, j: int) -> int:
		if s[i:j + 1] == s[i:j + 1][::-1]:
			return 0

		if (i, j) in memo:
			return memo[(i, j)]

		memo[(i, j)] = inf

		for k in range(i, j):
			memo[(i, j)] = min(memo[(i, j)], memoization(i, k) + memoization(k + 1, j) + 1)
	
	    return memo[(i, j)]

	memo = {}
	return memoization(0, len(s) - 1)
```

**Tabulated Code:**
Initialization is exactly the same as that of the MCM problem.

If the string $s[i:j+1]$ is a palindrome then we don't need to make any further partition, hence, if that is true, $dp[i][j]=0$.
Also, the cost function would be $1$, increasing the current count of partitions by $1$.

```python
def palindrome_partitioning(s: str) -> int:
    n = len(s)
    dp = [[0] * (n + 1) for _ in range(n + 1)]

    for i in range(n - 1, -1, -1):
        for j in range(i + 1, n):
	        if s[i:j + 1] == s[i:j + 1][::-1]:
		        dp[i][j] = 0
		        continue

            dp[i][j] = inf

            for k in range(i, j):
                dp[i][j] = min(dp[i][j], dp[i][k] + dp[k + 1][j] + 1)

    return dp[0][n - 1]
```

#### Complexity Analysis

The time complexity of recursive solution is $O(n*2^n)$.
The space complexity of recursive solution is $O(n)$, which is the recursive call stack space.

The time and space complexity of both the memoized and tabulated solutions are exactly the same as that of the MCM problem.
Hence, the time complexity of both the solutions is $O(n^3)$.
The space complexity of both the solutions is $O(n^2)$.

#### Further Optimization

Things that are optimized:
- Instead of checking each substring $s[i:j+1]$ for palindrome, which takes $O(n)$ time, we create a `is_palindrome` matrix that stores the information if $s[i:j+1]$ is a palindrome. The rows of this matrix indicates the index $i$ and the column of this matrix indicates index $j$. Hence, `is_palindrome[i][j]` tells whether the string $s[i:j+1]$ is palindrome.
- The 2-D $dp$ matrix is changed to 1-D, because, instead of checking palindromes for arbitrary strings $s[i:j+1]$, we can check palindromes for suffix strings $s[i:n]$. Instead of considering all possible substrings, if we can determine the minimum cuts for the suffixes starting at each position, then the solution for the entire string can be derived from those results.
- The three nested for loops are replaced by two nested for loops, because, instead of partitioning the string $s$ into two parts and counting the minimum cuts for each part individually, the cuts required by left part is minimum cuts required by right part $+$ $1$. The right part is the suffix and the left part is the prefix.

To build the `is_palindrome` matrix:
- Initialize it with all `False` values.
- Conditions for `is_palindrome[i][j]` to be `True`:
	- $s[i]=s[j]$: The first and last character of the substring $s[i:j+1]$ are equal.
	- $j-i<2$: The length of the substring $s[i:j+1]$ is less than $2$, this indicates that the substring $s[i:j+1]$ is a palindrome (any substring of length $<2$ is a palindrome).
	- `is_palindrome[i + 1][j - 1]`: The substring except the first and last character, $s[i+1:j]$ is a palindrome.

Explanation of `dp[i] = min(dp[i], dp[j + 1] + 1)`:
- $dp[i]$ stores the minimum cuts to partition the suffix of the string $s$ starting from index $i$, $s[i:n]$.
- $dp[j+1]$ stores the minimum cuts to partition the suffix of the string $s$ starting from index $j+1$, $s[j+1:n]$.
- Since we already found out that $s[i:j+1]$ is a palindrome, then the cuts required for the substring $s[i:n]$ is equal to $1$ $+$ the minimum number of cuts required to partition the substring $s[j+1:n]$.

The following code adds an extra cut when the whole string is palindrome, hence, when returning we subtract $1$.

```python
def palindrome_partitioning(s: str) -> int:
	n = len(s)
	is_palindrome = [[False] * (n + 1) for i in range(n + 1)]
	dp = [0] * (n + 1)

	for i in range(n - 1, -1, -1):
		dp[i] = inf

		for j in range(i, n):
			if s[i] == s[j] and (j - i < 2 or is_palindrome[i + 1][j - 1]):
				is_palindrome[i][j] = True
				dp[i] = min(dp[i], dp[j + 1] + 1)

	return dp[0] - 1
```

Now, the time complexity is reduced from $O(n^3)$ to just $O(n^2)$.
The space complexity remains the same as $O(n^2)$ because of the `is_palindrome` matrix.

### Evaluate Expression to True

#### Problem Statement

Given an expression $s$, consisting of operands (`T` or `F`) and operators (`&`, `|` or `^`). Find the number of ways to parenthesize $s$, such that it will evaluate to true.

**Input:**
$s=F|T\wedge F$

**Output:** $2$

**Explanation:** There are $2$ ways to parenthesize the expression to evaluate it to true:
- $(F|T)\wedge (F)$
- $(F)|(T\wedge F)$

#### Similarity to MCM

Similar to MCM problem, we have to insert parenthesis in between the expression such that the result of the expression is evaluated to true.

There are two changes:
- The range of $k$ will change to $[i+1,j)$ and will increment by $2$ in each iteration. Because, $k$ should be such that the left expression, $s[i:k]$ and the right expression, $s[k+1:j+1]$, can be evaluated separately and combined using the operator denoted by $s[k]$ to give the final result of expression $s[i:j+1]$.
- The dimensions of the $dp$ matrix will change to $n$ x $n$ x $2$. The first two dimensions have the same logic as MCM problem, where $dp[i][j]$ stores the values of expression $s[i:j+1]$ and the third dimension stores the number of ways to evaluate the expression $s[i:j+1]$ as true and false.

Instead of creating one matrix of dimensions $n$ x $n$ x $2$. Let's create two matrices of dimensions $n$ x $n$ for simplicity.

The need for two different matrices is because, when evaluating the left and right operands with the $\wedge$ as an operator, the result of the operation is true only when either of the operand is true and the other is false, i.e. $T\wedge F=F\wedge T=T$. Here we need to have a count of expressions that evaluate as false also.

#### Code Variation

**Recursive Code:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/pGVguAcWX4g?si=rIdCw-pnTYReh1Ti" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

**Note:** The recursive calls have been optimized from $4$ calls to $2$ calls, because, for `left_true` and `left_false`, there are two identical calls with same values of $i$ and $j$, the difference is that one call returns the `true_count` and the other returns the `false_count`. Hence, these $4$ calls can be merged to $2$ calls, with each call returning both the `true_count` and `false_count`.

```python
def evaluate_expression_to_true(s: str) -> int:
	def recursion(i: int, j: int) -> int:
		if i == j:
			return [1, 0] if s[i] == 'T' else [0, 1]
	
		true_count = false_count = 0
	
		for k in range(i + 1, j, 2):
			left_true, left_false = recursion(i, k - 1)
			right_true, right_false = recursion(k + 1, j)
	
			if s[k] == '&':
				true_count += left_true * right_true
				false_count += left_true * right_false + left_false * right_true + left_false * right_false
			elif s[k] == '|':
				true_count += left_true * right_false + left_false * right_true + left_true * right_true
				false_count += left_false * right_false
			elif s[k] == '^':
				true_count += left_true * right_false + left_false * right_true
				false_count += left_true * right_true + left_false * right_false
	
		return [true_count, false_count]

	return recursion(0, len(s) - 1)[0]
```

**Memoized Code:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/bzXM1Zond9U?si=x-5n-F5XnL6dKypk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

```python
def evaluate_expression_to_true(s: str) -> int:
	def memoization(i: int, j: int) -> int:
		if i == j:
			return [1, 0] if s[i] == 'T' else [0, 1]
	
		if (i, j) in memo:
			return memo[(i, j)]
	
		true_count = false_count = 0
	
		for k in range(i + 1, j, 2):
			left_true, left_false = memoization(i, k - 1)
			right_true, right_false = memoization(k + 1, j)
	
			if s[k] == '&':
				true_count += left_true * right_true
				false_count += left_true * right_false + left_false * right_true + left_false * right_false
			elif s[k] == '|':
				true_count += left_true * right_false + left_false * right_true + left_true * right_true
				false_count += left_false * right_false
			elif s[k] == '^':
				true_count += left_true * right_false + left_false * right_true
				false_count += left_true * right_true + left_false * right_false
	
		memo[(i, j)] = [true_count, false_count]
		return memo[(i, j)]

	memo = {}
	return memoization(0, len(s) - 1)
```

**Tabulated Code:**
**Initialization:** Create two identical matrices for $n=5$, where $n$ is the length of the expression $s$. These two matrix stores the number of ways to evaluate the expression as true and false. Let's call these matrices, `dp_true` and `dp_false`.

|     | 0   | 1   | 2   | 3   | 4   | 5   |
| --- | --- | --- | --- | --- | --- | --- |
| 0   | x   |     |     |     |     |     |
| 1   |     | x   |     |     |     |     |
| 2   |     |     | x   |     |     |     |
| 3   |     |     |     | x   |     |     |
| 4   |     |     |     |     | x   |     |
| 5   |     |     |     |     |     | x   |

The cells marked in `x` have value derived based on the value of $s[i][j]$. For example, `dp_true[i][j] = 1` if  `s[i][j] = 'T'` and `dp_false[i][j] = 1` `s[i][j] = 'F'`.

Let's name some of the terms:
- Count of left expressions which evaluates to true: $LT$.
- Count of left expressions which evaluates to false: $LF$.
- Count of right expressions which evaluates to true: $RT$.
- Count of right expressions which evaluates to false: $RF$.

Logic to count the number of ways to evaluate an expression as true:
- When the operator is `&`:
	- `dp_true` will contain the count of operations where both the left and right operands are `True`. Hence, the count $=LT*RT$.
	- `dp_false` will contain the count of operations where either of the left or right or both the operands is/are `False`. Hence, the count $=LT*RF+LF*RT+LF*RF$.
- When the operator is `|`:
	- `dp_true` will contain the count of operations where either of the left or right or both the operands is/are `True`. Hence, the count $=LT*RF+LF*RT+LT*RT$.
	- `dp_false` will contain the count of operations where both the left and right operands are `False`. Hence, the count $=LF*RF$.
- When the operator is `^`:
	- `dp_true` will contain the count of operations where either of the left or right operands is `True`. Hence, the count $=LT*RF+LF*RT$.
	- `dp_false` will contain the count of operations where both the left and right operands are either `True` or `False`. Hence, the count $=LT*RT+LF*RF$.

```python
def evaluate_expression_to_true(s: str) -> int:
	n = len(s)
	dp_true = [[0] * (n + 1) for _ in range(n + 1)]
	dp_false = [[0] * (n + 1) for _ in range(n + 1)]
	
	for i in range(n - 1, -1, -1):
		dp_true[i][i] = s[i] == 'T'
		dp_false[i][i] = s[i] == 'F'
	
		for j in range(i + 1, n):
			for k in range(i + 1, j, 2):
				left_true = dp_true[i][k - 1]
				left_false = dp_false[i][k - 1]
				right_true = dp_true[k + 1][j]
				right_false = dp_false[k + 1][j]
	
				if s[k] == '&':
					dp_true[i][j] += left_true * right_true
					dp_false[i][j] += left_true * right_false + left_false * right_true + left_false * right_false
				elif s[k] == '|':
					dp_true[i][j] += left_true * right_false + left_false * right_true + left_true * right_true
					dp_false[i][j] += left_false * right_false
				elif s[k] == '^':
					dp_true[i][j] += left_true * right_false + left_false * right_true
					dp_false[i][j] += left_true * right_true + left_false * right_false
	
	return dp_true[0][n - 1]
```

#### Complexity Analysis

The time complexity of recursive solution is $O(n*2^n)$.
The space complexity of recursive solution is $O(n)$, which the recursive call stack space.

The time complexity of both the memoized and tabulated solutions is $O(n^3)$.
The space complexity of both the memoized and tabulated solutions is $O(n^2)$.

### Scramble String

#### Problem Statement

Given two strings $s$ and $t$ of the same length, find if $t$ is a scrambled string of $s$. String $s$ can be scrambled to get string $t$ using the following algorithm:
1. If the length of the string is $1$, stop.
2. If the length of the string is $>1$, do the following:
    - Split the string into two non-empty substrings at a random index, i.e., if the string is $s$, divide it to $x$ and $y$ where $s=x+y$.
    - Randomly decide to swap the two substrings or to keep them in the same order. i.e., after this step, $s$ may become $s=x+y$ or $s=y+x$.
    - Apply step 1 recursively on each of the two substrings $x$ and $y$.

**Input:**
$s=great$
$t=rgeat$

**Output:** `True`

**Explanation:** The string $s$ can be broken down as following:
```mermaid
flowchart TD
	id1(great)
	id2(gr)
	id3(eat)
	id4(g)
	id5(r)
	id6(e)
	id7(at)
	id8(a)
	id9(t)

	id1 --> id2
	id1 --> id3
	id2 --> id4
	id2 --> id5
	id3 --> id6
	id3 --> id7
	id7 --> id8
	id7 --> id9
```

and can be combined as following to get string $t$:
```mermaid
flowchart TD
	id1(rgeat)
	id2(rg)
	id3(eat)
	id4(g)
	id5(r)
	id6(e)
	id7(at)
	id8(a)
	id9(t)

	id2 --> id1
	id3 --> id1
	id4 --> id2
	id5 --> id2
	id6 --> id3
	id7 --> id3
	id8 --> id7
	id9 --> id7
```

#### Similarity to MCM

In MCM problem, the partitions of matrices gave us the cost of multiplication of matrices. Here, the partitions of string will decide if the string $s$ can be scrambled to get string $t$.

Here the subproblem is to check whether the split parts of string $s$ are scrambled strings of substrings of $t$ split at the same index. Example, if $s$ is split into $s'=gr$ and $s''=eat$ at index $2$, then there are two possibilities of scrambled strings,
- $s'+s''=great$.
- $s''+s'=eatgr$.
When string $t=rgeat$ is split at index $2$, gives, $t'=rg$ and $t''=eat$ and when string $t=eatrg$ is split at index $n-2=5-2=3$, gives, $t'=eat$ and $t''=rg$.
Hence, we need to check either of the two conditions:
- If $t'$ is scrambled string of $s'$ and $t''$ is scrambled string of $s''$.
- If $t'$ is scrambled string of $s''$ and $t''$ is scrambled string of $s'$.

Another optimization step can be to check whether each corresponding split have same set of characters. This is to prune recursion calls.

#### Code Variation

**Recursive Code:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/SqA0o-DGmEw?si=gQaNPCzMt-_jbLpN" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

```python
def scramble_string(s: str, t: str) -> bool:
	if s == t:
		return True

	left_s = left_t = right_t = 0

	n = len(s)

	for i in range(1, n):
		left_s |= 1 << ord(s[i - 1]) - ord('a')
		left_t |= 1 << ord(t[i - 1]) - ord('a')
		right_t |= 1 << ord(t[n - i]) - ord('a')
		
		if left_s == left_t and scramble_string(s[:i], t[:i]) and scramble_string(s[i:], t[i:]):
			return True
			
		if left_s == right_t and scramble_string(s[:i], t[n - i:]) and scramble_string(s[i:], t[:n - i]):
			return True
		
	return False
```

**Memoized Code:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/VyHEglhbm-A?si=K6glMyfSmvjEWpgD" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

```python
memo = {}

def scramble_string(s: str, t: str) -> bool:
	if s == t:
		return True

	left_s = left_t = right_t = 0

	if (s, t) in memo:
		return memo[(s, t)]

	n = len(s)

	for i in range(1, n):
		left_s |= 1 << ord(s[i - 1]) - ord('a')
		left_t |= 1 << ord(t[i - 1]) - ord('a')
		right_t |= 1 << ord(t[n - i]) - ord('a')

		if left_s == left_t and scramble_string(s[:i], t[:i]) and scramble_string(s[i:], t[i:]):
			memo[(s, t)] = True
			return True

		if left_s == right_t and scramble_string(s[:i], t[n - i:]) and scramble_string(s[i:], t[:n - i]):
			memo[(s, t)] = True
			return True

	memo[(s, t)] = False
	return False
```

**Tabulated Code:**

The bitmask pruning in tabulated code won't make any optimizations. Hence, we can discard that part.

The outermost loop checks for all possible lengths of the strings. Hence, $l$ determines the current length of the string being observed.
The two nested loops after that checks for all possible starting positions of the strings $s$ and $t$ respectively. Hence, $i$ determines the starting positions of the string $s$ and $j$ determines the starting positions of the string $t$.
The innermost loop checks for all possible scramble strings of length, $1<=k<l$.

![[scramble-string.png]]

$dp[i][j][k]$ tells us about if the string $s$ starting at index $i$ of length $k$ is a scrambled string of the string $t$ starting at index $j$ of length $k$.

Hence, the value of $dp[i][j][l]$ is determined by:
- $dp[i][j][k]$ and $dp[i+k][j+k][l-k]$
- $dp[i][j+l-k][k]$ and $dp[i+k][j][l-k]$

```python
def scramble_string(s: str, t: str) -> bool:
	n = len(s1)
	dp = [[[False] * (n + 1) for _ in range(n + 1)] for _ in range(n + 1)]

	for l in range(1, n + 1):
		for i in range(n - l, -1, -1):
			for j in range(n - l, -1, -1):
				dp[i][j][1] = s1[i] == s2[j]
				
				for k in range(1, l):
					if (dp[i][j][k] and dp[i + k][j + k][l - k]) or (dp[i][j + l - k][k] and dp[i + k][j][l - k]):
						dp[i][j][l] = True
						break

	return dp[0][0][n]
```

#### Complexity Analysis

The time complexity of the recursive solution is $O(5^n)$, where $n$ is the length of any of the string, because each function call has $4$ recursive calls and $1$ for loop. The space complexity of the recursive code is $O(n)$, which is basically the stack space.

The time complexity of both the memoized and tabulated solutions is equal to $O(n^4)$, because for each character in string $s$ we are trying all possible splits which takes $O(n^2)$ and for each split we check recursively check if substrings are scrambled versions of each other, hence $O(n^2)$. Hence, overall time complexity is $O(n^4)$. Similarly, for tabulated solution, we have $4$ nested for loops.
The space complexity of the memoized solution is equal to $O(n^4)$. In the worst case, the map can store all possible substrings of the two strings, which takes $O(n^4)$ space. For tabulated solution, we have $3$ dimension $dp$ matrix, hence $O(n^3)$.

**Note:** The memoized solution is faster than tabulated solution even though they have same time complexities because of the characters comparison using bitmask which prunes the recursive calls.

### Egg Drop

#### Problem Statement

Given $e$ identical eggs and a building with $f$ floors labeled from $1$ to $f$. Find the minimum number of drops that you need to determine with certainty what the value of critical floor is.

There exists a floor $k$, called as critical floor, where $0<=k<=f$ such that any egg dropped at a floor higher than $k$ will break, and any egg dropped at or below floor $k$ will not break.

Each move, an unbroken egg maybe dropped from any floor $x$ (where $1<=x<=f$). If the egg breaks, it can no longer be used. However, if the egg does not break, it may be reused in future moves.

**Input:**
$e=2$
$f=6$

**Output:** $3$

**Explanation:** Drop the egg on floor $3$.
- If the egg breaks, then we start checking for critical floor starting at floor $1$. Hence, total moves = $1+2=3$.
- If the egg doesn't break, then we know the critical floor is somewhere between floor $4$ and $6$. Now, drop the same egg on floor $5$, which will tell exactly what the critical floor is. Hence, total moves = $1+1=2$.
Maximum of these two moves is the minimum number of moves required, which is $3$.

#### Similarity to MCM

In MCM problem, we split the array into two parts of size $k$ and $n-k$ and solved for each subproblem of size $k$ and $n-k$ and combined the result of these subproblems.
Here also, the floors can be split into two parts of size ~$k$, and find the minimum number of drops for each possible split.
#### Code Variation

**Recursive Code:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/S49zeUjeUL0?si=nikqepIXctGDR7Ew" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

```python
def egg_drop(e: int, f: int) -> int:
	if e == 1 or f in {0, 1}:
		return f

	result = inf

	for k in range(1, f + 1):
		result = min(result, 1 + max(egg_drop(e - 1, k - 1), egg_drop(e, n - k)))

	return result
```

**Memoized Code:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/gr2NtY-2QUY?si=R13P0KvvnHGV3oeG" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

```python
memo = {}

def egg_drop(e: int, f: int) -> int:
	if e == 1 or f in {0, 1}:
		return f

	if (e, f) in memo:
		return memo[(e, f)]

	memo[(e, f)] = inf

	for k in range(1, f + 1):
		memo[(e, f)] = min(memo[(e, f)], 1 + max(egg_drop(e - 1, k - 1), egg_drop(e, n - k)))

	return memo[(e, f)]
```

In the above solution, we find the number of drops for all the floors, and then determine the minimum number of drops. This is highly inefficient method as it involves testing every possible floor. One optimization we can think of is, binary search, because, the floors are in increasing order and the critical floor divides the floors into two parts, the part where the egg breaks and the other where it doesn't. Using binary search we try to find the optimal floor which is likely to give the minimum number of drops.
Hence, following is the memoized solution with binary search.

```python
memo = {}

def egg_drop(e: int, f: int) -> int:
	if e == 1 or f in {0, 1}:
		return f

	if (e, f) in memo:
		return memo[(e, f)]

	memo[(e, f)] = inf
	low, high = 1, f

	while low <= high:
		middle = low + ((high - low) >> 1)
		egg_broken_attempts = egg_drop(e - 1, middle - 1)
		egg_safe_attempts = egg_drop(e, f - middle)

		if egg_broken_attempts < egg_safe_attempts:
			low = middle + 1
		else:
			high = middle - 1

		memo[(e, f)] = min(memo[(e, f)], 1 + max(egg_broken_attempts, egg_safe_attempts))

	return memo[(e, f)]
```

**Tabulated Code:**

**Initialization:** The base case can be used to do the initialization. Here, $i$ and $j$ refers to the number of eggs left and the total number of floors. Hence, $dp[i][j]$ contains the minimum number of drops for $i$ eggs and $j$ floors.

```python
def egg_drop(e: int, f: int) -> int:
	dp = [[0] * (f + 1) for _ in range(e + 1)]

	for i in range(1, e + 1):
		dp[i][1] = 1

	for i in range(1, f + 1):
		dp[1][i] = i

	for i in range(2, e + 1):
		for j in range(2, f + 1):
			dp[i][j] = inf

			for k in range(1, j + 1):
				dp[i][j] = min(dp[i][j], 1 + max(dp[i - 1][k - 1], dp[i][j - k]))

	return dp[e][f]
```

Binary Search Optimization:

```python
def egg_drop(e: int, f: int) -> int:
	dp = [[0] * (f + 1) for _ in range(e + 1)]

	for i in range(e + 1):
		dp[i][1] = 1

	for i in range(f + 1):
		dp[1][i] = i

	for i in range(2, e + 1):
		for j in range(2, f + 1):
			low, high = 1, j
			dp[i][j] = inf

			while low <= high:
				middle = low + ((high - low) >> 1)
				egg_broken_attempts = dp[i - 1][middle - 1]
				egg_safe_attempts = dp[i][j - middle]

				if egg_broken_attempts < egg_safe_attempts:
					low = middle + 1
				else:
					high = middle - 1

				dp[i][j] = min(dp[i][j], 1 + max(egg_broken_attempts, egg_safe_attempts))

	return dp[e][f]
```

Optimization of $k$:
To go one step further, till now, we are still finding the optimal floor $k$ from $1$ to $j$ for each $dp[i][j]$, but, the range of $k$ can be further narrowed down. It can be observed that the optimal floor $k$ for each $dp[i][j]$ increases as $j$ increases. This means that once we get the optimal $k$ for $dp[i][j]$, we can save current $k$ value and start the next round of for-loop directly, instead of initiating $k$ from $0$ again. In this way, in the third for-loop, $k$ will go from $1$ to $f$ only once as $j$ in the second for-loop goes from $1$ to $f$.

```python
def egg_drop(e: int, f: int) -> int:
	dp = [[0] * (f + 1) for _ in range(e + 1)]

	for i in range(1, e + 1):
		dp[i][1] = 1

	for i in range(1, f + 1):
		dp[1][i] = i

	for i in range(2, e + 1):
		k = 1
		
		for j in range(2, f + 1):
			while k < j + 1 and dp[i][j - k] > dp[i - 1][k - 1]:
				k += 1

			dp[i][j] = 1 + dp[i - 1][k - 1]

	return dp[e][f]
```

Space Optimized:

```python
def egg_drop(e: int, f: int) -> int:
	dp_previous = list(range(f + 1))

	for i in range(2, e + 1):
		dp_current = [0, 1] + [0] * (f + 1)
		k = 1
		
		for j in range(2, f + 1):
			while k < j + 1 and dp_current[j - k] > dp_previous[k - 1]:
				k += 1

			dp_current[j] = 1 + dp_previous[k - 1]

		dp_previous = dp_current

	return dp_previous[f]
```

MaxiMin Optimization:
This problem can be framed from the perspective of a [[MiniMax]] problem.
The goal is to minimize the maximum number of drops for the two cases, when egg breaks and when egg doesn't break for each of the floor.
This statement can also be framed in terms of **MaxiMin** problem. Then, the goal is to maximize the minimum number of floors for the two cases, when egg breaks and when egg doesn't break for each of the drop.

More formally,
MiniMax:
$$\text{drops}(f,e)=1+\min_{x\in\{1,2,...,f\}}\max(\text{drops}(x−1,e−1),\text{drops}(f−x,e))$$

MaxiMin:
$$\text{floors}(d,e)=1+\max_{x\in\{1,2,...,f\}}\min(\text{floors}(d-1,e−1),\text{floors}(d−1,e))$$

Assume we need $n$ drops to find the critical floor for $f$ floors and $2$ eggs. Then, the floor you should start with given $2$ eggs is the $n^{th}$ floor.
- If the first egg breaks on the $n^{th}$ floor, you should then try to drop the second egg from $1^{st}$ floor all the way to $(n-1)^{th}$ floor to find the critical floor, then number of drops made is $n$ in the worst case.
- If the first egg doesn't break on the $n^{th}$ floor, you should then try to drop it on the $(n+(n-1))^{th}$ floor, then,
	- If the first egg doesn't break on the $(n+(n-1))^{th}$, you should then try to drop it on the $(n+(n-1)+(n-2))^{th}$ floor, if this continues without breaking, then the number of drops made is also $n$ in the worst case.
	- If the first egg breaks on the $(n+(n-1))^{th}$ floor, you should then try to drop the second egg from $(n+1)^{th}$ floor all the way to $(n+(n-1) - 1)^{th}$ floor to find the critical floor, then the number of drops made is also $n$ in the worst case.

With the above concept, the formula can be derived as follows for $f$ floors and $2$ eggs:

$$\begin{gathered}
n+(n-1)+(n-2)+\ ...\ +2+1\ge f\\
\frac {n*(n+1)} 2\ge f\\
n^2+n-2f\ge0\\
n\ge\frac {-1 + \sqrt{1+8f}} 2\\
n\ge\sqrt{0.25+2f}-0.5\\
\end{gathered}$$

This gives us an idea: If $dp$ is a $n$ by $e$ matrix, where $n$ is the number of drops, $e$ is the number of eggs, then $dp[m][k]$ is the number of floors that we can make given $m$ drops with $k$ eggs.

Then, $dp[m][k]=1+dp[m-1][k-1]+dp[m-1][k]$, where $1+dp[m-1][k-1]$ is the exact floor that you should try to drop the first egg. Because, if you drop the first egg higher than this floor and it breaks, then you are not guaranteed to find the critical floor. Because you have $m-1$ drops left and $k-1$ eggs left, and you are at a floor strictly higher than the $dp[m-1][k-1]^{th}$ floor.

As for $dp[m-1][k]$, it represents the remaining floor we can check if the first egg dropping form the $(1+dp[m-1][k-1])^{th}$ floor is not broken. Therefore, given $m$ drops and $k$ eggs we can check $1+dp[m-1][k-1]+dp[m-1][k]$ number of floors in total.

The minimum number of drops will not exceed the total number of floors.

```python
def egg_drop(e: int, f: int) -> int:
	dp = [[0] * (e + 1) for _ in range(f + 1)]

	for m in range(1, f + 1):
		for k in range(1, e + 1):
			dp[m][k] = dp[m - 1][k - 1] + dp[m - 1][k] + 1

			if dp[m][e] >= f:
				return m
```

Space Optimization:

```python
def egg_drop(e: int, f: int) -> int:
	dp = [0] * (e + 1)
	m = 0

	for k in range(1, e + 1):
		dp[k] += dp[k - 1] + 1
		m += 1

		if dp[e] >= f:
			return m
```

```python
def egg_drop(e: int, f: int) -> int:
	dp = [0] * (e + 1)
	m = 0

	while dp[e] < f:
		for k in range(1, e + 1):
			dp[k] += dp[k - 1] + 1

		m += 1

	return m
```

#### Complexity Analysis

The time complexity of the recursive solution is $O(n*2^{min(n,m)})$, where $n$ is the number of floors and $m$ is the number of eggs.
The space complexity of the recursive solution is $O(min(n,m))$, which is the recursive call stack space.

The time complexity of the memoized solution is $O(m*n^2)$, $O(n^2)$ for two recursive calls $O(m)$ number of times in worst case.
The space complexity of the  memoized solution is $O(m*n)$, for each $m*n$ possible combinations of eggs and floors.

The time complexity of the binary search optimized memoized solution is $O(m*n*\log(n))$.
The space complexity of the binary search optimized memoized solution is  $O(m*n)$.

The time complexity of the tabulated solution is $O(m*n^2)$.
The space complexity of the tabulated solution is $O(m*n)$.

The time complexity of the binary search optimized tabulated solution is $O(m*n*\log(n))$.
The space complexity of the binary search optimized tabulated solution is $O(m*n)$.

The time complexity of the $k$-optimized tabulated solution is $O(m*n)$, because the value of $k$ iterates from $1$ to $f$ only once.
The space complexity of the $k$-optimized tabulated solution is $O(m*n)$.

The time complexity of the maximin optimized tabulated solution is $O(m*\log(n))$.
The space complexity of the maximin optimized tabulated solution is $O(m)$.