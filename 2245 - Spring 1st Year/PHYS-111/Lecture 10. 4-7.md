# Simple Harmonic Motion

## Oscillations
The object moves back and forth around the equilibrium position. Oscillations are only possible when an object experiences a restoring force.

Restoring force - Force that pushes or pulls an object towards the equilibrium

When a ball is displaced from equilibrium a free body diagram shows a net restoring force. The farther away from equilibrium the greater the net force. Restoring force is proportional to the distance from the equilibrium position. The restoring force ALWAYS points towards the equilibrium position.

Restoring Force (of a spring)
![[Pasted image 20250407080856.png]]

### Cycle of Oscillations
- Restoring force draws the object back towards the equilibrium
- Inertia causes the object to overshoot equilibrium

### Oscillation Period and Frequency

Period of the Oscillation ($T$) - Time for one complete cycle. Measured in seconds (s)
Frequency of an Oscillation ($f$) - Number of oscillations per unit time (per second). Measured in Hertz ($Hz$). $Hz = s^{-1}$

$$
f = \frac{1}{T}
$$
$$
T = \frac{1}{f}
$$
Examples:

a. What is the oscillation period of your eardrum when you are listening to the A4 note on a piano (freq = 440hz)
$F = 440$
$T = \frac{1}{f}$
$T = \frac{1}{440hz}=0.0023$ sec

b. A bottle floating in the ocean bobs up and down once every 2 minutes. What is the frequency of this oscillation

$T = 120$ sec
$f = \frac{1}{120} = 0.008$

c. Jess has a resting pulse of 50 heartbeats per minute. When Jess sprints down the track, per pulse increased to 150bpm. Compared to when she is at rest, the oscillation period of her heart when she is beating is:
1/3rd as great. Because the frequency is 3x as great when sprinting so the period is inverted. Hence, 1/3rd as great.

### Oscillation Amplitude
- Maximum displacement of the object from the equilibrium 

# Simple Harmonic Motion

Restoring force obeys Hooke's Law
$F_{spring} = -kx$

![[Pasted image 20250407082935.png]]

### Hooke's Law
![[Pasted image 20250407083252.png]]

$F_{spring} = -kx$
Newton's Second Law
$F_{spring} = ma_{x}$
$-kx = ma_{x}$
$$
a_{x} = -\left( \frac{k}{m} \right)x
$$
Acceleration changes with x. (not constant)
Cannot use kinematic equations

We use a different trick to describe the motion.

![[Pasted image 20250407083744.png]]

$\theta = \omega t + \phi$

The angle $\phi$ is the value of $\theta$ at t = 0
$x=A\cos(\omega t+\phi)$
$V_{x}=-\omega A\sin(\omega t+\phi)$
$a_{x}=-\omega^2A\cos(\omega t+\phi)$
$a_{x}=-\omega^2x$

$\omega^2 = \frac{k}{m}$

Since $\omega^2 = \frac{k}{m}$, 
$$
\omega=\sqrt{ \frac{k}{m} }
$$
A block of mass m attached to an ideal, Hooke's law spring of spring constant $k$ oscillates in precisely the same way as the $x$ coordinate of an object in uniform circular motion with angular speed $\omega$, provided that $\omega=\frac{k}{m}$

### Equations

Angular Frequency: $\omega=\frac{k}{m}$
Period: $T=\frac{2\pi}{\omega}=2\pi \sqrt{ \frac{m}{k} }$
Frequency: $f=\frac{1}{T}=\frac{1}{2\pi} \sqrt{ \frac{k}{m} }=\frac{\omega}{2\pi}$

$\omega$, T, and $f$ of an oscillation does not depend on amplitude. This is called harmonic property. These are only true of restoring force obeys Hooke's Law. Oscillations that obey Hooke's Law are called Simple Harmonic Oscillations

Example:
An object of mass 0.80kg is attached to an ideal horizontal spring of spring constant $1.8 \times 10^2 \frac{N}{m}$ and set into oscillation as in the figure. 
a. Calculate the angular frequency, period, and frequency of the object.
b. Calculate the angular frequency, period, and frequency of the object if the mass of the object is quadrupled to 3.2 kg.

