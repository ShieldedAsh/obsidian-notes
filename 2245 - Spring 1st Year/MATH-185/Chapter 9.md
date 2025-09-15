# Linear Transformation from $R^3 \to R^3$
Let $T: R^n \to R^m$ be a function.

Suppose that for all vectors $\vec{u}, \vec{v} \in R^n$, and all scalars k:
1. $T(\vec{u} + \vec{v}) + T(\vec{u}) + T(\vec{v})$
2. $T(k \vec{v}) = kT(\vec{v})$
This is a linear translation.

Equivalently T is linear if it preserves linear combinations
$$
T(a \vec{u} + b \vec{v}= aT(\vec{u})+bT(\vec{v}))
$$
Goal: to build a m x n matrix A, such that $T(\vec{v}) = A \vec{v}$

$$
T(\vec{v}) = T \begin{bmatrix}
v_{1} \\
v_{2} \\
\dots \\
v_{n}
\end{bmatrix}
=
T(v_{1} e_{1}+v_{2}e_{2}+\dots+v_{n}e_{n})
$$
$$
=v_{1}T(e_{1})+v_{2}T(e_{2})+\dots+v_{n}T(e_{n})
$$

Theorem: Every linear transformation on $T: R^n\to R^m$ is a matrix transformation. i.e. $T(\vec{x})=A \vec{x}$, for all $\vec{x} \in R^n$

where A is of size m x n and $$
A=[T(e_{1}), T(e_{2})\dots T(e_{n})]
$$
A has the images of the standard basis vectors of its columns

In $R^2$: $e_{1}=\begin{bmatrix}1\\0\end{bmatrix}, e_{2}=\begin{bmatrix}0\\1\end{bmatrix}, E = {\vec{e_{1}, \vec{e_{2}}}}$

$R^3$ is much the same

In $R^n$: $$
e_{1} = \begin{bmatrix}
1 \\
0 \\
\dots \\
0
\end{bmatrix}
\vec{e_{2}} = \begin{bmatrix}
0 \\
1 \\
0 \\
\dots \\
0
\end{bmatrix}
\dots
E= {\vec{e_{1}}, \vec{e_{2}, \dots \vec{e_{n}}}}
$$
For all of these basis: ||$\vec{ei}||=1$ (unit vector). and also $e_{i} \cdot e_{j} = 0$ if $i \neq j$, i.e. basis vectors are pairwise orthogonal. Orthonormal Basis: a basis consisted of unit vectors, pairwise orthogonal

In $R^3$
span {$e_{1}, e_{2}, e_{3}$} = $c_{1}e_{1} + c_{2}e_{2} + c_{3}e_{3} | c_{1}, c_{2}, c_{3} \in R = R^3$
