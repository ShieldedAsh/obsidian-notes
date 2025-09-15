# Linear Maps in 2D

## Matrices

Def: a matrix is a rectangular array of numbers
Ex:
$$
A = \begin{bmatrix}
1 2 3 \\
4 5 6
\end{bmatrix}
$$
it has 2 rows and 3 columns so A's size is 2x3. You can use subscripts to access elements
Ex: $A_{23} = 6$

If A is an m x n matrix, it has m rows and n columns. 
$a_{ij} = [A]_{ij} =$ The entry in the ith row and the jth column.

### Operations
Let A, B are both m x n matrices

$[A + B]_{ij} = [A]_{ij} + [B]_{ij}$
$[A - B]_{ij} = [A]_{ij} - [B]_{ij}$

If $k \in R$
$[k A]_{ij} = k[A]_{ij}$

If A is n x n, then it is a square matrix

Ex. 
$A = \begin{bmatrix}1 2 \\ -3 4\end{bmatrix}$, $B = \begin{bmatrix}-5 6 \\ 4 7\end{bmatrix}$
$$
A + B = \begin{bmatrix}
1 + (-5) \ 2+6 \\
-3 - 4 4 - (-7)
\end{bmatrix} = 
\begin{bmatrix}
6 & -4 \\
-7 & 11
\end{bmatrix}
$$
Subtraction and scalar multiples act the same way

## Linear Transformations
Def. A linear transformation T: $R^2 \to R^2$ is a function satisfying for all $\vec{u}, \vec{v} \in R^2$ and all scalars k:

1. $T(\vec{u} + \vec{v}) = T(\vec{u}) + T(\vec{v})$
2. $T(\vec{ku}) = k T(\vec{u})$

Equivalently, for every $a, b \in R, \vec{u}, \vec{v} \in R^2$
$$
T(a \vec{u}+ b \vec{v}) = a T(\vec{u}) + b T(\vec{v})
$$

Property of linear transformation
$$
T(\begin{bmatrix}
0 \\
0
\end{bmatrix}) = 
\begin{bmatrix}
0 \\
0
\end{bmatrix}
$$

Ex. 
T: $\begin{bmatrix}x \\ y\end{bmatrix} \to \begin{bmatrix}x \\ y+1\end{bmatrix}$ Is it linear?
No. $T\begin{bmatrix}0 \\ 0\end{bmatrix} = \begin{bmatrix} 0 \\ 1\end{bmatrix}$

### Note: $T(\vec{u} + \vec{v}) \neq T(\vec{u}) + T(\vec{v})$

Ex 3.

$T: \begin{bmatrix}x \\ y\end{bmatrix} \to \begin{bmatrix}-1x + 2y \\ 3x-5y\end{bmatrix}$
T is linear

$\vec{u} = \begin{bmatrix}u_{1} \\ u_{2}\end{bmatrix}, \vec{v} = \begin{bmatrix}v_{1} \\ v_{2}\end{bmatrix}$

$T(\vec{u} + \vec{v}) = T(\begin{bmatrix}u_{1} + v_{1} \\ u_{2}+v_{2}\end{bmatrix})$
$$
\begin{bmatrix}
1(u_{1} + v_{1}) + 2(u_{2}+v_{2}) \\
3(u_{1}+v_{1}) - 5(u_{2} + v_{2})
\end{bmatrix}
$$
$T(\vec{u}) = T(\vec{v})$

Ex.
$T(k \vec{u}) = T \begin{bmatrix}ku_{1} \\ ku_{2}\end{bmatrix}$

$$
\begin{bmatrix}
-1(ku_{1}) + 2(ku_{2}) \\
3(ku_{1}) - 5(ku_{2})
\end{bmatrix}
$$
$$
k\begin{bmatrix}
-1u_{1} + 2u_{2} \\
3u_{1} - 5u_{2}
\end{bmatrix} = k \cdot T( \vec{u})
$$

## Matrix Multiplication

Multiplying A, 2x2 matrix, by a column vector $\in R^2$

