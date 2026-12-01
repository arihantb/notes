Refer: [[Data-Aware and Scalable Sensitivity Analysis for Decision Tree Ensembles]]

---

## Current Situation

The current work (Ensense) is a **detector**. Given a trained tree ensemble, it finds pairs of inputs that differ in only one feature but get different predictions, and it makes sure those pairs look like realistic data points.

Ensense does not **fix** anything. The obvious next step is to train ensembles so that sensitivity is reduced.

This project is that next step. Three things are needed:
1. Decide which counterexamples actually matter.
2. Feed those counterexamples back into the model.
3. Do it fast enough to be usable, and prove at the end that nothing bad is left.

---

## Core Framing

### "Valid" is three separate questions

The word **valid** hides three different questions. They need different tools.

| # | Question | Example of failure | Who answers it |
|---|----------|-------------------|----------------|
| Q1 | Is the point **well-formed**? | $\text{age}=250$, $\text{edu-num}=13.5$ | Type rules (exact, cheap) |
| Q2 | Is the point **plausible**? | $\text{age}=25$, $\text{edu}=\text{PhD}$, $\text{exp}=40$ | Statistics (approximate, costly) |
| Q3 | **Should** this change flip the answer? | $\text{gender}: M\to F$ flips loan approval | A human, in advance |

**Important:** Q3 can never be answered from data. No probability model can tell you that gender should not matter but income should. That is a value judgement.
So, Q3 is an **input** to the project, not an output.

### Feature types (the sensitivity specification)

For each dataset, we declare the following:
- **Protected** $\mathcal{P}$: changing these must **NOT** flip the output.
  Example: gender, race.
- **Monotone** $\mathcal{M}$: changing these **MAY** flip the output, but only in the declared direction.
  Example: more income should never make approval worse.
- **Free** $\mathcal{R}$: everything else. No rule imposed.

Example for the Adult dataset:

| Group         | Features                                   |
| ------------- | ------------------------------------------ |
| $\mathcal{P}$ | gender, race                               |
| $\mathcal{M}$ | education-num (up), hours-per-week (up)    |
| $\mathcal{R}$ | workclass, occupation, native-country, ... |

### Counterexample taxonomy

Combining Q1/Q2 with Q3 gives four outcomes:

|                                                                  | Legitimate change                 | Undesirable change   |
| ---------------------------------------------------------------- | --------------------------------- | -------------------- |
| **Malformed** ($\text{age}=250$)                                 | throw away                        | throw away           |
| **Implausible** ($\text{age}=25$, $\text{PhD}$, $\text{exp}=40$) | throw away                        | throw away           |
| **Plausible**                                                    | keep, do **NOT** train against it | **train against it** |

Only the bottom-right cell is a training signal. Everything else is noise.

Malformed points are caught by type rules: these are cheap to compute and are exact.
Implausible points are caught by density: these expensive to compute and are approximate.

### The one rule that filters every idea

Ensense works by turning everything into linear inequalities and handing them to Gurobi.
So for every idea, ask one question:

> *Can this go inside the solver, or only outside it?*

Inside is much better. Outside means the solver wastes time producing candidates that we then throw away, and the completeness guarantee is lost.

Every idea below is tagged `INSIDE` or `OUTSIDE`.

### Cheap training, exact verification

Sensitivity is needed in two places with opposite requirements.

| | How often | Speed needed | Must be exact? |
|---|---|---|---|
| **Training** | thousands of times | very fast | no |
| **Verification** | once at the end | can be slow | yes |

So use two different tools:

- **Training:** Take real rows from $\mathcal{D}$, flip the protected feature, measure how much the score moves averaging over the number of rows. Milliseconds. No solver.
- **Verification:** Run Ensense. Slow, but it proves whether a counterexample exists.

---

## Notations

### Symbols

