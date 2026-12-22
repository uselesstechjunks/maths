---
layout: post
title: "Piccard Iterations"
date: 2026-12-22
slug: piccard-iterations
tags:
  - integral equations
  - analysis
---
{% assign related_post = site.posts | where: "slug", "second-order-ode-as-ie" | first %}

I discussed Volterra and Fredholm integral equations in the context of ODEs in a previous post (e.g., [here]({{ related_post.url | relative_url }})).

In this post, I'll try to note down the key idea around the existence and uniqueness proof of a solution of such equations. My goal here is to remember the key structure of the argument and capture intuitively why the conditions are there in the proof. 

This essentially is an analysis proof (e.g., Rudin's chapter 7 lists this as an exercise), and I'd need to refer to a few ideas throughout.

### Volterra Equation
Let's consider the Volterra equation of the second kind, that is

$$
y(x)=f(x)+\int\limits_a^x K(x,t)y(t)\,\mathrm{d}t
$$

We assert the following

- $f:[a,b]\to\mathbb{R}$ is a continuous function on $[a,b]$.
- $K:[a,b]^2\to\mathbb{R}$ is also continuous on the rectangle.

We're seeking solutions for $y:[a,b]\to\mathbb{R}$. The equation immediately reveals the initial value condition $y(a)=f(a)$ since

$$
y(a)=f(a)+\cancelto{0}{\int\limits_a^a K(a,t)y(t)\,\mathrm{d}t}=f(a)
$$

#### Aside: Equivalence to a second-order IVP
If we assume that $f$ is differentiable as well and $K_x=\frac{\partial K}{\partial x}$ is continuous, $y$ is also differentiable. If we differentiate, we in fact recover an integro-differential equation as follows:

$$
\begin{align*}
y'(x)&=f'(x)+\frac{\mathrm{d}}{\mathrm{d}x}\left(\int\limits_a^x K(x,t)y(t)\,\mathrm{d}t\right)\\
&=f'(x)+\left(\left(\frac{\mathrm{d}}{\mathrm{d}x}x\right)(K(x,x)y(x))-\left(\frac{\mathrm{d}}{\mathrm{d}x}a\right)(K(x,a)y(a))+\int\limits_a^x\frac{\partial}{\partial x}K(x,t)y(t)\;\mathrm{d}t\right)\\
&=f'(x)+K(x,x)y(x)+\int\limits_a^x K_x(x,t)y(t)\;\mathrm{d}t\\
\end{align*}
$$

Now, for the kernel discussed in the earlier [post]({{ related_post.url | relative_url }})

$$
K(x,t)=-\lambda (x-t)
$$

this gives us

$$
\begin{align*}
y'(x)&=f'(x)-\lambda(\cancelto{0}{x-x})y(x)+\int\limits_a^x -\lambda \;y(t)\;\mathrm{d}t\\
&=f'(x)-\lambda\int\limits_a^x y(t)\;\mathrm{d}t
\end{align*}
$$

this helps us recover the second order ODE 

$$
y''(x)=f''(x)-\lambda y(x)\implies y''(x)+\lambda y(x)=f''(x)
$$

with the second initial value condition as

$$
y'(a)=f'(a)-\lambda\cancelto{0}{\int\limits_a^a y(t)\;\mathrm{d}t}=f'(a)
$$

where we assumed that $f$ was twice differentiable.

So, the Volterra equation is equivalent to the IVP assuming additional differentiability criteria on $f$ and $K$. However, thinking of just the integral equation alone, we are only guaranteed the continuity of $y$ (assuming it exists).

Therefore, we'll be looking for a solution $y\in C([a,b],\mathbb{R})$. The idea revolves around constructing a sequence (and a corresponding series) and leveraging the uniform convergence property to establish that the series (and therefore the sequence) converges to a continuous function. We'd form an iteration process which gets closer to the solution by successively passing it through the integral operator. We'd use the method of induction as the key step during this process.

Uniqueness proof follows a similar argument which I'd discuss shortly afterwards.

#### Existence of a Solution

#### Uniqueness of the Solution

### Fredholm Equation
