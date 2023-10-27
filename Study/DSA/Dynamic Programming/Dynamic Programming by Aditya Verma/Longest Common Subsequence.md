---
author: Arihant Bedagkar
title: longest-common-subsequence
created on: 11-09-2023, 04:53 PM
tags:
  - aditya_verma
  - dynamic_programming
  - lcs
---
## Longest Common Subsequence (LCS) Problem

<iframe width="560" height="315" src="https://www.youtube.com/embed/4dMlCZTONj8?si=giid7eyKKGP3_7U0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In an LCS problem, given two sequences, find the length of longest subsequence commonly present in both the individual sequences.

> A subsequence is a sequence that appears in the same relative order, but not necessarily contiguous. The different subsequences of `s = "abcd"` are, `"abc"`, `"abd"` and `"bcd"`.

For the given input,
$s=abcd$
$t=acde$

The longest common subsequence is $acd$ of length $3$. The goal of the problem is to determine the length of the longest common subsequence.

## Approaches to Solve LCS Problem

The approach to solve the LCS problem is same as any other DP problem.

### Recursive Solution of LCS

<iframe width="560" height="315" src="https://www.youtube.com/embed/4Urd0a0BNng?si=q3oX-tRI76B6pLfb" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Steps to Solve the Problem Recursively

1. Create a **Choice Diagram**.
2. Create the recursive function with **State Variables**.
3. Create the **Base Condition**.

**Choice Diagram:**

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TD
	id1(s<sub>n</sub>, t<sub>m</sub>)
	id2(s<sub>n</sub> = t<sub>m</sub>)
	id3("s<sub>n</sub> &ne; t<sub>m</sub>")
	id4(n-1, m-1)
	id5(n-1, m)
	id6(n, m-1)

	id1 --> id2
	id1 --> id3
	id2 --> id4
	id3 --> id5
	id3 --> id6
```

When character $s_n=t_m$, then we evaluate the remaining string, otherwise, we evaluate the remaining string keeping either of the lengths ($n$ or $m$) unchanged.

**State Variables:**
On each function call, the things that would change are the length of both the strings, $n$ and $m$. The recursive function returns the maximum length of common subsequence for some length of the strings.
So, the function definition could look like,

```python
def recursive(n: int, m: int) -> int
```

**Base Condition:**
The smallest valid input can be the length of both the strings is $0$. In that case, the maximum length of common subsequence is $0$.
The base condition can be written as,

```python
if n == 0 or m == 0:
	return 0
```

Code structure including all three steps:
```python
def recursive(state_variables):
	base_condition
	choice_diagram
```

Let's code the choice diagram. The idea is to traverse the strings and for each character make a recursive call based on its decision from choice diagram.

**Case 1:** $s_n=t_m$.
When both the characters are equal, then we make a function call with $n=n-1$ and $m=m-1$ and increment the count of LCS.

```python
if s[n - 1] == t[m - 1]:
	return 1 + recursive(n - 1, m - 1)
```

**Case 2:** $s_n\ne t_m$.
When both the characters are unequal, then we make two function calls with $n=n-1$, $m$ and $n$, $m=m-1$.
We want the maximum of both the function calls.

```python
if s[n - 1] != t[m - 1]:
	return max(recursive(n - 1, m), recursive(n, m - 1))
```

Here, the indices $n$ and $m$ are adjusted to $n-1$ and $m-1$ for $s$ and $t$ respectively.

#### Final Code

```python
def recursive(n: int, m: int) -> int:
	if n == 0 or m == 0:
		return 0

	if s[n - 1] == t[m - 1]:
		return 1 + recursive(n - 1, m - 1)
	else:
		return max(recursive(n - 1, m), recursive(n, m - 1))
```

#### Complexity Analysis

For every $n^{th}$ or $m^{th}$ character, we make two recursive calls when $s[n]\ne t[m]$, hence, the recursion tree will have $2$ branches at each level in worst case, resulting in $2^{max(n,m)}$ leaves.
The time complexity of the above solution is $O(2^{max(n,m)})$.
The space complexity is determined by the depth of the recursion tree, which in this case is equal to $max(n,m)$, hence, the space complexity due to recursive call stack is $O(max(n,m))$.

### Memoization Solution of LCS

<iframe width="560" height="315" src="https://www.youtube.com/embed/g_hIx4yn9zg?si=FdJ0dtRwPSv01Rtg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

In the recursive solution, there are two identical calls being made $f(n',m')$, hence the calls are overlapping. This means that in a recursion tree, some of the function calls are repeated.

In memoizatioin solution, we will create a $dp$ matrix of dimensions $d$, where $d$ is the number of **state variables**. For LCS, the dimension of $dp$ matrix is $2$.

The size of each dimension is the maximum value of the corresponding parameter.
For LCS, the parameters are the length of the two strings, $n$ and $m$.

The value of the matrix can be initialized to any value which cannot be the possible answer. For LCS, any negative integer cannot be the possible answer as subsequence length cannot be negative. Hence, the $dp$ matrix can be initialized to $-1$.

Hence, this can be written as,

```python
dp = [[-1] * (m + 1) for _ in range(n + 1)]
```

#### Steps to Memoize the Recursive Solution

1. Add the following line after base condition to check if we have already computed the result of the function call with the given parameters, if yes, then we return the already computed result stored in $dp[i][j]$.

```python
if dp[n][m] != -1:
	return dp[n][m]
