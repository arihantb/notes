```mermaid
graph LR
    %% Bounding Inputs
    Bound1["[-1, 1]"] --> X1
    Bound2["[-1, 1]"] --> X2

    %% Input Layer
    subgraph Inputs [Inputs]
        X1((x1))
        X2((x2))
    end

    %% Hidden Layer 1 (Linear Combinations)
    subgraph Hidden_Linear [Hidden Layer: Linear Combinations]
        H1[h1 = -x1 + 2x2 + 1]
        H2[h2 = x1 + 2x2 + 1]
    end

    %% Hidden Layer 2 (Activations)
    subgraph Hidden_Activation [Hidden Layer: ReLU Activations]
        Z1((z1 = ReLU))
        Z2((z2 = ReLU))
    end

    %% Output Layer
    subgraph Output [Output Layer]
        F[f = z1 - z2 + 2.5]
    end

    %% Connections and Weights
    X1 -- W = -1 --> H1
    X1 -- W = 1 --> H2
    X2 -- W = 2 --> H1
    X2 -- W = 2 --> H2

    %% Bias implicit in node equations, passing to activation
    H1 --> Z1
    H2 --> Z2

    %% Output connections and weights
    Z1 -- W = 1 --> F
    Z2 -- W = -1 --> F

    %% Styling
    style X1 fill:#f9f,stroke:#333,stroke-width:2px
    style X2 fill:#f9f,stroke:#333,stroke-width:2px
    style Z1 fill:#bbf,stroke:#333,stroke-width:2px
    style Z2 fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#bfb,stroke:#333,stroke-width:2px
    style Bound1 fill:#eee,stroke:#999,stroke-dasharray: 5 5
    style Bound2 fill:#eee,stroke:#999,stroke-dasharray: 5 5
```

Here both the neurons $h_1$ and $h_2$ are unstable because both $\in[-2,4]$.

The goal is to prove that $f\ge0\ \forall x\in C$.

## True Minimum

| $h_1$ | $h_2$ | $f$                     | smallest value                                                                      |
| ----- | ----- | ----------------------- | ----------------------------------------------------------------------------------- |
| on    | on    | $h_1-h_2+2.5=-2x_1+2.5$ | $x_1\le1\implies f=0.5$                                                             |
| on    | off   | $h_1+2.5$               | $h_1\ge0\implies f\ge2.5$                                                           |
| off   | on    | $-h_2+2.5$              | $h_1<0\implies2x_2<x_1-1\implies h_2<2x_1$<br>$x_1\le1\implies h_2<2\implies f>0.5$ |
| off   | off   | $2.5$                   | $f=2.5$                                                                             |
So, $\boxed{f\ge0.5}$.

True minimum of $0.5$ reached at $x_1=1,x_2\in[0,1]$.
For each method below which gives a floor (guaranteed lower bound). If floor $\ge0$, then $f\ge$ floor $\implies f\ge0$ which means the network is safe. Negative floor is a loose bound and means unknown (either the bound is too loose or the network really is unsafe).

- Incomplete verifiers (IBP, CROWN, $\alpha$-CROWN) are sound: a floor $\ge0$ really proves safe. But the floor may be too loose, so they can return unknown.
- Complete verifiers (MILP, SMT, BaB with exact leaf solving, $\beta$-CROWN + BaB) always reach a definite answer given enough time: safe, or unsafe with a counterexample.

## IBP

Treat everything as independent intervals

$z_1=\mathrm{ReLU}(h_1)\in[0,4]$.
$z_2=\mathrm{ReLU}(h_2)\in[0,4]$.

So, $f=z_1-z_2+2.5\ge0-4+2.5=-1.5$.
Therefore, $\boxed{f\ge-1.5}$. A very loose bound.

**Limitation:** IBP assumes $z_1=0$ and $z_2=4$ can happen at the same time. They can't, $z_2=4$ only at $x_1=1,x_2=1$, but at that point, $z_1=2$.
IBP doesn't know that $z_1$ and $z_2$ come from same $x$, i.e., they share $x_1$ and $x_2$.


## CROWN

Keep everything as linear formulas in $x$, so that the link is not lost. Replace each $\mathrm{ReLU}$ with its straight line approximation.

![[Pasted image 20261103102810.png]]

$z_1$ has positive coefficient, so, we need $z_1$'s lower line.
$z_2$ has negative coefficient, so, we need $z_2$'s upper line.

$f=z_1-z_2+2.5\ge\alpha h_1-\frac{u}{u-l}(h_2-l)+2.5$.

for $z_2$, $l=-2,u=4$. So,
$f\ge\alpha h_1-\frac{2}{3}(h_2+2)+2.5$
$f\ge\alpha h_1-\frac{2}{3}h_2+\frac{7}{6}$.

