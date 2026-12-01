### Limitations

DeepPoly is an incomplete verifier: a failed proof doesn't mean the network is not robust, it means, the abstraction was too loose.
On CNN, DeepPoly is slower than DeepZ, because zonotopes exploit sparsity of convolution affine expressions better.
Rotation verification needs heavy refinement (220 batches * 300 sub-parts).

### My Understanding

The conceptual core is that robustness is a relational property (class x beats class y), but the abstraction is point-wise as it bounds each variable separately. The two mechanisms are back-substitution (which re-discovers correlations by cancelling shared terms) and the difference-variable trick (which turns the relational question into a point-wise one). The whole design philosophy is precision-scalability trade-off. The triangle vs Zonotope in ReLU (bets DeepZ).

### Critique

Inconsistent notations. For example, in the Figure $4$, ReLU is drawn as $x_j=\max(0, x_i)$, so $x_i$ is the input ($x$-axis) and $x_j$ is the output ($y$-axis). The line $x_j=\lambda\cdot x_i+\mu$ reads: *output = slope $\cdot$ input + intercept*, whereas, in Section $4.1$ (the formal transformer), the ReLU is $x_i\gets\max(0, x_j)$. So $x_j$ is the input, $x_i$ is the output. The constraint $x_i\le u_j(x_j-l_j)/(u_j-l_j)$ reads: output $\le$ (a linear expression in the input).

The lower polyhedral constraint should be represented as $a_i^\ge$ rather than $a_i^\le$ and vice versa.

### Comparison

**Core idea**

- _DeepPoly_: framed as **abstract interpretation**. Each neuron carries a lower/upper polyhedral (linear) constraint plus concrete interval bounds, in a formal abstract domain with soundness/invariant proofs.
- _CROWN_: framed as **linear relaxation + backward bound propagation**, bounds each neuron's output by linear functions of the inputs, derived through backward substitution.

**Relaxation of nonlinearities**

- _DeepPoly_: chooses between two single-lower-bound ReLU triangles (Fig. $4$ b/c) by minimum area; the lower-bound slope $\lambda\in\{0,1\}$.
- _CROWN_: allows an **adaptive lower-bound slope** (any $\alpha$), slightly more general parametrization of the same relaxation.

**Bound computation**

- Both use **back-substitution / backward propagation** to tighten bounds by expressing a neuron in terms of earlier layers, mechanically the same operation under different names.

**Activations**

- _DeepPoly_: explicit transformers for ReLU, **sigmoid, tanh, and max-pool**.
- _CROWN_: presented generally for **any function with linear upper/lower bounds**, including sigmoid/tanh; the original framing is more abstract about the activation.

**Soundness under floating point**

- _DeepPoly_: explicitly handles floating-point rounding (interval coefficients, outward rounding), a deliberate emphasis.
- _CROWN_: the original paper works in exact arithmetic; floating-point soundness is not its focus.

**Distinctive contributions**

- _DeepPoly_: the **rotation-robustness** verification via trace partitioning is unique; positions itself within the abstract-interpretation lineage (AI², DeepZ).
- _CROWN_: emphasizes a **general, efficient framework** and dual-norm certification proofs; became the foundation for a large downstream family (CROWN-IBP, α-CROWN, β-CROWN, auto_LiRPA).

**Lineage / impact**

- _DeepPoly_ → ERAN toolkit.
- _CROWN_ → the LiRPA / α,β-CROWN line, which dominates later verification competitions (VNN-COMP).