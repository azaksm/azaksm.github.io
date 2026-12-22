---
title: Essay title
date: 2026-12-22
description: One line shown in the list on /extras/
published: false # delete this line to publish
---

asdf

# Section

Inline math: $$ \nabla V(q) $$. On its own line, numbered so you can refer to it:

$$
\begin{equation}
dq = p\,dt, \qquad dp = -\nabla V(q)\,dt - \gamma p\,dt + \sqrt{2\gamma\beta^{-1}}\,dW
\label{eq:langevin}
\end{equation}
$$

Then write \eqref{eq:langevin} to cite it.

> **Definition.** A quote makes a box for definitions, theorems, or citations.

## Subsection

An image, stored in `assets/`:

![Description of the image](/assets/photo.webp)

A footnote[^1], and some code:

```python
print("hello")
```

[^1]: The text of the footnote.
