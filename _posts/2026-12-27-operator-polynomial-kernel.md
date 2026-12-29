---
layout: post
title: "Kernel of an Operator Polynomial"
date: 2026-12-27
slug: operator-polynomial-kernel
tags:
  - ordinary differential equations
  - linear operators
---
{% assign related_post = site.posts | where: "slug", "operators-first-order-ode" | first %}
In a [previous post]({{ related_post.url | relative_url }}), I explored the operator view for first-order linear ODEs. In this post, I expand upon this operator view for general operator polynomials $p(L)$ with some base linear operator $L$. This should help me connect the dots with the linear algebra inspired view of operator polynomial equations, such as second-order ODEs. 

{% assign related_post = site.posts | where: "slug", "euler-equations-ode" | first %}
The primary motivation is to understand what makes constant coefficient second-order ODEs methods work, and what makes us to extend similar techniques to solve special forms of linear second-order equations beyond constant coefficient (e.g., a generalisation of [Euler equations]({{ related_post.url | relative_url }})).

The secondary motivation is to clarify to myself once and for all the underlying principles in a framework which I hope would generalise to a broader family of operator equations.

The core thesis revolves around the following key takeaways:

- Operator polynomials are linear operators.
- Eigenfunctions of base operator are eigenfunctions of the operator polynomial, with the characteristic polynomial as an expression for its eigenvalue.
- Solving homogeneous operator polynomial equations involves identifying the kernel.
- The kernel for linear operators is found by finding the eigenfunctions corresponding to zero eigenvalues.
- Constant coefficient homogeneous linear operator polynomials give away the kernel via direct sum of eigenfunctions.
- We can create a recipe for generating such linear polynomial ODEs solvable by quadrature.

For the most part, I'll keep the base linear operator $L$ abstract, except to motivate certain parts to connect it with the linear algebra view.

### Operator Polynomial as Linear Operators
Let $L$ be a linear operator which maps a function space into itself 

$$
L(\alpha f+\beta g)=\alpha Lf+\beta Lg,\quad \alpha,\beta\in\mathbb{C},f,g\in\mathscr{F}, L:\mathscr{F}\to\mathscr{F}
$$

Consider a polynomial $T$ in $L$, e.g., a second-degree polynomial

$$
T=p(L)=aL^2+bL+c,\quad a\neq 0
$$

We note that $T=p(L)$ is a linear operator itself, since

$$
\begin{align*}
T(\alpha f+\beta g)&=p(L)(\alpha f+\beta g)\\
&=(aL^2+bL+c)(\alpha f+\beta g)\\
&=aL(L(\alpha f+\beta g))+bL(\alpha f+\beta g)+c(\alpha f+\beta g)\\
&=aL(\alpha Lf+\beta Lg)+b(\alpha Lf+\beta Lg)+c\alpha f+c\beta g\\
&=\alpha aL^2f+\beta aL^2g+\alpha b Lf+\beta bLg+\alpha cf+\beta cg\\
&=\alpha(aL^2+bL+c)f+\beta(aL^2+bL+c)g\\
&=\alpha Tf+\beta Tg
\end{align*}
$$

### Eigenvalues of Operator Polynomial Equations
#### Eigenfunctions of base operator are also eigenfunctions of the polynomial
Consider the eigenvalue equation of the base operator

$$
L\psi=\lambda\psi
$$

Using the second-degree polynomial example above, we note:

$$
\begin{align*}
T\psi&=p(L)\psi\\
&=(aL^2+bL+c)\psi\\
&=aL^2\psi+bL\psi+c\psi\\
&=a\lambda^2\psi+b\lambda\psi+c\psi\\
&=(a\lambda^2+b\lambda+c)\psi\\
&=p(\lambda)\psi
\end{align*}
$$

This indicates that the operator polynomial has the same eigenfunctions $\psi$ with eigenvalues

$$
p(\lambda)=a\lambda^2+b\lambda+c
$$

The base operator and the polynomial share the eigenfunctions, not the eigenvalues.

