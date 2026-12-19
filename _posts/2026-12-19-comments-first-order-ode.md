---
layout: post
title: "Comments on First-Order ODEs"
date: 2026-10-26
slug: comments-first-order-ode
tags:
  - ordinary differential equations
  - differential equations
  - revision
---
{% assign related_post = site.posts | where: "slug", "first-order-ode" | first %}

I discussed first-order ODEs as a bag-of-tricks [earlier]({{ related_post.url | relative_url }}). In this post, I want to add some additional statements that I need to remember.

#### Statement 1
First-order ODEs can only be posed as an initial-value problem (IVP).

#### Statement 2
All linear first-order ODEs with $y\in C([a,b])$, $P,R\in C([a,b])$ (note: not just constant coefficients)

$$
y^\prime(x)+P(x)y(x)=R(x)
$$

are solvable by quadrature: $y(x)$ can be expressed the following integral, even though the integral cannot be solved in terms of elementary functions. 

$$
y(x)=e^{-\int P(x)\mathrm{d}x}\int e^{\int P(x)\mathrm{d}x}\mathrm{d}x
$$

Related idea to explore for later: "Liouvillian solution".

Proof:
The standard proof is to "magically know" that if we multiplied the the equation by $e^{\int P(x)\mathrm{d}x}$:

$$
\begin{align*}
y^\prime+Py&=R\\
y^\prime e^{\int P(x)\mathrm{d}x}+Pye^{\int P(x)\mathrm{d}x}&=Re^{\int P(x)\mathrm{d}x}\\
(ye^{\int P(x)\mathrm{d}x})^\prime&=Re^{\int P(x)\mathrm{d}x}\\
\int(ye^{\int P(x)\mathrm{d}x})^\prime\mathrm{d}x&=\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\\
ye^{\int P(x)\mathrm{d}x}-C&=\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\\
y&=Ce^{-\int P(x)\mathrm{d}x}+e^{-\int P(x)\mathrm{d}x}\left(\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\right)
\end{align*}
$$

#### Statement 3
Statement 2 is not the same as saying they are solvable _analytically_, which means the solution must be locally given by a convergent power-series.

#### Statement 4
Some non-linear first-order ODEs are solvable by quadrature. Below are some examples that I know about:

Example 1: Separable
Example 2: Exact/Integrating Factor
Example 3: Bernoulli
Example 4: Riccati (not-solvable)
