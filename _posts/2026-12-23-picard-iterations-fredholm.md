---
layout: post
title: "Picard Iterations for Fredholm Integral Equations"
date: 2026-12-23
slug: picard-iterations-fredholm
tags:
  - integral equations
  - analysis
---
{% assign related_post = site.posts | where: "slug", "picard-iterations-volterra" | first %}

In the previous [post]({{ related_post.url | relative_url }}), I discussed the existence and uniqueness of a solution for Volterra integral equations.

In this short post, I'll outline the proof for Fredholm integral equations and highlight the difference. The overall structure of the proof remains the same.

We're considering the Fredholm integral equation of the second kind, that is

$$
y(x)=f(x)+\lambda\int\limits_a^b K(x,t)y(t)\,\mathrm{d}t
$$

with the same conditions as [before]({{ related_post.url | relative_url }}).

- $f:[a,b]\to\mathbb{R}$ is a continuous function on $[a,b]$.
- $K:[a,b]^2\to\mathbb{R}$ is also continuous on the rectangle $[a,b]\times [a,b]$.

The condition required on $\lambda$ will become apparent as part of the proof. For now, we start with $\lambda\in\mathbb{R}$.

### Existence of a Solution
We start with the baseline

$$
y_0(x)=f(x),\quad \forall x\in[a,b]
$$

and iterations

$$
y_n(x)=f(x)+\lambda\int\limits_a^b K(x,t)y_{n-1}(t)\,\mathrm{d}t
$$

Same as before, we consider the function representing successive difference

$$
t_n(x)=y_n(x)-y_{n-1}(x)
$$

and note that 

$$
t_1(x)=y_1(x)-y_0(x)=\lambda\int\limits_a^b K(x,t)f(t)\,\mathrm{d}t
$$

Same as before, we assume that the bounds on $f$ and $K$ are

$$
\forall x\in[a,b],\;\lvert f(x)\rvert \leq M, M>0,\qquad \forall x,t\in[a,b],\;\lvert K(x,t)\rvert \leq L, L>0
$$

Therefore

$$
\begin{align*}
\lvert t_1\rvert &= \left\lvert \lambda\int\limits_a^b K(x,t)f(t)\,\mathrm{d}t\right\rvert\\
&\leq \left\lvert \lambda\int\limits_a^b LM\,\mathrm{d}t\right\rvert\\
&=\lvert \lambda\rvert LM(b-a)
\end{align*}
$$

Doing this again, we get

$$
\begin{align*}
\lvert t_2\rvert &= \left\lvert \lambda \int\limits_a^b K(x,t)\left(y_1(t)-y_0(t)\right)\,\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^b \lvert \lambda\rvert  \lvert K(x,t)\rvert\lvert(y_1(t)-y_0(t)\rvert)\,\mathrm{d}t\\
&\leq \int\limits_a^b \lvert \lambda\rvert  L\cdot \lvert \lambda\rvert LM(b-a)\,\mathrm{d}t\\
&=\lvert \lambda\rvert^2L^2M(b-a)^2
\end{align*}
$$

Doing this again, we get

$$
\begin{align*}
\lvert t_3\rvert &= \left\lvert \lambda \int\limits_a^b K(x,t)\left(y_2(t)-y_1(t)\right)\,\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^b \lvert \lambda\rvert \lvert K(x,t)\rvert\lvert(y_2(t)-y_1(t)\rvert)\,\mathrm{d}t\\
&\leq \int\limits_a^b \lvert \lambda\rvert L\cdot \lvert \lambda\rvert^2L^2M(b-a)^2\,\mathrm{d}t\\
&=\lvert \lambda\rvert^3L^3M(b-a)^3
\end{align*}
$$

Therefore, we assume for our induction step that

$$
\begin{align*}
\lvert t_{n-1}\rvert &\leq \lvert \lambda\rvert^{n-1}L^{n-1}M(b-a)^{n-1}
\end{align*}
$$

and following a similar process, we show

$$
\begin{align*}
\lvert t_n\rvert &= \left\lvert \lambda \int\limits_a^b K(x,t)\left(y_{n-1}(t)-y_{n-2}(t)\right)\,\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^b \lvert \lambda\rvert \lvert K(x,t)\rvert\lvert(y_{n-1}(t)-y_{n-2}(t)\rvert)\,\mathrm{d}t\\
&\leq \int\limits_a^b \lvert \lambda\rvert L\cdot \lvert \lambda\rvert^{n-1}L^{n-1}M(b-a)^{n-1}\,\mathrm{d}t\\
&=\lvert \lambda\rvert^n L^n M(b-a)^n = M_n
\end{align*}
$$

Unlike the Volterra-case, here we have a power series instead of an exponential:

$$
\sum_{n=1}^\infty M_n=M \sum_{n=1}^\infty \lvert \lambda\rvert^n L^n (b-a)^n
$$

In order for this to converge, we must need

$$
\lvert \lambda L (b-a)\rvert < 1\implies\lvert\lambda\rvert<\frac{1}{L(b-a)}
$$

for this sequence to be uniformly convergent.

The remainder of the proof follows the same argument as the Volterra case.

### Uniqueness of the Solution
For the uniqueness proof, following the same setup as [before]({{ related_post.url | relative_url }}), we derive that

$$
\begin{align*}
\lvert y(x)-y^\ast(x)\rvert&= \left\lvert \lambda \int\limits_a^b K(x,t)(y(t)-y^\ast(t))\;\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^b\lvert\lambda\rvert \lvert K(x,t)\rvert\lvert y(t)-y^\ast(t)\rvert\;\mathrm{d}t\\
&\leq \int\limits_a^b\lvert\lambda\rvert LP\,\mathrm{d}t\\
&=\lvert\lambda\rvert LP(b-a)
\end{align*}
$$

By following this $n$ times, we establish 

$$
\begin{align*}
\lvert y(x)-y^\ast(x)\rvert\leq \lvert\lambda\rvert^n L^n P(b-a)^n
\end{align*}
$$

As long as $\lvert\lambda\rvert<\frac{1}{L(b-a)}$, the right hand side converges. Therefore

$$
\lvert y(x)-y^\ast(x)\rvert=0\implies y(x)=y^\ast(x)
$$

### Summary
- In Volterra, each iteration integrates $(t-a)^{n-1}$ up to $x$, which produces a factor $\frac{(x-a)^n}{n}$ and builds up $n!$.
- Here, each iteration integrates a constant over a fixed interval, so we only get a $(b-a)$-term.
- The specific bound on $\lambda$ acts as a sufficient condition for the existence and uniqueness of Fredholm integral equations.
