---
layout: post
title: "Integral and Antiderivative"
date: 2026-12-16
slug: integral-and-antiderivative
tags:
  - analysis, calculus
---
Let $f:[a,b]\to\mathbb{R}$ be a continuous function where $a,b\in\mathbb{R}$ define the interval on which it is guaranteed to be continuous.

{% assign related_post = site.posts | where: "slug", "first-order-ode" | first %}

This is the introduction to my article. It will appear in the homepage listing. Here is a sample [link]({{ related_post.url | relative_url }})

Write the rest of the article here. LaTeX should render using the MathJax setup.

Inline equation: $f(x)=x^2$.

Display equation:

$$
\nabla f(x)=2x.
$$

Another test

$$
f''(x) \qquad f^{\prime\prime}(x)
$$

Inline test $f''(x) \qquad f^{\prime\prime}(x)$

This is **bold**.

This is *italic*.

This is a [link](https://example.com).

This is a footnote.[^1]

[^1]: Footnote text.
