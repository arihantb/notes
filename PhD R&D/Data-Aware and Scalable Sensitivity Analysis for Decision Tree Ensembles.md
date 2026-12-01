## Questions

1. How is this work different from robustness verification? What is the difference between sensitivity analysis and robustness verification? What is this paper actually doing?

### Robustness vs. Sensitivity

Very simple comparison

| Robustness                                      | Sensitivity                                             |
| ----------------------------------------------- | ------------------------------------------------------- |
| Start with a known input x                      | No input is given                                       |
| Search around x                                 | Search over the whole input space                       |
| Can a small perturbation change the prediction? | Can changing only these features change the prediction? |
| Local property                                  | Global property                                         |

Example: For a gender-sensitive model:

**Robustness question**

> For this particular woman whose income is ₹50k and age 30, can a small change in income change the prediction?

**Sensitivity question**

> Does there exist _any_ person for whom changing only gender changes the prediction?


### What does this paper do?

#### Layer 1: Sensitivity Verification

Find whether there exist: $x^{(1)},x^{(2)}$ differing only in selected features and giving sufficiently different predictions.

#### Layer 2: Make the Counterexample Realistic

Among all possible sensitive pairs, prefer pairs that are closer to the data distribution. Do this using:
- a probability/product-of-marginals objective, and
- cavity constraints that prevent the solver from entering empty regions of the dataset.

#### Layer 3: Make the Optimization Efficient

Encode the tree ensemble as a MILP and add solver-oriented optimizations:
- unaffected-leaf constraints
- affected-leaf constraints
- an objective function
- data-aware objectives/constraints

Extend the approach to multiclass ensembles.


2. Give example of theorem 3.2.

Theorem 3.2 says feature sensitivity with only one sensitive feature is NP-hard even when every tree has depth $1$.
The proof transforms Subset Sum into a sensitivity problem.

Reduction:
- Create one Boolean feature per number. Example, $f_1,f_2,f_3$ for the set $\{3,5,7\}$. $f_i=1$ means choose the corresponding number, $f_i=0$ means don't choose it.
- Build depth-$1$ tree. Output:
	- $0$ if $f_1=0$, $3$ if $f_1=1$.
	- $0$ if $f_1=0$, $5$ if $f_1=1$.
	- $0$ if $f_1=0$, $7$ if $f_1=1$.
	So, the sum of these trees is exactly, $3f_1+5f_2+7f_3$.
- Add one special sensitive feature: $f'$. So, now, the output:
	- $-k-0.5$ if $f'=0$.
	- $-k+0.5$ if $f'=1$.
	So, total ensemble output is:
	- $3f_1+5f_2+7f_3-8.5$ when $f'=0$.
	- $3f_1+5f_2+7f_3-7.5$ when $f'=1$.

Why does this solve Subset Sum?
We want feature $f'$ to flip the sign of the subset sum when it is changed. This will prove sensitivity.
So, let sum of any subset be $S$. We want,
- For $f'=0$, $S-k-0.5<0$
	$S<k-0.5$ and because $S$ is an integer, $S\le k$.
- For $f'=1$, $S-k+0.5>0$
	$S>k+0.5$ and because $S$ is an integer, $S\ge k$.
From both, $S=k$.

The $0.5$ creates a tiny interval: $(k-0.5,k+0.5)$ that contains exactly one integer, $k$.
The special feature $f'$ will make the model cross zero if and only if the subset sum is exactly $k$.


3. What is the theorem 3.3 saying? Give example.

Theorem 3.3 says for depth-$1$ trees, if the number of non-sensitive features is bounded by a constant, then the problem is solvable in polynomial time.
Features allowed to change: $F$.
Features we must keep fixed: $\mathcal{F}\ \backslash\ F$.
Theorem says: $|\mathcal{F}\ \backslash\ F|\le k$, for some fixed constant $k$, then the problem is P-time solvable.

Suppose there are $m$ trees.
For one feature $f$, there can be at most $m$ distinct thresholds. Therefore, there are at most $m+1$ relevant intervals.
Example, if a feature appears in the trees with thresholds: $10,20,50$, then, there are $4$ regions:
$$(-\infty,10),[10,20),[20,50),[50,\infty)$$
So, for a feature, the trees using that feature produce only $|S(f)|+1$ distinct relevant outputs.
Now, suppose there are only two non-sensitive features, then, we only need to consider $4^2=16$ combinations.
But if there are $100$ non-sensitive features, each with $4$ intervals, we could have $4^{100}$ combinations. That's exponential.

So, if the number of features that we must keep fixed is a constant, then the number of combinations we have to enumerate is polynomial.
That is why bounded $|\mathcal{F}\ \backslash\ F|$ makes the depth-$1$ problem easy.


4. How is sensitivity independent of data (even the training data) and depends only on the model?

After training the decision tree, the model might be:
$$E(x)=\begin{cases}1\quad x_1<5\\0\quad x_1\ge5\end{cases}$$
Once the tree has been training, its behaviour is completely determined by:
- the split on $x_1$
- the leaf values.

The training data that originally produced this tree is no longer needed to evaluate $E(x)$. So, $x^{(1)},x^{(2)}$ depends only on the function $E$.
Caveat: counterexamples can be arbitrarily far from the true distribution.
The data-aware extension fixes precisely this problem.


5. Give an example of definition 4.1. Also, what is this threshold parameter? Give example.

Definition 4.1 modifies ordinary sensitivity by introducing a utility function:
$$u(x^{(1)},x^{(2)})$$
Find a sensitivity pair, but among all valid pairs, prefer one with maximum utility.
Instead of asking "$\exists$ sensitive pair?", ask "find the sensitive pair with highest $u$", because it looks most like real data.

#### What is utility?

The estimate of how likely an input is according to the dataset.
For a feature $f$, the tree thresholds divide its domain into intervals. Suppose,
$$f<10,\qquad f<20,\qquad f<30$$
Then, we have intervals such as:
$$(-\infty,10),\qquad[10,20),\qquad[20,30)$$
Now, suppose the dataset has $100$ samples:
- $60$ in $[10,20)$
- $30$ in $[20,30)$
- $10$ in $(-\infty,10)$

Then,
$$\pi_f(v)=\begin{cases}0.1\quad v<10\\0.6\quad10\le v<20\\0.3\quad20\le v<30\end{cases}$$
This is empirical marginal-probability calculation.
Assuming the features are independent:
$$\pi(x)=\prod_f\pi_f(x_f)$$
Then the pair utility is:
$$u(x^{(1)},x^{(2)})=\pi(x^{(1)})\pi(x^{(2)})$$
So, a pair consisting of two high-probability points get a larger utility.

