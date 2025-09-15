# Points and Vectors in 2D space

#### A point P is a reference to a location in space.

Points can be written like matrices using a table with the top entry being the x coordinate and the bottom entry being the y coordinate

$E^2$ = 2D Euclidean space = {P = [P1, P2] | $P_{1} \in R, P_{2} \in R$}
$R$: the set of real numbers

#### Vectors in $R^2$

A vector is a **directed line segment**

Suppose we are given a point P = <1, 0> (P is the initial point or tail), and a point Q = <3, 1> (Q is the terminal point or head). To draw a vector between them, draw an arrow from the first point to the second point and give it a direction
	->
V = PQ = <2, 1>

Vectors can be made by figuring out the difference between the two points: 
$$
V = Q-P = [3 - 1, 1-0] = [2, 1]
$$
Two vectors are equivalent if they have the same direction and magnitude (length)

Unless stated otherwise, assume vectors start at the origin.
$$R^2 = {V = \left[ \frac{V_{1}}{V_{2}} \right] | v_{1} \in R, v_{2} \in R}$$
In webwork, vectors can be represented in <>, same as bracket notation
#### Special Vectors
- Zero Vector:
  $0 = <0, 0>$ it has no direction, the zero vector also demonstrates the additive identity stating that if you add the zero vector to any other vector, you get the original vector back.

- Unit Vectors $e_{1}$ and $e_{2}$ represent the vectors of length one in the direction given the place of the subscript. $e_{1} = <1, 0>$ and $e_{2} = <0, 1>$. ${e_{1}, e_{2}}$ is the standard basis for $R^2$
  
  Any vector in $R^2$ can be easily written as a linear combination of {$e_{1}, e_{2}$}.

$$
<3,2> = 3 \cdot <1,0> + 2 \cdot <0, 1> 
$$
Let $\vec{v}, \vec{w} \in R^2$
$$
\vec{v} = \vec{w} \iff v_{1} = w_{1} \cap v_{2}=w_{2}
$$

# Operations on Vectors

### Vector Addition

Let $\vec{ V} = \begin{matrix}V_{1} \\ V_{2}\end{matrix}$ and $\vec{w} = \begin{matrix}w_{1} \\ w_{2}\end{matrix}$
$$
\vec{V} + \vec{W} = \begin{matrix}
V_{1} + W_{1} \\
V_{2} + W_{2}
\end{matrix}
$$
Ex. Let $\vec{u} = \begin{matrix}1 \\ 2\end{matrix}$ , $\vec{v} = \begin{matrix}3 \\ -1\end{matrix}$
$$
\vec{u} + \vec{v} = \begin{matrix}
1 + 3  \\
2 + (-1)
\end{matrix} = \begin{matrix}
4 \\
1
\end{matrix}
$$

Addition Geometrically (Triangle Rule):
Simply take the tail of the first vector, and draw a new vector to the head of the second vector, the new vector will be the combined result of adding the vectors. This works for an infinite amount of vectors by chaining them.

Parallelogram Rule:
Line up the initial vectors to where the tails are to each other, then complete the parallelogram between them. The resultant vector is from the tail of the two vectors to the edge of the parallelogram farthest from the tails.

### Scalar Multiplication

Scalar - (Any real number constant)

Let $\vec{u} \in R^2, k \in R$
$$
k \vec{u} = k \begin{matrix}
u_{1} \\
u_{2}
\end{matrix} = \begin{matrix}
k u_{1} \\
k u_{2}
\end{matrix}
$$
Ex. $\vec{u} = \begin{matrix} 1 \\ 2\end{matrix}$
a. k = 3
$$
3 \vec{u} = 3\begin{matrix}
1 \\
2
\end{matrix} = \begin{matrix}
3 \\
6
\end{matrix}
$$
Note: $\vec{v}$ and $\vec{u}$ point in the same direction $\vec{v}$ is 3x longer than $\vec{u}$

Simply multiply both components of the vector by the scalar and the resultant vector is both components multiplied by the scalar