```

2. Remove the return statement and assign the return value to $dp[i][j]$.

```python
if i == 0 or j == 0:
	dp[n][m] = 0

if s[n - 1] == t[m - 1]:
	dp[n][m] = 1 + memoization(n - 1, m - 1)
else:
	dp[n][m] = max(memoization(n - 1, m), memoization(n, m - 1))
```

3. Finally return the $dp[i][j]$ after computing the result of the function call if not already computed.

```python
return dp[n][m]
```

#### Final Code

```python
# Here it is assumed that `n` and `m` are set before the declaration of the matrix.
dp = [[-1] * (m + 1) for _ in range(n + 1)]

def memoization(n: int, m: int) -> int:
	if n == 0 or m == 0:
		dp[n][m] = 0

	if dp[n][m] != -1:
		return dp[n][m]

	if s[n - 1] == t[m - 1]:
		dp[n][m] = 1 + memoization(n - 1, m - 1)
	else:
		dp[n][m] = max(memoization(n - 1, m), memoization(n, m - 1))

	return dp[n][m]
```

#### Complexity Analysis

There are a total of $n$ different possible states for the string of length $n$, and $m$ different possible states for the string of length $m$. Given the memoization, every state $(n,m)$ is solved just once. The time complexity is therefore $O(n*m)$.
The space complexity of the function depends on the $dp$ matrix. The size of the matrix is defined by the maximum value of $n$ and $m$. Thus, the space complexity is $O(n*m)$.

### Tabulation Solution of LCS

<iframe width="560" height="315" src="https://www.youtube.com/embed/hR3s9rGlMTU?si=pqfKNDgrMqECnoZ5" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Since the previous approach makes recursive function calls, the size of the recursive stack may grow and overflow in some scenario. Hence, in this approach, we shall eliminate those recursive function calls.

In tabulation, we create the matrix of same size we created earlier in memoization approach.
Let's look at the matrix below for $n=4$ and $m=4$,

|     | 0   | 1   | 2         | 3   | 4         |
| --- | --- | --- | --------- | --- | --------- |
| 0   | x   | x   | x         | x   | x         |
| 1   | x   |     |           |     |           |
| 2   | x   |     | $p_{2,2}$ |     |           |
| 3   | x   |     |           |     |           |
| 4   | x   |     |           |     | $p_{4,4}$ |     |

Here, $p_{2,2}$ is a sub-problem which gives the maximum length of subsequence for $n=2$ and $m=2$, similarly, $p_{4,4}$ is the maximum length of subsequence for the given problem.
The cells marked in `x` are reserved for initialization.

#### Steps to Tabulate the Memoized Code

1. Replace the base condition with $dp$ matrix initialization.

|     | 0   | 1   | 2   | 3   | 4   |
| --- | --- | --- | --- | --- | --- |
| 0   | 0   | 0   | 0   | 0   | 0   |
| 1   | 0   |     |     |     |     |
| 2   | 0   |     |     |     |     |
| 3   | 0   |     |     |     |     |
| 4   | 0   |     |     |     |     |

```python
for i in range(n + 1):
	for j in range(m + 1):
		if i == 0 or j == 0:
			dp[i][j] = 0
```

2. Replace the function calls with $dp$.

```python
if s[n - 1] == t[m - 1]:
	dp[n][m] = 1 + dp[n - 1][m - 1]
else:
	dp[n][m] = max(dp[n - 1][m], dp[n][m - 1])
```

3. Remove the computed result check.
4. Write the choice diagram code inside the `for` loop nested up to $d$ dimensions of the matrix. Also, replace the variables accordingly.

```python
for i in range(1, n + 1):
	for j in range(1, m + 1):
		if s[i - 1] == t[j - 1]:
			dp[i][j] = 1 + dp[i - 1][j - 1]
		else:
			dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
```

#### Final Code

```python
def tabulation(n: int, m: int) -> int:
	dp = [[0] * (m + 1) for _ in range(n + 1)]

	for i in range(n + 1):
		for j in range(m + 1):
			if i == 0 or j == 0:
				dp[i][j] = 0

	for i in range(1, n + 1):
		for j in range(1, m + 1):
			if s[i - 1] == t[j - 1]:
				dp[i][j] = 1 + dp[i - 1][j - 1]
			else:
				dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

	return dp[n][m]
