# 3D Bullshit
$R^3 =$ the set of all vectors in 3D space
$$
R^3 = \vec{v} = \begin{bmatrix}
v_{1} \\
v_{2} \\
v_{3}
\end{bmatrix}
|
v_{1},v_{2},v_{3} \in R
$$
Represent $\vec{v}$ by an arrow

Standard basis for $R^3$: {$\vec{e_{1}}, \vec{e_{2}}, \vec{e_{3}}$}
$$
e_{1} = \begin{bmatrix}
1 \\
0 \\
0
\end{bmatrix}
$$
$$
e_{2} = \begin{bmatrix}
0 \\
1 \\
0
\end{bmatrix}
$$
$$
e_{3} = \begin{bmatrix}
0 \\
0 \\
1
\end{bmatrix}
$$
Any vector can be written as a multiple of the basis vectors
$$
\begin{bmatrix}
a \\
b \\
c
\end{bmatrix} = a e_{1} + b e_{2} + ce_{3}
$$

If $\vec{v} \in R^3$
$$
||\vec{v}|| = \sqrt{ v_{1}^2 + v_{2}^2 + v_{3}^2 } = \sqrt{ \vec{v} \cdot \vec{v} }
$$
This can also be done with a scalar by just multiplying each component by the scalar

Let $\vec{v} = \begin{bmatrix}-1 \\ 2 \\ 3\end{bmatrix}$ Normalize $\vec{v}$
$$
||\vec{v}|| = \sqrt{ (-1)^2 + 2^2 + 3^2 } = \sqrt{ 14 }
$$
$$
\vec{w} = \frac{1}{||\vec{v}||} = \begin{bmatrix}
-\frac{1}{\sqrt{ 14 }} \\
\frac{2}{\sqrt{ 14 }} \\
\frac{3}{\sqrt{ 14 }}
\end{bmatrix}
$$
### Dot Products

If $\vec{v} = \begin{bmatrix}v_{1} \\ v_{2} \\ v_{3}\end{bmatrix}$ and $\vec{w} = \begin{bmatrix}w_{1}\\w_{2}\\w_{3}\end{bmatrix}$ then
$$
\vec{v} \cdot \vec{w} = v_{1}w_{1}+v_{2}w_{2}+v_{3}w_{3}
$$
# Determinant of 3x3 matrices

