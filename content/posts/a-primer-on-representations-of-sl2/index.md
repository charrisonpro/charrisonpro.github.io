---
title: "A primer on representations of sl(2)"
date: 2026-12-30
description: "Three matrices, three brackets, and a complete list of the irreducible representations."
topic: algebra
tags: [lie-algebras, representation-theory]
series: ["Representations of sl(2)"]
series_order: 1
featured: true
draft: true
---

The Lie algebra $\mathfrak{sl}_2(\mathbb{C})$ is the space of $2 \times 2$ complex matrices of trace zero, with bracket $[x, y] = xy - yx$. It is the smallest interesting Lie algebra, and its finite-dimensional irreducible representations can be listed completely: there is exactly one in each dimension. This post proves that.

## Three matrices

A basis is

$$
e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad
h = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \qquad
f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix},
$$

and multiplying out gives the brackets

$$
[h, e] = 2e, \qquad [h, f] = -2f, \qquad [e, f] = h.
$$

A **representation** is a vector space $V$ on which $e$, $h$ and $f$ act as linear maps obeying these three relations. It is **irreducible** if $V \neq 0$ and the only subspaces preserved by all three maps are $0$ and $V$. From here on, $V$ is finite-dimensional over $\mathbb{C}$.

## Raising and lowering

If $hv = \lambda v$ with $v \neq 0$, call $\lambda$ a **weight** of $V$ and $v$ a weight vector.

**Lemma.** If $hv = \lambda v$, then $h(ev) = (\lambda + 2)\,ev$ and $h(fv) = (\lambda - 2)\,fv$.

*Proof.* Since $he = eh + [h, e] = eh + 2e$,

$$
h(ev) = e(hv) + 2ev = (\lambda + 2)\,ev.
$$

The computation for $f$ is the same, with $-2$ in place of $2$. ∎

So $e$ moves weight vectors up by $2$ and $f$ moves them down by $2$, unless it kills them. Because $V$ is finite-dimensional and nonzero, $h$ has an eigenvector. Apply $e$ to it repeatedly: the nonzero results have distinct eigenvalues, so they are linearly independent, and the process must stop. The last nonzero vector, $v_0$, satisfies

$$
e v_0 = 0, \qquad h v_0 = \lambda v_0 .
$$

It is called a **highest weight vector**.

## Going down

Set $v_k = f^k v_0$. By the lemma, $h v_k = (\lambda - 2k) v_k$. The one thing left to compute is how $e$ climbs back up.

**Proposition.** For $k \geq 1$, $\; e v_k = k(\lambda - k + 1)\, v_{k-1}$.

*Proof.* By induction on $k$. For $k = 1$, $e f v_0 = f e v_0 + h v_0 = \lambda v_0$. If the formula holds for $k$, then

$$
\begin{aligned}
e v_{k+1} = e f v_k &= h v_k + f e v_k \\
&= (\lambda - 2k) v_k + k(\lambda - k + 1) v_k \\
&= (k+1)(\lambda - k) v_k,
\end{aligned}
$$

which is the formula for $k + 1$. ∎

The nonzero $v_k$ have distinct weights, so only finitely many are nonzero. Let $v_m$ be the last. Then $v_{m+1} = 0$, and the proposition gives

$$
0 = e v_{m+1} = (m+1)(\lambda - m) v_m .
$$

Since $v_m \neq 0$, we get $\lambda = m$. The highest weight, which began as an arbitrary complex number, must be a nonnegative integer.

## The classification

**Theorem.** For each integer $m \geq 0$ there is, up to isomorphism, exactly one irreducible representation $V(m)$ of dimension $m + 1$. Its weights are $m, m-2, \dots, -m$, each with multiplicity one.

*Proof.* Let $V$ be irreducible. The span of $v_0, \dots, v_m$ is nonzero and is preserved by $e$, $h$ and $f$, so it is all of $V$. The formulas above then determine all three maps from $m$ alone, which proves uniqueness.

For existence, take a space with basis $v_0, \dots, v_m$ and define $e$, $h$ and $f$ by those formulas with $\lambda = m$. The same computations show that the three brackets hold. To see that this space is irreducible, take a nonzero invariant subspace $W$ and a nonzero $w \in W$. Applying $e$ enough times to $w$ gives a nonzero multiple of $v_0$, because the coefficients $k(m - k + 1)$ are nonzero for $1 \leq k \leq m$. So $v_0 \in W$; applying $f$ puts every $v_k$ in $W$, and $W$ is the whole space. ∎

Weyl's theorem adds that every finite-dimensional representation is a direct sum of these,[^weyl] so the list describes all of them.

[^weyl]: James E. Humphreys, *Introduction to Lie Algebras and Representation Theory*, §6.3. Section 7 of the same book gives the classification proved here.

## Checking by machine

The formulas are easy to turn into matrices, and a short program can confirm the brackets for as many $m$ as we like.

```python
import numpy as np

def rep(m):
    """Matrices of e, h, f on V(m) in the basis v_0, ..., v_m."""
    k = np.arange(1, m + 1)
    e = np.diag(k * (m - k + 1), 1)
    h = np.diag(m - 2 * np.arange(m + 1))
    f = np.diag(np.ones(m, dtype=int), -1)
    return e, h, f

def bracket(x, y):
    return x @ y - y @ x

for m in range(20):
    e, h, f = rep(m)
    assert (bracket(h, e) == 2 * e).all()
    assert (bracket(h, f) == -2 * f).all()
    assert (bracket(e, f) == h).all()
```

For $m = 1$ the function returns the three matrices we started with.
