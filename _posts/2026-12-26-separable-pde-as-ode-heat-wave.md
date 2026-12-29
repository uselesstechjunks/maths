---
layout: post
title: "Separable PDEs as ODEs: Heat and Wave Equations"
date: 2026-12-26
slug: separable-pde-as-ode-heat-wave
tags:
  - ordinary differential equations
  - partial differential equations
---
Typically PDEs are harder to solve than ODEs. However, some PDEs are actually ODEs in disguise.

### Heat and Wave Equation
These two equations concern themselves with functions of form $A(x,t)$ of two variables, $t$ being time and $x$ being 1D space

$$
A:(x,t)\mapsto A(x,t), \qquad 
\begin{cases}
t\in [0,\infty),\\ 
x\in [0,L]
\end{cases}
$$

The heat equation is first-order in time and second-order in space.

$$
\frac{\partial A(x,t)}{\partial t}=\kappa \frac{\partial^2 A(x,t)}{\partial x^2}
$$

where $\kappa>0$ is the diffusion constant.

The wave equation is second-order in both:

$$
\frac{\partial^2 A(x,t)}{\partial t^2}=c^2 \frac{\partial^2 A(x,t)}{\partial x^2}
$$

Typical problems involves boundary-value conditions for $x$ and initial-value conditions on $t$.

For 3D spatial dimension, these can be written in the vector notation, e.g.,

$$
\begin{align*}
A_t&=\kappa\;\nabla_\mathbf{x}^2A\\
A_{tt}&=c^2\;\nabla_\mathbf{x}^2A
\end{align*}
$$

where $\nabla_\mathbf{x}^2$ is the Laplacian. In 3D (e.g., $\mathbf{x}=(x,y,z)^T\in\mathbb{R}^3$), this represents

$$
\nabla_\mathbf{x}^2=\frac{\partial^2}{\partial x^2}+\frac{\partial^2}{\partial y^2}+\frac{\partial^2}{\partial z^2}
$$

### Separable Ansatz
We consider a simple ansatz for $A$ which decouples the influence of $x$ and $t$ into two independent factors 

$$
A(x,t)=f(x)g(t)
$$

where 

$$
\begin{align*}
f:[0,L]\to\mathbb{R}\\
g:[0,\infty)\to\mathbb{R}
\end{align*}
$$

(I am not yet convinced whether this reduces the function-classes that can be modeled via this approach. Once I figure out, this would be a follow up post).

Differentiating, we obtain

$$
\frac{\partial A(x,t)}{\partial x}=\frac{\partial f(x)}{\partial x}g(t)+f(x)\frac{\partial g(t)}{\partial x}=\frac{\mathrm{d}f(x)}{\mathrm{d}x}g(t)
$$

Differentiating again,

$$
\begin{align*}
\frac{\partial^2 A(x,t)}{\partial x^2}&=\frac{\partial}{\partial x}\left(\frac{\mathrm{d}f(x)}{\mathrm{d}x}g(t)\right)\\
&=\frac{\partial}{\partial x}\left(\frac{\mathrm{d}f(x)}{\mathrm{d}x}\right)g(t)+\frac{\mathrm{d}f(x)}{\mathrm{d}x}\frac{\partial}{\partial x}g(t)\\
&=\frac{\mathrm{d}^2f(x)}{\mathrm{d}x^2}g(t)
\end{align*}
$$

Similarly

$$
\frac{\partial A(x,t)}{\partial t}=\frac{\partial f(x)}{\partial t}g(t)+f(x)\frac{\partial g(t)}{\partial t}=f(x)\frac{\mathrm{d}g(t)}{\mathrm{d}t}
$$

Considering the wave equation for the time being, we differentiate again

$$
\frac{\partial^2 A(x,t)}{\partial t^2}=f(x)\frac{\mathrm{d}^2g(t)}{\mathrm{d}t^2}
$$

Therefore, we obtain

$$
\begin{align*}
\frac{\partial^2 A(x,t)}{\partial t^2}&=c^2 \frac{\partial^2 A(x,t)}{\partial x^2}\\
\implies f(x)\frac{\mathrm{d}^2g(t)}{\mathrm{d}t^2}&=c^2g(t)\frac{\mathrm{d}^2f(x)}{\mathrm{d}x^2}
\end{align*}
$$

If we assume that $f,g\neq 0$ in their domains, then we can rearrange this into the separable form:

$$
\begin{align*}
\frac{1}{c^2g(t)}\frac{\mathrm{d}^2g(t)}{\mathrm{d}t^2}&=\frac{1}{f(x)}\frac{\mathrm{d}^2f(x)}{\mathrm{d}x^2}
\end{align*}
$$

Since the left and right hand sides are functions of different independent variables, they can only be equal is if they are both equal to some constant. 

Let's assume that this constant is $\lambda$. This produces two linear second-order ODEs with constant coefficients which can be solved using standard methods.

$$
\begin{align*}
\frac{\mathrm{d}^2f(x)}{\mathrm{d}x^2}&=\lambda f(x)\\
\frac{\mathrm{d}^2g(t)}{\mathrm{d}t^2}&=\lambda c^2 g(t)
\end{align*}
$$

The equivalent ODEs can be formed for the heat equation using an identical procedure to obtain

$$
\begin{align*}
\frac{\mathrm{d}^2f(x)}{\mathrm{d}x^2}&=\lambda\, f(x)\\
\frac{\mathrm{d}g(t)}{\mathrm{d}t}&=\lambda \kappa\, g(t)
\end{align*}
$$

In a follow-up post, I'll cover the following:
- prove that the equations are in self-adjoint form
- take boundary-value conditions at $(0,L)$ and initial value conditions on $t=0$ to calculate eigenfunctions in $\sin$ and $\cos$
- using projection method to compute the coefficients in the eigenbasis
- connect it with Fourier series expansion