Let $$
A = \begin{bmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{bmatrix}
$$
Find $\det(A)$ by cofactor expansion
$$
|A| = (-1)^{i+1}a_{i1}|A_{i1}| + (-1)^{i+2}a_{i2}+|A_{12}|+(-1)^{i+3}a_{i3}|A_{i3}|
$$

# Cross Product
Assume $\vec{a}, \vec{b}$ are lin. independent find a vector $\vec{c}$ that is orthogonal to both $\vec{a}$ and $\vec{b}$

$\vec{c}$ is called the cross product of $\vec{a}$ and $\vec{b}$

since $\vec{c} \perp \vec{a}$ and $\vec{c} \perp \vec{b}$
$$
0 = \vec{a} \cdot \vec{c}
$$
$$
0 = \vec{b} \cdot \vec{c}
$$
$$
0 = a_{1}b_{3}c_{1} +a_{2}b_{3}c_{2}-a_{3}b_{1}c_{1}-a_{3}b_{2}c_{2}
$$
$$
0 = c_{1}(a_{1}b_{3}-a_{3}b_{1})+c_{2}(a_{2}b_{3}-a_{3}b_{2})
$$
Let $p = a_{1}b_{3}-a_{3}b_{1}$, $q = a_{2}b_{3}-a_{3}b_{2}$

$$
0 = c_{1}p + c_{2}q
$$

Let $c_{1} = q$, $c_{2} = -p$
$c_{1} = a_{2}b_{3} - a_{3}b_{2}$, $c_{2} = a_{3}b_{1}-a_{1}b_{3}$

$$
0 = a_{1}(a_{2}b_{3}-a_{3}b_{2})+a_{2}(a_{3}b_{1}-a_{1}b_{3})+a_{3}c_{3}
$$
$$
= a_{1}a_{2}b_{3}-a_{1}a_{3}b_{2}+a_{2}b_{3}b_{1}-a_{1}a_{2}b_{3}+a_{3}c_{3}
$$
$$
a_{3} = (-a_{1}b_{2}+a_{2}b_{1}+c_{3})
$$
If $a_{3} \neq 0$, then $c_{3} = a_{1}b_{2}-a_{2}b_{1}$

# Implicit Forms

### Implicit Form of a Plane P

Given a plane P

$$
P = \begin{bmatrix}
P_{1} \\
P_{2} \\
P_{3}
\end{bmatrix}
$$
be a fixed point on the plane P. $$
X = \begin{bmatrix}
x_{1} \\
x_{2} \\
x_{3}
\end{bmatrix}
$$
be an arbitrary point on P.
$$
\vec{n} = \begin{bmatrix}
a \\
b \\
c
\end{bmatrix}
$$
be a normal to P (orthogonal to any vector in P)

$n \cdot x-p = 0$
$$
\begin{bmatrix}
a \\
b \\
c
\end{bmatrix}
\cdot
\begin{bmatrix}
x_{1} - p_{1} \\
x_{2} - p_{2} \\
x_{3} - p_{3}
\end{bmatrix}
= 0
$$
$$
a(x_{1}-p_{1}) + b(x_{2}-p_{2}) + c(x_{3}-p_{3})
$$
$$
ax_{1}+bx_{2}+cx_{3} - (ap_{1}+bp_{2}+cp_{3}) = 0
$$
The part being subtracted can be written as a constant $d$, therefore
$$
ax_{1}+bx_{2}+cx_{3}+d = 0
$$
the above is the implicit equation of the plane.

Ex. 
Find implicit form of P through $P(4, 0 , 0)$ and orthogonal vector $\vec{n} = <1,1,1>$

Sol: $1x_{1}+1x_{2}+1x_{3}+d=0$

plug in 4,0,0 to solve for d

$$
1(4) + 1(0)+1(0)+d = 0
$$
$$
4+d=0\implies d=-4
$$

Find the point-normal form of this plane

Ans. Divide through $||\vec{n}||$
$\vec{n} = <1,1,1>$
$||\vec{n}||=\sqrt{ 3 }$
$$
x_{1}+x_{2}+x_{3}-4=0
$$

Point Normal Form
$$
\frac{1}{\sqrt{ 3 }}x_{1}+\frac{1}{\sqrt{ 3 }}x_{2}+\frac{1}{\sqrt{ 3 }}x_{3}-\frac{4}{\sqrt{ 3 }}=0
$$

Ex. Find an equation of the plane going through $P(2,4,-1)$ and orthogonal to $\vec{n} = <2,3,4>$

Sol: $2x_{1}+3x_{2}+4x_{3}+d=0$

Now plug point P into the equation to solve for d

$$
2(2)+3(4)+4(-1)+d=0
$$
$12+d=0$
$d = -12$

$$
2x_{1}+3x_{2}+4x_{3}-12=0
$$
# Parametric Form of a Plane

Recall: $l(t) = P + t \vec{v}$ is a parametric form of a line

A parametric form of a plane P, requires a point on the plane and two direction vectors, $\vec{a}$ and $\vec{b}$ so that $\vec{a} \nparallel \vec{b}$
$$
P(s,t) = P+s \vec{a} + t \vec{b}. s,t\in r
$$
Ex. find an eqn of the plane P that passes through P(1, 3, 2), Q(3, -1, 6), R(5, 2, 0)

Sol.
Let $\vec{a} = \vec{PQ}=Q-P= <2,-4,4>$
Let $\vec{b} = \vec{PR} = R-P = <4,-1,-2>$

Parametric form of P
$$
P(s,t) = \begin{bmatrix}
1 \\
3 \\
2
\end{bmatrix}
+
s \begin{bmatrix}
2 \\
-4 \\
4
\end{bmatrix}
+
t \begin{bmatrix}
4 \\
-1 \\
-2
\end{bmatrix}
$$
$s, t \in R$

Find implicit form: 

Let $\vec{n} = \vec{a} \cap \vec{b}$

$$
\vec{a} \cap \vec{b} = \begin{bmatrix}
e_{1} & e_{2} & e_{3} \\
2 & -4 & 4 \\
4 & -1 & 2
\end{bmatrix}
$$
$$
= \begin{bmatrix}
4 & 4 \\
-1 & 2
\end{bmatrix} e_{1} -
\begin{bmatrix}
2 & 4 \\
4 & -2
\end{bmatrix}
e_{2} + \begin{bmatrix}
2 & -4 \\
4 & -1
\end{bmatrix} e_{3}
$$
$$
= <12,20,14>
$$

Implicit eqn:
$$
12x_{1}+20x_{2}+14x_{3}+d=0
$$
$12(1)+20(3)+14(2)+d = 0$
$d = -100$

$$
6x_{1}+10x_{2}+7x_{3}-50=0
$$

Ex. Let $l(t) = \begin{bmatrix}2\\0\\5\end{bmatrix} + t \begin{bmatrix}3\\-4\\1\end{bmatrix}$
Find the pt where l(t) intersects the plane: $4x_{1}+5x_{2}-2x_{3}-18=0$

$$
l(t) = \begin{bmatrix}
2+3t \\
-4t \\
5+t
\end{bmatrix}
$$
$$
4(2+3t)+5(-4t)-2(5+t)-18=0
$$
$$
8+12t-20t+10-2t-18=0
$$
$-10t = 0$
$t = 0$

$$
l(0) = \begin{bmatrix}
2 \\
0 \\
-5
\end{bmatrix}
$$
Two planes in 3D could be

Parallel: 
- Distinct (No intersection point)
- Coincide (all points common)

Non Parallel:
- Intersect in a line

Observe: Two planes are parallel precisely when their orthogonal vectors are parallel

Ex.
$P_{1}: x_{1}+2x_{2}-3x_{3}=4$
$P_{2}=2x_{1}+4x_{2}-6x_{3}=3$
Are P1 and P2 parallel?

Sol:
$\vec{n_{1}} = <1, 2, -3>$
$\vec{n_{2}} = <2, 4, -6>$
$p_{2} \parallel p_{1}$


Find the angle between two planes:

$p_{1}: x_{1}+x_{2}+x_{3}=1$
$p_{2}: x_{1}-2x_{2}+3x_{3}=1$

Sol:

$\vec{n_{1}} = <1,1,1>$
$\vec{n_{2}} = <1,-2,3>$
$$
\cos \theta=\frac{\vec{n_{1}}\cdot\vec{n_{2}}}{||\vec{n_{1}||} ||\vec{n_{2}||}}
$$
$$
\vec{n_{1}} \cdot \vec{n_{2}} = 2
$$
$n_{1} = \sqrt{ 3 }$
$n_{2} = \sqrt{ 14 }$

$$
\cos \theta= \frac{2}{\sqrt{ 3 }\sqrt{ 14 }} = \frac{2}{\sqrt{ 42 }} = 1.2590 rad=72
$$

Goal: Find the distance between a point P and a Plane

# Properties of Cross Product

- If you cross parallel vectors, it results in $\vec{0}$
- Homogeneous: $c \vec{v} \times \vec{w} = c(\vec{v} \times \vec{w} = \vec{v} \times c \vec{w})$
- Anti-symmetric: $\vec{v} \times \vec{w} = -(\vec{w} \times \vec{v})$
- Non-Associative: $\vec{u} \times (\vec{v} \times \vec{w}) \neq (\vec{u} \cdot \vec{w})\vec{v}$
- Distributive: $\vec{u} \times (\vec{v} + \vec{w}) = \vec{u} \times \vec{v} + \vec{u} \times \vec{w}$
- Right Hand Rule: $\vec{e_{1}} \times \vec{e_{2}} = \vec{e_{3}}$. Thumb points in the perpendicular direction
- Orthogonality: $\vec{v} \cdot (\vec{v} \times \vec{w}) = 0$; $\vec{v} \perp(\vec{v} \times \vec{w})$
  note: $||\vec{v} \times \vec{w}|| = ||\vec{v}||||\vec{w}||\sin \theta$

Ex 3.

Let $l_{1}(t)= \begin{bmatrix}1\\-2\\4\end{bmatrix} + t \begin{bmatrix}1\\3\\-1\end{bmatrix}$. Let $l_{2}(t)= \begin{bmatrix}0\\8\\-3\end{bmatrix} + s \begin{bmatrix}2\\1\\4\end{bmatrix}$. Verify that $l_{1}$ and $l_{2}$ are skew lines (nonparallel lines that don't intersect). Also find the distance D between $l_{1}$ and $l_{2}$

Sol. By inspection

$v_{1} = \begin{bmatrix}1\\3\\1\end{bmatrix}$, $v_{2} = \begin{bmatrix}2\\1\\4\end{bmatrix}$, $v_{1} \nparallel v_{2} \implies l_{1} \nparallel l_{2}$
Attempt to find an intersection point, where $l_{1}(t)=l_{2}(s)$
$$
\begin{bmatrix}
1 \\
2 \\
4
\end{bmatrix}
+ t \begin{bmatrix}
1 \\
3 \\
1
\end{bmatrix}
= \begin{bmatrix}
0 \\
3 \\
-3
\end{bmatrix}
+ s \begin{bmatrix}
2 \\
1 \\
4
\end{bmatrix}
$$
$$
t \begin{bmatrix}
1 \\
3 \\
1
\end{bmatrix} - s \begin{bmatrix}
2 \\
1 \\
4
\end{bmatrix} = \begin{bmatrix}
0 \\
3 \\
3
\end{bmatrix}
- \begin{bmatrix}
1 \\
2 \\
4
\end{bmatrix}
$$
$t-2s=1$
$3t-s=5$
$-t-4s=7$

Eq1 + Eq3
$-6s = -8$
$s = \frac{4}{3}$

$t - 2\left( \frac{4}{3} \right) = 1$
$t=-1+\frac{8}{3}$
$t=\frac{5}{3}$

Plug t and s into Eq2 to see if satisfied

$3\left( \frac{5}{3} \right)-\frac{4}{3}=5-\frac{4}{3}=\frac{11}{3} \neq 5 \implies$ System is inconsistent (no common intersection point)

Sol 2.

$$
\begin{bmatrix}
1 & -2 \\
3 & -1 \\
-1 & -4
\end{bmatrix}
\begin{bmatrix}
t \\
s
\end{bmatrix} = 
\begin{bmatrix}
-1 \\
5 \\
7
\end{bmatrix}
$$
$3 \times 2$; $2 \times 1$; $3 \times 1$

Allow elementary row operations. Exchange two rows $R_{i} \leftrightarrow R_{j}$, Multiply a row by nonzero constant c, or you can add constant multiple of one row to another $R_{i} + kR_{j}$

(Augmented Matrix)

$$
\begin{bmatrix}
1 & -2 & -1 \\
3 & -1 & 5 \\
-1 & -4 & -7
\end{bmatrix}
$$
$$
\begin{bmatrix}
1 & -2 & -1 \\
0 & 5 & 8 \\
0 & -6 & -8
\end{bmatrix}
$$
$R_{3} + \frac{6}{5}R_{2}$
$$
\begin{bmatrix}
1 & -2 & -1 \\
0 & 5 & 8 \\
0 & 0 & -8+\frac{6}{5}\cdot 8
\end{bmatrix}
$$
(Row Echelon Form)

3rd equation
$0t+0s=-\frac{8}{5}$, not possible, therefore system is inconsistent

Dist($l_{1}, l_{2}$) = Dist($P_{1},P_{2}$)

$P_{1} = (1,2,4)$
$v_{1}= <1, -3, 1>$

$P_{2} = (0,3,3)$
$v_{2}= <2,1,4>$

$\vec{n} = \vec{v_{1}} \times \vec{v_{2}}$

$$
\begin{bmatrix}
3 & -1 \\
1 & 4
\end{bmatrix} e_{1} - \begin{bmatrix}
1 & -1 \\
2 & 4
\end{bmatrix} e_{2} + \begin{bmatrix}
1 & 3 \\
2 & 1
\end{bmatrix} e_{3}
$$
$$
= (12 - (-1))e_{1}-(4-(-2))e_{2}+(1-6)e_{3}
$$
$$
=13e_{1}-6e_{2}-5e_{3}
$$
$<13, -6, -5> = \vec{n}$

plug P2 to solve for d

$$
13(0) - 6(3) - 5(-3) + d = 0
$$
$$
-18 + 15 + d = 0
$$
$$
-3 + d = 0
$$
$$
d = 3
$$
$$
P_{2}: 13x_{1}-6x_{2}-5x_{3}+3=0
$$
D = dist($p_{1}, P_{2}$)

$$
\frac{13(1)-6(-2)-5(4)+3}{\sqrt{ 13^2 + (-6)^2 + (-5)^2}} = \frac{8}{\sqrt{ 169+36+25 }}=\frac{8}{\sqrt{ 230 }}
$$

