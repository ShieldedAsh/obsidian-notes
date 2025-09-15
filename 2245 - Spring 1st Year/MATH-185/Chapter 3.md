Explicit form of a line: $y = mx + b$
Where
- m is the slope $\frac{\Delta y}{\Delta x}$ = Rise/Run
- b is the y-intercept

$x_{2} = mx_{1} + b$
$x_{1} = 0, x_{2} = b$

Fact: Let $l_{1}$ be a line with slope $m_{1}$,  $l_{2}$ be a line with slope $m_{2}$

If $l_{1} || l_{2} \implies m_{1} = m_{2}$
If $l_{1} \perp l_{2} \implies m_{1}m_{2} = -1$ or $m_{2} = -\frac{1}{m_{1}}$ (negative reciprocal)

Point slope formula: $y - y_{1} = m(x- x_{1})$ = $y = mx + (y_{1} - mx_{1})$

### Parametric Form

Given two distinct points P and Q that lie on a line $l$ let R be an arbitrary point on $l$

Let $\vec{v} = \vec{PQ} = Q-P$ // direction vector $\vec{v} || l$
$\vec{PR} = R-P=t\vec{v}, t \in R$
Thus $l(t) = P + t \vec{v}$ // parametric form of a line

Parametric form is not unique
- Any point on $l$ can be used
- Any direction vector $\vec{v} || l$

Ex. Suppose $P = \begin{bmatrix}1 \\ 2\end{bmatrix}, Q = \begin{bmatrix}3 \\ 4\end{bmatrix}$ lie on line $l$. Find a parametric representation of $l$

Sol. $$
\vec{v} = Q - P = \begin{bmatrix}
-3 - 1 \\
4 - 2
\end{bmatrix}
= 
\begin{bmatrix}
-4 \\
2
\end{bmatrix}
$$
$$
l(t) = \begin{bmatrix}
1 \\
2
\end{bmatrix}
+ t \begin{bmatrix}
-4 \\
2
\end{bmatrix} t \in R
$$
$$
l(t) = \begin{bmatrix}
1 - 4t \\
2 + 2t
\end{bmatrix}
$$
With parametric form we can quickly and easily calculate n evenly spaced points on a line segment PQ, including P and Q as part of the n points.

Sol. Let $t_{i} = \frac{i}{n-1}; i \in {0, 1, 2, \dots, n-1}$
$l: l(t) = P + t \vec{v}$
$P_{0} = l(t_{0}) = P + t_{0} \vec{v} = P + 0 \vec{v} = P$
$P_{1} = l(t_{1}) = P + t_{1} \vec{v} = P + \frac{1}{n-1} \vec{v}$
$P_{2} = l(t_{2}) = P + t_{2} \vec{v} = P + \frac{2}{n-1} \vec{v}$
$P_{3} = l(t_{3}) = P + t_{3} \vec{v} = P + \frac{3}{n-1} \vec{v}$
...
$P_{n-1} = l(t_{n-1}) = P + t_{n-1} \vec{v} = P + \frac{n-1}{n-1} \vec{v} = Q$

Ex. for the line $l(t) = \begin{bmatrix}1\\2\end{bmatrix} + t \begin{bmatrix}-4 \\ 2\end{bmatrix}$, find 5 equally spaced points that lie on the line segment $\vec{PQ}$, $P = \begin{bmatrix}1 \\ 2\end{bmatrix}$, $Q = \begin{bmatrix}-2 \\ 4\end{bmatrix}$

Sol: $n = 5$, $n-1 = 4$
$$
t_{i} = \frac{i}{4}, i \in {0, 1, 2, 3, 4}
$$
$$t_{0} = 0, t_{1} = \frac{1}{4}, t_{2} = \frac{2}{4} = \frac{1}{2}, t_{3} = \frac{3}{4}, t_{4} = \frac{4}{4} = 1$$
$P_{0} = l(t_{0}) = l_{0} = \begin{bmatrix}1 \\ 2\end{bmatrix} = P$
$P_{1} = l(t_{1}) = l\left( \frac{1}{4} \right) = \begin{bmatrix}1 \\ 2\end{bmatrix} + \frac{1}{4} \begin{bmatrix}-4 \\ 2\end{bmatrix}$
$P_{2} = l(t_{2}) = l\left( \frac{1}{2} \right) = \begin{bmatrix}1 \\ 2\end{bmatrix} + \frac{1}{2} \begin{bmatrix}-4 \\ 2\end{bmatrix}$
$P_{3} = l(t_{3}) = l\left( \frac{3}{4} \right) = \begin{bmatrix}1 \\ 2\end{bmatrix} + \frac{3}{4} \begin{bmatrix}-4 \\ 2\end{bmatrix}$
$P_{4} = l(t_{4}) = l(1) = \begin{bmatrix}1 \\ 2\end{bmatrix} + \begin{bmatrix}-4 \\ 2\end{bmatrix} = Q$