Rules:
- $u>|l|\implies\alpha=1$.
- $u<|l|\implies\alpha=0$.

So,
$f\ge h_1-\frac{2}{3}h_2+\frac{7}{6}$. Plugging in $h_1,h_2$.
$f\ge-\frac{5}{3}x_1+\frac{2}{3}x_2+\frac{3}{2}$.

$x_1=1,x_2=-1\implies f\ge-\frac{5}{3}-\frac{2}{3}+\frac{3}{2}$.
So, $\boxed{f\ge-0.83}$. Tighter than IBP, yet still loose.

**Limitation:** $\alpha=1$ was a rule of thumb and not the best choice for this $f$.


## $\alpha$-CROWN

Treat $\alpha$ as an optimization variable and tune it using gradient ascent.

Previously we had,
$f\ge\alpha h_1-\frac{2}{3}h_2+\frac{7}{6}$. Plugging in $h_1,h_2$.
$f\ge(-\alpha-\frac{2}{3})x_1+(2\alpha-\frac{4}{3})x_2+\alpha+\frac{1}{2}$.

Solve for $\alpha$ using gradient ascent. So, at $\alpha=\frac{2}{3}$,
$f\ge-\frac{4}{3}x_1+\frac{7}{6}$.

$x_1=1\implies f\ge-\frac{1}{6}$.
So, $\boxed{f\ge-0.17}$. Tighter than CROWN, yet still loose.

**Limitation:** $z_2$'s upper line is fixed and is an approximation.


## $\alpha$-CROWN + BaB

Stop approximating $\mathrm{ReLU}$ and split it into two exact cases. Neurons are split on heuristics based on BaBSR paper. Here $h_1$ is split for illustration. BaBSR or FSB would actually pick $h_2$, which proves safe in just $2$ subdomains.

Split $h_1$ into two branches:

**Branch 1:** $h_1$ on ($z_1=h_1$ exactly)
Now, split on $h_2$:
- $h_2$ on ($z_2=h_2$ exactly): $f\ge h_1-h_2+2.5=-2x_1+2.5$. $x_1\le1\implies f\ge0.5$.
- $h_2$ off ($z_2=0$ exactly): $f\ge h_1+2.5$. $h_1=-2\implies f\ge0.5$.

**Branch 2:** $h_1$ off ($z_1=0$ exactly)
Now, split on $h_2$:
- $h_2$ on ($z_2=h_2$ exactly): $f\ge-h_2+2.5$. $h_2\le4\implies f\ge-1.5$.
- $h_2$ off ($z_2=0$ exactly): $f\ge2.5$.

Here, every split is done, but the case ($h_1$ off, $h_2$ on), is still stuck because the floor is still $<0$.
Paper's workaround is to call LP solver on leaf that is stuck.

For that branch and split, $h_2=4$ at $x_1=1,x_2=1$, but at that point, $h_1=2$, so, $h_1$ is on, but that branch says $h_1$ is off.
LP adds the constraint $h_1\le0$ (together with $h_2\ge0$ and the box) and finds the maximum of $h_2$. That maximum is $2$, so,
$f\ge-2+2.5=0.5$.

Minimum of all branches give, $\boxed{f\ge0.5}$. Tighter bound than all previous and is exact.

**Limitation:** It took $4$ leaves and $1$ LP call which is slower and cannot be run on GPU.


## $\beta$-CROWN + BaB

Put the split condition into the bound itself.

In branch $h_1$ off, $h_1<0$. So, for any $\beta\ge0$, adding $\beta h_1$ to RHS can make it smaller, so it is still a valid floor. So,
$f\ge\text{(old floor)}+\beta h_1$.
If $h_1$ would have been on, then, we would have subtract $\beta h_1$.

**Branch 1:** $h_1$ off ($z_1=0$ exactly). So, $f=-z_2+2.5$.

$z_2$ has negative coefficient, so, we need $z_2$'s upper line and like before,
$f\ge-\frac{2}{3}h_2+\frac{7}{6}$. Plugging in $h_2$.
$f\ge-\frac{2}{3}x_1-\frac{4}{3}x_2+0.5$.

Problem with $\alpha$-CROWN: $x_1=1,x_2=1\implies f\ge-1.5$. But, at that point, $h_1=2$, which is on, but the assumption was off. So, $x_1=1,x_2=1$ isn't in the branch.

$\beta$-trick is to penalize points that break the split.
$f\ge-\frac{2}{3}x_1-\frac{4}{3}x_2+0.5+\beta h_1$. Plugging in $h_1$.
$f\ge(-\frac{2}{3}-\beta)x_1+(-\frac{4}{3}+2\beta)x_2+0.5+\beta$.

