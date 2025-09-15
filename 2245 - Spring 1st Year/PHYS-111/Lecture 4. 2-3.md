# Forces
- Simply a push or pull on an object

Contact Forces
- Forces that require touch or contact

Non-Contact forces
- Gravitational Forces
- Electric Forces (Coulomb)
- Magnetic Forces

Forces have a magnitude and a direction. which means it's a vector

### Net/Resultant Forces

Forces can be added together to get a net force. You add them the same way you add vectors. 

$$
\vec{F_{net}} = \sum_{i=i}^N F_{i}
$$

The SI unit of forces is the Newton $kg \cdot m/s^2$

Forces can be solved graphically using the parallelogram rule. 

To sum forces algebraically, start by dividing the forces into their x and y components

$F_{x} = F_{i} + F_{2}\cos \theta$
$F_{y} = F_{2}\sin \theta$

Use the Pythagorean theorem to get the net force

$\tan \theta = \frac{F_{y}}{F_{x}}$
$\theta = \arctan\left( \frac{F_{y}}{F_{x}} \right)$

Ex.
$F_{1} = 5N$ all in X
$F_{2} = 10\sin 40 + 10\cos 40$
$F_{3} = 8 \sin 200 + 8 \cos 200$

| X         | Y         |
| --------- | --------- |
| 5         | 0         |
| 10 cos 40 | 10 sin 40 |
| 8 cos 200 | 8 sin 200 |

### Friction
- Friction is a resistive force acting in the direction opposite to the motion

# Newton's Laws

### First Law

- In the absence of any net external force, an object will keep moving at a constant speed in a straight line, or remain at rest
- This is also known as the law of inertia

### Inertia

- The tendency of an object to continue in its original state of motion

Mass: A measure of the object's inertia (resistance to change)

### Second Law

Put simply, $F = ma$
Where
- M = the mass of an object
- A = the acceleration of an object

The acceleration vector is in the same direction as the net force acting on the object/ An object may have several forces acting on it and the acceleration is due to the net force

Units:
- Mass = kg
- Acceleration = $m/s^2$

$F = (10-2) = 8N$
$F = ma$
$8N = 10 * a$
$a = 0.8 m/s^2$

### Third Law

To each force, there is an equal and opposite force, or put more simply, forces act in pairs.

### Types of Forces

#### Weight ($\vec{w}$)

Important to note: Mass and Weight are not the same thing.

Given a ball with weight m falling down

$F = ma$
$F_{net} = W$
$\vec{a} = \vec{g}$
$$\vec{w} = m \vec{g}$$

Weight is the force on an object due to gravity

#### Normal Force $\vec{n}$

The normal force is always **perpendicular ($\perp$)** to the surface. 

#### Spring Force ($F_{sp}$)

#### Tension Force (T)

When an object is hanging by a rope, the rope will feel a tensile force. 

#### Frictional Forces, Kinetic Friction ($F_{k}$), Static Friction $(F_{s})$
Friction that is acting on moving objects is kinetic friction, while objects that are stationary the friction is static friction

A friction force always acts along a surface and in the opposite direction to the motion

# Freebody Diagrams

Freebody diagrams show every force acting on an object (not the force components)

To draw an FBD, 
- Isolate the object of interest
- Identify and sketch the forces acting on the object
- Choose a convenient coordinate system

(FBD's are not gonna be drawn in these notes because I simply can't, but ik how to do this already)

### Translational Equilibrium

For an object in translational equilibrium, there is no acceleration
$$
F_{net} = ma = 0
$$
And since F net is the sum of the forces acting on the object
$$
\sum \vec{F} = 0
$$
By applying newtons second law, and setting ma to 0, we will calculate unknown forces. When forces are resolved into x and y components, the net force in each direction will be zero if there's translational equilibrium