In general: if $\vec{v} \in R^2, k \in R. (k \neq 0)$
- If k > 0, $\vec{v}$ and $k\vec{v}$ point in the same direction
- If k < 0  $\vec{v}$ and $k\vec{v}$ point in opposite directions

Taking translations into account, two nonzero vectors are parallel if and only if they are scalar multiples of each other (ie) $\vec{u} ||\vec{v} \iff \vec{u} = k\vec{v}$

c. k = 0
$$\vec{v} = 0 \vec{u} = 0 \begin{matrix}
1 \\
2
\end{matrix} = \begin{matrix}
0 \\
0
\end{matrix} = \vec{0}
$$
$\vec{v}$ is called the negative of $\vec{u}$
$-\vec{u}$ is the same length as $\vec{u}$, but points in the opposite direction.
$$
-\vec{u} = -1 \vec{u}
$$
### Vector Subtraction
$\vec{u}, \vec{v} \in R^2$
$$
\vec{u} - \vec{v} = \vec{u} + (-\vec{v}) = \vec{u} + (-1)\vec{v}
$$
$$
\begin{matrix}
u_{1} \\
u_{2}
\end{matrix}
-
\begin{matrix}
v_{1} \\
v_{2}
\end{matrix}
=
\begin{matrix}
u_{1} \\
u_{2}
\end{matrix}
+ (-1)
\begin{matrix}
v_{1} \\
v_{2}
\end{matrix}
=
\begin{matrix}
u_{1} \\
u_{2}
\end{matrix}
+
\begin{matrix}
-v_{1} \\
-v_{2}
\end{matrix}
=
\begin{matrix}
u_{1} - v_{1} \\
u_{2} - v_{2}
\end{matrix}
$$
Geometrically (Triangle Rule):
Align the two vectors, the resultant vector is the length of the 3rd side of a triangle where the resultant vector points to the initial vector. You cannot chain them like in addition.

### Algebraic Properties of Vectors
Let $\vec{u}, \vec{v}, \vec{w} \in R^2; c, d \in R$

1. $\vec{u} + \vec{v} = \vec{v} + \vec{u}$ 
2. $(\vec{u} + \vec{v}) + \vec{w} = \vec{u} + (\vec{v} + \vec{w})$
3. $\vec{u} + 0 = \vec{u}$
4. $\vec{u} + -\vec{u} = \vec{0}$
5. $c (\vec{u} + \vec{v}) = c \vec{u} + c \vec{v}$
6. $(c+d)\vec{u} = c \vec{u} + d \vec{u}$
7. $c (d \vec{u}) = (cd)\vec{u}$
8. $1 \vec{u} = \vec{u}$

Can solve vector equations involving vector addition, subtraction and scalar multiplication as expected.

Ex. $5 \vec{u} - \vec{v} + \vec{x} = 3 \vec{x} + \vec{w}$
$$
5 \vec{u} - \vec{y} - \vec{w} = 3\vec{x} - \vec{x}
$$
$$
2 \vec{x} = 5 \vec{u} - \vec{v} - \vec{w}
$$
$$
\vec{x} = \frac{5}{2}\vec{u} - \frac{1}{2}\vec{v} - \frac{1}{2}\vec{w}
$$
Note: No division or multiplication by vectors.

### Normal of a Vector

Also known as Vector length, Magnitude of a vector

Notation: $||\vec{v}||$, in webwork $|\vec{v}|$

Use geometry to find $||\vec{v}||$
By Pythagorean theorem: $||\vec{v}^2|| = \sqrt{ (v_{1})^2 + (v_{2})^2 }$ 

