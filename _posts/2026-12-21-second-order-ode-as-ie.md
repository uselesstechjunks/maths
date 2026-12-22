---
layout: post
title: "Second-Order ODE as Integral Equations"
date: 2026-12-21
slug: second-order-ode-as-ie
tags:
  - ordinary differential equations
  - differential equations
  - integral equations
---
Let's consider the second-order ODE 

$$
y''+\lambda y=r
$$

I'll try to establish that this leads to two different types of integral equations depending on whether we have this as an initial-value problem (IVP) or a boundary-value problem (BVP).

First, we impose some condition on $y$ - we require $y\in C^2([a,b])$, with one-sided derivatives at the endpoints $a$ and $b$. Integrating once with respect to base-point $a$ to some $x\in[a,b]$, we obtain

$$
\begin{align*}
\int\limits_a^x y''(t)\mathrm{d}t+\int\limits_a^x \lambda y(t)\mathrm{d}t&=\int\limits_a^x r(t)\mathrm{d}t\\
\left[y'(t)\right]_a^x+\int\limits_a^x\lambda y(t)\mathrm{d}t&=\int\limits_a^x r(t)\mathrm{d}t\\
y'(x)-y'(a)+\int\limits_a^x\lambda y(t)\mathrm{d}t&=\int\limits_a^x r(t)\mathrm{d}t\\
\end{align*}
$$

Since $y'(x)$ is a function of $x$, we integrate again with $x$ as the integration variable. To do this cleanly, we're switching the domain variable of $y'$ (and the remainder of the equation above) to $x'$ first:

$$
\begin{align*}
\int_a^x \left(y'(x')-y'(a)+\int_a^{x'}\lambda y(t)\,\mathrm{d}t\right)\mathrm{d}x'&=\int_a^x\int_a^{x'}r(t)\,\mathrm{d}t\,\mathrm{d}x'\\
\int_a^x y'(x')\,\mathrm{d}x'-y'(a)\int_a^x\mathrm{d}x'+\int_a^x\int_a^{x'}\lambda y(t)\,\mathrm{d}t\,\mathrm{d}x'&=\int_a^x\int_a^{x'}r(t)\,\mathrm{d}t\,\mathrm{d}x'\\
[y(x')]_a^x-y'(a)(x-a)+\int_a^x\lambda(x-t)y(t)\,\mathrm{d}t&=\int_a^x(x-t)r(t)\,\mathrm{d}t\quad[\because\text{ Cauchy's repeated integral formula}]\\
y(x)&=y(a)+y'(a)(x-a)-\int_a^x\lambda(x-t)y(t)\,\mathrm{d}t+\int_a^x(x-t)r(t)\,\mathrm{d}t
\end{align*}
$$

{% assign related_post = site.posts | where: "slug", "cauchy-repeated-integral-formula" | first %}

I've used [Cauchy's repeated integral formula]({{ related_post.url | relative_url }}) here.

### IVP as Volterra Equation
Let's assume we're given the initial conditions that

$$
\begin{align*}
y(a)&=0\\
y'(a)&=A
\end{align*}
$$

The equation then becomes 

$$
y(x)=A(x-a)-\int_a^x\lambda(x-t)y(t)\,\mathrm{d}t+\int_a^x(x-t)r(t)\,\mathrm{d}t
$$

which can be written as 

$$
y(x)=f(x)+\int\limits_a^xK(x,t)y(t)\,\mathrm{d}t\Longleftrightarrow y=f+Vy
$$

where

$$
\begin{align*}
K(x,t)&=-\lambda(x-t)\\
f(x)&=A(x-a)+\int_a^x(x-t)r(t)\,\mathrm{d}t
\end{align*}
$$

and

$$
(Vy)(x)=\int\limits_a^xK(x,t)y(t)\,\mathrm{d}t
$$

is the Volterra operator. This equation is in the inhomogeneous form. To get this into the homogeneous form, we must require $f(x)=0$, which means not only do the forcing term should be zero (and therefore, making the ODE a homogeneous ODE), the initial conditions for both $y(a)$ and $y'(a)$ should be 0 as well.

### BVP as Fredholm Equation
If instead, we're provided the boundary-value conditions such that

$$
\begin{align*}
y(a)&=0\\
y(b)&=B
\end{align*}
$$

then we deduce the derivative term $y'(a)$ from the first equation as

$$
\begin{align*}
y(b)&=y'(a)(b-a)-\int_a^b\lambda(b-t)y(t)\,\mathrm{d}t+\int_a^b(b-t)r(t)\,\mathrm{d}t\\
\implies y'(a)&=\frac{1}{b-a}\left(B-\int_a^b(b-t)r(t)\,\mathrm{d}t+\int_a^b\lambda(b-t)y(t)\,\mathrm{d}t\right)
\end{align*}
$$

using this in the original equation again (to get rid of the $y'(a)$ term), we obtain this ugly equation

$$
\begin{align*}
y(x)&=\frac{x-a}{b-a}\left(B-\int_a^b(b-t)r(t)\,\mathrm{d}t+\int_a^b\lambda(b-t)y(t)\,\mathrm{d}t\right)-\int_a^x\lambda(x-t)y(t)\,\mathrm{d}t+\int_a^x(x-t)r(t)\,\mathrm{d}t
\end{align*}
$$

Since this involves integral terms in the form $\int\limits_a^b h(t)\,\mathrm{d}t$ as well as $\int\limits_a^x h(t)\,\mathrm{d}t$, we can leverage the identity

$$
\int\limits_a^b h(t)\,\mathrm{d}t=\int\limits_a^x h(t)\,\mathrm{d}t+\int\limits_x^b h(t)\,\mathrm{d}t
$$

For the terms involving $y(t)$, we therefore obtain

$$
\begin{align*}
\lambda\left[\frac{x-a}{b-a}\left(\int_a^b(b-t)y(t)\,\mathrm{d}t\right)-\int_a^x(x-t)y(t)\,\mathrm{d}t\right]&=\lambda\left[\frac{x-a}{b-a}\left(\int_a^x(b-t)y(t)\,\mathrm{d}t+\int_x^b(b-t)y(t)\,\mathrm{d}t\right)-\int_a^x(x-t)y(t)\,\mathrm{d}t\right]\\
&=\lambda\left[\frac{1}{b-a}\int\limits_a^x[(x-a)(b-t)-(b-a)(x-t)]y(t)\,\mathrm{d}t+\frac{1}{b-a}\int_x^b(x-a)(b-t)y(t)\,\mathrm{d}t\right]\\
&=\frac{\lambda}{b-a}\left[\int\limits_a^x(\cancel{xb}-xt-ab+\cancel{at}-\cancel{bx}+bt+ax-\cancel{at})y(t)\,\mathrm{d}t + \int\limits_x^b(x-a)(b-t)y(t)\,\mathrm{d}t\right]\\
&=\frac{\lambda}{b-a}\left[\int\limits_a^x (b-x)(t-a) y(t)\,\mathrm{d}t+ \int\limits_x^b(x-a)(b-t)y(t)\,\mathrm{d}t\right]\\
&=\lambda\int\limits_a^bK(x,t)y(t)\,\mathrm{d}t
\end{align*}$$

where

$$
\begin{align*}
K(x,t)&=\begin{cases}
\frac{1}{b-a}(b-x)(t-a),\quad a\leq t\leq x\leq b\\
\frac{1}{b-a}(x-a)(b-t),\quad a\leq x\leq t\leq b\\
\end{cases}
\end{align*}
$$

The term containing the forcing function $r$ can also be written using the same kernel. Therefore, the ugly equation becomes

$$
y(x)=f(x)+\lambda\int\limits_a^bK(x,t)y(t)\,\mathrm{d}t\Longleftrightarrow y=f+\lambda Fy
$$

where

$$
f(x)=\frac{x-a}{b-a}B-\int_a^bK(x,t)r(t)\,\mathrm{d}t
$$

and

$$
(Fy)(x)=\int\limits_a^b K(x,t)y(t)\,\mathrm{d}t
$$

is the Fredholm integral operator.

We note that the kernel for the Fredholm equation is symmetric, unlike the Volterra one.
