---
layout: post
title: "Boundary Value Problem and Fredholm Equation"
date: 2026-12-19
slug: boundary-value-fredholm
tags:
  - ordinary differential equations
  - differential equations
  - integral equations
---
{% assign related_post = site.posts | where: "slug", "operators-first-order-ode" | first %}

### Part I: Complex Conjugate of a Function
Let $f\in C([a,b],\mathbb{C})$. We can represent this using two real-valued functions $p,q\in C([a,b],\mathbb{R})$, $p(x)=\Re{f(x)}$ and $q(x)=\Im{f(x)}$ such that we can write, for all $x\in[a,b]$

$$
f(x)=p(x)+iq(x)
$$

The conjugate function is defined as

$$
\overline{f(x)}=p(x)-iq(x)
$$

#### Example:
Let $f(x)\in C([0,2\pi],\mathbb{C})$ be defined as

$$
f(x)=\cos x + i\sin x=e^{ix}
$$

The complex conjugate is

$$
\overline{f(x)}=\cos x - i\sin x=e^{-ix}
$$

### Part II: Inner-Product and Adjoint
For $u,v\in C^2([a,b],\mathbb{C})$, the inner-product is defined as 

$$
\langle v,u\rangle = \int\limits_a^b \overline{v(t)}u(t)\mathrm{d}t
$$

where $\overline{v(t)}$ is the complex conjugate as defined in section I.

#### Example
Let $u(x)=e^{ix}$. The inner product induces a norm which we can compute as

$$
\langle u, u\rangle=\int\limits_0^{2\pi}e^{-ix}e^{ix}\mathrm{d}x=2\pi
$$

If we consider a class of functions $u_n(x)=e^{inx}$ for $n\in\mathbb{N}$, then we get

$$
\langle u_m, u_n\rangle=\int\limits_0^{2\pi}\cos (n-m)x\;\mathrm{d}x+i\int\limits_0^{2\pi}\sin (n-m)x\;\mathrm{d}x=\begin{cases}
\left[\frac{\sin(n-m)x}{n-m}\right]_0^{2\pi}-i\left[\frac{\cos(n-m)x}{n-m}\right]_0^{2\pi}=0,\quad& n\neq m\\
=\int\limits_0^{2\pi}1\;\mathrm{d}x+\int\limits_0^{2\pi}0\;\mathrm{d}x=1,\quad& n=m
\end{cases}
$$

For any operator $L$, the formal adjoint operator $L^\dagger$ is defined implicitly as the operator satisfying the following

$$
\langle v,Lu\rangle=\langle L^\dagger v,u\rangle
$$

### Part II: Self-Adjoint Operator
Let's consider the operator $L=-D^2$. We can derive its adjoint using integration-by-parts twice as follows:

$$
\begin{align*}
\langle v,Lu\rangle&=\int\limits_a^bv(-u^{\prime\prime})\;\mathrm{d}t\\
&=\left[-vu^\prime\right]_a^b+\int\limits_a^b v^\prime u^\prime\;\mathrm{d}t\\
&=\left[-vu^\prime+v^\prime u\right]_a^b-\int\limits_a^bv^{\prime\prime}u\;\mathrm{d}t\\
&=\left[-vu^\prime+v^\prime u\right]_a^b+\int\limits_a^bLv\;u\;\mathrm{d}t\\
\end{align*}
$$

which gives us

$$
\langle v,Lu\rangle-\langle L^\dagger v,u\rangle=W(u,v)(b)-W(u,v)(a)
$$

where $W(u,v)=uv^\prime-u^\prime v$ is the Wronskian. Therefore, with the suitable boundary condition

$$
u(b)v^\prime(b)-u(b)^\prime v(b)=u(a)v^\prime(a)-u(a)^\prime v(a)
$$

$L$ is a self-adjoint operator. Therefore, the eigenvalues of the equation

$$
Ly_n=\lambda_n y_n
$$

are real and the eigenfunctions are orthogonal, i.e.,

$$
\langle\psi_n,\psi_m\rangle=\int\limits_a^b\psi_n(t)\psi_m(t)\mathrm{d}t=0\quad[m\neq n]
$$

### Part III: Explicit Solution With Eigenvalues
[TODO]

### Part IV: Fredholm Equation
[TODO]