a.
$\omega=\sqrt{ \frac{{1.8\times {10^2}}}{0.80} } = 15$rad/s
$T=\frac{2\pi}{\omega}=0.42s$
$f=0.42^{-1}=2.38hz$

b.
$\omega=\sqrt{ \frac{{1.8\times 10^2 }}{3.2}}=7.5$
$T=\frac{2\pi}{\omega}=0.84s$
$f=1.19hz$

## SHM - Position, Velocity, and Acceleration
If $\phi=0$
$$
x=A\cos(\omega t_{\phi})=A\cos(\omega t)
$$
$$
V_{x}=-\omega A\sin(\omega t+\phi)=-\omega A\sin(\omega t)
$$
$$
a_{x}=-\omega^2A\cos(\omega t)
$$
![[Pasted image 20250407085853.png]]

### Mechanical Energy of SHM
Mechanical Energy is Conserved

Total Mechanical Energy = Elastic Potential Energy + KE
$$
E = K+U_{spring} = \frac{1}{2}mv^2+\frac{1}{2}kx^2=\frac{1}{2}kA^2
$$
Example:
As in the previous example an object of mass 0.80kg is attached to an ideal horizontal spring of spring constant $1.8 \times 10^2$N/m. The object is initially at rest at equilibrium. You then start the object oscillating with amplitude $2.0\times 10^{-2}$m

a. How much work do you have to do on the object to set it into oscillation

object must move from $x=0$ to $x=A$
Initial $\frac{1}{2}k(0)^2=0$
Final: $\frac{1}{2}kA^2$

$W = \frac{1}{2}kA^2-0$
$W = \frac{1}{2}(1.8\times 10^2)(2.0\times 10^{-2}m)^2$
$W = 3.6\times 10^{-2}J$

b. What is the speed of the object when the object is at $x=1.0\times 10^{-2}$

$U_{spring}=\frac{1}{2}kx^2$
$=\frac{1}{2}(1.8\times 10^2)(-1.0\times 10^{-2}m)^2$
$=9.0 \times 10^{-3}J$

$K = E - U_{spring}$
$K = 2.7 \times 10^{-2}J$

KE $=\frac{1}{2}mv^2$ so $v^2 = \frac{2K}{m}$

$$
v=\sqrt{ \frac{2K}{m} }=\sqrt{ \frac{2(2.7\times 10^-2J)}{0.8kg} }=0.26m/s
$$
c. How far is the object from equilibrium when the KE = PE

$E = 3.6 \times 10^{-2}J$

$$
\frac{1}{2}kA^2 - \frac{1}{2}kx^2 = \frac{1}{2}kx^2
$$
$$
2x^2=A^2
$$
$$
x= \pm \sqrt{ \frac{A^2}{2} }= \pm \frac{A}{\sqrt{ 2 }}
$$
$$
= \pm \frac{2.0 \times 10^{-2}m}{\sqrt{ 2 }}= \pm 1.4 \times 10^{-2}m
$$
# Simple Pendulum
![[Pasted image 20250407093527.png]]
For very small angles ($\sin \theta \approx \theta$)

Restoring Force: $-mg \sin(\theta)\approx -mg \frac{s}{L}$
$F = -ks$, $k=\frac{mg}{L}$
$\omega^2=\frac{k}{m}=\frac{g}{L}$ or $\omega=\sqrt{ \frac{g}{L} }=2\pi f=\frac{2\pi}{T}$
$T=2\pi \sqrt{ \frac{L}{g} }$

Example:
You make a simple pendulum by hanging a small 60 g marble from an elastic thread of negligible mass. With the marble attached the thread is 0.40m long. 
a. Find the period when the marble is pulled a small angle to one side and released.

$$
T = 2\pi \sqrt{ \frac{L}{g} }=2\pi \sqrt{ \frac{0.4}{9.8} }=1.3s
$$

b. You replace the marble by another small one of mass 260g. When you do this the thread stretches an additional 0.10m. Find the new period

$$
T = 2\pi \sqrt{ \frac{L}{g} } = 2\pi \sqrt{ \frac{0.5}{9.8} } = 1.4s
$$

## Damping

Damping will cause oscillations to lose amplitude over time (like when a pendulum swings and it doesn't go as far each time)