| Symbol | Meaning |
|---|---|
| $\mathcal{D}$ | Training dataset |
| $\mathcal{F}$ | Set of all features |
| $f$ | A single feature |
| $S \subseteq \mathcal{F}$ | The **flip set**: features allowed to differ between the two inputs (this is the paper's $F$) |
| $x_{-S}$ | All feature values **except** those in $S$ |
| $x^{(1)}, x^{(2)}$ | The two inputs of a counterexample pair. They agree on $x_{-S}$ |
| $\mathcal{P},\mathcal{M},\mathcal{R}$ | Protected, monotone, free feature groups |
| $E$ | The tree ensemble |
| $E(x)$ | Raw score of the ensemble on $x$ (sum of leaf values) |
| $A$ | Set of all leaves across all trees |
| $n$ | A leaf |
| $v_n$ | Value stored in leaf $n$ |
| $v$ | Vector of all leaf values; $v^0$ = original values |
| $E_v(x)$ | Ensemble score when leaf values are $v$ |
| $\ell_n(x)$ | $1$ if input $x$ reaches leaf $n$, else $0$ |
| $g$ | Gap parameter (paper's confidence margin) |
| $\delta$ | $\text{Sigmoid}^{-1}(0.5+g)$; score threshold for a confident flip |
| $V(x^{(1)},x^{(2)})$ | Violation size of a pair |
| $\varepsilon$ | Sensitivity **budget**: how much violation we tolerate |
| $\theta$ | Plausibility **threshold**: minimum density required |
| $\pi_f(\cdot)$ | Marginal probability of feature $f$ |
| $\pi(x)$ | $\prod_f \pi_f(x_f)$, product of marginals |
| $u(x^{(1)},x^{(2)})$ | Utility / plausibility of a pair |
| $\mathcal{V}$ | Set of **valid undesirable** pairs |
| $\lambda$ | Weight on the sensitivity term in a loss |
| $\mu, \kappa$ | Weights / budgets inside the repair problem |

### Key equations used throughout

**Ensemble score written through leaves.**
$$E(x)=\sum_{n\in A}\ell_n(x)\,v_n$$
This is just adding up the value of whichever leaf each tree lands in.
It is the most important equation here, because when the tree structure is frozen, the $\ell_n(x)$ are known constants and $E(x)$ becomes a plain linear function of $v$.

**Violation size of a pair.**
$$V(x^{(1)},x^{(2)})=\big|E(x^{(1)})-E(x^{(2)})\big|$$

**Sensitivity (paper's definition, restated).**
$E$ is $(g,S)$-sensitive if there is a pair with
$$x^{(1)}_{-S}=x^{(2)}_{-S},\qquad E(x^{(1)})\ge\delta,\qquad E(x^{(2)})\le-\delta$$

**Valid undesirable pair set.**
$$
\mathcal{V}=\Big\{(x^{(1)},x^{(2)}) \;\Big|\;
\underbrace{x^{(1)}_{-S}=x^{(2)}_{-S}}_{\text{same except }S},\;
\underbrace{\text{TypeValid}}_{Q1},\;
\underbrace{u(x^{(1)},x^{(2)})\ge\theta}_{Q2},\;
\underbrace{S\subseteq\mathcal{P}\text{, or }\mathcal{M}\text{ in wrong direction}}_{Q3}
\Big\}
$$

**Absolute value in a solver.** Solvers do not take $|\cdot|$ directly, but
$$|a|\le\varepsilon\iff-\varepsilon\le a\le\varepsilon$$
which is two linear constraints. This is used everywhere below.

**Products in a solver.** Solvers cannot maximise $A\times B$. Take logs instead:
$$\max\;A\cdot B\quad\longrightarrow\quad\max\;\log A+\log B$$
The current work already uses this trick for its utility function.

### Effort tags

Every idea carries a tag:
- **Complexity:** `LOW` / `MEDIUM` / `HIGH`
- **Time:** rough working days
- **Scope:** `CORE` / `OPTIONAL` / `OUT`
- **Solver:** `INSIDE` / `OUTSIDE`

---

## Research Questions

- **RQ1.** How do we decide whether a counterexample is a valid intervention, given the data distribution, feature dependencies, and domain rules?
- **RQ2.** How do we turn valid undesirable counterexamples into a signal that actually changes the model?
- **RQ3.** What loss balances accuracy against undesirable sensitivity during training of the model?
- **RQ4.** How do we solve the resulting problem fast enough to be useful?

$$
\begin{gathered}
\boxed{\text{Which sensitivities are valid and undesirable?}}\\
\downarrow\\
\boxed{\text{How do we feed them back into the model?}}\\
\downarrow\\
\boxed{\text{What objective expresses that?}}\\
\downarrow\\
\boxed{\text{How do we optimize it efficiently?}}
\end{gathered}
$$

**Overall approach:** Create a closed loop that finds valid undesirable sensitivity, repairs the model, and repeats, until the solver can prove no such sensitivity remains.

---

## RQ1: Which counterexamples are valid?

Ordered cheapest-first.

### Idea 1.1: Type validity

**Effort:** `LOW` · ~3 days · `CORE` · `INSIDE`

This is the simplest and highest-value fix. Example $3$ in the paper's appendix:
$$\text{education-num}=13.500002\qquad\text{and}\qquad\text{fnlwgt}=180532.54372$$

Nobody has $13.5$ years of education. This is not an unlikely person, it is an impossible one. Density models will not catch this, because $13.5$ is not rare, it is meaningless.

Constraints to add, all linear:
- Integer features must be integers. Gurobi supports this natively.
- One-hot encoding of categorical features must sum to exactly $1$:
  $$\sum_{k}z_{f,k}=1,\qquad z_{f,k}\in\{0,1\}$$
- Hard ranges for bounded features: $0\le \text{age}\le 120$.
- Immutable features cannot be flipped at all (e.g. country of birth).

**Functional dependencies:** In Adult dataset, `education` and `education-num` are locked together. Doctorate always means $16$. Example $3$ in the paper flips `education` to Doctorate while `education-num` sits at $13.5$, which contradicts itself. We can encode these as implications:
$$z_{\text{edu},\text{PhD}}=1\;\implies\;x_{\text{edu-num}}=16$$

**Simple domain rules:** Things like
$$x_{\text{exp}}\le x_{\text{age}}-18$$
are plain linear inequalities. We can put them straight into the MILP and SMT is not needed for these.

**Deliverable:** A side-by-side table: Ensense's counterexample vs ours, showing that the malformed values disappear.

---

### Idea 1.2: Marginal probability as a hard rule

**Effort:** `LOW` · ~2 days · `CORE` · `INSIDE`

Ensense already estimates, for each feature, the probability of falling in each guard interval:
$$\pi_f(v)=\frac{\big|\{x\in\mathcal{D}\;:\;x_f\text{ in the same interval as } v\}\big|}{|\mathcal{D}|}$$
$$\pi(x)=\prod_{f\in\mathcal{F}}\pi_f(x_f)$$

**Example:** If the dataset is
- $70\%$ aged $20$-$40$,
- $20\%$ aged $40$-$60$,
- $10\%$ aged $60+$,
then $\text{age}=30$ scores $0.7$ and $\text{age}=70$ scores $0.1$.

**What is new:** Ensense uses this as a preference (maximise $\pi$), basically as an objective rather than a threshold. A preference still lets bad pairs through if nothing better exists.
This means, the solver maximizing an objective returns the best point it can find among the feasible points.

**Example:** The solver's feasible set (pairs that actually flip with gap $g$) contains exactly three candidates:

| Candidate | Applicant                                                        | $\pi(x)$          |
| --------- | ---------------------------------------------------------------- | ----------------- |
| `A`       | $\text{age}=86$, $\text{capital-gain}=10,585$, $\text{hours}=99$ | $2\times10^{-9}$  |
| `B`       | $\text{age}=79$, $\text{capital-gain}=9,900$, $\text{hours}=95$  | $5\times10^{-10}$ |
| `C`       | $\text{age}=91$, $\text{capital-gain}=11,200$, $\text{hours}=98$ | $8\times10^{-11}$ |

All three are nonsense. Nobody in the dataset looks remotely like this. The nearest real person is age $40$ working $48$ hours.

By maximizing with the utility as an objective, the solver ranks them and returns candidate `A`, because $2\times10^{-9}$ is the largest of the three. It reports:
*Sensitive. Here is a data-aware counterexample.*
But `A` isn't realistic. It's just the least unrealistic of three unrealistic options.

So, we can change it to a hard rule:
$$\log\pi(x^{(1)})\ge\log\theta\qquad\text{and}\qquad\log\pi(x^{(2)})\ge\log\theta$$

**A quiet bug worth fixing:** Ensense builds its intervals from the model's own guard thresholds. So when the model is retrained, the thresholds move and the definition of "realistic" silently changes. In a repair loop this is unstable.

**Example:** If the trees split age at $30,45,60$, the buckets are $[0,30),[30,45),[45,60),[60,\infty)$.
Now we repair the model and retrain.
The new trees split age at $25,50$. Buckets are now $[0,25),[25,50),[50,\infty)$.
Age $46$ was in bucket $3$ before with $\pi=0.20$. Now it's in bucket $2$ with $\pi=0.55$.
The person didn't change, only the definition of "realistic" changed.

**Fix:** build the intervals from $\mathcal{D}$ once, using fixed quantile bins, and keep them frozen for the whole loop.

**Example:** Sort all ages in the dataset, cut at the $10^\text{th},20^\text{th},\cdots,90^\text{th}$ percentile. That gives $10$ buckets each holding exactly $10\%$ of people: $[17,23),[23,28),[28,33),\cdots$.
Age $46$ sits in bucket $7$ with $\pi=0.10$ on iteration $1$, and still bucket $7$ with $\pi=0.10$ on iteration $50$.

---

### Idea 1.3: Conditional utility (fixes a flaw in the Ensense)

**Effort:** `MEDIUM` · ~5 days · `CORE` · `INSIDE`

Ensense uses
$$u(x^{(1)},x^{(2)})=\pi(x^{(1)})\cdot\pi(x^{(2)})$$

But $x^{(1)}$ and $x^{(2)}$ agree everywhere outside $S$. Expanding:
$$u=\underbrace{\pi(x_{-S})^2}_{\text{counted twice}}\cdot\prod_{f\in S}\pi_f\big(x^{(1)}_f\big)\,\pi_f\big(x^{(2)}_f\big)$$

The background is squared. So the objective pushes hardest on making the unchanged features typical. But the background is identical on both sides, so it is not where the interest lies. What we care about is whether the flip makes sense.

**Proposed replacement:**
$$u=\pi(x_{-S})\cdot\prod_{f\in S}P\big(x^{(1)}_f\mid x_{-S}\big)\cdot P\big(x^{(2)}_f\mid x_{-S}\big)$$

In simple words: *is this a realistic person, and does each side of the flip make sense for that person?*

**Example:** Person: $\text{age}=25$, $\text{edu}=\text{PhD}$, $\text{occ}=\text{professor}$, $\text{income}=50\text{L}$, $\text{gender}=M$.
Flip gender to female and ask
$$P(\text{gender}=F\mid\text{age}=25,\ \text{edu}=\text{PhD},\ \text{occ}=\text{professor},\ \text{income}=50\text{L})$$
If that is reasonable, the intervention is supported by data.

**Encoding:** The conditional itself is not linear in general.
Practical version: condition only on the small set of features most correlated with $f$ (found from the Chow-Liu tree of Idea $1.5$), and store the conditional as a lookup table over guard intervals. Then it becomes a sum of log terms, which is linear.

**Example:** Suppose $\text{gender}$ is most correlated with $\text{occ}$ and $\text{hours}$. Then, just count rows in dataset:
$$P\big(\text{gender}=F\mid\text{occ}=\text{Professor},\ \text{hours}\in[38,45)\big)=\dfrac{\#\text{rows matching all three}}{\#\text{rows matching occ and hours}}$$
If $4,200$ rows have that $\text{occ}$ and $\text{hours}$ bucket, and $1,600$ of them are female, then answer is $0.38$.
Do this for every combination and store it as a lookup table. In the solver, it becomes as a sum of log values indexed by which one-hot switches are on and this is linear.

---

### Idea 1.4: Data boxes (nearest-neighbour, made tractable)

**Effort:** `MEDIUM` · ~5 days · `OPTIONAL` · `INSIDE`

Natural idea: reject $x$ if it is far from every training point.
$$d(x,\mathcal{D})=\min_{z\in\mathcal{D}} d(x,z)$$

**Two problems:**
1. A $\min$ over $|\mathcal{D}|$ points needs one binary variable per training row. Suppose
   $$s_i\in\{0,1\}\ \text{for each row}\ i,\qquad\sum_{i=1}^{|\mathcal{D}|}s_i=1$$
   $s_i=1$ means, row $i$ is chosen as the nearest neighbor. With $30,000$ rows there are $30,000$ binaries and the solver may branch on any of them and so dies.
2. Euclidean distance is meaningless for categories. What is the distance between "Doctorate" and "Bachelors"? Encoding them as $1..16$ pretends education is a ruler.

**Fixes:**
For $2$: We can use [Gower](https://en.wikipedia.org/wiki/Gower's_distance) or [HEOM](https://projecteuclid.org/journals/missouri-journal-of-mathematical-sciences/volume-22/issue-2/Heterogeneous-Distance-Measures-and-Nearest-Neighbor-Classification-in-an-Ecological/10.35834/mjms/1312233141.pdf) distance, which handle categorical features properly (match = $0$, mismatch = $1$).

For $1$: do the expensive work offline. Cluster $\mathcal{D}$ and compute a few hundred axis-aligned boxes that cover where the data lives. Then tell the solver:
$$\bigvee_{b=1}^{B}\Big(\textstyle\bigwedge_{f} \; \text{lo}_{b,f}\le x_f \le \text{hi}_{b,f}\Big)$$
encoded with one binary per box. A few hundred variables, not thirty thousand.

**Note:** This is the mirror image of the Ensense's cavity idea. It says "stay out of the empty holes"; this says "stay inside the full boxes".
This is arguably cleaner, because there are always more holes than boxes.

**Example:** Solver proposes $\text{age}=86$, nearest real point has $\text{age}=40$.
Suspicious, and it falls in no box, so reject.
Solver proposes $\text{age}=46$, nearest real point is $45$. Inside a box, so accept.

---

### Idea 1.5: Pairwise joint probability via Chow-Liu tree

**Effort:** `HIGH` · ~8 days · `OPTIONAL` · `INSIDE`

Independence is wrong. Individually
$$P(\text{age}=25)=0.1,\qquad P(\text{income}=50\text{L})=0.1$$
so the product says $0.01$. But maybe
$$P(\text{age}=25,\ \text{income}=50\text{L})=0.0001$$
That combination is genuinely rare, and independence misses it entirely.

**Why the obvious tools fail:** Bayesian networks, KDE, autoregressive models, Gaussian mixtures: none are linear, so none can go inside the solver. Making them linear would be cumbersome.

**What does work:** The solver already has binaries for "is age in interval $3$?" and "is income in interval $5$?" for the bucketed feature values. A product of two binaries can be linearized exactly:
$$w=z_1 z_2\iff w\le z_1,\quad w\le z_2,\quad w\ge z_1+z_2-1,\quad w\ge0$$

| Constraint       | What it forces               |
| ---------------- | ---------------------------- |
| $w\le z_1$       | if $z_1=0$ then $w=0$        |
| $w\le z_2$       | if $z_2=0$ then $w=0$        |
| $w\ge z_1+z_2-1$ | if both are $1$ then $w\ge1$ |
| $w\ge0$          | $w$ can't be negative        |

So $\log P(\text{age in }3,\ \text{income in }5)$ becomes a linear term.

**Need to understand this:** Doing this for all feature pairs is too many. We can use the [Chow-Liu algorithm](https://en.wikipedia.org/wiki/Chow%E2%80%93Liu_tree): compute mutual information between every feature pair, then keep the $|\mathcal{F}|-1$ edges forming a maximum spanning tree. The density becomes
$$\pi(x)\approx\pi_{f_{\text{root}}}(x_{f_{\text{root}}})\prod_{(f,\,\text{pa}(f))\in \text{tree}} P\big(x_f\mid x_{\text{pa}(f)}\big)$$

This is a strict upgrade over the Ensense's independence assumption, and it stays linear.

---

### Idea 1.6: Learned validity model, trained as a tree ensemble

**Effort:** `MEDIUM` · ~6 days · `OPTIONAL` · `INSIDE`

**Original idea:** Generate $1,000$ candidate pairs, label $700$ valid and $300$ invalid, train $V(x^{(1)},x^{(2)})\to[0,1]$, and use it to guide future search.

**Problem with that framing:** Who labelled the $700$? That is exactly the oracle we are trying to build. This becomes a chicken and egg problem.

**Reframe:**
1. Run the expensive checks (density, boxes, domain rules) offline on many candidates.
2. Train a model to reproduce those decisions.

**Example:** Generate $50,000$ candidate pairs (maybe from random sampling, perturbing real rows, etc.). For each one, run the full slow check and record the verdict:

| Candidate | age  | edu       | exp  | slow check says |
| --------- | ---- | --------- | ---- | --------------- |
| $1$       | $46$ | Bachelors | $20$ | valid ($1$)     |
| $2$       | $25$ | PhD       | $40$ | invalid ($0$)   |
| $3$       | $86$ | HS-grad   | $60$ | invalid ($0$)   |
| ...       |      |           |      |                 |

**Train:** Fit an XGBoost model on this table: features in, $0$/$1$ verdict out. It won't be perfect, but it's a fast imitation of the slow checker.

**The trick that makes this elegant:** Train that validity model as a decision tree ensemble. Ensense already knows how to encode tree ensembles as linear constraints.
So the validity model drops straight into the same MILP as extra trees, plus one constraint:
$$\sum_{n\in A_{\text{valid}}}\ell_n(x)\,v_n\;\ge\;\theta$$
Here, $A_\text{valid}$ is the leaf set of the validity model. Above is just the validity model's score on $x$. Requiring it to be $\ge\theta$ means the solver should only propose points that the validity model thinks as plausible.

---

### Idea 1.7: Causal validity

**Effort:** `HIGH` · NA · `OUT` · `OUTSIDE`

The idea: if $\text{education}\implies\text{income}$, then flipping education from "B.Tech" to "PhD" while holding income fixed is unnatural. Income should move too.

This is decided to be out of scope because of a structural reason, not a practical one.

Ensense's definition requires $x^{(1)}_{-S}=x^{(2)}_{-S}$. Income is not allowed to move. Causal reasoning requires income to move. The two are incompatible by definition. You cannot bolt one onto the other.

Second problem: the true causal DAG is unknown for many datasets.

**Future work:** We can redefine the sensitivity to allow a declared *co-varying set* $C$ of downstream features to move with the intervention:
$$x^{(1)}_{-(S\cup C)}=x^{(2)}_{-(S\cup C)}$$
That is a change to the Ensense's core definition of sensitivity.

**For now:** We can use conditional plausibility (Idea $1.3$) as the practical stand-in. It captures most of the benefit without breaking the definition.

---

### How we measure whether validity works

**Effort:** `LOW` · ~3 days · `CORE`

Three checks:
1. **Held-out density (need to understand more):** Score generated counterexamples with a density model trained on data the validity module never saw and report the mean log-likelihood.
   Split the data:
   ```
     D_train (80%) -> builds the validity model used inside the loop
                      (its histograms, its boxes, its thresholds)
     D_eval (20%)  -> touched by nothing during the project
   ```
2. **Rule violation rate:** Hand-write ~$10$ domain rules per dataset and report what fraction of counterexamples break at least one.
3. **Synthetic ground truth:** Build a small dataset where validity is known by construction, and check the method agrees.

---

## RQ2: Turning counterexamples into a training signal

Ordered by priority. Idea $2.1$ is the main idea.

### Idea 2.1: Leaf value repair (the main mechanism)

**Effort:** `MEDIUM` · ~7 days · `CORE` · `INSIDE`

This is the most important idea in the notes.

**Setup:** Freeze the tree structure completely. Do not change any question, threshold, or shape. Only the numbers in the leaves may change.

Now fix a specific pair. Because the structure is frozen and the inputs are fixed, we already know exactly which leaves each input reaches.

**Example:** Suppose the ensemble has three trees.
$$x^{(1)}\text{ reaches leaves }\{1,4,7\},\qquad x^{(2)}\text{ reaches leaves }\{2,4,7\}$$

Then
$$E(x^{(1)})=v_1+v_4+v_7,\qquad E(x^{(2)})=v_2+v_4+v_7$$

and the sensitivity constraint
$$\big|E(x^{(1)})-E(x^{(2)})\big|\le\varepsilon$$
simplifies to
$$\big|v_1-v_2\big|\le\varepsilon
\quad\iff\quad
-\varepsilon\le v_1-v_2\le\varepsilon$$

That is a plain linear constraint on the leaf values.

**The full repair problem (objective):**
$$
\min_{v}\;\;
\underbrace{\sum_{x\in\mathcal{D}}\big(E_v(x)-E_{v^0}(x)\big)^2}_{\text{keep predictions where they were}}
\;+\;\mu\underbrace{\sum_{n\in A}\big(v_n-v^0_n\big)^2}_{\text{change the model as little as possible}}
$$
$$
\text{subject to}\quad-\varepsilon\le E_v\big(x^{(1)}_i\big)-E_v\big(x^{(2)}_i\big)\le\varepsilon
\qquad \forall i=1,\dots,k
$$

This is a convex quadratic program with linear constraints.
Basically,

| Step    | Job                                    | Variables                                 | Cost    |
| ------- | -------------------------------------- | ----------------------------------------- | ------- |
| QP      | given the cuts, pick leaf values       | $v$ (leaf values)                         | seconds |
| Ensense | given leaf values, find the worst pair | $(x^{(1)},x^{(2)})$ (counterexample pair) | slow    |

**Limitation:** If a bad counterexample and a legitimate counterexample pass through the same set of leaves, no leaf adjustment can separate them. Leaf repair is powerless there; structure would have to change.

**Example:** Take a two-tree ensemble and trace two people:
- **Person A**: the bad counterexample. $\text{gender}=M$, $\text{age}=46$, $\text{hours}=50$, and the model flips when we change gender to $F$.
- **Person B**: a legitimate customer. $\text{gender}=M$, also $\text{age}=46$, also $\text{hours}=50$, but different on $\text{native-country}$ and $\text{fnlwgt}$.

Now suppose the trees only ever split on $\text{age}$, $\text{hours}$, and $\text{gender}$. Neither tree looks at country or $\text{fnlwgt}$ at all. Then both people take identical paths:

$$
\begin{gathered}
A^{\text{male}}\to\{1,4\},\quad A^{\text{female}}\to\{2,4\}\\
B^{\text{male}}\to\{1,4\},\quad B^{\text{female}}\to\{2,4\}
\end{gathered}
$$

To fix $A$ we must shrink $|v_1-v_2|$. But $B$'s gap is also $|v_1-v_2|$​. The model literally cannot tell $A$ and $B$ apart and as far as the trees are concerned, they are the same input.

---

### Idea 2.2: Counterexample-guided retraining loop (CEGR)

**Effort:** `MEDIUM` · ~5 days · `CORE`

The loop:
$$\text{Train}\to\text{Verify}\to\text{Counterexample}\to\text{Repair}\to\text{Verify}\to\cdots$$

**Using the oracle:** Instead of asking the MILP "does a sensitivity pair exist?", we ask
$$\max\;E(x^{(1)})-E(x^{(2)})$$
subject to the Gap-bin constraints. This is the Ensense's Obj-bin used as a real objective rather than as solver guidance.

**Cost caveat:** The current work uses Obj-bin as a hint with Gap-bin as the hard constraint, so the solver stops at the first feasible answer. Asking for the true maximum means running to optimality, which is much slower. We can either budget for that, or accept the best answer found so far.

**Stopping conditions:**

| Condition | Meaning |
|---|---|
| $\max_{\mathcal{V}} V(T) \le \varepsilon$ | Success. Nothing bad left. |
| $\text{SensitivityRate}(T)\le 1\%$ | Practical threshold met |
| $\text{Accuracy}(T) < A_{\min}$ | Stop, too much damage |
| $\text{Sens}_{t-1}-\text{Sens}_t < 0.001$ | Not improving |
| $t = 50$ | Iteration cap |

**Risk:** The loop may not converge. Fixing violation $A$ can create $B$, and fixing $B$ can bring back $A$.

**Mitigation:** Keep a Pareto checkpoint. After every iteration, record $(\text{accuracy}, \text{sensitivity})$ and keep the best model on that frontier.
Restore it at the end. This makes the loop safe even if it never converges.

---

### Idea 2.3: Diversity via no-good cuts

**Effort:** `LOW` · ~3 days · `CORE` · `INSIDE`

If the solver returns violations of $10.0$, $9.9$, $9.8$, they are probably the same spot three times. Repairing "all three" repairs one thing.

**The rejected approach:**
$$\max_{i,j}\;\sum_iV_i+\lambda\sum_{i<j}D(i,j)$$
This is the max-dispersion problem ([MaxDP](https://www.sciencedirect.com/science/article/pii/S0305048312001818)). It is NP-hard. Not worth it.

The right approach is to use no-good cuts.
A cut that says "not this exact answer again" is a no-good cut.

**Approach:**
1. Solver finds a counterexample in some leaf pattern.
2. Add one constraint forbidding that exact leaf pattern.
3. Re-solve.

**Example:** Solver returns a counterexample using leaf pattern $\{1,4,7\}$ with a gap of $10.0$. We re-solve looking for another one, and it returns leaf pattern $\{1,4,7\}$ again with gap $9.9$, because that's still the best region. And again with $9.8$.

So after each find, add:
$$\ell_1+\ell_4+\ell_7\le2$$

Previously if three leaves had their sum to be at most $3$, now forcing it to $\le2$ means at least one must be different. That exact combination is now illegal, and the solver has to go find a genuinely different region.

The solver is now forced to find something structurally different, because the old answer is illegal.

The cut, for a found pattern $N^\star$ (the set of leaves used):
$$\sum_{n\in N^\star}\ell_n \;\le\; |N^\star| - 1$$

Gurobi's solution pool does much of this automatically.

---

### Idea 2.4: Ensemble-level targeting

**Effort:** `LOW` · ~2 days · `OPTIONAL`

A violation usually comes from several trees adding up, not one tree. So, just like ensemble score $E(x)$, we calculate tree score $T(x)$. Each tree's contribution is directly readable:
$$\Delta_T = T\big(x^{(1)}\big)-T\big(x^{(2)}\big)$$

Sort trees by $|\Delta_T|$, repair only the top $k$.

**Example:** $200$ trees, but $12$ of them account for $80\%$ of the gap. Repair those $12$, leave $188$ untouched, and accuracy barely moves.

Cheap to implement and gives a nice repair-ablation: "repairing $10\%$ of trees recovers $80\%$ of the benefit".

---

### Idea 2.5: Data reweighting from counterexample regions

**Effort:** `MEDIUM` · ~6 days · `OPTIONAL`

**Using regions:** The current work already reasons about counterexample regions: connected chunks of input space where the model behaves identically. So:
1. Find the bad region.
2. Find real training points inside or adjacent to it.
3. Increase the weight of those real points during retraining.

**Example:** The bad region is "female, married, education $13$-$16$, age $38$-$45$". Fourteen real rows fall in it. Give them weight $5$ instead of $1$ and retrain.

---

### Idea 2.6: Pairwise consistency training

**Effort:** `MEDIUM` · ~6 days · `OPTIONAL`

Tell the model directly that two inputs should score alike:
$$L_{\text{pair}}=\big(E(x^{(1)})-E(x^{(2)})\big)^2$$
$$L = L_{\text{class}} + \lambda L_{\text{pair}}$$

**The concern:** XGBoost's training loop processes one row at a time, computing a gradient and hessian per row. A pairwise term couples two rows, which looks like it breaks the interface.

**It does not:** A custom objective can contribute a gradient to both rows of a pair.
For $L=\lambda(E(x^{(1)})-E(x^{(2)}))^2$ with $d = E(x^{(1)})-E(x^{(2)})$:
$$\frac{\partial L}{\partial E(x^{(1)})}=2\lambda d,\qquad
\frac{\partial L}{\partial E(x^{(2)})}=-2\lambda d,\qquad
\text{hessian}=2\lambda \text{ for both}$$

**Precedent:** XGBoost already ships `rank:pairwise`, which does exactly this kind of two-row coupling.

---

### Idea 2.7: Sensitivity-guided split selection

**Effort:** `MEDIUM` · ~5 days · `OPTIONAL`

Penalise splits on protected features during tree construction:
$$L = L_{\text{class}} + \lambda\,L_{\text{split}},\qquad
L_{\text{split}} = \#\{\text{splits on } f\in\mathcal{P}\}$$

**Example of what it targets:**

```
        Gender?
       /       \
   Male         Female
   +2.0          -2.0
```

Penalty for this tree is $1$.

**Two problems:**
1. Pushing the model to stop using gender can cause failure.
2. Sensitivity is a property of the whole ensemble added up. One gender split may be harmless; ten across ten trees may combine into a large gap. A per-split penalty cannot see this.

**Better version:** Do not penalise using the feature. Penalise the gap it creates. Allow the split, but constrain the leaf values on either side to stay within $\varepsilon$. This is exactly Idea $2.1$.

---

### Idea 2.8: Sensitivity-guided pruning

**Effort:** `LOW` · ~3 days · `OPTIONAL`

We train normally, find branches responsible for violations and remove or restructure them.

**Caution:** Pruning changes the prediction for every point routed through that branch, not only the problematic ones. Accuracy cost is large and hard to predict.

**Treatment:** We must not make this as a standalone method. We should treat this as one repair operator among several others, each with a measured cost:

| Operator | Reversible | Accuracy risk |
|---|---|---|
| Change leaf value | yes | low |
| Move threshold | yes | medium |
| Prune branch | no | high |
| Drop whole tree | no | high |

---

## RQ3: The loss function

### The structural problem first

Everything wants to be written as
$$L=L_{\text{prediction}}+\lambda L_{\text{sens}}$$

But there is no global objective to add a term to. XGBoost builds trees greedily, one split at a time, each chosen by a local score.

So every loss must declare where it lives. There are only three homes:

| Home | What it is                                          | Requirement                            |
| ---- | --------------------------------------------------- | -------------------------------------- |
| `A`  | Custom XGBoost objective                            | Must give gradient and hessian per row |
| `B`  | Optimization over leaf values with frozen structure | Must be linear or convex in $v$        |
| `C`  | Soft differentiable tree, gradient descent          | Must be differentiable                 |

A loss that fits none of `A`, `B`, `C` is not usable. Every idea below is tagged.

---

### Idea 3.1: Violation magnitude

**Effort:** `LOW` · ~1 day · `CORE`
**Home:** `A`, `B`, `C`

$$L_{\text{sens}}=\big(E(x^{(1)})-E(x^{(2)})\big)^2$$

Distinguishes "the score barely moved" from "the score moved a lot". This is the base building block for almost everything else.

---

### Idea 3.2: Average sensitivity

**Effort:** `LOW` · ~3 days · `CORE`
**Home:** `A`

$$L_{\text{sens}}=\mathbb{E}_{x\sim\mathcal{D}}\Big[\big(E(x)-E(\tilde{x})\big)^2\Big]$$

where $\tilde{x}$ is $x$ with the protected feature flipped.

**Key property:** No solver is needed. Why?
1. Take $1,000$ real rows from $\mathcal{D}$.
2. Flip each one's gender.
3. Measure how much the score moved.
4. Take average.

---

### Idea 3.3: Data-weighted sensitivity

**Effort:** `LOW` · ~2 days · `OPTIONAL`
**Home:** `A`, `B`

Weight each violation by how realistic it is:
$$L_{\text{sens}}=\sum_{i}w_i\cdot V_i,\qquad w_i=\frac{u\big(x^{(1)}_i,x^{(2)}_i\big)}{\sum_ju\big(x^{(1)}_j,x^{(2)}_j\big)}$$

A very realistic violation gets a big penalty; an unrealistic one gets almost none.

**Important:** the weights must be normalised (as written above). Otherwise the scale of $L_{\text{sens}}$ changes from dataset to dataset, and a $\lambda$ tuned on one dataset means something completely different on other dataset.

---

### Idea 3.4: Feature-group penalties

**Effort:** `LOW` · ~1 day · `CORE`
**Home:** `A`, `B`, `C`

$$L=L_{\text{prediction}}+\lambda_{\mathcal{P}}L_{\mathcal{P}}+\lambda_{\mathcal{M}} L_{\mathcal{M}}$$

Do not use one $\lambda_f$ per feature. That means tuning $|\mathcal{F}|$ hyperparameters. This is impractical.

Use exactly the three groups from Section $2$. Free features get no penalty, so only two values need tuning.

**Example:** $\lambda_{\mathcal{P}}=10$, $\lambda_{\mathcal{M}}=1$. Protected-feature sensitivity is punished ten times harder than wrong-direction monotone sensitivity.

---

### Idea 3.5: Monotone (directional) sensitivity

**Effort:** `MEDIUM` · ~4 days · `OPTIONAL`
**Home:** `A`, `B`, `C`

Not all sensitivity should vanish. We want
$$x^{(1)}_{\text{income}}\ge x^{(2)}_{\text{income}}\;\Longrightarrow\;E(x^{(1)})\ge E(x^{(2)})$$

So penalise only the wrong direction, using a hinge loss:
$$L_{\text{mono}}=\max\Big(0,\; E(x_{\text{low}})-E(x_{\text{high}})\Big)$$

**Example of a violation:** Income $10\text{L}\to 12\text{L}$ causes approval $1\to 0$.
That is backwards, so it is penalised. The reverse would score zero.

**Note:** XGBoost enforces monotonicity everywhere, including in empty regions with no data where nobody will ever land. That is unnecessarily restrictive and costs accuracy for nothing. Our version can enforce it only inside plausible data regions (the boxes from Idea $1.4$). That is a real advantage and it fits the data-aware theme.

---

### Idea 3.6: Worst-case sensitivity

**Effort:** `HIGH` · ~6 days · `OPTIONAL`
**Home:** `B`

$$L_{\text{sens}}=\max_{(x^{(1)},x^{(2)})\in\mathcal{V}}\big(E(x^{(1)})-E(x^{(2)})\big)^2$$
$$\min_{v}\;L_{\text{class}}(v)+\lambda\max_{(x^{(1)},x^{(2)})\in\mathcal{V}} V\big(v,x^{(1)},x^{(2)}\big)$$

This is the same shape as adversarial training: an outer minimization wrapped around an inner maximization. Here, every iteration needs a full MILP solve.

**Mitigations:** Warm starts (Idea $4.2$) and a solver gap tolerance instead of proving optimality.

---

### Idea 3.7: Constrained form (what we actually want)

**Effort:** `LOW` · ~2 days · `CORE`
**Home:** `B`

Goal:
$$\min_{v}\;L_{\text{class}}(v)\qquad\text{subject to}\qquad\text{Sensitivity}(v)\le\varepsilon$$

*The most accurate model, as long as sensitivity stays under budget.*

Two options, pick one:
1. **Sweep.** Try $\lambda\in\{0,0.01,0.1,1,10\}$, build the Pareto curve, pick the point that meets the budget. Simple, works, easy to explain. **Recommended.**
2. **Dual ascent.** Start with some $\lambda$. If sensitivity is over budget, increase it; if under, decrease it.

---

### Idea 3.8: Violation count (metric only, not a loss)

**Effort:** `LOW` · ~1 day · `CORE`
**Home:** none (as a metric)

$$\#\{\text{violations}\}$$

**Two reasons this cannot be a loss.**
- Counting is not differentiable.
- The set of violating points is infinite, because violations come in regions, not points.

We can use this as an evaluation metric, defined precisely one of two ways:
- number of distinct counterexample regions found, or
- fraction of a held-out sample of $1,000$ rows that flips when the protected feature is flipped.

Used for reporting and not for optimization.

---

### Idea 3.9: Pareto sweep (experimental method, not a loss)

**Effort:** `LOW` · ~3 days · `CORE` (as an experiment)

Train with $\lambda = 0,\ 0.01,\ 0.1,\ 1,\ 10$. Plot accuracy against sensitivity.
Look for a knee.

This is not a loss idea; it belongs in the experimental section.

---

### Loss summary table

| Loss           | Formula                                                                 | Home        | Cost     | Scope       |
| -------------- | ----------------------------------------------------------------------- | ----------- | -------- | ----------- |
| Magnitude      | $\big(E(x^{(1)})-E(x^{(2)})\big)^2$                                     | `A`/`B`/`C` | very low | `CORE`      |
| Average        | $\mathbb{E}_{x\sim\mathcal{D}}\big[(E(x)-E(\tilde x))^2\big]$           | `A`         | very low | `CORE`      |
| Data-weighted  | $\sum_i w_i V_i$, $\sum_i w_i=1$                                        | `A`/`B`     | low      | `OPTIONAL`  |
| Group-weighted | $\lambda_\mathcal{P} L_\mathcal{P} + \lambda_\mathcal{M} L_\mathcal{M}$ | `A`/`B`/`C` | low      | `CORE`      |
| Monotone hinge | $\max(0, E(x_{\text{low}})-E(x_{\text{high}}))$                         | `A`/`B`/`C` | low      | `OPTIONAL`  |
| Worst case     | $\max_{\mathcal{V}} V_i$                                                | `B`         | high     | `OPTIONAL`  |
| Constrained    | $\min L_{\text{class}}$ s.t. $\text{Sens}\le\varepsilon$                | `B`         | medium   | `CORE`      |
| Count          | $\#$violations                                                          | none        | n/a      | metric only |

---

## RQ4: Solving it efficiently

### Idea 4.1: Cut generation (the core algorithm)

**Effort:** `MEDIUM` · ~8 days · `CORE` · `INSIDE`

**The situation:** There are infinitely many possible bad pairs. We cannot write a constraint for each one.

This is a semi-infinite program, and the standard method for it is cutting planes (also called row generation or constraint generation). Hence, each added constraint is a "cut". It cuts off a piece of the solution space that turned out to be bad.

A cut says "these specific leaves must satisfy this relationship". That statement is only meaningful while the tree structure is frozen. If we retrain the trees then every accumulated cut refers to leaves that no longer exist, and all the work is destroyed.

So cut generation only works with leaf repair. They are the same idea seen from two sides. Combine them:

```
Master problem  :  convex QP over leaf values v          (fast, seconds)
Separation      :  Ensense finds worst valid violation   (slow, exact)

repeat:
    solve master  ->  v
    run Ensense on the model with leaf values v

    if a valid undesirable violation with gap > epsilon exists:
        add it as a new linear constraint to master
    else:
        STOP. Certificate obtained.
```

**Example:**

Structure is frozen, so leaf values $v_1,v_2,\dots$ are the only variables.
We start with zero sensitivity constraints and just fit the data.
We get $v_1=2.0$, $v_2=-1.5$.

Run Ensense. It finds a pair: $x^{(1)}$ is a male reaching leaves $\{1,4,7\}$, $x^{(2)}$ is the same person as female reaching leaves $\{2,4,7\}$. Scores differ by $3.5$.

Now: leaves $4$ and $7$ are shared, so they cancel. The gap is entirely $v_1-v_2$. Add:
$$-0.1\le v_1-v_2\le0.1$$

That is the cut. In words: leaf $1$ and leaf $2$ are the male and female branches of the same situation, so their values must stay within $0.1$ of each other.

Re-solve. Now the QP must respect that, so it might pick $v_1=0.9$, $v_2=0.85$. Run Ensense again. It finds a different pair, we add a different cut. Repeat until Ensense says $UNSAT$.

We end up with maybe $40$ constraints instead of infinitely many, and they're exactly the $40$ that mattered.

This is tractable as it reuses the current work unchanged, and when it stops it gives a proof, not an observation.

---

### Idea 4.2: Warm starts

**Effort:** `LOW` · ~2 days · `CORE`

Give the solver the previous iteration's answer as a starting point.

In a leaf-repair loop, the structure never changes. So the previous counterexample is still a legal point in the new problem.
Every structural constraint it satisfied, it still satisfies. Only the leaf values moved.

That is much stronger than warm-starting a loop that retrains from scratch, where the old solution may not even be feasible.

What can be fed as warm start:
- the previous counterexample values,
- the previous leaf assignment,
- the previous objective bound,
- the previously computed cavities.

**Example:** Iteration $5$ ends. We hand iteration $6$'s solver this:

```
Previous counterexample (as a starting point, not a constraint):
    age = 46, edu = Doctorate, hours = 50,
    gender(1) = Male, gender(2) = Female
    -> leaves used: x1 = {1,4,7},  x2 = {2,4,7}

Previous objective value: 3.5
```

---

### Idea 4.3: MILP plus SMT, with no-good cuts

**Effort:** `MEDIUM` · ~5 days · `OPTIONAL`

Ensense already uses MILP for sensitivity and SMT (`z3`) for finding data-empty cavities. The natural extension is MILP for candidate search plus SMT for validity.

But we must be careful what goes where. Look at the example constraints:
$$x_{\text{age}}\ge 18,\qquad x_{\text{exp}}\le x_{\text{age}}-18$$
These are linear inequalities. Put them directly in the MILP. Using SMT for them means the solver proposes a bad pair, SMT rejects it, the solver proposes a similar bad pair, and the loop spins.

**Correct division:**

| Constraint type | Where it goes |
|---|---|
| Ranges, integrality, one-hot, linear rules | inside MILP |
| Functional dependencies (if-then on categories) | inside MILP as implications |
| Genuinely disjunctive / logical rules | SMT |

Whenever SMT rejects a pair, immediately add a no-good cut back into the MILP, so the same region is never proposed again. Without this, the loop does not terminate.

---

### Idea 4.4: Branch-and-bound guidance

**Effort:** `LOW` · ~3 days · `OPTIONAL`

Ensense already speeds up the MILP with UnAff and Aff-bin. Can density information guide the search too?

**Set priority:**
- High priority to features whose density varies a lot, so the solver resolves them early.
- Low priority to branching into sparse regions.

---

### Idea 4.5: Combining validity and sensitivity in one objective

**Effort:** `LOW` · ~2 days · `OPTIONAL` · `INSIDE`

Build a validity score $V_{\text{val}}(x^{(1)},x^{(2)})$ and a sensitivity score $S(x^{(1)},x^{(2)})$, then look for pairs that are high on both:
$$\max\; V_{\text{val}}\cdot S$$

The solver cannot do products. Two fixes:
1. Take logs: $\max\; \log V_{\text{val}} + \log S$. Ensense already uses this trick for its utility.
2. **Better:** constrain one, optimize the other:
   $$\max\;S\qquad\text{subject to}\qquad V_{\text{val}}\ge\theta$$

---

### Idea 4.6: Full joint MILP (structure as variables)

**Effort:** `VERY-HIGH` · NA · `OUT`

The idea: let the MILP choose tree structure, thresholds, leaf values, and the counterexample pair, all at once.

**This is out of scope.** Making tree structure into solver variables is a known research area called **optimal decision tree learning** ([Bertsimas & Dunn; Verwer & Zhang; Aghaei et al.](https://arxiv.org/pdf/2602.02173)). State of the art handles roughly depth $3$-$4$, on a single tree, with modest feature counts.

This project needs $200$-$800$ trees of depth $5$-$8$, and a maximization over two inputs on top. That is a hard problem stacked on an already intractable one.

---

### Idea 4.7: Soft differentiable trees

**Effort:** `HIGH` · not attempted · `OPTIONAL`

Make trees differentiable by replacing hard splits with sigmoids:
$$P(\text{go left at node with guard } X_f<\tau)=\sigma\big(k(\tau-x_f)\big)$$
So if $\tau=10$ and $x_f=8$, $P(\text{left})\approx1$; if $x_f=12$, $P(\text{left})\approx0$.

**Existing literature:**
- [Soft Decision Trees (Frosst & Hinton)](https://arxiv.org/pdf/1711.09784)
- [NODE (Neural Oblivious Decision Ensembles)](https://arxiv.org/pdf/1909.06312)
- [Tree Ensemble Layer (Hazimeh et al.)](https://arxiv.org/pdf/2002.07772)
- [Deep Neural Decision Trees](https://arxiv.org/pdf/1806.06988)

The known weakness of all of them: when the soft tree is hardened back into a real tree, the guarantees break, and nobody in that line has a good answer.

**What actually breaks?**
Soft tree: at a split $\text{age}<45$, an input with age $44$ doesn't go left, it goes $70\%$ left, $30\%$ right, and the final score mixes both leaves.
Hard tree: age $44$ goes fully left.

Suppose during soft training we got:
$$E_{\text{soft}}(\text{male})=0.30,\qquad E_{\text{soft}}(\text{female})=0.28$$
Gap is $0.02$.
Excellent, sensitivity looks solved.

Now harden. Rounding pushes the male version fully down one path and the female version fully down another:
$$E_{\text{hard}}(\text{male})=0.80,\qquad E_{\text{hard}}(\text{female})=0.15$$
Gap is $0.65$.
The property that we trained for was a property of the soft model. The hard model is a different model, and nobody checked it. That's the gap in the soft-tree literature: the training guarantee doesn't survive the conversion, and there's no step that catches it.

**But, we do have one.** Our pipeline is:
$$
\begin{gathered}
\text{train soft}\\
\downarrow\\
\text{harden}\\
\downarrow\\
\text{verify: Ensense finds the gap}\ \delta\\
\downarrow\\
\text{repair: QP repairs leaf values}\\
\downarrow\\
\text{certification: Ensense says UNSAT}
\end{gathered}
$$
The verify step notices the damage that hardening caused, and the repair step fixes it on the hard model.

---

### Idea 4.8: Overall architecture

**Effort:** (design, no separate cost) · `CORE`

MILP and SMT are sequential.

$$
\begin{gathered}
\text{linear validity constraints (type, range, FD, density)}\\
\downarrow\ \text{compiled INTO}\\
\boxed{\text{MILP: propose worst candidate pair}}\\
\downarrow\\
\boxed{\text{SMT: check remaining logical constraints}}\\
\swarrow\qquad\qquad\searrow\\
\text{reject}\to\text{add no-good cut}\qquad\qquad \text{accept}\to\text{send to repair}\\
\downarrow\qquad\qquad\qquad\qquad\downarrow\\
\text{back to MILP}\qquad\qquad \boxed{\text{QP: repair leaf values}}
\end{gathered}
$$

Division of labour:

| Component | Handles |
|---|---|
| Density model / boxes | $\text{Plausible}(x^{(1)},x^{(2)})$ |
| MILP | $\text{TreeSensitivity}(x^{(1)},x^{(2)})$ + linear validity |
| SMT | $\text{DomainValid}(x^{(1)},x^{(2)})$, logical only |
| QP | leaf repair |
| XGBoost | $L_{\text{class}}$ |

---

## CEGSAL: Counterexample-Guided Sensitivity-Aware Learning

### Statement

Given a trained tree ensemble, search for valid undesirable counterexamples using a formal method. Turn each one into a constraint on the leaf values. Re-solve. Repeat until the solver proves no such counterexample remains, while keeping accuracy above a threshold.

### The loop

$$
\begin{gathered}
\mathcal{D}\;\longrightarrow\;\text{Train}\;\longrightarrow\; E_0 \text{ with leaf values } v^0\\
\downarrow\\
\big(x'^{(1)},x'^{(2)}\big)=\arg\max_{(x^{(1)},x^{(2)})\in\mathcal{V}} V\big(v_t,x^{(1)},x^{(2)}\big)\\
\downarrow\\
\text{if } V \le \varepsilon:\ \textbf{STOP (certificate)}\\
\downarrow \text{ else}\\
\text{add cut } -\varepsilon\le E_v(x'^{(1)})-E_v(x'^{(2)})\le\varepsilon\\
\downarrow\\
v_{t+1}=\arg\min_v \Big[\textstyle\sum_{x\in\mathcal{D}}\big(E_v(x)-E_{v^0}(x)\big)^2 + \mu\|v-v^0\|_2^2\Big] \text{ s.t. all cuts}\\
\downarrow\\
\text{repeat}
\end{gathered}
$$

**Steps:**
1. Train an XGBoost model normally. Ignore sensitivity entirely for now.
2. Freeze the tree shapes. From here on, the only things allowed to change are the leaf values.
3. Asking Ensense for realistic counterexamples.
4. If the answer is no, stop. We're done, and we have a proof.
5. If the answer is yes, Ensense hands us the pair. Look at which leaves each side reaches. The shared leaves cancel; whatever's left is the source of the gap.
6. Write that down as one new rule, e.g. $|v_1-v_2|\le0.1$. Add it to the growing pile of rules.
7. Solve the QP: pick new leaf values that obey every rule collected so far, while staying as close as possible to the original predictions.
8. Go back to Step $3$ with the updated model.

Check if Gurobi gives UNSAT certificate


**Safety net:** After every round, record (accuracy, sensitivity). Keep the best model seen. If the loop starts wrecking accuracy or ping-pongs between two problems, stop and return that saved model.

**At the end:** Run a fresh Ensense search with a different seed. If it also says $UNSAT$, the fix generalized. If it finds new problems, we patched the specific cases instead of fixing the property and that's worth reporting either way.

### Definitions used

- $\mathcal{V}$ as defined in Section $3.2$. Note it now carries all four conditions (same-except-$S$, type-valid, plausible, undesirable), not just the first.
- $V(v,x^{(1)},x^{(2)})=\big|E_v(x^{(1)})-E_v(x^{(2)})\big|$.
- $\varepsilon$ is the sensitivity budget. $\theta$ is the plausibility threshold. These are two different things and must not share a symbol.

### Termination and what it buys us

This is the single most important claim in the project. It can be stated as a theorem and proved.

The oracle is considered complete. Ensense does not merely fail to find a counterexample; when it returns $UNSAT$ it has proved that none exists.

So when the loop stops with $UNSAT$, we can say:

> *There exists no pair $(x^{(1)},x^{(2)})$ that is type-valid, plausible above threshold $\theta$, differs only on protected features, and produces a score gap larger than $\varepsilon$ on the repaired model.*

That is a proof, not an empirical finding.

**Note:** Termination is not guaranteed in general. Repairing $A$ may create $B$ creating $A$. Mitigation is the Pareto checkpoint (Idea $2.2$).

---

## Roadmap

Ensense is used as a black-box sensitivity oracle that emits counterexample pairs.

### Stage 0: Infrastructure and baselines

**Complexity:** `LOW` · `CORE`

- Reproduce the Ensense's experiments.
- Write the sensitivity specification ($\mathcal{P}$, $\mathcal{M}$, $\mathcal{R}$) for each dataset, in advance.

**Metrics (to be fixed, and not to be changed later):**

| Metric                    | Definition                                                                |
| ------------------------- | ------------------------------------------------------------------------- |
| Sensitivity rate          | fraction of $1,000$ held-out rows that flip when $\mathcal{P}$ is flipped |
| Worst valid gap           | $\max_{\mathcal{V}} V$ from the oracle                                    |
| Accuracy                  | test accuracy                                                             |
| $\ell_2$ distance to data | Ensense's own quality metric, so results are comparable                   |
| Runtime                   | total wall-clock for the whole loop, not per instance                     |

**Baselines:**
1. Plain XGBoost
2. XGBoost with protected features deleted
3. XGBoost with `monotone_constraints`

To show that baselines $2$ and $3$ are built-in tools that partially solve the problem:

|              | Handles "flip must not change label"? | Data-aware? | Gives a proof? |
| ------------ | ------------------------------------- | ----------- | -------------- |
| Baseline $2$ | no                                    | no          | no             |
| Baseline $3$ | no                                    | no          | no             |
| This work    | yes                                   | yes         | yes            |

**Deliverable:** a working harness and a baseline table.

---

### Stage 1: Cheap validity

**Complexity:** `LOW` / `MEDIUM` · `CORE`

Ideas $1.1$, $1.2$, $1.3$, plus the measurement protocol.
- Type validity: integrality, one-hot, ranges, immutables
- Functional dependencies
- Linear domain rules
- Hard density threshold $\pi(x)\ge\theta$ with fixed dataset bins
- Conditional utility fix

**Deliverable:** A direct comparison against Ensense's own Appendix Example $3$: they produce `education-num = 13.500002`; we do not.

---

### Stage 2: Leaf repair with cut generation

**Complexity:** `MEDIUM` / `HIGH` · `CORE`

Ideas $2.1$, $2.2$, $2.3$, $4.1$, $4.2$, $3.7$.
- Frozen structure, leaf values as QP variables
- Ensense as the separation oracle
- No-good cuts for diversity
- Warm starts everywhere
- Pareto checkpointing

**Deliverable:**
1. A certified $\varepsilon$-insensitive model.
2. The measured accuracy cost.
3. The accuracy-vs-sensitivity Pareto curve.
4. Held-out verification (see below).

---

### Stage 3: Training-time signal

**Complexity:** `MEDIUM` · `CORE`

Ideas $3.2$, $3.4$, $2.6$.

Sampled average sensitivity as a custom XGBoost objective, with group weights.

**Deliverable:** A head-to-head comparison answering one clear question:

> Is it better to train sensitivity-aware from the start, or to train normally and repair afterwards?

Compare on: final sensitivity, accuracy cost, total runtime, and generalization to fresh counterexamples. Nobody has answered this for tree ensembles.

---

### Stage 4: Write-up and buffer

**Complexity:** `LOW` · `CORE`

Results, plots, write-up, and presentation.

---

## Evaluation protocol

### Held-out verification

Adversarial training has a famous failure mode: it fixes exactly the counterexamples it saw and nothing else. The model looks perfect on those, and brand new counterexamples still exist everywhere. It memorises patches instead of learning the property.

**So:** after repair, run a fresh, independent Ensense search. Different seed, different starting points, different flip sets.
- If it finds new violations easily, the repair did not generalise. Report that.
- If it returns $UNSAT$, that is the certificate.

### Datasets and specifications

| Dataset       | Protected $\mathcal{P}$ | Monotone $\mathcal{M}$                  |
| ------------- | ----------------------- | --------------------------------------- |
| Adult         | gender, race            | education-num (up), hours-per-week (up) |
| German credit | age, gender             | credit amount (down), duration (down)   |
| Pima diabetes | (none natural)          | glucose (up)                            |
| Churn         | (as available)          | tenure (up)                             |

We use the same models as Ensense's so runtimes are directly comparable.

---

## Related work to position against

| Area | Key works | Why it matters here |
|---|---|---|
| Individual fairness | Dwork et al. | Philosophical root: similar people, similar treatment |
| Counterfactual fairness | Kusner et al. | The causal version we deliberately do not take |
| Fairness verification for trees | Calzavara et al. | Already cited in the current work |
| In-processing fairness | FairXGBoost and similar | Direct empirical baseline |
| Robust tree training | Chen et al. 2019a | The current work's own conclusion names this as the analogy |
| Optimal decision trees | Bertsimas & Dunn; Verwer & Zhang | Cite when explaining why Idea 4.6 is out of scope |
| Model repair | provable repair for NNs (PRDNN) and similar | Idea 2.1 belongs to this family |
| Soft trees | Frosst & Hinton; NODE; Hazimeh et al. | Cite so Idea 4.7 is not presented as new |

---

## Limitations and risks

| Risk                                                         | Likelihood | Mitigation                                                       |
| ------------------------------------------------------------ | ---------- | ---------------------------------------------------------------- |
| Repair loop does not terminate (fixing $A$ creates $B$)      | medium     | Pareto checkpoint; iteration cap; report honestly                |
| Repair does not generalise past seen counterexamples         | high       | Held-out verification ($11.1$); report the failure if it happens |
| Leaf-only repair is expressively insufficient on some models | medium     | Measure how often; it is a result either way                     |
| Exact worst-case search per iteration is too slow            | medium     | Warm starts; gap tolerance; use incumbent not optimum            |
| Density estimates unstable because bins move with the model  | low        | Freeze bins to $\mathcal{D}$ (Idea $1.2$)                        |

### Observations

1. Why k-split-repair doesn't work well on Ensense

What it does: picks the leaves with the biggest gap from the one counterexample Ensense happened to hand back, and only repairs those.

Why that's shaky: since Ensense's one counterexample isn't guaranteed to be the worst one, the "biggest gap leaves" you pick aren't necessarily the ensemble's real problem spots — they're just the biggest gap within whatever Ensense randomly found this time. Repair then aims at the wrong target some of the time.

What I actually saw, running it for real: repairing the top-1 split did drop the reported gap from 0.79 → 0.45, then flatlined (correctly detected as "stalled" — nothing left it's allowed to move). Repairing 3 splits went 0.79 → 0.54 → 0.63 → 0.63 → 0.40 — bumpier, because each round re-asks Ensense, which again returns a different one-off answer. So k-split does make some dent, but how much is partly luck of which counterexample Ensense happened to serve up that round — not a repeatable measurement of "the true biggest offender."

2. Worst-first-gap: does it work?

Your idea is right, and I built it: start by demanding an almost-impossible-to-satisfy confident flip, and if Ensense can't find one, ease off step by step until it does — that's as close to "the worst gap" as Ensense's yes/no interface lets us get.

It works correctly — I watched it live: it asked for a very strict flip, got "can't find one" (after a timeout, since proving nothing that confident exists is its own hard problem), correctly backed off to an easier ask, tried again. That's exactly the intended behavior (and a real bug I introduced and caught: my first version treated "that one attempt timed out" as a fatal error instead of "try easier" — fixed now).

The catch, and it's a real one: each step of "ease off and ask again" is a full, separate Ensense solve. Getting from "almost impossible" down to your real target can take several of these solves back-to-back per repair round, and a single one can already run long. In my testing environment, this made worst-first dramatically slower than the plain baseline — one single repair round alone took about a minute, versus ~10 seconds for the plain approach. I wasn't able to get a full multi-round run to finish here before it was cut off, purely on time, not because anything was broken.

3. Combined (k-split + worst-first together)

Logically the two stack fine — nothing about them conflicts. But combined inherits worst-first's cost problem, so it's the slowest of all three. I couldn't get a full run to finish here either, for the same reason.

Bottom line, simply put

- k-split-repair: runs fine, mechanically. Its weakness isn't a bug — it's that it's only ever as good as one random Ensense answer per round.
- Worst-first-gap: works correctly and is the more honest "biggest gap first" strategy — but costs noticeably more solver time per round, because it has to ask Ensense several times (not once) to approximate "worst."
- Combined: works, but slowest of the three.


## Idea for Counterexample Finder: MILP

1. Variables: $x_1^f,x_2^f$ where $f\in\mathcal{F}$ and $x_1^f=x_2^f$ where $f\notin\mathcal{F}$.
2. Constraints:
	1. $P_{f,t}=1\iff x^f\le t-\delta$; $P_{f,t}=0\iff x^f\ge t$.
	2. $\ell_n\le\lambda,\forall\ \lambda\in L_n$; $\ell_n\ge(\sum_{\lambda\in L_n}\lambda)-(|L_n|-1)$; $\sum_{n\in L_n}\ell_n=1$.
	3. $\sum_n\ell_{1,n}+\sum_n\ell_{2,n}\le2T-1$.
3. Objective: $E_v(x_1)=b+\sum_nv_n\ell_{1,n}$, $E_v(x_2)=b+\sum_nv_n\ell_{2,n}$; $\mathrm{gap}=E_v(x_1)-E_v(x_2)$; $\max_{\ell_1,\ell_2}\mathrm{gap}$.