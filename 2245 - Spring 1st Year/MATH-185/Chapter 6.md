# Affine Maps in 2D

Recall in $R^2$ usual <$e_{1}, e_{2}$> coordinate system centered at the origin

$$
\vec{v} = \begin{bmatrix}
v_{1} \\
v_{2}
\end{bmatrix} = v_{1} \cdot \vec{e_{1}} + v_{2} \cdot \vec{e_{2}}
$$
$A = \begin{bmatrix}\vec{a_{1}}\\\vec{a_{2}}\end{bmatrix}$
(this is a lot of graph image shit, will copy paste when notes are posted)

## Affine Transformations
(Note: may shift the origin in our $<a_{1}, a_{2}>$ to some point $P$)

$$
x^1 = AX + P = (x_{1}a_{1}+x_{2}a_{2}) + P
$$
with $X = \begin{bmatrix}x_{1}\\x_{2}\end{bmatrix}$ system coordinates

Ex. Consider the $\begin{bmatrix}a_{1}&a_{2}\end{bmatrix}$ coordinate system centered at $P$. Let $P = \begin{bmatrix}2\\2\end{bmatrix}$ $A_{1} = <2,1>$, $A_{2} = <-2, 4>$. Given $X = \begin{bmatrix}2\\ \frac{1}{2}\end{bmatrix}$ in the a1 a2 system, find its image in the usual e1 e2 system

Sol: $x^1 = AX + P$

$$
x_{1} = \begin{bmatrix}
2 & -2 \\
1 & 4
\end{bmatrix} \begin{bmatrix}
2 \\
\frac{1}{2}
\end{bmatrix}
+
\begin{bmatrix}
2 \\
2
\end{bmatrix}
$$
$$
= \begin{bmatrix}
3 \\
4
\end{bmatrix} + \begin{bmatrix}
2 \\
2
\end{bmatrix} = \begin{bmatrix}
5 \\
6
\end{bmatrix}
$$
Ex 2. Let $P = \begin{bmatrix}2\\2\end{bmatrix}$, $\vec{a_{1}} = <2, 1>$, $\vec{a_{2}} = <4,6>$. Given $R = \begin{bmatrix}6\\6\end{bmatrix}$. wtu e1 e2 system, find the point corresponding to R in the a1 a2 system centered at P

Sol. 

$$
\begin{bmatrix}
4 \\
4
\end{bmatrix}
=
\begin{bmatrix}
2 & 4 \\
1 & 6
\end{bmatrix}
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
$$

$$
2x_{1}+4x_{2}=4
$$
$$
1x_{1}+6x_{2}=4
$$
EQ1 - EQ2
$-8x_{2} = -4$
$x_{1} + 6x_{2} = 4$

$x_{2} = \frac{1}{2}$
$x_{1} = 1$

$$
\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix} = 
\begin{bmatrix}
1 \\
\frac{1}{2}
\end{bmatrix}
$$
Problem: 
Let $R$ be some fixed point in 2D space. Want to rotate another point X about R. Let $x'$ be the image of X under this rotation. Give a way to calculate $x'$

Sol. 
$$
A = \begin{bmatrix}
\cos \theta & -\sin \theta \\
\sin \theta & \cos \theta
\end{bmatrix}
$$
A corresponds to rotation by $\theta$ around the origin. 

$$
x' = A(X-R) + R
$$
Ex. Let $R = \begin{bmatrix}2\\1\end{bmatrix}$, $X=\begin{bmatrix}3\\0\end{bmatrix}$. Rotate X by 90 degrees counterclockwise
$$
A = \begin{bmatrix}
\cos\left( \frac{\pi}{2} \right) & -\sin\left( \frac{\pi}{2} \right) \\
\sin\left( \frac{\pi}{2} \right) & \cos\left( \frac{\pi}{2} \right)
\end{bmatrix}
$$
$$
A = \begin{bmatrix}
0 & -1 \\
1 & 0
\end{bmatrix}
$$
$$
x' = \begin{bmatrix}
0 & -1 \\
1 & 0
\end{bmatrix}
(\begin{bmatrix}
3 \\
0
\end{bmatrix} - \begin{bmatrix}
2 \\
1
\end{bmatrix}) + \begin{bmatrix}
2 \\
1
\end{bmatrix}
$$
$$
= \begin{bmatrix}
1 \\
1
\end{bmatrix} + \begin{bmatrix}
2 \\
1
\end{bmatrix} =
\begin{bmatrix}
3 \\
2
\end{bmatrix}
$$

Problem: Let $l$ be a line in 2D space. and $X$ is a point. To reflect $X$ over the line $l$, let $x'$ be the image of $X$ under this reflection.

