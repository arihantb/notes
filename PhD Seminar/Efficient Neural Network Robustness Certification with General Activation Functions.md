### Problem

Certifying robustness in neural network classifiers for general activation functions. Bounding the given activation function with linear and quadratic functions.

Given a NN (deep and complex), certify the local robustness of an arbitrary natural example $x_0$ by ensuring all its neighbourhood has the same inference outcome.

### Method

1. Derive the output bounds of NN when the inputs are perturbed within an $\ell_p$ ball and each neuron has different linear approximation bounds on its activation function.
2. Back propagate the linear bounds on the $j^\text{th}$ coordinate of the output layer to get the linear bounds in terms of inputs only.

### Running Example

```mermaid
graph LR
	L1N1((" "))
	L1N2((" "))
	
	L2N1((" "))
	L2N2((" "))
	L2N3((" "))
	L2N4((" "))
	
	L3N1((" "))
	L3N2((" "))
	L3N3((" "))
	L3N4((" "))
	
	L4N1((" "))
	L4N2((" "))
	
	%% Connections Input to Hidden 1
	L1N1 --- L2N1 & L2N2 & L2N3 & L2N4
	L1N2 --- L2N1 & L2N2 & L2N3 & L2N4
	
	%% Connections Hidden 1 to Hidden 2
	L2N1 --- L3N1 & L3N2 & L3N3 & L3N4
	L2N2 --- L3N1 & L3N2 & L3N3 & L3N4
	L2N3 --- L3N1 & L3N2 & L3N3 & L3N4
	L2N4 --- L3N1 & L3N2 & L3N3 & L3N4
	
	%% Connections Hidden 2 to Output
	L3N1 --- L4N1 & L4N2
	L3N2 --- L4N1 & L4N2
	L3N3 --- L4N1 & L4N2
	L3N4 --- L4N1 & L4N2
```

$x_0=\begin{bmatrix}0.5\\-0.2\end{bmatrix}$
$W^{(1)}=\begin{bmatrix}0.050&-0.014\\0.065&0.152\\-0.023&-0.023\\0.158&0.077\end{bmatrix},\quad b^{(1)}=\begin{bmatrix}-0.047\\0.054\\-0.046\\-0.047\end{bmatrix}$
$W^{(2)}=\begin{bmatrix}0.024&-0.191&-0.172&-0.056\\-0.101&0.031&-0.091&-0.141\\0.147&-0.023&0.007&-0.142\\-0.054&0.011&-0.115&0.038\end{bmatrix},\quad b^{(2)}=\begin{bmatrix}-0.060\\-0.029\\-0.060\\0.185\end{bmatrix}$
$W^{(3)}=\begin{bmatrix}-0.001&-0.106&0.082&-0.122\\0.021&-0.196&-0.133&0.020\end{bmatrix},\quad b^{(3)}=\begin{bmatrix}0.074\\0.017\end{bmatrix}$

$\Phi_0(x)=\begin{bmatrix}-0.019\\0.056\\-0.053\\0.017\end{bmatrix}$
$\Phi_1(x)=\begin{bmatrix}-0.072\\-0.030\\-0.064\\0.186\end{bmatrix}$
$\Phi_2(x)=\begin{bmatrix}0.051\\0.021\end{bmatrix}$

Let $\varepsilon=0.1$.

$u_r^{(1)}=W_{r,:}^{(1)}x_0+b_r^{(1)}+\varepsilon\cdot\lVert W_{r,:}^{(1)}\rVert_1$
$l_r^{(1)}=W_{r,:}^{(1)}x_0+b_r^{(1)}-\varepsilon\cdot\lVert W_{r,:}^{(1)}\rVert_1$

