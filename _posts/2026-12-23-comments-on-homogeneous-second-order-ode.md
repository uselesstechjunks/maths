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

In this post I'd address two childish questions I have:

- Why do we need 2 initial-value conditions for a second-order homogeneous ODE?
- Why do we get 2 independent functions as solutions for a second-order homogeneous ODE?

Of course, this requires certain conditions to  hold, which I'll discuss as they appear a hard requirement for the argument to make progress.

In a follow-up post, I'll expand on this to show that the solution-space (null-space) forms a vector space, and we can discuss about the operator-view.

Firstly, any generic second-order homogeneous ODE

$$
p_2(x)y''(x)+p_1(x)y'(x)+p_0(x)y(x)=0\Longleftrightarrow(p_2D^2+p_1D+p_0)y=0
$$

has the function $\forall x\in[a,b],\,y(x)=0$ (identically $0$ in the interval) satisfying it.

However, when we're provided specific initial-value conditions $y(a)=A$, $y'(a)=B$, with $(A,B)\neq (0,0)$, this is not a solution for the IVP.

### Why two Initial-Value Conditions?
We note that in-order for the ODE to make sense, the solution $y$ must be at least $C^2[a,b]$.

### Why two Solutions?

[Picard's method]({{ related_post.url | relative_url }})
