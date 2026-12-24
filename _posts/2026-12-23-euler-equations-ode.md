---
layout: post
title: "Euler Equations for ODEs"
date: 2026-12-23
slug: euler-equations-ode
tags:
  - ordinary differential equations
  - differential equations
---
{% assign related_post = site.posts | where: "slug", "comments-first-order-ode" | first %}

In this post, I'll discuss a few special types of second-order linear ODEs with variable coefficients 

$$
a(x)y''+b(x)y'+c(x)y=f(x)
$$

for which we obtain a solution using quadrature (statement 2 of this [post]({{ related_post.url | relative_url }})).

### Ansatz
For some, we can "guess" one solution to the reduced homogeneous equation

$$
a(x)y''_h+b(x)y'_h+c(x)y_h=0
$$

{% assign related_post = site.posts | where: "slug", "variation-of-parameter" | first %}
by pattern matching, and recover the other using reduction of order. 

Once we have $y_1$ and $y_2$, we can use [variation of parameter]({{ related_post.url | relative_url }}) to find the solution for the original ODE.

1. $y=c$ for $ay''+by'=0$
Why it works? $y'=y''=0$ and therefore $y=c$ is a solution.

2. $y=e^x$ if $a+b+c=0$
Assuming $y=e^x$ reduces the ODE into the algebraic equation $e^x(a+b+c)=0$. Examples:

$$
\begin{align*}
y''-2y'+y=0\\
xy''-2xy'+2xy=0
\end{align*}
$$

3. $y=e^{-x}$ if $a-b+c=0$ such as

$$
y''+2xy-2y=0
$$

### Euler Equations
It has the form

$$
ax^2y''+bxy'+cy=0,\quad a,b,c\in\mathbb{R}
$$

This becomes a simple polynomial operator equation if our operator is

$$
\theta=-x\frac{\mathrm{d}}{\mathrm{d}x}
$$

since

$$
\begin{align*}
\theta y&=-x\frac{\mathrm{d}}{\mathrm{d}x}y=-xy'\\
\theta^2 y&=-x\frac{\mathrm{d}}{\mathrm{d}x}\left(-x\frac{\mathrm{d}}{\mathrm{d}x}y\right)\\
&=-x\frac{\mathrm{d}}{\mathrm{d}x}(-xy')\\
&=-x(-1\cdot y'-xy'')\\
&=xy'+x^2y''
\end{align*}
$$

and therefore

$$
ax^2y''+bxy'+cy=a(xy'+x^2y'')+(b-a)xy'+cy=\{a\theta^2+(b-a)\theta+c)\}y=0
$$

or