### Implicit Form of a line

Let $P = \begin{bmatrix}P_{1} \\ P_{2}\end{bmatrix}$, $X = \begin{bmatrix}X_{1} \\ X_{2}\end{bmatrix}$

Let $\vec{v} = \vec{PX} = \begin{bmatrix}X_{1} - P_{1} \\ X_{2} - P_{2}\end{bmatrix}$

Let $\vec{\alpha} = \begin{bmatrix}a \\ b\end{bmatrix}$, orthogonal to l
$\implies \vec{\alpha} \vec{\perp}v$
$\implies \vec{\alpha} \cdot \vec{v} = 0$
$$
\begin{bmatrix}
a \\
b
\end{bmatrix}
\cdot
\begin{bmatrix}
x_{1} - p_{1} \\
x_{2} - p_{2}
\end{bmatrix}
= 0
$$
$$
a(x_{1} - p_{1}) + b(x_{2} - p_{2}) = 0
$$
$$
x_{1}-ap_{1}+bx_{2}-bp_{2}=0
$$
$$
ax_{1}+bx_{2}-(ap_{1}+bp_{2}) = 0
$$
$ax_{1}+bx_{2}+c=0$ // implicit form of the line


Ex. Let $P = \begin{bmatrix}2 \\ 2\end{bmatrix}$, $Q = \begin{bmatrix}6 \\ 4\end{bmatrix}$; $P, Q \in l$
Find the implicit equation of the line

Sol. $\vec{v} = \vec{PQ} = Q - P = \begin{bmatrix}6 - 2\\ 4 - 2\end{bmatrix} = \begin{bmatrix}4 \\ 2\end{bmatrix}$
Construct $\vec{\alpha}$, (normal vector to the line), $\vec{\alpha} \perp \vec{v}$

$$
\vec{\alpha} = \begin{bmatrix}
-2 \\
4
\end{bmatrix}
$$
$$
-2x_{1}+4x_{2}+c=0
$$
Solve for c by plugging in a point
$P = (2,2); x_{1} = 2, x_{2} = 2$
$$
-2(2) + 4(2) + c = 0
$$
$$
-4+8+c = 0
$$
$$
c = -4
$$
$$
-2x_{1}+4x_{2}-4=0
$$
Implicit form great to test if points are on the line

Ex. Is R (0, 1) on the line above?

Plug and see if it satisfies equation
$$
-2(0) + 4(1) - 4 = 0 + 4 - 4 = 0
$$
Yes.

Ex. is R' (1, 1) on the line above
$$
-2(1) + 4(1)-4=-2+4-4=-2 \neq 0
$$
No. 

Def: A line is in point-normal form if it is in implicit form and its normal vector $\vec{\alpha}$ has length 1 (||$\vec{\alpha}$|| = 1)

Ex. $2x_{1}+4x_{2}-4=0$. Write it in point normal form

Sol. $\vec{\alpha} = \begin{bmatrix}-2 \\ 4\end{bmatrix}$ $\perp l$

$$
||\vec{\alpha}|| = \sqrt{ (-2)^2 + 4^2 } = \sqrt{ 4+16 } = \sqrt{ 20 } = 2\sqrt{ 5 }
$$
$$
-\frac{1}{\sqrt{ 5 }}x_{1}+\frac{2}{\sqrt{ 5 }}x_{2}-\frac{2}{\sqrt{ 5 }} = 0
$$
Point normal form is above.

### Conversions between different forms
Implicit --> Explicit
Implicit: $ax_{1} + bx_{2} + c = 0$
$bx_{2}=-ax_{1}-c$
If $b \neq 0, x_{2} = \left( -\frac{a}{b} \right)x_{1}+\left( -\frac{c}{b} \right)$

Parametric --> Implicit
$l(t) = P + t \vec{v}$
If $\vec{v} = \begin{bmatrix}a \\ b\end{bmatrix}$ direction, construct $\vec{\alpha} \perp \vec{v}$. e.g. $\vec{\alpha} = \begin{bmatrix}-b \\ a\end{bmatrix}$
Implicit: $-bx_{1}+ax_{2}+c=0$. Solve for c by plugging in P.

Implicit --> Parametric
$ax_{1} + bx_{2} + c = 0$
$\alpha = \begin{bmatrix}a \\ b\end{bmatrix} \perp l$
$\vec{v} = \begin{bmatrix}-b \\ a\end{bmatrix} \parallel l$
Get any P that satisfies equation. 
$P = (0, - \frac{c}{b})$
$l(t) = P + t \vec{v}$

