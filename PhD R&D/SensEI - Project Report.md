## 1. Background

A decision tree ensemble is just a collection of simple decision trees, each one asking a sequence of yes/no questions about a sample's features ("age>30?", "hours-per-week>40?") until it lands on a leaf. The model's final score for a sample is just the sum of the leaf weights each tree sends it to. These ensembles are accurate, but sometimes can be unfair on two samples who differ only in some attributes like sex or race, but are otherwise identical, and they can land on very different leaves and get very different scores, only because the trees happened to have split on that attribute somewhere along the way.

We call this problem **sensitivity**: a model is sensitive to a feature if there exist two samples, identical on every other feature, who get opposite predictions because that one feature or a set of features differs.

**Ensense** is an existing, separate tool (we did not write it, and we never edit it) that searches a trained ensemble for exactly this kind of pair. Give it a model and a feature, and it tries to find a counterexample pair, $x_1$ and $x_2$, that disagrees only on that feature and gets opposite outputs. Ensense only finds these pairs, it has no idea what to do about them once found.

**SensEI** is the next version we built. It takes in a counterexample found by Ensense and then uses it to nudge the model's leaf weights so that the gap between $x_1$ and $x_2$'s ensemble scores shrinks, repeats the search, and keeps going until no more counterexamples are found (or we run out of budget).

The tree structure is frozen throughout the sensitivity repair iteration. The split thresholds in the tree nodes don't change, neither their structure. The only thing that changes during the entire repair process is the leaf weights.

## 2. Model and Dataset

### 2.1 Data and Baseline Training

The model is first baseline trained on the training data. For the adult dataset, the full dataset has 32,561 rows. 20% of that is taken up front as `test.csv` (6,513 rows), and the remaining 80% as `train.csv` (26,048 rows). It is what the model actually trains on. 20% of the training data is further taken as `D_eval` (5,210 rows), leaving 20,838 rows the model is actually trained on. So, 20,838 samples trained the baseline model, and the final repaired model's sensitivity/accuracy is checked once, at the very end, on the 5,210-row `D_eval` set. The test set is used for the per-iteration accuracy/sensitivity during the repair loop itself, so `D_eval` is touched only once, at the end, per experiment.

### 2.2 Leaf Indexing

The leaves are encoded as a linear indexed array. Example, a leaf $2$ of tree $3$ would be indexed as $10$ assuming each tree has exactly $4$ leaves. So, tree $1$ leaves would be encoded as $[0,1,2,3]$, tree $2$ leaves would be encoded as $[4,5,6,7]$ and so on. (Note: real trees may not all have the same number of leaves, this example just assumes they do, to keep the picture simple.)

Because the tree structure is frozen and only the leaf weights change, all we need to remember about a sample is which leaves it lands on. For a single sample $x$, this is stored as a vector $\phi(x)$ of length $N$, where $N$ is the total number of leaves in the whole ensemble. It is a binary vector. The entry $j$ being $1$ indicates that the sample $x$ lands on the $j^\mathrm{th}$ leaf. A sample lands on exactly one leaf per tree, so $\phi(x)$ has exactly $T$ ones, where $T$ is the number of trees. Example, with $3$ trees of $4$ leaves each ($N=12$), a sample landing on leaf $1$, leaf $6$ and leaf $10$ has
$$\phi(x)=[0,1,0,0,\ \ 0,0,1,0,\ \ 0,0,1,0]$$

Stacking the $\phi(x)$ of every sample in the training data, one below the other, gives a matrix $\Phi$ where each row corresponds to a sample in the training data and each column corresponds to a leaf. It is a binary matrix of size $|D|\times N$. The entry $(i,j)$ being $1$ indicates that the sample $i$ lands on the $j^\mathrm{th}$ leaf. Most of its entries are $0$, so it is stored as a sparse matrix.

### 2.3 Ensemble Score  

The ensemble score $E$ of a sample $x$ is defined as the sum of leaf weights of the leaves on which the sample $x$ lands, plus one constant $b$ (the base score).
$$E(x)=b+\sum_{i\in\mathrm{leaf\_set}}v_i$$

