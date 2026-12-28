---
layout: post
title: "Coupled Triangular First-Order ODEs"
date: 2026-12-25
slug: coupled-triangular-first-order-odes
tags:
  - ordinary differential equations
  - differential equations
---
Let's consider the system of coupled first-order ODEs are of the form

$$
\begin{align*}
\frac{\mathrm{d}x(t)}{\mathrm{d}t}&=ax(t)+by(t)+f(t)\\
\frac{\mathrm{d}y(t)}{\mathrm{d}t}&=cx(t)+dy(t)+g(t)\\
\end{align*}
$$

where $a,b,c,d\in\mathbb{R}$ are constants. 

Finding a solution here means finding $x(t)$ and $y(t)$ using quadrature rules. 

The two unknown functions, $f,g$ are called source functions or forcing functions.

This can be written in the matrix form as follows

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

or, more succinctly, as 

$$
\dot{\mathbf{x}}(t)=\mathbf{A}\mathbf{x}(t)+\mathbf{f}(t)
$$
