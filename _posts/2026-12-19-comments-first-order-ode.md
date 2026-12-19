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

$y(x)$ can be expressed the following integral, even though the integral cannot be solved in terms of elementary functions. This is not the same as saying they are solvable _analytically_, which means the solution must be locally given by a convergent power-series.

$$
y=Ce^{-\int P(x)\mathrm{d}x}+e^{-\int P(x)\mathrm{d}x}\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x
$$

Related idea to explore for later: "Liouvillian solution".

Proof:
The standard proof is to "magically know" that if we multiplied the the equation by $e^{\int P(x)\mathrm{d}x}$:

$$
\begin{align*}
y^\prime+Py&=R\\
y^\prime e^{\int P(x)\mathrm{d}x}+Pye^{\int P(x)\mathrm{d}x}&=Re^{\int P(x)\mathrm{d}x}\\
(ye^{\int P(x)\mathrm{d}x})^\prime&=Re^{\int P(x)\mathrm{d}x}\\
\int(ye^{\int P(x)\mathrm{d}x})^\prime\mathrm{d}x&=\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\\
ye^{\int P(x)\mathrm{d}x}-C&=\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x\\
y&=Ce^{-\int P(x)\mathrm{d}x}+e^{-\int P(x)\mathrm{d}x}\int Re^{\int P(x)\mathrm{d}x}\mathrm{d}x
\end{align*}
$$

In my earlier [post]({{ related_post.url | relative_url }}), I've derived the integrating factor from the more general form without leveraging the linear nature of the problem. Here, I'll derive it using the principle of reduction of order that is typically introduced in the context of second order linear ODEs.

First, we note that the reduced homogeneous form with the complementary function is

$$
y_C^\prime(x)+P(x)y_C(x)=0
$$

This is a separable first-order ODE that we can solve directly as

$$
\begin{align}
y_C^\prime&=-Py_C\\
\frac{y_C^\prime}{y_C}&=-P\\
\int\frac{y_C^\prime}{y_C}\mathrm{d}x&=\int-P\mathrm{d}x\\
\ln\lvert y_C\rvert-C_1&=-\int P\mathrm{d}x\\
\lvert y_C\rvert&=e^{C_1-\int P\mathrm{d}x}\\
y_C&=Ce^{-\int P\mathrm{d}x},\quad C=\pm e^{C_1}
\end{align}
$$

where in step 2, we've assumed that $y_C$ is never $0$ in $[a,b]$. The lost solution of $y_C$ being identically 0 can be recovered by allowing $C=0$

Now, for the particular integral for 

$$
y_P^\prime(x)+P(x)y_P(x)=R(x)
$$

we enforce that $y_P$ is linearly independent of $y_C$, and assume that the solution has the form

$$
y_P(x)=y_C(x)v(x)
$$

