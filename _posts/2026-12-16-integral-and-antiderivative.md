---
layout: post
title: "Integral and Antiderivative"
date: 2026-12-16
slug: integral-and-antiderivative
tags:
  - analysis
---
Let $f\in C([a,b],R)$ be our integrand. Antiderivative of $f$ is a function $F$ such that 

$$
F^\prime(x)=f(x)
$$

We want to

- establish that $f$ has an antiderivative
- find the general form for its antiderivative
- understand that the form in the first part is NOT interchangeable with that of its indefinite integral.

### Part I: Existence of an Antiderivative
We consider the definite integral with a constant lower limit at $a$ and a variable upper limit of $x\in[a,b]$ and argue that this is an antiderivative of $f$.

$$
V(x)=\int\limits_a^x f(t)\mathrm{d}t
$$

Differentiating via the first principle we get

$$
\begin{align*}
V^\prime(x)&=\lim\limits_{h\to 0}\frac{V(x+h)-V(x)}{h}\\
&=\lim\limits_{h\to 0}\frac{\int\limits_a^{x+h} f(t)\mathrm{d}t-\int\limits_a^x f(t)\mathrm{d}t}{h}\\
&=\lim\limits_{h\to 0}\frac{\cancel{\int\limits_a^x f(t)\mathrm{d}t}+\int\limits_x^{x+h} f(t)\mathrm{d}t-\cancel{\int\limits_a^x f(t)\mathrm{d}t}}{h}\\
&=\lim\limits_{h\to 0}\frac{\int\limits_x^{x+h} f(t)\mathrm{d}t}{h}\\
\end{align*}
$$

### Part II: General form of an Antiderivative
### Part III: Indefinite Integrals
