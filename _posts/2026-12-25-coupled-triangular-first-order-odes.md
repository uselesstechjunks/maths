---
layout: post
title: "Coupled Triangular First-Order ODEs"
date: 2026-12-25
slug: coupled-triangular-first-order-odes
tags:
  - ordinary differential equations
---
### System of Coupled First-Order ODEs
Let's consider the system of coupled first-order ODEs of the form

$$
\begin{align*}
\frac{\mathrm{d}x(t)}{\mathrm{d}t}&=ax(t)+by(t)+f(t)\\
\frac{\mathrm{d}y(t)}{\mathrm{d}t}&=cx(t)+dy(t)+g(t)\\
\end{align*}
$$

where $a,b,c,d\in\mathbb{R}$ are constants. Finding a solution here means finding $x(t)$ and $y(t)$ by quadrature. The two given functions, $f,g$, are called source functions or forcing functions.

This can be written in the matrix form as follows

$$
\begin{pmatrix}
\dot{x}(t) \\
\dot{y}(t)
\end{pmatrix}=
\begin{pmatrix}
a & b\\
c & d
\end{pmatrix}
\begin{pmatrix}
x(t)\\
y(t)
\end{pmatrix}
+
\begin{pmatrix}
f(t)\\
g(t)
\end{pmatrix}
$$

or, using vector notation, as 

$$
\dot{\mathbf{x}}(t)=\mathbf{A}\mathbf{x}(t)+\mathbf{f}(t)
$$

where

$$
\mathbf{x}(t)=\begin{pmatrix}
x(t)\\
y(t)
\end{pmatrix},
\quad
\mathbf{A}=\begin{pmatrix}
a & b\\
c & d
\end{pmatrix},
\quad
\mathbf{f}(t)=\begin{pmatrix}
f(t)\\
g(t)
\end{pmatrix},
$$

### Triangular Systems
In this post, I'll consider the triangular case (i.e., the matrix $\mathbf{A}$ is triangular). This typically happens in systems such as

$$
A\longrightarrow B\longrightarrow C
$$

where $A$ transforms into $B$ temporarily (could be an unstable intermediate state) which in turn transforms into a stable $C$.

The evolution equation for such systems can be written as, for some $k_1,k_2>0$,

$$
\begin{align*}
\frac{\mathrm{d}A(t)}{\mathrm{d}t}&=-k_1A(t)&\quad A(0)=A_0\\
\frac{\mathrm{d}B(t)}{\mathrm{d}t}&=k_1A(t)-k_2B(t)&\quad B(0)=B_0\\
\frac{\mathrm{d}C(t)}{\mathrm{d}t}&=k_2B(t)&\quad C(0)=C_0
\end{align*}
$$

### Constraints from Conservation of Mass
In such systems, the overall mass is preserved

$$
A(0)+B(0)+C(0)=A(t)+B(t)+C(t)=A(\infty)+B(\infty)+C(\infty)
$$

We validate that the changes, accordingly, add up to 0

$$
\frac{\mathrm{d}A(t)}{\mathrm{d}t}+\frac{\mathrm{d}B(t)}{\mathrm{d}t}+\frac{\mathrm{d}C(t)}{\mathrm{d}t}=0
$$

We also note that $C(t)$ is completely determined by $A(t)$ and $B(t)$ and the initial conditions 

$$
C(t)=A_0+B_0+C_0-A(t)-B(t)
$$

Therefore, finding the solution of such a system reduces to solving the system

$$
\begin{pmatrix}
\frac{\mathrm{d}A(t)}{\mathrm{d}t} \\
\frac{\mathrm{d}B(t)}{\mathrm{d}t}
\end{pmatrix}=
\begin{pmatrix}
-k_1 & 0\\
k_1 & -k_2
\end{pmatrix}
\begin{pmatrix}
A(t)\\
B(t)
\end{pmatrix}
$$

which we note to be lower triangular.

### Solving the Triangular System
Here are the key steps:
- Due to the triangular structure, the first row corresponds to a separable first-order ODE for $A$ which we solve directly.
- Using this in the second row results in an inhomogeneous linear first-order ODE for $B$ which can be solved using an integrating factor.

#### Different Decay Rates
We first consider the case where $k_1\neq k_2$.

From the first row, we obtain

$$
\frac{\mathrm{d}A(t)}{\mathrm{d}t}=-k_1A(t)
$$

which produces 

$$
A(t)=A_0e^{-k_1t}
$$

Now, the second equation involving $B$ becomes

$$
\frac{\mathrm{d}B(t)}{\mathrm{d}t}=A_0k_1e^{-k_1t}-k_2B(t)
$$

