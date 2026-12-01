## My Understanding

This paper is about building a single language for explaining the predictions made by ML models. The authors treat the abstract model (a boolean function as in the paper) as database and each kind of explanation as query on that database. They start with FOIL (existing language). Explain its two problems, it can't express some important explanations and also the queries it can express are far too slow to compute. To fix this, the paper introduces ExplAIner. It adds one new operator to FOIL logic. It makes use of SAT solvers to run queries. It can at best check if something is a valid expression but not actually find one from scratch. So, paper adds another language OPT-FOIL which can efficiently compute the explanations too.

## Types of Explanability Queries

1. Weak Abductive Explanations (wAXp) consist of a subset of defined features where the model output remains constant regardless of how undefined features are filled.
2. Abductive Explanations (AXp) ensure no further features can be marked undefined without changing the prediction.
3. Minimum Abductive Explanations (mAXp) further minimize the number of defined features.
4. Weak Contrastive Explanations (wCXp) identify defined features where at least one configuration of undefined features flips the model output.
5. Contrastive Explanations (CXp) maximize the number of undefined features.
6. Maximum Contrastive Explanations (mCXp) yield the largest possible set of undefined features.
7. Minimum Change Required (MCR) is a fully defined instance that flips the model output with the absolute fewest feature changes possible from the original instance.
8. Maximum Change Allowed (MCA) is a fully defined instance that keeps the model output the same despite having the absolute most feature changes possible from the original instance.
9. Necessary Feature (NF) is a single, specific defined feature that must be included in every single valid weak abductive explanation.
10. Relevant Feature (RF) is a single, specific defined feature that is part of at least one minimal abductive explanation (AXp).

## First Order Interpretability Logic (FOIL)

Vocabulary consists of $\mathrm{Pos}$ and $\subseteq$.
- $\mathrm{Pos}$ means a partial instance without any undefined features and $\mathcal{M}(e)=1$.
  Example: $(1,0,1,0)$.
- $e_1\subseteq e_2$ means $e_1$ is subsumed by $e_2$.
  Example: $(1,0,1,0)\subseteq(1,\bot,1,0)$.

### Queries Expressible using FOIL

$$\mathrm{Full}(x)\coloneq\forall y(x\subseteq y\implies y\subseteq x)$$
$$\mathrm{AllPos}(x)\coloneq\forall y((x\subseteq y\land\mathrm{Full}(y))\implies\mathrm{Pos}(y))$$
$$\mathrm{AllNeg}(x)\coloneq\forall y((x\subseteq y\land\mathrm{Full}(y))\implies\lnot\mathrm{Pos}(y))$$
$$\mathrm{wAXp}(x,y)\coloneq\mathrm{Full}(x)\land y\subseteq x\land(\mathrm{Pos}(x)\implies\mathrm{AllPos}(y))\land(\lnot\mathrm{Pos}(x)\implies\mathrm{AllNeg}(y))$$
$$\mathrm{AXp}(x,y)\coloneq\mathrm{wAXp}(x,y)\land\forall z(z\subset y\implies\lnot\mathrm{wAXp}(x,z))$$

## Differences

| Logic                | What it is                                                                       | Eval complexity                                                        | Can express                                            | Can't express                                                    |
| -------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------- |
| FOIL                 | FO over $\{\subseteq,\text{Pos}\}$; model-agnostic                               | $\sum_k^p$-hard for every k (worse than any number of NP-oracle calls) | SR, MINIMALSR, DFS, MINIMALDFS                         | MINIMUMSR (no way to compare cardinalities)                      |
| FOIL + $\{\preceq\}$ | adds cardinality comparison to FOIL                                              | still terrible ($\sum_k^p$-hard)                                       | + MINIMUMSR                                            | -                                                                |
| DT-FOIL              | FO over $\{\subseteq,\preceq\}$; quantifiers guarded by NODE/POSLEAF             | P                                                                      | SR, DFS, ALLPOS, ALLNEG, POS                           | anything needing unbounded quantification (MINIMUMSR, MINIMALSR) |
| Q-DT-FOIL            | DT-FOIL + one unalternated block of unbounded quantifiers + Boolean combinations | EVAL in $\text{BH}_k$; constant # SAT calls                            | MINIMALSR, MINIMUMSR, MINIMALDFS, MINIMUMCR, MAXIMUMCA | - (COMP not in FP^NP unless PH collapses)                        |
| OPT-DT-FOIL          | DT-FOIL + a `min[.,.]` operator                                                  | COMP in FP^NP                                                          | all the queries                                        | strictly weaker than Q-DT-FOIL                                   |

## NP vs co-NP

- NP problems have short, fast-to-check proofs for YES answers. NP verifies YES.
- co-NP problems have short, fast-to-check proofs for NO answers. co-NP verifies NO.
- NP example: SAT, if it is satisfiable, show ∃ YES proof.
- co-NP example: UNSAT, if it is unsatisfiable, show ∀ NO proof.

## Theorem 3.1

FOIL can't express minimum abductive explanation, $\mathrm{mAXp}(x,y)$ queries. In the proof, instead of hunting through formulas, they build two models that are impossible to tell apart, but where the true answer differs. This means, any formula claiming to be correct would then gave to give two different answers to the same question which is impossible.

The trick of the proof: Every FOIL formula has a fixed depth $k$ (how many nested $\exists$ or $\forall$ it uses). There's a classic result: if a duplicator can win a $k$-round matching game on two structures, then no depth-$k$ formula can distinguish them. So the proof reduces to: build two models where the duplicator wins.

The setup: build $M_1$ and $M_2$ out of two big blocks each. $M_1$ has blocks of size $2^k$ and $2^k$; $M_2$ has blocks of size $2^k$ and $2^k+1$. In $M_1$, the two explanations are of the same size, so the one we're testing is minimum. In $M_2$, one explanation is one feature smaller, so the matching one is non minimum. The truth genuinely differs.

The kill: the blocks are exponentially bigger than $k$, so a depth-$k$ formula can't count them and can't spot the single extra feature. Lemmas 3.2 and 3.3 prove that the duplicator wins. Any candidate formula $\mathrm{mAXp}$ must answer the same on both but correctness demands different answers. Contradiction. No such formula exists.

## Ehrenfeucht-Fraïssé (EF) Game