$$
A = \begin{bmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{bmatrix}
$$
$$
A \vec{x} = \begin{bmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{bmatrix} \cdot \begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
=
\begin{bmatrix}
a_{11}\cdot x_{1} + a_{12} \cdot x_{2} \\
a_{21}\cdot x_{1} + a_{22} \cdot x_{2} 
\end{bmatrix}
$$
$$
= \begin{bmatrix}
a_{11} \cdot x_{1} \\
a_{21} \cdot x_{1}
\end{bmatrix}
+
\begin{bmatrix}
a_{12} \cdot x_{2} \\
a_{22} \cdot x_{2}
\end{bmatrix}
= 
x_{1}\begin{bmatrix}
a_{11} \\
a_{21}
\end{bmatrix}
+
x_{2} \begin{bmatrix}
a_{12} \\
a_{22}
\end{bmatrix}
$$


Theorem:
Linear transformation $T: R^2 \to R^2$ can be written as a matrix transformation i.e. for every vector $\vec{v} = \begin{bmatrix}v_{1} \\ v_{2}\end{bmatrix}, T(\vec{v}) = A \cdot \vec{v}$ where A is called the standard matrix for the transformation and is given by $A = \begin{bmatrix}T(\vec{e_{1}}) & T(\vec{e_{2}})\end{bmatrix}$

Ex.
Suppose a lin. transformation T is defined by 
$T(\vec{e_{1}}) =\begin{bmatrix}1 \\ -2\end{bmatrix}, T(\vec{e_{2}}) = \begin{bmatrix}3 \\ 0\end{bmatrix}$
Find the 2x2 standard matrix A of T.

Sol. 
$A = \begin{bmatrix}T(e_{1}) & T(e_{2})\end{bmatrix} = \begin{bmatrix}1 & 3 \\ -2 & 0\end{bmatrix}$

Problem. 
Given the 2x2 standard matrix A, for the linear transformation that rotates $\frac{\pi}{2}$ radians counterclockwise.

### Useful Linear Transformations

Rotating by $\theta$ ($\theta>0$ is clockwise, $\theta < 0$ is counterclockwise)

$$
T(\vec{e_{1}}) = \begin{bmatrix}
\cos \theta \\
\sin \theta
\end{bmatrix}
$$
$$
T(\vec{e_{2}}) = \begin{bmatrix}
\cos\left( \frac{\pi}{2} + \theta \right) \\
\sin\left( \frac{\pi}{2} + \theta \right)
\end{bmatrix}
=
\begin{bmatrix}
-\sin \theta \\
\cos \theta
\end{bmatrix}
$$
Summary:
$$
A = R_{\theta} = \begin{bmatrix}
\cos \theta & -\sin \theta \\
\sin \theta & \cos \theta
\end{bmatrix}
$$

## Scaling

Scaling by a factor of $c$ in the $e_{1}$ direction and scale by a factor of $k$ in the $e_{2}$ direction

$$
T(e_{1}) = T(\begin{bmatrix}
1 \\
0
\end{bmatrix}) = C \begin{bmatrix}
1 \\
0
\end{bmatrix}
= \begin{bmatrix}
C \\
0
\end{bmatrix}
$$
$$
T(e_{2}) = T(\begin{bmatrix}
0 \\
1
\end{bmatrix}) = k \begin{bmatrix}
0 \\
1
\end{bmatrix}
= \begin{bmatrix}
0 \\
k
\end{bmatrix}
$$

$$
A = \begin{bmatrix}
te_{1} & te_{2}
\end{bmatrix}
=
\begin{bmatrix}
c & 0 \\
0 & k
\end{bmatrix}
$$
$$
v' = A \vec{v} = \begin{bmatrix}
c & 0 \\
0 & k
\end{bmatrix}
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
c \vec{v_{1}} \\
k \vec{v_{2}}
\end{bmatrix}
$$
If the area of a unit square is given by $(e_{1}, e_{2})$, then the area is scaled and becomes a rectangle with the area $(c \vec{e_{1}}, k \vec{e_{2}})$

Orientations can also be switched, which means areas can *technically* be negative

Ex. Find a matrix, which corresponds to uniform scaling by a factor of 2.
$$
A = \begin{bmatrix}
2 & 0 \\
0 & 2
\end{bmatrix}
$$
$\vec{v'} = A \vec{v} = \begin{bmatrix}2 & 0 \\ 0 & 2\end{bmatrix} \cdot \begin{bmatrix}v_{1} \\ v_{2}\end{bmatrix}$
$$
\vec{v'} = \begin{bmatrix}
2v_{1} \\
2v_{2}
\end{bmatrix}
$$
Ex. $A = \begin{bmatrix}3 & 0 \\ 0 & 5\end{bmatrix}$. Describe $A \vec{v}$

$$
\vec{v'} = A \vec{v} = \begin{bmatrix}
3 & 0 \\
0 & 5
\end{bmatrix}
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
3v_{1} \\
5v_{2}
\end{bmatrix}
$$
Ex. Suppose we scale by a factor of 7 in the $e_{1}$ direction and a factor of k in the $e_{2}$ direction. What values could k have if it leaves areas unchanged?

Sol. 
$7k = 1$, $k = \frac{1}{7}$

### Reflections

Reflections over x axis

$e_{1} = \begin{bmatrix}1 \\0\end{bmatrix}$
$-e_{2} = \begin{bmatrix} 0 \\ -1\end{bmatrix}$

$$
A = \begin{bmatrix}
1 & 0 \\
0 & -1
\end{bmatrix}
$$
$$
\vec{v'} = A \vec{v} = A \cdot \begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
= 
\begin{bmatrix}
1 & 0 \\
0 & -1
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
v_{1} \\
-v_{2}
\end{bmatrix}
$$
Areas don't change here, only the directions.

Reflection over y axis
$T(e_{1}) = -e_{1}$
$T(e_{2}) = e_{2}$
$A = \begin{bmatrix}-1 & 0 \\ 0 & 1\end{bmatrix}$
$$
\vec{v'} = A \vec{v} = \begin{bmatrix}
-1 & 0 \\
0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
-v_{1} \\
v_{2}
\end{bmatrix}
$$

Reflecting the line $y=x$
$T(e_{1}) = e_{2}$
$T(e_{2}) = e_{1}$
$A = \begin{bmatrix}0 & 1 \\ 1 & 0\end{bmatrix}$

$$
\vec{v'} = A \vec{v} = \begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
v_{2} \\
v_{1}
\end{bmatrix}
$$
Reflecting over $y=-x$
$T(e_{1}) = -e_{2}$
$T(e_{2}) = -e_{1}$
$A = \begin{bmatrix}0 & -1 \\ -1 & 0\end{bmatrix}$

$$
\vec{v'} = A \vec{v} = \begin{bmatrix}
0 & -1 \\
-1 & 0
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
-v_{2} \\
-v_{1}
\end{bmatrix}
$$

Ex 1.
$\vec{u} = \begin{bmatrix}1 \\ 2\end{bmatrix}$, reflected over x axis. $\vec{u'} = \begin{bmatrix}1 \\ -2\end{bmatrix}$

Ex 2.
$\vec{v} = \begin{bmatrix}-3 \\ 4\end{bmatrix}$, reflected over y axis $\vec{u'} = \begin{bmatrix}3 \\ 4\end{bmatrix}$

### Shears
(Areas do not change)

Two types of shears

#### Parallel to the $e_{1}$ axis ($d_{1}$ units along $e_{1}$-axis)
$T(e_{1}) = e_{1}$
$T(e_{2}) = \begin{bmatrix}d_{1} \\ 1\end{bmatrix}$

$$
A = \begin{bmatrix}
1 & d_{1} \\
0 & 1
\end{bmatrix}
$$
A is an upper triangular matrix.
$$
\vec{v'} = A \vec{v} = \begin{bmatrix}
1 & d_{1} \\
0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
v_{1}+d_{1}v_{2} \\
v_{2}
\end{bmatrix}
$$

#### Parallel to the $e_{2}$ ($d_{2}$ units along the $\vec{e_{2}}$-axis)
$T(e_{1}) = \begin{bmatrix}1 \\ d_{2}\end{bmatrix}$
$T(e_{2}) = e_{2}$

$$
A = \begin{bmatrix}
1 & 0 \\
d_{2} & 1
\end{bmatrix}
$$
A is a lower triangular matrix

$$
\vec{v'} = A \vec{v} = \begin{bmatrix}
1 & 0 \\
d_{2} & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
v_{1} \\
d_{2}v_{1}+v_{2}
\end{bmatrix}
$$
### Projection (primer)

#### Project onto $\vec{e_{1}}$
$T(\vec{e_{1}}) = \vec{e_{1}}$
$T(\vec{e_{2}}) = \vec{0}$

$$
P_{e_{1}} = \begin{bmatrix}
1 & 0 \\
0 & 0
\end{bmatrix}
$$
Area became 0.
$$
A \vec{v} = \begin{bmatrix}
1 & 0 \\
0 & 0
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
v_{1} \\
0
\end{bmatrix}
$$
#### Project onto $\vec{e_{2}}$

$T(\vec{e_{1}}) = \vec{0}$
$T(\vec{e_{2}}) = \vec{e_{2}}$
$$
B = P_{e_{2}} = \begin{bmatrix}
0 & 0 \\
0 & 1
\end{bmatrix}
$$
$$
B \vec{v} = \begin{bmatrix}
0 & 0 \\
0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix}
=
\begin{bmatrix}
0 \\
v_{2}
\end{bmatrix}
$$

With projections, the areas become zero.

### Determinants $\det(a)$ or $|A|$

If $A = [a], \det(a)=a$

If $A = \begin{bmatrix}a & b \\ c & d\end{bmatrix}$
$$
\det(a) = ad-bc
$$
Alt notation:
$$
|A| = ad-bc
$$
The determinant gives the factor by which areas of objects are multiplied

When $\det(a) < 0 \implies$ change in direction

Ex.
$$
A = \begin{bmatrix}
1 & -3 \\
2 & 5
\end{bmatrix}
$$
$$
\det(a) = 1(5)-(-3)(2)=5-(-6)=5+6=11
$$
Ex.
$$
R_{\theta} = \begin{bmatrix}
\cos \theta & -\sin \theta \\
\sin \theta & \cos \theta
\end{bmatrix}
$$
$$
\det(R_{\theta}) = \cos \theta \cos \theta-(-\sin \theta)\sin \theta=\cos^2\theta+\sin^2\theta=1
$$
Rotations don't change areas

Ex. Shears

$$
A=\begin{bmatrix}
1 & d_{1} \\
0 & 1
\end{bmatrix}
$$
$\det(a) = 1(1)-d_{1}(0)=1$
$$
B=\begin{bmatrix}
1 & 0 \\
d_{2} & 1
\end{bmatrix}
$$
$\det(b)=1(1)-0(d_{2})=1$

Ex. Scaling
$$
A=\begin{bmatrix}
c & 0 \\
0 & k
\end{bmatrix};
\det(a)=ck
$$
Ex. Projection
$$
A = \begin{bmatrix}
1 & 0 \\
0 & 0
\end{bmatrix};
\det(a) = 1(0)-0(0) = 0
$$
$$
B = \begin{bmatrix}
0 & 0 \\
0 & 1
\end{bmatrix};
\det(b) = 0(1)-0(0) = 0
$$

## Composition of Functions

$f:A\to B$
$g:B\to C$

function becomes
$g(f(a))$

$f(x) = \sqrt{ x+5 }$
$g(x)=x^3$

$f(g(x))=\sqrt{ x^3+5 }$
$g(f(x))=(\sqrt{ x+5 })^3$


