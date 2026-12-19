---
layout: post
title: "Comments on First-Order ODEs"
date: 2026-12-19
slug: comments-first-order-ode
tags:
  - ordinary differential equations
  - differential equations
  - revision
---
{% assign related_post = site.posts | where: "slug", "first-order-ode" | first %}

I discussed first-order ODEs as a bag-of-tricks [earlier]({{ related_post.url | relative_url }}). In this post, I want to add some additional statements that I need to remember.

#### Statement 1
Since first-order ODEs have only one free constant, it is typically posed as an initial-value problem (IVP). However, one can also provide a boundary value condition as a relation e.g., the periodic problem with $y(a)=y(b)$.

#### Statement 2
All linear first-order ODEs with $y\in C^1([a,b])$, $P,R\in C([a,b])$ (note: not just constant coefficients) are solvable by quadrature:

$$
y^\prime(x)+P(x)y(x)=R(x)
$$

$y(x)$ can be expressed by the following integral, even though the integral has no elementary antiderivative. This is not the same as saying they are solvable _analytically_, which means the solution must be locally given by a convergent power-series.

$$
y=Ce^{\int -P(x)\mathrm{d}x}+e^{\int -P(x)\mathrm{d}x}\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x
$$

Related idea to explore for later: "Liouvillian solution".

Proof:
The standard proof is to "magically know" that we need to multiply the equation by $e^{\int P(x)\mathrm{d}x}$:

$$
\begin{align*}
y^\prime+Py&=R\\
y^\prime e^{\int P(x)\mathrm{d}x}+Pye^{\int P(x)\mathrm{d}x}&=Re^{\int P(x)\mathrm{d}x}\\
(ye^{\int P(x)\mathrm{d}x})^\prime&=Re^{\int P(x)\mathrm{d}x}\\
\int(ye^{\int P(x)\mathrm{d}x})^\prime\mathrm{d}x&=\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\\
ye^{\int P(x)\mathrm{d}x}-C&=\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\\
y&=Ce^{\int -P(x)\mathrm{d}x}+e^{\int -P(x)\mathrm{d}x}\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x
\end{align*}
$$

In my earlier [post]({{ related_post.url | relative_url }}), I derived the integrating factor from the exact-equation form to demystify the magic for myself. However, I didn't leverage the linear nature of the problem. Here, I'll derive it using reduction of order that is typically seen in the context of second-order linear ODEs.

First, we note that the reduced homogeneous form with the complementary function is

$$
y_C^\prime(x)+P(x)y_C(x)=0
$$

This is a separable first-order ODE that we can solve directly

$$
\begin{align}
y_C^\prime&=-Py_C\\
\frac{y_C^\prime}{y_C}&=-P\\
\int\frac{y_C^\prime}{y_C}\mathrm{d}x&=\int-P\mathrm{d}x\\
\ln\lvert y_C\rvert-C_1&=\int -P\mathrm{d}x\\
\lvert y_C\rvert&=e^{C_1+\int -P\mathrm{d}x}\\
y_C&=Ce^{\int -P\mathrm{d}x},\quad C=\pm e^{C_1}
\end{align}
$$

where in step 2, we've assumed that $y_C$ is never $0$ in $[a,b]$. The lost solution of $y_C$ being identically 0 can be recovered by allowing $C=0$.

Now, for the particular integral 

$$
y_P^\prime(x)+P(x)y_P(x)=R(x)
$$

we ensure that $y_P$ is linearly independent of $y_C$, and assume that the solution has the form

$$
y_P(x)=y_C(x)v(x)
$$

(every $y_P\in C^1([a,b])$ can be expressed in the form $y_C(x)v(x)$, although I don't have a convincing argument yet as to why that is).

Differentiating, we obtain

$$
y^\prime_P(x)=y^\prime_C(x)v(x)+y_C(x)v^\prime(x)
$$

This must satisfy the original equation:

$$
\begin{align*}
y_P^\prime+Py_P&=R\\
(y^\prime_Cv+y_Cv^\prime)+Py_Cv&=R\\
(\cancelto{0}{y^\prime_C+Py_C})v+y_Cv^\prime&=R\\
v^\prime&=\frac{R}{y_C}\\
v&=\int\frac{R}{y_C}\mathrm{d}x
\end{align*}
$$

Therefore, the particular integral is (note: must not contain any free constant)

$$
\begin{align*}
y_P&=y_C\int\frac{R}{y_C}\mathrm{d}x\\
&=\cancel{C}e^{\int -P\mathrm{d}x}\int\frac{R}{\cancel{C}e^{\int -P\mathrm{d}x}}\mathrm{d}x\\
&=e^{\int -P\mathrm{d}x}\int Re^{\int P\mathrm{d}x}\mathrm{d}x
\end{align*}
$$

and the general solution is

$$
\begin{align}
y(x)&=y_C(x)+y_P(x)\\
&=Ce^{\int -P\mathrm{d}x}+e^{\int -P\mathrm{d}x}\int Re^{\int P\mathrm{d}x}\mathrm{d}x
\end{align}
$$

which agrees with the magic method.

For convincing ourselves that $y_C(x)+y_P(x)$ is a solution:

$$
\begin{align*}
y^\prime+Py&=y_C+y_P+P(y_C+y_P)\\
&=(y_C+Py_C)+y_P+Py_P\\
&=0+R=R
\end{align*}
$$

It is a longer argument to see why this is the general form. I'll discuss on this in a separate post.

#### Statement 3
Some non-linear first-order ODEs with special forms are solvable by quadrature. Below are some examples I know about:

Example 1: Separable

$$
y^\prime=-\frac{x}{y}
$$

Example 2: Exact

$$
(2xy+3)\,\mathrm{d}x + (x^2+4y)\,\mathrm{d}y = 0
$$

Example 3: Integrating Factor

$$
(3xy + y^2)\,\mathrm{d}x + (x^2 + xy)\,\mathrm{d}y = 0
$$

Example 4: Bernoulli

$$
y^\prime + \frac{y}{x} = y^2
$$

Example 5: Homogeneous

$$
y^\prime = \frac{x^2+y^2}{xy}
$$

Example 6: Linear-Fractional

$$
y^\prime = \frac{x + y + 1}{x - y + 3}
$$

Example 7: Clairaut

$$
y = xy^\prime + (y^\prime)^2
$$

Example 8: Riccati (not-solvable in general)

$$
y^\prime=a(x)+b(x)y+c(x)y^2,\quad a(x)\not\equiv  0, c(x)\not\equiv 0
$$
