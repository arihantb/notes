---
author: Arihant Bedagkar
title: dynamic-programming-on-trees
created on: 20-09-2023, 04:35 PM
tags:
  - aditya_verma
  - dynamic_programming
  - tree
---
## General Syntax

<iframe width="560" height="315" src="https://www.youtube.com/embed/d1u2t018Kjg?si=Tm5THbRkKBu1U4l1" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

```python
def general_syntax(root: TreeNode) -> any:
	def recursive(root: TreeNode) -> any:
		nonlocal result
		
		# Base Condition
		if not root:
			return
	
		# Hypothesis
		left = recursive(root.left)
		right = recursive(root.right)
	
		# Induction
		result = compare(result, relation)
		return calculate_temp_ans()

	result = 0
	recursive(root)
	return result
```

For the node under consideration, we calculate the temporary answer and update the global answer based on some relation.

## List of Problems

- [Diameter of Binary Tree](Dynamic%20Programming%20on%20Trees.md#Diameter%20of%20Binary%20Tree): [Leetcode](https://leetcode.com/problems/diameter-of-binary-tree/)
- [Diameter of N-ary Tree](Dynamic%20Programming%20on%20Trees.md#Diameter%20of%20N-ary%20Tree): [Lintcode](https://www.lintcode.com/problem/3686)
- [Maximum Path Sum Between Any Two Nodes](Dynamic%20Programming%20on%20Trees.md#Maximum%20Path%20Sum%20Between%20Any%20Two%20Nodes): [Leetcode](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
- [Maximum Path Sum Between Any Two Leaves](Dynamic%20Programming%20on%20Trees.md#Maximum%20Path%20Sum%20Between%20Any%20Two%20Leaves): [CodingNinjas](https://www.codingninjas.com/studio/problems/maximum-path-sum-between-two-leaves_794950)

### Diameter of Binary Tree

<iframe width="560" height="315" src="https://www.youtube.com/embed/zmPj_Ee3B8c?si=T5DOfbZBkpfOt7Qu" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given a binary tree, you need to compute the length of the diameter of the tree.
The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.
The length of a path between two nodes is represented by the number of edges between them.

**Input:**
$root=[1,2,3,4,5]$

**Output:** $3$

**Explanation:** $3$ is the length of the path $[4,2,1,3]$ or $[5,2,1,3]$.

#### Code Variation

```python
def diameter_of_binary_tree(root: TreeNode) -> int:
	def recursive(root: TreeNode) -> int:
		nonlocal result
		
		if not root:
			return
	
		left = recursive(root.left)
		right = recursive(root.right)
		result = max(result, left + right)
		return 1 + max(left, right)

	result = 0
	recursive(root)
	return result
```

#### Complexity Analysis

The time complexity is $O(n)$, where $n$ is the number of nodes in the tree.
The space complexity is $O(\log(n))$ for the recursion call stack.

### Diameter of N-ary Tree

#### Problem Statement

Given a root of an N-ary tree, you need to compute the length of the diameter of the tree.
The diameter of an N-ary tree is the length of the longest path between any two nodes in the tree. This path may or may not pass through the root.

**Input:**
$root=[1,null,2,null,3,4,null,5,null,6]$

**Output:** $4$

**Explanation:** $4$ is the length of the path $[5,3,2,4,6]$.

#### Code Variation

```python
def diameter_of_n_ary_tree(root: TreeNode) -> int:
	def recursive(root: TreeNode):
		nonlocal result
		
		if not root:
			return 0
			
		max1 = max2 = 0
		
		for child in root.children:
			value = recursive(child)
			
			if value > max1:
				max2, max1 = max1, value
			elif value > max2:
				max2 = node
				
		result = max(result, max1 + max2)
		return 1 + max1

        result = 0
        dfs(root)
        return result
```

#### Complexity Analysis

The time complexity is $O(n)$, where $n$ is the number of nodes in the tree.
The space complexity is $O(\log(n))$ for the recursion call stack.

### Maximum Path Sum Between Any Two Nodes

<iframe width="560" height="315" src="https://www.youtube.com/embed/Osz-Vwer6rw?si=rQl5RvpgIqvoWQmV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given the root of a binary tree, return the maximum path sum of any non-empty path.
A path in a binary tree is a sequence of nodes where each pair of adjacent nodes in the sequence has an edge connecting them. A node can only appear in the sequence at most once. Note that the path does not need to pass through the root.
The path sum of a path is the sum of the node's values in the path.

**Input:**
$root=[-10,9,20,null,null,15,7]$

**Output:** $42$

**Explanation:** The optimal path is $15\rightarrow 20\rightarrow 7$ with a path sum of $15+20+7=42$.

#### Code Variation

```python
def maximum_path_sum_between_any_two_nodes(root: TreeNode) -> int:
	def recursive(root: TreeNode) -> int:
		nonlocal result

		if not root:
			return 0

		left = recursive(root.left)
		right = recursive(root.right)
		result = max(result, root.val + left + right)
		return root.val + max(left, right)

	result = root.val
	recursive(root)
	return result
```

#### Complexity Analysis

The time complexity is $O(n)$, where $n$ is the number of nodes in the tree.
The space complexity is $O(\log(n))$ for the recursion call stack.

### Maximum Path Sum Between Any Two Leaves

<iframe width="560" height="315" src="https://www.youtube.com/embed/ArNyupe-XH0?si=sVilSPBoPDbAe7qC" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

#### Problem Statement

Given the root of a binary tree, return the maximum path sum between any two leaf nodes.
A path in a binary tree is a sequence of nodes where each pair of adjacent nodes in the sequence has an edge connecting them. A node can only appear in the sequence at most once. Note that the path does not need to pass through the root.
The path sum of a path is the sum of the node's values in the path.

**Input:**
$root=[10,2,10,20,1,null,-25,null,null,null,null,3,4]$

**Output:** $23$

**Explanation:** The optimal path is $20\rightarrow 2\rightarrow 1$ with a path sum of $20+2+1=23$.

#### Code Variation

```python
def maximum_path_sum_between_any_two_leaves(root: TreeNode) -> int:
	def recursive(root: TreeNode) -> int:
		nonlocal result

		if not root:
			return 0

		left = recursive(root.left)
		right = recursive(root.right)
		result = max(result, root.val + left + right)

		if not root.left and not root.right:
			return root.val

		return root.val + max(left, right)

	if not root or not root.left or not root.right:
		return -1

	result = root.val
	recursive(root)
	return result
```

#### Complexity Analysis

The time complexity is $O(n)$, where $n$ is the number of nodes in the tree.
The space complexity is $O(\log(n))$ for the recursion call stack.