Ex. let $\vec{v} = \begin{matrix}3 \\ 4\end{matrix}$ Find $||\vec{v}||$
$$
||\vec{v}|| = \sqrt{ 3^2 + 4^2 } = \sqrt{ 9 + 16 } = \sqrt{ 25 } = 5
$$
Ex. Use algebra to find $|| k\vec{v} ||$
$$
||k \vec{v}|| = ||k \begin{matrix}
v_{1} \\
v_{2}
\end{matrix} ||
=
\begin{matrix}
kv_{1} \\
kv_{2}
\end{matrix}
= \sqrt{ (kv_{1})^2 + (kv_{2})^2 } = k^2 (v_{1})^2 + k^2(v_{2})^2
= \sqrt{ k^2 ((v_{1})^2 + (v_{2})^2) } = \sqrt{ k^2 } \sqrt{ (v_{1})^2 + v_{2}^2 } = | k | ||\vec{v}||
$$

### Normalizing Vectors

A vector $\vec{w} \in R^2$ is said to be normalized if $||\vec{w}|| = 1$. A normalized vector is also called a unit vector.

Q. Given a vector $\vec{v} \in R^2$, can we normalize it? i.e. can we find another vector $\vec{w}$, which points in the same direction, but $|| \vec{w} || = 1$

Yes. 
$$
\vec{w} = \frac{1}{||\vec{v}||} \vec{v}
$$
This only works if $\vec{v} \neq \vec{0}$

Ex. Let $\vec{v} = \begin{matrix}4 \\ 5\end{matrix}$. Normalize $\vec{v}$

$||\vec{v}|| = \sqrt{ 4^2 + 5^2 } = \sqrt{ 41 }$
$$
\vec{w} = \frac{1}{\sqrt{ 41 }} \begin{matrix}
4 \\
5
\end{matrix} = 
\begin{matrix}
\frac{4}{\sqrt{ 41 }} \\
\frac{5}{\sqrt{ 41 }}
\end{matrix}
$$
LV Distance between P, Q

Form a vector V which is the distance between the two points
$\vec{v} = Q - P$
||$\vec{V}$||

### Linear Dependence / Independence
Let $\vec{v}, \vec{w} \in R^2$. We say $\vec{v}, \vec{w}$ are linearly dependent (L.D.) iff there is a scalar k, such that $\vec{w} = k\vec{v}$. (Note: linearly dependent vectors are parallel)
We say $\vec{v}$ and $\vec{w}$ are lin. independent, if they are not linearly dependent

Ex. Let $\vec{v} = \begin{matrix}1 \\ 2\end{matrix}, \vec{w} = \begin{matrix}2 \\ 4\end{matrix}$ Are they L.D or L.I: Answer L.D because $\vec{w} = 2\vec{v}$

Ex. Let $\vec{v} = \begin{matrix}v_{1} \\ v_{2}\end{matrix}, \vec{0} = \begin{matrix}0 \\ 0\end{matrix}$ L.D or L.I? Ans. L.D because $\vec{0} = 0 \begin{matrix}v_{1} \\ v_{2}\end{matrix}$

Ex. Recall $\vec{e_{1}} = \begin{matrix}1 \\ 0\end{matrix}; e_{2} = \begin{matrix} 0 \\ 1\end{matrix}$ L.D. or L.I? L.I because they're not parallel

Given P and Q, points in $E^2$, can we find the midpoint R?
$P=(x_{1}, y_{1}), Q=(x_{2},y_{2})$.

To find the midpoint simply take the average of the two points
if X is the midpoint, $\bar{x} = \frac{1}{2}(x_{1} + x_{2}); \bar{y} = \frac{1}{2}(y_{1} + y_{2})$
$$
M = \frac{1}{2}(P+Q)
$$

Ex. Let $P = \begin{matrix}1 \\ 6\end{matrix}; Q= \begin{matrix}3 \\ 0\end{matrix}$ Find midpoint M
$$
M = \frac{1}{2}(\begin{matrix}
1 \\
6
\end{matrix}
+
\begin{matrix}
3 \\
0
\end{matrix}) = 
\frac{1}{2}
\begin{matrix}
4 \\
6
\end{matrix}
=
\begin{matrix}
2 \\
3
\end{matrix}
$$
Problem: Let $P, Q \in E^2$
Let R be an arbitrary point on the line segment connecting P and Q. How can we express R in terms of P and Q

$\vec{v} = Q - P$

