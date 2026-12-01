$$AX+XB=C$$
$A\in\mathbb{R}^{m\times m},B\in\mathbb{R}^{n\times n},C\in\mathbb{R}^{m\times n},X\in\mathbb{R}^{m\times n}$

When $A$ and $B$ are diagonalizable, the equation becomes elementwise as follows:
$$X_{ij}=\frac{C_{ij}}{\lambda_i+\mu_j}$$
So, the equation has a unique solution if no eigenvalue of $A$ equals the negative of an eigenvalue of $B$.

### Applications

#### Control theory

Stability of systems (Lyapunov equation, $B=A^T$): $AX+XA^T=-Q$. With $Q\succ0$, $A$ is stable iff the solution $X\succ0$.

#### Imaging

Separable denoising/smoothing: Minimize $\|X-Y\|^2+\lambda(\|DX\|^2+\|XD^T\|^2)$, where $Y$ is the noisy image and $D$ is a difference operator. Setting the gradient to zero gives:
$$(I+\lambda D^TD)X+X(\lambda D^TD)=Y$$
	here $A=I+\lambda D^TD$ and $B=\lambda D^TD$.

### Kronecker

Turn the matrix equation into an ordinary linear system like, $Ax=b$.
$\text{vec}(X)$ stacks the columns of $X$ into one long vector. The Kronecker-vector identity is:
$$\text{vec}(AXB)=(B^T\otimes A)\text{vec}(X)$$
So,
- $AX = AXI$, so $\text{vec}(AXI)$ becomes $(I \otimes A)\,\text{vec}(X)$.
- $XB = IXB$, so $\text{vec}(IXB)$ becomes $(B^T \otimes I)\,\text{vec}(X)$.

So $AX + XB = C$ becomes:
$$\underbrace{(I\otimes A+B^T\otimes I)}_{K}\text{vec}(X)=\text{vec}(C)$$

Problem: For $n\times n$ matrices, $K$ is $n^2\times n^2$. Solving it directly costs $O(n^6)$ time and $O(n^4)$ memory, which is practically very slow.

### Eigendecomposition

**Step 1:** Diagonalize both matrices

$$A=P\Lambda P^{-1},\qquad B=QMQ^{-1}$$

Here $\Lambda=\text{diag}(\lambda_i)$ and $M=\text{diag}(\mu_i)$.

**Step 2:** Substitute and simplify
$$P\Lambda P^{-1}X+XQMQ^{-1}=C$$

Multiply by $P^{-1}$ on the left and $Q$ on the right:
$$\Lambda(P^{-1}XQ)+(P^{-1}XQ)M=P^{-1}CQ$$

Let $Y=P^{-1}XQ$ and $\tilde{C}=P^{-1}CQ$. Then:
$$\Lambda Y + Y M = \tilde{C}$$

**Step 3:** Solve entry by entry

Since $\Lambda$ and $M$ are diagonal, entry $(i,j)$ is simply:
$$\lambda_i Y_{ij}+Y_{ij}\mu_j=\tilde{C}_{ij}\Rightarrow Y_{ij}= \frac{\tilde{C}_{ij}}{\lambda_i+\mu_j}$$

**Step 4:** Transform back to get $X$
$$X=PYQ^{-1}$$

Cost is cheaper than Kronecker, $O(n^3)$.
Problem: It needs diagonalizable matrices. If $P$ is ill-conditioned, error might blow up because we have $P$ and $P^{-1}$ and $\text{cond}(P)=\|P\|\|P^{-1}\|$.

### Bartels-Stewart

Similar idea as eigendecomposition, but with *Schur decomposition* instead. That makes the matrices triangular rather than diagonal.

*Schur decomposition* expresses a square matrix $A$ in terms of a unitary matrix $Q$ and an upper triangular matrix $T$:
$$A=QTQ^{H}$$

- For complex matrices, $A$ uses unitary matrix $Q$ and complex upper triangular matrix $T$.
- For real matrices with real eigenvalues, $A$ uses an orthogonal matrix $Q$ and a real upper triangular matrix $T$.

**Step 1:** Schur-decompose both matrices
$$A=URU^*,\qquad B=VSV^*$$

$U$ and $V$ are unitary matrices, and $R$ and $S$ are upper triangular matrices. The eigenvalues sit on their diagonals.

**Step 2:** Transform the equation

Multiply by $U^*$ on the left and $V$ on the right:
$$RY+YS=F,\qquad Y=U^*XV,\;F=U^*CV$$

**Step 3:** Solve column by column

We look at column $k$ of $RY+YS=F$. Since $S$ is upper triangular, column $k$ of $YS$ only involves columns $1$ to $k$ of $Y$:
$$Ry_k+\sum_{j\le k}s_{jk}\,y_j=f_k$$

Move the already-known columns ($j<k$) to the right side:
$$(R+s_{kk}I)\,y_k=f_k-\sum_{j<k}s_{jk}\,y_j$$

$R+s_{kk}I$ is upper triangular, so this is just *back-substitution*. Its diagonal entries are $\lambda_i+\mu_k$, the same “must not be zero” condition as before.

**Step 4:** Transform back to get $X$
$$X = UYV^*$$

#### Hessenberg-Schur

Same as Bartels-Stewart, but it uses Hessenberg decomposition which is faster to compute than Schur decomposition. But, the eigenvalues sit on the main diagonal in Schur decomposition and not in Hessenberg decomposition.

Hessenberg decomposition has one extra subdiagonal below the main diagonal.


### Idea

Grokking paper: Train neural network to compute $(a+b)\;\text{mod}\;p$.
The neural network did not explicitly receive a Discrete Fourier Transform (DFT) algorithm. It learned an internal representation that, when analyzed, turned out to implement something similar to Fourier analysis.

Instead of representing a number $a$ directly, the network learns features like

$$\begin{aligned} x_a &= \cos(\theta_a)\\ y_a &= \sin(\theta_a) \end{aligned}$$
where
$$\theta_a=\frac{2\pi ka}{p}$$
$k$ is the frequency learned by the network.
So, for each selected frequency, the network learns a pair of features: sine and cosine. These are Fourier features.

*Can we do something similar for Sylvester's equation?*
