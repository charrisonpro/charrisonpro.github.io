---
title: "A commutator has trace zero"
date: 2026-12-30
description: "A one-line identity, and two things it rules out."
topic: algebra
tags: [linear-algebra, lie-algebras]
draft: true
---

**Lemma.** If $A$ and $B$ are $n \times n$ matrices over a field, then $\operatorname{tr}(AB - BA) = 0$.

*Proof.* $\operatorname{tr}(AB) = \sum_{i,j} A_{ij} B_{ji} = \sum_{i,j} B_{ji} A_{ij} = \operatorname{tr}(BA)$. ∎

First, no complex $n \times n$ matrices with $n \geq 1$ satisfy $AB - BA = I$, since $\operatorname{tr} I = n \neq 0$. The canonical commutation relation of quantum mechanics therefore has no finite-dimensional model.

Second, in any finite-dimensional representation of $\mathfrak{sl}_2(\mathbb{C})$ the element $h = [e, f]$ acts with trace zero, so its weights, counted with multiplicity, sum to zero.