This is a two-player, $n$-round mathematical game used in model theory and finite model theory to determine if two relational structures are indistinguishable by first-order logic sentences up to a specific quantifier rank.
The game is played between Spoiler, who tries to show the structures are different, and Duplicator, who tries to show they are the same.

Working of the game:
- **Structures:** Two structures, $\mathcal{A}$ and $\mathcal{B}$ with same vocabulary (relations, constants, functions).
- **Rounds:** Played in $n$ sequential rounds.
- **Spoiler's Turn:** Chooses an element $a_i\in\mathcal{A}$ or $b_i\in\mathcal{B}$ from one of the structures.
- **Duplicator's Turn:** Responds by choosing a matching element $b_i\in\mathcal{B}$ or $a\in\mathcal{A}$ in the opposite structure.
- **Winning Condition:** Duplicator wins if the mapping $a_i\mapsto b_i$ forms a partial isomorphism after $n$ rounds (preserving all atomic relations and constants). Spoiler wins if a chosen tuple violates basic structural similarity.

Quantifier Rank Equivalence: Duplicator has a winning strategy in the $n$-round EF game on $\mathcal{A}$ and $\mathcal{B}$ if and only if $\mathcal{A}$ and $\mathcal{B}$ satisfy the exact same first-order sentences of quantifier rank $\le n$.

## Lemmas 3.2 and 3.3

Lemma 3.2 says that big piles look alike. It says that if two collections of partial instances are both big enough (size $\ge3^k$), the duplicator wins the $k$-round game on them.

Simple analogy: You can't tell $1000$ marbles from $1001$ marbles with just $2$ peeks. When the pile vastly exceeds the number of rounds, the spoiler runs out of moves before he can count.

The proof: Each feature is one of three kinds - set to $1$, set to $0$ or undefined. The proof only tracks how many of each kind and only up to a ceiling. Each round the spoiler splits a pile; the duplicator mirrors the split, matching each kind's count exactly, or just saying 'many' when it's above the ceiling. Since three kinds must each survive repeated splitting, you need a factor of $3$ per round, hence $3^k$. As long as you start that big, the duplicator never runs out of room.

Lemma 3.3 says that gluing keeps the disguise. It says that if the duplicator already wins on two pieces $M_1$ and $M_2$, then she still wins after you glue the same extra model $M$ onto both.

Why: two identical twins fool you. Put the same hat on both - still fooled. Adding identical things to both sides can't create a difference.

The proof: Every element in the glued structure has two halves - an $M$-half and an $M_1$-half. When the spoiler picks something, the duplicator: (1) copies the $M$-half exactly, (2) uses her already-known winning strategy on the $M_1$-half to find the match in $M_2$ and (3) glues the two answers together. Then you check the relations survive: 'fits inside' lines up because each half lines up and 'is positive' lines up because the glued model is positive when either half is, and both halves were matched. So she wins the glued game too.

## Theorem 3.4

This theorem is about how slow FOIL is. It gives an upper bound and a lower bound, and together they say 'FOIL is exactly as bad as the whole polynomial hierarchy'.

Polynomial Hierarchy (PH): think of it as a ladder of difficulty. Rung $1$ is NP (what a SAT solver does). Each rung adds up another $\exists$/$\forall$ alternation and gets genuinely harder.

Part (1) - the ceiling: every FOIL formula sits on some rung of the ladder. It never escapes PH entirely.

Part (2) - the bad news: For every rung $k$, there's a FOIL formula that is hard for that rung, even on simple decision trees. So FOIL queries climb arbitrarily high up the ladder.

Why this kills FOIL: SAT solvers only give you power near the bottom of the ladder. If FOIL queries reach every rung, no fixed number of SAT calls can answer them all. FOIL is not SAT-friendly - which is exactly the motivation for building ExplAIner.

## Lemma 3.5

The problem, 'does this QBF hold when the underlying formula is given as a decision tree?' is $\Sigma_k^p$-complete, i.e. exactly as hard as rung $k$ of the ladder.

This lemma is the engine for theorem 3.4's part (2). To show FOIL queries are hard, you reduce from a problem known to be hard. This lemma supplies that known-hard problem and it's interesting on its own because nobody had studied QBF over decision trees before.