The score is just a sum. For a row $x$ and tree $t\in\{1,\ldots,T\}$, let $\mathrm{leaf}(t,x)$ be the leaf $x$ lands in for that tree. Then the model's raw score for that sample is:
$$E_v(x)=b+\sum_{t=1}^Tv_{\mathrm{leaf}(t,x)}=b+\phi(x)^\top v$$

Here, $b$ is one constant, computed once from XGBoost's own base score probability $p_0$:
$$b=\log\left(\frac{p_0}{1-p_0}\right).$$

### 2.4 Sensitive Pair

A counterexample pair $(x_1,x_2)$ is sensitive to feature $f$ if $x_1$ has ensemble score $E(x_1)$ for which the output is positive and $x_2$ has ensemble score $E(x_2)$ for which the output is negative, and $$x_1^f\ne x_2^f\ \text{for}\ f\in\mathcal{F}\qquad\text{and}\qquad x_1^f=x_2^f\ \text{for}\ f\notin\mathcal{F}$$
where $\mathcal{F}$ is the set of features for which sensitivity is to be tested for the given model.

## 3. Finding Valid Counterexamples

Ensense knows nothing about our validity or plausibility rules. The postfilter is where those validity rules actually get enforced.

### 3.1 Validity Constraints

1. Ranges: $\mathrm{lo}_f \le x_f \le \mathrm{hi}_f$.
2. One-hot groups: For a declared group of columns $C$: $\sum_{c \in C} x_c = 1$, each $x_c \in \{0,1\}$. Some datasets store one category as several 0/1 columns instead of one column.
3. Linear domain rules: A domain rule is just a linear inequality or equality that must hold between one or more features, written as $\sum_f \text{coef}_f \cdot x_f \;\{\le,\ge,=\}\; \text{rhs}$. Example, "years of work experience $\le$ age $-$ 18": nobody can have more years of experience than years they've been adult.
4. Functional dependencies: Some columns are dependent on each together. Example, for adult dataset, `education = PhD` always implies `education-num = 16`.
5. Integrality: Integrality means a feature's value is only allowed to land exactly on an integer. Example, age has to be something like 25, never 25.37. In the adult dataset, `age` ranges from 17 to 90, so there are 73 valid whole-number steps between them.

If a sample violated any of the above validity rule, then this postfilter check would catch it and would reject the pair.

### 3.2 Quantile Bins

To check the plausibility of the counterexamples produced by Ensense, we create quantile bins of data and are frozen throughout the repair process.

Each quantile bin has a marginal probability based on the number of samples landing in that bin. This contributes towards the plausibility of the counterexample.

Example, suppose the age is in the range 0-100 where lot of samples have age in the range 20-40, then the quantile bins of 20-30 and 30-40 will have higher marginal probability, thus the counterexample with age=25 will have higher plausibility score.

Quantile bins are built once, from the training data only, and then frozen (never recomputed, even if the leaf weights of the model changes during repair). For a numeric feature with $n$ bins (10 by default), the bin edges are placed at the $0,\frac{1}{n},\frac{2}{n},\ldots,1$ quantiles of that feature's training values, so each bin starts out with roughly the same number of training samples in it, but after that, the bins stay fixed. A categorical feature gets exactly one bin per category.

Once the bins are fixed, each bin's probability is Laplace-smoothed:
$$p_k=\frac{\mathrm{count}_k+1}{N+n_{\text{bins}}}$$
where $\mathrm{count}_k$ is how many training rows fall into bin $k$, $N$ is the total number of training rows, and $n_{\text{bins}}$ is the number of bins for that feature. The "+1" and "+$n_{\text{bins}}$" are there so that a bin with zero training examples still gets a small, nonzero probability instead of exactly zero. A true zero would make $\log p_k=-\infty$, which breaks the plausibility sum. Hence, Laplace-smoothed. In the age example above, the 20-30 and 30-40 bins have a large $\mathrm{count}_k$ (lots of training rows), so their smoothed probability $p_k$ is higher, and any counterexample with age=25 inherits that higher probability.

### 3.3 Plausibility

