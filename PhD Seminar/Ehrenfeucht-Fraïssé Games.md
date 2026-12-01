EF game is a two player game which is played on two structures with same vocabulary, usually they are different. The two players are Spoiler and Duplicator. Both the players play the moves in turn one after the other where the Spoiler moves first. The aim of Spoiler is to pick elements from any of the structures such that later in the game, in any subsequent moves, Spoiler is able to spot the difference between two structures and expose that the two structures differ if at all they were actually different, whereas the aim of Duplicator is choose some element corresponding to Spoiler’s move from the other structure which Spoiler has chosen from such that it preserves all the relations, functions and constants between the elements in the domain of those two structures in every round of the game (partial isomorphism). Basically Spoiler’s moves are trying to identify if the two structures differ, but Duplicator’s moves are trying show that both structures are similar. Now, the game is played only up to $k$ rounds and the goal of Spoiler is to expose the difference between two structures in those $k$ rounds, whereas Duplicator needs to survive for those $k$ rounds.

EF theorem states that if Duplicator is able to survive for $k$ rounds EF game on two structure $A$ and $B$, then it means, both the structures are $k$-equivalent ($A\equiv_kB$), meaning, there exists no FO sentence, $\phi$ with quantifier rank at most $k$ which can differentiate $A$ and $B$. The moves played by Spoiler and Duplicator replicates the choices of the values for the FO quantified variables for the $k$ quantifiers. If Spoiler wins the $k$-round game, that means, there exists an FO sentence $\phi$ of quantifier rank at most $k$ having different truth values on both $A$ and $B$ ($A\models\phi\land B\not\models\phi$ or vice versa). If Duplicator wins the $k$-round game, that means, every FO sentence $\phi$ of quantifier rank at most $k$ has the same truth value on both $A$ and $B$ ($A\models\phi\iff B\models\phi$).

Example of expressibility:  
Let $A=\mathbb{N}$ and $B=\mathbb{Z}$ be two $\mathcal{V}$-structures, where $\mathcal{V}=\{<,\mathrm{Succ}\}$ and $\mathrm{Succ}$ relation can be defined as:  
$\mathrm{Succ}(x,y)\equiv(x<y)\land\lnot\exists z(x<z\land z<y)$.  
Clearly, both $A$ and $B$ are different structurally different as $A$ has one endpoint $0$, whereas $B$ doesn’t have any endpoint. Now, let $\phi\equiv\forall x\exists y\ \mathrm{Succ}(y,x)$ doesn’t hold on $A$ but holds on $B$, because for $x=0$ in $A$, there doesn’t exists any $y$ with $\mathrm{Succ}(y,x)$, whereas for every $x$ in $B$, there always exist such a $y$ (namely $x-1$). So here, quantifier rank of $\phi$ is $2$ (counting $\mathrm{Succ}$ as a primitive symbol) and hence, Spoiler is able to win a $2$-round EF game, exposing that both $A$ and $B$ are structurally different.  
Simulation of the game:  
Round 1:

- Spoiler chooses element $0$ in $A$.
- Duplicator chooses some element $b$ in $B$. Let $b=-100$.  
    Round 2:
- Spoiler chooses element $-101$ in $B$.
- Duplicator has to choose an element in $A$ which is to the left of $0$ in linear ordering relation. Impossible.  
    Spoiler wins. Structural difference exposed in $2$ rounds.

Example of inexpressibility:  
Let $A=\mathbb{N}$ and $B=\mathbb{N}+\mathbb{Z}$ be two $\mathcal{V}$-structures, where $\mathcal{V}=\{\mathrm{<,Succ}\}$ and $\mathrm{Succ}$ relation is defined as:  
$\mathrm{Succ}(x,y)\equiv(x<y)\land\lnot\exists z(x<z\land z<y)$.  
Since $\mathrm{Succ}$ is definable from $<$, it is only an abbreviation, so every sentence over $\mathcal{V}$ is equivalent to a sentence over $\{<\}$. It is therefore enough to play the game on $\{<\}$, where a partial isomorphism only needs to preserve $=$ and $<$.  
$B$ consists of an initial copy of $\mathbb{N}$, followed by a copy of $\mathbb{Z}$.