Let $\vec{PR} = t \vec{v}; R - P = t \vec{v}$
$$
R = P + t \vec{v}
$$
$R = P + t(Q - P)$
$R = P + tQ - tP$
$$R = (1 - t)P + tQ$$
R is a weighted avg. of endpoints. If t = 0, R = P; if t = 1/2, R = M; if t = 1, R = Q

If $t \in [0, 1]$, then R is on the line segment connecting P and Q. 
If $t \in R$, then we get all points on the line through P and Q.
$$
l(t) = P + t \vec{v}
$$
l(t) is a parametric eqn. of a line through point P with direction vector $\vec{v}$

Def. Let $\vec{v_{1}}, \vec{v_{2}}, \dots \vec{v_{k}} \in R$
Then the vector $$
\vec{v} := c_{1} \vec{v_{1}} + c_{2} \vec{v_{2}} + c_{3} \vec{v_{3}} + \dots + c_{k} \vec{v_{k}}
$$
is a linear combination of $$
\vec{v_{1}}, v_{2}, \dots , \vec{v_{k}}
$$
Problem: write $\vec{v} = \begin{matrix}2 \\ 3\end{matrix}$ as a linear combination of $e_{1} = \begin{matrix}1 \\ 0\end{matrix}$ and $e_{2} = \begin{matrix} 0 \\ 1\end{matrix}$
Sol. $$
\begin{matrix}
2 \\
3
\end{matrix}
= 
2 \begin{matrix}
1 \\
0
\end{matrix}
+ 3 \begin{matrix}
0 \\
1
\end{matrix}, i.e
\vec{v} = 2e + 3e_{2}
$$
In general:
$$
\begin{matrix}
a \\
b
\end{matrix}
= 
a \cdot
\begin{matrix}
1 \\
0
\end{matrix}
+ b \cdot
\begin{matrix}
0 \\
1
\end{matrix} i.e
\vec{v} = a e_{1} + be_{2}
$$

The set {$e_{1}, e_{2}$} is referred to as the standard basis of $R^2$

Ex. Let $\vec{v} = \begin{matrix}1 \\ 2\end{matrix}, \vec{w} = \begin{matrix} 2 \\ 4\end{matrix}$ 
Describe the set of vectors obtained as linear combos of $\vec{v}$ and $\vec{w}$
(only vectors that are multiples of $\begin{matrix}1 \\ 2\end{matrix}$)

Sol. (note $\vec{w}= 2 \begin{matrix}1 \\ 2\end{matrix}$, $\vec{w} = 2\vec{v}$)

Let $c_{1}, c_{2} \in R$
$c_{1}\vec{v} + c_{2}\vec{w} = c_{1}\vec{v} + c_{2}(2\vec{v})$
$= c_{1}\vec{v} + 2c_{2}\vec{v}$
$= (c_{1}+2c_{2})\vec{v}$
i.e resulting vector is parallel to $\vec{v}$

Note: we cannot obtain $\vec{e_{1}} = \begin{matrix}1 \\0\end{matrix}$ as a linear combo of $\vec{v}$ and $\vec{w}$.

Fact: As long as $\vec{v}$ and $\vec{w}$ are linearly independent (not parallel) any vector $\vec{u} \in R^2$ can be written as a linear combination of $\vec{v}$ and $\vec{w}$ in a unique way. We say that $\vec{v}$ and $\vec{w}$ form a  basis for $R^2$

### Dot Product between Vectors (Scalar Product)

Def. Let $\vec{v}$ and $\vec{w} \in R^2$, i.e. $\vec{v} = \begin{bmatrix}v_{1} \\ v_{2}\end{bmatrix}, \vec{w} = \begin{bmatrix}w_{1} \\ w_{2}\end{bmatrix}$

The dot (scalar) product, $\vec{v} \cdot \vec{w}$ is a number defined by $$
\vec{v} \cdot \vec{w} = v_{1}w_{1} + v_{2}w_{2} 
$$
Ex.
$\vec{v} = \begin{bmatrix}1 \\ 2\end{bmatrix}; w = \begin{bmatrix}3 \\ -4\end{bmatrix}$
$$
\vec{v} \cdot \vec{w} = 1(3) + (2)(-4) = 3-8=5
$$