#### The converse is not true: A counterexample
It is not true that the eigenfunctions of the operator polynomial $T=p(L)$ is an eigenfunction of the base operator $L$.

Consider the ODE

$$
y''=\lambda y
$$

which is a polynomial in $D$

$$
p(D)=(D^2-\lambda)
$$

We note that $\psi(x)=\sin x$ is an eigenfunction of $p(D)$

$$
(D^2-\lambda)\,\sin x=\frac{\mathrm{d}^2}{\mathrm{d}x^2}\sin x-\lambda \sin x=\frac{\mathrm{d}}{\mathrm{d}x}\cos x-\lambda\sin x=-(1+\lambda)\sin x
$$

However, $\sin x$ is not an eigenfunction of $D$

$$
D\sin x=\cos x
$$

### Looking for Zero Eigenvalues for the Kernel
Let's consider the linear operator on finite dimensional Euclidean space

$$
L:\mathbb{R}^n\to\mathbb{R}^n,\quad L\in \left(\mathbb{R}^n\right)^{\mathbb{R}^n}
$$

Since this is finite dimensional and maps onto itself, there is a square matrix for this operator such that

$$
L\mathbf{x}=\mathbf{A}\mathbf{x},\quad \mathbf{x}\in\mathbb{R}^n,\mathbf{A}\in\mathbb{R}^{n\times n}
$$

Let's assume that $\mathbf{A}$ diagonalises as 

$$
\mathbf{A}=\boldsymbol{\Phi}\boldsymbol{\Lambda}\boldsymbol{\Phi}^{-1}
$$

This implies, every eigenvector that correspond to $\lambda$ solves it

$$
\mathbf{A}\boldsymbol{\varphi}_0\cdot\boldsymbol{\varphi}_0=\mathbf{0}
$$

The kernel of the operator $L$ is spanned by the eigenvectors of $\mathbf{A}$ corresponding to zero-eigenvalues.

$$
\ker(L)=\{\boldsymbol{\varphi}_0\,\mid\,\mathbf{A}\boldsymbol{\varphi}_0=0\cdot\boldsymbol{\varphi}_0\}
$$

Now, going back to the operator polynomial equation, for the homogeneous operator polynomial equation

$$
Ty=0
$$

this indicates that the solution space is the kernel of the operator $T$ which consists of eigenfunctions $\psi_0$ corresponding to zero eigenvalues of $T$.

Now, we already established that the eigenvalue expression for $T$ has the form

$$
a\lambda^2+b\lambda+c
$$

Making it 0 helps us recover to what we call the characteristic equation of the operator polynomial:

$$
p(\lambda)=a\lambda^2+b\lambda+c=0
$$

Therefore, every root $\lambda_i$ of this characteristic polynomial that makes $p(\lambda_i)=0$ correspond to an eigenfunction which spans the kernel of the operator $T$, and therefore, forms the solution space of the homogeneous equation.

I want to highlight that 

- $\lambda$ is not the eigenvalue for $T$, $p(\lambda)$ is.
- $\lambda$ is the eigenvalue of the base operator equation $L\psi=\lambda\psi$.
- As far as the operator equation $Ty=0$ is concerned, $\lambda$ acts just as a parameter.

To emphasize that $\lambda$ is indeed a parameter, we write $\psi$ with a subscript $\lambda$ (every eigenfunction depends on its corresponding eigenvalue).

$$
\begin{align*}
T\psi_\lambda&=p(\lambda)\,\psi_\lambda\\
T\psi_0&=0\,\psi_0
\end{align*}
$$

Once we find the acceptable values for this parameter, it helps pin down the necessary eigenfunctions for $T$ which spans the null-space.

### Finding the Kernel of an Operator Polynomial
We note that for constant $a,b,c\in\mathbb{C}$ with roots $\alpha,\beta$, the characteristic polynomial can be written as

$$
p(\lambda)=a(\lambda-\alpha)(\lambda-\beta)=0
$$