```

#### Complexity Analysis

The time and space complexity are exactly same as that of the memoization approach. Hence, the time complexity is $O(n*C)$ and space complexity is $O(n*C)$.
There are no recursive function calls, hence no additional recursive call stack space.

### Space Optimized Solution of 0-1 Knapsack

In the tabulation approach, the state variable $i$ of the $dp$ array was determined by the previous $i-1^{th}$ value. Hence, there is a scope of improvement in space utilization.

#### Steps to Space Optimize the Tabulated Code

1. Identify the invariant state variables. Here the invariancy is how the $k^{th}$ row is dependent on previous rows. For LCS tabulation solution, the invariant state variable is $i$ and invariancy is that $i^{th}$ row is dependent on itself and $i-1^{th}$ row.
2. Create a $dp$ matrix of dimension $d-1$ for each row the $i^{th}$ row is dependent on. Here, the `current` row $i$ is only dependent on the `previous` row $i-1$ row.

```python
dp_previous = [0] * (m + 1)
dp_current = [0] * (m + 1)
```

3. Replace the $dp[i]$ with $dp\_current[c]$ and $dp[i-1]$ with $dp\_previous[c]$ and update the previous row to the current row and reset the current row.

```python
for i in range(1, n + 1):
	dp_current = [0] * (m + 1)

    for j in range(1, m + 1):
        if s[i - 1] == t[j - 1]:
            dp_current[j] = 1 + dp_previous[j - 1]
        else:
            dp_current[j] = max(dp_previous[j], dp_current[j - 1])
                
    dp_previous = dp_current
```

#### Final Code

```python
def space_optimized(n: int, m: int) -> int:
	dp_previous = [0] * (m + 1)

	for i in range(1, n + 1):
		dp_current = [0] * (m + 1)
	
	    for j in range(1, m + 1):
	        if s[i - 1] == t[j - 1]:
	            dp_current[j] = 1 + dp_previous[j - 1]
	        else:
	            dp_current[j] = max(dp_previous[j], dp_current[j - 1])
	                
	    dp_previous = dp_current

	return dp_previous[m]
```

**Note:** Always return the value from `dp_previous` instead of `dp_current`, because in case when size of $arr$ or $n=0$, then `dp_current` will not get initialized.

A bit more optimized version of the above code:

```python
def space_optimized(n: int, m: int) -> int:
	dp = [0] * (m + 1)
	
	for i in range(1, n + 1):
		previous = 0
		
		for j in range(1, m + 1):
			previous, dp[j] = dp[j], previous + 1 if s[i - 1] == t[j - 1] else max(dp[j], dp[j - 1])
			
	return dp[m]
