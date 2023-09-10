---
author: Arihant Bedagkar
title: 0-1 Knapsack
created on: 08-09-2023, 05:56 PM
---

<iframe width="560" height="315" src="https://www.youtube.com/embed/l02UxPYRmCQ?si=wRfA0VioIIK9xWB7" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>


## List of Problem Variations

- Subset Sum: [InterviewBit](https://www.interviewbit.com/problems/subset-sum-problem/)
- Equal Sum Partition: [Leetcode](https://leetcode.com/problems/partition-equal-subset-sum/)
- Count of Subset Sum: 
- Minimum Subset Sum Difference: [Leetcode](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference/)
- Target Sum: [Leetcode](https://leetcode.com/problems/target-sum/)
- Number of Subsets and Given Difference: 


## What are Knapsack Problems?

In a knapsack problem, you will be given the weights ($w$) and cost ($c$) array and a bag with some maximum capacity ($C$). The goal is to pick as many items from the array to fit in the bag within its maximum capacity such that the profit ($P$) is maximum. For the given input,
$w = [1, 3, 4, 5]$
$c = [1, 4, 5, 7]$
$C = 7$

The optimal solution is to choose the items with weights, $3$ and $4$, then the total weight $=7<=C$ and the maximum profit $=9$.

There are three types of knapsack problems:
1. **Fractional Knapsack**: In fractional knapsack, let's say, if a $10kg$ bag is filled up to $9kg$, and we have an item of weight $2kg$ and cost ₹$20$. Then, we can add $1kg$ of the same item with cost ₹$10$. In short, fractional quantity of items are allowed. ==This is purely a **Greedy** problem.==
1. **0-1 Knapsack**: In 0-1 knapsack, fractional quantity of items are not allowed. There is a choice, whether to remove a smaller weight item to put in a bigger weight item or to discard the bigger weight item. The quantity of items is limited to $1$.
2. **Unbounded Knapsack**: In unbounded knapsack, unlike the 0-1 knapsack, there is no restriction on the quantity of item. One item can be inserted multiple times.


## How to Identify if DP can be used for Knapsack Problems?

We know that for a question to be solved using DP, there are two conditions:
- **Choice**: Items have a choice, whether to use it or discard it.
- **Optimal**: Find min, max, smallest, largest, etc..

Here in knapsack,
- **Choice**: Each item has a choice of whether to put in the bag or discard it. If the item is put in the bag, its cost is counted towards the profit.
- **Optimal**: Goal is to find the maximum profit.


## Recursive Solution of 0-1 Knapsack

<iframe width="560" height="315" src="https://www.youtube.com/embed/kvyShbFVaY8?si=fl1L6EfnaKrlzqoJ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

To solve every recursive problem, follow these steps:
1. Create a **Choice Diagram**. It is a diagram which is like a tree where each leaf is a choice of take/discard and branch is a condition.
2. Create the recursive function with parameters. These parameters are dynamic and change with each function call.
3. Create the base condition by identifying the smallest valid input.

Let's look at these steps for 0-1 knapsack problem.
**Choice Diagram**:

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TD
	id1(<i>w<sub>i</sub></i>)
	id2(<i>w<sub>i</sub><=C</i>)
	id3(<i>w<sub>i</sub>>C</i>)
	id4("✅")
	id5("❎")

	id1 --> id2
	id1 --> id3
	id2 --> id4
	id2 --> id5
	id3 --> id5
```

When weight ($w_i$) of the $i^{th}$ item $<=$ maximum capacity ($C$), then we can either pick (✅) or discard (❎) it. If it is $>C$, then we have to discard it.

**Parameters**:
On each function call, the things that would change are the index ($i$) of the item, the bag size ($C$) and the current maximum profit ($P$).
So, the function definition could look like,

```python
def f(i: int, C: int, P: int) -> int
```

**Base Condition**:
The smallest valid input can be either there are no items available or the maximum capacity of the bag is $0$. In that case, the maximum profit is whatever the profit we have accumulated till now.
The base condition can be written as,

```python
if i < 0 or C == 0:
	return P
```

Here, the index of the items is varying from $n-1\rightarrow0$. Index $<-1$ denotes no item left.

Code structure including all three steps:
```python
def f(parameters):
	base_condition
	choice_diagram
```


Let's code the choice diagram. The idea is to traverse the items and for each item make a recursive call based on its decision from choice diagram.
Let's say we pick an item $i$. Then we can add it to knapsack only if its weight ($w_i$) $<=C$.

**Case 1:** $w_i<=C$.
- If it is added to the knapsack, then we make a function call with $C=C-w_i$, and $P=P+c_i$.
- If it is not added to the knapsack, then we make a function call with $C$ and $P$ as it is.
We want the maximum profit out of the above two choices.

```python
if w[i] <= C:
	return max(f(i - 1, C - w[i], P + c[i]), f(i - 1, C, P))
```

**Case 2:** $w_i>C$.
There is only one option to discard the item, then we make a function call with $C$ and $P$ as it is.

```python
if w[i] > C:
	return f(i - 1, C, P)
```


Final code:

```python
def f(i: int, C: int, P: int) -> int:
	if i < 0 or C == 0:
		return P

	if w[i] <= C:
		return max(f(i - 1, C - w[i], P + c[i]), f(i - 1, C, P))

	return f(i - 1, C, P)
```


**Complexity Analysis:** For every item $i$, we make two recursive calls in case $w_i<=C$, hence, the recursion tree will have $2$ branches at each level in worst case, resulting in $2^n$ leaves, where $n$ is the number of items.
The time complexity of the above solution is $O(2^n)$.
The space complexity is determined by the depth of the recursion tree, which in this case is equal to $n$, hence, the space complexity due to recursive call stack is $O(n)$.


## Memoization Solution of 0-1 Knapsack

<iframe width="560" height="315" src="https://www.youtube.com/embed/fJbIuhs24zQ?si=qmlZvoc241GYWzM4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