#### Threshold $\varepsilon$

It is minimum acceptable utility:
$$u(x^{(1)},x^{(2)})\ge\varepsilon$$
It is different from $g$.
$g$ controls how large the prediction gap must be.
$\varepsilon$ controls how realistic the pair must be. This is optional.


6. How does the paper avoid finding sensitive pairs in the cavities in the dataset? How are they finding/defining the cavity? Give example.

#### Cavity

Imagine 2D feature space:
- $f_i$ on the x-axis
- $f_j$ on the y-axis
We may have a box like:
- $10\le f_i<20$
- $50\le f_j<60$

If there are zero training samples inside this rectangle, then this rectangle is a cavity.
If the solver finds a counterexample pair around which no training data exists, then we want to tell the solver to not search in this empty region.

#### Defining Cavity

A cavity of width $w$ is a box involving $w$ features:
$$\bigwedge_{i=1}^w(l_i\le X_{f_i}<u_i)$$
Instead of arbitrarily choosing the cavity intervals, the bounds $l_i,u_i$ are chosen from the thresholds already appearing in the trees.
This is clever because MILP already knows those thresholds.

#### Finding Cavity

Suppose the cavity is:
$$A=(10\le f_1<20)\land(50\le f_2<60)$$
A data point $x$ is not in this cavity if:
$$\lnot A=(f_1<10)\lor(f_1\ge20)\lor(f_2<50)\lor(f_2\ge60)$$
This clause is given to SAT solver to find a box such that every training point satisfies the negation of the box.
In summary, negation of box is a clause which can be solved by SAT solver.


7. Give example of encoding decision tree ensemble as a set of linear inequalities.

Predicate variable $p_f\in\{0,1\}$.
Suppose the tree has $X_f<10$. Then, $p_f=1\iff X_f<10$.
So, $p_f$ answers if this tree condition is true.

Leaf variable $l_n\in\{0,1\}$ means the input reaches the leaf $n$.

#### Equation 2

Suppose $p_1=(X<10)$ and $p_2=(X<20)$. Then, $p_1=1\implies p_2=1$.
Therefore, $p_1\le p_2$ and so,
$$p_{f1}\le p_{f2}\le\cdots\le p_{fK_f}$$

#### Equation 3

Exactly one leaf should be reached. So, sum of leaf variables must exactly be $1$.
Therefore,
$$l_1+l_2+\cdots+l_N=1$$

#### Equation 4

Suppose the tree is as follows:
```mermaid
flowchart TD
	Condition{"X < 10?"}
	Condition -- YES --> LeafA["leaves A (TSet)"]
	Condition -- NO --> LeafB["leaves B (FSet)"]
```
- If $p_{fk}=1$, then, we must visit any one leaf of $TSet$.
$$\sum_{n\in TSet}l_n=1$$
$$\sum_{n\in FSet}l_n=0$$
- If $p_{fk}=0$, then, we must visit any one leaf of $FSet$.
$$\sum_{n\in TSet}l_n=0$$
$$\sum_{n\in FSet}l_n=1$$

In both cases,
$$1-\sum_{n\in FSet}l_n=p_{fk}=\sum_{n\in TSet}l_n$$
This is for the root node.

#### Equation 5

For non-root internal node, we use
$$1-\sum_{n\in FSet}l_n\ge p_{fk}\ge\sum_{n\in TSet}l_n$$
Suppose the tree is as follows:
```mermaid
flowchart TD
	A{"A: X < 10?"}
	B{"B: Y < 5?"}
	A -- YES --> B
	A -- NO --> Leaf3["leaf 3"]
	B -- YES --> Leaf1["leaf 1"]
	B -- NO --> Leaf2["leaf 2"]
```
If solver chooses $l_1=1$, then $p_A=1$ and also, $p_B=1$. Equation 5 enforces this relationship.

#### Equation 6

Suppose the sensitive feature is $f$. For a counterexample pair, $(x^{(1)},x^{(2)})$, for every predicate that uses a non-sensitive feature, we require $p_{fk}^{(1)}=p_{fk}^{(2)}$. More succinctly,
$$\bigwedge_{p_{fk}^{(1)}\notin\mathcal{V}_F}p_{fk}^{(1)}=p_{fk}^{(2)}$$
Here, $\mathcal{V}_F$ is the set of predicates having sensitive features.


8. Explain with example the equations, UnAff, Aff-bin, Gap-bin and Obj-bin.

The tree ensemble is run twice and so, every variable is duplicated. This is to ensure that the two runs should identical on non-sensitive features but sufficiently different in their outputs.

#### Gap-bin

We want the two predictions to actually be very different. That's what Gap-bin does.

The raw ensemble score is
$$E^{raw}(x)=\sum_nl_nn.val$$
The probability is $P(y=1|x)=\sigma(E^{raw}(x))$. It should be the case that:
- $P(y=1|x^{(1)})\ge0.5+g$
- $P(y=1|x^{(2)})\le0.5-g$
Because sigmoid is monotonic, they can be converted to raw-score constraints:
- $E^{raw}(x^{(1)})\ge\delta$
- $E^{raw}(x^{(2)})\le-\delta$
where $\delta=\sigma^{-1}(0.5+g)$.

Here, $g$ is the gap parameter, it is the minimum probability threshold for data-aware sensitivity.

Example, suppose there are two trees:
```mermaid
flowchart TD
	subgraph Tree 2
		C2{"x < 20?"} -- YES --> L2_1["+1"]
		C2 -- NO --> L2_2["-4"]
	end
	subgraph Tree 1
		C1{"x < 10?"} -- YES --> L1_1["+3"]
		C1 -- NO --> L1_2["-2"]
	end
```
Suppose $x^{(1)}$ reaches
- Tree 1: $+3$
- Tree 2: $+1$
$E^{raw}(x^{(1)})=4$.

Suppose $x^{(2)}$ reaches
- Tree 1: $-2$
- Tree 2: $-4$
$E^{raw}(x^{(1)})=-6$.

For $\delta=2$, our pair satisfies the Gap-bin condition and so is a valid candidate.

#### UnAff

Suppose we are checking sensitivity only to feature $F=\{f_4\}$.
Consider a leaf whose entire path uses only: $f_1,f_2,f_3$ and never $f_4$.
Changing $f_4$ cannot affect whether that leaf is reached.
Such a leaf is called unaffected.

Let $U=\{\text{unaffected leaves}\}$. Then,
$$l_n^{(1)}=l_n^{(2)},\qquad n\in U$$
#### Aff-bin