```

To resolve the overwriting issue, we use a $prev$ variable to temporarily store the value of $dp[j-1]$ before it gets overwritten. The values of $prev$ and $dp[j]$ are updated simultaneously. This way, $prev$ always holds the old value of $dp[j-1]$, which is necessary for the next calculation.

#### Complexity Analysis

The time complexity is unchanged and is $O(n*m)$.
The space complexity is reduced from $O(n*m)$ to $O(m)$.

## List of Problem Variations

- [Print Longest Common Subsequence](Longest%20Common%20Subsequence.md#Print%20Longest%20Common%20Subsequence)
- [Longest Common Substring](Longest%20Common%20Subsequence.md#Longest%20Common%20Substring)
- [Print Longest Common Substring](Longest%20Common%20Subsequence.md#Print%20Longest%20Common%20Substring)
- [Shortest Common Super-sequence](Longest%20Common%20Subsequence.md#Shortest%20Common%20Super-sequence)
- [Print Shortest Common Super-sequence](Longest%20Common%20Subsequence.md#Print%20Shortest%20Common%20Super-sequence)
- [Minimum Number of Insertions and Deletions](Longest%20Common%20Subsequence.md#Minimum%20Number%20of%20Insertions%20and%20Deletions)
- [Longest Repeating Subsequence](Longest%20Common%20Subsequence.md#Longest%20Repeating%20Subsequence)
- [Longest Subsequence of s which is Substring of t](Longest%20Common%20Subsequence.md#Longest%20Subsequence%20of%20s%20which%20is%20Substring%20of%20t)
- [Count of Distinct Subsequences](Longest%20Common%20Subsequence.md#Count%20of%20Distinct%20Subsequences)
- [Longest Palindromic Subsequence](Longest%20Common%20Subsequence.md#Longest%20Palindromic%20Subsequence)
- [Count of Palindromic Substring](Longest%20Common%20Subsequence.md#Count%20of%20Palindromic%20Substring)
- [Minimum Deletions to Make String Palindromic](Longest%20Common%20Subsequence.md#Minimum%20Deletions%20to%20Make%20String%20Palindromic)
- [Minimum Insertions to Make String Palindromic](Longest%20Common%20Subsequence.md#Minimum%20Insertions%20to%20Make%20String%20Palindromic)

These two problems are not exactly similar to LCS pattern but the idea to solve these is somewhat close to solving the LCS problem:

- [Longest Palindromic Substring](Longest%20Common%20Subsequence.md#Longest%20Palindromic%20Substring)
- [Count of Palindromic Substring](Longest%20Common%20Subsequence.md#Count%20of%20Palindromic%20Substring)

### Print Longest Common Subsequence

<iframe width="560" height="315" src="https://www.youtube.com/embed/x5hQvnUcjiM?si=2SgQVhOrPqb7z6ki" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given two strings $s$ and $t$, find the longest common subsequence.

**Input:**
$s=abcd$
$t=acde$

**Output:** $acd$

**Explanation:** The longest common subsequence is $acd$.

#### Similarity to LCS

In LCS problem, we had to find the length of the longest common subsequence.
Here, instead of the length of the subsequence, we have to find the longest common subsequence.

#### Code Variation

Initialization is exactly same as that of the LCS problem.

Let's look at how the matrix is filled for the given problem.

|       | 0   | 1 (a) | 2 (c) | 3 (d) | 4 (e) |
| ----- | --- | ----- | ----- | ----- | ----- |
| 0     | 0   | 0     | 0     | 0     | 0     |
| 1 (a) | 0   | 1     | 1     | 1     | 1     |
| 2 (b) | 0   | 1     | 1     | 1     | 1     |
| 3 (c) | 0   | 1     | 2     | 2     | 2     |
| 4 (d) | 0   | 1     | 2     | 3     | 3     |

For any given $(i,j)$, if $s[i]=t[j]$, then $dp[i][j]=dp[i-1][j-1]+1$, else, $dp[i][j]=max(dp[i-1][j],dp[i][j-1])$.

To obtain the LCS, we will start from $dp[n][m]$, and trace the path back to start. Example,
$dp[n][m]=dp[4][4]$ was the derived from $dp[4][3]$. Similarly, $dp[4][3]$ was derived from $dp[3][2]$.

$dp[4][4]\rightarrow dp[4][3]\rightarrow dp[3][2]\rightarrow dp[2][1]\rightarrow dp[1][1]\rightarrow dp[0][0]$.

Whenever $s[i]=t[j]$, we add that character to our result. Otherwise, when $dp[i-1][j]>dp[i][j-1]$, then we move up ($i-1$), or else we move left ($j-1$).
Hence, result $=dca$.
The LCS is the reverse of result $=acd$.

```python
def print_longest_common_subsequence(n: int, m: int) -> str:
	dp = [[0] * (m + 1) for _ in range(n + 1)]
	lcs = []

	for i in range(1, n + 1):
		for j in range(1, m + 1):
			if s[i - 1] == t[j - 1]:
				dp[i][j] = 1 + dp[i - 1][j - 1]
			else:
				dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

	i, j = n, m

	while i and j:
		if s[i - 1] == t[j - 1]:
			lcs.append(s[i - 1])
			i -= 1
			j -= 1
		elif dp[i - 1][j] > dp[i][j - 1]:
			i -= 1
		else:
			j -= 1

	return ''.join(reversed(lcs))
```

#### Complexity Analysis

The time complexity is exactly same as that of the LCS problem.
Hence, the time complexity is $O(n*m)$.
The space complexity is $O(n*m)$.

### Longest Common Substring

<iframe width="560" height="315" src="https://www.youtube.com/embed/HrybPYpOvz0?si=bZ8hhckSf6TAMS0Y" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given two strings $s$ and $t$, find the length of the longest common substring.

**Input:**
$s=abcde$
$t=bcfe$

**Output:** $2$

**Explanation:** The longest common substring is $bc$ and is of length $2$.

#### Similarity to LCS

In LCS, it was asked to find the length of the longest common subsequence for the given two strings, $s$ and $t$. Here, the goal is almost same as we have to find the length of the longest common substring for the given two strings.

Instead of length of the subsequence we have to determine the length of the substring.

In subsequence, the common characters can be non-contiguous, but in substring the common characters must be contiguous.

#### Code Variation

Initialization is exactly same as that of the LCS problem.

In LCS, when the characters didn't match, the maximum length of LCS can be determined by discarding either of the character from the two strings.
Because this a substring and not a subsequence, when the characters don't match, the maximum length of longest common substring cannot be determined by discarding either of the characters (because common substring contains contiguous characters).

Hence, when characters don't match, we reset the maximum length to $0$.

The maximum length of common substring can be found by taking the max of length when characters match.

```python
def longest_common_substring(n: int, m: int) -> int:
	dp_previous = [0] * (m + 1)
	max_length = 0

	for i in range(1, n + 1):
		dp_current = [0] * (m + 1)
	
	    for j in range(1, m + 1):
	        if s[i - 1] == t[j - 1]:
	            dp_current[j] = 1 + dp_previous[j - 1]
	            max_length = max(max_length, dp_current[j])
	        else:
	            dp_current[j] = 0
	                
	    dp_previous = dp_current

	return max_length