where

$$
\alpha+\beta=-b/a,\quad \alpha\beta=c/a
$$

This links back to the operator polynomial of the form

$$
T=p(L)=aL^2+bL+c=a(L-\alpha)(L-\beta)
$$

Since we assumed $a\neq 0$, this indicates that we should look for the space

$$
\ker{T}=\ker{(L-\alpha)(L-\beta)}
$$

#### Kernel of a Product is Direct Sum of Individual Kernels
This is a linear algebra result which I state here without proving. Let's assume two linear operators $L-\alpha,L-\beta$ with kernels

$$
\begin{align*}
\ker{L-\alpha}&=\{\psi_1\,\mid\,(L-\alpha)\psi_1=0\}\\
\ker{L-\beta}&=\{\psi_2\,\mid\,(L-\beta)\psi_2=0\}
\end{align*}
$$

where $\alpha\neq\beta$. In this case we have

$$
\ker{(L-\alpha)(L-\beta)}\equiv \ker{L-\alpha}\oplus \ker{L-\beta}
$$

##### Proof outline (placeholder)
Forward direction:

$$
y\in\ker{(L-\alpha)(L-\beta)}\implies y\in (\ker{L-\alpha}\oplus \ker{L-\beta})
$$

Reverse direction:

$$
y\in (\ker{L-\alpha}\oplus \ker{L-\beta})\implies y\in\ker{(L-\alpha)(L-\beta)}
$$

where $\oplus$ is the direct-sum (contains all linear combinations of the two spaces).

#### Individual Eigenfunctions
To look for the kernel of the individual factors, we note that this is equivalent to looking for eigenfunctions of $L$ with $\alpha,\beta$ as eigenvalues

$$
(L-\alpha)\psi_\alpha=0\implies L\psi_\alpha=\alpha\psi_\alpha,\quad (L-\beta)\psi_\beta=0\implies L\psi_\beta=\beta\psi_\beta
$$

which we obtain using the parameter values $\lambda=\alpha,\beta$ in $\psi_\lambda$.

This reveals an issue in case of repeated roots (e.g., $\alpha=\beta$). In this case, we can only recover one eigenfunction from the null-space using the eigenfunctions of $L$.

#### Reduction of Order
{% assign related_post = site.posts | where: "slug", "comments-first-order-ode" | first %}
We use reduction of order (discussed in this [post]({{ related_post.url | relative_url }}) in the context of first-order odes) to design separate eigenfunctions. Here I try to explain why the naming makes sense for what it actually is.

Consider the repeated root case with desired null-space functions $\psi$ (not necessarily eigenfunctions of $T$ anymore)

$$
(L-\alpha)^2\psi=0
$$

To obtain two functions from this, we introduce an intermediate function

$$
\phi=(L-\alpha)\psi
$$

such that

$$
(L-\alpha)\phi=(L-\alpha)^2 \psi=0
$$

Therefore, solving this first, we obtain

$$
(L-\alpha)\phi=0\implies \phi=C\psi_\alpha
$$

To obtain the other function for the kernel, we use the equation from the definition

$$
(L-\alpha)\psi=C\psi_\alpha
$$

Since we reduced the second order equation for the kernel to obtain two first-order ones, the naming reduction of order fits.

### Recipe for Creating Linear Polynomial ODEs
From the discussion above, the entire solution strategy for constant coefficient operator polynomials hinges on the fact that we should be able to easily retrieve the eigenfunctions of the operator $L$ to be able to use those as ansatz.

I want to highlight that this extends beyond constant coefficient ODEs, since we have some freedom to choose what $L$ is.

#### Invertible First-Order Equations for Eigenfunctions
Any linear first-order ODE is solvable by quadrature. This provides the following choices for the base operator $L$.

(1) $L=D$: Here, the eigenfunctions are straightforward as it produces a separable ODE.

$$
D\psi=\lambda \psi\implies \psi=Ae^{\lambda x}
$$

The operator polynomial has the form

