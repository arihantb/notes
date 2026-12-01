## Chapter 3

The crux of the chapter is to see if we can do linear algebra fast with small numbers.

Theorem 3.1 says that every subspace has two faces:
- A generator: built from basis vectors
- An equation: cut by many finite linear hyperplanes

Corollaries:
- 3.1a: solutions of $Ax=0$ come from finitely many vectors which forms null space of $A$.
- 3.1b: a clean test for when $Ax=b$ is solvable (the vector $y$ is the certificate).
- 3.1c: all solutions = one solution + null space.
- 3.1d: when one equation is forced by others, i.e., the linear combination of the constraints.

The above corollaries are the facts about the solution sets. They only say things exists, like a solution exists or a certificate exists. They say nothing about whether those things are computable or of their size.

Size = how many bits are required for a number. This matters because an algorithm is polynomially fast if the numbers stay small.

Good characterization = the 'yes' or 'no' answers have short, checkable certificates. For example, corollary 3.1b shows a solution if solvable otherwise if unsolvable, shows the certificate $y$. But the above corollaries can't bound the size of those certificates.

Theorem 3.2 (size of $\mathrm{det}<2\sigma$) is the key technical fact that shows the missing size bound. Once the determinants are provably small, everything is solvable in polynomial time.

Corollaries:
- 3.2a: Gaussian elimination runs in polynomial time.
- 3.2b: if $Ax=b$ is solvable, there's a small solution.
- 3.2c: if unsolvable, there's a small certificate $y$.
- 3.2d: the inverse and related quantities have small size.

Corollaries 3.2 are computational upgrades of 3.1. Corollaries 3.1 said that the objects exists, whereas 3.2 says that they're small and findable.

## Chapter 4

The crux of the chapter is to see if we can do linear algebra over the integers and is it still fast? Chapter 3 answers this for reals whereas this chapter redoes the entire story for integers.

The difficulty: Over reals, we can divide by anything, so Gaussian elimination reaches a clean form easily, whereas, over integers, we are restricted to integer column operations, and no division is allowed. So we need a new normal form, Hermite Normal Form.

### Uses of Hermite Normal Form

1. Solving integer linear systems (diophantine equations): An integer system $Ax=b$ only has a solution if $b$ lies in the integer span of the columns of $A$. By computing the HNF of $A$ using an invertible integer (unimodular) matrix $U$ (such that $AU=H$), we transform a complex, coupled system into a simple, triangular system $Hy=b$ (where $x=Uy$). Because $H$ is triangular, we can use back-substitution while strictly enforcing that every intermediate step results in an integer.
2. Real linear systems ($\mathbb{R}$) form a field, meaning every non-zero element has a multiplicative inverse (e.g., inverse of $2$ is $0.5$). Integer systems ($\mathbb{Z}$) form a ring, where only $1$ and $-1$ have integer inverses. Now, if we use Gaussian elimination on an integer matrix, we will quickly introduce fractions, completely losing track of whether the final answers can actually be integers. HNF strictly uses unimodular operations guaranteeing that the transformation process itself never introduces fractions.
3. An integer lattice $\mathcal{L}$ is the set of all integer linear combinations of collection of vectors. A single lattice can be described by infinitely many different bases. HNF provides a unique canonical basis for any given lattice. It takes highly skewed, unaligned basis vectors and transforms them into a deterministic triangular basis. This makes it trivial to check if two entirely different sets of vectors actually generate the exact same lattice.
4. Integer Linear Programming tackles optimization problems where variables must be integers. High-dimensional ILPs are notoriously difficult to solve (NP-Hard). HNF is used to preprocess and compress constraints. If an ILP contains a set of strict inequality constraints $Ax=b$, HNF can eliminate variables, remove redundant constraints, and map the problem into a lower-dimensional space containing only independent integer variables.

Theorem 4.1 is the integer replacement for Gaussian elimination. Any full row rank rational matrix can be pushed to a canonical triangular shape using only integer column operations. The argument inside the proof is really the Euclidean algorithm (which is covered in chapter 5).

Corollaries:
- 4.1a: when does $Ax=b$ have an integer solution? This is an integer analogue of corollary 3.1b and it gives a good characterization: solvable $\to$ show the integer $x$; unsolvable $\to$ show a $y$ with $yA$ integral but $yb$ fractional.
- 4.1b: finitely generated groups of rational vectors are lattices.
- 4.1c: gcd of maximal subdeterminants = $1$ $\iff$ always integrally solvable $\iff$ a dual integrality condition. This links determinants to integer solvability.

Theorem 4.2 is what chapter 3 never needed. Over reals, nobody cares whether echelon form is unique. Over integers, uniqueness is the whole payoff: it makes the HNF a genuine fingerprint of the lattice.

Result of theorem 4.2: "do these two matrices generate the same lattice?" - a question about infinitely many points collapses into "are these two HNFs literally equal?". A hard question becomes trivially checkable. This is why canonical form of HNF is important.

Theorem 4.3 shows all the ways of saying $\mathrm{det}=\pm1\iff$ integer-invertible $\iff$ generates $\mathbb{Z}^n$ $\iff$ HNF is $I$ $\iff$ product of column operations.

Corollaries:
- 4.3a: same lattice $\iff$ related by column operations $\iff$ $A'=AU$ with $U$ unimodular.
- 4.3b: $AU=\begin{bmatrix}B & 0\end{bmatrix}$ is the Hermite normal form. There is a unique $U$ if $A$ is nonsingular.

Dual Lattice: Chapter 3 paired a subspace $L$ with its orthogonal complement $L^\bot$. Chapter 4 pairs a lattice $\Lambda$ with its dual $\Lambda^\bot$.