```

```python
def longest_common_substring(n: int, m: int) -> int:
	dp = [0] * (m + 1)
	max_length = 0
	
	for i in range(1, n + 1):
		previous = 0
		
		for j in range(1, m + 1):
			temp = dp[j]
            
            if s[i - 1] == t[j - 1]:
                dp[j] = previous + 1
                max_length = max(max_length, dp[j])
            else:
                dp[j] = 0
                
            previous = temp
			
	return max_length
```

#### Complexity Analysis

The time and space complexity are exactly same as that of the LCS problem.
The time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Print Longest Common Substring

#### Problem Statement

Given two strings $s$ and $t$, find the longest common substring.

**Input:**
$s=abcde$
$t=bcfe$

**Output:** $bc$

**Explanation:** The longest common substring of strings $s$ and $t$ is $bc$.

#### Similarity to Longest Common Substring

In longest common substring problem, we had to find the length of the longest common substring. Here, we have to find the longest common substring.

The only additional step is to store the indices of the common substring.

#### Code Variation

Initialization is exactly the same as that of the longest common substring problem.

Instead of storing the maximum length,

```python
max_length = max(max_length, dp[j])
```

we will store the start and end indices of the common substring.

```python
if dp[j] > end - start:
	end = i
	start = end - dp[j]
```

Here, $dp[j]$ stores the length of the common substring, which is compared to the current maximum length of common substring ($end-start$).

**Note:** $end=i$ or $end=j$ both are correct. If $i$ is used, then we return $s[start:end]$ otherwise if $j$ is used, then we return $t[start:end]$.

```python
def print_longest_common_substring(s: str, t: str) -> str:
	n, m = len(s), len(t)
    dp = [0] * (m + 1)
    start = end = 0
	
    for i in range(1, n + 1):
        previous = 0
		
        for j in range(1, m + 1):
            temp = dp[j]
            
            if s[i - 1] == t[j - 1]:
                dp[j] = previous + 1

                if dp[j] > end - start:
                    end = i
                    start = end - dp[j]
            else:
                dp[j] = 0
                
            previous = temp

    return s[start:end]
```

#### Complexity Analysis

The time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Shortest Common Super-sequence

<iframe width="560" height="315" src="https://www.youtube.com/embed/823Grn4_dCQ?si=mTUdFdnJkaLA0q6Z" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given two strings $s$ and $t$, find the length of the shortest string that has both $s$ and $t$ as subsequences.

**Input:**
$s=abcd$
$t=cabed$

**Output:** $6$

**Explanation:** String $cabced$ is the shortest string to contain both $abcd$ and $cabed$ as subsequences and its length is $6$.

#### Similarity to LCS

In LCS problem, we had to find the length of the longest common subsequence for given two strings.
Here, we have to treat these two strings as subsequences and find the shortest string that can produce these two strings as subsequences.

It can be observed through some examples that the length of the shortest common super-sequence is equal to the total of length of longest common subsequence and the count of remaining characters not in longest common subsequence.

#### Code Variation

Initialization is exactly same as that of the LCS problem.

```python
def shortest_common_supersequence(n: int, m: int) -> int:
	return n + m - longest_common_subsequence(n, m)
```

#### Complexity Analysis

The time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Print Shortest Common Super-sequence

#### Problem Statement

Given two strings $s$ and $t$, find the length of the shortest string that has both $s$ and $t$ as subsequences.

**Input:**
$s=abcd$
$t=cabed$

**Output:** $cabced$

**Explanation:** String $cabced$ is the shortest string to contain both $abcd$ and $cabed$ as subsequences and its length is $6$.

#### Similarity to Print LCS

This is almost same as printing LCS, just that here we also have to include the unmatched characters.

The only change is that while moving up or left, we add this character to our result and finally, when we reach the start of the $dp$ matrix, we add the remaining characters from $s$ and $t$.

#### Code Variation

Initialization is exactly same as that of the LCS problem.

```python
def print_shortest_common_supersequence(n: int, m: int) -> str:
	dp = [[0] * (m + 1) for _ in range(n + 1)]
	scs = []

	for i in range(1, n + 1):
		for j in range(1, m + 1):
			if s[i - 1] == t[j - 1]:
				dp[i][j] = 1 + dp[i - 1][j - 1]
			else:
				dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

	i, j = n, m

	while i and j:
		if s[i - 1] == t[j - 1]:
			scs.append(s[i - 1])
			i -= 1
			j -= 1
		elif dp[i - 1][j] > dp[i][j - 1]:
			scs.append(s[i - 1])
			i -= 1
		else:
			scs.append(t[j - 1])
			j -= 1

	return s[:i] + t[:j] + ''.join(reversed(scs))