**Representation:**  
$A$: $\underbrace{0,1,2,3 \ldots}_{\mathbb{N}}$  
$B$: $\underbrace{0,1,2,3 \ldots}_{\mathbb{N}}\ |\ \underbrace{\ldots -2',-1',0',1',2' \ldots}_{\mathbb{Z}}$

**Notion of Distance:** For any elements $x,y$ in the same structure, we define a family of FO formulas $S^n(x,y)$, for each natural number $n$, meaning “$y$ is reached from $x$ in exactly $n$ successor steps”:

- $S^0(x,y)\coloneqq(x=y)$
- $S^1(x, y)\coloneqq\mathrm{Succ}(x,y)$
- $S^n(x,y)\coloneqq\exists z_1\ldots\exists z_{n-1}(\mathrm{Succ}(x,z_1)\land\mathrm{Succ}(z_1,z_2)\land\cdots\land\mathrm{Succ}(z_{n-1},y))$

Each $S^n$ is a single FO formula of quantifier rank $n-1$ (for $n\ge1$). Distance is then:  
$d(x,y)=n$ if $\mathcal{V}\models S^n(x,y)$ or $\mathcal{V}\models S^n(y,x)$ and $d(x,y)=\infty$ if no such $n$ exists.  
Example, $d(9,17)=8$.

**Claim:** $\forall$ finite $k$, $A\sim_kB$ $\iff$ $\exists$ no FO sentence $\phi$ of quantifier rank at most $k$ such that ($A\models\phi$ and $B\not\models\phi$ or vice versa).  
Since this holds for every $k$, $A$ and $B$ satisfy exactly the same FO sentences.  
Here $A\sim_kB$ means Duplicator wins the $k$-round EF game on the structures $A$ and $B$.

We first fix $k$ and then prove by induction on $i$, where $i$ is the number of rounds already played and $r=k-i$ be the rounds that are remaining, that the Duplicator can maintain the following invariant in each round of the game. We treat the least elements as already chosen, i.e. $a_0=0\in A$ and $b_0=0\in B$ (the least element is definable from $<$, so it must be matched). The invariant is:  
For all chosen $i,j$ in any of the structures (including $a_0,b_0$):  
$a_i<a_j\iff b_i<b_j,\qquad\text{and}\qquad d(a_i,a_j)=d(b_i,b_j)\ \text{ or both }\ d(a_i,a_j),d(b_i,b_j)\ge2^r.$

**Base Case:** For $i=0$, no moves have been made except the matched pair $0\mapsto0$, so the invariant holds trivially.

**Inductive Hypothesis:** Assume $i$ rounds have already been played, with moves $\bar a=(a_1,\ldots,a_i)$ and $\bar b=(b_1,\ldots,b_i)$ where $a_j\in A$ and $b_j\in B$. Assume that the invariant holds with $r=k-i\ge1$ rounds remaining.

We now prove that Duplicator can respond to one additional move by Spoiler and preserve the invariant with $r-1$ rounds remaining.

**Induction on $i+1$:** In round $i+1$, Spoiler chooses an element in one of the two structures. Call that structure $X$ and the other one $Y$ (so $X=A,Y=B$ or $X=B,Y=A$); Duplicator replies in $Y$. The argument is symmetric in $A$ and $B$, and it does not matter whether the element lies in the $\mathbb{N}$ part or the $\mathbb{Z}$ part of $B$, since the invariant only talks about order and distances. Spoiler’s chosen element lies in a gap between two neighbouring already chosen elements, or to the right of all of them (there is no gap to the left of $0$, since $0$ counts as chosen). We call the ends of that gap $x'$ and $x''$ in $X$, and the ends of the matching gap in $Y$ are $y'$ and $y''$. A gap to the right of all chosen elements has infinite size in both structures. By the invariant, the two matching gaps are either of exactly the same finite size, or both of size $\ge2^r$ (possibly infinite). Now, there are these two possible cases:

- **Case 1:** The matching gaps have exactly the same finite size.  
    Duplicator simply copies the position of the chosen element exactly, so its ordering, equality and distances with all the previously chosen elements are the same in both structures. Hence the invariant is preserved: $\bar aa\mapsto\bar bb$.
- **Case 2:** Both matching gaps have size $\ge2^r$.  
    The important point is that if Spoiler’s element $x$ is far from the previously chosen points, then Duplicator’s element $y$ must also be chosen sufficiently far from the previously chosen points in $Y$. This keeps the ordering relations with the previously selected elements preserved for the remaining $r-1$ rounds. If instead $x$ is close to a previously chosen point, $y$ must copy that exact distance.  
    Here, “far” means at least $2^{r-1}$ from the previously selected elements, and “close” means less than $2^{r-1}$. Because the matching gap in $Y$ is $\ge2^r$ by the invariant, such an element can be chosen.  
    The distance needs to be at least $2^r$ with $r$ rounds remaining because Spoiler can use each remaining round to cut a gap roughly in half. This is the fastest way to shrink a gap of $2^r$ down to $1$ in $r$ rounds, i.e. in $\log_2 d$ steps, where $d=2^r$ is the distance.  
    In one round, Spoiler can split a gap $x'\ldots x''$ of size $\ge2^r$ in only these three possible ways:
    - (i) $\underbrace{x'\ldots}_{\ge2^{r-1}}x\underbrace{\ldots x''}_{\ge2^{r-1}}$: the new element $x$ is at distance at least $2^{r-1}$ from both previously chosen elements $x'$ and $x''$.
    - (ii) $\underbrace{x'\ldots}_{<2^{r-1}}x\underbrace{\ldots x''}_{\ge2^{r-1}}$: the distance between $x'$ and $x$ is $<2^{r-1}$, whereas the distance between $x''$ and $x$ is $\ge2^{r-1}$.
    - (iii) $\underbrace{x'\ldots}_{\ge2^{r-1}}x\underbrace{\ldots x''}_{<2^{r-1}}$: the distance between $x'$ and $x$ is $\ge2^{r-1}$, whereas the distance between $x''$ and $x$ is $<2^{r-1}$. This is identical to (ii) with $x'$ and $x''$ flipped.  
        For (i), Duplicator chooses $y$ in the matching gap $y'\ldots y''$ at distance exactly $2^{r-1}$ from $y'$. Then both resulting gaps are $\ge2^{r-1}$ in both structures, since the matching gap has size $\ge2^r$. This creates the same scenario as (i) in the other structure.  
        For (ii) (same for the symmetric (iii) with $x'$ and $x''$ flipped), Duplicator copies the exact distance on the shorter side (let that be $x'$), so, $d(y',y)=d(x',x)$. The longer side then remains $\ge2^r-2^{r-1}=2^{r-1}$ in both structures.  
        In all the cases, such an element can be chosen, since the matching gap is large enough (the gap is allowed to be infinite, which is what happens for the rightmost gap). So Duplicator can continue with $r-1$ rounds left.  
        Thus the distance threshold shrinks as:  
        $2^k \to 2^{k-1}\to 2^{k-2}\to\cdots\to 2^0=1$.  
        So a distance of $2^k$ gives Duplicator enough space to survive all the $k$ rounds, and after each of Spoiler’s moves the invariant is preserved: $\bar aa\mapsto\bar bb$.

By induction, for $i=k$ the invariant gives that the chosen elements form a partial isomorphism for $\{<\}$ (order and equality are preserved), and because $k$ was arbitrarily chosen,  
$\forall\ k,\quad A\sim_k B$

and by the soundness of EF theorem,  
$\forall\ k,\quad A\equiv_k B$

Hence, $A$ and $B$ satisfy exactly the same FO sentences and are therefore indistinguishable by any FO formula $\phi$.