Rearranging, this is a linear inhomogeneous first-order ODE 

$$
\frac{\mathrm{d}B(t)}{\mathrm{d}t}+k_2B(t)=A_0k_1e^{-k_1t}
$$

{% assign related_post = site.posts | where: "slug", "first-order-ode" | first %}
which can be solved at once using integrating factor (see this [post]({{ related_post.url | relative_url }}))

$$
e^{\int k_2\mathrm{d}t}=e^{k_2t}
$$

which produces

$$
\begin{align*}
\frac{\mathrm{d}}{\mathrm{d}t}(B(t)e^{k_2t})&=A_0k_1e^{(k_2-k_1)t}\\
B(t)e^{k_2t}&=\int A_0\,k_1\,e^{(k_2-k_1)t}\mathrm{d}t+K'\\
B(t)&=\frac{A_0k_1}{k_2-k_1}\frac{e^{(k_2-k_1)t}}{e^{k_2t}}+\frac{K}{e^{k_2t}}\quad[\because k_1\neq k_2]\\
&=\frac{A_0k_1}{k_2-k_1}e^{-k_1t}+Ke^{-k_2t}
\end{align*}
$$

Using the initial value $B(0)=B_0$ we obtain

$$
\begin{align*}
B_0&=\frac{A_0k_1}{k_2-k_1}e^{-k_1\cdot 0}+Ke^{-k_2\cdot 0}\\
\implies K&=B_0-\frac{A_0k_1}{k_2-k_1}
\end{align*}
$$

Hence, the final solution is

$$
\begin{align*}
A(t)&=A_0e^{-k_1t}\\
B(t)&=\frac{A_0k_1}{k_2-k_1}e^{-k_1t}+\left(B_0-\frac{A_0k_1}{k_2-k_1}\right)e^{-k_2t}\\
&=\frac{A_0k_1}{k_2-k_1}(e^{-k_1t}-e^{-k_2t})+B_0e^{-k_2t}
\end{align*}
$$

We can quickly verify that this satisfies the initial conditions since

$$
\begin{align*}
A(0)&=A_0e^{-k_1\cdot 0}=A_0\\
B(0)&=\frac{A_0k_1}{k_2-k_1}(e^{-k_1\cdot 0}-e^{-k_2\cdot 0})+B_0e^{-k_2\cdot 0}=B_0
\end{align*}
$$

$C(t)$ is obtained from the mass preservation constraint as

$$
\begin{align*}
C(t)&=A_0+B_0+C_0-A(t)-B(t)=C_0+A_0(1-e^{-k_1t})+B_0(1-e^{-k_2t})+\frac{A_0k_1}{k_2-k_1}(e^{-k_2t}-e^{-k_1t})
\end{align*}
$$

We validate the situation as $t\to\infty$

$$
\begin{align*}
\lim\limits_{t\to\infty} A(t)&=\lim\limits_{t\to\infty}\left(A_0e^{-k_1t}\right)=0\\
\lim\limits_{t\to\infty} B(t)&=\lim\limits_{t\to\infty}\left(\frac{A_0k_1}{k_2-k_1}(e^{-k_1t}-e^{-k_2t})+B_0e^{-k_2t}\right)=0\\
\lim\limits_{t\to\infty} C(t)&=\lim\limits_{t\to\infty}\left(C_0+A_0(1-e^{-k_1t})+B_0(1-e^{-k_2t})+\frac{A_0k_1}{k_2-k_1}(e^{-k_2t}-e^{-k_1t})\right)=C_0+A_0+B_0
\end{align*}
$$

#### Same Decay Rate
Now, for the case where $k_1=k_2=k$, the solution for $A$ is identical

$$
\frac{\mathrm{d}A(t)}{\mathrm{d}t}=-kA(t)\implies A(t)=A_0e^{-kt}
$$

However, for $B$ we obtain

$$
\frac{\mathrm{d}}{\mathrm{d}t}(B(t)e^{kt})=A_0ke^{(k-k)t}=A_0k
$$

Therefore

$$
B(t)e^{kt}=A_0kt+K\implies B(t)=A_0kte^{-kt}+Ke^{-kt}
$$

which implies

$$
B_0=A_0k\cdot 0\cdot e^{-k\cdot 0}+Ke^{-k\cdot 0}\implies K=B_0
$$

The final solution is

$$
\begin{align*}
A(t)&=A_0e^{-kt}\\
B(t)&=A_0k\,t\,e^{-kt}+B_0e^{-kt}\\
C(t)&=C_0+A_0(1-e^{-kt}-kt\,e^{-kt})+B_0(1-e^{-kt})
\end{align*}
$$
