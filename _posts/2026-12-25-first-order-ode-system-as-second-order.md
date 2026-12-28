---
layout: post
title: "System of First-Order ODE as Second-Order Linear ODE"
date: 2026-12-25
slug: first-order-ode-system-as-second-order
tags:
  - ordinary differential equations
---
{% assign related_post = site.posts | where: "slug", "coupled-triangular-first-order-odes" | first %}

I discussed the triangular system of coupled ODEs in a [previous post]({{ related_post.url | relative_url }}) which is solvable using standard first-order ODE techniques.

Here I discuss the more general case where the system is not triangular. This directly ties this to a second-order linear ODE. Understanding this connection could be quite useful for obtaining insights as I study more.

### Solving System via Elimination
To solve the system

$$
\begin{pmatrix}
\dot{x}(t) \\
\dot{y}(t)
\end{pmatrix}=
\begin{pmatrix}
a & b\\
c & d
\end{pmatrix}
\begin{pmatrix}
x(t)\\
y(t)
\end{pmatrix}
+
\begin{pmatrix}
f(t)\\
g(t)
\end{pmatrix}
$$

where $a,b,c,d\in\mathbb{R}$ are constants and $f,g$ are given forcing functions, we convert this into a second-order ODE in just $x(t)$ by eliminating $y(t)$ terms.

### Second-Order ODE as a System of First-Order ODE
