---
layout: post
title: "Coupled Triangular First-Order ODEs"
date: 2026-12-25
slug: coupled-triangular-first-order-odes
tags:
  - ordinary differential equations
  - differential equations
---
#### System of Coupled First-Order ODEs
Let's consider the system of coupled first-order ODEs are of the form

$$
\begin{align*}
\frac{\mathrm{d}x(t)}{\mathrm{d}t}&=ax(t)+by(t)+f(t)\\
\frac{\mathrm{d}y(t)}{\mathrm{d}t}&=cx(t)+dy(t)+g(t)\\
\end{align*}
$$

where $a,b,c,d\in\mathbb{R}$ are constants. The two unknown functions, $f,g$ are called source functions or forcing functions.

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

Finding a solution here means finding $x(t)$ and $y(t)$ using quadrature rules.

#### Triangular Systems
In this post, I'll note down the triangular case (i.e., the matrix $\mathbf{A}$ is lower triangular). This typically happens in systems such as

$$
A\longrightarrow B\longrightarrow C
$$

where $A$ transforms into $B$ temporarily (could be an unstable intermediate state) before finally settling down in $C$.

The evolution equation for such systems can be written as

$$
\begin{align*}
\frac{\mathrm{d}A(t)}{\mathrm{d}t}&=-k_1A(t)&\quad A(0)=A_0\\
\frac{\mathrm{d}B(t)}{\mathrm{d}t}&=k_1A(t)-k_2B(t)&\quad B(0)=B_0\\
\frac{\mathrm{d}C(t)}{\mathrm{d}t}&=k_2B(t)&\quad C(0)=C_0
\end{align*}
$$

We note that the overall mass is preserved, as the changes add up to 0

$$
\frac{\mathrm{d}A(t)}{\mathrm{d}t}+\frac{\mathrm{d}B(t)}{\mathrm{d}t}+\frac{\mathrm{d}C(t)}{\mathrm{d}t}=0
$$

Since $C(t)$ is completely determined by $B(t)$, finding the solution of such a system reduces to solving the triangular system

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

Here are the key steps:
- Due to the triangular structure, the first row corresponds to a separable ODE which helps us recover a solution for $A$ directly.
- Using this in $B$ results into an inhomogeneous linear first-order equation which can also easily be solved.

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
\frac{\mathrm{d}B(t)}{\mathrm{d}t}=-k_2B(t)+A_0e^{-k_1t}
$$

{% assign related_post = site.posts | where: "slug", "first-order-ode" | first %}
This is a linear inhomogeneous first-order ODE which can solved at once with integrating factor (see this [post]({{ related_post.url | relative_url }}))

$$
e^{\int k_2\mathrm{d}t}=e^{k_2t}
$$

which produces

$$
\begin{align*}
\frac{\mathrm{d}B(t)}{\mathrm{d}t}e^{k_2t}+k_2B(t)e^{k_2t}&=A_0e^{-k_1t}e^{k_2t}\\
\frac{\mathrm{d}}{\mathrm{d}t}(B(t)e^{k_2t})&=A_0e^{(k_2-k_1)t}\\
B(t)e^{k_2t}&=\int A_0\,e^{(k_2-k_1)t}\mathrm{d}t+K'\\
B(t)&=\frac{A_0}{k_2-k_1}\frac{e^{(k_2-k_1)t}}{e^{k_2t}}+\frac{K}{e^{k_2t}}\\
&=\frac{A_0}{k_2-k_1}e^{-k_1t}+Ke^{-k_2t}
\end{align*}
$$

Using the initial value $B(0)=B_0$ we obtain

$$
\begin{align*}
B_0&=\frac{A_0}{k_2-k_1}e^{-k_1\cdot 0}+Ke^{-k_2\cdot 0}\\
\implies K&=\frac{B_0}{A_0}(k_2-k_1)
\end{align*}
$$

Hence, the final solution is

$$
\begin{align*}
A(t)&=A_0e^{-k_1t}\\
B(t)&=\frac{A_0}{k_2-k_1}e^{-k_1t}+\frac{B_0}{A_0}(k_2-k_1)e^{-k_2t}\\
\end{align*}
$$

and $C(t)$ can be obtained by solving the separable ODE directly using quadrature:

$$
\begin{align*}
\frac{\mathrm{d}C(t)}{\mathrm{d}t}=\frac{A_0k_2}{k_2-k_1}e^{-k_1t}+\frac{B_0k_2}{A_0}(k_2-k_1)e^{-k_2t}\\
\end{align*}
$$
