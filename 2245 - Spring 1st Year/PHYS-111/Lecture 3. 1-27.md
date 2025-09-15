# 2D Motion

### Vectors
- Vectors have magnitude and direction
Ex: displacement, velocity, acceleration

- Scalars: quantities with magnitude only
Ex: mass, temperature, volume

Vector representation: 

Graphically, draw an arrow to represent a vector and the direction will be assumed
Notation: $\vec{v}$
Magnitude: $|\vec{v}|$

### Vector Algebra
- Vector Equality
- Vector Addition
- Vector Subtraction
- Multiplication by a vector
- Components of a vector

For two vectors to be equal, the magnitude and direction must be equal, they can be anywhere in the space as long as those two components are equal. Moving vectors don't change their magnitude or direction

#### Vector Addition
Assume two vectors given the same direction: $\vec{a} = 5; \vec{b} = 7$
Simply just add the units if they are the same direction. $$
5 + 7 = \vec{c} = 12
$$
Now assume vector b is given an angle. Geometrically, to find the sum vector connect the tail of the first vector to the head of the second vector. 

#### Vector Subtraction
Assume two vectors given the same direction: $\vec{a} = 5; \vec{b} = 7$
$\vec{a} - \vec{b} = \vec{c}$

$$
|\vec{c}| = 2
$$
The vector c is in the opposite direction because 5 < 7

Graphically, write it as $\vec{c} = \vec{a} + -(\vec{b})$

#### Multiplication / Division by a Constant
- Multiplying or dividing by a constant (scalar) gives a vector
- Negative multiplication/division changes the direction of a vector

#### Trig
Components can be found by using trigonometry

Given a vector $\vec{a}$
$A_{x} = A\cos \theta$, $\cos \theta = \frac{A_{x}}{A}$
$A_{y} = A\sin \theta$, $\sin \theta = \frac{A_{y}}{A}$
$\arctan \frac{A_{y}}{A_{x}} = \theta$
$A = \sqrt{ (A_{x})^2 + (A_{y})^2 }$

The angle isn't always defined from the positive x-axis, sometimes the angle can be defined from another axis. In general, the opposite side can always be found using $\sin$ and the adjacent side can be found using $\cos$

### Motion in 2 Dimensions

In one dimension, the motion will always be $\Delta x = x_{f} - x_{i}$

However, in 2 Dimensions the displacement will be a vector $\Delta \vec{R}$

$\vec{r}_{i}$ is the initial position vector with respect to the origin
$\vec{r}_{f}$ is the final position vector with respect to the origin

$$a_{ins} = \lim_{ t \to 0 } \frac{\Delta \vec{v}}{\Delta \vec{t}}$$
Objects moving on a curve have an *increasing*/**decreasing** speed have an acceleration vector pointing *toward*/**opposite** to the direction of motion

# Projectile Motion

Combination of Vertical and Horizontal Motions

Vertical and Horizontal components are independent of each other, which means we can treat the two motions separately.

In projectile motion we are trying to usually find 3 parameters
$t_{f}$ = time of flight
$h_{m} =$ maximum height
$R =$ range

Start by dividing the y component and x component separately, then divide the full problem into two sections, with the separation being the maximum height

# Dimensions

Each unit has a different dimension, and in an equation, both the left and right sides should have the same dimension

$\Delta x = vt$
$\Delta x$ is a length

$\Delta x = v_{i}t + \frac{1}{2}at^2$
Left side is a length, so its dimension is meters.
$v_{i}t$ = meters
$\frac{1}{2}at^2$ also simplifies to meters, so the equation works.