Smith Normal Form: HNF uses column operations only. SNF allows both row and column operations, reaching a diagonal form $\mathrm{diag}(d_1,\ldots,d_r)$ with $d_1\mid d_2\mid\cdots\mid d_r$.

HNF answers "what is a canonical basis for this lattice?"
SNF answers "how does this lattice sit inside $\mathbb{Z}^n$?"

## Chapter 5

Chapter 4 proved integer linear algebra works, Hermite normal form exists, lattices behave, integer solvability has a clean criterion. But every proof there was an existence proof.

Chapter 5 asks the follow-up: is any of it fast?
It's the exact mirror of Chapter 3. Chapter 3 tool linear algebra (Gaussian elimination) and proved it polynomial. Chapter 5 takes integer linear algebra (HNF) and does the same. Same job, harder because you can't divide.

Theorem 5.1 proves that Euclidean algorithm is polynomial. This isn't obvious. Polynomial means polynomial in the size (number of digits) not in the value.

Corollary 5.1a solves one diophantine equation fast. If there are $n$ variables. Each recursive call computes one gcd using the Extended Euclidean Algorithm (polynomial time), removes one variable. So the recursion depth is $n-1$. Each level performs only polynomial work. Hence the total running time is still polynomial.
The proof repeatedly compresses two variables into one:
$$a_1e_1+a_2e_2 \quad\longrightarrow\quad\gcd(a_1,a_2)e'$$
Theorem 5.2 states that the Hermite normal form $\begin{bmatrix}B & 0\end{bmatrix}$ of a rational matrix $A$ of full row rank is polynomially bounded by the size of $A$ and there exists a unimodular matrix $U$ with $AU=\begin{bmatrix}B & 0\end{bmatrix}$ where $U$ is also polynomially bounded by the size of $A$.

The HNF of $\begin{bmatrix}A' & A''\\0 & I\end{bmatrix}$ is $\begin{bmatrix}B & 0\\B' & B''\end{bmatrix}$. The lower block $\begin{bmatrix}0 & I\end{bmatrix}$ is to track the elementary column operations on upper block to get the unimodular matrix $U$.

Corollaries:
- 5.2a: the solution of rational $Ax=b$ is polynomially bounded by the sizes of $A$ and $b$.
- 5.2b: if an integral solution exists for $Ax=b$, then it can be verified in polynomial time by plugging it in $Ax=b$, if it doesn't exists, then there exists a vector $y$ which is a certificate for no integral solution.

Polynomial algorithm to determine the Hermite normal form:
1. The last $m$ columns are $M\cdot I$, the $i^{th}$ row already contains the entry $M$ at column $n+i$. For every element $a_{ik}$ in the current row $i$ and $k\ne n+i$, apply a column operation to reduce it to modulo $M$: $\mathrm{col}(k)\gets\mathrm{col}(k)-\lfloor\frac{a_{ik}}{M}\rfloor\cdot\mathrm{col}(n+i)$. This ensures that every entry in the entire matrix is strictly bounded between $0$ and $M$.
2. For the current row $i$, look at the entries from column $i$ to $n+m$. Use the extended Euclidean algorithm via column operations to clear out entries and find the g.c.d.:
	1. Pick two columns $j_1$ and $j_2$ that have non-zero entries in row $i$. Suppose $a_{ij_1}\ge a_{ij_2}>0$.
	2. Compute the quotient $q=\lfloor\frac{a_{ij_1}}{a_{ij_2}}\rfloor$.
	3. Perform the elementary column operation: $\mathrm{col}(j_1)\gets\mathrm{col}(j_1)-q\cdot\mathrm{col}(j_2)$.
	4. Repeat this until only one non-zero entry remains in row $i$. This remaining entry is exactly the g.c.d. of the elements in that row.
3. Swap the column so that this unique non-zero g.c.d. entry moves to the diagonal position $(i,i)$. This is the pivot, $h_{ii}$. Because all the numbers were initially bounded by $M$, the Euclidean reduction takes a polynomial number of steps.  
4. To satisfy the strict definition of HNF, the pivot $h_{ii}$ must be the strictly largest element in its row, and all entries to its left must be reduced. So, for each column $k<i$, compute $q=\lfloor\frac{a_{ik}}{h_{ii}}\rfloor$. Clean the row by running $\mathrm{col}(k)\gets\mathrm{col}(k)-q\cdot\mathrm{col}(i)$. This ensures that $0\le a_{ik}<h_{ii}$ for all elements to the left of pivot.  
5. Repeat this for all rows. Once the row $m$ is finished, all the remaining columns from $m+1$ to $n+m$ will have been completely reduced to all-zero columns. Thus reducing $A$ to its HNF form.

Theorem 5.3 states that the above method to find the Hermite normal form is polynomial in time. This is because each step is polynomially bounded by $n$ and $\log_2M$.

Corollaries:
- 5.3a: for a rational matrix $A$ of full row rank, the unimodular matrix $U$ can be found in polynomial time such that $AU$ is in HNF. $U$ can be found by applying the same column operations to the identity matrix of size $(n+m)\times(n+m)$.
- 5.3b: if there exists a solution to $Ax=b$, then it could be found in polynomial time. If $B^{-1}b$ is integral, then $x\coloneq U\begin{pmatrix}B^{-1}b\\0\end{pmatrix}$ is an integral solution for $Ax=b$. If $B^{-1}b$ is not integral, then, $Ax=b$ has no integral solution.
- 5.3c: the integral vectors $x_0,x_1,\ldots,x_t$ can be found in polynomial time such that $\{x\mid Ax=b;x\ \mathrm{integral}\}=\{x_0+\lambda_1x_1+\cdots+\lambda_tx_t\mid\lambda_1,\ldots,\lambda_t\in\mathbb{Z}\}$ with $x_1,\ldots,x_t$ linearly independent.

## Chapter 6

