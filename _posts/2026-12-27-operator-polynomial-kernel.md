---
layout: post
title: "Kernel of an Operator Polynomial"
date: 2026-12-27
slug: operator-polynomial-kernel
tags:
  - ordinary differential equations
  - linear operators
---
{% assign related_post = site.posts | where: "slug", "operators-first-order-ode" | first %}
In a [previous post]({{ related_post.url | relative_url }}), I explored the operator view for first-order linear ODEs. 

In this post, I expand upon an insight to help me connect this with the linear algebra inspired view of the theory.

The core thesis revolves around the following key takeaways:

- Operator polynomials themselves are linear operators, provided that the base operator is linear.
- Operator polynomials share the eigenfunctions with the base operator, with the characteristic polynomial as the eigenvalues.
- Solving homogeneous operator polynomial equations involves identifying the kernel.
- The kernel is found by finding the eigenfunctions corresponding to null eigenvalues.
- Constant coefficient homogeneous linear polynomials give away those null-eigenvalues readily.
- This insight provides a recipe for solving linear polynomial ODEs using diagonalisation.

### Operator Polynomial as Linear Operators
Let $L$ be a linear operator

$$
L(\alpha f+\beta g)=\alpha Lf+\beta Lg,\quad \alpha,\beta\in\mathbb{C}
$$

Consider a polynomial $T$ in $L$, e.g., 

$$
T=p(L)=aL^2+bL+c
$$

We note that $T=p(L)$ is a linear operator itself:

$$
\begin{align*}
T(\alpha f+\beta g)&=p(L)(\alpha f+\beta g)\\
&=(aL^2+bL+c)(\alpha f+\beta g)\\
&=aL(L(\alpha f+\beta g))+bL(\alpha f+\beta g)+c(\alpha f+\beta g)\\
&=aL(\alpha Lf+\beta Lg)+b(\alpha Lf+\beta Lg)+c\alpha f+c\beta g\\
&=\alpha aL^2f+\beta aL^2g+\alpha b Lf+\beta bLg+\alpha cf+\beta cg\\
&=\alpha(aL^2+bL+c)f+\beta(aL^2+bL+c)g\\
&=\alpha Tf+\beta Tg
\end{align*}
$$

### Eigenvalues of Operator Polynomial Equations
Consider the eigenvalue equation of the base operator

$$
L\psi=\lambda\psi
$$

We note that $\psi$ is also an eigenfunction of $T$. Using the second order example above, we obtain the following:

$$
\begin{align*}
T\psi&=p(L)\psi\\
&=(aL^2+bL+c)\psi\\
&=aL^2\psi+bL\psi+c\psi\\
&=a\lambda^2\psi+b\lambda\psi+c\psi\\
&=(a\lambda^2+b\lambda+c)\psi\\
&=p(\lambda)\psi
\end{align*}
$$

This indicates that the operator polynomial has the same eigenfunctions with eigenvalues

$$
p(\lambda)=a\lambda^2+b\lambda+c
$$

### Finding the Kernel of an Operator Polynomial

### Recipe for Solving Linear Polynomial ODEs