The complement of $U$ is the set of affected leaves: $A\ \backslash\ U$.
These are the leaves whose paths contain at least one sensitive feature.
It is observed that if the two ensemble outputs must differ by at least $2\delta$, and unaffected leaves contribute exactly the same amount in both runs, then the entire difference must come from affected leaves.

The Gap-bin expression is replaced with:
$$\sum_{n\notin U}(l_n^{(1)}n.val-l_n^{(2)}n.val)\ge2\delta$$
This is Aff-bin.
Note, here, $2\delta$ because that is the smallest possible gap from Gap-bin. $(+\delta)-(-\delta)=2\delta$.

#### Obj-bin

This is objective function (Obj-bin):
$$\max\sum_n(l_n^{(1)}n.val-l_n^{(2)}n.val)$$
MILP solvers use the objective to guide their search. That is why create this objective function, otherwise there is no need for the largest gap, one feasible pair should suffice.

Why MILP solvers require objective function?
Suppose the solver has $1000$ possible directions to explore. The objective tells it to prefer solutions where the first output is much larger than the second. This guides the search towards promising solutions rather than exploring arbitrarily. This substantially improves the runtime.


9. Explain theorem 5.1 with example.

Theorem 5.1 is saying that adding UnAff and Aff-bin does not remove any genuine solutions and does not add fake solutions.
In simple words, old MILP feasible solutions = new MILP feasible solutions after adding the optimizations.
The constraints are logically redundant, but makes the solver faster.

#### Example for UnAff

Suppose a leaf $n$ is unaffected.
Assume for contradiction, $l_n^{(1)}=1$ but, $l_n^{(2)}=0$.
Because exactly one leaf must be chosen in the second tree, some other leaf $n'$ must satisfy $l_{n'}^{(2)}=1$.
For $n$ and $n'$ to be different leaves, their paths must diverge at some node.
That node uses some predicate $p_{fk}$.
But, $n$ is an unaffected leaf, so the feature used at this divergence cannot be sensitive.
Therefore, Equation (6) forces $p_{fk}^{(1)}=p_{fk}^{(2)}$.
But, one run chose the no-branch and the other chose the yes-branch, which requires $p_{fk}^{(1)}\ne p_{fk}^{(2)}$.
Contradiction and so, $l_n^{(1)}=l_n^{(2)}$.

#### Example for Aff-bin

Suppose the total difference is $\text{Total}_1-\text{Total}_2\ge2\delta$.
Split the sum:
$$\sum_{n\in U}(\cdots)+\sum_{n\notin U}(\cdots)$$
For unaffected leaves, $l_n^{(1)}=l_n^{(2)}$. So,
$$\sum_{n\in U}(\cdots)=0$$
Therefore, the entire difference comes from affected leaves:
$$\sum_{n\notin U}(\cdots)\ge2\delta$$
This is exactly Aff-bin. So, Aff-bin is not adding a new requirement. It is simply the same requirement after removing terms that are guaranteed to cancel.


10. Explain section 5.3 in detail, modification in MILP for data-aware search with examples.

#### Probability-based Data-Aware Search

The original Obj-bin was $\max(\text{output difference})$.
But now, we don't care about maximizing the prediction gap, we want the most realistic sensitivity pair.
Replace the Obj-bin with a new objective based on utility:
$$u(x^{(1)},x^{(2)})$$
Recall, $u(x^{(1)},x^{(2)})=\pi(x^{(1)})\pi(x^{(2)})$ and, $\pi(x)=\prod_f\pi_f(x_f)$.
There is a problem. MILP objectives are linear/additive, whereas, $\pi(x)$ is multiplicative.
Trick is to use log:
$$\log\pi(x)=\sum_f\log\pi_f(x_f)$$
Therefore, $\log u(x^{(1)},x^{(2)})=\log\pi(x^{(1)})+\log\pi(x^{(2)})$.
Because log is monotonic, $\arg\max\ u=\arg\max\log u$.
Now, we can maximize the sum instead of the product.

#### Equation 7



#### Cavity-based Search

The probability approach assumes features are independent: $P(x_1,x_2)=P(x_1)P(x_2)$.
This is often false. Hence, instead of saying prefer high-probability areas, we say, at least stay out of obvious empty areas.


11. Explain section 6 in detail with examples.

#### Extension to Multiclass Ensembles

Divide the trees into $C$ groups: $T_0,T_1,\ldots,T_{C-1}$.
Each group is a one-vs-rest classifier for one class.
For class $c$:
$$E^{raw}(x)=\sum_{T\in T_c}T(x)$$
Then, applying the Softmax:
$$P(c|x)=\dfrac{e^{E^{raw}_c(x)}}{\sum_je^{E^{raw}_j(x)}}$$
The predicted class is simply the class with maximum probability.

Suppose we want to find a pair, $x^{(1)},x^{(2)}$, such that:
- $E(x^{(1)})=class\ 0$
- $E(x^{(2)})=class\ 1$
while changing only the sensitive features.
We want more than merely: $P(class\ 0)>P(class\ 1)$.
We want the winning class to have a sufficiently strong margin over the other classes.

Definition 6.1 roughly says, for $x^{(1)}$, the chosen class $c^{(1)}$ must beat every other class by a factor of $g$, and similarly for $x^{(2)}$.

We can't directly use Softmax in MILP because Softmax contains $e^x$ and MILP doesn't naturally handle exponentials.
Suppose $P(c^{(1)}|x)\ge gP(c|x)$.
Using Softmax:
$$\dfrac{e^{E_{c^{(1)}}}}{\sum_je^{E_j}}\ge g\dfrac{e^{E_{c}}}{\sum_je^{E_j}}$$
The denominators cancel: $e^{E_{c^{(1)}}}\ge ge^{E_{c}}$.
Taking log: $E_{c^{(1)}}\ge E_{c}+\ln g$.
Define $\eta=\ln g$.

#### Gap-multi

For $x^{(1)}$, we require:
$$E^{raw}_{c^{(1)}}(x^{(1)})>E^{raw}_c(x^{(1)})+\eta$$
for every other class $c$, and similarly for $x^{(2)}$.
That's Gap-multi.

#### Aff-multi

Many leaves are unaffected by the sensitive features.
Therefore, their contribution is unchanged between $x^{(1)}$ and $x^{(2)}$.
Remove those terms and keep only the affected leaves.
This give Aff-multi.
It's structure is: change in class $c^{(1)}$ $+$ change in class $c^{(2)}$ $>$ $2\eta$.

