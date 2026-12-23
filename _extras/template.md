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

# Theorems

Use the names from your LaTeX preamble: `Th`, `Prop`, `Lem`, `Cor`, `Def`, `Ex`, `Nt`, `Con`, `Rem`, `Prob`.

> The committor is $$ q(x) = \Pro_x(\tau_B < \tau_A) $$.
{: .Def}

> Let $$ \cL $$ be the generator. Then $$ q $$ solves
>
> $$
> \begin{cases}
> \cL q = 0 & \text{in } (A \cup B)^c, \\
> q = 0 & \text{on } A, \\
> q = 1 & \text{on } B.
> \end{cases}
> $$
{: .Th title="Backward Kolmogorov"}

> Apply Itô's formula to $$ q(X_t) $$ and take $$ \Exp_x $$.
{: .proof}

> A quote without a name is just a quote.

## Subsection

An image, stored in `assets/`:

![Description of the image](/assets/photo.webp)

A footnote[^1], and some code:

```python
print("hello")
```

[^1]: The text of the footnote.