Ex 2.
$$
\vec{v} \cdot \vec{0} = v_{1}(0) + v_{2}(0) = 0+0=0
$$

Thm. Properties of dot products
Let $\vec{u}, \vec{v}, \vec{w} \in R^2$ and $c \in R$ then

1. $\vec{u} \cdot \vec{v} = \vec{v} \cdot \vec{u}$ Commutativity
2. $\vec{u} \cdot(\vec{v} + \vec{w}) = \vec{u} \cdot \vec{v} + \vec{u} \cdot \vec{w}$
3. ($c \vec{u} \cdot \vec{v}) = c(\vec{u} \cdot \vec{v}) = \vec{u} \cdot (c \vec{v}$
4. $\vec{u} \cdot \vec{u} = \geq 0$
5. $\vec{u} \cdot \vec{u} = 0 \iff \vec{u} = \vec{0}$

Connection between norm, ||$\vec{v}$||, and dot product

Recall: ||$\vec{v}$|| = $\sqrt{ (v_{1})^2+ (v_{2})^2 } = \sqrt{ \vec{v} \cdot \vec{v} }$

Properties of norms:

1. ||$\vec{v}$|| $\geq 0$
2. ||$\vec{v}$|| = 0 $\iff \vec{v} = \vec{0}$
3. ||$c\vec{v}$|| = |c| ||$\vec{v}$||

Thm. Let $\vec{v}, \vec{w} \in R^2$
then $\vec{v} \cdot \vec{w} =$ ||$\vec{v}$|| ||$\vec{w}$|| $\cos \theta$
where $\theta$ is the angle between $\vec{w}$ and $\vec{w}$ with $0 \leq \theta \leq 180$ ($0 \leq \theta \leq \pi$ radians)

We will prove $\vec{v} \cdot \vec{w} =$ ||$\vec{v}$|| ||$\vec{w}$|| $\cos \theta$

If $\vec{v} = 0, 0=0$ 
If $\vec{w} = 0, 0=0$ 

Suppose $\vec{v}, \vec{w} \neq 0$,  ||$\vec{v}$|| ||$\vec{w}$|| $\geq 0$

Law of cosines
$$
c^2 = a^2 + b^2 - 2ab \cos \theta
$$
If $\cos 90 = 0$ we get $c^2 = a^2 + b^2$

We can rewrite the law of cosines as follows
$$
 (||\vec{v}|| - ||\vec{w}||)^2 = ||\vec{v}||^2 + ||\vec{w}|| ^2 - 2||\vec{v}|| ||\vec{w}|| \cos \theta
$$
$(||\vec{v}|| - ||\vec{w}||)^2 =  (\vec{v} - \vec{w} \cdot \vec{v} - \vec{w})$

After expansion 
$$
\vec{v} \cdot \vec{w} = ||\vec{v}|| ||\vec{w}|| \cos \theta 
$$
$\vec{v}, \vec{w} \neq 0$

$$
\cos \theta = \frac{\vec{v} \cdot \vec{w}}{||\vec{v}|| ||\vec{w}||}
$$
$\cos \theta > 0$ if $0 \leq \theta < 90$
$\cos \theta = 0$ if $0 = 90$
$\cos \theta < 0$ if $90 \leq \theta \leq 180$

If $\vec{v} \cdot \vec{w} > 0$, $\theta$ is an acute angle
If $\vec{v} \cdot \vec{w} = 0, \theta = 90$
If $\vec{v} \cdot \vec{w} < 0, \theta$ is obtuse

$$
\theta = \arccos \frac{\vec{v} \cdot \vec{w}}{||\vec{v}|| ||\vec{w}||}
$$

To construct an orthogonal vector, simply flip the components and negate one of them

### Cauchy-Schwartz Inequality
$$
|\vec{v} \cdot \vec{w}| \leq ||\vec{v}|| \cdot ||\vec{w||}
$$


