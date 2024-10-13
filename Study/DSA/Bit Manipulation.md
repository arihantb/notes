---
author: Arihant Bedagkar
title: bit-manipulation
created on: 05-09-2023, 08:30 PM
tags:
  - bit
---
# Tricks

1. Set the $i ^ {th}$ bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n | (1 << i)
```

2. Clear the $i ^ {th}$ bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n & ~(1 << i)
```

3. Flip the $i ^ {th}$ bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n ^ (1 << i)
```

4. Inverting every bit of a number/1’s complement
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
~n
```

5. 2's complement
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
~n + 1
```

```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
-n
```

6. Clear the lowest set bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n & (n - 1)
```

7. Get the position of the lowest set bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
log2(n & -n) + 1
```

8. Clear all bits from LSB to $i ^ {th}$ bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n & ~((1 << i + 1) - 1)
```

9. Clear all bits from MSB to $i ^ {th}$ bit
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n & ((1 << i) - 1)
```

10. Divide by 2
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n >> 1
```

11. Multiply by 2
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n << 1
```

12. Check for power of 2
```python
# Time Complexity: O(1)
# Auxiliary Space Complexity: O(1)
n and not (n & n - 1)
```


# Programs to perform Arithmetic Operations without operators

1. Add two numbers without using $+$:
```python
def add(a: int, b: int) -> int:
	# Create a mask to get only the first 32 bits
	mask = 0xFFFFFFFF
	
	while b:
		# Carry now contains common set bits of a and b
		carry = a & b & mask
	
		# Sum of bits of a and b where at least one of the bits is not set
		a = (a ^ b) & mask
	
		# Carry is shifted by one so that adding it to b gives the required sum
		b = (carry << 1 & mask)
		
	# If the a is greater than max then flip all the bits using mask
	return a if a <= 0x7FFFFFFF else ~(a ^ mask)
```

2. Subtract two numbers without using $-$:
```python
def subtract(a: int, b: int) -> int:
	while b:
		# Borrow contains common set bits of b and unset bits of a
		borrow = (~a) & b
	
		# Subtraction of bits of a and b where at least one of the bits is not set
		a ^= b
	
		# Borrow is shifted by one so that subtracting it from a gives the required sum
		b = borrow << 1
	
	# Result is in a
	return a
```

3. Multiply two numbers without using $*$:
```python
def multiply(a: int, b: int) -> int:
	# Initialize the result
	x = 0
	
	while a:
		# If b is odd then add a to result
		x += a * (b & 1)
		
		# Multiply a by 2
		a <<= 1
		
		# Divide b by 2
		b >>= 1

	return x
```

4. Divide two numbers without using $/$:
```python
def divide(a: int, b: int) -> int:
	# Initialize quotient
	q = 0
	
	# Checking if one of the numbers is negative
	neg = a ^ b < 0
	
	# Make both numbers positive
	a, b = abs(a), abs(b)
	
	# For all bits from MSB to LSB
	for i in range(31, -1, -1):
		
		# Checking if b multiplied by 2 ** i is <= a
		if b << i <= a:
			
			# Subtracting b << i from a
			a -= b << i
			
			# Adding 2 ** i to the answer
			q += 1 << i
	
	# Checking if the result should be negative
	return -q if neg else q
```

5. Optimal hash function:
$(k * p) \&\& ((1 << y) - 1) >> m$

6. Lagrane Four Square method:
$n = a^2 + b^2 + c^2 + d^2$

(n - 1) - (x - 1) % n = (-x) % n

7. Virtual Indexing:
To get the odd index first and then the even indices, e.g. 1, 3, 5, 0, 2, 4:
$\text{Virtual Index} = ((n << 1) + 1) \% (n | 1)$