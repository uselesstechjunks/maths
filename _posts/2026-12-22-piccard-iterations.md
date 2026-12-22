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

### Fredholm Equation
