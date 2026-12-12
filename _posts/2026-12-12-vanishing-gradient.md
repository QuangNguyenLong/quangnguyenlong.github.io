---
layout: post
title: "Variance Minimization Under Gaussian Perturbations"
subtitle: "An unbiased product transformation"
tags: [Thought]
comments: true
mathjax: true
---

## 1. Statistical model

Let \(x_1,\ldots,x_L\in\mathbb R\) be deterministic constants.

Let \(E_1,\ldots,E_L\) be independent random variables:

$$
E_k\overset{\mathrm{i.i.d.}}{\sim}\mathcal N(m,s^2),
$$

where \(m\in\mathbb R\) and \(s>0\) are fixed parameters.

Let \(f_L:\mathbb R\to(0,\infty)\) be a deterministic function. Define

$$
Y_L=\prod_{k=1}^{L}f_L(x_k+E_k)
$$

and the deterministic target

$$
C_L=\prod_{k=1}^{L}f_L(x_k).
$$

## 2. Constrained optimization

Find \(f_L\) minimizing the relative variance:

$$
\boxed{
\min_{f_L}\quad
\frac{\operatorname{Var}(Y_L)}{C_L^2}
}
$$

subject to unbiasedness:

$$
\boxed{
\mathbb E[Y_L]=C_L.
}
$$

Assume \(0<C_L<\infty\) and \(\mathbb E[Y_L^2]<\infty\).

## 3. Log-domain formulation

Define the deterministic function

$$
h_L(x)=\log f_L(x).
$$

By independence,

$$
\mathbb E[Y_L]
=
\prod_{k=1}^{L}
\mathbb E\left[e^{h_L(x_k+E_k)}\right],
$$

and

$$
\mathbb E[Y_L^2]
=
\prod_{k=1}^{L}
\mathbb E\left[e^{2h_L(x_k+E_k)}\right].
$$

Therefore, the optimization is equivalent to

$$
\boxed{
\begin{aligned}
\min_{h_L}\quad&
\sum_{k=1}^{L}
\log
\frac{
\mathbb E\left[e^{2h_L(x_k+E_k)}\right]
}{
\mathbb E\left[e^{h_L(x_k+E_k)}\right]^2
}
\\
\text{subject to}\quad&
\sum_{k=1}^{L}
\left[
\log\mathbb E\left[e^{h_L(x_k+E_k)}\right]
-h_L(x_k)
\right]=0.
\end{aligned}
}
$$

Here, \(x_k\), \(m\), \(s\), and \(L\) are deterministic; \(E_k\) and \(Y_L\) are random variables; \(f_L\) and \(h_L\) are deterministic functions to optimize.