$$
T=p(D)=(D-\alpha)(D-\beta)=D^2-(\alpha+\beta)D+\alpha\beta
$$

(2) $L=(D+h)$: Using an integrating factor, we see that this reduces into a separable ODE similar to the first form

$$
\begin{align*}
(D+h)\psi&=\lambda \psi\\
e^{\int h}(D+h)\psi&=e^{\int h}\left(\lambda \psi\right)\\
D(\psi\, e^{\int h})&=\lambda (\psi\, e^{\int h})\\
\end{align*}
$$

which produces

$$
\psi\,e^{\int h}=Ae^{\lambda x}\implies \psi=Ae^{\lambda x}e^{-\int h}
$$

We note that this is similar to diagonalisation of the operator $D+h$. The following side-by-side comparison makes it apparent:

$$
\begin{align*}
\mathbf{A}\mathbf{x}=\mathbf{b}&\quad&(D+h)y=f\\
\boldsymbol{\Phi}\boldsymbol{\Lambda}\boldsymbol{\Phi}^{-1}\mathbf{x}=\mathbf{b}&\quad&e^{-\int h}D\,e^{\int h}y=f\\
\mathbf{x}=\boldsymbol{\Phi}\boldsymbol{\Lambda}^{-1}\boldsymbol{\Phi}^{-1}\mathbf{b}&\quad& y=e^{-\int h}D^{-1}e^{\int h}f
\end{align*}
$$

We note that diagonalisation in the context of ODEs means making it separable so that it's solvable by quadrature at once. It is technically not diagonalisation as the operator $D^{-1}$ produces a class of solutions, not a unique one. To obtain unique solutions for ODEs, we need to provide conditions in the form of IVP or BVP. On the other hand, for IVP, it does have a unique solution directly via the operator method once we convert this into an integral equation using Volterra operator. Volterra operator doesn't have any eigenfunctions corresponding to zero eigenvalues (and therefore, its kernel is empty). This makes it invertible. I'll expand on this connection in other posts about integral equations.

The polynomials we obtain in this case are of the form

$$
T=p(D+h)=(D+h-\alpha)(D+h-\beta)
$$

with terms involving $y$ and $y'$ having functions of $x$ as coefficients. We note that the operator is not commutative

$$
D(D+h)\neq (D+h)D
$$

and therefore, the expansion for the above must be done with care.

Some examples:

$$
\begin{align*}
y''-2xy'+(x^2-1)y&=0
\end{align*}
$$

(3) $L=gD$: Assuming $g(x)\neq 0$ in the domain, this is already diagonalised, and the eigenfunction can be retrieved as

$$
gD\psi=\lambda \psi\implies \psi=Ae^{\lambda\int\frac{\mathrm{d}x}{g}}
$$

The form suggests that if we make a substitution 

$$
t=\int\frac{\mathrm{d}x}{g}
$$

we'd recover a simpler polynomial in just $D$.

The polynomial we obtain here

$$
\begin{align*}
T=p(gD)&=(gD-\alpha)(gD-\beta)\\
&=gD(gD-\beta)-\alpha (gD-\beta)\\
&=g(g'D+gD^2-\beta D)-\alpha gD+\alpha\beta\\
&=gD^2+g(g'-\alpha-\beta)D+\alpha\beta
\end{align*}
$$

This form produces second-order linear equations with non-constant coefficients for $y'$ and $y''$. Euler equation is an example with $g=x$. Some other examples, with appropriate domains, are

$$
\begin{align*}
x^4y''+2x^3y'+y&=0\\
(1+x^2)^2y''+(1+x^2)(2x+3)y'+2y&=0\\
\sin^2\,x\,y''+\sin x\cos x\,y'-y&=0\\
(1-x^2)y''-xy'+n^2y&=0
\end{align*}
$$

(4) $L=(gD+h)$: The process here is a combination of (2) and (3). An example of this type

$$
x^2y''+2x(x-1)y'+(x^2-2x+2)y=0
$$