The proof:
- Easy direction (it's not harder than rung $k$): given a decision tree, you can check in polynomial time whether it's always true. So, a machine guesses values for the first $k$ quantifier blocks, prunes the tree according to those guesses, and then handles the last remaining quantifier directly. That fits rung $k$.
- Hard direction (it's at least as hard as rung $k$): Start from a known hard problem - quantified $3$-CNF formula. Convert the CNF into a decision tree. For each clause, build a tiny tree (at most $8$ paths) that outputs true exactly when that clause is satisfied. Then chain all the clause-trees together into one big tree that outputs true only when every clause is satisfied. Now asking the QBF question about this tree is the same as asking it about the original formula. Since the original was hard, so is the tree version.
The essence: decision trees can encode CNF formula, so all the hardness of quantified CNF carries straight over to trees.

## The atomic layer and Propositions 4.1 and 4.2

The atomic layer is the foundation: it adds one new operator and deliberately looks only at the shape of partial instances, never at the model.

The new operator is $\preceq$: $e$ has at least as many undefined features as $e'$. In other words, a way to compare by size/count. FOIL only had $\sqsubseteq$ ('fits inside'), which can't count.

Before using both operators, the authors must justify that both are genuinely needed, maybe one could define the other? Propositions 4.1 and 4.2 close that door in both the directions.

Proposition 4.1: $\preceq$ can't be built from $\sqsubseteq$. In other words, we cannot define the counting operator using only subsumption.
The proof: Suppose we could. Then we could write $\mathrm{mAXp}$ in FOIL, since $\mathrm{mAXp}$ is easy once we have counting. But theorem 3.1 already proved $\mathrm{mAXp}$ is impossible in FOIL. Contradiction. So, $\preceq$ is not definable from $\sqsubseteq$.

Proposition 4.2: $\sqsubseteq$ can't be built from $\preceq$. In other words, we cannot define the subsumption using only counting operator.
The proof: If a language only knows how to count, it's blind to which positions the features sit in. The authors build a shuffle (a bijection) that rearranges instances within each size-level, keeping all counts identical. Since counting can't see the shuffle, $\preceq$ is unchanged by it, the shuffle is an automorphism. So any formula written using only $\preceq$ must give the same answer before and after shuffling.
But now, if we pick two instances where subsumption does change under the shuffle: before shuffling, one fits inside the other; after shuffling, it doesn't. The formula is forced to say the same while the truth says different. Contradiction. So, $\sqsubseteq$ isn't definable from $\preceq$.

So, from both the propositions, the two operators are independent and we need both.

## Theorem 4.3

Adding a new operator risks making things slower. This theorem proves the atomic layer is actually fast, so the foundation is safe.

Two parts to theorem:
1. Evaluating any atomic layer formula takes polynomial time.
2. Checking whether such a formula is always true is decidable.

The proof: The atomic layer only cares about $\sqsubseteq$ and $\preceq$, both of which are really about counting patterns, not about which specific feature is where. So instead of tracking every individual feature, we only track how many positions look a certain way.

For example, with two instances, each position shows a pattern like $(1,1)$, $(\bot,1)$, $(0,\bot)$, etc. There are only finitely many such patterns. Count how many positions fall in each bucket and that's all the information a formula in this layer can use.

Once we've done that, the whole formula becomes a statement about adding and comparing numbers, which is exactly Presburger arithmetic (arithmetic with $+$ and $<$). Presburger arithmetic has two famous properties they exploit: we can eliminate its quantifiers (turning the formula into a simple quantifier-free arithmetic check), and its truth is decidable.

For part (1), eliminate quantifiers once, then just plug in the counts and evaluate arithmetic - polynomial time.
For part (2), translate to a Presburger sentence and use the known decision procedure - decidable.
The essence: this layer only counts, and counting is arithmetic and arithmetic is easy.

## The quantified layer

The atomic layer never looks at the model, so it can't express real explanations. The quantified layer brings the model in but very carefully, so complexity doesn't explode.

What's added: $\mathrm{AllPos}(x)$ and $\mathrm{AllNeg}(x)$ - every way of filling in $x$'s blanks comes out positive/negative. These are the predicates that actually consult the model, and they're exactly what makes an explanation an explanation.

The three building rules:
1. We may take Boolean combinations of atomic-layer formulas together with $\mathrm{AllPos}$ and $\mathrm{AllNeg}$.
2. We may add existential quantifiers $\exists x$ freely.
3. We may add universal quantifiers only in guarded form: $\forall x(\mathrm{Single}(x)\to\ldots)$, meaning we can only loop over partial instances with exactly one defined feature.

Why the guarding matter: its the key design choice. An unguarded $\forall$ would range over exponentially many partial instance ($3^n$ of them), which is hopeless. But a guarded $\forall$ ranges only over single-feature instances, and there are only about $2n$ of those - a tiny linear-sized set. So a 'for all features' loop is cheap.

Note that rule 1 only allows Boolean combinations of unquantified pieces, so we cannot negate a quantified formula here. That's deliberate: negating a guarded $\forall$ would sneak in an unguarded one.

The payoff: Evaluating any quantified-layer formula is in NP. Why: each $\exists$ is a 'guess a witness' step (that's NP), and each guarded $\forall$ only unfolds into polynomially many cases. What remains is atomic-layer stuff plus $\mathrm{AllPos}$/$\mathrm{AllNeg}$, all polynomial-time. So the whole thing is one round of SAT solving and they show this is tight, i.e. some query in this layer is NP-complete.

What we can already express: weak abductive explanations:
$$\mathrm{wAXp}(x,y)=\mathrm{Full}(x)\land y\subseteq x\land(\mathrm{AllPos}(x)\implies\mathrm{AllPos}(y))\land(\mathrm{AllNeg}(x)\implies\mathrm{AllNeg}(y))$$
, no quantifiers needed.
The essence: let in the model and free guessing, but keep 'for all' on a short leash that's what buys you NP instead of the whole hierarchy.

## Theorem 4.5

Theorem 4.5 states that the quantified layer is exactly NP. The upper bound (it's in NP) and the lower bound (it's at least NP), so NP is exactly right.

Part (1) - the upper bound: for any class of models where $\mathrm{AllPos}$ and $\mathrm{AllNeg}$ run in polynomial time, every quantified-layer query is in NP.

The proof as an algorithm:
- Every $\exists$ quantifier guesses a partial instance as a witness. Witnesses are small (polynomial size), and guessing is exactly what NP does.
- Every guarded $\forall$ only ranges over single-feature instances of which there are about $2n$. Since the formula is fixed, unfolding all of them yields only polynomially many cases (at most $n^c$ where $c$ is the quantifier rank).
- After all guessing and unfolding what's left on each path is a Boolean combination of atomic-layer formulas plus $\mathrm{AllPos}$/$\mathrm{AllNeg}$ - all polynomial time by theorem 4.3.

Guess + polynomially many cases + polynomial check = NP. This is the payoff of the guarding design.

Part (2) - the lower bound: some quantified-layer query is NP-hard over decision trees. So we can't do better than NP.

The witness formula,
$$\mathrm{nmAXp}(x,y)\coloneq\exists z(\lnot\mathrm{wAXp}(x,y)\lor[z\prec y\land\mathrm{wAXp}(x,z)])$$
This says that $y$ is not a minimum abductive explanation, either $y$ isn't a valid explanation at all or there's a strictly smaller one $z$. Note it's written in the negative which is exactly what lets it use only $\exists$ (allowed here) instead of an unguarded $\forall$ (forbidden here). Lemma 4.6 then supplies the hardness.

## Lemma 4.6

Lemma 4.6 states that $\mathrm{mAXp}$ is coNP-hard. In other words, deciding whether an explanation is a minimum abductive explanation over decision trees is coNP-hard.

They reduce from a problem already known to be hard: 'given a model, an instance and a number $k$, is there a weak abductive explanation using at most $k$ features?' - shown NP-hard in earlier work.

The construction is a clever padding trick: Given, $(M',e',k)$, build a new decision tree $M$ by adding $k+1$ fresh variables, $X_0,\ldots,X_k$ on top:
- Chain them: $X_0\to(1)\ X_1\to(1)\ X_2\to\ldots\to(1)\ X_k\to(1)$ true leaf.
- Every $0$-edge from any $X_i$ drops into a copy of the original tree $M'$.

Then set $e_2=\{1\}^{k+1}\cdot\{\bot\}^{\dim(M')}$- all the new variables set to $1$, everything old undefined. This $e_2$ is a weak abductive explanation with exactly $k+1$ defined features (setting all new vars to $1$ walks straight to the true leaf).

The equivalence:
- If the original answer is Yes (a small explanation with $\le k$ features exists), then that small explanation, padded with $\bot$s, is a weak abductive explanation for the new tree with only $k$ features, smaller than $e_2$'s $k+1$. So, $e_2$ is not minimum.
- If the original answer is No, then no explanation with $\le k$ features exists. Any candidate with $\le k$ features must leave some new variable undefined, so some completion falls into a copy of $M'$ and its restriction would give a small explanation there, a contradiction. So nothing beats $e_2$, and $e_2$ is minimum.

So, original says Yes $\iff$ $e_2$ is not minimum. That's the reduction, flipping a hard NP question into $\mathrm{mAXp}$. $\mathrm{mAXp}$ is coNP-hard.

## The ExplAIner logic and Theorem 4.7

In the top layer of ExplAIner, we take Boolean combinations of quantified-layer formulas. The crucial new power: you can now negate. Negating a guarded $\forall$ effectively gives us an unguarded one, restoring full expressiveness. The one syntactic rule: we can't alternate unguarded quantifiers.

Theorem 4.7:
- Part (1) - upper bound: every ExplAIner query lands in the Boolean Hierarchy ($\mathrm{BH}_k$ for some $k$). The Boolean Hierarchy is just Boolean combinations of NP problems, e.g. $\mathrm{BH}_1=\mathrm{NP}$, $\mathrm{BH}_2=\mathrm{BH}_1\land\mathrm{coNP}$, $\mathrm{BH}_3=\mathrm{BH}_2\lor\mathrm{NP}$, etc.
  Proof: an ExplAIner formula is a fixed Boolean combination of quantified-layer formulas. By theorem 4.5, each of those is in NP. A fixed Boolean combination of NP languages is by definition in $\mathrm{BH}_k$ for some $k$. Note that $k$ depends on the formula and not on the model class.
- Part (2) - lower bound: for every level $k$, there's an ExplAIner query that's $\mathrm{BH}_k$-hard over decision trees. So ExplAIner captures the whole Boolean Hierarchy and the bound is tight.
  Proof: they use $\mathrm{SAT}(k)$, a known $\mathrm{BH}_k$-complete problem that chains $k$ formulas with alternating 'satisfiable/unsatisfiable' demands. Given $k$ propositional formulas $\psi_1,\ldots,\psi_k$:
	- From Lemma 4.6, each $\psi_i$ converts into a decision tree $T_{\psi_i}$ plus instances, such that $\psi_i\in\mathrm{SAT}\iff T_{\psi_i}\models\lnot\mathrm{mAXp}(\ldots)$.
	- Glue all $k$ trees into one big tree $T$ using $k$ selector features at the top so each branch leads to one $T_{\psi_i}$. The sub-trees use disjoint feature blocks, so they don't interfere.
	- Define relativized predicates $\mathrm{rwAXp}$, $\mathrm{rmAXp}$ that take an extra argument $w$ to select which branch we're looking at.
	- Build the formula $\alpha_1,\alpha_2,\ldots$ by chaining exactly as $\mathrm{SAT}(k)$ chains: $\alpha_1=\lnot\mathrm{rmAXp}(\ldots)$, $\alpha_{2l}=\alpha_{2l-1}\land\mathrm{rmAXp}(\ldots)$, $\alpha_{2l+1}=\alpha_{2l}\lor\lnot\mathrm{rmAXp}(\ldots)$.
  The chain of $\land$/$\lor$ mirrors $\mathrm{SAT}(k)$'s structure exactly, so the query is $\mathrm{BH}_k$-hard. Everything is built in polynomial time.

Why this matters: Boolean Hierarchy membership means a fixed ExplAIner query needs only a constant number of SAT calls. That's the practical goal achieved.

## Expressiveness of ExplAIner

Figure 3 lists every query from section 2.2 written in ExplAIner. All of them fit.

The formulas follow a clean pattern:
- $\mathrm{wAXp}$: base sufficiency check.
- $\mathrm{AXp}=\mathrm{wAXp}+\forall z(z\subset y\implies\lnot\mathrm{wAXp})$: minimal via $\subset$.
- $\mathrm{mAXp}=\mathrm{wAXp}+\forall z(z\prec y\implies\lnot\mathrm{wAXp})$: minimum via $\prec$.
- Contrastive family: same shape with $\lnot\mathrm{AllPos}$/$\lnot\mathrm{AllNeg}$ and the ordering flipped.
- MCR/MCA: use a helper $\mathrm{LEH}(x,y,z)$ ($y$ is at least as close to $x$ as $z$ is, in Hamming distance).
- NF/RF: feature necessity and relevance.

The hardest one is the Relevant Feature (RF). The trick is to guess a weak abductive explanation $w$ that contains the feature $y$, then verify that undefining $y$ breaks it.
Why this works: if $y$ really is relevant, some minimal explanation contains it, and because that explanation is minimal, removing $y$ must destroy sufficiency, so the witness pair exists. Conversely, if $y$ is not relevant, suppose such a witness existed. Take any abductive explanation $u$ inside $w$. Since $y$ isn't relevant, $u$ can't contain $y$, so $u$ sits inside $z$ (the version with $y$ removed). But then every completion of $z$ is a completion of $u$, making $z$ a valid explanation, contradicting the witness. So, no witness can exist.

The catch is flagged at the end: ExplAIner is great at checking a given explanation, but being able to check cheaply does not mean we can construct one cheaply. That gap motivates OPT-FOIL.

## Model Counting Algorithm for d-DNNF Circuit

```
mc(g):
    if g is a constant gate:
        return 1 if labeled 1 else 0

    if g is a variable gate:
	    return 1

    if g is a negation gate:
	    return 1

    if g is a decomposable AND with inputs g1, ..., gm:
        product = 1

        for each input gi:
            product = product * mc(gi)

        return product

    if g is a deterministic OR with inputs g1, ..., gm:
        total = 0

        for each input gi:
            free = |var(g)| - |var(gi)|
            total = total + mc(gi) * pow(2, free)

        return total
```


## Proof by Induction

### Setup
$C$: circuit, $g$: gate, $\mathrm{sat}(g)=\{\alpha:\mathrm{var}(g)\to\{0,1\}\mid g(\alpha)=1\}$.

### Claim
$\mathrm{mc}(g)=\vert\mathrm{sat}(g)\vert$, by structural induction on $g$.

### Inductive Hypothesis
$\forall g_i\in g$, $\mathrm{mc}(g_i)=\vert\mathrm{sat}(g_i)\vert$.

### Base Case
1. Constant Gate ($g$):
	1. If $g=0$, then $\mathrm{sat}(g)=\emptyset$, $\mathrm{mc}(g)=0$.
	2. If $g=1$, then $\mathrm{var}(g)=\emptyset$, $\mathrm{sat}(g)=\{[\,]\}$, $\mathrm{mc}(g)=1$.
2. Variable Gate ($g$):
	If $g=x$, $\mathrm{var}(g)=\{x\}$, $\mathrm{sat}(g)=\{[x\mapsto1]\}$, $\mathrm{mc}(g)=1$.
3. Negation Gate ($g$):
	If $g=\lnot x$, $\mathrm{var}(g)=\{x\}$, $\mathrm{sat}(g)=\{[x\mapsto0]\}$, $\mathrm{mc}(g)=1$.

### Inductive Step

Decomposable-AND:
Suppose, $g=\bigwedge_{i=1}^{m}g_i$.
Since $g$ is decomposable, $\mathrm{var}(g_i)\cap\mathrm{var}(g_j)=\emptyset$, for $i\ne j$.
Hence, $\mathrm{var}(g)=\bigcup_{i}\mathrm{var}(g_i)$ and it is disjoint.

Definition: an assignment $\alpha:\mathrm{var}(g)\to\{0,1\}$ satisfies $g$ iff for every $i$, $\alpha\mid_{\mathrm{var}(g_i)}\in\mathrm{sat}(g_i)$.
Because, the variable sets are pairwise disjoint, $\alpha_i\in\mathrm{sat}(g_i)$.
The map $\alpha\mapsto(\alpha\mid_{\mathrm{var}(g_1)},\ldots,\alpha\mid_{\mathrm{var}(g_m)})$ is a bijection, $\mathrm{sat}(g)\to\prod_i\mathrm{sat}(g_i)$. It is injective because the restrictions determine $\alpha$ on all of $\mathrm{var}(g)$, surjective because any tuple $(\alpha_1,\ldots,\alpha_m)$ corresponds to a unique $\alpha$ satisfying $g$.
Therefore, $\vert\mathrm{sat}(g)\vert=\prod_{i}\vert\mathrm{sat}(g_i)\vert$.
So, by inductive hypothesis, $\mathrm{mc}(g)=\prod_{i}\mathrm{mc}(g_i)=\vert\mathrm{sat}(g)\vert$.

Deterministic-OR:
Suppose, $g=\bigvee_{i=1}^{m}g_i$, and $\mathrm{var}(g)=\bigcup_i\mathrm{var}(g_i)$, so $\mathrm{var}(g_i)\subseteq\mathrm{var}(g)$.
Determinism means: for every $i\ne j$, no $\alpha:\mathrm{var}(g)\to\{0,1\}$ has both $g_i(\alpha\mid_{\mathrm{var}(g_i)})=1$ and $g_j(\alpha\mid_{\mathrm{var}(g_j)})=1$.

Keeping the satisfying assignment to $\mathrm{var}(g_i)$ fixed, we have $\vert\mathrm{var}(g)\vert-\vert\mathrm{var}(g_i)\vert$ free variables because they don't occur in $g_i$.
Total number of possible assignments for these free variables is $2^{\vert\mathrm{var}(g)\vert-\vert\mathrm{var}(g_i)\vert}$.
Total number of satisfying assignments of $g$ contributed by child $g_i$ is $\mathrm{mc}(g_i)\cdot2^{\vert\mathrm{var}(g)\vert-\vert\mathrm{var}(g_i)\vert}$.
Since, deterministic property guarantees disjointness of satisfying assignments, $\vert\mathrm{sat}(g)\vert=\sum_{i}\mathrm{mc}(g_i)\cdot2^{\vert\mathrm{var}(g)\vert-\vert\mathrm{var}(g_i)\vert}$.
So, by inductive hypothesis, $\mathrm{mc}(g)=\sum_{i}\mathrm{mc}(g_i)\cdot2^{\vert\mathrm{var}(g)\vert-\vert\mathrm{var}(g_i)\vert}=\vert\mathrm{sat}(g)\vert$.


## LEAN Proof

```lean
import Mathlib          -- Mathlib = Lean's math library (Finset, cardinality lemmas, ...)

  

open Finset             -- lets us write `univ`, `filter` instead of `Finset.univ`, ...

  

-- V is the set of variables. We require:

--   DecidableEq V : we can test x = y (needed to compute with finite sets)

--   Fintype V     : V is finite, so "all assignments V → Bool" is a finite set

variable {V : Type*} [DecidableEq V] [Fintype V]

  

------------------------------------------------------------------------

-- PART 1: WHAT IS A CIRCUIT?  (your Setup)

------------------------------------------------------------------------

  

-- An inductive type: a circuit is built from exactly these 6 cases.

-- Negation exists ONLY on variables (`neg x`) — that is why ¬ is a

-- BASE CASE in your proof: d-DNNF is in negation normal form.

inductive Circ (V : Type*) where

  | tt                      -- the constant 1

  | ff                      -- the constant 0

  | pos (x : V)             -- the literal  x

  | neg (x : V)             -- the literal ¬x

  | and (g₁ g₂ : Circ V)    -- g₁ ∧ g₂  (binary; m-ary AND = nested binary ANDs)

  | or  (g₁ g₂ : Circ V)    -- g₁ ∨ g₂

namespace Circ

  

-- g(α): evaluate gate g under assignment α. Defined by pattern matching:

-- one equation per constructor.

def eval : Circ V → (V → Bool) → Bool

  | tt, _        => true

  | ff, _        => false

  | pos x, α     => α x                       -- literal x is true iff α(x)=1

  | neg x, α     => !(α x)                    -- ¬x is true iff α(x)=0

  | and g₁ g₂, α => eval g₁ α && eval g₂ α    -- && is Bool "and"

  | or  g₁ g₂, α => eval g₁ α || eval g₂ α

  

-- var(g): the variables appearing in g.  ∅ = empty, {x} = singleton, ∪ = union.

def vars : Circ V → Finset V

  | tt => ∅ | ff => ∅

  | pos x => {x} | neg x => {x}

  | and g₁ g₂ => vars g₁ ∪ vars g₂

  | or  g₁ g₂ => vars g₁ ∪ vars g₂

  

-- The d-DNNF property, exactly as in your proof:

--   every AND is decomposable  (children share no variables)

--   every OR  is deterministic (no assignment satisfies two children)

def Ddnnf : Circ V → Prop

  | and g₁ g₂ => Disjoint (vars g₁) (vars g₂) ∧ Ddnnf g₁ ∧ Ddnnf g₂

  | or  g₁ g₂ => (∀ α, ¬(eval g₁ α = true ∧ eval g₂ α = true)) ∧ Ddnnf g₁ ∧ Ddnnf g₂

  | _ => True                                  -- leaves: no condition

  

-- THE ALGORITHM (mc), copied from your proof:

--   constants/literals: 0 or 1

--   AND: product

--   OR : sum with the gap factor 2^(|var(g)| - |var(gᵢ)|)

def mc : Circ V → ℕ

  | tt => 1 | ff => 0

  | pos _ => 1 | neg _ => 1

  | and g₁ g₂ => mc g₁ * mc g₂

  | or  g₁ g₂ =>

      mc g₁ * 2 ^ ((vars g₁ ∪ vars g₂).card - (vars g₁).card) +

      mc g₂ * 2 ^ ((vars g₁ ∪ vars g₂).card - (vars g₂).card)

  

-- sat(g), but counted over assignments to ALL of V (not just var(g)).

-- This avoids partial functions, which are painful in Lean. The price:

-- our theorem gets a gap factor, and your exact statement mc(g)=|sat(g)|

-- is recovered at the end by taking var(g) = V.

def satT (g : Circ V) : Finset (V → Bool) :=

  univ.filter fun α => eval g α = true    -- {α | g(α) = 1}

  

------------------------------------------------------------------------

-- PART 2: THREE HELPER FACTS your paper proof uses implicitly

------------------------------------------------------------------------

  

-- Fact 1 ("g only reads its own variables"):

-- if α and β agree on var(g), then g(α) = g(β).

-- Your proof uses this every time it writes α|_{var(gᵢ)}.

lemma eval_congr : ∀ (g : Circ V) (α β : V → Bool),

    (∀ x ∈ vars g, α x = β x) → eval g α = eval g β := by

  intro g

  induction g with          -- structural induction; `ih₁ ih₂` = inductive hypotheses

  | tt => intro _ _ _; rfl                     -- rfl: both sides are literally `true`

  | ff => intro _ _ _; rfl

  | pos x => intro α β h; simpa [eval] using h x (by simp [vars])

      -- α x = β x because x ∈ {x} = vars(pos x); simpa = simp then close goal

  | neg x => intro α β h; simp [eval, h x (by simp [vars])]

  | and g₁ g₂ ih₁ ih₂ =>

      intro α β h

      -- agreement on var(g₁)∪var(g₂) gives agreement on each part:

      simp [eval,

        ih₁ α β fun x hx => h x (by simp only [vars]; exact mem_union_left _ hx),

        ih₂ α β fun x hx => h x (by simp only [vars]; exact mem_union_right _ hx)]

  | or g₁ g₂ ih₁ ih₂ =>

      intro α β h

      simp [eval,

        ih₁ α β fun x hx => h x (by simp only [vars]; exact mem_union_left _ hx),

        ih₂ α β fun x hx => h x (by simp only [vars]; exact mem_union_right _ hx)]

  

-- Fact 2 (base-case counting): exactly HALF of all 2^|V| assignments

-- set variable x to a given bit b.  |{α | α(x)=b}| = 2^(|V|-1).

-- Proof idea: flipping the bit at x is a bijection between {α(x)=b}

-- and {α(x)=¬b}; the two halves partition everything.

lemma card_coord (x : V) (b : Bool) :

    (univ.filter fun α : V → Bool => α x = b).card = 2 ^ (Fintype.card V - 1) := by

  -- Step A: the two halves have EQUAL size, via the flip bijection.

  -- `Function.update α x v` = "α, but with value v at x".

  -- `card_bij'` = "give a map, its inverse, and 4 checks ⇒ equal cardinality".

  have hbij : (univ.filter fun α : V → Bool => α x = b).card

      = (univ.filter fun α : V → Bool => α x = !b).card := by

    apply Finset.card_bij' (fun α _ => Function.update α x (!b))   -- the map

                           (fun α _ => Function.update α x b)      -- its inverse

    · intro α hα; simp                        -- check 1: map lands in target set

    · intro α hα; simp                        -- check 2: inverse lands in source

    · intro α hα                              -- check 3: inverse ∘ map = id

      simp only [mem_filter, mem_univ, true_and] at hα   -- hα : α x = b

      funext y                                -- prove functions equal pointwise

      rcases eq_or_ne y x with rfl | hy       -- case split: y = x or y ≠ x

      · simp [Function.update_apply, hα]      -- at x: value restored to b = α x

      · simp [Function.update_apply, hy]      -- elsewhere: update changed nothing

    · intro α hα                              -- check 4: map ∘ inverse = id (same)

      simp only [mem_filter, mem_univ, true_and] at hα

      funext y

      rcases eq_or_ne y x with rfl | hy

      · simp [Function.update_apply, hα]

      · simp [Function.update_apply, hy]

  -- Step B: "α x ≠ b" is the same set as "α x = !b" (booleans have 2 values).

  have hfe : (univ.filter fun α : V → Bool => ¬(α x = b))

      = (univ.filter fun α : V → Bool => α x = !b) := by

    ext α; cases h : α x <;> cases b <;> simp [h]   -- <;> = "on every subgoal"

  -- Step C: the two halves together are ALL 2^|V| assignments.

  have hsplit : (univ.filter fun α : V → Bool => α x = b).card

      + (univ.filter fun α : V → Bool => ¬(α x = b)).card = 2 ^ Fintype.card V := by

    rw [Finset.filter_card_add_filter_neg_card_eq_card,   -- |{p}| + |{¬p}| = |all|

        Finset.card_univ, Fintype.card_fun, Fintype.card_bool]  -- |V→Bool| = 2^|V|

  rw [hfe] at hsplit

  -- Step D: equal halves summing to 2^n ⇒ each is 2^(n-1). `omega` does arithmetic.

  have hn : 1 ≤ Fintype.card V := Fintype.card_pos_iff.mpr ⟨x⟩  -- V nonempty (has x)

  have h2 : 2 ^ Fintype.card V = 2 * 2 ^ (Fintype.card V - 1) := by

    rw [← pow_succ']; congr 1; omega

  omega

  

-- Fact 3 — THE AND-CASE BIJECTION from your proof.

-- If P only reads variables in s, Q only reads t, and s ∩ t = ∅, then

--     |{P ∧ Q}| · 2^|V| = |{P}| · |{Q}|.

-- (This is your sat(g) ≅ sat(g₁) × sat(g₂), stated over total assignments:

--  both sides count pairs, with the free variables absorbing the 2^|V|.)

-- The bijection: (α, β) ↦ (glue α-on-s with β-off-s , glue β-on-s with α-off-s).

-- `s.piecewise α β` = "α on s, β off s" — exactly the gluing in your proof;

-- it needs no conflict check BECAUSE s and t are disjoint (decomposability!).

lemma card_indep {s t : Finset V} (hst : Disjoint s t)

    (P Q : (V → Bool) → Prop) [DecidablePred P] [DecidablePred Q]

    (hP : ∀ α β : V → Bool, (∀ x ∈ s, α x = β x) → (P α ↔ P β))   -- P reads only s

    (hQ : ∀ α β : V → Bool, (∀ x ∈ t, α x = β x) → (Q α ↔ Q β)) : -- Q reads only t

    (univ.filter fun α => P α ∧ Q α).card * 2 ^ Fintype.card V

      = (univ.filter P).card * (univ.filter Q).card := by

  -- Rewrite both sides as cardinalities of PRODUCT sets (s ×ˢ t = pairs):

  --   LHS = |{P∧Q} × all| ,  RHS = |{P} × {Q}|

  rw [show (2:ℕ) ^ Fintype.card V = (univ : Finset (V → Bool)).card by

        rw [Finset.card_univ, Fintype.card_fun, Fintype.card_bool],

      ← Finset.card_product, ← Finset.card_product]

  -- Now one bijection between the two product sets. It is its own inverse.

  apply Finset.card_bij'

    (fun p _ => (s.piecewise p.1 p.2, s.piecewise p.2 p.1))

    (fun p _ => (s.piecewise p.1 p.2, s.piecewise p.2 p.1))

  · rintro ⟨α, β⟩ hp                          -- check 1: lands in {P} × {Q}

    simp only [mem_product, mem_filter, mem_univ, true_and] at hp ⊢

    obtain ⟨hPα, hQα⟩ := hp                   -- destructure: P α and Q α

    -- 1st component agrees with α on s ⇒ P holds (by hP);

    -- 2nd component agrees with α on t (t misses s!) ⇒ Q holds (by hQ).

    exact ⟨(hP _ _ fun x hx => s.piecewise_eq_of_mem _ _ hx).mpr hPα,

           (hQ _ _ fun x hx =>

             s.piecewise_eq_of_not_mem _ _ (Finset.disjoint_right.mp hst hx)).mpr hQα⟩

  · rintro ⟨γ, δ⟩ hp                          -- check 2: inverse lands in {P∧Q} × all

    simp only [mem_product, mem_filter, mem_univ, true_and, and_true] at hp ⊢

    obtain ⟨hPγ, hQδ⟩ := hp

    exact ⟨(hP _ _ fun x hx => s.piecewise_eq_of_mem _ _ hx).mpr hPγ,

           (hQ _ _ fun x hx =>

             s.piecewise_eq_of_not_mem _ _ (Finset.disjoint_right.mp hst hx)).mpr hQδ⟩

  · rintro ⟨α, β⟩ _                           -- check 3: self-inverse (pointwise)

    simp only [Prod.mk.injEq]

    constructor <;> (funext y; by_cases hy : y ∈ s <;> simp [Finset.piecewise, hy])

  · rintro ⟨γ, δ⟩ _                           -- check 4: same computation

    simp only [Prod.mk.injEq]

    constructor <;> (funext y; by_cases hy : y ∈ s <;> simp [Finset.piecewise, hy])

  

------------------------------------------------------------------------

-- PART 3: THE MAIN THEOREM — your proof, case by case

------------------------------------------------------------------------

-- Statement over total assignments: |satT(g)| = mc(g) · 2^(|V| − |var(g)|).

-- (Each of the mc(g) "real" models extends freely on the |V|−|var(g)|

--  unused variables — your own gap-factor argument, applied once at the top.)

theorem mc_correct (g : Circ V) : Ddnnf g →

    (satT g).card = mc g * 2 ^ (Fintype.card V - (vars g).card) := by

  induction g with    -- ONE GOAL PER GATE TYPE = the cases of your paper proof

  ---------------- BASE CASE: constant 1 ----------------

  | tt =>

      intro _

      have h : satT (Circ.tt : Circ V) = univ := by ext α; simp [satT, eval]

      rw [h, Finset.card_univ, Fintype.card_fun, Fintype.card_bool]  -- LHS = 2^|V|

      simp [mc, vars]            -- RHS = 1 · 2^(|V|−0) = 2^|V|  ✓

  ---------------- BASE CASE: constant 0 ----------------

  | ff =>

      intro _

      have h : satT (Circ.ff : Circ V) = ∅ := by ext α; simp [satT, eval]

      simp [h, mc]               -- 0 = 0 · anything  ✓

  ---------------- BASE CASE: literal x ----------------

  | pos x =>

      intro _

      have h : satT (Circ.pos x) = univ.filter fun α : V → Bool => α x = true := by

        ext α; simp [satT, eval]

      rw [h, card_coord]         -- Fact 2: this set has 2^(|V|−1) elements

      simp [mc, vars]            -- RHS = 1 · 2^(|V|−1)  ✓

  ---------------- BASE CASE: literal ¬x ----------------

  | neg x =>

      intro _

      have h : satT (Circ.neg x) = univ.filter fun α : V → Bool => α x = false := by

        ext α; cases hb : α x <;> simp [satT, eval, hb]

      rw [h, card_coord]

      simp [mc, vars]

  ---------------- INDUCTIVE STEP: Decomposable-AND ----------------

  | and g₁ g₂ ih₁ ih₂ =>

      rintro ⟨hd, h₁, h₂⟩        -- unpack: hd = disjoint vars, h₁ h₂ = children d-DNNF

      have e₁ := ih₁ h₁          -- INDUCTIVE HYPOTHESIS for g₁

      have e₂ := ih₂ h₂          -- INDUCTIVE HYPOTHESIS for g₂

      -- The bijection sat(g) ≅ sat(g₁) × sat(g₂), via Fact 3.

      -- eval_congr supplies "gᵢ only reads var(gᵢ)"; hd supplies disjointness.

      have hkey : (univ.filter fun α => eval g₁ α = true ∧ eval g₂ α = true).card

            * 2 ^ Fintype.card V

          = (satT g₁).card * (satT g₂).card :=

        card_indep hd _ _

          (fun α β h => by rw [eval_congr g₁ α β h])

          (fun α β h => by rw [eval_congr g₂ α β h])

      -- "α satisfies g iff it satisfies both children" (your iff line):

      have hsat : satT (Circ.and g₁ g₂)

          = univ.filter fun α => eval g₁ α = true ∧ eval g₂ α = true := by

        ext α; simp [satT, eval]

      -- disjoint union ⇒ |var(g)| = |var(g₁)| + |var(g₂)|:

      have hcard : (vars (Circ.and g₁ g₂)).card

          = (vars g₁).card + (vars g₂).card := by

        simp [vars, Finset.card_union_of_disjoint hd]

      have hle : (vars g₁).card + (vars g₂).card ≤ Fintype.card V := by

        calc (vars g₁).card + (vars g₂).card

            = (vars g₁ ∪ vars g₂).card := (Finset.card_union_of_disjoint hd).symm

          _ ≤ Fintype.card V := Finset.card_le_univ _

      -- exponent bookkeeping (n−a)+(n−b) = (n−(a+b))+n, solved by omega:

      have hexp : (Fintype.card V - (vars g₁).card) + (Fintype.card V - (vars g₂).card)

          = (Fintype.card V - ((vars g₁).card + (vars g₂).card)) + Fintype.card V := by

        omega

      rw [hsat, hcard]

      simp only [mc]             -- unfold mc(and) = mc g₁ * mc g₂

      -- multiply both sides by 2^|V| (legal since 2^|V| > 0), then it's hkey + IH:

      apply Nat.eq_of_mul_eq_mul_right (show 0 < 2 ^ Fintype.card V by positivity)

      rw [hkey, e₁, e₂, mul_mul_mul_comm, ← pow_add, hexp, pow_add, ← mul_assoc]

  ---------------- INDUCTIVE STEP: Deterministic-OR ----------------

  | or g₁ g₂ ih₁ ih₂ =>

      rintro ⟨hdet, h₁, h₂⟩      -- hdet = determinism

      have e₁ := ih₁ h₁          -- IH for g₁  (this IS your Sᵢ count:

      have e₂ := ih₂ h₂          --  |Sᵢ| = mc(gᵢ)·2^(free variables))

      -- (a) COVER: sat(g₁∨g₂) = sat(g₁) ∪ sat(g₂)  — the missing line we added:

      have hsat : satT (Circ.or g₁ g₂) = satT g₁ ∪ satT g₂ := by

        ext α; simp [satT, eval]

      -- (c) DISJOINT: determinism ⇒ the two sets share no assignment:

      have hdisj : Disjoint (satT g₁) (satT g₂) := by

        rw [Finset.disjoint_left]

        intro α hα₁ hα₂           -- suppose α were in both...

        simp only [satT, mem_filter, mem_univ, true_and] at hα₁ hα₂

        exact hdet α ⟨hα₁, hα₂⟩   -- ...contradicting determinism

      -- size facts needed by omega below:

      have hle₁ : (vars g₁).card ≤ (vars g₁ ∪ vars g₂).card :=

        Finset.card_le_card Finset.subset_union_left

      have hle₂ : (vars g₂).card ≤ (vars g₁ ∪ vars g₂).card :=

        Finset.card_le_card Finset.subset_union_right

      have hle : (vars g₁ ∪ vars g₂).card ≤ Fintype.card V := Finset.card_le_univ _

      -- (b) GAP FACTORS: 2^(u−a)·2^(n−u) = 2^(n−a)  (u = |var(g)|, n = |V|):

      have q₁ : (vars g₁ ∪ vars g₂).card - (vars g₁).card

          + (Fintype.card V - (vars g₁ ∪ vars g₂).card)

          = Fintype.card V - (vars g₁).card := by omega

      have q₂ : (vars g₁ ∪ vars g₂).card - (vars g₂).card

          + (Fintype.card V - (vars g₁ ∪ vars g₂).card)

          = Fintype.card V - (vars g₂).card := by omega

      -- assemble: |sat(g)| = |S₁| + |S₂| (disjoint union), then IH + arithmetic:

      rw [hsat, Finset.card_union_of_disjoint hdisj, e₁, e₂]

      simp only [mc, vars]

      rw [add_mul, mul_assoc, mul_assoc, ← pow_add, ← pow_add, q₁, q₂]

  

------------------------------------------------------------------------

-- PART 4: YOUR EXACT CLAIM, and a sanity check

------------------------------------------------------------------------

  

-- Take V = var(g): the gap factor becomes 2^0 = 1, giving  mc(g) = |sat(g)|.

theorem mc_eq_card (g : Circ V) (hg : Ddnnf g) (hv : vars g = univ) :

    (satT g).card = mc g := by

  simpa [hv, Finset.card_univ] using mc_correct g hg

  

-- Example: (x₀ ∧ x₁) ∨ (¬x₀ ∧ ¬x₁), a d-DNNF with exactly 2 models.

def ex : Circ (Fin 2) := .or (.and (.pos 0) (.pos 1)) (.and (.neg 0) (.neg 1))

#eval mc ex           -- prints 2  (the algorithm)

#eval (satT ex).card  -- prints 2  (brute-force count) — they agree

  

end Circ
```