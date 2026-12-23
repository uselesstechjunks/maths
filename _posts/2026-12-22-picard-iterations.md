---
layout: post
title: "Picard Iterations"
date: 2026-12-22
slug: picard-iterations
tags:
  - integral equations
  - analysis
---
{% assign related_post = site.posts | where: "slug", "second-order-ode-as-ie" | first %}

I discussed Volterra and Fredholm integral equations in the context of ODEs in a previous [post]({{ related_post.url | relative_url }}).

In this post, I'll note down the core idea around the existence and uniqueness proof of a solution of such equations. My goal here is to remember the structure of the argument and understand which conditions must be there for the proof to work.

### Volterra Equation
Let's consider the Volterra equation of the second kind, that is

$$
y(x)=f(x)+\int\limits_a^x K(x,t)y(t)\,\mathrm{d}t
$$

We assert the following

- $f:[a,b]\to\mathbb{R}$ is a continuous function on $[a,b]$.
- $K:[a,b]^2\to\mathbb{R}$ is also continuous on the rectangle $[a,b]\times [a,b]$.

We're seeking solutions for $y:[a,b]\to\mathbb{R}$. We note that since $f$ and $K$ are continuous, $y$ must be continuous as well.

See this [^1] for additional requirements needed in order to be able to recover the IVP from this equation.

#### Core Idea
We'd consider an iterative process that produces a brand-new continuous function at each step by successively passing the output of the previous stage through the Volterra integral operator. We'd construct a sequence out of these functions (and a corresponding series), and prove that they get close to a unique function as we repeat the process indefinitely. This function would be our solution, and the fact that such a limit function exists and is unique is all that is required for the proof.

