---
layout: post
title: "Second-Order ODE as Integral Equations"
date: 2026-12-21
slug: second-order-ode-as-ie
tags:
  - ordinary differential equations
  - differential equations
  - integral equations
---
Let's consider the second-order ODE 

$$
y''+\lambda y=r
$$

I'll try to establish that this leads to two different types of integral equations depending on whether we have this as an initial-value problem (IVP) or a boundary-value problem (BVP).

First, we impose some condition on $y$ - we require $y\in C^2([a,b])$, with one-sided derivatives at the endpoints $a$ and $b$. Integrating once with respect to base-point $a$ to some $x\in[a,b]$, we obtain

$$
\begin{align*}
\int\limits_a^x y''(t)\mathrm{d}t+\int\limits_a^x \lambda y(t)\mathrm{d}t&=\int\limits_a^x r(t)\mathrm{d}t\\
\left[y'(t)\right]_a^x+\int\limits_a^x\lambda y(t)\mathrm{d}t&=\int\limits_a^x r(t)\mathrm{d}t\\
y'(x)-y'(a)+\int\limits_a^x\lambda y(t)\mathrm{d}t&=\int\limits_a^x r(t)\mathrm{d}t\\
\end{align*}
$$

Since $y'(x)$ is a function of $x$, we integrate again with $x$ as the integration variable. To do this cleanly, we're switching the domain variable of $y'$ (and the remainder of the equation above) to $x'$ first:

$$
\begin{align*}
\int\limits_a^x\left(y'(x')-y'(a)+\int\limits_a^x'\lambda y(t)\mathrm{d}t\right)\mathrm{d}x'&=\int\limits_a^x\int\limits_a^x' r(t)\mathrm{d}t\mathrm{d}x'\\
\int\limits_a^x y'(x')\mathrm{d}x'-y'(a)\int\limits_a^x\mathrm{d}x'+\int\limits_a^x\int\limits_a^x'\lambda y(t)\mathrm{d}t\mathrm{d}x'&=\int\limits_a^x\int\limits_a^x' r(t)\mathrm{d}t\mathrm{d}x'\\
\left[y(x')\right]_a^x-y'(a)(x-a)+\int\limits_a^x\lambda (x-a)y(t)\mathrm{d}t&=\int\limits_a^x r(t)(x-a)\mathrm{d}t\quad[\because\text{Cauchy's repeated integral formula}]\\
y(x)&=y(a)+y'(a)(x-a)+\int\limits_a^x\lambda (x-a)y(t)\mathrm{d}t+\int\limits_a^x r(t)(x-a)\mathrm{d}t
\end{align*}
$$

{% assign related_post = site.posts | where: "slug", "first-order-ode" | first %}

This is the introduction to my article. It will appear in the homepage listing. Here is a sample [link]({{ related_post.url | relative_url }})
