---
layout: post
title: "Cauchy's Repeated Integral Formula"
date: 2026-08-23
slug: cauchy-repeated-integral-formula
tags:
  - calculus
---
Let $f\in C([a,b],\mathbb{R})$ be an Riemann integrable function. The repeated (successive) integration formula is given by

$$
\int\limits_a^x\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t\;\mathrm{d}x^\prime=\int\limits_a^x(x-t)f(t)\;\mathrm{d}t=(x\ast f)(t)
$$

### Proof: Leibniz Formula
Let's denote $F(x)$ as 

$$
F(x)=\int\limits_a^x(x-t)f(t)\;\mathrm{d}t
$$

We note that $F(a)=0$. Now, differentiating $F$ w.r.t. $x$, we get

$$
\begin{align*}
F^\prime(x)&=\frac{\mathrm{d}}{\mathrm{d}x}\int\limits_a^x(x-t)f(t)\;\mathrm{d}t\\
&=\frac{\mathrm{d}}{\mathrm{d}x}x\left((x-x)f(x)\right)-\frac{\mathrm{d}}{\mathrm{d}x}a\left((x-a)f(a)\right)+\int\limits_a^x\frac{\partial}{\partial x}(x-t)f(t)\;\mathrm{d}t\\
&=\int\limits_a^xf(t)\;\mathrm{d}t
\end{align*}
$$

Therefore

$$
F^\prime(x^\prime)=\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t
$$

By integrating w.r.t. $x^\prime$ from $a$ to $x$ we get

$$
\begin{align*}
\int\limits_a^xF^\prime(x^\prime)\;\mathrm{d}x^\prime&=\int\limits_a^x\left(\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t\right)\mathrm{d}x^\prime\\
F(x)-F(a)&=\int\limits_a^x(x-t)f(t)\;\mathrm{d}t\\
\int\limits_a^x\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t\;\mathrm{d}x^\prime&=\int\limits_a^x(x-t)f(t)\;\mathrm{d}t
\end{align*}
$$
