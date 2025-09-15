# Rotational Motion

$$
\omega = \frac{\Delta \theta}{\Delta t}
$$
If $\omega > 0$ The object is moving counter clockwise, positive
If $\omega < 0$ The object is moving clockwise, negative

Angular Velocity doesn't depend on position of the object

Also, since $V = \omega r$, half the radius means half the linear speed, objects farther away from the axis will have a higher linear speed.

### Angular Acceleration
$$
\alpha = \frac{\Delta \omega}{\Delta t}
$$
$\alpha$ is positive when the object is rotating counter clockwise and speeding up ($+\omega, +\alpha$), $\alpha$ is negative when the object is rotating counter clockwise and slowing down.

It is the opposite case for clockwise motion.

Pos (Rotating clockwise and slowing down): $+\omega, -\alpha$
Neg (Rotating clockwise and speeding up): $-\omega, -\alpha$

#### Tangential Acceleration
$$
a_{t} = \alpha r
$$
# Rotational Kinetic Energy

arc length: $s = r\theta$ (theta MUST be in radians)

$$
K_{e} = \frac{1}{2}m\omega^2r^2
$$
Add the total KE of the segments to get the total KE

You can factor out the 1/2 and omega to result in
$$
K = \frac{1}{2}\omega^2(m_{1}r_{1}^2 +m_{2}r_{2}^2 + \dots)
$$
$$
K = \frac{1}{2}\omega^2 \sum_{i}^n(m_{i}r_{i}^2)
$$
Moment of Inertia
$$
I = m_{1}r_{1}^2
$$
$$
K = \frac{1}{2}I\omega ^2
$$
$$
I = \sum_{i}^n(mr^2)
$$
(These are literally just Riemann sums but nobody's keeping track)

Moment of inertia will always be equal to the mass of the ring times the radius squared

Ex.

Consider a light rod (length L = 2R), with a mass m on each end rotating with angular velocity $\omega$

$$
I = 2mR^2
$$
If we added one more mass to each end, what is the new moment of inertia?
$$
I = 2mR^2 + mR^2 + mR^2
$$
$$
I = 4mR^2
$$
Moments of inertia for different objects are on the formula sheet

# Rotation about a moving axis

Every possible motion of a rigid body may be represented as a combination of motion of the center of mass and rotation about an axis through the center of mass

The total kinetic energy always is the sum of a part associated with the center of mass motion (translation) plus a part associated with the rotation about an axis through the center of mass:

$$
K = K_{translation} + K_{rotation}
$$
$$
K = \frac{1}{2}mv_{cm}^2 + \frac{1}{2}I_{cm}\omega^2
$$

### Rolling Motion

When an object is rolling, the center of mass is experiencing a linear motion, while experiencing a rotation

$$
\Delta x = v \Delta t = 2\pi r
$$

If rolling:
$$
K_{total} = K_{translation} + K_{rotation}
$$
$$
K = \frac{1}{2}mv^2 + \frac{1}{2}I\left( \frac{v}{R} \right)^2
$$
Where R is the radius of rotation, because for rolling $v_{tangential} = v_{centermass}$

Ex. 
Bike 1 has a 10kg frame and 1kg wheels,
Bike 2 has a 9kg frame and 1.5kg wheels (Total mass is the same, 12kg)

What is the KE of each bike when $v=12m/s$
Assume the same radius for wheels

$$
K_{wheel} = \frac{1}{2}Mv^2 + \frac{1}{2}I\omega^2 = \frac{1}{2}Mv^2 + \frac{1}{2}(MR^2)\left( \frac{v}{R} \right)=Mv^2
$$
$\omega = \frac{v}{R}$
In rolling motion $v_{tangential} = v_{centermass}$, so we can place the same 'v' in the translational and rotational terms of the equation

The total KE of a bike is the following
$$
K = K_{frame} + 2K_{wheel} = \frac{1}{2}mv^2 + 2Mv^2
$$
$$
K_{1} = \frac{1}{2}(10)(12)^2 + 2(1)(12)^2 = 1010J
$$
$$
K_{2} = \frac{1}{2}(9)(12)^2 + 2(1.5)(12) = 1080J
$$
Moment of inertia is the rotational equivalent for mass

## Conservation of Mechanical Energy in Rotational Motion

When no nonconservative forces do work on a system the total mechanical energy of a system is conserved

$E_{i} = E_{f}$
$U_{i} + K_{i}=U_{f}+K_{f}$
$$
mgh_{i}+\frac{1}{2}mv^2+\frac{1}{2}I\omega^2=mgh_{f}+\frac{1}{2}mv^2+\frac{1}{2}I\omega^2_{f}
$$
### Rolling Without Slipping

If there is no friction the object will slip, friction makes it to rotate. But no work was done by the frictional force or normal force, therefore energy is lost.

Ex. 
A disk with mass m and radius r initially at rest on top of a slope with height H, starts rolling down, as shown in the figure. Derive an equation for the translational velocity of the disk at the bottom of the inclined plane

At the ground, $PE = 0$

$E_{i} = E_{f}$
$$
mgh_{i}+\frac{1}{2}mv^2+\frac{1}{2}I\omega^2=mgh_{f}+\frac{1}{2}mv_{f}^2+\frac{1}{2}I\omega^2_{f}
$$
At the beginning:
$$
mgH + 0 + 0 = 0 + \frac{1}{2}mv^2 + \frac{1}{2}I\omega^2
$$
For a solid disk rotating around the center: $I = \frac{MR^2}{2}$

This gives:
$$
mgH + 0 + 0 = \frac{1}{2}mv^2 + \frac{1}{2} \frac{MR^2}{2}v^2_{f}
$$
$$
mgH = \frac{1}{2}mv^2_{f} + \frac{1}{4}mv_{f}^2
$$
$$
v = \sqrt{ \frac{4gH}{3} }
$$
# Torque

Torque is the rotational analogy for FORCE

Linear Force: $F = ma$
Torque($\tau$): $\tau_{net} = I\alpha$. Where I is the moment of inertia, and $\alpha$ is the angular acceleration

$\tau = F \sin \theta \times R$

The greater the torque, the greater the acceleration

Torque: FxR (cross product but we don't have to worry about that)
Unit: $Nm$
R - Distance from center of rotation
F - Perpendicular component of the force to the R

Torque is a vector and the direction is given by the right hand rule

#### Newton's First Law for Rotation
In the absence of any net torque, a spinning object will rotate with constant angular speed

$$
\tau_{net} = I\alpha
$$
Two situations:

With the mass concentrated around the rim, the moment of inertia will be larger, harder to get rotating
With the mass concentrated in the center, the moment of inertia will be smaller, easier to get rotating

Formulas are on the formula sheet

Ex.

A 12.0g CD with a radius of 6cm rotates with an angular speed of 34 rad/s. Treat the CD as a uniform disk (ignore the hole in the center). $I = \frac{1}{2}MR^2$

a. what is the kinetic energy, (actual answer is 0.0125J)
$$
K = \frac{1}{2}I\omega^2
$$
$$
K = \frac{1}{2}\left( \frac{1}{2}(0.012)(0.06)^2 \right)(34)^2 = 0.0125J
$$

b. what angular speed must the CD have if its kinetic energy is to be doubled,
(omega changes) (actual answer is 48.1 rad/s)
$$
2K = \frac{1}{2}I\omega^2
$$
$$
0.025 = \frac{1}{2}\left( \frac{1}{2}(0.012)(0.06)^2 \right)(\omega)^2
$$
$$
\frac{0.25}{0.00036}=\frac{1}{2}\omega^2
$$
$$
1166.6 = \frac{1}{2}\omega^2
$$
$$
\omega = \sqrt{ \frac{1166.6}{\frac{1}{2}} } = 48.30 rad/s
$$
c. what average power is required to bring it to rest from its original speed in 2.50s?
$$
P = \frac{W}{t} = \frac{\Delta E}{t}
$$
$$
\frac{0.0125}{2.50} = 0.005W
$$

Ex. 2
When a baseball pitcher throws a curve ball, the ball is given a fairly rapid spin. If a 0.150kg baseball with a radius of 3.70cm is thrown with a linear center-of-mass speed of 48.0m/s and an angular speed of 42.0 rad/s around its center-of-mass, how much of its total KE is translational KE of its center-of-mass and how much is rotational KE around its center of mass? Assume the ball is a uniform solid sphere. ($I = \frac{2}{5}MR^2$)

$$
K = K_{t} + K_{r}
$$
$$
K = \frac{1}{2}mv^2 + \frac{1}{2}I\omega^2
$$
$$
K = \frac{1}{2}(0.150)(48)^2 + \frac{1}{2}\left( \frac{2}{5}(0.150)(0.037)^2 \right)(0.037)^2 = 172.8J
$$
$$
K_{t} = \frac{\frac{1}{2}(0.150)(48^2)}{172.8} = 99.96%
$$
$$
K_{r} = 0.04%
$$

# Statistical Equilibrium

Equilibrium Condition
$F_{net} = 0$
$\tau_{net} = 0$
Rigid body will be in equilibrium

1. Equal and opposite force on a point mass (a particle) : The particle will be in equilibrium
2. Both the net force and net torque are zero, so the block is in static equilibrium
3. Equal and opposite forces acting at the ends on a rigid body: net force is zero, is net torque zero (box has one force applied lower and the other in the opposite direction applied higher). No, because a rotation will be applied

## Center of Mass

Point in a system of particles or a solid body where the entire mass of the object can be considered to be concentrated for the purpose of analyzing its motion

#### Equilibrium of the ladder

A 3.0m long ladder leans against a wall at an angle of 60 degrees, what is the minimum value of $\mu_{s}$, the coefficient of static friction with the ground, that will prevent the ladder from slipping. Assume the friction between the ladder and the wall is negligible

Object is in net equilibrium, therefore

$\Sigma F_{x=0}$
$\Sigma F_{y}=0$
$\Sigma \tau=0$

$$
\Sigma F_{x}=n_{2}-f_{s}=0
$$
$n_{2}=f_{s}$
$$
\Sigma F_{y}=n_{1}-W=0
$$
$n_{1}=W=mg$

$$
\Sigma \tau_{net} = W \times d_{1}-n_{2}d_{2}=mg\times \frac{L}{2}\cos(60)-n_{2}\times L\sin(60)=0
$$
$$
mg\times \frac{L}{2}\cos(60)-n_{2}\times L\sin(60)
$$
$\frac{mg}{2} \times \frac{\cos(60)}{\sin(60)}=n_{2}$
$n_{2}=\frac{mg}{2\tan(60)}=f_{s}$

$f_{s} \leq \mu n_{1}$
$$
\mu\leq 0.29
$$
