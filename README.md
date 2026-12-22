# Complete Resolution of Open Problem 17 (Basheer–Ahmad–Ali 2022)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5016](https://img.shields.io/badge/unsolved--science-PR%20%235016-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5016) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542841.svg)](https://doi.org/10.5281/zenodo.25542841)

## Problem Statement

From A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali, *"On Some Open Problems About n-Cyclic Refined Neutrosophic Rings And Number Theory"*, *Journal of Neutrosophic and Fuzzy Systems* (JNFS) 3(2), pp. 37–42 (2022), DOI `10.54216/jnfs.030204`:

> **Open Problem 17:** "How can we find algebraic/transcendental elements in the $`n`$-cyclic refined neutrosophic ring?"

For any commutative ring $`R`$ and positive integer $`n \ge 1`$, the $`n`$-cyclic refined neutrosophic ring is
$$R_n(I) = \left\{ a_0 + a_1 I_1 + a_2 I_2 + \dots + a_n I_n \mid a_0, a_1, \dots, a_n \in R \right\}$$
with componentwise addition and cyclic indeterminacy multiplication $`I_i I_j = I_{(i+j) \bmod n}`$ (where residue $`0 \pmod n`$ is written $`I_n`$, so $`I_n^2 = I_n`$ and $`I_n I_k = I_k`$).

## Complete Characterization

Let $`K \hookrightarrow F`$ be any field extension (e.g. $`\mathbb{Q} \subseteq \mathbb{R}`$, $`\mathbb{Q} \subseteq \mathbb{C}`$, or $`\mathbb{F}_p \subseteq \mathbb{F}_p(t)`$) and $`n \ge 1`$.

1. **Separable / Coprime Case ($`n \cdot 1_K \neq 0`$ in $`K`$, including all characteristic-$`0`$ fields):**
   An element $`x = a_0 + \sum_{k=1}^n a_k I_k \in F_n(I)`$ is algebraic over $`K`$ if and only if every coefficient $`a_0, a_1, \dots, a_n \in F`$ is algebraic over $`K`$. Equivalently, $`x`$ is transcendental over $`K`$ if and only if at least one coefficient $`a_k`$ ($`0 \le k \le n`$) is transcendental over $`K`$.

2. **Modular / Positive Characteristic Case ($`\operatorname{char}(K) = p`$ prime, $`n = p^e m`$ with $`m \cdot 1_K \neq 0`$):**
   Define the $`m`$ residue-class sums ($`r \in \{0, 1, \dots, m-1\}`$, identifying index $`0 \equiv n`$ with $`I_n`$):
   $$S_r(x) := \sum_{j=0}^{p^e - 1} a_{r + j m} \in F.$$
   Then $`x \in F_n(I)`$ is algebraic over $`K`$ if and only if $`a_0`$ is algebraic over $`K`$ AND every residue-class sum $`S_r(x)`$ ($`0 \le r < m`$) is algebraic over $`K`$. Equivalently, $`x`$ is transcendental over $`K`$ if and only if $`a_0`$ is transcendental over $`K`$ or at least one $`S_r(x)`$ is transcendental over $`K`$.

3. **Explicit Modular Counterexample to the Naive Coordinatewise Criterion:**
   Whenever $`p = \operatorname{char}(K) \mid n`$ (so $`n = p^e m`$ with $`e \ge 1`$) and $`t \in F`$ is any element transcendental over $`K`$, the element
   $$x = t I_m - t I_n \in F_n(I)$$
   has transcendental coefficients $`a_m = t`$ and $`a_n = -t`$, yet satisfies $`x^{p^e} = 0`$ in $`F_n(I)`$ and is therefore algebraic over $`K`$.

4. **Over the Base Field $`F`$ Itself:**
   Every element $`x \in F_n(I)`$ is algebraic over $`F`$, so $`F_n(I)`$ contains no transcendental elements over $`F`$.

## Files

- `NeutrosophicAlgebraic.lean` — Complete standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization of all four main theorems and both transcendental corollaries.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification and static hygiene audit script.
- `REPORT.md` — Detailed mathematical and formalization report.

## Verification

```bash
lean NeutrosophicAlgebraic.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542841](https://doi.org/10.5281/zenodo.25542841)
- **Concept DOI (all versions):** [10.5281/zenodo.25542840](https://doi.org/10.5281/zenodo.25542840)
- **Zenodo Record:** https://zenodo.org/record/25542841
