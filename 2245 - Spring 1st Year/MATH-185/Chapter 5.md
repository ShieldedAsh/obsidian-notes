# 2x2 Linear Systems

$$
a_{11}x_{1}+a_{12}x_{2} = b_{1}
$$
$$
a_{21}x_{1} + a_{22}x_{2}=b_{2}
$$
This can be written as a Matrix Equation

$$
A = \begin{bmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{bmatrix}
;
\vec{x} = \begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
;
\vec{b} = \begin{bmatrix}
b_{1} \\
b_{2}
\end{bmatrix}
$$

If $|A| \neq 0$ ($|A| = a_{11} \cdot a_{22} - a_{12} \cdot a_{21}$) Then $A \vec{x} = B$ has a unique solution for every $\vec{b} \in R^2$ it is given by $\vec{x} = A^{-1} \vec{b}$

If $|A| = 0$, then $A \vec{x} = \vec{b}$, either has
- $\infty$ many solutions (If $\vec{b} \in col(A)$)
- No solutions (if $\vec{b} \not\in col(A)$)

Ex 1.

$$
\begin{bmatrix}
2 & 1 \\
4 & 2
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
1 \\
1
\end{bmatrix}
$$
$\det(A) = 2(2)-1(4) = 0$

Eqns:
$2x_{1}+1x_{2}=1$
$4x_{1}+2x_{2}=1$

$l_{1} \parallel l_{2}$
Inconsistent system, so no solutions.

If $A = \begin{bmatrix}\vec{a_{1}} & \vec{a_{2}}\end{bmatrix}$ Define column space: 

$col(A) ={x_{1}\vec{a_{1}} + x_{2}\vec{a_{2}} | x_{1},x_{2} \in R}$
$= A \vec{x} | \vec{x} \in R$
= range(T), where
$T = R^2 \to R^2$ defined $T(\vec{x})= A\vec{x}$

Ex 2.
$$
\begin{bmatrix}
2 & 1 \\
4 & 2
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
3 \\
6
\end{bmatrix}
$$
$\det(A) = 2(2)-4(1)=0$

Eqns:
$2x_{1}+1x_{2}=3$
$4x_{1}+2x_{2}=6$

Same line

Solution set S is all points on the line
$2x_{1}+x_{2}=3$
$x_{2}=3-2x_{1}$

$$
S = {\begin{bmatrix}
0 \\
3
\end{bmatrix}
+t
\begin{bmatrix}
1 \\
2
\end{bmatrix}}
$$

Back to Ex. 1
$$
A \vec{x} = \vec{b}
$$
$$
\vec{x} = A^{-1} \cdot \vec{b}
$$
Older example

$1x_{1} + 2x_{2} = 4$
$1x_{1} - x_{2} = 1$

$$
\begin{bmatrix}
1 & 2 \\
1 & -1
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
4 \\
1
\end{bmatrix}
$$
$\det(a) = 1(-1)-2(1)= -3$

$$
A^{-1} = \frac{1}{\det(A)} \cdot \begin{bmatrix}
-1 & -2 \\
-1 & 1
\end{bmatrix}
$$
(inverse matrix formula)
$$
A^{-1}= \frac{1}{\det(A)} \cdot \begin{bmatrix}
d & -b \\
-c & a
\end{bmatrix}
$$
if $A = \begin{bmatrix}a & b \\c & d\end{bmatrix}$

$$
\vec{x} = \begin{bmatrix}
\frac{1}{3} & \frac{2}{3} \\
\frac{1}{3} & -\frac{1}{3}
\end{bmatrix}
\begin{bmatrix}
4 \\
1
\end{bmatrix}
=
\begin{bmatrix}
\frac{6}{3} \\
\frac{3}{3}
\end{bmatrix}
=
\begin{bmatrix}
2 \\
1
\end{bmatrix}
$$
$$
S = {\begin{bmatrix}
2 \\
1
\end{bmatrix}}
$$
## Cramer's Rule 
If $A \vec{x} = \vec{B}$ with $|A| \neq 0$

If $$
A = 
\begin{bmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{bmatrix}
$$
Let 
$$
A_{1} = 
\begin{bmatrix}
b_{1} & a_{12} \\
b_{2} & a_{22}
\end{bmatrix}
,
A_{2} = 
\begin{bmatrix}
a_{11} & b_{1} \\
a_{22} & b_{2}
\end{bmatrix}
$$
Then
$$
x_{1} = \frac{\det(A_{1})}{\det(A)}, x_{2} = \frac{\det(A_{2})}{\det(A)}
$$

Ex. Solve using Cramer's rule

$$
\begin{bmatrix}
1 & 2 \\
1 & -1
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
4 \\
1
\end{bmatrix}
$$
Sol.
$$
A = \begin{bmatrix}
1 & 2 \\
1 & -1
\end{bmatrix},
A_{1} = \begin{bmatrix}
4 & 2 \\
1 & -1
\end{bmatrix},
A_{2} = \begin{bmatrix}
1 & 4 \\
1 & 1
\end{bmatrix}
$$
$|A| = -3$
$|A_{1}| = -6$
$|A_{2}| = -3$

$$
x_{1} = -\frac{6}{-3} = 2
$$
$$
x_{2} = -\frac{3}{3} = 1
$$
S = $\begin{bmatrix}2 \\ 1\end{bmatrix}$

## Homogeneous Systems

A linear system with right hand side vector $\vec{b} = \vec{0}$

$$
A \vec{x} = \vec{0}
$$
$\vec{x} = \vec{0}$ is the trivial solution
$$
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
0 \\
0
\end{bmatrix}
$$

Q: Does the system have any non trivial solution?

No. The only solution is the zero vector

However, if A is non invertible there are infinitely many solutions

If $\vec{x}$ is a non trivial solution. So is $c \vec{x}, c \in R$

If $A\vec{x} = 0$
$A(c \vec{x}) = c \cdot \vec{0} = \vec{0}$

S = $t \vec{x} | t \in R$

Ex.
Let A be 2x2 matrix, |A| = 12345

Solve $A \vec{x} = 0$

Since $|A| \neq 0$ there is a unique solution.

Since $\vec{x} = 0$ solves the homogeneous system, therefore $\vec{x} = 0$ is the only solution.

Ex. 
Solve 
$$
\begin{bmatrix}
1 & 2 \\
2 & 4
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
0 \\
0
\end{bmatrix}
$$
Sol. |A| = 0

$A \vec{x} = \vec{0}$ has $\infty$ many solutions

$x_{1} + 2x_{2} = 0$
$2x_{1} + 4x_{2} = 0$

$l_{1} \equiv l_{2}$
$x_{1} + 2x_{2} = 0$

$x_{1} - 2x_{2}, x_{2} \in R$, free variable

$$
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
= \begin{bmatrix}
-2x_{2} \\
x_{2}
\end{bmatrix}
$$
$$
x_{2} \begin{bmatrix}
-2 \\
1
\end{bmatrix}, x_{2} \in R
$$
S = {$t \begin{bmatrix}-2 \\ 1\end{bmatrix}$ | $t \in R$}

$\vec{a_{2}} = 2a_{1} \implies -2a_{1} + a_{2} = \vec{0}$

Definition
Let A be a 2x2 matrix

The null space of A, denoted $null(A)$,

null(A) = {$\vec{x} \in R^2$ | $A \vec{x} = 0$}

Simply put, the null space is the set of solutions for the homogenous system

If G: $R^2 \to R^2$, $T(\vec{x}) = A\vec{x}$
Then kernel of T, ker(T) = null(A)

ker(T) = {$\vec{x} \in R^2$ | $T(\vec{x}) = \vec{0}$}

Def.
nullity(A) is the dimension of null(A)

Dimension:
If $\vec{x} = \vec{0}$ is the only solution, nullity = dim(null(A)) = 0

If S consists of all $\vec{x}$ on a line, the nullity = 1

If S consists of all $R^2$, the nullity = 2

Thm:

If A is m x m matrix
rank(A) + nullity = n

If A is 2x2, 2 columns.
rank + nullity = 2

For a 2x2 matrix, summarize all possible ranks and nullity

| Rank | Nullity |
| ---- | ------- |
| 2    | 0       |
| 1    | 1       |
| 0    | 2       |
Note: nullity = # of free variables when you solve the homogeneous system. 