Plausibility measures how "realistic" a point looks, by multiplying how common each of its feature values is on its own:
$$

\mathrm{plaus}_{\text{raw}}(x) = \prod_{f} p_f(x_f), \qquad

\log \mathrm{plaus}_{\text{raw}}(x) = \sum_f \log p_f(x_f)

$$

It assumes every feature is independent of the others, which is usually false in real-life. Example, "age=25, education=PhD, experience=40" scores fine even though no real person looks like that, because each piece is individually common, but together it becomes implausible.

A hyperparameter $\theta$, is compared against a normalized version (log plausibility score) of this score, never the raw product. Multiplying $n$ probabilities together shrinks fast as $n$ grows. Example, for adult dataset, which has $13$ features, even the most typical possible sample has a score of around $\mathrm{plaus}_{\text{raw}} \approx 10^{-5}$; on a $40$-feature dataset, an equally typical sample has a score of around $10^{-17}$.

A raw-scale $\theta$ would have to be re-guessed by hand for every dataset. So instead, $\theta$ is compared against the geometric mean of the probability of each feature:
$$\mathrm{plaus}(x)=\left(\prod_{f} p_f(x_f)\right)^{1/n},\qquad\log\mathrm{plaus}(x)=\frac{1}{n}\sum_f\log p_f(x_f)$$

This puts `plaus(x)` on a $(0,1]$ scale independent of the feature count for a dataset.

### 3.4 Retries and Rejection Budget

We have no way to tell Ensense: "not that counterexample again", so a deterministic call would return the exact same counterexample pair forever.

We avoid this by nudging the `output_gap` parameter of Ensense. We make the gap a little wider on every retry based on the following formula:
$$\mathrm{gap}=\min(\mathrm{base\_gap}+0.01*\mathrm{attempt},0.48)$$
where `attempt` is the number of calls made to Ensense. A slightly different `output_gap` makes Ensense search a slightly different region of the data, so a retry has some chance of returning a different pair instead of the same rejected one. This is hint for a search in different region, it is not a correctness mechanism. Hence, it does not guarantee a different pair in every retry, which is exactly why the rejection budget below still exists as the hard stopping critera.

We retry this for a maximum of $20$ times before hard stopping:
$$\mathrm{MAX\_REJECTIONS\_PER\_ITER}=20$$
and after $20$ consecutive rejections, `Inconclusive::OracleSaturated` is raised.

Also, an Ensense timeout doesn't guarantee if a counterexample exists. Hence, in that case `Inconclusive::OracleTimeout` is raised.

## 4. Repairing Model

### 4.1 Which Leaf Weights Change

To eliminate this sensitivity we change the leaf weights of only those leaves whose path from the root passes through a split on some feature $f\in\mathcal{F}$. Every other leaf stays fixed at its baseline weight. This is because, if $x_1$ and $x_2$ have different outputs then, they must have landed on a subset of different leaves for the features $f\in\mathcal{F}$ and the ensemble score $E(x_1)$ must have resulted in positive output and $E(x_2)$ in negative output or vice versa. So, reducing the difference between their ensemble score, $E(x_1)-E(x_2)$, should result in their outputs being similar.

This is why changing the leaf weights of only the sensitive features result in change in ensemble score which causes the outputs to be similar.

We can change the leaf weights in such a way that their difference is $0$, so that their ensemble scores are exactly same with output also being exactly the same. But, this would affect the output of the other samples as well which are insensitive to this feature. So, we can't simply tune the weights of the leaves to be exactly same.

This is where the repair objective comes in, we try to optimize the leaf weights such that difference between the ensemble score is reduced but at the same time, the weights should not drift far away from the baseline weights, which would otherwise cause the accuracy to drop.

### 4.2 Repair Objective

The objective is
$$\min_{v}\sum_{x\in D_\text{train}}(E_v(x)-E_{v_0}(x))^2+\mu\|v-v_0\|^2$$
where $\mu$ is the regularization parameter for change in leaf weights; $E_v(x)$ is the ensemble score of $x$ for the new leaf weights and $E_{v_0}(x)$ is the ensemble score of $x$ for the leaf weights on baseline model; $v$ is the variable of the solver and denotes the new leaf weights, $v_0$ is the leaf weights of the baseline model. Only the leaves from the section above are free to change in $v$, all the other leaves are fixed to their $v_0$ value.

