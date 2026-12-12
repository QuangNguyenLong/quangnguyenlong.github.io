---
layout: post
title: "Variance Minimization Under Gaussian Perturbations"
subtitle: "An unbiased product transformation"
tags: [Thought]
comments: true
mathjax: true
---

## 1. Statistical model

Let $$x_1,\ldots,x_L\in\mathbb R^L$$ be deterministic constants.

Let $$E_1,\ldots,E_L$$ be independent random variables:

$$
E_k\overset{\mathrm{i.i.d.}}{\sim}\mathcal N(\mu,\sigma^2) \quad \forall k \in \\{1,\ldots,L\\},
$$

where $$\mu, \sigma \in\mathbb R$$ are fixed parameters.

Let $$f:\mathbb R\to \mathbb R$$ be a deterministic function. Define

$$
Y_L=\prod_{k=1}^{L}f(x_k+E_k)
$$

and the deterministic target

$$
C_L=\prod_{k=1}^{L}f(x_k).
$$

## 2. Constrained optimization

Find $$f^*$$ minimizing the relative variance:

$$
\boxed{
f^* = \underset{f}{\operatorname{arg\,min}} \,
\frac{\mathbb V[Y_L]}{C_L^2}
}
$$

subject to unbiasedness:

$$
\boxed{
\mathbb E[Y_L]=C_L.
}
$$

Assume $$0<C_L<\infty$$ and $$\mathbb E[Y_L^2]<\infty$$.

## 3. Log-domain formulation

Define the deterministic function

$$
h(x)=\log f(x).
$$

By independence,

$$
\mathbb E[Y_L]
=
\prod_{k=1}^{L}
\mathbb E\left[e^{h(x_k+E_k)}\right],
$$

and

$$
\mathbb E[Y_L^2]
=
\prod_{k=1}^{L}
\mathbb E\left[e^{2h(x_k+E_k)}\right].
$$

Therefore, the optimization is equivalent to finding $$ f^* (x) = exp(h^*(x))$$ such that:

$$
\boxed{
\begin{aligned}
h^* = \underset{h}{\operatorname{arg\,min}} \,\quad&
\sum_{k=1}^{L}
\log
\frac{
\mathbb E\left[e^{2h(x_k+E_k)}\right]
}{
\mathbb E\left[e^{h(x_k+E_k)}\right]^2
}
\\
\text{subject to}\quad&
\sum_{k=1}^{L}
\left[
\log\mathbb E\left[e^{h(x_k+E_k)}\right]
-h(x_k)
\right]=0.
\end{aligned}
}
$$

Here, $$x_k$$, $$m$$, $$s$$, and $$L$$ are deterministic; $$E_k$$ and $$Y_L$$ are random variables; $$f$$ and $$h$$ are deterministic functions to optimize.
