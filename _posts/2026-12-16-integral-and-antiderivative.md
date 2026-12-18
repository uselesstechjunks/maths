---
layout: post
title: "Integral and Antiderivative"
date: 2026-12-16
slug: integral-and-antiderivative
tags:
  - analysis
---
In some books or lecture notes, particularly in the context of differential equations, I've seen people refer to the indefinite integral and then write 

$$
\int\limits_0^x f(x)\mathrm{d}x
$$

I initially thought these two must be interchangeable since we can assign the role of the constant of integration to the value at the lower limit. In my head what I had was something along these lines:

$$
\begin{align*}
\int f(x)\mathrm{d}x&\equiv\int\limits_0^x f(x)\mathrm{d}x\\
\therefore\quad F(x)+C&\equiv F(x)-F(0)\\
\therefore\quad C&\equiv -F(0)
\end{align*}
$$

where $F(x)$ is the antiderivative of $f(x)$ such that 

$$
F^\prime(x)=f(x)
$$

It's wrong! Here are couple of observations:

#### Observation I
Say, $f(x)=\cos x$ so we have $F(x)=\sin x$. Consider a generic interval of integration $[a,b]$. For $x\in[a,b]$

$$
\begin{align*}
\int\limits_a^x\cos x\;\mathrm{d}x&=\left[\sin x\right]_a^x\\
&=\sin x-\sin a
\end{align*}
$$

But, $\forall a, \sin a\in[-1,1]$, it cannot not capture arbitrary constants, e.g., $42$. So, even though $\sin x-\sin a$ is "an" antiderivative, it's not equivalent to the general form $\sin x + C$.

#### Observation II
With $f(x)=e^x$, we get

$$
\begin{align*}
\int\limits_a^xe^x\;\mathrm{d}x&=\left[e^x\right]_a^x\\
&=e^x-e^a
\end{align*}
$$

But $e^a>0$ which means this only captures the family of antiderivatives where the constant is negative.

So, here, I am trying to understand these two objects from the first principle. To make things unambiguous, I'll be using $t$ as the variable of integration instead of $x$ since $x$ appears already in the limit of integration.

I'll be making use of these following standard results from analysis

#### Extreme Value Theorem
If $f\in C([a,b],R)$ be our function, there must exist two points $p,q\in[a,b]$ that bounds $f(x)$ \forall x\in[a,b], i.e.,

$$
m=f(p)\leq f(x)\leq f(q)=M
$$

#### Intermediate Value Theorem
Let $f\in C([a,b],R)$ and $\xi$ be any value between $f(a)$ and $f(b)$ (inclusive). Then there must exist a $x\in[a,b]$ taking on that intermediate value such that $f(x)=\xi$.

#### Mean Value Theorem
Let $f\in C([a,b],R)$ and $f\in C^1((a,b),R)$. There must exist a $\mu\in[a,b]$ such that 

$$
f(b)-f(a)=f^\prime(\mu)(b-a)
$$

Its integral version is also useful

$$
\begin{align*}
\int\limits_a^bf(t)\mathrm{d}t=f(\mu)(b-a)
\end{align*}
$$

which can be derived as follows:

1) By EVT, we get $p,q\in[a,b]$ such that $f(p)\leq f(x)\leq f(q)$.
2) Integrating and using monotonicity of integration

$$
\begin{align*}
\int\limits_a^bf(p)\mathrm{d}t\leq\int\limits_a^bf(t)\mathrm{d}t\leq \int\limits_a^bf(q)\mathrm{d}t\\
f(p)\int\limits_a^b\mathrm{d}t\leq\int\limits_a^bf(t)\mathrm{d}t\leq f(q)\int\limits_a^b\mathrm{d}t\\
f(p)(b-a)\leq\int\limits_a^bf(t)\mathrm{d}t\leq f(q)(b-a)\\
f(p)\leq\frac{1}{b-a}\int\limits_a^bf(t)\mathrm{d}t\leq f(q)
\end{align*}
$$

3) We can apply IVT for the intermediate value $\xi=\frac{1}{b-a}\int\limits_a^bf(t)\mathrm{d}t$ and assert that there must be an $x\in[a,b]$ such that

$$
\begin{align*}
f(x)=\xi\implies \int\limits_a^bf(t)\mathrm{d}t=f(x)(b-a)
\end{align*}
$$

### Antiderivative and Integrals
Let $f\in C([a,b],R)$ be our integrand. We want to

- establish that $f$ has an antiderivative
- find the general form for its antiderivative $F$

### Part I: Existence of an Antiderivative
We consider the definite integral with a constant lower limit and a variable upper limit and argue that this is an antiderivative of $f$.

$$
V(x)=\int\limits_a^x f(t)\mathrm{d}t
$$

Differentiating via the first principle we get

$$
\begin{align*}
V^\prime(x)&=\lim\limits_{h\to 0}\frac{V(x+h)-V(x)}{h}\\
&=\lim\limits_{h\to 0}\frac{1}{h}\left(\int\limits_a^{x+h}f(t)\mathrm{d}t-\int\limits_a^xf(t)\mathrm{d}t\right)\\
&=\lim\limits_{h\to 0}\frac{1}{h}\left(\cancel{\int\limits_a^xf(t)\mathrm{d}t}+\int\limits_x^{x+h}f(t)\mathrm{d}t-\cancel{\int\limits_a^xf(t)\mathrm{d}t}\right)\\
&=\lim\limits_{h\to 0}\frac{1}{h}\int\limits_x^{x+h}f(t)\mathrm{d}t
\end{align*}
$$

It's tempting seeing its $\frac{0}{0}$ form to invoke L'Hopital, but that relies on being able to differentiate the numerator, which in this case is the very thing we're trying to prove exists. It seems that we're stuck as we cannot evaluate this limit directly.

We know what the limit should be (its $f(x) $), and perhaps going back to $\epsilon-\delta$ would help.

Since $f$ is continuous in $[a,b]$, it is continuous at any $x\in[a,b]$. Therefore, for any $\epsilon>0$, there exists a $\delta>0$ such that

$$
0 < \lvert t-x\rvert < \delta,\quad \lvert f(t)-f(x)\rvert\leq\epsilon
$$

Since $t-x\leq h$, this works out if we choose $\delta=h$. Now, 

[TODO]

We can convince ourselves with the Leibniz rule. Although, this does not work as a "proof" as the reasoning is circular.

$$
\begin{align*}
V^\prime(x)&=\frac{\mathrm{d}}{\mathrm{d}x}\int\limits_a^x f(t)\mathrm{d}\\
&=\left(\frac{\mathrm{d}}{\mathrm{d}x}x\right)f(x)-\cancelto{0}{\left(\frac{\mathrm{d}}{\mathrm{d}x}a\right)}f(a)+\int\limits_a^x\frac{\partial}{\partial x}f(t)\mathrm{d}t\\
&=1\cdot f(x)-\int\limits_a^x 0\cdot\mathrm{d}t\\
&=f(x)
\end{align*}$$

### Part II: General form of an Antiderivative
For the general form, we consider $F(x)$ such that $F^\prime(x)=f(x)$. Since 

[TODO]

### Conclusion
We note that $\int f(x)\mathrm{d}x$ and $\int\limits_0^x f(x)\mathrm{d}x$ (or, more generally $\int\limits_a^x f(t)\mathrm{d}t$) are not the same object. The first one is the typical definition of an antiderivative, the second one is, however, commonly used in solving differential equations. I hope I'd be able to infer what the author means when they write $\int\limits^x f(x)\mathrm{d}x$ as the indefinite integral from the surrounding context.