Q is the foot of $x$ on $t$
It is the closest point on l to x

$$
Q = \frac{1}{2}X + \frac{1}{2}X'
$$
$$
2Q = x+x'
$$
$$
x' = 2Q-X
$$
How to find Q? Say $l(t)=P+t \vec{v}$
$\vec{u} = proj_{\vec{v}}\vec{w} = P + proj_{\vec{v}}\vec{w}$

Ex. Given line $l(t) = P + t \vec{v}$, $P = \begin{bmatrix}0\\1\end{bmatrix}$, $\vec{v} = \begin{bmatrix}0\\2\end{bmatrix}$, and $X = \begin{bmatrix}3\\4\end{bmatrix}$. Find $x'$, which is the reflection of x over l

Sol:
$$
\vec{w} = \vec{PX} = \begin{bmatrix}
3 \\
4
\end{bmatrix} - \begin{bmatrix}
0 \\
1
\end{bmatrix} = \begin{bmatrix}
3 \\
3
\end{bmatrix}
$$
$\vec{v} = \begin{bmatrix}0\\2\end{bmatrix}$

$\vec{u} = \frac{wv}{vv}$
$$
\vec{u} = \frac{3(0)+3(2)}{0^2 + 2^2} = \begin{bmatrix}
0 \\
2
\end{bmatrix}
= \frac{6}{4} \begin{bmatrix}
0 \\
2
\end{bmatrix}
=
\frac{3}{2}
\begin{bmatrix}
0 \\
2
\end{bmatrix}
=
\begin{bmatrix}
0 \\
3
\end{bmatrix}
$$
$x' = 2Q-X$
$$
2 \begin{bmatrix}
0 \\
4
\end{bmatrix} - 
\begin{bmatrix}
3 \\
4
\end{bmatrix}
= \begin{bmatrix}
0 \\
8
\end{bmatrix} - 
\begin{bmatrix}
3 \\
4
\end{bmatrix}
= \begin{bmatrix}
-3 \\
4
\end{bmatrix}
$$

Fact: Affine maps take trianges to triangle

First try to discover the linear part A of the affine map
$Av_{2}=v_{2}'$ and $Av_{3}=v_{3}'$

Let $V = <v_{2}, v_{3}>$, $V' = <v_{2}',v_{3}'>$
$\implies AV = v'$
$A=V'V^{-1}$
$$
x'=A(X-P_{1})+P_{1}'
$$
Let $\Delta T$ have vertices $P_{1}= <0,1>$, $P_{2} = <-1,-1>$, $P_{3} = <1, -1>$
Let $\Delta T'$ have vertices  $P_{1}'= <0,1>$, $P_{2}' = <1,3>$, $P_{3}' = <-1, 3>$

Let $v_{2} = \vec{P_{1}P_{2}}=P_{2}-P_{1}=\begin{bmatrix}-1\\-2\end{bmatrix}$
$v_{3}=P_{3}-P_{1}=\begin{bmatrix}1\\-2\end{bmatrix}$
$v_{2}'=P_{2}'-P_{1}'=\begin{bmatrix}1\\2\end{bmatrix}$
$v_{3}'=P_{3}'-P_{1}'=\begin{bmatrix}-1\\2\end{bmatrix}$

$$
V= \begin{bmatrix}
-1  & 1 \\
-2 & -2
\end{bmatrix}
$$
$$
V' = \begin{bmatrix}
1 & -1 \\
2 & 2
\end{bmatrix}
$$
$A = V'V^{-1}$

$\det(V) = 4$
$$
V^{-1} = \frac{1}{4} \begin{bmatrix}
-2 & -1 \\
2 & -1
\end{bmatrix}
$$
$A = V'V^{-1}$
$$
A = \begin{bmatrix}
-1 & -1 \\
2 & 2
\end{bmatrix} \left( \frac{1}{4} \begin{bmatrix}
-2 & -1 \\
2 & -1
\end{bmatrix} \right) = \frac{1}{4} \begin{bmatrix}
-4 & 0 \\
0 & -4
\end{bmatrix}
$$
$$
A = \begin{bmatrix}
-1 & 0 \\
0 & -1
\end{bmatrix}
$$
$$
x' = A(X-P_{1})+P_{1}'
$$
$$
x' = \begin{bmatrix}
-1 & 0 \\
0 & -1
\end{bmatrix} (x- \begin{bmatrix}
0 \\
1
\end{bmatrix}) + \begin{bmatrix}
0 \\
1
\end{bmatrix}
$$
Image of $X = \begin{bmatrix} \frac{1}{5}\\2\end{bmatrix}$

$$
x' = \begin{bmatrix}
\frac{1}{5} \\
2
\end{bmatrix}
$$