```

#### Complexity Analysis

The time complexity is $O(n*m)$.
The space complexity is $O(n*m)$.

### Minimum Number of Insertions and Deletions

<iframe width="560" height="315" src="https://www.youtube.com/embed/-fx6aDxcWyg?si=AVoiSWK2yFCrAA1a" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given two strings $s$ and $t$ of size $m$ and $n$ respectively. The task is to delete and insert minimum number of characters from/in $s$ so as to transform it into $t$. Find the minimum number of insertions and deletions.

**Input**:
$s=heap$
$t=pea$

**Output:** $[2,1]$

**Explanation:** There are $2$ deletions, characters $h$ and $p$ to get $ea$ and $1$ insertion, character $p$ to get $pea$.

#### Similarity to LCS

In this problem, we can observe that only the uncommon characters need to be deleted from $s$ and the remaining characters in $t$ need to be inserted. For the above example, uncommon characters are $[h,p]$, after $2$ deletions, we get, $ea$. Remaining characters in $t$ are $[p]$. After 1 insertion we get the required string.

Hence, the problem is reduced to finding the LCS of $s$ and $t$. The number of deletions is equal to the length of $s$ $-$ the length of LCS and the number of insertions is equal to the length of $t$ $-$ the length of LCS.

#### Code Variation

Initialization is exactly same as that of the LCS problem.

```python
def minimum_number_of_insertions_and_deletions(n: int, m: int) -> int:
	lcs = longest_common_subsequence(n, m)
	return [n - lcs, m - lcs]
```

#### Complexity Analysis

The time and space complexity is same as that of the LCS problem.
The time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Longest Repeating Subsequence

<iframe width="560" height="315" src="https://www.youtube.com/embed/hbTaCmQGqLg?si=EHKBeMws8gKM5VG0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a string $s$, find the length of the longest repeating subsequence such that the two subsequences don’t have a character at same index of string $s$.

**Input:**
$s=aabebcdd$

**Output:** $3$

**Explanation:** The longest repeating subsequence is $abd$ of length $3$:
<u>a</u>a<u>b</u>ebc<u>d</u>d
a<u>a</u>be<u>b</u>cd<u>d</u>

#### Similarity to LCS

This problem is exactly similar to LCS problem with just a small minor change.
Here, to find the repeating subsequence, we cannot count the same character twice for two different subsequences.
Hence, an additional check of $i\ne j$, should be done along with the $s[i-1]==s[j-1]$ check.

#### Code Variation

Initialization is exactly the same as that of the LCS problem.

```python
def longest_repeating_subsequence(s: str) -> int:
	n = len(s)
	dp = [0] * (n + 1)
	
	for i in range(1, n + 1):
		previous = 0

		for j in range(1, n + 1):
			previous, dp[j] = dp[j], previous + 1 if i != j and s[i - 1] == s[j - 1] else max(dp[j], dp[j - 1])
  
	return dp[n]
```

#### Complexity Analysis

The time complexity is $O(n^2)$.
The space complexity is $O(n)$.

### Longest Subsequence of s which is Substring of t

#### Problem Statement

Given two strings $s$ and $t$. Find the length of the longest subsequence of string $s$ which is a substring in sequence $t$.

**Input:**
$s=abcd$
$t=bacdbdcd$

**Output:** $3$

**Explanation**: $acd$ is longest subsequence of $s$ which is substring of $t$.

#### Similarity to LCS and Longest Common Substring

In LCS problem, the LCS string was non-contiguous in both strings $s$ and $t$.
Here also we have to find the LCS but the catch is that, the LCS should be contiguous in string $t$.

Hence, when characters don't match, then instead of finding the max between $f(n-1,m)$ and $f(n,m-1)$, we only have to call $f(n-1,m)$. This is because, characters of LCS have to be contiguous for string $t$.

Idea is exactly similar to solve Longest Common Substring problem based on LCS logic, when characters don't match we did $dp[i][j]=0$ in longest common substring problem. Similarly here, we do $dp[i][j]=dp[i-1][j]$.

#### Code Variation

Initialization is exactly same as that of the LCS problem.

```python
def longest_subsequence_of_s_which_is_substring_of_t(s: str, t: str) -> int:
	n, m = len(s), len(t)
	dp = [0] * (m + 1)

	for i in range(1, n + 1):
		previous = 0
		
		for j in range(1, m + 1):
			previous, dp[j] = dp[j], previous + 1 if s[i - 1] == t[j - 1] else dp[j]

	return max(dp)
