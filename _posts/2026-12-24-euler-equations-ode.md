---
layout: post
title: "Euler Equations for ODEs"
date: 2026-12-24
slug: euler-equations-ode
tags:
  - ordinary differential equations
  - differential equations
---
In this post, I'll discuss a few special types of second-order linear ODEs with variable coefficients 

$$
a(x)y''+b(x)y'+c(x)y=f(x)
$$

{% assign related_post = site.posts | where: "slug", "comments-first-order-ode" | first %}
for which we obtain a solution using quadrature (statement 2 of this [post]({{ related_post.url | relative_url }})).

### Ansatz
For some, we can "guess" one solution for the reduced homogeneous equation

$$
a(x)y''_h+b(x)y'_h+c(x)y_h=0
$$

by pattern matching, and recover the other using reduction of order. 

{% assign related_post = site.posts | where: "slug", "variation-of-parameter" | first %}
Once we have $y_1$ and $y_2$, we can use [variation of parameter]({{ related_post.url | relative_url }}) to find the solution for the original ODE.

1. $y=k$ for $c=0$ (i.e., $ay^{\prime\prime}+by'=0$). Why it works? $y'=y^{\prime\prime}=0$ and therefore $y=k$ is a solution.

2. $y=e^x$ if $a+b+c=0$, since $y=e^x$ reduces the ODE into the algebraic equation $e^x(a+b+c)=0$. Examples:

$$
\begin{align*}
y''-2y'+y=0\\
xy''-2xy'+2xy=0
\end{align*}
$$

3. $y=e^{-x}$ if $a-b+c=0$ such as

$$
y''-2xy+y=0
$$

4. $y=x$ for $b+cx=0$ since $y'=1$ and $y^{\prime\prime}=0$. Example:

$$
y''+2xy-2y=0
$$

### Euler Equations
{% assign related_post = site.posts | where: "slug", "second-order-homogeneous-odes" | first %}
For the [constant coefficient case]({{ related_post.url | relative_url }})

$$
ay''+by'+cy=0
$$

we convert this into an algebraic equation (a second-degree polynomial) by using the eigenfunction of the operator $D$ as ansatz. 

In general this is not possible for variable coefficients except for some special forms - one of which is the Euler equation form discussed here.

Let's consider the ODEs of this form on an interval $I$:

$$
ax^2y''+bxy'+cy=0,\quad a,b,c\in\mathbb{R}
$$

#### The Operator Eigenfunction Ansatz
Ignoring the coefficients for the moment, we note that the terms from the lowest-order to the highest-order are connected via subsequent application of an operator

$$
y\underset{x\frac{\mathrm{d}}{\mathrm{d}x}}{\longrightarrow}xy'\underset{x\frac{\mathrm{d}}{\mathrm{d}x}}{\longrightarrow}x^2y''+\cdots
$$

The operator (called the Euler differential operator) is

$$
\theta=x\frac{\mathrm{d}}{\mathrm{d}x}
$$

It's not as clean as the diagram suggests though. If we work out the terms till the second order, what we actually obtain is this:

$$
\begin{align*}
\theta y&=x\frac{\mathrm{d}}{\mathrm{d}x}y=xy'\\
\theta^2 y&=x\frac{\mathrm{d}}{\mathrm{d}x}\left(x\frac{\mathrm{d}}{\mathrm{d}x}y\right)\\
&=x\frac{\mathrm{d}}{\mathrm{d}x}(xy')\\
&=x(1\cdot y'+xy'')\\
&=xy'+x^2y''
\end{align*}
$$

Fortunately in this case, the second-order operator $\theta^2$ produces an extra term that is also produced by $\theta$. Therefore, the actual term we see in the ODE is actually $(\theta^2-\theta)y$.

Putting these into the ODE, therefore, it becomes a polynomial in the operator $\theta$:

$$
ax^2y''+bxy'+cy=a(xy'+x^2y'')+(b-a)xy'+cy=\{a\theta^2+(b-a)\theta+c\}y=0
$$

To convert this into an algebraic problem, we identify the eigenfunction of the operator $\theta$ and use it as an ansatz. 

The eigenvalue problem

$$
\theta \psi=\lambda \psi
$$

is a first-order ODE, and therefore, the operator eigenfunction can be derived as

$$
\begin{align*}
x\frac{\mathrm{d}\psi}{\mathrm{d}x}&=\lambda \psi\\
\int\frac{\mathrm{d}\psi}{\psi}&=\lambda\int\frac{\mathrm{d}x}{x}\quad[x\neq 0,\psi\neq 0]\\
\ln\lvert \psi\rvert&=\lambda\ln\lvert x\rvert+C\\
\lvert \psi\rvert&=e^C\lvert x\rvert^\lambda\\
\psi&=\pm e^C\lvert x\rvert^\lambda=A\lvert x\rvert^\lambda,\qquad A=\pm e^C\in\mathbb{R}_{\neq 0}
\end{align*}
$$

for as long as $x\neq 0$ and $\forall x\in [a,b], \psi(x)\neq 0$. 

Since the ansatz does not work for $x=0$, we can only use this technique for domains of positive intervals (e.g., $I\subset(0,\infty) $) or negative intervals (e.g., $I\subset(-\infty,0) $)

#### Positive Domain
For positive domain, we consider the ansatz

$$
y=Ax^\lambda, \qquad x>0
$$

Using this we get

$$
\begin{align*}
y'&=A\lambda x^{\lambda-1}\\
y''&=A\lambda(\lambda-1) x^{\lambda-2}
\end{align*}
$$

and the ODE becomes

$$
\begin{align*}
ax^2y''+bxy'+cy&=ax^2(A\lambda(\lambda-1) x^{\lambda-2})+bx(A\lambda x^{\lambda-1})+cAx^\lambda\\
&=Ax^\lambda(a\lambda(\lambda-1)+b\lambda+c)\\
&=Ax^\lambda(a\lambda^2+(b-a)\lambda+c)
\end{align*}
$$

giving us the characteristic equation as an algebraic polynomial involving the eigenvalue

$$
a\lambda^2+(b-a)\lambda+c=0
$$

which reflects the operator polynomial.

The roots of this equation are

$$
\lambda=\frac{(a-b)\pm\sqrt{(b-a)^2-4ac}}{2a}
$$

For distinct real-roots, $\lambda_1$ and $\lambda_2$, the general solution for the complementary function is

$$
y(x)=Ax^{\lambda_1}+Bx^{\lambda_2}
$$

For distinct complex-roots

$$
\lambda_1=\alpha+i\beta,\quad \lambda_2=\alpha-i\beta, \quad \alpha,\beta\in\mathbb{R}
$$

the complementary function is

$$
y(x)=Ax^{\alpha+i\beta}+Bx^{\alpha-i\beta}=x^\alpha(Ax^{i\beta}+Bx^{-i\beta})
$$

Using Euler's identity

$$
\begin{align*}
x^{i\beta}&=e^{i\beta\ln x}=\cos(\beta\ln x)+i\sin(\beta\ln x)\\
x^{-i\beta}&=e^{-i\beta\ln x}=\cos(\beta\ln x)-i\sin(\beta\ln x)
\end{align*}
$$

the preferred form of the solution is

$$
\begin{align*}
y(x)&=x^\alpha(Ax^{i\beta}+Bx^{-i\beta})\\
&=x^\alpha(A\cos(\beta\ln x)+iA\sin(\beta\ln x)+B\cos(\beta\ln x)-iB\sin(\beta\ln x))\\
&=x^\alpha((A+B)\cos(\beta\ln x)+i(A-B)\sin(\beta\ln x))\\
&=x^\alpha(C\cos(\beta\ln x)+D\sin(\beta\ln x)),\qquad C,D\in\mathbb{C}\\
\end{align*}
$$

For repeated roots, we note that the first solution (ignoring the constant for the time being) is

$$
y_1=x^\lambda
$$

To use reduction of order, we assume the other solution is

$$
y_2(x)=y_1(x)\cdot v(x)
$$

which gives us

$$
\begin{align*}
y'_2&=\lambda x^{\lambda-1} v+x^\lambda v'\\
y''_2&=\lambda(\lambda-1) x^{\lambda-2} v+\lambda x^{\lambda-1} v'+\lambda x^{\lambda-1} v'+x^\lambda v''\\
&=\lambda(\lambda-1) x^{\lambda-2} v+2\lambda x^{\lambda-1} v'+x^\lambda v''
\end{align*}
$$

Putting this in the equation we obtain

$$
\begin{align*}
ax^2y''_2+bxy_2+cy'_2&=ax^2(\lambda(\lambda-1) x^{\lambda-2} v+2\lambda x^{\lambda-1} v'+x^\lambda v'')+bx(\lambda x^{\lambda-1} v+x^\lambda v')+cx^\lambda v\\
&=a\lambda(\lambda-1) x^\lambda v+2a\lambda x^{\lambda+1} v'+ax^{\lambda+2} v''+b\lambda x^\lambda v+bx^{\lambda+1} v'+cx^\lambda v\\
&=x^\lambda(a\lambda(\lambda-1)v+2a\lambda xv'+ax^2v''+b\lambda v+bxv'+cv)\\
&=x^\lambda((a\lambda(\lambda-1)+b\lambda +c)v+(2a\lambda+b)xv'+ax^2v'')\\
&=x^\lambda(\cancelto{0}{a\lambda^2+(b-a)\lambda+c})v+(2a\lambda+b)xv'+ax^2v'')\\
&=x^\lambda((2a\lambda+b)xv'+ax^2v'')
\end{align*}
$$

Now for the tricky part, we note that for repeated roots, we have

$$
\lambda=\frac{a-b}{2a}
$$

and therefore

$$
2a\lambda=a-b\implies 2a\lambda+b=a
$$

Putting it in the equation above, we get

$$
ax^2y''_2+bxy_2+cy'_2=x^\lambda(axv'+ax^2v'')=ax^{\lambda+1}(v'+xv'')=ax^{\lambda+1}(xv')'=0
$$

Since $a\neq 0$ (the equation won't be a second-order ODE otherwise) and we ignored $x=0$ for this ansatz, we therefore obtain the first-order ODE for $v$

$$
\begin{align*}
(xv')'&=0\\
xv'&=C\\
\int v'&=\int\frac{C}{x}\\
v&=C\ln \lvert x\rvert +D'\\
&=C\ln x +D'\qquad [\because x>0]
\end{align*}
$$

Using this in $y_2$, the final solution for the complementary function is

$$
y(x)=Ax^\lambda+x^\lambda(C\ln x+D')=(C\ln x+D)x^\lambda
$$

#### Negative Domains
For negative domain, the operator eigenfunction indicates that we should be considering the ansatz

$$
y=A(-x)^\lambda, \qquad x<0
$$

which gives

$$
\begin{align*}
y'&=\frac{\mathrm{d}}{\mathrm{d}(-x)}A(-x)^\lambda\cdot\frac{\mathrm{d}}{\mathrm{d}x}(-x)=-A\lambda (-x)^{\lambda-1}\\
y''&=A\lambda(\lambda-1) (-x)^{\lambda-2}
\end{align*}
$$

which produces

$$
\begin{align*}
ax^2y''+bxy'+cy&=ax^2(A\lambda(\lambda-1) (-x)^{\lambda-2})+bx(-A\lambda (-x)^{\lambda-1})+cA(-x)^\lambda\\
&=ax^2(A\lambda(\lambda-1) (-x)^\lambda(-x)^{-2})+bx(-A\lambda (-x)^\lambda(-x)^{-1})+cA(-x)^\lambda\\
&=A(-x)^\lambda(a\lambda(\lambda-1)+b\lambda+c)\\
&=A(-x)^\lambda(a\lambda^2+(b-a)\lambda+c)
\end{align*}
$$

and we obtain an identical characteristic equation

$$
a\lambda^2+(b-a)\lambda+c=0
$$

and therefore, the solutions work out identically:

$$
\begin{align*}
\lambda_1,\lambda_2\in\mathbb{R},\lambda_1\neq \lambda_2&\implies y(x)=A(-x)^{\lambda_1}+B(-x)^{\lambda_2},&A,B\in\mathbb{R}\\
\lambda_1,\lambda_2\in\mathbb{C},\lambda_1\neq \lambda_2&\implies y(x)=(-x)^\alpha(C\cos\beta\ln(-x)+D\sin\beta\ln(-x)),& C,D\in\mathbb{C}\\
\lambda_1,\lambda_2\in\mathbb{R},\lambda_1= \lambda_2&\implies y(x)=(E+F\ln(-x))(-x)^\alpha,&E,F\in\mathbb{R}
\end{align*}
$$

Therefore, for either case, the solutions follow the form

$$
\begin{align*}
\lambda_1,\lambda_2\in\mathbb{R},\lambda_1\neq \lambda_2&\implies y(x)=A\lvert x\rvert^{\lambda_1}+B\lvert x\rvert^{\lambda_2},&A,B\in\mathbb{R}\\
\lambda_1,\lambda_2\in\mathbb{C},\lambda_1\neq \lambda_2&\implies y(x)=\lvert x\rvert^\alpha(C\cos\beta\ln\lvert x\rvert+D\sin\beta\ln\lvert x\rvert),& C,D\in\mathbb{C}\\
\lambda_1,\lambda_2\in\mathbb{R},\lambda_1= \lambda_2&\implies y(x)=(E+F\ln\lvert x\rvert)\lvert x\rvert^\alpha,&E,F\in\mathbb{R}
\end{align*}
$$

#### Exponential Substitute
If we go back and examine the operator eigenfunction for $x>0$ case

$$
\psi=Ax^\lambda=Ae^{\lambda\ln x},\qquad x>0
$$

we notice that the variable for the domain can be pushed inside the exponent of the exponential function. This suggests that we can instead introduce an intermediatory variable $t=\ln x$ and work on this domain as a substitute instead.

The substitute is equivalently written as $x=e^t$.

Before going further down this line, let's convince ourselves that this works out for the $x<0$ case as well. We note that

$$
\psi=A(-x)^\lambda=Ae^{\lambda\ln (-x)}\implies t=\ln(-x)\implies x=-e^t
$$

In addition, we also note that $e^t>0$ so we naturally obtain the guarantee for $x\neq 0$ which we'd need for this operator eigenfunction to make sense.

Let's derive how the ODE would look. We consider the positive case (the negative case works out similarly). We note that

$$
t=\ln x\implies \frac{\mathrm{d}t}{\mathrm{d}x}=\frac{1}{x}=e^{-t}
$$

and therefore

$$
\begin{align*}
\frac{\mathrm{d}y}{\mathrm{d}x}&=\frac{\mathrm{d}y}{\mathrm{d}t}\frac{\mathrm{d}t}{\mathrm{d}x}\\
&=\frac{\mathrm{d}y}{\mathrm{d}t}e^{-t}\\
\frac{\mathrm{d}^2y}{\mathrm{d}x^2}&=\frac{\mathrm{d}}{\mathrm{d}t}\left(\frac{\mathrm{d}y}{\mathrm{d}x}\right)\frac{\mathrm{d}t}{\mathrm{d}x}\\
&=\frac{\mathrm{d}}{\mathrm{d}t}\left(\frac{\mathrm{d}y}{\mathrm{d}t}e^{-t}\right)e^{-t}\\
&=\left(\frac{\mathrm{d}^2y}{\mathrm{d}t^2}e^{-t}-\frac{\mathrm{d}y}{\mathrm{d}t}e^{-t}\right)e^{-t}\\
&=\left(\frac{\mathrm{d}^2y}{\mathrm{d}t^2}-\frac{\mathrm{d}y}{\mathrm{d}t}\right)e^{-2t}
\end{align*}
$$

It's common to use

$$
\begin{align*}
\frac{\mathrm{d}y}{\mathrm{d}x}=y',&\frac{\mathrm{d}^2y}{\mathrm{d}x^2}=y'\\
\frac{\mathrm{d}y}{\mathrm{d}t}=\dot{y},&\frac{\mathrm{d}^2y}{\mathrm{d}t^2}=\ddot{y}
\end{align*}
$$

and therefore,

$$
ax^2y''+bxy'+cy=ae^{2t}(\left(\ddot{y}-\dot{y}\right)e^{-2t})+be^t(\dot{y}e^{-t})+cy=a\ddot{y}+(b-a)\dot{y}+cy
$$

So, the ODE transforms into a constant-coefficient ODE. 

$$
a\ddot{y}+(b-a)\dot{y}+cy=0
$$

We also note that the characteristic polynomial we obtain for this is identical to what we obtained using the previous method.

#### Singularity

#### Translation
