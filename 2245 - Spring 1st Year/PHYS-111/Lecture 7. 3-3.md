# Momentum and Collisions

## Momentum

A mass m is moving with a velocity v
Momentum: $\vec{P} = m \vec{v}$
Units: $kg \cdot m/s$ - $Ns$ (Newton Seconds)
Momentum is a vector

Force is equal to the change in momentum divided by time
$$
\vec{F} = \frac{\Delta \vec{P}}{\Delta \vec{t}}
$$

Momentum is equal to the Force multiplied by the change in time
$$
\Delta \vec{P} = \vec{F} \Delta t
$$
## Collisions

Ex. 
A ball with a mass of 2 kg, moving at velocity of 10 m/s undergoes a collision with a stationary ball of mass 5 kg. Following the collision the 2kg ball continues to move in the same direction with a velocity of 5 m/s. Determine the velocity of the 5kg ball after the collision

v3 and v4 are the velocities after the collision
$$
m_{1}v_{1} + m_{2}v_{2} = m_{1}v_{3} + m_{2}v_{4}
$$
$$
2kg \cdot 10 m/s + 5 \cdot 0 = 2 kg \cdot 5 m/s + 5 kg \cdot v_{4}
$$
$$
10 = 5v_{4}
$$
$v_{4} = 2m/s$

### Explosions

Explosions are the opposite of collisions

Ex. 

An astronaut is floating in space 100m from her ship when her safety cable becomes unlatched. She and the ship are motionless relative to each other. The astronauts mass including the space suit is 100 kg; What direction should she throw the wrench to get back safely. What is the magnitude of her recoil velocity if she throws the wrench at 10 m/s. Will her recoil velocity be great enough to get her back to the ship before she runs out of air?

She should throw the wrench away from the ship

$$
100 kg \cdot 0m/s + 1kg \cdot 0m/s = 100kg \cdot v_{3} + 1kg \cdot 10 m/s
$$
$0 = 100v_{3} + 10$
$v_{3} = 0.1m/s$
$t = 16.7 min$
She can make it back to the ship safely.

Ex.

Two blocks of ice sliding on the surface of a frictionless frozen pond. Block A, with mass 5.0kg moves with initial velocity 2 m/s parallel to the axis. It collides with Block B which has mass and is initially at rest. After the collision the velocity of A is found to be 1 m/s in a direction at an angle 30 degrees with the initial direction. What is the final velocity of B (magnitude and direction)

$$
\vec{P}_{ix} = 5kg \cdot 2m/s + 3kg \cdot 0 = 10 kg m/s
$$
$$
\vec{P}_{fx} = 5kg \cdot 1m/s \cos(30) + 3kg \cdot \vec{v}_{bf} \cos(\beta)
$$
$$
10 = 4.33 + 3.0 \vec{v}_{Bf} \cos(\beta)
$$
$$
\vec{V}_{Bf} \cos(\beta) = 1.89
$$

$$
\vec{P}_{iy} = 0
$$
$$
\vec{P}_{fy} = 5 \cdot 1 \sin(30) - 3 \cdot V_{Bf} \sin(\beta)
$$
# Energy in Collisions

During collisions momentum is always conserved.
Energy however usually isn't. 

Perfectly elastic collisions: Particles bounce off after collision - Both momentum and Energy are conserved

Perfectly inelastic collisions: Particles stick together. Maximum loss of mechanical energy (it's converted to sound, thermal, or other energy)

Ex. 

Suppose a small compact car with a mass of 1000kg is traveling north on an avenue at a speed of 15m/s. At the intersection, it collides with a truck with a mass of 2000kg that is traveling east at 15m/s. The two vehicles stick together after the collision. Find the momentum after the collision.

$$
0 + 2000kg \cdot 10m/s = MV_{f}\cos(\theta)
$$
$$
MV_{f} = \frac{20000}{\cos \theta}
$$
$$
1000kg \cdot 15m/s + 0 = MV_{f}\sin \theta
$$
$$
MV_{f} \sin \theta = 15000
$$
$$
15000 = \frac{20000\sin \theta}{\cos \theta}
$$
$\tan \theta = 0.75$
$\theta = 36.8$

$20000 = Mv_{f} \cos 36.8$
$MV_{f} = 24977 kg m/s$

Ex.
A net force of a 200N acts on a 100kg boulder, and a force of the same magnitude acts on a 130g pebble. How does the rate of change of the boulders momentum compare to the rate of change of the pebble's momentum

Equal to, because conservation of momentum

Ex.

$$
150kg \cdot 0m/s + 50kg \cdot 0 = 150 \cdot 6m/s - 50 \cdot v_{2} 
$$
$-900 = -50v_{2}$
$v_{2} = 18m/s$


# Newton's Law of Gravitation

Any masses in space attracted towards each other

$$
F_{g} = G \frac{m_{1}m_{2}}{r^2}
$$
- $m_{1}, m_{2}$ - masses of particles
- r - distance between the center of particles
- G is the gravitational constant

$$
G = 6.674 \cdot 10^{-11} Nm^2/kg^2
$$
The gravitational force is always attractive
It is directly proportional to the masses involved
And is inversely proportional to the square of the separation between the masses (exponential decay)

## Gravitational Acceleration
$F_{g} = W = mg$
$$
mg = G \frac{m\cdot m_{e}}{r^2_{E}}
$$
If a satellite with mass m is orbiting the earth with velocity v

$$
g \frac{mM}{r^2} = m \frac{v^2}{r}
$$
$$
v = \sqrt{ \frac{GM}{r} }
$$

## Gravitational Potential Energy
$$
U = mgh
$$
Assumes g is constant

$g = G \frac{M}{r^2}$
$U = mG \frac{M}{R^2}R$
$$
U = \frac{GMm}{R}
$$
### Escape Velocity
Minimum velocity required to escape the earth's gravitational field

$$
\frac{1}{2}mv_{1}^2+\left( -\frac{GMm}{R_{e}} \right)-\frac{1}{2}mv_{2}^2+\left( -\frac{GMm}{R_{inf}} \right)
$$
$$
v_{1} = \sqrt{ \frac{2GM}{R_{e}} }
$$
$v_{1}$ is the escape velocity
$v_{1} = 11,200 m/s = 25,053mph$ 