Example, suppose there are $3$ classes: $A,B,C$.
We want $x^{(1)}\to A$ and $x^{(2)}\to B$.
So, $c^{(1)}=A$ and $c^{(2)}=B$.

Gap-multi says, for $x^{(1)}$, class $A$ must beat every other class by at least $\eta$: $E_A(x^{(1)})>E_B(x^{(1)})+\eta$
and for $x^{(2)}$, class $B$ must beat every other class by at least $\eta$: $E_B(x^{(2)})>E_A(x^{(2)})+\eta$

Adding all:
$$[E_A(x^{(1)})-E_B(x^{(1)})]+[E_B(x^{(2)})-E_A(x^{(2)})]>2\eta$$
Rearranging:
$$[E_A(x^{(1)})-E_A(x^{(2)})]+[E_B(x^{(2)})-E_B(x^{(1)})]>2\eta$$
This is exactly, change in class $c^{(1)}$ $+$ change in class $c^{(2)}$ $>$ $2\eta$.

The sensitive-feature change must make the score of the first winning class go up/down appropriately and make the second winning class go in the opposite direction with their combined effect exceeding $2\eta$.

#### Obj-multi

The new Obj-multi analogous to Obj-bin is:
$$\max\left[\text{class-}c^{(1)}\ \text{advantage}\ +\ \text{class-}c^{(2)}\ \text{advantage}\right]$$
This is Obj-multi.

#### Theorem 6.2

Theorem 6.2 says adding Aff-multi doesn't change the feasible solutions of the original multiclass MILP. This is exactly analogous to theorem 5.1.
This is because, the unaffected leaves cancel because they are identical between the two runs.
What remains is exactly the affected-leaf expression in Aff-multi.

---
### Current Situation

The current work primarily solves the problem of finding realistic sensitivity witnesses for a fixed tree ensemble. The next step would be to determine which of those sensitivities are actually undesirable and to use that information to modify the training process so that undesirable sensitivity is reduced.

### Research Questions

- RQ1: How can we determine whether a sensitivity counterexample represents a valid intervention with respect to the data distribution, feature dependencies, and domain constraints?
- RQ2: Can valid undesirable sensitivity counterexamples be transformed into effective training signals for improving decision-tree ensembles?
- RQ3: What sensitivity-regularized training objective appropriately balances predictive performance against undesirable sensitivity?
- RQ4: How can the resulting sensitivity-aware training problem be solved efficiently and scalably using exact, approximate, or hybrid optimization techniques?

$$\begin{gathered}
\boxed{\text{What constitutes a valid/undesirable sensitivity?}}\\
\downarrow\\
\boxed{\text{Can we use those valid violations to improve the training data/model?}}\\
\downarrow\\
\boxed{\text{Can we formulate this improvement as a training objective?}}\\
\downarrow\\
\boxed{\text{Can we optimize that objective efficiently?}}
\end{gathered}$$

Overall idea: Develop a closed-loop, data-aware sensitivity-aware training framework for decision-tree ensembles that detects valid undesirable sensitivity, feeds the resulting counterexamples back into learning, and iteratively reduces such sensitivity while preserving predictive performance.


## Ideas

Validity of counterexamples can be broken down into three parts:
1. Is the counterexample realistic? ($\text{age}=250$)
2. Is the counterexample even possible? ($\text{age}=25,\text{experience}=30$)
3. Is the counterexample desirable? ($\text{gender}=\text{male}$ vs. $\text{gender}=\text{male}$)

Types of features:
- Protected Features (changing these must not flip the output): gender, race, etc.
- Monotone Features (changing these may flip the output, but only in one direction): income, debt, etc.
- Everything else is free, we analyse them statistically.


### RQ1: Validity

Current work's utility function asks if the pair came from the data. It estimates feature-wise probabilities and under independence, uses
$$\pi(x)=\prod_f\pi_f(x_f)$$
Then, $u(x^{(1)},x^{(2)})=\pi(x^{(1)})\pi(x^{(2)})$.
But, "likely under the data" and a "valid counterfactual" are not necessarily identical.


#### Idea 1: Marginal Probability

For each discrete feature, $P(X_f=v)$ and continuous feature, $P(l<X_f<u)$. Then,
$$\text{Validity}(x)=\prod_fP(X_f\in\text{region}_f)$$
This is already there in the current work. But, the work uses it as a preference to try to find a realistic pair. We can change it to a hard rule, i.e., only realistic pairs are allowed ($\pi_f(x_f)\ge\varepsilon$).
Preferences let bad pairs through. Rules do not.

**Example:** If the dataset has
- $70\%$ people aged $20-40$
- $20\%$ aged $40-60$
- $10\%$ aged $60+$
then, $\text{age}=30$ gets a higher probability score than $\text{age}=70$.


#### Idea 2: Joint Probability

Instead of $P(x_{f_1})P(x_{f_2})$, use $P(x_{f_1},x_{f_2})$.