```

#### Complexity Analysis

The time and space complexity are exactly the same as that of the longest common substring problem.
Hence, the time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Count of Distinct Subsequences

#### Problem Statement

Given two strings $s$ and $t$, find the number of distinct subsequences of $s$ which equals $t$.

**Input:**
$s=rabbbit$
$t=rabbit$

**Output:** $3$

**Explanation:** There are $3$ ways to generate $rabbit$ from $s$:
<u>rabb</u>b<u>it</u>
<u>ra</u>b<u>bbit</u>
<u>rab</u>b<u>bit</u>

#### Similarity to LCS

In LCS problem, we had to find the length of the longest common subsequence. Here, instead, we have to find the count of distinct possible subsequences and that each subsequence should be equal to the string $t$.

In LCS problem, the value stored in the $dp$ matrix was the length of the subsequence. Here, we have to store the count of subsequences in the $dp$ matrix.

In LCS problem, when the two characters were equal the value of $dp[i][j]=dp[i-1][j-1]+1$.
This means that for the string $s$ of length $i$ and string $t$ of length $j$, the **length** of LCS is equal to whatever the **length** of LCS was for string $s$ of length $i-1$ and string $t$ of length $j-1$.

Here, when two characters are equal, the value of $dp[i][j]=dp[i-1][j-1]+dp[i][j]$.
This means that for the string $s$ of length $i$ and string $t$ of length $j$, the **count** of LCS is equal to whatever the **count** of LCS was for string $s$ of length $i-1$ and string $t$ of length $j-1$.
When the two characters are unequal, then the value of $dp[i][j]$ remains unchanged.

#### Code Variation

**Initialization:** Create a matrix for $n=6$ and $m=8$, where $n$ and $m$ are the length of the strings, $s$ and $t$ respectively.

|     | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | 1   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |
| 1   | 1   |     |     |     |     |     |     |     |
| 2   | 1   |     |     |     |     |     |     |     |
| 3   | 1   |     |     |     |     |     |     |     |
| 4   | 1   |     |     |     |     |     |     |     |
| 5   | 1   |     |     |     |     |     |     |     |

- When the length of string $s$ is $0$, then this empty string is a distinct subsequence of string $t$, hence count is $1$.
- When the length of string $t$ is $0$, then any length of string $s>0$ will not be a subsequence of string $t$.

```python
def count_of_s_as_subsequence_in_t(s: str, t: str) -> int:
	n, m = len(s), len(t)
	dp = [1] + [0] * m

	for i in range(1, n + 1):
		previous = 1
		
		for j in range(1, m + 1):
			previous, dp[j] = dp[j], previous + dp[j] if s[i - 1] == t[j - 1] else dp[j]

	return dp[m]
```

#### Complexity Analysis

The time and space complexity is exactly the same as that of the LCS problem.
Hence, the time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Longest Palindromic Subsequence

<iframe width="560" height="315" src="https://www.youtube.com/embed/wuOOOATz_IA?si=eONpdaWMD8_wVVwP" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a string $s$, find the longest palindromic subsequence in it.

**Input:**
$s=agbcba$

**Output**: $abcba$

**Explanation:** The longest palindromic subsequence in $s$ is $abcba$.

#### Similarity to LCS

In LCS problem, there are two input strings. Here, since we have only one string, we can't use LCS.
We have to find another string $t$ which can be derived from $s$, so that we can use LCS.

It is known that a palindromic string is equal to its reverse. So, let's try to derive string $t$ by reversing string $s$.

$t=abcbga$. Now, if we try to take LCS of strings $s$ and $t$, we get $abcba$ which is the longest palindromic string.

Reason why this works is because in a palindromic string, each character from the start has its duplicate at the end. In an odd length palindromic string, the duplicate of middle character is the character itself.
When the string is reversed, only these duplicate characters are considered.

#### Code Variation

Initialization is exactly the same as that of the LCS problem.

Additionally, we have to create a string $b=reverse(a)$.

```python
def longest_palindromic_subsequence(n: int) -> str:
	t = s[::-1]
	m = len(t)
	return print_longest_common_subsequence(n, m)
```

#### Complexity Analysis

The time and space complexity is same as that of the print LCS problem.
The time complexity is $O(n*m)$.
The space complexity is $O(n*m)$.

### Minimum Deletions to Make String Palindromic

<iframe width="560" height="315" src="https://www.youtube.com/embed/CFwCCNbRuLY?si=ygTF01xPdHX3J8Ce" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a string $s$. The task is to delete minimum number of characters from the string so that the resultant string is palindrome.

**Input:**
$s=agbcba$

**Output**: $1$

**Explanation:** After making $1$ deletion of character $g$ in string $s$, the resulting string is $abcba$ which is palindromic.

#### Similarity to LPS

In LPS problem, the characters not present in the LPS of the given string are the characters which need to be deleted to get the palindromic string.

#### Code Variation

Initialization is exactly the same as that of the LPS problem.

```python
def minimum_deletions_to_make_string_palindromic(n: int) -> int:
	return n - len(longest_palindromic_subsequence(n))
```

#### Complexity Analysis

The time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Minimum Insertions to Make String Palindromic

<iframe width="560" height="315" src="https://www.youtube.com/embed/AEcRW4ylm_c?si=hJtqs14MU439Htgl" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a string $s$. The task is to insert minimum number of characters in the string so that the resultant string is palindrome.

**Input:**
$s=agbcba$

**Output**: $1$

**Explanation:** After making $1$ insertion of character $g$ in string $s$, the resulting string is $agbcbga$ which is palindromic.

#### Similarity to Minimum Deletions to Make String Palindromic

This problem is exactly the same as that of the minimum deletions to make string palindromic problem.

It doesn't matter if we delete or insert the uncommon characters between the given string and the LPS of given string.

#### Code Variation

Initialization is exactly the same as that of the LPS problem.

```python
def minimum_insertions_to_make_string_palindromic(n: int) -> int:
	return minimum_deletions_to_make_string_palindromic(n)
