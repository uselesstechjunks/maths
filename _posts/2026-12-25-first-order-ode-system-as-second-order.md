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

Here I discuss the more general case where the system is not triangular. This results in a second-order linear ODE. The system under consideration is

$$
\begin{align*}
\dot{x}(t)&=ax(t)+by(t)+f(t)\\
\dot{y}(t)&=cx(t)+dy(t)+g(t)\\
\end{align*}
$$

where $a,b,c,d\in\mathbb{R}$ are constants and $f,g$ are given forcing functions.

### Solving Homogeneous System via Elimination
We consider the reduced homogeneous system where $f=g=0$. This can be written in the matrix form as

$$
\begin{pmatrix}
\dot{x}_h \\
\dot{y}_h
\end{pmatrix}=
\begin{pmatrix}
a & b\\
c & d
\end{pmatrix}
\begin{pmatrix}
x_h\\
y_h
\end{pmatrix}
$$

or equivalently

$$
\dot{\mathbf{x}}_h(t)=\mathbf{A}\mathbf{x}_h(t)
$$

where

$$
\mathbf{x}(t)=\begin{pmatrix}
x_h(t)\\
y_h(t)
\end{pmatrix},
\qquad
\mathbf{A}=\begin{pmatrix}
a & b\\
c & d
\end{pmatrix}
$$

We convert this into a second-order homogeneous ODE in just $x_h(t)$ by eliminating $y_h(t)$ terms.

First, we obtain an expression for $y_h(t)$ from the first equation as

$$
y_h=\frac{\dot{x}_h-ax_h}{b}
$$

Second, assuming $x_h$ is twice differentiable, we differentiate the first equation to obtain

$$
\ddot{x}_h=a\dot{x}_h+b\dot{y}_h
$$

where we can replace the $\dot{y}_h$ term from the second equation:

$$
\begin{align*}
\ddot{x}_h&=a\dot{x}_h+b\dot{y}_h\\
&=a\dot{x}_h+b\left(cx_h+dy_h\right)
\end{align*}
$$

Now, we can get rid of the term containing $y_h$ using the first result to obtain

$$
\begin{align*}
\ddot{x}_h&=a\dot{x}_h+bcx_h+bd\left(\frac{\dot{x}_h-ax_h}{b}\right)\\
&=a\dot{x}_h+bcx_h+d\dot{x}_h-adx_h
\end{align*}
$$

which produces, rearranging

$$
\ddot{x}_h-(a+d)\dot{x}_h+(ad-bc)x_h=0
$$

Connecting it with the matrix form, what we have here is essentially

$$
\ddot{x}_h(t)-\text{tr}\;(\mathbf{A})\dot{x}_h+\det(\mathbf{A})x=0
$$

Now, since

$$
\begin{align*}
\text{tr}\;(\mathbf{A})&=\lambda_1+\lambda_2\\
\det(\mathbf{A})&=\lambda_1\lambda_2
\end{align*}
$$

therefore, for ansatz $x_h=e^{\lambda t}$, the characteristic polynomial 

$$
\lambda^2-(\lambda_1+\lambda_2)\lambda+\lambda_1\lambda_2=0
$$

produces the exact same eigenvalues

$$
\lambda=\lambda_1,\lambda_2
$$

Therefore, the solutions are entirely determined by whether the matrix $\mathbf{A}$ has real-distinct, repeated, or complex eigenvalues.

Once we obtain $x_h$, we can obtain $y_h$ using the formula

$$
y_h=\frac{\dot{x}_h-ax_h}{b}
$$

### The Operator View
The system of equation can be written in the operator form as

$$
\nabla_t\mathbf{x}_h=\mathbf{A}\mathbf{x}_h
$$

Let's assume the eigendecomposition of $\mathbf{A}$ is 

$$
\mathbf{A}=\boldsymbol{\Sigma}^{-1}\boldsymbol{\Lambda}\boldsymbol{\Sigma}
$$

Therefore

$$

$$

### Second-Order ODE as a System of First-Order ODE