This essentially is an analysis proof (Baby Rudin's chapter 7 lists this as an exercise). To appreciate the conditions for the proof, I'd introduce them at the step where I use them.

The core idea revolves around leveraging the uniform convergence property to establish that the series (and therefore the sequence) converges to a continuous function. I quickly mention the related concepts here for the sake of completeness.

#### Pointwise Convergence
Consider a sequence $(f_n)$ of continuous functions, $f_n:[a,b]\to\mathbb{R}$. If there exists a function $f:[a,b]\to\mathbb{R}$, such that for every $x\in[a,b]$, however small an $\epsilon>0$ we are given, we can pick a $N(x,\epsilon)\in\mathbb{N}$, such that for every $n>N(x,\epsilon)$, the difference with this function is within $\epsilon$. Formally

$$
\forall x\in[a,b],\forall \epsilon>0, \exists N(x,\epsilon)\in\mathbb{N}, n>N(x,\epsilon)\implies \lvert f_n(x) - f(x)\rvert <\epsilon
$$

When the sequence $(f_n)$ converges pointwise to $f$, we write $f_n\to f$ on $[a,b]$, or

$$
\lim\limits_{n\to\infty} f_n(x)=f(x),\quad \forall x\in[a,b]
$$

#### Uniform Convergence
A stronger version of convergence that requires a single $N(\epsilon)$ to work for a given $\epsilon>0$ for every $x\in[a,b]$ to achieve the same. Formally

$$
\forall \epsilon>0, \exists N(\epsilon)\in\mathbb{N}, n>N(\epsilon), \forall x\in[a,b], \implies \lvert f_n(x) - f(x)\rvert <\epsilon
$$

When the sequence $(f_n)$ converges uniformly to $f$, we write $f_n\to f$ "uniformly" on $[a,b]$, or

$$
\lim\limits_{n\to\infty}\sup_{x\in[a,b]}\lvert f_n(x)-f(x)\rvert=0
$$

#### A Counterexample
The sequence of functions $f_n:[0,1]\to\mathbb{R}$

$$
f_n(x)=x^n
$$

converges pointwise to $f:[0,1]\to\mathbb{R}$

$$
f(x)=\begin{cases}
0,\quad 0\leq x < 1\\
1,\quad x=1
\end{cases}
$$

but it is not uniformly convergent to $f$.

#### Convergence of Series
A series $\sum_{n=1}^\infty f_n(x)$ can be thought of as a sequence of functions of partial sums $(s_k)$ where the partial sums are functions $s_k:[a,b]\to\mathbb{R}$.

$$
s_k(x)=\sum_{n=1}^k f_n(x)
$$

If this sequence converges to $s$, pointwise (or uniformly), the series is said to be converging to $s$ pointwise (or uniformly).

#### Test for Uniform Convergence
The test uses a trick to convert the functional sequence (or series) convergence question into the convergence of a numeric sequence (or series) by using boundedness property.

For a sequence converging pointwise $f_n\to f$, if the difference to this limit function $f$ is bounded 

$$
M_n=\sup_{x\in[a,b]}\lvert f_n(x)-f(x)\rvert
$$

and the bound is diminishing (e.g., $M_n\to 0$ as $n\to\infty$) we've got uniform convergence.

For series, a useful test is as follows: we require every term to be bounded by $M_n$

$$
\lvert f_n(x)\rvert\leq M_n, \forall x\in[a,b]
$$

Then as long as $\sum M_n$ converges, $\sum f_n$ converges uniformly.

The core theorems we have for $f_n\to f$ and $\sum f_n\to f$ uniformly is that 

- $f_n$ is continuous implies $f$ is also continuous
- $\lim\limits_{n\to\infty} \int\limits_a^b f_n=\int\limits_a^b \lim\limits_{n\to\infty} f_n=\int\limits_a^b f$
- $\sum\limits_{n\to\infty} \int\limits_a^b f_n=\int\limits_a^b \sum\limits_{n\to\infty} f_n=\int\limits_a^b f$

#### Existence of a Solution
We start with the baseline

$$
y_0(x)=f(x),\quad \forall x\in[a,b]
$$

and iterations

$$
y_n(x)=f(x)+\int\limits_a^x K(x,t)y_{n-1}(t)\,\mathrm{d}t
$$

We note that every iteration step produces a continuous function since $f$ and $K$ are continuous. Therefore, every function defined in the fashion above is legitimate. We now consider the function representing successive difference

$$
t_n(x)=y_n(x)-y_{n-1}(x)
$$

and note that 

$$
t_1(x)=y_1(x)-y_0(x)=\int\limits_a^x K(x,t)f(t)\,\mathrm{d}t
$$

Since we assumed $f$ and $K$ to be continuous, they are bounded. Let's assume that the bounds are

$$
\forall x\in[a,b],\;\lvert f(x)\rvert \leq M,\qquad a\leq t\leq x\leq b,\;\lvert K(x,t)\rvert \leq L
$$

Therefore

$$
\begin{align*}
\lvert t_1\rvert &= \left\lvert \int\limits_a^x K(x,t)f(t)\,\mathrm{d}t\right\rvert\\
&\leq \left\lvert \int\limits_a^x LM\,\mathrm{d}t\right\rvert\\
&=LM(x-a)
\end{align*}
$$

Doing this again, we get

$$
\begin{align*}
\lvert t_2\rvert &= \left\lvert \int\limits_a^x K(x,t)\left(y_1(t)-y_0(t)\right)\,\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^x \lvert K(x,t)\rvert\lvert(y_1(t)-y_0(t)\rvert)\,\mathrm{d}t\\
&\leq \int\limits_a^x L\cdot LM(t-a)\,\mathrm{d}t\\
&=\frac{L^2M(x-a)^2}{2}
\end{align*}
$$

Doing this again, we get

$$
\begin{align*}
\lvert t_3\rvert &= \left\lvert \int\limits_a^x K(x,t)\left(y_2(t)-y_1(t)\right)\,\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^x \lvert K(x,t)\rvert\lvert(y_2(t)-y_1(t)\rvert)\,\mathrm{d}t\\
&\leq \int\limits_a^x L\cdot \frac{L^2M(t-a)^2}{2}\,\mathrm{d}t\\
&=\frac{L^3M(x-a)^3}{3\cdot 2}
\end{align*}
$$

Therefore, we assume for our induction step that

$$
\begin{align*}
\lvert t_{n-1}\rvert &\leq \frac{L^{n-1}M(x-a)^{n-1}}{(n-1)!}
\end{align*}
$$

and following a similar process, we show

$$
\begin{align*}
\lvert t_n\rvert &= \left\lvert \int\limits_a^x K(x,t)\left(y_{n-1}(t)-y_{n-2}(t)\right)\,\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^x \lvert K(x,t)\rvert\lvert(y_{n-1}(t)-y_{n-2}(t)\rvert)\,\mathrm{d}t\\
&\leq \int\limits_a^x L\cdot \frac{L^{n-1}M(t-a)^{n-1}}{(n-1)!}\,\mathrm{d}t\\
&=\frac{L^nM(x-a)^n}{n!}
\end{align*}
$$

We're still not done yet. The bound on the right is a function of $x$. However, since $L,M>0$, the maximum it can achieve is entirely driven by the $(x-a)$ term which obtains its max at the end of the interval. Therefore we finally obtain bounds in terms of numbers.

$$
\lvert t_n\rvert\leq \frac{L^nM(x-a)^n}{n!} \leq \frac{L^nM(b-a)^n}{n!}=M_n
$$

We now note that 

$$
\sum_{n=1}^\infty M_n=\sum_{n=1}^\infty\frac{L^nM(b-a)^n}{n!}=M(e^{L(b-a)}-1)<\infty
$$

Therefore $\sum t_n$ is uniformly convergent. 

Now, let's assume that this converges towards a function $t$. We notice

$$
\begin{align*}
\sum_{n=1}^k y_n-y_{n-1}=y_k-y_0
\end{align*}
$$

Therefore, we infer that $\sum_{n=1}^\infty y_n-y_{n-1}$ converges uniformly to $y-y_0=t$, hence there must exist a $y=t+y_0$.

#### Uniqueness of the Solution
The uniqueness proof is simpler and doesn't produce anything new. We leverage the same trick to form tighter and tighter bounds. First, let's assume that the solution is not unique and in fact there exists another solution $y^\ast\in C([a,b])$. Since both $y$ and $y^\ast$ are continuous on $[a,b]$, they are bounded and therefore, their difference is also bounded. We assume that 

$$
\lvert y(x)-y^\ast(x)\rvert\leq P
$$

Since both are solutions to the integral equation, we can use the formula to justify that

$$
\begin{align*}
\lvert y(x)-y^\ast(x)\rvert&= \left\lvert \int\limits_a^x K(x,t)(y(t)-y^\ast(t))\;\mathrm{d}t\right\rvert\\
&\leq \int\limits_a^x \lvert K(x,t)\rvert\lvert y(t)-y^\ast(t)\rvert\;\mathrm{d}t\\
&\leq \int\limits_a^x LP\,\mathrm{d}t\\
&=LP(x-a)
\end{align*}
$$

By following this $n$ times, we can establish that we get an ever tighter bound of the form

$$
\begin{align*}
\lvert y(x)-y^\ast(x)\rvert\leq \frac{L^nP(b-a)^n}{n!}
\end{align*}
$$

Since the term on the right vanishes as $n\to\infty$, we infer

$$
\lvert y(x)-y^\ast(x)\rvert=0\implies y(x)=y^\ast(x)
$$

#### Summary
- Continuity gives boundedness and continuous $y_n$.
- The variable upper limit gives $(x-a)^n/n!$.
- A finite interval gives $b-a<\infty$.
- Uniform convergence gives a continuous limit that passes through the integral.

### Fredholm Equation

[^1]: Equivalence to the Second-order IVP for a Specific Choice of Kernel: The equation immediately reveals the initial value condition $y(a)=f(a)$ since
      
      $$
      y(a)=f(a)+\cancelto{0}{\int\limits_a^a K(a,t)y(t)\,\mathrm{d}t}=f(a)
      $$
      
      If we assume that $f$ is differentiable (in addition to being continuous) and $K_x=\frac{\partial K}{\partial x}$ is continuous, $y$ is also differentiable. If we differentiate, we in fact recover an integro-differential equation as follows:
      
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
      
      So, the Volterra equation is equivalent to the IVP assuming additional differentiability criteria on $f$ and $K$. 
      
      However, thinking of just the integral equation alone, we are only guaranteed the continuity of $y$ (assuming it exists).