Solve for $\beta$ using gradient ascent. So, at $\beta=\frac{2}{3}$,
$f\ge-\frac{4}{3}x_1+\frac{7}{6}$.

$x_1=1\implies f\ge-\frac{1}{6}$.
So, $f\ge-0.17$. Same as $\alpha$-CROWN on the whole box, but much better than $\alpha$-CROWN on this branch, $-1.5\to-0.17$.

This gap is from $z_2$'s triangle being too loose. It was built from $h_2\in[-2,4]$ which was calculated over the whole box. But, $h_2=4$ at $x_1=1,x_2=1$, at that point, $h_1=2$ which is on, but assumption was off.

So, we apply the penalty to $h_2$.
$h_2\le h_2-\beta'h_1$.

$h_2-\beta'h_1=(1+\beta')x_1+(2-2\beta')x_2+1-\beta'$. Maximize over $x_1,x_2$ and minimize over $\beta'$.
$h_2-\beta'h_1=2+|2-2\beta'|$. This is minimum at $\beta'=1$.
$h_2-\beta'h_1=2\implies h_2\le2$. So, $h_2\in[-2,2]$.

New line for $z_2$ goes from $(-2,0)$ to $(2,2)$. So,
$z_2\le\frac{1}{2}(h_2+2)=\frac{h_2}{2}+1$. So,
$f\ge-\frac{h_2}{2}+1.5$. Plugging in $h_2$.
$f\ge-\frac{x_1}{2}-x_2+1$.

$x_1=1,x_2=1\implies f\ge-0.5$. But, $x_1=1,x_2=1$ not in branch.

Applying $\beta$-penalty.

$f\ge-\frac{x_1}{2}-x_2+1+\beta h_1$. Plugging in $h_1$.
$f\ge(-\frac{1}{2}-\beta)x_1+(-1+2\beta)x_2+1+\beta$.

Solve for $\beta$ using gradient ascent. So, at $\beta=\frac{1}{2}$,
$f\ge-x_1+1.5$.

$x_1=1\implies f\ge0.5$.

**Branch 2:** $h_1$ on ($z_1=h_1$ exactly). So, $f=h_1-z_2+2.5$.

$z_2$ has negative coefficient, so, we need $z_2$'s upper line and like before,
$f\ge h_1-\frac{2}{3}h_2+\frac{7}{6}$. Plugging in $h_1,h_2$.
$f\ge-\frac{5}{3}x_1+\frac{2}{3}x_2+1.5$.

Problem with $\alpha$-CROWN: $x_1=1,x_2=-1\implies f\ge-0.83$. But, at that point, $h_1=-2$, which is off, but the assumption was on. So, $x_1=1,x_2=-1$ isn't in the branch.

Applying the $\beta$-penalty. But note here that $h_1\ge0$, so, we need to add $-\beta h_1$.

$f\ge-\frac{5}{3}x_1+\frac{2}{3}x_2+1.5-\beta h_1$. Plugging in $h_1$.
$f\ge(-\frac{5}{3}+\beta)x_1+(\frac{2}{3}-2\beta)x_2+1.5-\beta$.

Solve for $\beta$ using gradient ascent. So, at $\beta=\frac{1}{3}$,
$f\ge-\frac{4}{3}x_1+\frac{7}{6}$.

$x_1=1\implies f\ge-\frac{1}{6}$.
So, $f\ge-0.17$. Same as $\alpha$-CROWN on the whole box, but much better than $\alpha$-CROWN on this branch, $-0.83\to-0.17$.

$h_2=4$ at $x_1=1,x_2=1$. At that point, $h_1=2$ which is on and the assumption was on. So, we are stuck.
So, now we apply split on $h_2$.

- $h_2$ on ($z_2=h_2$ exactly). So, $f\ge h_1-h_2+2.5=-2x_1+2.5$. $x_1\le1\implies f\ge0.5$.
- $h_2$ off ($z_2=0$ exactly). So, $f\ge h_1+2.5$. Plugging in $h_1$.
	$f\ge-x_1+2x_2+3.5$. At $x_1=1,x_2=-1$, $f\ge0.5$, but, $x_1=1,x_2=-1$ is not in branch, conflict at $h_1$.
	Adding $\beta$-penalty,
	$f\ge-x_1+2x_2+3.5-\beta h_1$. Plugging in $h_1$.
	$f\ge(-1+\beta)x_1+(2-2\beta)x_2+3.5-\beta$.
	Solve for $\beta$ using gradient ascent. So, at $\beta=1$,
	$f\ge2.5$.

Now, all the bounds are $\ge0$.
Taking the minimum over all the branches, we get, $\boxed{f\ge0.5}$. This is exact.

$\beta$-CROWN used $3$ subdomains and no LP call whereas, $\alpha$-CROWN + BaB needed $4$ leaves plus $1$ LP call.
