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

Here I discuss the more general case where the system is not triangular. This results into a second-order linear ODE. The system under consideration is

$$
\begin{align*}
\dot{x}(t)&=ax(t)+by(t)+f(t)\\
\dot{y}(t)&=cx(t)+dy(t)+g(t)\\
\end{align*}
$$

where $a,b,c,d\in\mathbb{R}$ are constants and $f,g$ are given forcing functions.

### Solving System via Elimination
We convert this into a second-order ODE in just $x(t)$ by eliminating $y(t)$ terms.

First, we obtain an expression for $y(t)$ from the first equation as

$$
y=\frac{\dot{x}-ax-f}{b}
$$

Second, assuming $f$ is a differentiable function, we differentiate the first equation to obtain

$$
\ddot{x}=a\dot{x}+b\dot{y}+\dot{f}
$$

where we can replace the $\dot{y}$ term from the second equation:

$$
\begin{align*}
\ddot{x}&=a\dot{x}+b\dot{y}+\dot{f}\\
&=a\dot{x}+b\left(cx+dy+g\right)+\dot{f}
\end{align*}
$$

Now, we can get rid of the term containing $y$ using the first result to obtian

$$
\begin{align*}
\ddot{x}&=a\dot{x}+bcx+bd\left(\frac{\dot{x}-ax-f}{b}\right)+bg+\dot{f}\\
&=a\dot{x}+bcx+d\dot{x}-adx-df+bg+\dot{f}
\end{align*}
$$

which produces, rearranging

$$
\ddot{x}-(a+d)\dot{x}+(ad-bc)x=bg-df+\dot{f}
$$

Now, let's consider the matrix form of the system

$$
\begin{pmatrix}
\dot{x} \\
\dot{y}
\end{pmatrix}=
\begin{pmatrix}
a & b\\
c & d
\end{pmatrix}
\begin{pmatrix}
x\\
y
\end{pmatrix}
+
\begin{pmatrix}
f\\
g
\end{pmatrix}
$$

We denote

$$
\mathbf{A}=\begin{pmatrix}
a & b\\
c & d
\end{pmatrix}
$$

So, what we have here is an inhomogeneous equation of the form

$$
\ddot{x}(t)-\text{tr}\;(\mathbf{A})\dot{x}+\det(\mathbf{A})x=r
$$

where 

$$
r(t)=bg(t)-df(t)+\dot{f}(t)
$$

### Second-Order ODE as a System of First-Order ODE