(every $C^1([a,b])$ can be expressed in the form $y_C(x)v(x)$, although I don't have a convincing argument yet as to why that is).

Differentiating, we obtain

$$
y^\prime_P(x)=y^\prime_C(x)v(x)+y_C(x)v^\prime(x)
$$

Using these in the equation it must satisfy, we obtain

$$
\begin{align}
y_P^\prime+Py_P&=R\\
(y^\prime_Cv+y_Cv^\prime)+Py_Cv&=R\\
(\cancelto{0}{y^\prime_C+Py_C})v+y_Cv^\prime&=R\\
v^\prime&=\frac{R}{y_C}\\
v&=\int\frac{R}{y_C}\mathrm{d}x\\
\implies y_P&=y_C\int\frac{R}{y_C}\mathrm{d}x\\
&=\cancel{C}e^{-\int P\mathrm{d}x}\int\frac{R}{\cancel{C}e^{-\int P\mathrm{d}x}}\mathrm{d}x\\
&=e^{-\int P\mathrm{d}x}\int Re^{\int P\mathrm{d}x}\mathrm{d}x
\end{align}
$$

Therefore, the general solution is

$$
\begin{align}
y(x)&=y_C(x)+y_P(x)\\
&=Ce^{-\int P\mathrm{d}x}+e^{-\int P\mathrm{d}x}\int Re^{\int P\mathrm{d}x}\mathrm{d}x
\end{align}
$$

which agrees with the magic method.

If $y_C(x)+y_P(x)$ being the general solution need convincing, we can see that

$$
\begin{align*}
y^\prime+Py&=y_C+y_P+P(y_C+y_P)\\
&=(y_C+Py_C)+y_P+Py_P\\
&=0+R=R
\end{align*}
$$

#### Statement 3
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

The first-order linear ODE can be written using operator equation

$$
(D+P)y=R
$$

where $L=D+P$ is the linear operator defining the ODE. We note that the result in statement 2 helps us formulate the the operator inverse $L^{-1}$ as follows:

$$
\begin{align*}
(D+P)y&=R\\
\implies y&=(D+P)^{-1}R\\
&=e^{-\int P\mathrm{d}x}\left(\int Re^{\int P\mathrm{d}x}\mathrm{d}x+C\right)
\end{align*}
$$

where the function 

$$
\phi(x)=e^{\int -P\mathrm{d}x}
$$ 

accounting for the "shift" $P$ as op. We note that

$$
\begin{align*}
L\phi(x)&=(D+P)e^{\int -P\mathrm{d}x}\\
&=De^{\int -P\mathrm{d}x}+Pe^{\int -P\mathrm{d}x}\\
&=e^{\int -P\mathrm{d}x}\frac{\mathrm{d}}{\mathrm{d}x}\int -P\mathrm{d}x+Pe^{\int -P\mathrm{d}x}\\
&=-Pe^{\int -P\mathrm{d}x}+Pe^{\int -P\mathrm{d}x}\\
&=0
\end{align*}
$$

and therefore $\phi(x)$ is in the null-space of the operator $L$. In fact, it is the only function in the null-span $\{\phi(x)\}$. To see, let's push the operator through a function that is linearly independent of $phi(x)$ as we used in the reduction of order example:

$$
\begin{align*}
L\phi(x)&=(D+P)e^{\int -P\mathrm{d}x}v\\
&=De^{\int -P\mathrm{d}x}v+Pe^{\int -P\mathrm{d}x}v\\
&=e^{\int -P\mathrm{d}x}\left(\frac{\mathrm{d}}{\mathrm{d}x}\int -P\mathrm{d}x\right)v+e^{\int -P\mathrm{d}x}v^\prime+Pe^{\int -P\mathrm{d}x}\\
&=-Pe^{\int -P\mathrm{d}x}+e^{\int -P\mathrm{d}x}v^\prime+Pe^{\int -P\mathrm{d}x}\\
&=e^{\int -P\mathrm{d}x}v^\prime
\end{align*}
$$

Since $e^{\int -P\mathrm{d}x}>0$ and $v^\prime\neq 0$ unless $v(x)$ is a constant, it is never 0. Hence, every homogeneous equation $Ly=0$ just have $y=C\phi(x)$ as its solution.

#### Statement 4
First-order linear ODEs posed as an IVP problem with $y(a)=A$ can be written with Volterra operator as follows

$$
\begin{align*}
y^\prime(x)+P(x)y(x)&=R(x)\\
\int\limits_a^xy^\prime(t)\mathrm{d}t+\int\limits_a^xP(t)y(t)\mathrm{d}t&=\int\limits_a^xR(t)\mathrm{d}t\\
y(x)-y(a)&=\int\limits_a^xR(t)\mathrm{d}t+\int\limits_a^x-P(t)y(t)\mathrm{d}t\\
y(x)&=A+\int\limits_a^xR(t)\mathrm{d}t+\int\limits_a^x-P(t)y(t)\mathrm{d}t\\
&=f(x)+\int_a^xK(x,t)y(t)\mathrm{d}t\\
&=f(x)+(Vy)(x)
\end{align*}
$$

where 

$$
f(x)=A+\int\limits_a^xR(t)\mathrm{d}t
$$

and

$$
(Vy)(x)=\int_a^xK(x,t)y(t)\mathrm{d}t
$$

with

$$
K(x,t)=-P(t)
$$

We note that for the reduced homogeneous problem, if in addition, the initial value is $y(a)=0$, then this equals to the homogeneous Volterra equation

$$
y(x)=\int_a^xK(x,t)y(t)\mathrm{d}t
$$

#### Statement 5
Some non-linear first-order ODEs are solvable by quadrature. Below are some examples that I know about:

Example 1: Separable

$$
y^\prime=xy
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
y\prime = \frac{x + y + 1}{x - y + 3}
$$

Example 7: Clairaut

$$
y = xy^\prime + (y^\prime)^2
$$

Example 4: Riccati (not-solvable in general)

$$
y^\prime=a(x)+b(x)y+c(x)y^2,\quad a(x)\neq 0, b(x)\neq 0
$$
