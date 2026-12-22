---
layout: post
title: "Piccard Iterations"
date: 2026-12-22
slug: piccard-iterations
tags:
  - integral equations
  - analysis
---
{% assign related_post = site.posts | where: "slug", "second-order-ode-as-ie" | first %}

I discussed Volterra and Fredholm integral equations in the context of ODEs in a previous post (e.g., [here]({{ related_post.url | relative_url }})).

In this post, I'll try to note down the key idea around the existence and uniqueness proof of a solution of such equations. My goal here is to remember the key structure of the argument and capture intuitively why the conditions are there in the proof. 

This essentially is an analysis proof (e.g., Rudin's chapter 7 lists this as an exercise), and I'd need to refer to a few ideas throughout.

### Volterra Equation
Let's consider the Volterra equation of the second kind, that is

$$
y(x)=f(x)+\int\limits_a^x K(x,t)y(t)\,\mathrm{d}t
$$

We assert the following

- $f:[a,b]\to\mathbb{R}$ is a continuous function on $[a,b]$.
- $K:[a,b]^2\to\mathbb{R}$ is also continuous on the rectangle.

We're seeking solutions for $y:[a,b]\to\mathbb{R}$. The equation immediately reveals the initial value condition $y(a)=f(a)$ since

$$
y(a)=f(a)+\cancelto{0}{\int\limits_a^a K(x,t)y(t)\,\mathrm{d}t}=f(a)
$$

If we assume that $y$ is differentiable as well (and therefore, continuous, obviously), then we can differentiate the equation to recover the other initial value condition

$$
\begin{align*}
y'(x)&=f'(x)+\frac{\mathrm{d}}{\mathrm{d}x}\left(\int\limits_a^x K(x,t)y(t)\,\mathrm{d}t\right)\\
&=f'(x)+\left(\left(\frac{\mathrm{d}}{\mathrm{d}x}x\right)(K(x,x)y(x))-\left(\frac{\mathrm{d}}{\mathrm{d}x}a\right)(K(x,a)y(a))+\int\limits_a^x\frac{\partial}{\partial x}K(x,t)y(t)\;\mathrm{d}t\right)\\
&=f'(x)+K(x,x)y(x)+\int\limits_a^x K_x(x,t)y(t)\;\mathrm{d}t\\
\implies y'(a)&=f'(a)+K(a,a)y(a)+\cancelto{0}{\int\limits_a^a K_x(a,t)y(t)\;\mathrm{d}t}=f'(a)+K(a,a)f(a)
\end{align*}
$$

Note that to get there, we had to assume that $f$ was differentiable and $K$ was differentiable w.r.t. $x$.

### Fredholm Equation