The objective in simple words is to change the leaf weights such that the output remains the same as that of the baseline output but the difference between the new leaf weights and the baseline leaf weights is reduced as much as possible.

### 4.3 Counterexamples as Cuts

We incorporate the counterexamples as constraints along with our objective as a QP formulation. To formulate the counterexample as a constraint, we take the set of leaves which $x_1$ lands on (one leaf per tree), let's call it $\ell_1$, and for $x_2$, $\ell_2$. As binary vectors, these are just $\phi(x_1)$ and $\phi(x_2)$. The gap between the two ensemble scores is
$$E_v(x_1)-E_v(x_2)=(b+\ell_1^\top v)-(b+\ell_2^\top v)=(\ell_1-\ell_2)^\top v=d^\top v$$
where $d=\ell_1-\ell_2$. The $b$ terms cancel, and so does every leaf on which both $x_1$ and $x_2$ land. So $d$ is $+1$ on the leaves only $x_1$ lands on, $-1$ on the leaves only $x_2$ lands on, and $0$ everywhere else. It only depends on which leaves $x_1$ and $x_2$ land on, not on the leaf weights themselves. Now, we don't want the gap $d^\top v$ to be more than some small threshold, let's call it $\varepsilon$. Hence, $-\varepsilon\le d^\top v\le\varepsilon$. We term this single constraint as a "cut".

We call this a "cut" because a cut is an extra constraint whose only job is to throw away ("cut off") the part of the solution space we don't want. Here, it means, every assignment of leaf weights that would let $x_1$ and $x_2$ disagree by more than $\varepsilon$, while leaving every other assignment exactly as free as it was before. It doesn't force $v$ down to one value; it just rules out the region that was causing the sensitivity violation.

### 4.4 Slack

Now, the problem with the above constraint is that as the model gets repaired the leaf weights is pulled in two different direction, it means that one already-placed cut (from an earlier counterexample) might need some leaf's weight to move up, while a newer cut (from a different counterexample found later, that happens to pass through the same leaf) needs that same leaf's weight to move down. If both constraints have to hold exactly, with no room to compromise, there may be no single value for that leaf that satisfies both, so the solver returns an INFEASIBLE solution for this $\varepsilon$ threshold. To solve this problem, we introduce some slack in this threshold, this is denoted by $s$. So, now the constraint becomes $-(\varepsilon+s)\le d^\top v\le\varepsilon+s$, with $s\ge0$. Each cut gets its own slack. Here, the slack, $s$ is also a variable of the solver, so it comes with its disadvantage that solver instead of reducing the gap $d^\top v$, it instead increases the threshold by increasing the slack $s$. So, we also need to add a penalty to the usage of $s$. This is added by parameter $\kappa$. It is the slack penalty hyperparameter and is usually set to a very high number indicating not to add slack unless necessary.

### 4.5 Complete Objective

So, now the complete objective is as follows:
$$\min_{v,s}\sum_{x\in D_\text{train}}(E_v(x)-E_{v_0}(x))^2+\mu\|v-v_0\|^2+\kappa\sum_{i\in\mathrm{cuts}}{s_i}$$
$$\text{such that}\quad-(\varepsilon+s_i)\le d_i^\top v\le\varepsilon+s_i\quad\text{and}\quad s_i\ge0\quad\text{for every cut }i$$
with variables, $v$ and $s$. The objective is solved using Gurobi until it reaches a proven optimal solution and not just a "good enough"(feasible) one.

Adding up this objective one training sample at a time, every time the model is repaired, would be inefficient. Hence, we use the sparse $\Phi$ matrix which makes things efficient by adding up all the training samples only once, before the repair loop starts.

