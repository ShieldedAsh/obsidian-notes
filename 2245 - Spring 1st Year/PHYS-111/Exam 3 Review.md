# Rotational Motion

Angular Velocity
$$
\omega = \frac{\Delta \theta}{\Delta t}
$$
Direction (sense)
$\omega > 0$, Counter-Clockwise is positive
$\omega<0$, Clockwise is negative

Ex.
Two coins rotate on a turntable. Coin B is twice as far from the axis as Coin A
The angular velocity of A is the same as B

When an object is rotating, the angular velocity is the same at any point on the object.

Angular Velocity
$$
\alpha=\frac{\Delta \omega}{\Delta t}
$$
because angular velocity is the same at any point on the rotating object, angular acceleration is also the same

The tangential velocity of an object is $\perp$(perpendicular) to the radius. Which means that when an object is placed farther from the center of a rotating object, it will have a larger tangential velocity.

Tangential Velocity Equation
$$
v=\omega r
$$
Tangential Acceleration Equation
$$
\alpha_{t}=\alpha r
$$
### Centripetal Acceleration
If an object is accelerating, an object will have an acceleration pointing towards the center of a rotating object known as the centripetal acceleration

$$
a_{c}=\frac{v^2}{r}=\omega^2r
$$
Since this equation depends on the radius, if an object is closer to the center it will decrease. 

## Moment of Inertia

Moment of inertia is like mass for rotational motion. Equations for moments of inertia are given on the formula sheet for different objects

When a object has a higher moment of inertia, we need more energy to rotate the object

## Rolling Motion

Objects going under a rolling motion have a rolling and translational motion

If rolling:

$$
K_{total}=K_{transl} + K_{rot}
$$
$$
K_{total}=\frac{1}{2}mv^2 + \frac{1}{2}I\omega^2
$$
$$
K_{total}=\frac{1}{2}mv^2+\frac{1}{2}I\left( \frac{v}{r} \right)^2
$$
where r is the radius of rotation

Ex.
Bike 1 has a 10kg frame and 1kg wheels
What is the Kinetic Energy of the bike when its velocity is 12m/s

$$
K_{w}=\frac{1}{2}(1)(12)^2 + \frac{1}{2}I\omega^2
$$
$$
K_{w}=\frac{1}{2}(1)(12)^2+\frac{1}{2}(mr^2)\frac{v^2}{r^2}
$$
$$
K_{wheel}=mv^2
$$

Total KE of 2 wheels
$$
2mv^2
$$
$$
KE_{frame}=\frac{1}{2}Mv^2=\frac{1}{2}(10)(12)^2
$$
Total KE of the Bike
$$
2(1)(12)^2 + \frac{1}{2}(10)(12)^2
$$
## Conservation of Mechanical Energy in Rotational Motion

- When **no** nonconservative forces do work on a system the total mechanical energy of a system is conserved

$$
E_{i}=E_{f}
$$
$$
U_{i}+K_{i}=U_{f}+K_{f}
$$
### Rolling without Slipping

$$
mgh=\frac{1}{2}mv^2+\frac{1}{2}I\omega^2
$$
$$
mgh=\frac{1}{2}mv^2+\frac{1}{2}I\left( \frac{v}{r} \right)^2
$$
At the end:
$$
mgH=\frac{1}{2}mv_{f}^2+\frac{1}{2}I\omega_{f}^2
$$
$$
mgH=\frac{1}{2}mv_{f}^2=\frac{1}{2}\left( \frac{1}{2}mr^2 \right) \frac{v^2}{r^2}
$$
$$
mgh = \frac{1}{2}mv_{f}^2+\frac{1}{4}mv_{f}^2
$$
mass cancels out on both sides

$$
gh=\frac{1}{2}v_{f}^2+\frac{1}{4}v_{f}^2
$$
$$
gh=2vf^2+\frac{vf^2}{4}=\frac{3vf^2}{4}
$$
$$
v_{f}^2=\frac{4gh}{3}
$$
$$
v=\sqrt{ \frac{4gh}{3} }
$$

Ex. 

Given 2 disks, one is solid but the other is solid. Both have the same mass and radius.

If an object has a higher moment of inertia, its velocity is lower. 
If an object has a lower moment of inertia, its velocity is higher. 
(the two have an inverse relationship)

# Torque

Torque is the rotational analogy for force
$$
F=ma
$$
$$
\tau_{net}=I\alpha
$$
The direction of the force is perpendicular to the radius. If this is not true, the equation does not hold.

If the force is not given as perpendicular, we can take the perpendicular component of the force
$$
\tau=F\sin \theta R
$$
If there is a pivot point
$$
\tau=FR\sin \theta
$$
Ex.
$\tau=10\sin(30)\cdot 2= -19.76$

Ex.
Disk rotates with 1000rpm. If it starts at rest find the angular acceleration during the first 5 seconds. Then find the angular displacement.

$\omega_{i}=0$
$\omega_{f}=1000rmp$
$\omega=2\pi \cdot \frac{1000}{60}$ rad/s
$t = 5$s

$$
\omega_{f}=\omega_{i}+\alpha t
$$
$$
2\pi \cdot \frac{1000}{60} = 5\alpha
$$
$$
\alpha=20.8 \frac{rad}{s}
$$

Now find $\Delta \theta$

$$
\Delta \theta = \omega_{i}t+\frac{1}{2}\alpha t^2
$$
$$
\Delta \theta=\frac{1}{2}(20.8)(5)^2
$$
$$
\Delta \theta=260 rad
$$

## Statistical Equilibrium

For an extended object to be in equilibrium, the net force and the net torque must be zero.

$$
\tau_{net} = \tau_{n}+\tau_{w}
$$
$$
\tau_{n} = n \frac{L}{2}
$$
$\tau_{net} = 0$
$$
\tau_{n} + \tau_{w} = 0
$$
$$
n \frac{L}{2}-1000L = 0
$$
$$
\frac{n}{2} = 1000
$$
$$
n = 2000N
$$
Ladder Problem

The ladder has a mass m, and a length L
The wall is smooth, so there is no frictional force on the wall.

The weight of the ladder is acting from the middle of it. The normal force acting upon the wall is perpendicular to the surface, and the ladder has a frictional force with the ground. The angle between the ladder and the ground is $\theta$. The ladder is in equilibrium

All forces should net 0

$\perp w=w\cos \theta$

$\tau_{w}=w\cos \theta \frac{L}{2}$
$\tau_{n_{1}}=n_{1}\sin \theta L$

Ex.

$\tau_{net}=\tau_{w}+\tau_{t}$
$\tau_{w}=w \frac{L}{2}$
$\tau_{t} = T\sin \theta \cdot L$

In equilibrium, so

$$
T = \frac{W}{2\sin \theta}
$$
# Angular Momentum

If an object is rotating
$$
\vec{L} = I \vec{\omega}
$$
Unit: kg m^2/s
Angular momentum is a vector

Angular momentum is conserved. 

Ex. 
Joey is rotating with 2rps

$I_{i} = 5$kgm^2
$I_{t} = 6$kgm^2

Find the final angular velocity

$$
I_{i}\omega_{i}=I_{f}\omega_{f}
$$
$$
5 \cdot 2 = 6 \cdot \omega_{f}
$$
$$
\omega_{f} = \frac{10}{6}rps
$$