Static Equilibrium: Net force is zero and object is not moving
Dynamic Equilibrium: Net force is zero and the object is moving (in a straight line w/ a constant speed - Newton's first law)

Ex. Find the magnitude of the normal force on a block of mass 6kg lying at rest on the floor

Since $\vec{w} = m \vec{g}$
$\vec{w} = 6 \cdot -9.81 = -58.86N$
$\vec{n} = 58.86N$

### Mass vs Weight

Mass: an intrinsic property of matter (doesn't change from place to place)
$$a = \frac{F_{net}}{m}$$

Weight: force of Earth's gravity on an object (Depends on the object's mass, but also on the strength of gravity, which changes from place to place ... altitude, depth, other planet, etc.)
$$g = \frac{w}{m}$$

### Apparent Weight

Your perception of weight is based on the contact forces between your body and your surroundings. If your surroundings are accelerating, your apparent weight may be more or less than your actual weight.

Gravity is not a force you can sense directly

Apparent weight is due to the normal force from the ground

If you are stationary or moving at a constant speed, the normal force of the ground, and hence your apparent weight, is equal to your true weight w: $n = mg$

If you're in an elevator accelerating upward:
$n = mg +ma_{y}$
But $a_{y} > 0$, so $n > mg$

Normal force increases so you feel heavy. 

If you're in an elevator accelerating downward:
$n = mg + ma_{y}$
But $a_{y} < 0$, so $n < mg$

Normal force decreases so you feel light.

If the elevator cord breaks, and $a_{y} = -g$
$n = mg - mg = 0$

Your apparent weight is 0, hence you feel weightlessness.

# Frictional Forces

Friction has its basis in surfaces that are not completely smooth

The rougher the surface, the friction is bigger. As well as the harder the two surfaces are pushed together, the higher the frictional force is.

Kinetic friction: the friction experienced by surfaces sliding against one another

The kinetic frictional force depends on the normal force:
$$
F_{k} = \mu_{k}N
$$
The constant $\mu_{k}$ is called the coefficient of kinetic friction (it goes from 0-1).

### Kinetic Frictional Forces

The kinetic frictional force is independent of the relative speed of the surfaces, and of their area of contact. 

### Static Frictional Forces

Static frictional force: keeps an object from starting to move when a force is applied

The static frictional force has a maximum value. but may take on any value from zero to the maximum, depending on what is needed to keep the sum of forces zero (so that the object doesn't move).

Experiments show that there is a maximum possible force that static friction can provide, after which the object starts to slide
$$
0 \leq f_{s} \leq f_{smax}
$$
This maximum force is approximately perpendicular to the normal force
$$
f_{smax} = \mu_{s}n
$$
Static force: the force on an object that stops it from slipping, acts parallel to the surface in the direction necessary to prevent motion

$$
\mu_{k} < \mu_{s}
$$
$$
0 < f_{s} \leq f_{smax} = \mu_{s}n
$$

# Examples

The normal force on a level surface
$n = mg$

The normal force on a level surface with an applied force

$n-mg + F_{app}\sin \theta=0$
$n= mg- F_{app}\sin \theta$

The normal force on a slope

$F_{y} = -ma_{y}$
$n = mg\cos \theta$
$F_{x,weight} = mg\sin \theta$
$F_{y,weight} = -mg\cos \theta$

Vertical tension forces on a static object

$T-mg=0 \to T=mg$

Two tension forces at symmetric angles
$ma_{y}=T\cos \theta+T\sin \theta=mg$
$0=2T\cos \theta-mg$
$$
T=\frac{mg}{2\cos \theta}
$$
Two tensions at nonequal angles

$0=-mg=T_{2}\cos \theta$
$T_{2}=\frac{mg}{\cos \theta}$

$ma_{x}=\sum F_{x}$
$0=-T_{1}+T_{2}\sin \theta$
$T_{1}=T_{2}\sin \theta=\left( \frac{mg}{\cos \theta} \right)\sin \theta$
$T_{1}=mg\tan \theta$