| $r$ | $W^{(1)}x_0$                         | $+b^{(1)}$  | result    |
| --- | ------------------------------------ | ----------- | --------- |
| $1$ | $0.050(0.5)+(-0.014)(-0.2)=0.0278$   | $+(-0.047)$ | $-0.0192$ |
| $2$ | $0.065(0.5)+0.152(-0.2)=0.0021$      | $+0.054$    | $0.0561$  |
| $3$ | $-0.023(0.5)+(-0.023)(-0.2)=-0.0069$ | $+(-0.046)$ | $-0.0529$ |
| $4$ | $0.158(0.5)+0.077(−0.2)=0.0636$      | $+(−0.047)$ | $0.0166$  |

| $r$ | $\lVert W^{(1)}_{r,:}\rVert_1$ | $\varepsilon\cdot\lVert\cdot\rVert_1(\varepsilon=0.1)$ |
| --- | ------------------------------ | ------------------------------------------------------ |
| $1$ | $0.050 + 0.014 = 0.064$        | $0.0064$                                               |
| $2$ | $0.065 + 0.152 = 0.217$        | $0.0217$                                               |
| $3$ | $0.023 + 0.023 = 0.046$        | $0.0046$                                               |
| $4$ | $0.158 + 0.077 = 0.235$        | $0.0235$                                               |

Layer $1$, pre-activation bounds:

| $r$ | $l_r^{(1)}$ | $u_r^{(1)}$ |
| --- | ----------- | ----------- |
| $1$ | $-0.0256$   | $-0.0128$   |
| $2$ | $0.0344$    | $0.0778$    |
| $3$ | $-0.0575$   | $-0.0483$   |
| $4$ | $-0.0069$   | $0.0401$    |

Linear bounds on ReLU for each layer-$1$ neuron:
Neurons $1,3$: $h_U=h_L=0$. So, $(\alpha_U,\beta_U)=(\alpha_L,\beta_L)=(0,0)$
Neuron $2$: $h_U=h_L=y$. So, $(\alpha_U,\beta_U)=(\alpha_L,\beta_L)=(1,0)$.
Neuron $4$:
- Upper: $\alpha_U=\frac{u}{u-l}=\frac{0.0401}{0.0470}=0.8532$, $\beta_U=-l=0.0069$. So line is $0.8532\cdot(y+0.0069)$.
- Lower: Here, $u=0.0401$ and $\lvert l\lvert=0.0069$, so, $u>\lvert l\lvert$ which implies, $a=1$ and $h_L=y$. Therefore, $(\alpha_L,\beta_L)=(1,0)$.

Layer $1$ activation bounds summary:

| $r$ | $\alpha_U$ | $\beta_U$ | $\alpha_L$ | $\beta_L$ |
| --- | ---------- | --------- | ---------- | --------- |
| $1$ | $0$        | $0$       | $0$        | $0$       |
| $2$ | $1$        | $0$       | $1$        | $0$       |
| $3$ | $0$        | $0$       | $0$        | $0$       |
| $4$ | $0.8532$   | $0.0069$  | $1$        | $0$       |
...


### Limitations


### My Understanding