Let $\alpha=v-v_0$ be the change in the leaf weights. So, for one sample $x$,
$$E_v(x)=b+\phi(x)^\top v$$
$$E_{v_0}(x)=b+\phi(x)^\top v_0$$
$$E_v(x)-E_{v_0}(x)=\phi(x)^\top v-\phi(x)^\top v_0=\phi(x)^\top(v-v_0)=\phi(x)^\top\alpha$$
$$(E_v(x)-E_{v_0}(x))^2=(\phi(x)^\top\alpha)^2=\alpha^\top\phi(x)\phi(x)^\top\alpha$$

Adding this up over all the training samples,
$$\sum_{x\in D_\text{train}}\alpha^\top\phi(x)\phi(x)^\top\alpha=\alpha^\top\left(\sum_{x\in D_\text{train}}\phi(x)\phi(x)^\top\right)\alpha=\alpha^\top\Phi^\top\Phi\alpha$$

$\Phi^\top\Phi$ is a matrix of size $N\times N$. Its entry $(j,k)$ is the number of training samples which land on both leaf $j$ and leaf $k$. The tree structure is frozen, so $\Phi$ never changes, and so $\Phi^\top\Phi$ is computed only once and reused in every repair. After that, the solver never looks at the training samples again. The size of the objective depends on the number of leaves, and not on the number of training samples.

Now, the complete objective becomes,
$$\min_{\alpha,s}\ \alpha^\top\Phi^\top\Phi\alpha+\mu\|\alpha\|^2+\kappa\sum_{i\in\mathrm{cuts}}{s_i}$$
with the same cuts as above, where $v=v_0+\alpha$.

## 5. Repair Loop

After Gurobi finds the optimal solution for the leaf weights, the model is repaired for that counterexample and then Ensense is asked for a new counterexample on the repaired model. This repair loop goes on until a stopping criterion is met:
- `stall_delta` is hit (there is not much improvement in the worst gap)
- accuracy floor is hit
- maximum number of iterations is hit

In all the above cases, the best snapshot of the model (called as ParetoBest) is selected.

Among every snapshot recorded during the loop whose accuracy did not drop below the accuracy floor `A_min`, `ParetoBest` keeps the one with the smallest `worst_gap` and the one that came closest to fully repairing the sensitivity violation, without ever going below the accuracy floor along the way.

There is one more way the loop can end, and it is the good one: Ensense searches the repaired model and finds no counterexample at all. In this case there is nothing left to repair, so the loop stops and the current model is the final repaired model. This is called as a `ConditionalCertificate`.

It is called "conditional" because it does not mean the model is perfectly insensitive. It only means: no pair was found that is valid, has plausibility of at least $\theta$, differs only on the features in $\mathcal{F}$, and has a gap of more than $\varepsilon$, within the time limit given to the search. Change $\theta$, $\varepsilon$ or the validity rules, and the answer can change. So, these settings are always stored along with the result.

This is different from the two "don't know" cases from the retries section. If Ensense times out, or if $20$ pairs in a row are rejected, then the search never actually finished. So, we can't say that no counterexample exists, and the run is marked as `Inconclusive` and never as a success.

## 6. Checks After Repair

Once the loop is over, the repaired model is checked again. The loop only fixed the counterexamples it saw, so these checks tell us whether the fix holds in general or only for those pairs.

### 6.1 Held-out Verification

Ensense is run one more time, fresh, on the final repaired model with different parameters than what the model was repaired with. This run is separate from the repair loop.
- If it finds no counterexample, the repair has generalized, i.e., it fixed the sensitivity and not just the pairs it saw.
- If it finds a counterexample, the repair only fixed the specific pairs. This is reported as it is and is not hidden.
- If it times out or runs out of the rejection budget, the result is inconclusive.

If a fresh counterexample is found, we also check whether its difference vector $d$ is the same as that of a cut we already added. This tells us if the new pair comes from a region we already tried to fix, or from a completely new one.

### 6.2 $\theta$ Sweep

$\theta$ decides how "realistic" a counterexample must be. If $\theta$ is set high, very few points are plausible enough, so it becomes very easy to find no counterexample. Example, at $\theta=0.7$ almost nothing is plausible, so almost any model would look repaired. So, a result at one single $\theta$ can be misleading.

