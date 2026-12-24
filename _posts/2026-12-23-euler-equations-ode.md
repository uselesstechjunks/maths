---
layout: post
title: "Euler Equations for ODEs"
date: 2026-12-23
slug: euler-equations-ode
tags:
  - ordinary differential equations
  - differential equations
---
{% assign related_post = site.posts | where: "slug", "comments-first-order-ode" | first %}

In this post, I'll discuss a few special types of second-order linear ODEs with variable coefficients 

$$
a(x)y''+b(x)y'+c(x)y=f(x)
$$

for which we obtain a solution using quadrature (statement 2 of this [post]({{ related_post.url | relative_url }})).

### Ansatz
For some, we can "guess" one solution to the reduced homogeneous equation

$$
a(x)y''_h+b(x)y'_h+c(x)y_h=0
$$

{% assign related_post = site.posts | where: "slug", "variation-of-parameter" | first %}
by pattern matching, and recover the other using reduction of order. 

Once we have $y_1$ and $y_2$, we can use [variation of parameter]({{ related_post.url | relative_url }}) to find the solution for the original ODE.

1. $y=c$ for $ay''+by'=0$
Why it works? $y'=y''=0$ and therefore $y=c$ is a solution.

2. $y=e^x$ if $a+b+c=0$
Assuming $y=e^x$ reduces the ODE into the algebraic equation $e^x(a+b+c)=0$. Examples:

$$
\begin{align*}
y''-2y'+y=0\\
xy''-2xy'+2xy=0
\end{align*}
$$

3. $y=e^{-x}$ if $a-b+c=0$ such as

$$
y''+2xy-2y=0
$$

### Euler Equations
For the constant coefficient case

$$
ay''+by'+cy=0
$$

we convert this into an algebraic equation (a second-degree polynomial) by using the eigenfunction of the operator $D$ as an ansatz.

In general this is not possible if the coefficients are not constant, but for specific-forms it is. Let's consider the ODEs of this form:

$$
ax^2y''+bxy'+cy=0,\quad a,b,c\in\mathbb{R}
$$

#### The Operator Eigenfunction Ansatz
If we consider the operator (Euler operator)

$$
\theta=x\frac{\mathrm{d}}{\mathrm{d}x}
$$

and compute the terms till the second order, we get

$$
\begin{align*}
\theta y&=x\frac{\mathrm{d}}{\mathrm{d}x}y=xy'\\
\theta^2 y&=x\frac{\mathrm{d}}{\mathrm{d}x}\left(x\frac{\mathrm{d}}{\mathrm{d}x}y\right)\\
&=x\frac{\mathrm{d}}{\mathrm{d}x}(xy')\\
&=x(1\cdot y'+xy'')\\
&=xy'+x^2y''
\end{align*}
$$

Therefore, the ODE becomes a polynomial in the operator $\theta$ as follows:

$$
ax^2y''+bxy'+cy=a(xy'+x^2y'')+(b-a)xy'+cy=\{a\theta^2+(b-a)\theta+c\}y=0
$$

To convert this into an algebraic problem, we need to identify the operator eigenfunction and use it as an ansatz. The eigenvalue problem

$$
\theta y=\lambda y
$$

is a first-order ODE and therefore, the operator eigenfunction can be retrieved as

$$
\begin{align*}
x\frac{\mathrm{d}y}{\mathrm{d}x}&=\lambda y\\
\int\frac{\mathrm{d}y}{y}&=\lambda\int\frac{\mathrm{d}x}{x}\quad[x\neq 0,y\neq 0]\\
\ln\lvert y\rvert&=\lambda\ln\lvert x\rvert+C\\
\lvert y\rvert&=e^C\lvert x\rvert^\lambda\\
y&=Ax^\lambda, A=\pm e^C\in\mathbb{R}_{\neq 0}
\end{align*}
$$

for as long as $x\neq 0$. Indeed, using this as an ansatz, we get

$$
\begin{align*}
y&=Ax^\lambda\\
y'&=A\lambda x^{\lambda-1}\\
y''&=A\lambda(\lambda-1) x^{\lambda-2}
\end{align*}
$$

and the ODE becomes

$$
\begin{align*}
ax^2y''+bxy'+cy&=ax^2(A\lambda(\lambda-1) x^{\lambda-2})+bx(A\lambda x^{\lambda-1})+cAx^\lambda\\
&=Ax^\lambda(a\lambda(\lambda-1)+b\lambda+c)\\
&=Ax^\lambda(a\lambda^2+(b-a)\lambda+c)
\end{align*}
$$

which reflects the operator polynomial.

#### Three Forms

#### Negative Domains and Exponential Substitute

#### Singularity

#### Translation
