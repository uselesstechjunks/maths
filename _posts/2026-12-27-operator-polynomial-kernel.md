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
In a [previous post]({{ related_post.url | relative_url }}), I explored the operator view for first-order linear ODEs. 

In this post, I expand upon an insight to help me connect this with the linear algebra inspired view of the theory.

The core thesis revolves around the following key takeaways:

- Operator polynomials themselves are linear operators, provided that the base operator is linear.
- Operator polynomials share the eigenfunctions with the base operator, with the characteristic polynomial as the eigenvalues.
- Solving homogeneous operator polynomial equations involves identifying the kernel.
- The kernel is found by finding the eigenfunctions corresponding to null eigenvalues.
- Constant coefficient homogeneous linear polynomials give away those null-eigenvalues readily.
- This insight provides a recipe for solving linear polynomial ODEs using diagonalisation.

### Operator Polynomial as Linear Operators

### Eigenvalues of Operator Polynomial Equations

### Finding the Kernel of an Operator Polynomial

### Recipe for Solving Linear Polynomial ODEs