CROWN is used for certifying NNs using linear and quadratic upper and lower bounds for general activation functions that are not necessarily piece-wise linear.
For a given input $x_0$ at the first layer (input layer), create an $\ell_p$ ball centred at $x_0$. Any input perturbation at a minimum distance $d$ which causes misclassification of output is the largest possible robustness certification of the NN.
Finding the exact minimum distortion even with ReLU activation is NP-complete.
$\varepsilon$ is an input parameter (hyperparameter), which is tuned to get the smallest possible $\ell_p$ ball.
Each neuron will have an activation function associated with it, before that function acts upon the value it gets from the previous layer or if it is the input layer then the input value itself, the lower and upper bounds are established based on the $\varepsilon$. This is called as pre-activation bound.
Then, using that pre-activation bound, the activation bounds are calculated for each neuron.
The activation bounds have parameters, $\alpha$: the slope of the bound, $\beta$: the shift in x-intercept of the bound.
Then, we use the above both to compute the pre-activation bounds for the next layer (let's say layer 2) and use that to get the activation bound for the next layer (layer 2).
Essentially, the workflow is as follows:
1. Compute $l^{(1)}$, $u^{(1)}$ closed-form from input.
2. From \[$l^{(1)}$, $u^{(1)}$\], compute activation bounds $(\alpha,\beta)$ for layer $1$.
3. Use those to compute $l^{(2)}$, $u^{(2)}$ via the backward-propagation formula (theorem $3.2$ to get linear coefficients and corollary $3.3$ to get the scalar bounds).
4. From \[$l^{(2)}$, $u^{(2)}$\], compute activation bounds for layer $2$.
5. Continue until reaching layer $m$.
Quadratic bounds are tighter than linear bounds (useful for tanh, sigmoid non-linear activation functions).

#### Why Dual Norm?

It gives a closed-form answer instead of requiring to solve an optimization problem. Without it, computing max $\Lambda\cdot x$ over the $\varepsilon$-ball would mean running an optimizer every single time. With the dual norm, it's just a formula: $\varepsilon\lVert\Lambda\rVert_q+\Lambda\cdot x_0$. This is the reason, CROWN can certify networks in seconds.

Example:

Setup:
- $\Lambda=[3,-4,2]$ (the linear coefficient vector)
- $x_0=[1,0,-1]$ (center of the ball)
- $\varepsilon=0.5$
Perturbation norm: $\ell_\infty$

We want: max over $x\in B_\infty(x_0,0.5)$ of $\Lambda\cdot x$.
The $\ell_\infty$ ball means each coordinate independently satisfies $\lvert x_{0i}-x_{0i}\rvert\le0.5$, i.e., each $x_i$ ranges in $[x_{0i}-0.5,x_{0i}+0.5]$:

- $x_1\in[0.5,1.5]$
- $x_2\in[-0.5,0.5]$
- $x_3\in[-1.5,-0.5]$


Using LP Solver:
- $x_1$ term (coefficient $+3$): to maximize, push $x_1$ to its largest, $x_1=1.5$. Contribution: $3(1.5)=4.5$
- $x_2$ term (coefficient $-4$): to maximize, push $x_2$ to its smallest, $x_2=-0.5$. Contribution: $-4(-0.5)=+2.0$
- $x_3$ term (coefficient $+2$): to maximize, push $x_3$ to its largest, $x_3=-0.5$. Contribution: $2(-0.5)=-1.0$

Total max = $4.5+2.0-1.0=5.5$, achieved at $x^*=[1.5,-0.5,-0.5]$.


Using Dual Norm:

Center value $\Lambda\cdot x_0$: $3(1)+(-4)0+2(-1)=3+0-2=1$.
Dual Norm, $\lVert\Lambda\rVert_q$ with $q=1$: $\lvert3\rvert+\lvert-4\rvert+\lvert2\rvert=3+4+2=9$.

Total max = $0.5*9+1=5.5$.

### Proof of Dual Norm using Hölder's Inequality

Firstly, suppose $\lVert\cdot\rVert$ is a norm on $\mathbb{R}^n$, and the dual norm $\lVert\cdot\rVert_∗$ is defined as

$$\lVert z\rVert_∗\coloneq\sup\{z^\top x:x\in\mathbb{R}^n,\lVert x\rVert\le1\}$$

for all $z\in\mathbb{R}^n$. Note that the quantity $z^\top x=z\cdot x=\sum_{i=1}^{n}z_ix_i$ is just the dot product of $z$ and $x$ if thought of both as row vectors.

Fix $p,q\in(1,\infty)$ Holder conjugates (i.e. $\frac{1}{p}+\frac{1}{q}=1$). Furthermore, fix $z=(z_1,\ldots,z_n)\in\mathbb{R}^n$. We will show that

$$\sup\left\{\sum_{i=1}^{n}z_ix_i:x=(x_1,\ldots,x_n)\in\mathbb{R}^n,\lVert x\rVert_q\le1\right\}=\lVert z\rVert_p$$

We may assume without loss of generality that $z\ne0$, otherwise both norms are trivially zero.

Let $x=(x_1,\ldots,x_n)\in\mathbb{R}^n$ with $\lVert x\rVert_q\le1$ be given. We have by Hölder's inequality that

$$\sum_{i=1}^{n}z_ix_i\le\sum_{i=1}^{n}\lvert z_ix_i\rvert=\lVert zx\rVert_1\le\lVert z\rVert_p\lVert x\rVert_q\le\lVert z\rVert_p$$

Hence the supremum in question is at most $\lVert z\rVert_p$. In order to show that the supremum is exactly $\lVert z\rVert_p$, it suffices to find a single $y\in\mathbb{R}^n$ with $\lVert y\rVert_q\le1$ such that $\sum_{i=1}^{n}z_iy_i=\lVert z\rVert_p$.

Let $x\coloneq\text{sign}(z)\lvert z\rvert^{p-1}$, i.e. $x_i\coloneq\text{sign}(z_i)\lvert z_i\rvert^{p-1}$ for all $i=1,\ldots,n$. We calculate

$$\sum_{i=1}^{n}z_ix_i=\sum_{i=1}^{n}z_i\text{sign}(z_i)\lvert z_i\rvert^{p−1}=\sum_{i=1}^{n}\lvert z_i\rvert_p=\lVert z\rVert_p^p$$

where here we used the fact that $z_i\text{sign}(z_i)=\lvert z_i\rvert$. Furthermore, we calculate

$$\lVert x\rVert_q^q=\sum_{i=1}^{n}\lvert x_i\rvert^q=\sum_{i=1}^{n}\lvert\text{sign}(z_i)\lvert z_i\rvert^{p-1}\rvert^q=\sum_{i=1}^{n}\lvert z_i\rvert^{q(p-1)}=\sum_{i=1}^{n}\lvert z_i\rvert^p=\lVert z\rVert_p^p$$

where here we used the fact that since $\frac{1}{p}+\frac{1}{q}=1$ we have $q(p-1)=p$. Now choose $y\coloneq\frac{x}{\lVert x\rVert_q}$ (this is where we used the fact that $z\ne0$, so that $\lVert x\rVert_q>0$). By construction we have $\lVert y\rVert_q=1$, and

$$\sum_{i=1}^{n}z_iy_i=\sum_{i=1}^{n}z_i\frac{x_i}{\lVert x\rVert_q}=\frac{1}{\lVert x\rVert_q}\sum_{i=1}^{n}z_ix_i$$

and using the fact that $\lVert x\rVert_q=(\lVert x\rVert_q^q)^{1/q}=(\lVert z\rVert_p^p)^{1/q}=\lVert z\rVert_p^{p/q}$ and that $\sum_{i=1}^{n}z_ix_i=\lVert z\rVert_p^p$ we have that

$$\frac{1}{\lVert x\rVert_q}\sum_{i=1}^{n}z_ix_i=\frac{1}{\lVert z\rVert_p^{p/q}}\lVert z\rVert_p^p=\lVert z\rVert_p^{p-p/q}=\lVert z\rVert_p$$

where here we used the fact that $\frac{1}{p}+\frac{1}{q}=1$ implies $p-p/q=p(1-1/q)=p(1/p)=1$. Thus we have found $y\in\mathbb{R}^n$ with $\lVert y\rVert_q\le1$ such that $\sum_{i=1}^{n}z_iy_i=\lVert z\rVert_p$ as desired, completing the proof.

Note: If the norm exponents did not satisfy $\frac{1}{p}+\frac{1}{q}=1$, scaling the domain or the range would cause one side of the inequality to grow faster than the other, which would then make it easy to find functions that violate the inequality.