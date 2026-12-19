---
layout: post
title: "Cauchy's Repeated Integral Formula"
date: 2026-12-18
slug: cauchy-repeated-integral-formula
tags:
  - calculus
---
Let $f\in C([a,b],\mathbb{R})$ be an Riemann integrable function. The repeated (successive) integral of $f$ with base-point $a$ is given by 

$$
f^{(-2)}(x)=\int\limits_a^x\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t\;\mathrm{d}x^\prime=\int\limits_a^x(x-t)f(t)\;\mathrm{d}t=(x\ast f)(t)
$$

We note that

$$
f^{(-1)}(x)=\int\limits_a^xf(t)\;\mathrm{d}t
$$

#### Proof: Changing Order of Integration
<!-- <img width="894" height="674" alt="image" src="https://github.com/user-attachments/assets/3275dd3e-ce0b-4f2b-80b0-8e801732d55f" /> -->
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/3275dd3e-ce0b-4f2b-80b0-8e801732d55f" />

$$
\begin{align*}
\int\limits_a^x\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t\;\mathrm{d}x^\prime&=\int\limits_a^x\int\limits_t^xf(t)\;\mathrm{d}x^\prime\;\mathrm{d}t
\\
&=\int\limits_a^xf(t)\left(\int\limits_t^x\mathrm{d}x^\prime\right)\mathrm{d}t\\
&=\int\limits_a^xf(t)(x-t)\;\mathrm{d}t
\end{align*}
$$

#### Proof: Using Fubini's Theorem
Let's extend the function definition of $f(t)$ such that

$$
g(t)=\begin{cases}
f(t)&\quad a\leq t\leq x^\prime\leq x\\
0&\quad a\leq x^\prime\leq t\leq x\\
\end{cases}
$$

Now, computing the integral it follows the same geometric intuition as the method above

$$
\begin{align*}
\int\limits_a^x\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t\;\mathrm{d}x^\prime&=\int\limits_a^x\left(\int\limits_a^{x^\prime}f(t)\;\mathrm{d}t+\int\limits_{x^\prime}^x0\;\mathrm{d}t\right)\mathrm{d}x^\prime\\
&=\int\limits_a^x\int\limits_a^xg(t)\;\mathrm{d}t\;\mathrm{d}x^\prime\\
&=\int\limits_a^x\int\limits_a^xg(t)\;\mathrm{d}x^\prime\;\mathrm{d}t\quad[\text{Fubini}]\\
&=\int\limits_a^x\left(\int\limits_a^t0\;\mathrm{d}x^\prime + \int\limits_t^xf(t)\;\mathrm{d}x^\prime\right)\mathrm{d}t\\
&=\int\limits_a^xf(t)\left(\int\limits_t^x\mathrm{d}x^\prime\right)\mathrm{d}t\\
&=\int\limits_a^xf(t)(x-t)\mathrm{d}t\\
\end{align*}
$$

#### Proof: Using Leibniz Formula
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

### The nth repeated integral
The formula above is generalised (can be proven via induction, will try later) which I keep here for future reference. The nth repeated integral of $f$ with base-point $a$ is given by 

$$
f^{(-n)}(x)=\int\limits_a^x\int\limits_a^{x_1}\int\limits_a^{x_2}\cdots \int\limits_a^{x_{n-1}}f(t)\;\mathrm{d}t\;\mathrm{d}x_{n-1}\;\mathrm{d}x_{n-2}\cdots\mathrm{d}x_1=\frac{1}{(n-1)!}\int\limits_a^x(x-t)^{n-1}f(t)\mathrm{d}t=\frac{1}{(n-1)!}(x^{n-1}\ast f)(t)
$$