Hence, the repaired model is searched again at many values of $\theta$:
$$\theta\in\{10^{-6},10^{-4},10^{-3},0.01,0.05,0.1,0.2,0.35,0.5,0.7\}$$
with $\varepsilon$ kept fixed. For each value we store whether a counterexample was found or not (or if the search timed out). The result is reported as this whole curve, and not as one number.

### 6.3 $\varepsilon$ Sweep

Same idea, but for $\varepsilon$, the largest gap we tolerate. The repaired model is searched again at
$$\varepsilon\in\{0.05,0.1,0.2,0.5,1.0\}$$
with $\theta$ kept fixed. A small $\varepsilon$ is strict, a large $\varepsilon$ is lenient. This shows how tight the repair actually is. Example, if a counterexample is found at $\varepsilon=0.05$ but not at $\varepsilon=0.1$, then the worst gap left in the model is somewhere between $0.05$ and $0.1$.

## 7. Metrics

### 7.1 Sensitivity Rate

$1000$ random samples are chosen from per-iteration test dataset, `X_test`. The sensitivity rate is then defined as the fraction of these samples having a flip in output upon changing the sensitive feature set $f\in\mathcal{F}$.

### 7.2 Worst Gap

Worst gap is defined as the ensemble score difference between the counterexample pair, i.e., $E(x_1)-E(x_2)$.

The raw $E(x)=b+\phi(x)^\top v$ ensemble score, before any sigmoid works entirely in margin space. `worst_gap` is a margin-space number for exactly this reason: margins add and subtract linearly, which is what makes the cuts linear constraints in the repair in the first place. Passing the cuts through sigmoid first would make the repair nonlinear.

For reporting the numbers that actually get written into `run.json` and plotted, we convert the raw margin-score to probability-space version:
$$\mathrm{gap\_prob}=\text{sigmoid}(E(x_1))-\text{sigmoid}(E(x_2))$$
computed from the exact same pair. This probability-space number is never fed back into any decision the loop makes it's display-only.

It is signed (and not an absolute value) for two reasons:
- the sign tells us which sample from the pair scored higher, losing the sign would hide the direction of the violation.
- for the default "protected" direction, the search is symmetric in $x_1$ and $x_2$ (swapping them just flips the sign), so by always maximizing the signed gap, one search covers both directions of the flip at once, so, there's no need to separately search for "$x_1$ is lower" as well as "$x_1$ is higher."

### 7.3 Accuracy

Accuracy is defined as the fraction of samples that have the predicted output same as that of the labeled output.

## 8. Experiments

Following are the experiments performed:
1. Single feature: the model is repaired for a single feature of the dataset.
2. Round-robin: the model is repaired on all the features for a given dataset in a round-robin fashion for multiple iterations.
3. Multi-features simultaneously: the model is repaired on multiple features at once instead of repairing the model for one feature at a time.

### 8.1 Ablation: Worst Gap First

Because Ensense doesn't produce optimal but feasible counterexamples, the worst gap vs iterations plot showed a lot of jitteriness in the worst-gap.

To overcome this, an ablation experiment is to start with the largest gap and reduce the gap with iterations, so that Ensense tries to find the counterexample with the largest gap first and the model is repaired on this gap. Slowly reducing the gap fixes the model towards smaller gap.

### 8.2 Ablation: Top-k Leaves

Another ablation experiment performed was to change the weights of the top $k$ leaves with the largest difference instead of changing the weights of all the leaves. But, this experiment didn't provide overall much improvement in the accuracy or sensitivity rate of the model.

This is because the top $k$ leaves are chosen only once, from the very first counterexample, and are then fixed for the rest of the run. But the later counterexamples are usually different pairs, which pass through different leaves. If the cut of a later counterexample does not touch any of the chosen top $k$ leaves, then there is no leaf that is allowed to move for it, so that cut is simply dropped. So, after the first few iterations, most of the new counterexamples are not repaired at all.

### 8.3 Planned: Target Sensitive Region First

Another ablation experiment planned is to target the sensitive region first. Currently, there is no way to ask Ensense to target a region which is densly sensitive, so that fixing a small number of counterexamples from this region fixes the entire sensitive region.