---
layout: post
title: "Boundary Value Problem and Eigenfunctions"
date: 2026-12-21
slug: boundary-value-problem-eigenfunction
tags:
  - ordinary differential equations
  - differential equations
  - linear operators
---
{% assign related_post = site.posts | where: "slug", "operators-first-order-ode" | first %}

### Part I: Complex Conjugate of a Function
Every $f\in C([a,b],\mathbb{C})$ can be represented with two real-valued functions $p,q\in C([a,b],\mathbb{R})$, such that

$$
f(x)=p(x)+iq(x),\quad p(x)=\Re{f(x)}, q(x)=\Im{f(x)}
$$

The conjugate is defined as

$$
\overline{f(x)}=p(x)-iq(x)
$$

#### Example:
Let $f(x)\in C([0,2\pi],\mathbb{C})$ be 

$$
f(x)=\cos x + i\sin x=e^{ix}
$$

The conjugate is

$$
\overline{f(x)}=\cos x - i\sin x=e^{-ix}
$$

We note that for real valued functions $f\in C([a,b],\mathbb{R})$, $q(x)=0$ and therefore

$$
\overline{f(x)}=f(x)
$$

### Part II: Inner-Product and Adjoint
Let $u,v\in C([a,b],\mathbb{C})$. The inner-product (generalisation of dot-product) is defined as 

$$
\langle v,u\rangle = \int\limits_a^b \overline{v(t)}u(t)\mathrm{d}t
$$

For $u,v\in C([a,b],\mathbb{R})$, the inner-product is

$$
\langle v,u\rangle = \int\limits_a^b v(t)u(t)\mathrm{d}t
$$

The inner product induces a norm

$$
\lVert u\rVert = \langle u,u\rangle
$$

It's also common to compute inner-product (and the associated norm) with regards to a weight function $w$ as

$$
\lVert u\rVert_w = \langle u,u\rangle_w = \int\limits_a^b w(t)\overline{u(t)}u(t)\mathrm{d}t
$$

#### Example
Let $u(x)=e^{ix}$. The norm is calculated via its inner product with itself:

$$
\langle u, u\rangle=\int\limits_0^{2\pi}e^{-ix}e^{ix}\mathrm{d}x=2\pi
$$

For any operator $L$, the adjoint operator $L^\dagger$ is defined implicitly as the operator satisfying the following

$$
\langle v,Lu\rangle=\langle L^\dagger v,u\rangle
$$

### Part III: Self-Adjoint Operator
The trick to find the adjoint operator typically involves applying integration-by-parts (IBP) on the inner product expression above to shift the derivatives from $u$ to $v$. The following 2 examples illustrate this:

#### Example 1
Let's consider the operator $L=-D^2$ operating on functions $u,v\in C^2([a,b],\mathbb{R})$. We can derive its adjoint operator using IBP twice as follows:

$$
\begin{align*}
\langle v,Lu\rangle&=\int\limits_a^bv(-u^{\prime\prime})\;\mathrm{d}t\\
&=\left[-vu^\prime\right]_a^b+\int\limits_a^b v^\prime u^\prime\;\mathrm{d}t\\
&=\left[-vu^\prime+v^\prime u\right]_a^b-\int\limits_a^bv^{\prime\prime}u\;\mathrm{d}t\\
&=\left[-vu^\prime+v^\prime u\right]_a^b+\int\limits_a^bLv\;u\;\mathrm{d}t
\end{align*}
$$

which gives us

$$
\langle v,Lu\rangle-\langle L^\dagger v,u\rangle=\left[W(u,v)\right]_a^b
$$

where $W(u,v)=uv^\prime-u^\prime v$ is the Wronskian. Therefore, if we restrict the domain of $L$ to the set of functions satisfying

$$
\left[W(u,v)\right]_a^b=0\implies u(b)v^\prime(b)-u^\prime(b)v(b)=u(a)v^\prime(a)-u^\prime(a)v(a)
$$

then $L$ becomes a self-adjoint operator. This is typically achieved with boundary conditions provided in either of the following forms:

- Dirichlet: $y(a)=y(b)=0$
- Neumann: $y^\prime(a)=y^\prime(b)=0$
- Periodic: $y(a)=y(b)$, $y^\prime(a)=y^\prime(b)$

Since every $u,v$ under consideration must satisfy either of these, it achieves $\left[W(u,v)\right]_a^b=0$.

#### Example 2
Let's consider the operator for the general second-order linear ODEs 

$$
L=p_2 D^2+p_1 D+p_0
$$

where $p_0,p_1,p_2\in C^2([a,b],\mathbb{R})$. To find out its adjoint, we apply the operator on functions $u,v\in C^2([a,b],\mathbb{R})$ and apply IBP twice:

$$
\begin{align*}
\langle v,Lu\rangle&=\int\limits_a^bv(p_2 u^{\prime\prime}+p_1 u^\prime+p_0u)\;\mathrm{d}t\\
&=\int\limits_a^b(vp_2)u^{\prime\prime}\;\mathrm{d}t+\int\limits_a^b(vp_1)u^\prime\;\mathrm{d}t+\int\limits_a^b(vp_0)u\;\mathrm{d}t\\
&=\left(\left[vp_2u^\prime\right]_a^b-\int\limits_a^b(vp_2)^\prime u^\prime\;\mathrm{d}t\right)+\left(\left[vp_1u\right]_a^b-\int\limits_a^b(vp_1)^\prime u\;\mathrm{d}t\right)+\int\limits_a^b(vp_0)u\;\mathrm{d}t\\
&=\left(\left[vp_2u^\prime\right]_a^b-\left(\left[vp_2u\right]_a^b-\int\limits_a^b(vp_2)^{\prime\prime}u\;\mathrm{d}t\right)\right)+\left(\left[vp_1u\right]_a^b-\int\limits_a^b(vp_1)^\prime u\;\mathrm{d}t\right)+\int\limits_a^b(vp_0)u\;\mathrm{d}t\\
&=\left[vp_2(u^\prime-u)+vp_1u\right]_a^b+\int\limits_a^b[(vp_2)^{\prime\prime}-(vp_1)^\prime+vp_0]u\;\mathrm{d}t\\
&=\left[p_2u^\prime v+(p_1-p_2)uv\right]_a^b+\langle L^\dagger v,u\rangle
\end{align*}
$$

and therefore

$$
\langle v,Lu\rangle-\langle L^\dagger v,u\rangle=\left[p_2u^\prime v+(p_1-p_2)uv\right]_a^b
$$

where

$$
\begin{align*}
L^\dagger v&=(vp_2)^{\prime\prime}-(vp_1)^\prime+vp_0\\
&=\frac{\mathrm{d}}{\mathrm{d}t}\left(\frac{\mathrm{d}}{\mathrm{d}t}(vp_2)\right)-\frac{\mathrm{d}}{\mathrm{d}t}(vp_1)+vp_0\\
&=\frac{\mathrm{d}}{\mathrm{d}t}(v^\prime p_2+vp^\prime_2)-(v^\prime p_1+vp^\prime_1)+vp_0\\
&=v^{\prime\prime}p_2+v^\prime p^\prime_2+v^\prime p^\prime_2+vp^{\prime\prime}_2-v^\prime p_1-vp^\prime_1+vp_0\\
&=v^{\prime\prime}p_2+(2p^\prime_2-p_1)v^\prime+(p^{\prime\prime}_2-p_1^\prime+p_0)v\\
&=(p_2D^2+(2p^\prime_2-p_1)D+(p^{\prime\prime}_2-p_1^\prime+p_0))\;v\\
\implies L^\dagger&=p_2D^2+(2p^\prime_2-p_1)D+(p^{\prime\prime}_2-p_1^\prime+p_0)
\end{align*}
$$

We had to be careful when writing the expression in operator form, since

$$
p_2D^2v\neq D^2p_2v
$$

Comparing the co-efficients, we see that in order for the operator $L$ to be self-adjoint (at least by the form), the following conditions must hold

$$
\begin{align*}
L&\equiv L^\dagger\\
p_2 D^2+p_1 D+p_0 &\equiv p_2D^2+(2p^\prime_2-p_1)D+(p^{\prime\prime}_2-p_1^\prime+p_0)\\
\implies p_1&=2p^\prime_2-p_1&\implies p_1=p^\prime_2\\
p_0&=p^{\prime\prime}_2-p_1^\prime+p_0&\implies p^\prime_1=p^{\prime\prime}_2
\end{align*}
$$

So, in essence, we just need $p_1=p^\prime_2$ for $L$ to be formally self-adjoint. The form it would have is 

$$
p_2 D^2+p^\prime_2 D+p_0=D(p_2D)+p_0
$$

and the equivalent ODE must have the form

$$
(p_2y^\prime)^\prime+p_0y=r
$$

Now, the boundary condition required for $L$ to be truly self-adjoint is

$$
p_2u^\prime v+(p_1-p_2)uv=p_2u^\prime v+p^\prime_2uv-p_2uv=\left((p_2u)^\prime-p_2u\right)v
$$

### Part IV: Eigenvalues and Eigenfunctions
If $L$ is self-adjoint, the eigenvalues of the equation

$$
L\psi_n=\lambda_n \psi_n
$$

are real and the eigenfunctions are orthogonal, i.e.,

$$
\langle\psi_n,\psi_m\rangle=\int\limits_a^b\psi_n(t)\psi_m(t)\mathrm{d}t=0\quad[m\neq n]
$$

Let's consider the following linear second-order homogeneous ODE with $y\in C^2([0,\pi],\mathbb{R})$, $\lambda\in\mathbb{R}_+$

$$
-y^{\prime\prime}=\lambda y
$$

with Dirichlet boundary conditions $y(a)=y(b)=0$. We derive the following

$$
\psi_n=\sin nx, \lambda_n=n^2
$$

### Part V: Fredholm Equation
[TODO]