```

#### Complexity Analysis

The time complexity is $O(n*m)$.
The space complexity is $O(m)$.

### Longest Palindromic Substring

#### Problem Statement

Given a string $s$, find the longest palindromic substring in $s$.

**Input:**
$s=babad$

**Output:** $bab$

**Explanation:** $bab$ is the longest palindromic substring in $s$. $aba$ is also a valid answer.

#### Code

**Initialization:** Create an $n$ x $n$ matrix for $n=5$.

|     | 0   | 1   | 2   | 3   | 4   |
| --- | --- | --- | --- | --- | --- |
| 0   | T   |     |     |     |     |
| 1   | F   | T   |     |     |     |
| 2   | F   | F   | T   |     |     |
| 3   | F   | F   | F   | T   |     |
| 4   | F   | F   | F   | F   | T   |

The rows represent the indices $i$ and columns represent the indices $j$. So, cell $(i,j)$ indicates if $s[i:j]$ is a palindromic string. Here, the $j^{th}$ character is inclusive.

- The string of length $1$ is always a palindrome, hence the diagonal in matrix is `True`.
- The cells below the diagonal are `False`, because, for $s[i:j]$ where $i>j$, it doesn't make any sense.
- For every other remaining cell to be `True`, we have to check two things:
	1. First and last character of $s[i:j]$ are equal.
	2. The string except the first and last character should be palindromic. This can be determined by checking the value of $dp[i+1][j-1]$, as this tells if the string $s[i+1:j-1]$ is palindrome. But this can be done for only those cells, for which $j-i\ge2$. For cells with $j-i<2$, the middle string will always be empty, hence, the value of these cells is dependent only on point #1.

```python
def longest_palindromic_substring(s: str) -> str:
	n = len(s)
	dp = [[False] * n for _ in range(n)]
	start = end = 0

	for i in range(n):
		dp[i][i] = True

	for i in range(n - 1, -1, -1):
		for j in range(i + 1, n):
			if s[i] == s[j]:
				dp[i][j] = j - i < 2 or dp[i + 1][j - 1]
				
				if dp[i][j] and j - i > start - end:
					start = i
					end = j
			else:
				dp[i][j] = False

	return s[start:end + 1]
```

```python
def longest_palindromic_substring(s: str) -> str:
	n = len(s)

	# Initialization has been simplified
	dp_current = [True] * n
	dp_next = [True] * n
	start = end = 0

	for i in range(n - 1, -1, -1):
		for j in range(i + 1, n):
			if s[i] == s[j]:
				dp_current[j] = j - i < 2 or dp_next[j - 1]

				if dp_current[j] and j - i > end - start:
					start = i
					end = j
			else:
				dp_current[j] = False

		dp_current, dp_next = dp_next, dp_current

	return s[start:end + 1]
```

**Note:** $i$ should be traversed from the end, so as to ensure that the value of $dp[i+1]$ is populated before evaluating the value of $dp[i]$.
#### Complexity Analysis

The time complexity is $O(n^2)$.
The space complexity is $O(n)$.

**Note:** This question can be solved in much better space complexity of $O(1)$, by using **[[Manacher's Algorithm]]**. Even though this algorithm's time complexity is also $O(n^2)$, it performs much better than DP.

### Count of Palindromic Substring

#### Problem Statement

Given a string $s$, find the longest palindromic substring in $s$.

**Input:**
$s=babad$

**Output:** $7$

**Explanation:** There are $7$ possible palindromic substrings of $s$: $[b,a,b,a,d,bab,aba]$.

#### Similarity to Longest Palindromic Substring

This problem is exactly similar to longest palindromic substring. In that problem, we had to find the longest palindromic substring, here we have to find the count of such palindromic substrings.

#### Code Variation

Initialization is exactly the same as that of the longest palindromic substring problem.

Instead of keeping track of the indices, we increment the count whenever $dp[i][j]$ is true.

```python
def count_of_palindromic_substring(s: str) -> int:
	n = len(s)

	# Initialization has been simplified
	dp_current = [True] * n
	dp_next = [True] * n
	count = n

	for i in range(n - 1, -1, -1):
		for j in range(i + 1, n):
			dp_current[j] = s[i] == s[j] and (j - i < 2 or dp_next[j - 1])
			count += dp_current[j]

		dp_current, dp_next = dp_next, dp_current

	return count
```

#### Complexity Analysis

The time and space complexity are exactly the same as that of the longest palindromic substring problem.
Hence, the time complexity is $O(n^2)$ and the space complexity is $O(n)$.