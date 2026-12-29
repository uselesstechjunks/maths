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
\mathbf{x}_h(t)=\begin{pmatrix}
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
\ddot{x}_h(t)-\text{tr}\;(\mathbf{A})\dot{x}_h+\det(\mathbf{A})x_h=0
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

### Inhomogeneous Case
When $\mathbf{f}(t)\neq \mathbf{0}$, following the same procedure we obtain a second-order inhomogeneous ODE for $x$

$$
\ddot{x}(t)-\text{tr}\;(\mathbf{A})\dot{x}+\det(\mathbf{A})x=bg-df+f'
$$

### Second-Order Linear ODE as a System of First-Order ODE
Consider second-order linear homogeneous ODEs with constant coefficients of the form

$$
y''(x)+py'(x)+qy(x)=0
$$

Let's introduce a function

$$
z(x)=y'(x)
$$

which converts the given second-order ODE into a first-order ODE

$$
z'(x)+pz(x)+qy(x)=0
$$

Combining these two, we obtain the coupled system

$$
\begin{pmatrix}
y'(x)\\
z'(x)
\end{pmatrix}=\begin{pmatrix}
0 & 1\\
-q & -p
\end{pmatrix}\begin{pmatrix}
y(x)\\
z(x)
\end{pmatrix}
$$

To convince ourselves that tracing the methods outlined above would reproduce the original second-order ODE again, we can just check for the eigenvalues of the matrix here.

For computing eigenvalues from the matrix we consider

$$
\det\begin{pmatrix}
-\lambda & 1\\
-q & -p-\lambda
\end{pmatrix}=0
$$

which produces

$$
\lambda^2+p\lambda+q=0
$$

This is identical with the characteristic equation we obtain from the second-order ODE using $y(x)=e^{\lambda x}$ as ansatz.
