## Theorem 1

No FOIL formula can express "$e'$ is a *minimum* sufficient reason for $e$."

**Quick reminders:**
- A **sufficient reason (SR)** for $e$ is a partial instance $e'\subseteq e$ such that every way of filling in its $\bot$'s gives the same answer as $e$.
- A **minimum SR** is an SR with the **most** $\bot$'s possible (fewest fixed features).

**Example.** Take a model that says "yes iff $x_1=1$ and $x_2=1$", and $e=(1,1,1)$.
- $(\bot,1,1)$ is not an SR: filling in gives 011 → yes, but also covers other things... (here it's fine), so check carefully.
- $(1,1,\bot)$ is an SR: any filling gives yes.
- $(1,\bot,\bot)$ is not an SR: $(1,0,\bot)\rightarrow$ no.

So $(1,1,\bot)$ is a minimum SR (one $\bot$, and you can't do better).

---

## Proof of Theorem 1

Suppose some FOIL formula $\varphi$ did express "minimum SR." It has some **quantifier rank** $k$ (the depth of nested $\forall$/$\exists$).

The plan is to build two situations:
- **Situation 1:** $e'_1$ **is** a minimum SR, so $\varphi$ must say YES.
- **Situation 2:** $e'_2$ is **not** a minimum SR, so $\varphi$ must say NO.

Then show that no formula of rank $k$ can tell these two situations apart. So $\varphi$ gives the same answer in both, which is a contradiction.

The tool for proving "can't tell apart" is the **EF Game**.

---

### EF Games

There are two structures and two players:

- **Spoiler** wants to show the structures are different.
- **Duplicator** wants to show they look the same.

Each round, Spoiler picks an element in either structure, and Duplicator answers with an element in the other one. After $k$ rounds, Duplicator **wins** if the picked elements relate to each other the same way on both sides.

**The key fact:** Duplicator can survive $k$ rounds **exactly when** no formula of rank $k$ can tell the two structures apart. We write this as $A\equiv_kB$.

**Example:** plain sets of size $2$ vs. size $3$, no relations.
- Round 1: Spoiler picks x in the $3$-set, and Duplicator picks anything in the $2$-set.
- Round 2: Spoiler picks a new y, and Duplicator picks a new element too in the other set.
- Round 3: Spoiler picks a third new element in the $3$-set. Duplicator has nothing new left in the $2$-set. **Duplicator loses.**

So $2$ rounds can't tell $2$ from $3$, but $3$ rounds can. **Lesson:** with $k$ rounds, we can only "count" up to some limit. Beyond that limit, sizes look the same.

That is the whole idea of the proof: a rank-$k$ formula can't count past a limit, but "minimum" needs counting.

---

### The Trees Used in the Proof

The tree $M_{n,p}$ has $n+p$ features, split into two blocks:
- **Block 1:** the first $n$ features
- **Block 2:** the last $p$ features

It says YES iff block $1$ is all ones OR block $2$ is all ones.

**Example:** $M_{2,3}$ ($5$ features):

| Instance      | Block 1  | Block 2  | Answer |
| ------------- | -------- | -------- | ------ |
| $(1,1,0,0,0)$ | all ones | no       | YES    |
| $(0,1,1,1,1)$ | no       | all ones | YES    |
| $(1,0,1,1,0)$ | no       | no       | NO     |

Take $e=\text{all ones}\ (1,1,1,1,1)$. It has two minimal SRs:
- $(1,1,\bot,\bot,\bot)$ (keep block $1$): $3\ \bot$'s
- $(\bot,\bot,1,1,1)$ (keep block $2$): $2\ \bot$'s

The **minimum** one is the one with more $\bot$'s, which is the one that keeps the smaller block.
- If $n=p$: both have the same number of $\bot$'s, so **both are minimum**.
- If $p<n$: keeping block $1$ costs more, so $1\dots1\ \bot\dots\bot$ is **not minimum**.
- If $p>n$: keeping block $2$ costs more, so $\bot\dots\bot\ 1\dots1$ is **not minimum**.

---

### The Two Situations

Pick a big number $N$ (the proof needs $N\ge3^k$).

|                 | Tree        | $e$      | $e'$            | Is $e'$ minimum?      |
| --------------- | ----------- | -------- | --------------- | --------------------- |
| **Situation 1** | $M_{N,N}$   | all ones | $\bot^N1^N$     | Yes (blocks equal)    |
| **Situation 2** | $M_{N,N+1}$ | all ones | $\bot^N1^{N+1}$ | No (block $2$ bigger) |

**Example:** With $N=2$,
- Situation 1: $M_{2,2}$, $e=(1,1,1,1)$, $e'=(\bot,\bot,1,1)$. Both minimal SRs have $2$ $\bot$'s, so $e'$ is minimum.
- Situation 2: $M_{2,3}$, $e=(1,1,1,1,1)$, $e'=(\bot,\bot,1,1,1)$. This has $2$ $\bot$'s, but $(1,1,\bot,\bot,\bot)$ has $3$, so $e'$ is not minimum.

The only difference between the situations is: is block $2$ of size $N$ or $N+1$? To tell them apart, a formula has to count block $2$. Once $N$ is large enough ($N\ge3^k$), a rank-$k$ formula can't do that.

The rest of the proof makes this precise in two steps:
1. **Lemma 11:** it's enough to compare just block $2$ on its own.
2. **Lemma 12:** block $2$ of size $N$ vs size $N+1$ can't be told apart in $k$ rounds.

---

### Splitting the Structure into Two Blocks (The $\oplus$ Notation)

The FOIL structure for $M_{n,p}$ has as elements all partial instances of length $n+p$. Each such element is just a pair: (block-$1$ part, block-$2$ part).

**Example:** $1\bot\quad0\bot1=(1\bot,\quad0\bot1)$.

Everything in the structure works block by block:
- $\subseteq$: $(a,b)\subseteq(c, d)$ iff $a\subseteq c$ and $b\subseteq d$.
    - Example: $(1\bot,\ \bot\bot1)\subseteq(10,\ 0\bot1)$? We need $1\bot\subseteq10$ (yes) and $\bot\bot1\subseteq0\bot1$ (yes). So yes.
- $\mathrm{POS}$: $(a,b)$ is positive iff $a$ is all ones or $b$ is all ones.

So the big structure is "block-$1$ structure $\oplus$ block-$2$ structure." In each block, the only positive element is all-ones.

The single-block structure $A_n^+$:
- **elements:** all $\{0,1,\bot\}$-strings of length $n$
- **relation:** $\subseteq$
- **marked:** only $1^n$

For $n=2$, its elements are $\bot\bot,0\bot,1\bot,\bot0,\bot1,00,01,10,11$, with $11$ marked.

---

### Lemma 11

*Idea: if block $2$ can't be told apart, the whole thing can't.*

**Statement:**

If $A_N^+$ (block $2$ in situation $1$) and $A_{N+1}^+$ (block $2$ in situation $2$) can't be told apart in $k$ rounds, with all-ones matched to all-ones, then the whole structures can't be told apart in $k$ rounds, with $e$ matched to $e$ and $e'$ matched to $e'$.

**Duplicator's strategy:** when Spoiler picks $(a,b)$:

- **block 1:** copy $a$ exactly (block $1$ is identical, size $N$ in both situations)
- **block 2:** answer $b$ using winning block-$2$ strategy, getting $b'$
- reply with $(a,b')$

**Example:** ($N=2$, block $2$ of size $2$ vs. $3$). Spoiler picks $(1\bot,\ 0\bot)$ in situation $1$. Duplicator copies $1\bot$ and, say, her block-$2$ strategy maps $0\bot$ to $0\bot\bot$. She replies $(1\bot,\ 0\bot\bot)$.

**Why it works:**
- $\subseteq$ is checked block by block. Block $1$ is copied, and block $2$ is handled by a winning strategy, so $\subseteq$ is preserved.
    
- $\mathrm{POS}$: $(a,b)$ is positive iff $a=\text{all ones}$ or $b=\text{all ones}$. Block $1$ is copied, and the block-$2$ strategy maps all-ones to all-ones. So $\mathrm{POS}$ is preserved.
    
- **The special elements:**
    - $e=(1^N,1^N)$ on one side maps to $(1^N,1^{N+1})$ on the other.
    - $e'=(\bot^N,1^N)$ maps to $(\bot^N,1^{N+1})$.
    These match up exactly as required.

So now we only need **Lemma 12** about a single block.

---

### Lemma 12

*Idea: $A_n^+$ and $A_p^+$ look the same if $n,p\ge3^k$*

This is the heart of the proof. It's proved by changing how we look at the elements.

#### Rewrite strings as sets of tokens

For each position $i$, make two tokens:
- $a_i$ = "position $i=1$"
- $\bar a_i$ = "position $i=0$"

Each string becomes the set of tokens it uses:

| String         | Set                |
| -------------- | ------------------ |
| $\bot\bot\bot$ | $\{ \}$            |
| $1\bot0$       | $\{a_1,\bar a_3\}$ |
| $111$          | $\{a_1,a_2,a_3\}$  |

Now $\subseteq$ on strings is just $\subseteq$ on sets.
**Example:** $1\bot\bot\subseteq1\bot0$ because $\{a_1\}\subseteq\{a_1,\bar a_3\}$.

A set is **well-formed** ($\mathrm{wf}$) if it never contains both $a_i$ and $\bar a_i$.
**Example:** $\{a_1,\bar a_1\}$ is not allowed.

#### Generalize: a "pool" of tokens

A **pool** $X$ is any set of tokens. The structure on $X$ is:
- **elements:** the $\mathrm{wf}$ subsets of $X$
- **relation:** $\subseteq$
- **marked:** $X\cap U$ (all the a-tokens in $X$)

**Example:** $X=\{a_1,a_2,\bar a_2,\bar a_3\}$
- Position $1$ can be $1$ or $\bot$.
- Position $2$ can be $1$, $0$, or $\bot$.
- Position $3$ can be $0$ or $\bot$.

$A_n^+$ is the full pool $\{a_1,\bar a_1,\dots,a_n,\bar a_n\}$, where every position has both tokens.

**Why generalize?**
After Spoiler moves, the game breaks into pieces (see 7d), and the pieces are pools like $\{a_1,\bar a_2\}$, not full $A_n^+$'s. The induction needs to handle all of them.

#### The "type" of a Pool

Sort the positions of $X$ into three kinds:

| Kind          | Tokens present       | Paper's notation         |
| ------------- | -------------------- | ------------------------ |
| $A$-only      | just $a_i$           | $X_{U\backslash\bar U}$  |
| Both          | $a_i$ and $\bar a_i$ | $X_{U\cap\bar U}$        |
| $\bar A$-only | just $\bar a_i$      | $X_{\bar U\backslash U}$ |

The **$\ell$-type** of $X$ is the three counts, each capped at $\ell$.

**Example:** $X=\{a_1,a_2,\bar a_2,\bar a_3\}$ has $1$ $A$-only, $1$ Both, and $1$ $\bar A$-only, so its type is $(1,1,1)$.

**Example:** Capping ($\ell=9$) a pool with $(0,50,0)$ and a pool with $(0,12,0)$ both have $9$-type $(0,9,0)$. They "look the same."

The full pool $A_n^+$ has type $(0,n,0)$. So if $n,p\ge3^k$, then $A_n^+$ and $A_p^+$ have the same $3^k$-type, $(0,3^k,0)$.

#### The Main Claim

> **If two pools have the same $3^k$-type, Duplicator survives $k$ rounds.**  
> (The marked element $X\cap U$ is matched to $X'\cap U'$.)

Lemma 12 follows immediately from this.

**Proof of Claim by Induction on $k$:**
- $k=0$: No rounds are played. Duplicator only has to match the marked elements, which is fine.
- Going from $k$ to $k+1$: Suppose $X$ and $X'$ have the same $3^{k+1}$-type.

**Step 1: Spoiler moves.** He picks a $\mathrm{wf}$ subset $X_1$ of $X$.

**Step 2: The game splits in two.** Every later element $Z$ splits into:
- inside piece $Z\cap X_1$
- outside piece $Z\ \backslash\ X_1$

Since $\subseteq$ can be checked piece by piece, the rest of the game is really two smaller games: one on pool $X_1$, and one on pool $X\ \backslash\ X_1$.

**Example.** $X$ is full pool for $n=3$. Spoiler picks $X_1=\{a_1,\bar a_2\}$ (the string $10\bot$).

|             | Position 1                 | Position 2                 | Position 3            | Type      |
| ----------- | -------------------------- | -------------------------- | --------------------- | --------- |
| **Inside**  | $a_1$ ($A$-only)           | $\bar a_2$ ($\bar A$-only) | $-$                   | $(1,0,1)$ |
| **Outside** | $\bar a_1$ ($\bar A$-only) | $a_2$ ($A$-only)           | $a_3,\bar a_3$ (Both) | $(1,1,1)$ |

Notice what happened to each "Both" position:
- **set to $1$:** becomes $A$-only inside, $\bar A$-only outside
- **set to $0$:** becomes $\bar A$-only inside, $A$-only outside
- **left $\bot$:** absent inside, still Both outside

So the number of $1$s, $0$s, and $\bot$s that Spoiler chose all show up as separate counts in the two smaller pools.

**Step 3: Duplicator answers (Lemma 13).** She picks $X'_1$ in $X'$ so that the inside pools have the same $3^k$-type and the outside pools have the same $3^k$-type.

**Step 4: Use the induction hypothesis.** By induction, she survives $k$ more rounds in each smaller game. She glues the two strategies together and survives $k$ more rounds in the big game. Together with Step $1$'s round, that is $k+1$ rounds.

**Example:** ($k+1=2$, so the threshold is $9$, then $3$).
- $X$ has $10$ Both positions and $X'$ has $9$ Both positions. The $9$-types are equal: $(0,9,0)$ for both.
- Spoiler splits his $10$ positions into $4$ ones, $3$ zeros, $3$ $\bot$'s.
- Duplicator splits her 9 positions into $3$ ones, $3$ zeros, $3$ $\bot$'s.

Now compare the smaller pools, capping at $3$:

| Pool    | Spoiler's side (raw → capped) | Duplicator's side | Match?       |
| ------- | ----------------------------- | ----------------- | ------------ |
| Inside  | $(4,0,3)\to(3,0,3)$           | $(3,0,3)$         | $\checkmark$ |
| Outside | $(3,3,4)\to(3,3,3)$           | $(3,3,3)$         | $\checkmark$ |

Both match, so the induction continues.

#### Lemma 13

Lemma 13 is the bookkeeping that guarantees Step $3$ is always possible.

**What it says:** for any $\mathrm{wf}$ $X_1$ Spoiler picks, Duplicator can pick a $\mathrm{wf}$ $X_1'$ such that the inside pieces have the same $3^k$-type and the outside pieces have the same $3^k$-type.

**How it does it:** it handles each kind of position separately.
- **Rule 1 ($A$-only positions):** each one is either picked or not, a $2$-way split. Duplicator copies each part's size exactly if it's small ($<3^k$), and makes it $\ge3^k$ if it's big.
- **Rule 3 ($\bar A$-only positions):** the same idea, also a $2$-way split.
- **Rule 2 (Both positions):** each one is set to $1$, set to $0$, or left $\bot$, a $3$-way split. Cases (a)-(g) just list every combination of "which of the three parts are small and which are big." In each case Duplicator copies small parts exactly and makes big parts $\ge3^k$.

**Why there's always enough room:** If Duplicator's block has only "$\ge3^{k+1}$" positions, the worst case is that all three parts must be big. That needs $3^k+3^k+3^k=3^{k+1}$ positions, which is exactly enough.

---

### Finishing the Proof

1. **Lemma 12** with $N\ge3^k$: block $2$ of size $N$ and block $2$ of size $N+1$ can't be told apart in $k$ rounds, with all-ones matched to all-ones.
2. **Lemma 11:** therefore the whole structures can't be told apart in $k$ rounds, with $e\leftrightarrow e$ and $e'\leftrightarrow e'$.
3. So the rank-$k$ formula $\varphi$ gives the same answer in Situation $1$ and Situation $2$.
4. But $e'_1$ is a minimum SR, and $e'_2$ is not.
5. **Contradiction.** No FOIL formula can express minimum SR.

### The Whole Proof in One Picture

```
Assume a FOIL formula φ of quantifier rank k expresses "minimum SR"
   │
   ├─ Situation 1: tree M_{N,N},   e = 1^{2N},   e′ = ⊥ᴺ 1ᴺ    → e′ IS minimum
   └─ Situation 2: tree M_{N,N+1}, e = 1^{2N+1}, e′ = ⊥ᴺ 1ᴺ⁺¹  → e′ is NOT minimum
      (M_{n,p} says YES iff block 1 is all ones OR block 2 is all ones)
   │
   │  Lemma 11 (composition):
   │    structure = block-1 part ⊕ block-2 part
   │    Duplicator copies block 1 and plays a winning strategy on block 2
   │    ⇒ enough to show A⁺_N ≡ₖ A⁺_{N+1}, with all-ones ↔ all-ones
   ▼
Lemma 12:  A⁺ₙ ≡ₖ A⁺ₚ  whenever n, p ≥ 3^k
   │  strings → wf sets of tokens (aᵢ = "position i is 1", āᵢ = "position i is 0")
   │  pools X; type = (#A-only, #Both, #Ā-only), each count capped
   │  claim (†): same 3^k-type ⇒ Duplicator survives k rounds
   │     induction step:
   │       Spoiler picks X₁ → game splits into inside (X₁) and outside (X \ X₁)
   │       each "Both" position goes three ways: set to 1 / set to 0 / left ⊥
   │       Lemma 13: Duplicator copies small parts exactly, keeps big parts ≥ 3^k
   │       worst case: three big parts → needs 3 · 3^k = 3^{k+1} positions  (why 3^k)
   ▼
φ gives the same answer in both situations, but one is minimum and one isn't
   ⇒ contradiction ⇒ no FOIL formula expresses minimum SR ∎
```

---

## Theorem 2

It has two parts:
1. **Upper bound:** For every FOIL formula $\varphi$, checking $\varphi$ on a decision tree is in $\sum_k^P$ for some $k$. So every FOIL query sits somewhere in the polynomial hierarchy (PH).
2. **Lower bound:** For every level $k$, there is some FOIL formula $\varphi_k$ whose checking problem is $\sum_k^P$-hard. So FOIL queries reach every level of PH.

**Why this matters:** A practical language should need only a polynomial number of SAT-solver calls (the class $\text{P}^\text{NP}$). $\text{P}^\text{NP}$ sits inside level $2$ of PH. If FOIL has formulas that are hard for level $3,4,5,\dots$, then (unless PH collapses) those formulas can't be answered with polynomially many SAT calls.

---
### Background

#### The problem $\mathrm{EVAL}(\varphi)$

The formula $\varphi$ is fixed. The input is a decision tree $T$ and some partial instances $e_1,\dots,e_m$. The question is: does $T\models\varphi(e_1,\dots,e_m)$?

**Example.** Take $\varphi(x)=\exists y(x\subseteq y\land\mathrm{POS}(y))$, which asks "can $x$ be completed to a positive instance?"

The input is a tree $T$ with $3$ features and $x=1\bot\bot$. The question is whether some completion $1ab$ is a YES instance.

### 1b. The polynomial hierarchy (only what we need)

Think of it as a game between an ∃-player and a ∀-player, alternating, each choosing a polynomial-size object, followed by a fast check at the end.

|Class|Pattern|Example question|
|---|---|---|
|Σ₁^P = NP|∃|Is there an assignment satisfying this formula?|
|Σ₂^P|∃ ∀|Is there an x such that for all y, $\varphi$(x, y) holds?|
|Σ₃^P|∃ ∀ ∃|…|
|$\sum_k^P$|k alternating blocks, starting with ∃||

**The classic hard problem:** **Σ_k-QBF.** Given a CNF formula $\varphi$ and a split of its variables into blocks X₁, …, X_k, does ∃X₁ ∀X₂ ∃X₃ … $\varphi$ hold?

This problem is $\sum_k^P$-complete.

**Example (k = 2):** $\varphi$ = (x₁ ∨ y₁) ∧ (x₁ ∨ ¬y₁). Does ∃x₁ ∀y₁ $\varphi$ hold?

Pick x₁ = 1. Then both clauses are true for any y₁. So yes.

---

## 2. Part 1: FOIL is always inside PH (the easy part)

**Step 1: put $\varphi$ in prenex form.** Move all quantifiers to the front:

$\varphi$ = ∃ȳ₁ ∀ȳ₂ ∃ȳ₃ … ψ, where ψ has no quantifiers.

Since $\varphi$ is fixed, the number of blocks k and the number of variables in each block are constants.

**Step 2: each quantified variable is cheap to "guess."** A variable ranges over partial instances of length n. That's just a string of n symbols from {0, 1, ⊥}, so it has polynomial size.

**Step 3: the final check ψ is fast.** ψ only contains atoms like:

- **y ⊆ z:** compare two strings position by position. Fast.
- **POS(y):** check that y has no ⊥, then run y down the tree. Fast.

So: guess ȳ₁ (∃), then all ȳ₂ (∀), and so on, then run a fast check. That is exactly the pattern of $\sum_k^P$. ✓

**Example.** $\varphi$(x) = ∃y (x ⊆ y ∧ POS(y)).

Guess y, check x ⊆ y, and run y through the tree. This is one ∃ block, so the problem is in NP.

---

## 3. Part 2: FOIL reaches every level of PH (the hard part)

**The plan has two steps:**

- **Lemma 14:** QBF is still hard even when the formula is given as a **decision tree** instead of a CNF.
- **Reduction:** write one fixed FOIL formula $\varphi$_k that "plays" this decision-tree QBF.

---

## 4. QBF over decision trees

Instead of a CNF, the "formula" is now a decision tree M. The features are split into blocks P₁, …, P_k. The question is:

**∃P₁ ∀P₂ ∃P₃ … M:** is there a choice of values for the features in P₁, such that for all values of P₂, there exists a choice for P₃, … , so that M says YES?

**Example.** M has 3 features. The question ∃{1, 2} ∀{3} M asks:

> Are there values b₁, b₂ such that M(b₁, b₂, 0) = 1 **and** M(b₁, b₂, 1) = 1?

**Upper bound:** guess the blocks, then run the tree. That puts it in $\sum_k^P$.

**Lower bound:** this is the interesting part, covered next.

---

## 5. Lemma 14: decision-tree QBF is $\sum_k^P$-hard (for even k)

### 5a. The obstacle

We want to reduce from ordinary CNF-QBF. The natural move is to turn the CNF into a decision tree. But **converting a CNF into a decision tree can blow up exponentially.** So that direct conversion doesn't work.

### 5b. The trick: let the ∀-player choose which clause to check

Write $\varphi$ = C₁ ∧ C₂ ∧ … ∧ C_m, where each clause has 3 literals over variables x₁, …, x_n.

Add **m new "selector" features** t₁, …, t_m, one per clause. So the tree has m + n features:

```
(t₁, …, t_m,  x₁, …, x_n)
```

**The tree M_$\varphi$:**

```
check t₁:  0 → check clause C₁
           1 → check t₂:  0 → check clause C₂
                          1 → check t₃: …
                                     all t's are 1 → YES
```

In words: **find the first selector tᵢ that is 0, and check clause Cᵢ.** If all selectors are 1, answer YES.

**Each clause tree is tiny.** A clause has only 3 variables, so its tree has depth 3 and at most 8 leaves. It says NO only on the single assignment that makes the clause false.

**Example.** C = (x₁ ∨ x₂ ∨ x₃) is false only when x₁ = x₂ = x₃ = 0. Its tree:

```
x₁=0 → x₂=0 → x₃=0 → NO
                x₃=1 → YES
       x₂=1 → … YES
x₁=1 → … YES
```

So the whole tree has size about m × 8, which is polynomial. ✓

### 5c. The new quantifier prefix

Take the original QBF ∃X₁ ∀X₂ … ∀X_k $\varphi$, with k even, so the last block is ∀.

Build the tree question:

**∃X₁ ∀X₂ … ∀(X_k ∪ {t₁, …, t_m}) M_$\varphi$**

The selectors join the **last ∀ block**. This is why k must be even: the last block has to be a ∀ block.

**Intuition:** the ∀-player gets to pick the t's. Picking "the first 0 is at tᵢ" means "I challenge you on clause Cᵢ." Since he can challenge **any** clause, M_$\varphi$ is always YES **iff every clause is satisfied.** That is exactly what "$\varphi$ is true" means.

### 5d. Why both directions hold (with k = 2)

**$\varphi$-QBF true ⇒ tree-QBF true.**

Take the good assignment σ₁ for X₁. Now the ∀-player picks any values for X₂ and any t's.

- If all t's are 1, the tree says YES.
- Otherwise, the first 0 is at some tᵢ, and the tree checks Cᵢ. Since σ₁ works for every X₂, $\varphi$ is true, so Cᵢ is true, and the tree says YES. ✓

**Tree-QBF true ⇒ $\varphi$-QBF true.**

Take the X₁-values that make the tree always say YES. Now pick any X₂ and any clause Cᵢ. Set tᵢ = 0 and all other t's to 1. The tree checks exactly Cᵢ and says YES, so Cᵢ is satisfied. This holds for every clause, so $\varphi$ is true. ✓

**Small example.**

$\varphi$ = C₁ ∧ C₂ with C₁ = (x₁ ∨ y₁ ∨ y₁) and C₂ = (x₁ ∨ ¬y₁ ∨ ¬y₁). The question is ∃{x₁} ∀{y₁} $\varphi$.

Tree features: (t₁, t₂, x₁, y₁). The tree question is ∃{x₁} ∀{y₁, t₁, t₂} M_$\varphi$.

Set x₁ = 1. Whatever the ∀-player picks, the clause being checked contains x₁, so it is true. The tree says YES, matching the fact that $\varphi$ is true.

**What about odd k?** It isn't needed. A $\sum_k^P$-hard problem is also hard for every lower level, since Σ_{k−1}^P ⊆ $\sum_k^P$. So even k already covers all levels.

---

## 6. Encoding decision-tree QBF as one fixed FOIL formula

Now we need a **fixed** formula $\varphi$_k such that tree-QBF reduces to EVAL($\varphi$_k).

The challenge is that the formula is fixed, but the blocks P₁, …, P_k change with each input. **Solution: pass the blocks in as inputs.**

### 6a. Encoding a block as a partial instance

For each block Pᵢ, let eᵢ be the instance that is **1 on Pᵢ and ⊥ elsewhere.**

**Example:** 3 features, P₁ = {1, 2}, P₂ = {3}.

- e₁ = 1 1 ⊥
- e₂ = ⊥ ⊥ 1

So eᵢ just "marks which features belong to block i."

### 6b. Helper formulas (all built from ⊆ only)

FOIL only has ⊆ and POS, so every helper has to be written using ⊆. Here is what each one means, with examples for n = 3.

|Helper|Meaning|Example|
|---|---|---|
|**Undef(x)**|x is ⊥⊥⊥ (nothing is strictly below it)|Undef(⊥⊥⊥) is true|
|**Single(x)**|x has exactly one defined feature|⊥1⊥ ✓, 01⊥ ✗|
|**x ⊔ y = z** (join)|z merges x and y; exists only if they don't clash|1⊥⊥ ⊔ ⊥⊥0 = 1⊥0; 1⊥⊥ ⊔ 0⊥⊥ doesn't exist|
|**x ⊓ y = z** (meet)|z keeps only what x and y agree on|1⊥0 ⊓ 1⊥1 = 1⊥⊥|
|**Comp(x, y)**|x and y share no defined positions|Comp(1⊥⊥, ⊥0⊥) ✓, Comp(1⊥⊥, 1⊥⊥) ✗|
|**Rel(x, y)**|every feature defined in y is also defined in x|Rel(11⊥, 0⊥⊥) ✓, Rel(11⊥, ⊥⊥0) ✗|
|**MaxRel(x, y)**|y is defined on **exactly** the same features as x|MaxRel(11⊥, 01⊥) ✓, MaxRel(11⊥, 0⊥⊥) ✗|

**How Comp works:** x and y share no defined position iff their join exists **and** their meet is ⊥⊥⊥.

- If they clash (1 vs 0 at some position), the join doesn't exist.
- If they agree on a defined position (1 and 1), the meet has a 1 there.

**How Rel works:** "There is no single defined feature of y that is outside x's defined features." Written out: no z ⊆ y with Single(z) and Comp(x, z).

**How MaxRel works:** y satisfies Rel(x, y), and you can't define more features in y while keeping Rel. So y's defined features are exactly x's.

**The key use:** MaxRel(eᵢ, y) means "**y is some 0/1 assignment to exactly the features in block Pᵢ.**"

With e₁ = 11⊥, the y's satisfying MaxRel(e₁, y) are 00⊥, 01⊥, 10⊥, 11⊥. These are exactly the four ways to assign block P₁.

### 6c. The formula $\varphi$_k

For k = 2:

**$\varphi$₂(x₁, x₂) = ∃y₁ ∀y₂ [ MaxRel(x₁, y₁) ∧ (MaxRel(x₂, y₂) → (y₁ ⊔ y₂ is positive)) ]**

Reading it in plain words:

- **∃y₁ with MaxRel(x₁, y₁):** "there exist values for block P₁"
- **∀y₂ with MaxRel(x₂, y₂):** "for all values of block P₂"
- **y₁ ⊔ y₂ is positive:** glue the two partial assignments into a full instance (possible because the blocks don't overlap and together cover every feature), and check that the tree says YES.

That is word-for-word the tree-QBF ∃P₁ ∀P₂ M.

For general k, keep alternating ∃yᵢ / ∀yᵢ, one for each block.

**Worked example.** Take a tree M with features (1, 2, 3), P₁ = {1, 2}, P₂ = {3}, so e₁ = 11⊥ and e₂ = ⊥⊥1.

Evaluating $\varphi$₂(e₁, e₂) on M asks:

> Is there y₁ ∈ {00⊥, 01⊥, 10⊥, 11⊥} such that for both y₂ ∈ {⊥⊥0, ⊥⊥1}, M(y₁ ⊔ y₂) = 1?

Suppose M says YES iff feature 1 = 1. Pick y₁ = 10⊥. Then 100 and 101 are both YES. So $\varphi$₂ holds, matching the fact that ∃{1, 2} ∀{3} M is true.

### 6d. Why this proves hardness

- The formula $\varphi$_k is **fixed**. It depends only on k.
- Building the inputs (M and e₁, …, e_k) from a QBF instance takes polynomial time.
- $\varphi$_k holds **iff** the QBF holds.

So for every k, EVAL($\varphi$_k) is $\sum_k^P$-hard. ∎

---

## 7. The whole proof in one picture

```
CNF-QBF  (Σ_k-hard, classic)
   │  Lemma 14: add clause selectors t₁…t_m to the last ∀ block
   ▼
Decision-tree QBF  (still Σ_k-hard)
   │  encode blocks as e_i = 1 on Pᵢ, ⊥ elsewhere
   │  fixed formula $\varphi$_k: alternate ∃yᵢ / ∀yᵢ with MaxRel, then POS(join)
   ▼
EVAL($\varphi$_k) over decision trees  (Σ_k-hard)
```

---

# Theorem 3

> If φ is a first-order formula that uses only ⊆ and ⪯ (no POS, no tree), then EVAL(φ) can be solved in **polynomial time**.

**Why it matters.** These "syntactic" formulas are the building blocks (atoms) of DT-FOIL. If atoms are cheap, then DT-FOIL, where every quantifier ranges over tree nodes, is cheap too (Proposition 4).

---

## 1. The two predicates

**⊆ (subsumption):** e ⊆ e′ means e′ fills in some ⊥'s of e.

- 1⊥⊥ ⊆ 10⊥ ✓
- 1⊥⊥ ⊆ 0⊥⊥ ✗

**⪯ (compare sizes):** e ⪯ e′ means e has **at least as many ⊥'s** as e′. In other words, e is "no more defined" than e′.

- 1⊥⊥ ⪯ 10⊥ ✓ (2 ⊥'s vs 1)
- 1⊥⊥ ⪯ ⊥0⊥ ✓ (2 vs 2; the positions don't matter, only the counts)
- 10⊥ ⪯ 1⊥⊥ ✗

The key difference:

- **⊆ is local.** It checks each position separately.
- **⪯ is global.** It adds up ⊥'s over all positions and compares the totals.

Keep this difference in mind. It's exactly what breaks the paper's proof.

---

## 2. Observation 1: the tree doesn't matter

Neither ⊆ nor ⪯ looks at the tree. So the answer depends only on the dimension n and the input instances e₁, …, e_ℓ.

Call the structure **Bₙ**:

- **elements:** all {0, 1, ⊥}-strings of length n
- **relations:** ⊆ and ⪯

**The naive algorithm** tries every element for every quantifier. With n = 100 and one ∃, that's 3¹⁰⁰ tries per quantifier. This is exponential, so we need something smarter.

---

## 3. Observation 2: positions are interchangeable

If you **shuffle the positions** (apply the same permutation to every string), both ⊆ and ⪯ are unchanged.

**Example.** Swap positions 1 and 3:

|Before|After|
|---|---|
|1⊥⊥ ⊆ 10⊥ ✓|⊥⊥1 ⊆ ⊥01 ✓|
|1⊥⊥ ⪯ 10⊥ ✓|⊥⊥1 ⪯ ⊥01 ✓|

So the truth of φ(e₁, …, e_ℓ) depends **only on how many positions have each "column pattern"**, not on which positions they are.

**Column patterns: an example with two inputs.**

e₁ = 1 0 ⊥ 1 ⊥ and e₂ = 1 ⊥ ⊥ 0 ⊥. Read them column by column:

|Position|1|2|3|4|5|
|---|---|---|---|---|---|
|e₁|1|0|⊥|1|⊥|
|e₂|1|⊥|⊥|0|⊥|
|Pattern|(1,1)|(0,⊥)|(⊥,⊥)|(1,0)|(⊥,⊥)|

The **pattern counts** are: (1,1): 1, (0,⊥): 1, (⊥,⊥): 2, (1,0): 1, and every other pattern: 0.

With ℓ inputs there are 3^ℓ possible patterns. These counts are **everything** that matters about the input.

---

## 4. The paper's argument (Lemmas 17–19)

The paper copies the idea from Theorem 1: **a formula of quantifier rank k can only "count" up to some limit v.**

- **Lemma 17 (no free variables):** For all n, m ≥ v₀, the structures Bₙ and Bₘ satisfy the same rank-k sentences.
- **Lemma 18/19 (with free variables):** If two inputs have the same pattern counts **after capping each count at v**, then φ gives the same answer on both.

**The resulting algorithm:**

1. Compute the pattern counts of the input.
2. Cap every count at v. This gives a small dimension m ≤ 3^ℓ · v, which is a constant.
3. Build a small input with those capped counts, and brute-force φ on Bₘ. This takes constant time (a huge constant, but a constant).

**Example of step 2, with v = 3.** The pattern counts (⊥,⊥): 500, (1,1): 2, (0,0): 40 become (⊥,⊥): 3, (1,1): 2, (0,0): 3. So we evaluate on a dimension-8 instance instead of a dimension-542 one.

This would indeed run in polynomial time **if the lemmas were true.**

---

## 5. Where it breaks: ⪯ can count exactly

### 5a. A sentence that detects parity

First, borrow **MaxComp(x, y)** from Theorem 2. It uses only ⊆ and means: "y is defined exactly on the positions where x is ⊥."

Example: if x = 1 ⊥ ⊥ 0, then y = ⊥ 1 0 ⊥ satisfies MaxComp(x, y).

Now consider the sentence:

**ψ = ∃x ∃y (MaxComp(x, y) ∧ x ⪯ y ∧ y ⪯ x)**

In words: "there is an x whose number of ⊥'s equals its number of defined positions."

- If x has b ⊥'s, then y has b defined positions, so y has n − b ⊥'s.
- The condition x ⪯ y ∧ y ⪯ x says b = n − b, that is, n = 2b.

So **ψ is true in Bₙ iff n is even.**

**Check with small cases:**

- **n = 4:** x = 11⊥⊥ works (2 ⊥'s and 2 defined). ψ is true.
- **n = 5:** you would need b = 2.5. ψ is false.

ψ has a fixed quantifier rank. But B_{1000} and B_{1001} disagree on it, however large they get. **So Lemma 17 is false.** There is no threshold v₀.

### 5b. The same thing breaks capping (Lemmas 18/19)

**φ(x) = ∃y (MaxComp(x, y) ∧ x ⪯ y)** says "x has at least as many ⊥'s as defined positions."

|Input|Pattern counts|Capped at v|φ|
|---|---|---|---|
|1²ᵛ ⊥ᵛ|1: 2v, ⊥: v|1: v, ⊥: v|**false**|
|1ᵛ ⊥²ᵛ|1: v, ⊥: 2v|1: v, ⊥: v|**true**|

The capped counts are the same, but the answers differ. So capping loses information.

### 5c. Why the Theorem 1 technique doesn't carry over

In Theorem 1 the only relation was ⊆, which is **local**. That's why the game could be split into independent piles, and large piles could be treated as "big enough."

⪯ is **global**. It compares **exact totals** summed across all piles. In the game, Spoiler can play elements whose ⊥-counts are a big pile on one side and a different big pile on the other side. Then ⪯ asks Duplicator to preserve "is 2v ≥ v?" Capping both piles to v destroys that comparison.

In short, adding ⪯ is like adding exact cardinality comparison, and that lets formulas do arithmetic such as parity.

The same flaw affects **Proposition 8**, whose double-exponential bound relies on Lemma 17.

---

## 6. A correct proof of Theorem 3

The fix keeps Observation 2 (only pattern counts matter) and drops capping. The exact counts are small enough anyway.

### 6a. The idea

Evaluate φ by working directly with **pattern counts** instead of actual strings.

- With j variables assigned so far, the current state is the pattern-count vector: 3^j numbers, each between 0 and n.
- A new quantified variable x can "look like" any way of splitting each existing pattern group into three parts:
    - how many of its positions x sets to **0**,
    - how many it sets to **1**,
    - how many it leaves **⊥**.

By Observation 2, two choices of x with the same split counts behave identically. So we only need to try **each split once**.

### 6b. Checking the atoms from counts

Both atoms only need sums of counts:

- **x ⊆ y** holds iff the count is 0 for every pattern where x is defined and y differs from x (y is ⊥ or the opposite value).
- **x ⪯ y** holds iff (sum of counts where x = ⊥) ≥ (sum of counts where y = ⊥).

### 6c. Worked example

Let φ(x) = ∃y (x ⊆ y ∧ ¬(y ⊆ x)), which says "x has at least one ⊥." Take the input x = 1 ⊥ 0 ⊥.

**Pattern counts of x:** 1: 1, 0: 1, ⊥: 2.

**Try splits for y.** In each group, choose how many positions y sets to 0, 1, or ⊥. One possible split:

|Group (x's value)|Size|y = 0|y = 1|y = ⊥|
|---|---|---|---|---|
|x = 1|1|0|1|0|
|x = 0|1|1|0|0|
|x = ⊥|2|0|1|1|

**Check the atoms with this split:**

- **x ⊆ y:** the x = 1 group has y = 1 everywhere, and the x = 0 group has y = 0 everywhere. ✓
- **¬(y ⊆ x):** in the x = ⊥ group, y defines one position, and x leaves it ⊥. ✓

So φ is true. We never wrote down an actual string; we only used counts.

### 6d. Why it's polynomial

- A group of size c can be split into (c₀, c₁, c_⊥) in at most (c + 1)² ways.
- With j variables already assigned there are 3^j groups. So each new quantifier tries at most (n + 1)^{2·3^j} splits.
- φ is fixed, so the total number of variables q is a constant. The whole recursion therefore tries at most (n + 1)^{constant} combinations.
- Each atom check is a few sums over counts.

**Total: polynomial in n.** ✓ (The exponent is huge, like 3^q, but it doesn't depend on n.)

**Example of the size.** With q = 2 variables, there are at most (n + 1)² splits for the first variable and (n + 1)^{2·3} for the second. That's polynomial.

---

## 7. Summary

```
Atoms use only ⊆ and ⪯  →  the tree is irrelevant (structure Bₙ)
                         →  only column-pattern counts matter (shuffle positions)

Paper:   cap counts at a constant v, brute-force a tiny Bₘ
         ✗ fails: ⪯ compares exact totals (parity counterexample)

Fix:     keep exact counts (each between 0 and n)
         quantifier = try every 3-way split of every group
         → (n+1)^{const} work → polynomial ✓
```

---

# Theorem 6

## 0. What Theorem 6 says

**Q-DT-FOIL** is DT-FOIL plus one extra power: you can put a block of **unguarded** quantifiers of the **same kind** in front of a DT-FOIL formula, like ∃x₁…∃x_ℓ ψ or ∀x₁…∀x_ℓ ψ. You can then combine such pieces with ∧, ∨, ¬.

**Theorem 6:**

1. **Upper bound:** for every Q-DT-FOIL formula φ, EVAL(φ) is in **BH_k** for some k.
2. **Lower bound:** for every k, there is a Q-DT-FOIL formula φ_k whose EVAL is **BH_k-hard**.

**Why it matters.** Any BH_k problem can be solved with a **constant number of SAT calls**. So _checking_ a Q-DT-FOIL answer is practical, which is one of the two goals from the introduction.

---

## 1. The Boolean Hierarchy (BH)

**Idea:** BH contains the problems you can solve by asking a fixed number of NP questions and combining the yes/no answers with AND and OR in a fixed pattern.

|Level|Definition|Typical problem|
|---|---|---|
|BH₁|NP|Is φ₁ satisfiable?|
|BH₂|BH₁ ∧ coNP|Is φ₁ satisfiable **and** φ₂ unsatisfiable?|
|BH₃|BH₂ ∨ NP|(φ₁ SAT ∧ φ₂ UNSAT) **or** φ₃ SAT?|
|BH₄|BH₃ ∧ coNP|… **and** φ₄ UNSAT?|

**The complete problem SAT(k)** follows exactly this pattern:

> φ₁ ∈ SAT, **and** φ₂ ∈ UNSAT, **or** φ₃ ∈ SAT, **and** φ₄ ∈ UNSAT, …

The connectives alternate ∧, ∨, ∧, …, and the conditions alternate SAT, UNSAT, SAT, …. The expression is read left to right: ((φ₁ SAT ∧ φ₂ UNSAT) ∨ φ₃ SAT) ∧ ….

**Example (k = 2).** φ₁ = x, φ₂ = y ∧ ¬y. Is φ₁ satisfiable and φ₂ unsatisfiable? φ₁ is satisfied by x = 1, and φ₂ can never be true. So **YES**.

**Example (k = 3).** Same φ₁, φ₂, and φ₃ = z. The first part is already YES, and an OR with YES stays YES.

Each level needs one more SAT call than the previous one, so BH_k uses k calls.

---

## 2. Part 1: Q-DT-FOIL is inside BH

A fixed Q-DT-FOIL formula is a fixed Boolean combination of three kinds of pieces:

|Piece|How to decide it|Class|
|---|---|---|
|A DT-FOIL formula ψ|Proposition 4 (guarded quantifiers, poly time)|**P**|
|∃x₁…∃x_ℓ ψ|guess x₁…x_ℓ (each n symbols), then check ψ in P|**NP**|
|∀x₁…∀x_ℓ ψ|the opposite of ∃x̄ ¬ψ|**coNP**|

The formula is fixed, so it has a fixed number of pieces combined in a fixed way. A fixed Boolean combination of NP and coNP questions lies in some BH_k. ✓

**Example: minimum sufficient reason.**

MinimumSR(x, y) = SR(x, y) ∧ ∀z (z ≺ y → ¬SR(x, z))

- SR(x, y) is DT-FOIL, so it is in P.
- The ∀z part asks "there is no z with more ⊥'s that is also an SR," so it is coNP.
- P ∧ coNP = coNP ⊆ BH₂.

**Example: "e′ is NOT a minimum SR."** This is the negation, so it is in **NP**. You just guess a better SR z and check it. This fact is used heavily in Part 2.

---

## 3. Part 2: Q-DT-FOIL reaches every level of BH

**The plan:** reduce SAT(k) to EVAL(φ_k) for one fixed formula φ_k.

This needs three ingredients:

1. A way to turn **one** SAT question into **one** "is this a minimum SR?" question.
2. A way to pack **k** such questions into **one** decision tree.
3. A formula that combines the k answers with the same ∧/∨ pattern as SAT(k).

---

## 4. Ingredient 1: one SAT question becomes one minimum-SR question

**Known fact (Barceló et al. 2020):** deciding "e′ is **not** a minimum SR of e in tree T" is **NP-complete**.

So for any propositional formula ψ, you can build in polynomial time a tree T_ψ and instances e_{ψ,1}, e_{ψ,2} such that:

> **ψ is satisfiable ⟺ e_{ψ,2} is NOT a minimum SR of e_{ψ,1} in T_ψ** (condition C1)

Taking the opposite of both sides:

> **ψ is unsatisfiable ⟺ e_{ψ,2} IS a minimum SR of e_{ψ,1}**

**Why "not minimum" is NP-ish, intuitively.** To show e′ isn't minimum, you show a smaller SR. That's a short certificate, just like a satisfying assignment.

So each SAT check becomes **¬MinSR**, and each UNSAT check becomes **MinSR**. The paper treats this reduction as a black box.

---

## 5. Ingredient 2: pack k trees into one tree

Given ψ₁, …, ψ_k, build their trees T_{ψ₁}, …, T_{ψ_k}. Each uses its **own** set of features, so the blocks don't overlap.

Add k **selector features** 1, …, k at the front, and chain them:

```
feature 1 = 1 → go into T_ψ1
feature 1 = 0 → feature 2 = 1 → go into T_ψ2
               feature 2 = 0 → feature 3 = 1 → go into T_ψ3
                              …
                              feature k = 0 → true
```

**Example (k = 2).** The features are (s₁, s₂ | block 1 | block 2).

- s₁ = 1 → answer with T_{ψ₁} (looks only at block 1)
- s₁ = 0, s₂ = 1 → answer with T_{ψ₂} (looks only at block 2)
- s₁ = 0, s₂ = 0 → true

**The input instances for sub-question i:**

|Instance|Selectors|Block i|Other blocks|
|---|---|---|---|
|**eᵢ**|1 at i, 0 at the others|⊥|⊥|
|**e_{i,1}**|same as eᵢ|copy of e_{ψᵢ,1}|all 0|
|**e_{i,2}**|same as eᵢ|copy of e_{ψᵢ,2}|all ⊥|

**Example (k = 2, i = 2).** Say block 1 has 2 features and block 2 has 3 features, and e_{ψ₂,1} = 101, e_{ψ₂,2} = 1⊥1. Then:

- e₂ = 0 1 | ⊥⊥ | ⊥⊥⊥
- e_{2,1} = 0 1 | 00 | 101
- e_{2,2} = 0 1 | ⊥⊥ | 1⊥1

With selectors s₁ = 0, s₂ = 1, the path goes straight into T_{ψ₂}. **So only block 2 matters.**

---

## 6. Ingredient 3: a minimum-SR formula that stays inside one block

**The problem.** In the big tree, the plain MinimumSR might find a "better" SR that leaves the selectors as ⊥ or wanders into other blocks. That would mess up the correspondence with T_{ψᵢ}.

**The fix: add a "pinning" parameter w**, which will be eᵢ.

- **SR(x, y, w)** = the usual SR(x, y), **plus** w ⊆ x and w ⊆ y. So y must keep the selectors fixed as in w.
- **MinimumSR(x, y, w)** = SR(x, y, w) ∧ ∀z (w ⊆ z → (SR(x, z, w) → (z ⪯ y → y ⪯ z))). In words: "among SRs that keep the selectors fixed, none has strictly more ⊥'s than y."

**Lemma 20:**

> e_{ψᵢ,2} is a minimum SR of e_{ψᵢ,1} in T_{ψᵢ} ⟺ MinimumSR(e_{i,1}, e_{i,2}, eᵢ) holds in the big tree.

**Why it holds:**

- The selectors are pinned, so every candidate SR runs into T_{ψᵢ} and only those leaves matter.
- The other blocks are never read on that path, so a good SR leaves them ⊥.
- Every candidate has the same k pinned selectors. So comparing ⊥-counts in the big tree is the same as comparing them inside block i.

The paper states Lemma 20 without proof; this is the reasoning behind it.

---

## 7. The final formula φ_k

It follows the same alternating pattern as SAT(k):

- α₁ = ¬MinSR₁
- α₂ = α₁ ∧ MinSR₂
- α₃ = α₂ ∨ ¬MinSR₃
- α₄ = α₃ ∧ MinSR₄
- …

Here MinSRᵢ means MinimumSR(x_{i,1}, x_{i,2}, xᵢ), and φ_k = α_k.

**Matching it with SAT(k):**

|SAT(k) asks|Ingredient 1 turns it into|In φ_k|
|---|---|---|
|ψ₁ ∈ SAT|e_{ψ₁,2} not minimum|¬MinSR₁|
|ψ₂ ∈ UNSAT|e_{ψ₂,2} is minimum|MinSR₂|
|ψ₃ ∈ SAT|not minimum|¬MinSR₃|
|…|…|…|

The connectives ∧, ∨ alternate the same way in both.

**Worked example (k = 2).** ψ₁ = x (satisfiable) and ψ₂ = y ∧ ¬y (unsatisfiable).

- ψ₁ is SAT, so by C1, e_{ψ₁,2} is **not** minimum. So ¬MinSR₁ is true.
- ψ₂ is UNSAT, so e_{ψ₂,2} **is** minimum. So MinSR₂ is true.
- φ₂ = ¬MinSR₁ ∧ MinSR₂ is true. This matches SAT(2) = YES. ✓

**Checking it's a valid reduction:**

- φ_k is a **fixed** formula. It depends only on k and has 3k free variables.
- φ_k is a Q-DT-FOIL formula: it is a Boolean combination of MinimumSR pieces, each a DT-FOIL formula (SR) plus one ∀-block.
- The big tree and all instances can be built in polynomial time.
- SAT(k) is YES ⟺ the tree satisfies φ_k on these instances.

So EVAL(φ_k) is **BH_k-hard** for every k. ∎

---

## 8. The whole proof in one picture

```
Part 1 (upper bound):
  DT-FOIL piece → P,   ∃-block → NP,   ∀-block → coNP
  fixed Boolean combination → BH_k

Part 2 (lower bound):
  SAT(k):  ψ₁ SAT ∧ ψ₂ UNSAT ∨ ψ₃ SAT ∧ …
     │  each ψᵢ → (T_ψᵢ, e_ψᵢ,1, e_ψᵢ,2)     [SAT ⟺ "not minimum SR"]
     │  chain the k trees using selector features
     │  pin the selectors with w = eᵢ   (Lemma 20)
     ▼
  φ_k = ¬MinSR₁ ∧ MinSR₂ ∨ ¬MinSR₃ ∧ …   → BH_k-hard
```

---

# Theorem 7

## 0. What Theorem 7 says

> **Theorem 7:** There is a Q-DT-FOIL formula ϕ such that, if answers to ϕ could be **computed** in FP^NP (polynomial time with a SAT oracle), then the polynomial hierarchy would collapse to its second level, Σ₂^P.

**Why it matters.** Theorem 6 said that **checking** a proposed answer for a Q-DT-FOIL formula is easy: a constant number of SAT calls. Theorem 7 says that **finding** an answer can be much harder, beyond what polynomially many SAT calls can do (unless PH collapses).

This gap is why the paper moves on to OPT-DT-FOIL.

**The intuition in one line:** checking "u works" has the shape ∀w (…), which is coNP. Finding a u that works adds an ∃u in front, giving ∃u ∀w (…). That is the shape of Σ₂^P, the next level up.

---

## 1. Background

### 1a. COMP vs EVAL

|Problem|Input|Task|
|---|---|---|
|**EVAL(ϕ)**|a tree and values for all variables|say yes or no|
|**COMP(ϕ)**|a tree (and, in this proof, values for the parameters)|**find** a value for the answer variable u, or say "none exists"|

**Example.** For "minimum SR":

- **EVAL** asks: here are e and e′. Is e′ a minimum SR of e?
- **COMP** asks: here is e. Find a minimum SR of e.

### 1b. The classes involved

- **P^NP:** polynomial time plus a SAT oracle (any number of calls, polynomially many). **FP^NP** is the same thing, but it outputs an object instead of yes/no.
- **Σ₂^P:** problems shaped like "∃x ∀y (fast check)."

**The Σ₂^P-complete problem used here: ∃∀-DNF.** Given a DNF formula α(x̄, ȳ), does ∃x̄ ∀ȳ α hold?

A DNF is an OR of **terms**, and each term is an AND of literals.

**Example.** α = (x₁ ∧ y₁) ∨ (x₁ ∧ ¬y₁). Does ∃x₁ ∀y₁ α hold?

Pick x₁ = 1. Then y₁ = 1 makes the first term true, and y₁ = 0 makes the second term true. So **YES**.

**Why a collapse follows.** P^NP is closed under complement. So if a Σ₂^P-complete problem were in P^NP, then Σ₂^P ⊆ P^NP, and therefore Π₂^P ⊆ P^NP too. That gives Σ₂^P = Π₂^P, which collapses PH to level 2.

---

## 2. The plan

1. Turn any ∃x̄ ∀ȳ α (α in DNF) into a decision tree T_α plus four parameter instances c₀, c₁, c₂, c₃.
    
2. Build a Q-DT-FOIL formula ϕ(u, c₀, c₁, c₂, c₃) such that:
    
    **∃x̄ ∀ȳ α is true ⟺ some u satisfies ϕ(u, c₀, c₁, c₂, c₃)** (Lemma 21)
    
3. If COMP(ϕ) were in FP^NP, then run it. It either finds such a u or says "none". That decides a Σ₂^P-complete problem in P^NP, so PH collapses.
    

---

## 3. The tree T_α

Write α = D₁ ∨ D₂ ∨ … ∨ D_n, where each Dᵢ is a term.

The features are: n **selectors** t₁, …, t_n, then the x-features, then the y-features.

```
t₁ = 1 → check term D₁
t₁ = 0 → t₂ = 1 → check term D₂
         t₂ = 0 → …
                  t_n = 0 → false
```

The **term tree for Dᵢ** follows the path that sets every literal of Dᵢ true. That path ends in a **positive leaf**. Any wrong value leads to a negative leaf.

**Example.** α = (x₁ ∧ y₁) ∨ (x₁ ∧ ¬y₁). The features are (t₁, t₂, x₁, y₁).

```
t₁ = 1 → x₁ = 1 → y₁ = 1 → TRUE      (term D₁)
t₁ = 0 → t₂ = 1 → x₁ = 1 → y₁ = 0 → TRUE   (term D₂)
         t₂ = 0 → FALSE
(every other branch → FALSE)
```

**The positive leaves, written as partial instances (t₁, t₂, x₁, y₁):**

- leaf for D₁: **1 ⊥ 1 1**
- leaf for D₂: **0 1 1 0**

### The key trick: "consistent with a positive leaf" = "α is true"

Take a full assignment to x and y, and leave all selectors as ⊥. Call it w.

**Claim:** w is consistent with some positive leaf ⟺ w satisfies some term ⟺ **α(w) is true.**

**Why:** the w has ⊥ on every selector, so it never clashes with a leaf's selector values. It only has to agree with that leaf's literals, which are exactly the literals of the term Dᵢ.

**Example.**

- w = ⊥⊥ 1 1 (x₁ = 1, y₁ = 1) is consistent with leaf 1⊥11. ✓ D₁ is true.
- w = ⊥⊥ 1 0 is consistent with leaf 0110. ✓ D₂ is true.
- w = ⊥⊥ 0 0 is consistent with neither leaf. ✗ α is false.

So "is α true at w?" becomes "∃ a leaf z that is positive and consistent with w," which is a **guarded** quantifier over leaves. That is cheap and allowed in DT-FOIL.

---

## 4. The four parameters

Write blocks as (selectors | x | y):

|Parameter|Selectors|x-block|y-block|
|---|---|---|---|
|c₀|⊥|all 0|⊥|
|c₁|⊥|all 1|⊥|
|c₂|⊥|all 0|all 0|
|c₃|⊥|all 1|all 1|

**Example (t₁, t₂, x₁, y₁):** c₀ = ⊥⊥0⊥, c₁ = ⊥⊥1⊥, c₂ = ⊥⊥00, c₃ = ⊥⊥11.

These act as "fences." c₀ and c₁ say "**only x-features allowed**." c₂ and c₃ say "**only x- and y-features allowed**."

---

## 5. The helper formula BOUND(u, v₀, v₁)

**BOUND(u, v₀, v₁) = u ⪯ v₀ ∧ u ⪯ v₁ ∧ ∀w (L1(w) → ((¬ w ⊆ v₀ ∧ ¬ w ⊆ v₁) → ¬ w ⊆ u))**

Here L1(w) means "w has exactly one defined feature," a single (feature, value) pair.

**In plain words:**

- **The ∀w part:** every (feature, value) pair that u uses must appear in v₀ or in v₁. So u can only set features that the fence allows.
- **u ⪯ v₀, u ⪯ v₁:** u has at least as many ⊥'s as the fence. So u is **no more defined** than it.

**Example with the fence (c₀, c₁) = (⊥⊥0⊥, ⊥⊥1⊥):**

|u|Allowed?|Why|
|---|---|---|
|⊥⊥1⊥|✓|only uses x₁|
|⊥⊥0⊥|✓|only uses x₁|
|⊥⊥11|✗|uses y₁, which neither fence sets|
|1⊥1⊥|✗|uses a selector|
|⊥⊥⊥⊥|✓|uses nothing|

So **BOUND(u, c₀, c₁) means "u is a partial assignment to the x's only."**

Similarly, **BOUND(w, c₂, c₃) means "w is a partial assignment to the x's and y's only, selectors stay ⊥."**

---

## 6. The formula ϕ

**ϕ(u, c₀, c₁, c₂, c₃) = BOUND(u, c₀, c₁) ∧ ∀w [ (u ⊊ w ∧ BOUND(w, c₂, c₃)) → ∃z (LEAF(z) ∧ CONS(w, z) ∧ z is a positive leaf) ]**

**In plain words:**

- u is an assignment to (some of) the x's.
- For **every** extension w of u that uses only x's and y's, w is consistent with some positive leaf. By Section 3, that means α can be made true at w.

**Is ϕ a Q-DT-FOIL formula?**

- BOUND only uses ⊆ and ⪯, so it is an atomic DT-FOIL formula.
- The ∃z is guarded by LEAF, so it is fine in DT-FOIL.
- The single unguarded block is ∀w in front of a DT-FOIL formula.

So ϕ is DT-FOIL ∧ (∀ + DT-FOIL), which is a valid Q-DT-FOIL formula. ✓

**What ϕ does _not_ contain:** the ∃u. That ∃u is what COMP has to find.

---

## 7. Lemma 21: ∃x̄ ∀ȳ α is true ⟺ some u satisfies ϕ

### (⇒) If there is a good x̄

Let u = x̄ written on the x-block, ⊥ elsewhere. BOUND holds.

Take any w that extends u.

- If w is **full on x and y**, its x-part equals x̄. So α(w) is true, and some positive leaf is consistent with w (Section 3). ✓
- If w is **partial**, it has a full extension w′ that also extends u. A leaf consistent with w′ is also consistent with w. ✓

### (⇐) If some u satisfies ϕ

u sets only x-features. Complete u to any full x̄ on the x-block.

Take any ȳ. Let w = (x̄, ȳ), which is a full assignment and strictly extends u. By ϕ, some positive leaf is consistent with w, so α(x̄, ȳ) is true. This holds for every ȳ, so x̄ works. ✓

### Worked example

α = (x₁ ∧ y₁) ∨ (x₁ ∧ ¬y₁), with features (t₁, t₂, x₁, y₁).

**Try u = ⊥⊥1⊥ (x₁ = 1).** Its strict extensions inside the fence are:

|w|Consistent positive leaf|
|---|---|
|⊥⊥10|0110 (D₂)|
|⊥⊥11|1⊥11 (D₁)|
|⊥⊥⊥0, ⊥⊥⊥1, …|these don't extend u (they drop x₁ = 1)|

All the extensions pass, so **ϕ holds** for this u, matching the fact that ∃x₁ ∀y₁ α is true. ✓

**Try u = ⊥⊥0⊥ (x₁ = 0).** The extension w = ⊥⊥00 is consistent with no positive leaf, so ϕ fails for this u. That's fine: we only need **some** u to work.

---

## 8. Finishing the proof

1. ∃∀-DNF is Σ₂^P-complete, and building T_α, c₀, …, c₃ takes polynomial time.
2. By Lemma 21, ∃x̄ ∀ȳ α is true ⟺ some u satisfies ϕ(u, c₀, c₁, c₂, c₃).
3. Suppose COMP(ϕ) is in FP^NP. Run it. It returns such a u, or "none." This decides ∃∀-DNF in P^NP.
4. Then Σ₂^P ⊆ P^NP. Since P^NP is closed under complement, Σ₂^P = Π₂^P, and **PH collapses to Σ₂^P.** ∎

---

## 9. The whole proof in one picture

```
∃x̄ ∀ȳ α   (α in DNF; Σ₂-complete)
   │  tree T_α: selectors chain into one small tree per term
   │  key fact: "w consistent with a positive leaf" ⟺ α(w) true
   │  fences c₀,c₁ (x only) and c₂,c₃ (x and y only), via BOUND
   ▼
ϕ(u) = u sets only x's  ∧  ∀ extensions w: some positive leaf is consistent with w
   │  Lemma 21:  ∃u ϕ(u)  ⟺  ∃x̄ ∀ȳ α
   ▼
COMP(ϕ) ∈ FP^NP  ⟹  Σ₂ ⊆ P^NP  ⟹  PH collapses to Σ₂
```

**Comparing with Theorem 6:**

|Task|Shape|Cost|
|---|---|---|
|**Check** a given u (Theorem 6)|∀w (…)|coNP, one SAT call|
|**Find** a u (Theorem 7)|∃u ∀w (…)|Σ₂^P, beyond P^NP unless PH collapses|

---

# Proposition 8

**Up front:** the paper's proof relies on **Lemma 17**, which we saw is **false** once ⪯ is in the vocabulary (the parity example). So the proof as written doesn't work. The statement "this is decidable" is still true, by a different route. Whether the **double-exponential** bound holds is not established by the paper's argument. I'll go through the paper's idea, show where it breaks, and give a correct way to see decidability.

---

## 0. What Proposition 8 says

> **Proposition 8:** Given an atomic DT-FOIL formula ρ[v₁, …, v_ℓ](x, y), you can decide in double-exponential time whether ρ represents a strict partial order.

**Why the paper needs this.** An OPT-DT-FOIL formula has the form min[φ, ρ], and ρ is **required** to be a strict partial order. For the syntax to make sense, there must be an algorithm that checks whether a given ρ qualifies. Otherwise you couldn't even tell whether something is a legal formula.

---

## 1. What "ρ represents a strict partial order" means

A **strict partial order** < must satisfy:

- **Irreflexive:** never x < x
- **Transitive:** x < y and y < z imply x < z

ρ has **parameters** v₁, …, v_ℓ. The requirement is that, **for every dimension n and every choice of parameter values**, the relation "ρ(x, y)" is a strict partial order on partial instances of dimension n.

**Examples that are strict partial orders:**

- **ρ₁(x, y) = x ⊂ y** (strictly less defined).  
    Irreflexive: x ⊂ x is never true. ✓  
    Transitive: 1⊥⊥ ⊂ 10⊥ ⊂ 101 gives 1⊥⊥ ⊂ 101. ✓
- **ρ(x, y) = x ≺ y** (x has strictly more ⊥'s than y). ✓
- **ρ₂[v₁, v₂](x, y)**, the paper's "compare by ⊂ but ignore feature i," where the parameters v₁ = 0⊥⊥…, v₂ = 1⊥⊥… pick out feature 1. ✓

**A non-example:** ρ(x, y) = x ⪯ y. This fails irreflexivity, because x ⪯ x is always true. ✗

---

## 2. Step 1: turn the question into one sentence

Write a single sentence that says "ρ is a strict partial order":

**ϕ = ∀v₁ … ∀v_ℓ [ ∀x ¬ρ(x, x) ∧ ∀x ∀y ∀z ((ρ(x, y) ∧ ρ(y, z)) → ρ(x, z)) ]**

**The tree doesn't matter.** ρ is atomic, so it uses only ⊆ and ⪯ and never looks at the tree. Whether ϕ holds depends only on the dimension n. Using the structure Bₙ from Theorem 3 (all {0, 1, ⊥}-strings of length n with ⊆ and ⪯):

> **ρ is a strict partial order ⟺ Bₙ ⊨ ϕ for every n ≥ 1.**

**The quantifier rank.** If ρ has quantifier rank m, then ϕ has rank at most w = m + ℓ + 3: ℓ for the parameters, 3 for x, y, z, and m inside ρ.

**Example.** ρ = x ⊂ y has m = 0 and ℓ = 0, so w = 3.

---

## 3. Step 2: checking a single dimension n is easy (brute force)

For a fixed n, just try every value for every variable in ϕ.

- Bₙ has 3ⁿ elements.
- ϕ has at most w variables, so there are at most (3ⁿ)^w = 3^{n·w} assignments.
- Each check of the quantifier-free part takes time polynomial in |ρ|.

**Example: n = 2, ρ = x ⊂ y.** B₂ has 9 elements. Irreflexivity takes 9 checks, and transitivity takes 9³ = 729 checks. Everything passes, so B₂ ⊨ ϕ.

---

## 4. Step 3: the paper's way to handle "every n"

There are infinitely many n, so you can't brute-force them all. The paper's fix uses Lemma 17:

> **Lemma 17 (as claimed):** there is a threshold c ≤ 3^w such that Bₙ and B_c satisfy the same rank-w sentences for every n ≥ c.

If that were true, then:

- every n ≥ c behaves exactly like c, so checking n = 1, 2, …, c covers everything;
- the total work is at most c · 3^{c·w} ≤ 3^w · 3^{3^w · w}, which is **double exponential** in |ρ|, because w ≤ O(|ρ|).

That is the entire proof in the paper.

---

## 5. Where it breaks

### 5a. Lemma 17 is false

From Theorem 3: the sentence

**ψ_even = ∃x ∃y (MaxComp(x, y) ∧ x ⪯ y ∧ y ⪯ x)**

has a fixed quantifier rank, but **ψ_even is true in Bₙ iff n is even.** So B_{1000} and B_{1001} disagree on it. No threshold c exists, however large.

### 5b. This affects strict-partial-order checking directly

Here is an atomic formula whose "order-ness" depends on parity:

**ρ(x, y) = x ⊂ y ∨ (ψ_even ∧ x ⊆ y ∧ y ⊆ x)**

The last part, x ⊆ y ∧ y ⊆ x, just says x = y.

|n|What ρ becomes|Strict partial order?|
|---|---|---|
|odd|ψ_even is false, so ρ = x ⊂ y|✓|
|even|ρ also holds when x = y, so ρ(x, x) is true|✗ (not irreflexive)|

So whether ρ is a strict order **genuinely keeps changing as n grows**. Any correct algorithm must account for this kind of periodic behavior. A plain "it stabilizes after c" claim doesn't.

In this particular example the paper's algorithm still gets the right answer, because it already fails at n = 2. The problem is that the **justification** for stopping at c is wrong. Without a correct bound, we don't know that checking n ≤ c catches every failure.

---

## 6. A correct route to decidability

### 6a. The right replacement for Lemma 17: eventual periodicity

Instead of "everything stabilizes after c," the correct statement is:

> For each sentence ϕ there are numbers t (threshold) and p (period) such that, for all n, n′ ≥ t with n ≡ n′ (mod p), Bₙ ⊨ ϕ ⟺ B_{n′} ⊨ ϕ.

**Example.** For ψ_even, take t = 1 and p = 2. All odd n agree, and all even n agree.

**Consequence.** If t and p can be **computed**, then checking n = 1, …, t + p is enough, because every larger n behaves like one of these. Then the brute force from Step 2 applies.

### 6b. Why periodicity holds: translate into arithmetic

This reuses the count-based idea from the corrected Theorem 3 proof.

**(1) Only counts matter.** A tuple of q partial instances is described, up to shuffling positions, by its **column-pattern counts**: 3^q whole numbers that add up to n.

**(2) Quantifiers become "choose numbers."** "∃x" becomes "choose, for each existing pattern group, how many of its positions x sets to 0, 1, or ⊥." That is, choose new whole numbers that add up to each old count.

**(3) Atoms become linear (in)equalities on counts.**

- **x ⊆ y** becomes: certain counts = 0.
- **x ⪯ y** becomes: (sum of some counts) ≥ (sum of other counts).

So "Bₙ ⊨ ϕ" becomes a statement P(n) about whole numbers that uses only **+, =, ≤, and quantifiers**, and no multiplication. This is called **Presburger arithmetic**.

**Example.** ψ_even translates to:

**∃a ∃b (a + b = n ∧ a = b)**

Here a counts x's defined positions and b counts its ⊥'s. This says "n is even." ✓

**(4) Two classical facts about Presburger arithmetic:**

- It is **decidable**: there is an algorithm that decides any Presburger sentence.
- Any property P(n) it defines is **eventually periodic** in n. Examples: "n is even," "n ≥ 5," "n ≡ 2 mod 3 or n ≥ 10."

**(5) So the check becomes one Presburger sentence:**

> **ρ is a strict partial order ⟺ ∀n ≥ 1 P(n)**

This is a single Presburger sentence, so it is **decidable.** ✓

### 6c. What about the double-exponential bound?

The translation creates about 3^q count variables, which is exponential in |ρ|. General Presburger decision procedures are themselves very expensive (multiply exponential). So this route proves **decidability**, but the **double-exponential** bound claimed by the paper is **not justified** by its argument. Getting a tight bound would need a more careful analysis of t and p. I'm not aware of a result that settles it directly.

**The practical point still stands.** The paper's remark that real ρ's are small and simple is reasonable. For tiny ρ (rank 0–2, one or two parameters), even brute force over small n plus reasoning about periodicity is cheap.

---

## 7. Summary

```
Goal: decide if ρ is a strict partial order for every n and every parameter value
  │  ρ uses only ⊆, ⪯  →  depends only on n
  │  one sentence ϕ (irreflexive + transitive), rank w = m + ℓ + 3
  ▼
Single n: brute force, 3^{n·w} assignments  ✓

Paper:  Lemma 17 → only n ≤ c ≤ 3^w matter → double exponential
        ✗ Lemma 17 is false (parity); stopping at c is unjustified

Fix:    translate Bₙ ⊨ ϕ into Presburger arithmetic P(n) using pattern counts
        → eventually periodic in n, and decidable
        → Proposition 8's decidability holds; the double-exponential bound is unproven
```

---

# Proposition 9

## 0. What Proposition 9 says

> **Proposition 9:** Assuming the polynomial hierarchy does not collapse,  
> **DT-FOIL ⊊ OPT-DT-FOIL ⊊ Q-DT-FOIL.**

In words: OPT-DT-FOIL can say **strictly more** than DT-FOIL, and Q-DT-FOIL can say **strictly more** than OPT-DT-FOIL.

So the proof has four parts:

||Claim|Kind of argument|
|---|---|---|
|A|DT-FOIL ⊆ OPT-DT-FOIL|translation|
|B|OPT-DT-FOIL ⊄ DT-FOIL (strict)|complexity|
|C|OPT-DT-FOIL ⊆ Q-DT-FOIL|translation|
|D|Q-DT-FOIL ⊄ OPT-DT-FOIL (strict)|complexity|

**What "⊆" means here.** L₁ ⊆ L₂ if every formula in L₁ has an **equivalent** formula in L₂, meaning one that gives the same answers on every tree and every input.

**The proof pattern.** Containment (⊆) is always shown by translating one language into the other. Strictness is always shown by contradiction: "if L₂ could be translated into L₁, then some hard problem would become easy, which contradicts a complexity assumption."

---

## 1. Quick reminder of the three languages

|Language|What it allows|Cost of checking (EVAL)|
|---|---|---|
|**DT-FOIL**|quantifiers only over tree nodes (guarded)|P (Proposition 4)|
|**OPT-DT-FOIL**|min[φ, ρ]: "x satisfies φ and no y satisfying φ is ρ-smaller"|see Part D|
|**Q-DT-FOIL**|Boolean combinations of DT-FOIL pieces and ∃-blocks / ∀-blocks in front of DT-FOIL|BH (Theorem 6)|

**A running example.** The tree T has 3 features and says YES iff x₁ = 1 and x₂ = 1. Take e = 111.

- **SR(e, y):** "y ⊆ e, and every completion of y gets the same answer as e." This is a DT-FOIL formula.
- 11⊥ is an SR. 1⊥⊥ is not, since 10⊥ gives NO.

---

## 2. Part A: DT-FOIL ⊆ OPT-DT-FOIL

The paper says "by definition," but an OPT formula always has the shape min[φ, ρ]. So we need a small trick to fit a plain DT-FOIL formula into that shape.

**The trick: use the empty order.** Let ρ_∅(y, z) = false.

It is a valid strict partial order:

- irreflexive: false(x, x) is never true ✓
- transitive: the "if" part is never true, so there is nothing to check ✓

Now the OPT formula min[φ, ρ_∅] unfolds to:

**φ(x) ∧ ∀y (φ(y) → ¬ false)** = **φ(x) ∧ true** = **φ(x)**

So every DT-FOIL formula φ is equivalent to the OPT formula min[φ, ρ_∅]. ✓

**Example.** min[SR(e, x), ρ_∅] holds for exactly the SRs of e. Taking the minimum over an empty order changes nothing: 11⊥ and 111 both qualify.

---

## 3. Part B: the first containment is strict

**Step 1: OPT can express minimum SR.**

**MINIMUMSR[u](https://claude.ai/chat/x) = min[ SR(u, x), y ⪯ z ∧ ¬(z ⪯ y) ]**

Here the order ρ(y, z) means y has **strictly more ⊥'s** than z. By the semantics:

> x is an SR, and no SR y has strictly more ⊥'s than x.

That is exactly "x is a minimum SR." ✓

**Example.** With e = 111:

- 11⊥ is an SR with 1 ⊥, and no SR has 2 ⊥'s. So it is a **minimum** SR.
- 111 is an SR with 0 ⊥'s, but 11⊥ beats it. So it is **not** minimum.

**Step 2: DT-FOIL cannot express it (unless P = NP).**

- Every DT-FOIL formula can be checked in **P** (Proposition 4).
- Checking "x is a minimum SR of e" is **coNP-complete** (Barceló et al. 2020).
- If some DT-FOIL formula expressed minimum SR, a coNP-complete problem would be in P. Then coNP = P, so P = NP.

So, assuming P ≠ NP (which follows from PH not collapsing), **DT-FOIL ⊊ OPT-DT-FOIL.** ✓

This is the same fact as Corollary 5.

---

## 4. Part C: OPT-DT-FOIL ⊆ Q-DT-FOIL

The semantics of OPT is already defined by a Q-DT-FOIL formula:

**min[φ, ρ] ≡ θ_min(x) = φ(x) ∧ ∀y (φ(y) → ¬ρ(y, x))**

Check the pieces:

- φ(x) is DT-FOIL ✓
- φ(y) → ¬ρ(y, x) is DT-FOIL, because DT-FOIL is closed under ∧, ∨, ¬ ✓
- ∀y (DT-FOIL) is a single ∀-block in front of DT-FOIL ✓
- DT-FOIL ∧ (∀-block) is a Boolean combination ✓

So θ_min is a Q-DT-FOIL formula, and **every OPT formula is equivalent to one.** ✓

**Example.** MINIMUMSR[e](https://claude.ai/chat/x) becomes:

**SR(e, x) ∧ ∀y (SR(e, y) → ¬(y has more ⊥'s than x))**

This is the Q-DT-FOIL definition of MinimumSR from Section 5.1.

---

## 5. Part D: the second containment is strict

### 5a. The paper's argument

Suppose every Q-DT-FOIL formula had an equivalent OPT formula.

1. Take the formula ϕ from **Theorem 7**. Computing answers for it is so hard that doing it in FP^NP would collapse PH to Σ₂^P.
2. Let Ψ be its OPT equivalent. By **Theorem 10**, COMP(Ψ) is in FP^NP.
3. Then COMP(ϕ) is in FP^NP too. **PH collapses.** Contradiction. ✓

**A gap in this argument.** For step 3 to work, the OPT equivalent must have **the same answer variable** u as its distinguished variable x, with c₀, …, c₃ as parameters. "Equivalent" only says both formulas are true on the same tuples. It doesn't force Ψ to treat u as the variable to compute. If Ψ's distinguished variable were, say, c₀, then COMP(Ψ) would solve a different problem. This connects to the COMP-definition mismatch noted for Theorem 7.

### 5b. A simpler argument with no gap

This argument uses checking (EVAL) instead of computing (COMP), so the answer-variable issue never comes up.

**Step 1: every OPT formula can be checked in coNP.** Given all the values, checking min[φ, ρ] means checking θ_min:

- φ(x): DT-FOIL, so P.
- ∀y (φ(y) → ¬ρ(y, x)): a "for all" over one variable with a P-check inside, so coNP.
- P ∧ coNP = **coNP.**

This holds **no matter which variable is the distinguished one.**

**Step 2: Q-DT-FOIL can express an NP-complete property.** Q-DT-FOIL is closed under ¬, so it contains

**¬MinimumSR(x, y)**: "y is **not** a minimum SR of x."

This is **NP-complete**: guess a better SR, then check it.

**Example.** With e = 111 and y = 111, guess z = 11⊥. It's an SR with more ⊥'s, so y is not minimum. ✓

**Step 3: contradiction.** If ¬MinimumSR had an OPT equivalent, an NP-complete problem would be in coNP. Then **NP = coNP**, which collapses PH to its first level.

So, assuming PH doesn't collapse, **OPT-DT-FOIL ⊊ Q-DT-FOIL.** ✓

**Why this matches intuition.** An OPT formula has exactly one "for all" check (no y beats x). It can never express an "exists" check like "some better SR exists." Q-DT-FOIL can put a ¬ around the whole thing to get it.

---

## 6. The whole proof in one picture

```
DT-FOIL  ──(φ = min[φ, empty order])──▶  OPT-DT-FOIL  ──(θ_min = φ ∧ ∀y …)──▶  Q-DT-FOIL
  EVAL ∈ P                                EVAL ∈ coNP                       EVAL ∈ BH

Strict #1:  MinimumSR ∈ OPT;  it is coNP-complete;  DT-FOIL ⊆ P
            → strict unless P = NP

Strict #2:  ¬MinimumSR ∈ Q-DT-FOIL;  it is NP-complete;  OPT ⊆ coNP
            → strict unless NP = coNP
            (the paper instead uses Theorem 7 + Theorem 10)
```

---

# Theorem 10

## 0. What Theorem 10 says

> **Theorem 10:** For every OPT-DT-FOIL formula Ψ, the problem COMP(Ψ) is in **FP^NP**.

In words: you can **compute** an answer to any OPT-DT-FOIL query using polynomial time plus polynomially many SAT calls.

**Why it matters.** This is exactly the property Q-DT-FOIL lacked (Theorem 7). It's the reason the paper settles on OPT-DT-FOIL as the practical language.

**The idea in one line:** start with any solution, then keep asking the SAT solver for a strictly better one. You can't improve forever, and in fact you must stop after polynomially many steps.

---

## 1. Setting

An OPT formula is

**Ψ = min[ φ[ū](https://claude.ai/chat/x), ρ[v̄](y, z) ]**

- **φ:** a DT-FOIL formula saying "x is a valid explanation" (for example, x is an SR of u).
- **ρ:** an **atomic** formula (only ⊆, ⪯) that is a strict partial order; ρ(y, z) means "y is better than z."
- **COMP(Ψ):** given the tree and the parameters, output an x that satisfies φ such that **no** valid y is better than x. If no valid x exists at all, output NO.

**Running example (minimum SR).**

- The tree T has 3 features and says YES iff x₁ = 1 and x₂ = 1. The parameter is u = 111.
- φ[u](https://claude.ai/chat/x) = SR(u, x).
- ρ(y, z) = "y has strictly more ⊥'s than z."
- **Goal:** output a minimum SR of 111, which here is 11⊥.

---

## 2. The algorithm (descent)

1. **Is there any valid x?** Ask the NP oracle: ∃x φ(x)? If not, output NO.
2. **Get one.** Build a valid e₀ using the oracle (see Section 3).
3. **Improve.** Ask: ∃x (φ(x) ∧ ρ(x, e₀))? In words, "is there a valid x better than e₀?"
    - If yes, build such an x and call it e₁.
    - Repeat with e₁, e₂, …
4. **Stop** when the answer is no. Output the current e_i. Nothing valid beats it, so it satisfies Ψ. ✓

**Running example:**

|Step|Question|Answer|Current|
|---|---|---|---|
|1|Is there any SR of 111?|yes|—|
|2|Build one|111|e₀ = 111 (0 ⊥'s)|
|3|An SR with more than 0 ⊥'s?|yes, 11⊥|e₁ = 11⊥ (1 ⊥)|
|3|An SR with more than 1 ⊥?|no|stop|
|4|Output||**11⊥** ✓|

**Why each question is an NP question.** x has polynomial size (n symbols). Checking φ(x) is in P (Proposition 4, since φ is DT-FOIL). Checking ρ(x, e_i) is in P (Theorem 3, since ρ is atomic). So "guess x, check" is in NP. ✓

**Two things remain to prove:**

- **(A)** how to _build_ an x using a yes/no oracle;
- **(B)** why the loop runs only **polynomially** many times. This is the heart of the proof (Lemma 22).

---

## 3. Part A: building a solution with a yes/no oracle

The oracle only answers yes or no, but we want an actual x. Use the standard **"fix one position at a time"** trick (self-reducibility).

For position 1, try each value in turn:

- "Is there a valid x with x[1] = 0?" If yes, keep x[1] = 0 and move on.
- Otherwise: "…with x[1] = 1?" If yes, keep it.
- Otherwise x[1] must be ⊥.

Then do the same for positions 2, 3, …, n, each time keeping the values already fixed.

Each of these questions is still "guess the remaining positions, check," so it is still NP. This takes at most 2n questions per solution.

**Example.** We want an SR of 111 with more than 0 ⊥'s.

- "x[1] = 0?" No: x must be ⊆ 111, so no position can be 0.
- "x[1] = 1?" Yes. Keep x[1] = 1.
- Position 2: "x[2] = 1?" Yes. Keep it.
- Position 3: "x[3] = 1?" That would make x = 111, which has 0 ⊥'s. No. So x[3] = ⊥.

Result: **11⊥.**

(The paper says "use the NP oracle to construct" without spelling this out. It's standard.)

---

## 4. Part B: why the loop is short (Lemma 22)

The loop produces a chain e₀, e₁, e₂, … where each element is **better** than the previous one:

ρ(e₁, e₀), ρ(e₂, e₁), …

**Lemma 22:** for a fixed ρ, any such chain in dimension n has length at most some polynomial p(n).

### 4a. The key idea: sort elements into "classes" by counts

**Without parameters first.** Put each partial instance into a class according to:

> (number of 0's, number of 1's, number of ⊥'s)

**Example with n = 3:**

|Class (0's, 1's, ⊥'s)|Members|
|---|---|
|(0, 3, 0)|111|
|(1, 1, 1)|10⊥, 01⊥, 1⊥0, 0⊥1, ⊥10, ⊥01|
|(0, 0, 3)|⊥⊥⊥|
|…|…|

There are at most (n + 1)³ classes, which is polynomial. So it is enough to prove:

> **A chain never contains two elements from the same class.**

Then the chain length is at most the number of classes, (n + 1)³. ✓

### 4b. Why two elements of the same class can't be related

**Claim:** if e₁ ≠ e₂ are in the same class, then ρ(e₁, e₂) is false.

**Step 1: a shuffle connects them.** Two strings with the same counts are rearrangements of each other. So some position-shuffle π satisfies π(e₁) = e₂.

**Example:** e₁ = 10⊥, e₂ = 01⊥. Swapping positions 1 and 2 gives π(10⊥) = 01⊥.

**Step 2: shuffles preserve ρ.** ρ only uses ⊆ and ⪯. Shuffling positions changes neither one: ⊆ is checked position by position, and ⪯ only counts ⊥'s. So:

> ρ(a, b) ⟹ ρ(π(a), π(b))

This is where it's essential that ρ is **atomic**. If ρ used the tree (NODE, POSLEAF), shuffling could break it, since the tree treats positions differently.

**Step 3: derive a contradiction.** Suppose ρ(e₁, e₂), that is, ρ(e₁, π(e₁)).

- Apply π repeatedly: ρ(π(e₁), π²(e₁)), ρ(π²(e₁), π³(e₁)), …
- By transitivity: ρ(e₁, π^k(e₁)) for every k ≥ 1.
- Shuffling repeatedly eventually returns to the start: π^k = identity for some k (for example k = n!).
- So ρ(e₁, e₁). That contradicts **irreflexivity**. ✓

**Example.** π swaps positions 1 and 2, so π² = identity.

- From ρ(10⊥, 01⊥), shuffling gives ρ(01⊥, 10⊥).
- Transitivity then gives ρ(10⊥, 10⊥). ✗ Impossible.

So no strict partial order built from ⊆ and ⪯ can relate 10⊥ and 01⊥. **Intuition:** ⊆ and ⪯ can't tell _which_ positions are which, so they can't prefer one rearrangement over another.

### 4c. With parameters

Parameters v̄ = (v₁, …, v_ℓ) do distinguish positions. **Example:** ρ₂ ignores feature 1 because the parameters are defined there.

So now only shuffles that **keep every parameter unchanged** are allowed. Such a shuffle can only move positions within the same "column pattern" of the parameters (as in Theorem 3).

**Refined classes.** Group positions by their parameter pattern (3^ℓ possible patterns). Within each group, count the 0's, 1's, and ⊥'s of the element. The same argument as before applies: two elements in the same refined class are connected by a parameter-fixing shuffle, so they can't be related.

**Example.** n = 3, with parameters v₁ = 0⊥⊥ and v₂ = 1⊥⊥ (marking feature 1).

- Position 1 has pattern (0, 1). Positions 2 and 3 have pattern (⊥, ⊥).
- 10⊥ and 01⊥ are now in **different** classes, since position 1 differs. So they _may_ be related.
- 1⊥0 and 10⊥ are in the **same** class: position 1 is 1 in both, and positions 2 and 3 contain one 0 and one ⊥. So they **can't** be related.

**Number of classes:** 3^ℓ groups, with 3 counts each, so at most (n + 1)^{3^{ℓ+1}}. ρ is fixed, so ℓ is a constant, and this is a **polynomial** in n. ✓

---

## 5. Putting it together

|Part|Number of oracle calls|
|---|---|
|Chain length (Lemma 22)|≤ p(n), polynomial|
|Per step: one "is there a better one?" question|1|
|Per step: building it (Section 3)|≤ 2n|
|**Total**|≤ p(n) · (2n + 1), **polynomial**|

All other work (checking φ and ρ) is polynomial. So **COMP(Ψ) ∈ FP^NP.** ∎

**What the output means.** The algorithm returns a **minimal** element with respect to ρ: nothing valid is strictly better. That is exactly the semantics of min[φ, ρ]. With ρ = "more ⊥'s," minimal means minimum SR. With ρ = ⊂, it means minimal SR.

---

## 6. The whole proof in one picture

```
start: any valid e₀                          (NP oracle + fix positions one at a time)
loop:  is there a valid x with ρ(x, eᵢ)?     (one NP question)
         yes → build it → eᵢ₊₁
         no  → output eᵢ   (nothing beats it = Ψ holds)

Why the loop is short (Lemma 22):
  classes = counts of 0/1/⊥ inside each parameter-pattern group
  same class ⇒ a shuffle π connects them
  π preserves ⊆, ⪯, and the parameters ⇒ π preserves ρ
  ρ(e, π e) ⇒ ρ(e, πᵏ e) ⇒ ρ(e, e)  ✗ irreflexive
  ⇒ each class appears at most once ⇒ chain ≤ (n+1)^{3^{ℓ+1}}
```

**Comparing with Theorem 7.** In Q-DT-FOIL, finding u needs an ∃u ∀w alternation, which is Σ₂-hard. In OPT-DT-FOIL, the "for all" is replaced by a **descent**: each step asks only an ∃ question, and Lemma 22 caps the number of steps.

---

## Issues in the Paper

### Serious

1. **Lemmas 17–19 are false.** With ⪯ available, formulas can compare exact sizes. For example, ψ_even = ∃x∃y (MaxComp(x, y) ∧ x ⪯ y ∧ y ⪯ x) holds in Bₙ iff n is even. So “large dimensions look alike” and “capping counts preserves truth” both fail.
2. **Theorem 3’s proof is broken** because it relies on Lemmas 17–19. The theorem itself is still true: track exact column-pattern counts and enumerate three-way splits, which takes (n + 1)^{const} time.
3. **Proposition 8’s double-exponential bound is unjustified,** since it also relies on Lemma 17. Decidability still holds via a translation to Presburger arithmetic and eventual periodicity, but the stated bound is not established.

### Gaps

4. **Theorem 1, wrong block sizes.** The proof uses blocks of size 2^k and 2^k + 1, but Lemma 12 needs ≥ 3^k. It should use 3^k and 3^k + 1.
5. **Theorem 1 / Lemma 12, composition skipped.** The “simple composition argument” ignores that the wf rule links the inside and outside pieces (aᵢ inside and āᵢ outside can’t both be chosen).
6. **Theorem 2, the formula φ_k is wrong as written.** The ∀ blocks use ∧ where they need →, so read literally the formula is false. It should be ∀yᵢ (MaxRel(xᵢ, yᵢ) → …).
7. **Theorem 6, Lemma 20 is stated without proof.**
8. **Theorem 7, COMP definition mismatch.** Section 5.1 defines COMP(ϕ) as “find all free variables,” but the proof treats c₀, …, c₃ as given inputs and computes only u.
9. **Theorem 7, POS(z) is used on a leaf.** A leaf’s partial instance usually has ⊥’s, so POS(z) is false. It should be POSLEAF(z).
10. **Proposition 9, “by definition” is too quick.** DT-FOIL ⊆ OPT-DT-FOIL needs the empty-order trick: φ ≡ min[φ, false].
11. **Proposition 9, second strictness has a variable-role gap.** “Equivalent” doesn’t force the OPT formula to compute the same variable u. A gap-free alternative: every OPT formula is in coNP, while ¬MinimumSR is NP-complete, so strictness holds unless NP = coNP.
12. **Theorem 10, witness construction is not explained.** It relies on the standard position-by-position self-reduction, which the paper omits.

### Minor

13. **Theorem 1:** e″₁ and e″₂ should keep block 1 (1ᴺ⊥ᴺ and 1ᴺ⊥ᴺ⁺¹), not block 2.
14. **Lemma 13, rule 2:** the justifications cite |Y_{U\Ū}| ≥ 3^{k+1}; they should cite |Y_{U∩Ū}|.
15. **Theorem 2:** Rel is described backwards. The formula says “every feature defined in y is defined in x.”
16. **Theorem 2:** Single is described as “at most one defined feature,” but the formula means exactly one.
17. **Theorem 6:** “e_{i,1}[j] = e_{i,1}[j] = 0” should read e_{i,1}[j] = e_{i,2}[j] = 0.
18. **Theorem 7:** BOUND doesn’t force u to be fully defined on x, because ⪯ points the other way. This is harmless, since Lemma 21 still holds.
19. **Theorem 7 / Lemma 21:** the disjuncts of a DNF are called “clauses”; they are terms.
20. **Theorem 10 / Lemma 22:** the class count is written (n + 1)^{3^ℓ+1}; it should be (n + 1)^{3^{ℓ+1}}. It’s polynomial either way.
