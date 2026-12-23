---
layout: post
title: "Comments on Second-Order Homogeneous ODE"
date: 2026-12-23
slug: comments-on-homogeneous-second-order-ode
tags:
  - ordinary differential equations
  - differential equations  
---
{% assign related_post = site.posts | where: "slug", "picard-iterations-volterra" | first %}

In this post I'd address two childish questions I have regarding second-order homogeneous ODEs:

- Why do we need 2 initial-value conditions?
- Why do we get exactly 2 independent functions as solutions?

Of course, this requires certain conditions to  hold, which I'll discuss as they appear a hard requirement for the argument to make progress.

In a follow-up post, I'll expand on this to show that the solution-space (null-space) forms a vector space, and we can discuss about the operator-view.

Firstly, any generic second-order homogeneous ODE

$$
p_2(x)y''(x)+p_1(x)y'(x)+p_0(x)y(x)=0\Longleftrightarrow(p_2D^2+p_1D+p_0)y=0
$$

has the function $\forall x\in[a,b],\,y(x)=0$ (identically $0$ in the interval) satisfying it.

However, when we're provided specific initial-value conditions such as $y(a)=A$, $y'(a)=B$, as long as $(A,B)\neq (0,0)$, this is not a solution for the IVP. 

We also note that in-order for the ODE to make sense, the solution $y$ must be at least $C^2[a,b]$. We also note that for the function to remain a second-order ODE throughout the interval $[a,b]$, $p_2(x)\neq 0$ for the entire interval.

### Why two Initial-Value Conditions?
The solution must satisfy the equation at $x=a$

$$
p_2(a)y''(a)+p_1(a)y'(a)+p_0(a)y(a)=0
$$

This is an equation that involves 3 unknown values related to $y$. We'd need at least two of them specified to determine the other. Since we assumed that $p_2\neq 0$, we can easily recovers $y''(a)$ from $y(a)$ and $y'(a)$ since we can divide by $p_2(a)$

$$
y''(a)=\frac{1}{p_2(a)}\left(p_1(a)y'(a)+p_0(a)y(a)\right)
$$

Therefore, specifying $y(a)$ and $y'(a)$ is sufficient to ensuring that the solution is valid at the base-point of the interval.

### Why at least Two Solutions?

### Why at most Two Solutions?


[Picard's method]({{ related_post.url | relative_url }})
