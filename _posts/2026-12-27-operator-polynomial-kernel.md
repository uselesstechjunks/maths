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

Therefore, the base operator and the polynomial share the eigenfunctions, not the eigenvalues.

### Finding the Kernel of an Operator Polynomial
To remind of the theory here, let's consider the linear operator on finite dimensional Euclidean vector spaces onto itself (so that it is square)

$$
L:\mathbb{R}^n\to\mathbb{R}^n
$$

Since this is finite dimensional, there is a matrix for this operator such that

$$
L\mathbf{x}=\mathbf{A}\mathbf{x},\quad \mathbf{x}\in\mathbb{R}^n
$$

Let's assume that this matrix diagonalises as 

$$
\mathbf{A}=\boldsymbol{\Phi}\boldsymbol{\Lambda}\boldsymbol{\Phi}^{-1}
$$

Therefore, every eigenvector that correspond to $\lambda=0$ solves it

$$
\mathbf{A}\boldsymbol{\psi}_0=0\cdot\boldsymbol{\psi}_0=\mathbf{0}
$$

Therefore, the kernel of the operator $L$ is spanned by the eigenvectors corresponding to zero-eigenvalues.

$$
\ker(L)=\{\boldsymbol{\psi}_0\,\mid\,\mathbf{A}\boldsymbol{\psi}_0=0\cdot\boldsymbol{\psi}_0\}
$$

Now, going back to the operator polynomial equation, this indicates that for the homogeneous operator polynomial equation of the form

$$
Ty=0
$$

the solution space is the kernel of the operator $T$ which consists of eigenfunctions corresponding to null eigenvalues. Therefore, we obtain the characteristic equation which is nothing but asking to make the eigenvalue of the operator zero

$$
p(\lambda)=a\lambda^2+b\lambda+c=0
$$

Therefore, every root $\lambda_i$ of this characteristic polynomial that makes $p(\lambda_i)=0$ correspond to an independent solution of the homogeneous equation.

I want to highlight that 

- $\lambda$ is not the eigenvalue for $T$, $p(\lambda)$ is.
- $\lambda$ is the eigenvalue of the base operator equation $L\psi=\lambda\psi$.
- As far as the operator equation $Ty=0$ is concerned, $\lambda$ acts just as a parameter.

To emphasize that $\lambda$ is indeed a parameter, we can write $\psi$ as a function of $\lambda$ (every eigenfunction depends on its corresponding eigenvalue).

Once we find this parameter, it pins down the necessary eigenfunctions for $T$ which spans the null-space. Since these eigenfunctions are linearly independent, we apply the superposition principle find the general expression for the null-space of operator $T$

$$
Ty=0\implies y=\sum_{i=1}^n c_i\psi(\lambda_i),\qquad p(\lambda_i)=0,c_i\in\mathbb{C}
$$

### Recipe for Solving Linear Polynomial ODEs