Techniques to estimate the joint distribution (issue: none of them are linear, so can't go inside the solver):
- Bayesian networks
- Graphical models
- Gaussian models for continuous variables
- Kernel density estimation
- Autoregressive models

**Example:** Individually
$$P(\text{age}=25)=0.1,\qquad P(\text{income}=50L)=0.1$$
Their product says $0.01$. But perhaps,
$$P(\text{age}=25,\text{income}=50L)=0.0001$$
Their combination is actually very unusual.
To encode this as linear equations and compatible with solver, look at Chow-Liu algorithm.


#### Idea 3: Conditional Probability

Instead of $P(x_f)$, use $P(x_f^{(2)}\ |\ x_{-f})$. Here, $x_{-f}$ means all other features except $x_f$.
In the current work, $u=\pi(x^{(1)})\pi(x^{(2)})$. So, all the shared features get counted twice and only the flipped feature differs.
$$u=\pi(x^{(1)}_{-f})^2\pi(X^{(1)}=v)\pi(X^{(2)}=\bar{v})$$
So, the utility is pushing hardest on making the unchanged features typical. But, the non-sensitive features is same for both points, so it doesn't matter much. What we actually care about is whether the flip makes sense.
What we can do instead:
$$u=\pi(x^{(1)}_{-f})\cdot P(X^{(1)}=v|x^{(1)}_{-f})\cdot P(X^{(2)}=\bar{v}|x^{(1)}_{-f})$$

**Example:** Original person:
- age: $25$
- education: $\text{PhD}$
- occupation: $\text{professor}$
- income: $50L$
- gender: $\text{male}$
If we change the gender to $\text{female}$, is the sample plausible given everything else. This is, if,
$$P(\text{gender}=\text{female}\ |\ \text{age},\text{education},\text{occupation},\text{income})$$
is reasonable, then the intervention is data-supported.


#### Idea 4: Nearest-neighbour Validity

For a candidate counterexample $x$, calculate:
$$d(x,D)=\min_{z\in D}d(x,z)$$

If $x$ is very far from every training point, reject it.

Techniques:
- Euclidean distance
- Manhattan distance
- Mahalanobis distance

Issue for distance based approach is with categorical features. For categorical features we can use Gower distance or HOEM.

We can find boxes that cover where the data actually lives. Then tell the solver to find the counterexample which sits inside this box. This is exactly the mirror image of the current work's cavity idea. This is cleaner because there are always more holes than data boxes.

**Example:** Let the solver produce
$$x=(\text{age}=86,\text{income}=10L,\ldots)$$

Nearest training point has $\text{age}=40$, then, that is suspicious.
If instead it produces $\text{age}=46$ and the nearest training point is $\text{age}=45$, then that's much more plausible.

This can be improved by using kNN.


#### Idea 5: Causal Validity

A causal method asks, "could this feature actually be changed while keeping the other features fixed?"

**Example:** Suppose $\text{education}\implies\text{income}$. If we change $\text{education: B.Tech}\to\text{PhD}$ while keeping income exactly unchanged, that might be an unnatural counterfactual.
A causal model might say $\text{education}\implies\text{income}$, so changing education should potentially change income too.

So, the sensitivity pair shouldn't necessarily be
$$(\text{age},\text{income},\text{education}_1),\qquad(\text{age},\text{income},\text{education}_2)$$

Techniques:
- Structural causal models
- Causal DAGs
- Causal Bayesian networks

But, this is not in alignment with the concept of sensitivity mentioned in the current work. Because, it requires that $x^{(1)}$ and $x^{(2)}$ are identical on every feature except the flipped one. Also, the issue is that causal DAGs are not available in general for most of the datasets.
We can change the current work's definition of sensitivity to allow a declared set of features to move along with the intervention. This can be a future work for later.


#### Idea 6: Active Learning

Let solver generate $1000$ candidate sensitivity pairs out of which $700$ valid and $300$ invalid. Then, we can train a model $V(x^{(1)},x^{(2)})\to[0,1]$.
Then, future sensitivity search can use $V$. This is active learning.

Here, we don't learn the validity from human labels, instead we run the expensive validity checks offline on many candidates. Then train a model to imitate those decisions quickly.
We train that validity model as a decision tree ensemble, because then, it can be combined with other decision tree ensemble for solver. Hence, fully linear.


#### Idea 7: Type Validity

These are simple forced constraints:
- integer features must be integers (solvers do this natively)
- one-hot categories must sum exactly to $1$
- hard ranges ($0\le\text{age}\le120$)

Functional dependencies: Disallow contradictory flips. Suppose flipping a sensitive feature $f_i$ contradicts with non-sensitive feature $f_j$.
Simple domain rules: Things like $\text{experience}\le\text{age}-18$ are plain linear inequalities. We can put them directly into the solver.


To measure whether validity is working:
- score generated counterexamples with a density model trained on data and report the average.
- hand-write a domain rule list for the dataset and report what fraction of counterexamples break the rules.
- build a small synthetic dataset where we know the truth by construction and check that the methods agree.


### RQ2

Can the valid undesirable sensitivity counterexamples be transformed into effective training examples?


#### Idea 1: Data-Aware Feedback Mechanism

Current work already works with counterexample regions. A region is a whole chunk of input space where the model behaves identically. So, we can:
- find the bad region.
- look for training points that live inside these regions or right next to it.
- increase the weights of those points during retraining.


#### Idea 2: Pairwise Consistency Training

Instead of treating $x^{(1)}$ and $x^{(2)}$ as two unrelated training samples, explicitly tell the model that these two inputs should have similar predictions.
Suppose for the loan model, domain knowledge says that gender should not affect this loan decision. Then, we would want:
$$E(x^{(1)})\approx E(x^{(2)})$$
Add a pairwise loss:

$$L_\text{pair}=(E(x^{(1)})-E(x^{(2)}))^2$$
Then:
$$L=L_\text{classification}+\lambda L_\text{sens}$$

There is one issue: XGBoost's training loop looks at one row at a time. It computes gradient for row $1$, row $2$, so on. We can write a custom objective in XGBoost that for each pair, gradient contributes to both rows involved.
Example: 


#### Idea 3: Counterexample Guided Retraining

CEGR could make use of top-$k$ worst counterexamples for retraining.
The basic loop would be
$$\text{Train}\to\text{Verify}\to\text{Counterexample}\to\text{Retrain}\to\text{Verify}\to\cdots$$
Violation score:
$$V(x^{(1)},x^{(2)})=E(x^{(1)})-E(x^{(2)})$$
where, $E(x^{(1)})\ge\delta$ and $E(x^{(2)})\le-\delta$.

Instead of asking $\exists$ sensitivity pair to MILP, we ask
$$\max V(x^{(1)},x^{(2)})=\max E(x^{(1)})-E(x^{(2)})$$
This is similar to Obj-bin + Gap-bin in the current work. We can also utilize the current work's Obj-bin as a sensitivity oracle which gives us counterexamples for our CEGR loop.

Stopping condition for CEGAR:
- No valid sensitivity violation larger than $\varepsilon$ remains: $\max\text{ValidViolation(T)}\le\varepsilon$.
- Sensitivity threshold: $\text{SensitivityRate}(T)\le1\%$.
- Stop if accuracy degrades: $\text{Accuracy}<A_\min$.
- Negligible improvements: $\text{Sensitivity}_{t-1}-\text{Sensitivity}_t<0.001$.
- Maximum iterations: $t=50$.

To update the model:
- retrain with pairwise loss/contrastive loss
- add counterexamples
- modify leaf values with MILP
- prune branches
- change thresholds

Downside: this may not converge. Fixing violation $A$ can create violation $B$ and fixing violation $B$ can bring back $A$.
A mitigation would be to keep the Pareto checkpoint (best model so far) on the accuracy vs. sensitivity trade-off.


#### Idea 4: Adding Constraints

Suppose $x^{(1)},x^{(2)}$ should produce the same output. Instead of modifying the dataset, we can add model-training constraints:
$$|E(x^{(1)})-E(x^{(2)})|\le\varepsilon$$
and apply this to whole set of pairs or whole regions and not just one pair. The model cannot continue assigning those two scores. It must modify something. This might mean, changing:
- leaf values
- thresholds
- tree structure
- which trees contribute

Example of changing the leaf values: Generally, a decision tree ensemble computes its answer based on the value of whichever leaf each tree lands in. Now, freeze the tree structure and change only the values of the leaves.
Since the structure is frozen and the inputs are fixed, we already exactly which leaves each input lands in.
Suppose $x^{(1)}$ lands in leaves $1,4,7$ and $x^{(2)}$ lands in leaves $2,4,7$. The sensitivity becomes:
$$|(v_1+v_4+v_7)-(v_2+v_4+v_7)|\le\varepsilon$$
this simplifies to $|v_1-v_2|\le\varepsilon$. This is plain linear constraint on the leaf values. This becomes an MILP constraint.
The full formulation can be:
$$\min(\|v-v_\text{original}\|^2+L_\text{sens})$$
subject to $|E(x^{(1)})-E(x^{(2)})|\le\varepsilon$.


#### Idea 5: High Violation + High Diversity Counterexamples

If suppose the solver finds the following pairs:
- violation = $10$
- violation = $9.9$
- violation = $9.8$
then, they may all be essentially the same point. We want high violation + different regions of the data space.

A general approach would be to generate many candidates and for each pair calculate $V_i$ (violation) and a distance $D(i,j)=\text{distance}((x^{(1)},x^{(2)})_i,(x^{(1)},x^{(2)})_j)$, then select the candidates greedily:
- choose the one with highest violation
- among the remaining candidates, choose the one sufficiently far from the selected one
- repeat

We can formulate this as (max dispersion problem):
$$\max\sum_iV_i+\lambda\sum_{i<j}D(i,j)$$
or use k-means clustering of counterexamples.

Other alternative (no good cuts):
- solver finds a counterexample in a particular region
- add a constraint where the solver will not give a counterexample in that region again
- resolve to find another counterexample


#### Idea 6: Sensitivity Guided Split Selection

This is more tree-specific.
During tree construction, we can penalize splits that create problematic boundaries.
So sensitivity information influences where the tree is allowed to split.
For example, suppose the tree is
```mermaid
flowchart TD
	Condition{"Gender?"}
	Condition -- Male --> LeafA["+2"]
	Condition -- Female --> LeafB["-2"]
```
​If gender is a sensitive feature, then that's potentially problematic. So, we can penalize some splits.
During the tree construction, define
$$L=L_\text{classification}+\lambda L_\text{sensitive-split}$$
$L_\text{sensitive-split}$ can be number of splits on protected features. In that case penalty for above tree would be $1$.
Question: can per-split penalties capture ensemble-level effect?


#### Idea 7: Sensitivity Guided Pruning

Train a normal tree.
Then identify branches responsible for violations.
If this causes undesirable sensitivity, remove/restructure the branch. Because a branch might contain information that is unnecessary or redundant.

Issue: pruning a branch changes the prediction for every example that was routed through it, not just the sensitive ones. This might affect accuracy.


#### Idea 8: Ensemble-level Feedback

A sensitivity violation may arise from several trees collectively. Changing one feature may alter several trees simultaneously. Instead, we can identify which trees contribute most to the violation:
$$T(x^{(1)})-T(x^{(2)})$$
and then sort the trees by that number and then repair the top-$k$ out of those. This is cheap to implement and can give a nice ablation experiment (repairing $10\%$ of trees shows $50\%$ improvement).


### RQ3

The basic idea is:
$$L=L_\text{prediction}+\lambda L_\text{sens}$$
But the issue is that there is no global objective ($L_\text{sens}$) to modify. XGBoost builds the trees greedily, one split at a time where each split is chosen by a local score.
So, for every loss idea, there are only three posibilities:
1. Loss(A): a custom XGBoost objective. This requires us to compute a gradient and second derivate per row.
2. Loss(B): a post-hoc optimization over leaf values, with structure frozen.
3. Loss(C): a soft, differentiable tree trained by gradient descent.
If the loss fits none of these three, then it is not usable.


#### Idea 1: Reducing Number of Violations

The simplest idea would be to count the number of violations.

**Example:** Suppose there are $1000$ candidate interventions of which $50$ are violations, then, $L_\text{sens}=50$ and the goal would be $50\to30\to10\to0$.
The problem here is that counting is not differentiable and potentially difficult to optimize.
So, instead of optimizing on this metric, we can define this as an evaluation metric.


#### Idea 2: Violation Magnitude

Instead of counting violations, penalize their strength. For binary classification:
$$L_\text{sens}=(E(x^{(1)})-E(x^{(2)}))^2$$
This distinguishes 'prediction barely changes' from 'prediction changes drastically'.
This works for all three losses: Loss(A), Loss(B) and Loss(C).


#### Idea 3: Worst Case Sensitivity

Make the worst valid sensitivity as small as possible:
$$L_\text{sens}=\max_{(x^{(1)},x^{(2)})\in\mathcal{V}}(E(x^{(1)})-E(x^{(2)}))^2$$
where $\mathcal{V}$ is the set of valid counterexamples.
Then,
$$\min_TL_\text{classification}(T)+\lambda\max_{(x^{(1)},x^{(2)})\in\mathcal{V}}V(T,x^{(1)},x^{(2)})$$
This is expensive because every single training iteration needs a full MILP solve. This is similar to adversarial training.


#### Idea 4: Average Sensitivity

Instead of worst case, we ask on average, how sensitive is the model:
$$L_\text{sens}=E_{(x^{(1)},x^{(2)})\sim D}V(x^{(1)},x^{(2)})$$
We can compute average sensitivity without any solver:
- take $1000$ real samples from the dataset
- flip each one's sensitive feature (e.g. gender)
- measure how much the prediction changed
- average it


#### Idea 5: Data Weighted Sensitivity

Just like the utility in the current work, we give each counterexample a normalized data-validity weight: $w(x^{(1)},x^{(2)})$.
Then,
$$L_\text{sens}=\sum_{(x^{(1)},x^{(2)})\in\mathcal{V}}w(x^{(1)},x^{(2)})\cdot V(x^{(1)},x^{(2)})$$
So, a highly realistic violation gets a large penalty, whereas an extremely unrealistic one gets almost no penalty.


#### Idea 6: Feature Specific Penalties

Different feature types can have different importance:
$$L=L_\text{prediction}+\sum_f\lambda L_{\text{sens},f}$$
Here, $\lambda$ can be either of three:
- for protected features: $\lambda_p$
- for monotone features: $\lambda_m$
- for free features: $\lambda_f$
This allows domain-specific control.

**Example:** Suppose $\lambda_p=10$ and $\lambda_m=1$. Then, protected features sensitivity is penalized ten times as strongly. $\lambda$ can be treated as a hyperparameter and tuned using validation data.


#### Idea 7: Monotonic Sensitivity

Not every sensitivity is supposed to disappear. For example, we would want
$$\text{income}_1\ge\text{income}_2\implies\text{prediction}_1\ge\text{prediction}_2$$
So the regularizer can penalize wrong-direction sensitivity, rather than all sensitivities.

We can define:
$$L_\text{sens}=\max(0,E(x_\text{low})-E(x_\text{high}))$$
This penalizes sensitivity in the wrong direction.

**Example:** $\text{income}:\ 10L\to12L$ causes $\text{approval}:\ 1\to0$.
Then, this is a monotonicity violation.


#### Idea 8: Contrastive Loss

A simple contrastive loss:
For a pair that should be similar:
$$L_\text{sens}=(E(x^{(1)})-E(x^{(2)}))^2$$


#### Idea 9: Learn Regularization Rate (Experimental)

Instead of manually choosing $\lambda$, trace a Pareto graph on accuracy vs. sensitivity.
Then select a desired operating point.


#### Idea 10: Optimization over Tree Ensembles

Instead of
$$L=L_\text{classification}+\lambda L_\text{sens}$$
we can use
$$\min_TL_\text{classification}(T)$$
subjected to $\text{Sensitivity}(T)\le\varepsilon$.
Find the most accurate model subject to an acceptable sensitivity threshold.
We can either:
- sweep $\lambda$ by building the Pareto curve and picking the point that meets the sensitivity threshold.
- start with some $\lambda$, if sensitivity is over threshold then increase $\lambda$, otherwise decrease it.


#### Summary

**Count:**
$$L_\text{sens}=\#\text{violations}$$
**Magnitude:**
$$L_\text{sens}=\sum_iV_i$$
**Worst Case:**
$$L_\text{sens}=\max_iV_i$$
**Data Weighted:**
$$L_\text{sens}=\sum_iu_iV_i$$
**Protected-feature Weighted:**
$$L_\text{sens}=\sum_{f\in F_\text{protected}}\lambda_fL_f$$
**Pairwise Consistency:**
$$L_\text{sens}=\sum_{(x^{(1)},x^{(2)})}(E(x^{(1)})-E(x^{(2)}))^2$$


### RQ4

Suppose we have
$$\min_TL_\text{prediction}(T)+\lambda L_\text{sens}(T)$$
That's potentially extremely difficult. How can we solve this without spending forever?


#### Idea 1: Exact MILP

This is an extension to the current work.
Encode:
- tree structure
- leaf variables
- sensitivity pairs
- validity constraints
- training decisions
Then solve jointly. This means, we can make some model parameters variables too. For example, $v_i$ (value of leaf $i$).
Instead of fixed $v_i=2$, we let $v_i\in[-M,M]$.
Then, MILP simultaneously chooses the input pair, the leaf paths, potentially the leaf values.

But the issue is that making the tree structure into solver variables is a known research area called optimal decision tree learning ([Bertsimas & Dunn, Verwer & Zhang, Aghaei et al.](https://arxiv.org/pdf/2602.02173)). The current state-of-the-art handles roughly depth $3$ or $4$ on a single tree with modest feature counts.


#### Idea 2: Cutting Plane / Constraint Generation

A cutting plane here means a constraint added to the optimization problem after discovering that the current solution violates something.

A situation would be that we have infinitely many possible bad pairs. We cannot write constraints for all of them (semi-infinite programming). This has a standard method for it called cutting planes.
A cut says these specific leaves must satisfy this relationship. This is meaningful only when the tree structure is frozen. So, if we retrain the trees all the accumulated cuts refer to leaves that no longer exist. So, cutting planes only work with frozen structure. Hence, they work only with leaf repair.

A natural optimization strategy would be to start with a linear program over leaf values (call it as master problem) then finding a sensitivity violation and then add it as a new constraint to the master problem. Repeat this iteratively until no violation exists, then we have a certificate.
$$\text{solve}\to\text{find violation}\to\text{add constraint}\to\text{solve again}$$
We can add a constraint like
$$E(x^{(1)})-E(x^{(2)})\le\varepsilon$$



#### Idea 3: MILP + SMT Alternative

Current work already uses MILP for sensitivity and SMT for finding data-empty cavities.
Similarly, we can use MILP for candidate violation and can also feed constraints as simple linear inequalities into it, and use SMT for things MILP can't handle natively, such as constraints that are logical or disjunctive, which do not linearize cleanly.
And when SMT does reject a pair, we can add a no-good cut back into the MILP so that the same region is never proposed again.



#### Idea 4: Branch and Bound Guidance

This is more optimization-specific.
The current work already improves MILP performance through constraints like UnAff and Aff-bin. We can investigate if data density/validity information guide the MILP branch and bound process.
For example, don't branch heavily into this low-density area. Give high priority to features whose density varies a lot (so that solver resolves them early), and low priority to branching into sparse regions.


#### Idea 5: Warm Start MILP

Suppose the previous iteration gave $x^{(1)},x^{(2)}$. After retraining, the previous solution may still be close to a new violation.
This is because, in a leaf-repair loop, the structure never changes. So the previous counterexample is still a legal point in the new problem. So, every structural constraint it satisfied in previous iterations, it still satisfies them. Only the leaf values changed.

This means, warm start could be very effective here, much more than in a loop where we retrain from scratch.

So, give the MILP solver the previous solution as an initial feasible/near-feasible solution.
This can be particularly useful in the iterative training loop (CEGR) because successive models may be similar.
Things we can warm start:
- previous counterexample
- previous leaf assignments
- previous cavity
- previous objective value


#### Idea 6: Differentiable Approximation

There has already been some work around making the decision tree continuous and differentiable:
- [Soft Decision Trees (Frosst & Hinton)](https://arxiv.org/pdf/1711.09784)
- [NODE (Neural Oblivious Decision Ensembles)](https://arxiv.org/pdf/1909.06312)
- [Tree Ensemble Layer (Hazimeh et al.)](https://arxiv.org/pdf/2002.07772)
- [Deep Neural Decision Trees](https://arxiv.org/pdf/1806.06988)

The known problem with all soft tree methods is when we harden the soft tree back into a real tree, the guarantees break.
We can train soft trees then harden them back, then verify using the current work and then repair the leaves gives a certified guarantee. This is a direction worth exploring as a future work.


#### Idea 7: Hybrid Solver

A practical architecture:
- Data model handles: $\text{Validity}(x^{(1)},x^{(2)})$.
- SMT handles: $\text{DomainValid}(x^{(1)},x^{(2)})$.
- MILP handles: $\text{TreeSensitivity}(x^{(1)},x^{(2)})$.
- ML-based training handles: $L_\text{classification}$.

Architecture:
$$\begin{gathered}
\text{linear validity constraints}\\
\downarrow\\
\text{compile them into MILP}\\
\downarrow\\
\text{MILP proposes a candidate}\\
\downarrow\\
\text{SMT checks the logical constraints}\\
\downarrow\\
\text{if reject: add no-good cut, loop back}\\
\text{if accept: send to repair}
\end{gathered}$$


#### Extra Idea 1: Multimodal

We can build two models, validity model:
$$V(x^{(1)},x^{(2)})$$
and sensitivity model:
$$S_T(x^{(1)},x^{(2)})$$
Then, search for
$$\max_{x^{(1)},x^{(2)}}V(x^{(1)},x^{(2)})\cdot S_T(x^{(1)},x^{(2)})$$
but, solver can't handle product, take log:
$$\max_{x^{(1)},x^{(2)}}\log V(x^{(1)},x^{(2)})+\log S_T(x^{(1)},x^{(2)})$$


#### Extra Idea 2: Distinguished Counterexamples

Types of counterexamples:

|                                                                       | Legitimate change     | Undesirable change |
| --------------------------------------------------------------------- | --------------------- | ------------------ |
| **Malformed** ($\text{age}=200,\text{edu-num}=13.5$)                  | throw away            | throw away         |
| **Impluasible** ($\text{age}=25,\text{edu}=\text{PhD},\text{exp}=40$) | throw away            | throw away         |
| **Plausible**                                                         | keep but do not train | train              |
 
Example: $\text{gender}:\ M\to F$ is an undesirable change which changes the loan prediction while everything else stays fixed.
These would be the counterexamples against which we would want to train the model against.

Malformed counterexamples are caught by type constraints (cheap to compute and are exact).
Implausible counterexamples are caught by density (expensive to compute but are approximate).


#### Extra Idea 3: Fairness vs. Sensitivity as Pareto Optimality (Experimental)

Train multiple models with $\lambda=0,0.01,0.1,1,10$, then plot accuracy vs. sensitivity. Then, determine whether there is a 'knee'.


## Counterexample-Guided Sensitivity-Aware Learning

Given a trained decision tree ensemble, formally search for data-valid counterexamples in which an undesirable feature change alters the prediction. Use these counterexamples as constraints or training signals, retrain the model and repeat until the model satisfies a specified sensitivity budget while maintaining predictive accuracy.

Mathematical model:
$$\begin{gathered}
D_t\\
\downarrow\\
\text{Train}(D_t)\to T_t\\
\downarrow\\
\arg\max_{(x^{(1)},x^{(2)})\in\mathcal{V}}V(T_t,x^{(1)},x^{(2)})\\
\downarrow\\
\text{valid undesirable counterexample}\\
\downarrow\\
\text{training constraints}\\
\downarrow\\
T_{t+1}\\
\downarrow\\
\text{repeat}
\end{gathered}$$

Explanation:
- $D$ is training dataset, $T=\text{Train}(D)$ is a decision tree ensemble.
- $\mathcal{V}(D)$ is set of pairs satisfying $x^{(1)}_{-f}=x^{(2)}_{-f}$, where $-f$ are all the non-sensitive features except the sensitive feature $f$. Both pairs are type-valid, satisfy domain constraints, their plausibility $\ge\varepsilon$.
- $\text{DomainValid}(x^{(1)},x^{(2)})=1$.
- $V(T,x^{(1)},x^{(2)})=|E_T(x^{(1)})-E_T(x^{(2)})|$.
- Find the worst violation: $(x'^{(1)},x'^{(2)})=\arg\max_{(x^{(1)},x^{(2)})\in\mathcal{V}}V(T,x^{(1)},x^{(2)})$.
- Sensitivity loss: $L_\text{sens}(T)=V(T,x'^{(1)},x'^{(2)})$ or $L_\text{sens}(T)=\sum_{(x'^{(1)},x'^{(2)})\in\mathcal{V}}u(x'^{(1)},x'^{(2)})\cdot V(T,x'^{(1)},x'^{(2)})$.
- Train: $T'=\arg\min_T[L_\text{classification}(T)+\lambda L_\text{sens}(T)]$.
- After training: $T_0\to T_1\to\cdots$ and each time recompute $(x'^{(1)},x'^{(2)})$.
- Run until $V_\text{worst}\le\varepsilon$ or accuracy falls below some threshold.
- Termination: no valid, undesirable $(x^{(1)},x^{(2)})$ with gap greater than $\varepsilon$ exists for $T$.


## Stages of Implementation (Roadmap)

Treat the ensense as sensitivity oracle that output counterexample pairs.

### Stage 0: Infrastructure and Baseline

Metrics:
- sensitivity rate
- worst valid violation gap
- accuracy
- $\ell_2$ distance to nearest data
- runtime

Baselines:
- Plain XGBoost
- XGBoost with the protected feature deleted
- XGBoost with monotone constraints
- Reweighing fairness method


### Stage 1: Cheap Validity

Type validity, functional dependencies, linear domain rules, hard threshold on current work's existing marginal density.

#### Deliverable

Current work emits malformed counterexamples and this work does not.
Standalone component.


### Stage 2: Leaf Repair with Cut Generation

Frozen structure, leaf values as LP variables, current work as separation oracle, no-good cuts for diversity, warm starts throughout.

#### Deliverable

A certified $\varepsilon$-insensitive model, plus the measured accuracy cost, plus the Pareto curve.


### Stage 3: Training

Sampled average sensitivity as a custom XGBoost objective.

#### Deliverable

A head-to-head comparison between:
- train sensitivity-aware from the start or
- train normally and repair afterwards.
which is cheaper, generalizes better.


### Stage 4: Depth

Chow-Liu pairwise joint density inside the MILP. Tree-based validity model as extra trees. Branch-and-bound priority tuning. Scaling to $800$ trees (as per current work). The soft-tree route.


Limitations:
- The repair loop may not terminate (fixing $A$ creates $B$, fixing $B$ creates $A$)
- Repair may not generalize past the counterexamples we trained on
- Proxy features survive any protected-feature restriction
- Leaf-only repair may be expressively insufficient on some models
- Exact worst-case search per iteration may simply be too slow