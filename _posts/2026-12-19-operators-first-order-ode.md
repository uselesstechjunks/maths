---
layout: post
title: "Operators for First-Order ODEs"
date: 2026-12-19
slug: operators-first-order-ode
tags:
  - ordinary differential equations
  - differential equations
  - linear operators
---
{% assign related_post = site.posts | where: "slug", "comments-first-order-ode" | first %}

### Part I: Linear Differential Operator
Let's consider the differential operator

$$
D=\frac{\mathrm{d}}{\mathrm{d}x}
$$

with its inverse as

$$
\begin{align*}
Dy(x)&=R(x)\\
\implies y(x)&=D^{-1}R(x)\\
&=\int R(x)\mathrm{d}x+C
\end{align*}
$$

We have to be careful here as operator algebra is not commutative, and "nice" properties don't typically hold here.

The first-order linear ODE can be written using operator equation

$$
Ly=R
$$

where $L=D+P$ is the linear operator for the ODE. We use statement 2 from this earlier [post]({{ related_post.url | relative_url }}) to formulate the operator inverse $L^{-1}$ as follows:

$$
\begin{align*}
Ly&=R\\
\implies y&=L^{-1}R\\
&=(D+P)^{-1}R\\
&=e^{\int -P\mathrm{d}x}\left(\int Re^{\int P\mathrm{d}x}\mathrm{d}x+C\right)
\end{align*}
$$

where the function 

$$
\phi(x)=e^{\int -P\mathrm{d}x}
$$ 

accounts for the "shift" by $P$ in $L$. We note that $\phi(x)>0$ and

$$
\begin{align*}
L\phi(x)&=(D+P)e^{\int -P\mathrm{d}x}\\
&=De^{\int -P\mathrm{d}x}+Pe^{\int -P\mathrm{d}x}\\
&=e^{\int -P\mathrm{d}x}\frac{\mathrm{d}}{\mathrm{d}x}\int -P\mathrm{d}x+Pe^{\int -P\mathrm{d}x}\\
&=-Pe^{\int -P\mathrm{d}x}+Pe^{\int -P\mathrm{d}x}\\
&=0
\end{align*}
$$

and therefore $\phi(x)$ is in the null-space of the operator $L$. In fact, it is the only function in the null-span 

$$
\ker(L)=\{\phi(x)\}
$$

To see, let's push $L$ through a function that is linearly independent of $\phi(x)$ (as we used in the reduction of order example):

$$
\begin{align*}
L\phi(x)&=(D+P)e^{\int -P\mathrm{d}x}v\\
&=De^{\int -P\mathrm{d}x}v+Pe^{\int -P\mathrm{d}x}v\\
&=e^{\int -P\mathrm{d}x}\left(\frac{\mathrm{d}}{\mathrm{d}x}\int -P\mathrm{d}x\right)v+e^{\int -P\mathrm{d}x}v^\prime+Pe^{\int -P\mathrm{d}x}\\
&=-Pe^{\int -P\mathrm{d}x}+e^{\int -P\mathrm{d}x}v^\prime+Pe^{\int -P\mathrm{d}x}\\
&=e^{\int -P\mathrm{d}x}v^\prime
\end{align*}
$$

Since $e^{\int -P\mathrm{d}x}>0$ and $v^\prime\neq 0$ unless $v(x)$ is a constant, it is never 0. Hence, every homogeneous equation $Ly=0$ has $y_C=C\phi(x)$ as its solution. We also note that the particular integral has the form 

$$
y_P=\phi\int\frac{R}{\phi}\mathrm{d}x
$$

### Part II: Volterra Operator
First-order linear ODEs posed as an IVP problem can be written as Volterra equation as follows

$$
\begin{align*}
y^\prime(x)+P(x)y(x)&=R(x)\\
\int\limits_a^xy^\prime(t)\mathrm{d}t+\int\limits_a^xP(t)y(t)\mathrm{d}t&=\int\limits_a^xR(t)\mathrm{d}t\\
y(x)-y(a)&=\int\limits_a^xR(t)\mathrm{d}t+\int\limits_a^x-P(t)y(t)\mathrm{d}t\\
y(x)&=y(a)+\int\limits_a^xR(t)\mathrm{d}t+\int\limits_a^x-P(t)y(t)\mathrm{d}t
\end{align*}
$$

This is a Volterra equation of second kind

$$
y=f+Vy
$$

with $f(x)=y(a)+\int\limits_a^xR(t)\mathrm{d}t$ and the kernel $K(x,t)=-P(t)$. We note that in this form, $y$ still appears in the right side.

We compare this with the direct solution we obtain from the integrating factor method avoiding indefinite integrals by fixing the base point $a$. Let's reuse the null-function from part I as 

$$
\phi(t)=e^{\int\limits_a^t -P(s)\mathrm{d}s}
$$

therefore

$$
\begin{align*}
\int\limits_a^x\left(\frac{y(t)}{\phi(t)}\right)^\prime\mathrm{d}t&=\int\limits_a^x\frac{R(t)}{\phi(t)}\mathrm{d}t\\
\frac{y(x)}{\phi(x)}-\frac{y(a)}{\phi(a)}&=\int\limits_a^x\frac{R(t)}{\phi(t)}\mathrm{d}t\\
y(x)&=\frac{y(a)}{\phi(a)}\phi(x)+\phi(x)\int\limits_a^x\frac{R(t)}{\phi(t)}\mathrm{d}t
\end{align*}
$$

where the solution is given in the explicit form in terms of the null-span vector 

$$
y=c\phi+v\phi
$$

We note that it's not sufficient for the ODE to be in homogeneous form to make the Volterra equation homogeneous. We must also enforce $y(a)=0$ to get the equation in the homogeneous form

$$
y=Vy
$$

This is an eigenvalue-equation where a eigenvalue would correspond to every non-zero function that satisfies this equation. However, using the explicit form, we see that in this case

$$
y(x)=0,\quad\forall x\in[a,b]
$$

The only function that satisfies this is the zero function. Therefore, the homogeneous Volterra operator is shown to have no eigenvalues.
