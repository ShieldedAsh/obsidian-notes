# Limits and Derivatives

## 2.1 - The Tangent and Velocity Problems

A tangent is a line $l$ that intersects the circle once and only once. A secant line is a line that cuts (or intersects) a curve more than once. 

Ex. Approximate the equation of the tangent line to the parabola $y=x^2$ at the point $P(1,1)$ by utilizing secant lines

Use point slope form
$y-y_{0}=m(x-x_{0})$

$y-1=m(x-1)$
$$m=\frac{y-1}{x-1} = Mpq = \frac{x^2-1}{x-1}$$
If you try to solve, you get $\frac{0}{0}$ which doesn't work. Limits help us approximate the slope as we approach it

$$
\lim_{ x \to 1 } \frac{x^2-1}{x-1} = 2
$$
There are many ways to solve for limits but the most fun way is to use L'Hopital's rule

$$
\lim_{ x \to 1 } \left( \frac{\frac{d}{dx}x^2-1}{\frac{d}{dx}x-1}  \right)
$$
$$
\lim_{ x \to 1 } \frac{2x}{1}
$$
This then becomes easy to solve.


## 2.2 - The Limit of a Function

Ex.
Consider the function
$$
f(x) = \frac{x-1}{x^2-1}
$$
Find the limit of $f(x)$

$$
\lim_{ x \to 1 } \frac{1}{2x} = \frac{1}{2(1)} = \frac{1}{2}
$$

Limits can also be found graphically by just seeing what value the function converges on

The definition of a limit (non $\epsilon \Delta$) is as follows
$$
\lim_{ x \to a } f(x) = L
$$
There are several cases for a limit existing:

- If the function is defined at $f(a)$ and $f(a) = L$
- If $f(a)$ is not defined, but a value nearby $f(a)$ is
- If $f(a)$ is defined, but $f(a) \neq L$

Estimate the limit
$$
\lim_{ t \to 0 } \frac{\sqrt{ t^2+9 } - 3}{t^2} = \frac{1}{6}
$$

Estimate the limit
$$
\lim_{ x \to 0 } \frac{\sin x}{x}
$$
$$
\lim_{ x \to 0 } \frac{\cos(x)}{1} = 1
$$
Left hand and right hand limits also exist

Left hand limits approach the point from the left hand side

$$
\lim_{ x \to a^- } f(x) = L 
$$

Right hand limits approach the point from the right hand side
$$
\lim_{ x \to a^+ } f(x) = L 
$$

The values approached can be different numbers, especially in the case of vertical asymptotes

The combined limit only exists if the left and right hand limits equal each other

Limits can also fail to exist in many ways, for example in the case of vertical asymptotes

Ex.
$$
\lim_{ x \to 0 } \frac{1}{x^2} = \infty
$$
This limit does not exist because it is not equal to a finite number, as the limit approaches positive $\infty$

Ex. 

Determine if the curve has a vertical asymptote

$$
f(x) = \frac{2x}{x-3}
$$
$$
\lim_{ x \to 3 } \frac{2x}{x-3}
$$
instead, check from the left and right hand side

$\lim_{ x \to 3+ } \frac{2x}{x-3} = \frac{2(3.001)}{3.001-3}= \frac{6^+}{0^+}=+\infty$
$\lim_{ x \to 3- } \frac{2x}{x-3} = \frac{2(2.999)}{2.999-3}=\frac{6^-}{-0.001}=-\infty$

## 2.3 Limit Laws

Suppose $c$ is a constant and the limits $\lim_{ x \to a } f(x)$ and $\lim_{ x \to a } g(x)$ exist, then

Sum/Diff/Constant Multiples
$$
\lim_{ x \to a } [f(x) \pm c \cdot g(x)] = \lim_{ x \to a } f(x) \pm c \cdot \lim_{ x \to a } g(x)
$$
Products
$$
\lim_{ x \to a } f(x) \cdot g(x) = (\lim_{ x \to a } f(x)) \cdot (\lim_{ x \to a } g(x))
$$

Quotients (provided $g(x) \neq 0$)
$$
\lim_{ x \to a } \frac{f(x)}{g(x)} = \frac{\lim_{ x \to a }f(x)}{\lim_{ x \to a } g(x)}
$$ 
More limit laws

(this also works for square roots, as square roots are $x^{1/2}$)
$$
\lim_{ x \to a } [f(x)]^n = [\lim_{ x \to a } f(x)]^n 
$$

(Constant rule)
$$
\lim_{ x \to a } c = c
$$

$$
\lim_{ x \to a } x=a
$$
Any power of x approaches a to that same power
$$
\lim_{ x \to a } x^n = a^n
$$
Determine if the limit of the function exists

$$
\lim_{ x \to -2 } \frac{x^3+2x^2-1}{5-3x}
$$
Use limit laws
$$
\frac{\lim_{ x \to 2 }x^3+2x^2-1}{\lim_{ x \to -2 } 5-3x} 
$$

If $f(x)$ is a polynomial or a rational function and $a$ is in the domain of $f$ then
$$
\lim_{ x \to a } f(x) = f(a)
$$

Ex.
Determine if the limit exists

$$
\lim_{ x \to 1 } \frac{x^2-1}{x-1}
$$
Ex.

Evaluate
$$
\lim_{ h \to 0 } \frac{(3+h)^2 - 9}{h}
$$
$$
\lim_{ h \to 0 } \frac{h(6+h)}{h}
$$
$$
\lim_{ h \to 0 } 6+h = 6
$$

Evaluate

$$
\lim_{ t \to 0 } \frac{\sqrt{ t^2+9 }-3}{t^2}
$$
Multiply by the conjugate
$$
\lim_{ t \to 0 } \frac{\sqrt{ t^2+9 }-3}{t^2} \cdot \frac{\sqrt{ t_{2}+9 }+3}{\sqrt{ t^2+9 }-3}
$$
$$
\lim_{ t \to 0 } \frac{t^2}{t^2(\sqrt{ t^2+9 })+3}
$$
$$
\lim_{ t \to 0 } \frac{1}{\sqrt{ t^2+9 } + 3}
$$
$$
\lim_{ t \to 0 } 1/\sqrt{ 0+9 }+3 = \frac{1}{6}
$$

### Piecewise Functions
Ex.
Suppose 
if x > 4
$$
f(x) = \sqrt{ x-4 }
$$
if x < 4
$$
f(x) = 8-2x
$$

$$
\lim_{ x \to 4^- } 8 -2x = 8 - 2(4) = 0^+ 
$$
$$
\lim_{ x \to 4^+ }\sqrt{ x-4 } = 0^+
$$
### Inequalities & The Squeeze Theorem

If $f(x) > g(x)$ when x is near a (except possibly at a) and the limits of f and g both exist as x approaches a, then
$$
\lim_{ x \to a } f(x) \geq \lim_{ x \to a } g(x)
$$
Squeeze Theorem:

If $f(x) \leq g(x) \leq h(x)$ when x is near a (except possibly at a) and, $\lim_{ x \to a }f(x) = \lim_{ x \to a }h(x) = L$ then
$$
\lim_{ x \to a } g(x) = L
$$
Ex.
Verify the following
$$
\lim_{ x \to 0 } x^2 \cdot \sin \left( \frac{1}{x} \right) = 0
$$
$$
-x^2 \leq x^2 \cdot \sin\left( \frac{1}{x} \right) \leq x^2
$$
$$
\lim_{ x \to 0 } -x^2 \leq \lim_{ x \to 0 } x^2 \cdot \sin\left( \frac{1}{x} \right) \leq \lim_{ x \to 0 } x^2
$$
By squeeze theorem, $$
\lim_{ x \to 0 } x^2 \cdot \sin\left( \frac{1}{x} \right) = 0
$$
### Continuity

A function $f$ is continuous at a number a if 
$$
\lim_{ x \to a } f(x) = f(a)
$$

The above definition implicitly requires the following 3 properties to hold
1. The function is defined at the point
2. $\lim_{ x \to a }f(x)$ exists
3. $\lim_{ x \to a }f(x = f(a))$

If a function is not continuous at a point a, we say that it is discontinuous or has a discontinuity at a.

Ex. Determine where the function $f(x) = \frac{x^2-x-2}{x-2}$ has discontinuities

The function is undefined at $x=2$

Properties of Continuous Functions

Suppose $f(x)$ and $g(x)$ are continuous at a and c is a constant. Then the following functions are also continuous at a:
1. $f(x) \pm c \cdot g(x)$
2. $f(x) \cdot g(x)$
3. $\frac{f(x)}{g(x)}$

Any polynomial is continuous everywhere; that is, continuous on **R** $= (-\infty,\infty)$
Moreover, a rational function $\frac{f(x)}{g(x)}$ is continuous on its domain that is whenever $g(x) \neq 0$

Compositions

If $f(x)$ is continuous at b and $\lim_{ x \to a }g(x) = b$ then $\lim_{ x \to a }f(g(x))=f(b)$, in other words

$$
\lim_{ x \to a } f(g(x)) = f(\lim_{ x \to a } g(x))
$$

### Intermediate Value Theorem

Suppose that $f$ is a continuous function on the closed interval $[a,b]$ and let N be any number between $f(a)$ and $f(b)$ where $f(a) \neq f(b)$. Then there exists a number c on the open interval $(a,b)$ such that $f(c) = N$

Ex. 
Show the function $f(x) = 4x^3 - 6x^2 +2x-2$ has a root between 1 and 2
1. $f(x)$ must be continuous because it is a polynomial
2. $f(1) = 4(1)^3 - 6(1)^2+2(1)-2 = -2$
3. $f(2) = 4(2)^3 - 6(2)^2 +2(2) - 2 = 10$

By IVT, there exists $c \in (a,b)$ such that $f(c) = 0$ Hence, $f(x)$ has a root between 1 and 2.

### Limits at Infinity and Horizontal Asymptotes

Ex.
Investigate the behavior of the function $f(x) = \frac{x^2-1}{x^2+1}$
$$
\lim_{ x \to \pm \infty } f(x) = ? 
$$
As you plug in larger and larger positive numbers, the value trends closer to 1, hence
$$
\lim_{ x \to \pm \infty } f(x) = 1 
$$

However, this can be done with limit laws instead of plugging in

Definition:

Let $f$ be a function defined on some interval $(a, \infty)$. Then
$$
\lim_{ x \to \infty } f(x) = L
$$
means that values of $f(x)$ can be made arbitrarily close to L by taking x to be sufficiently large. We say "the limit as x approaches infinity of f(x) is L"

Theorem:

If $r > 0$ is a rational number, then
$$
\lim_{ x \to \infty } \frac{1}{x^r} = 0
$$
Additionally when $\frac{1}{x^r}$ is defined, then
$$
\lim_{ x \to -\infty } \frac{1}{x^r} = 0 
$$

Ex. 
Evaluate $$
\lim_{ x \to \infty } f(x) = \lim_{ x \to \infty } \frac{3x^2-x-2}{5x^2+4x+1}
$$
Start by multiplying $\frac{1}{x^2}$ to both sides

$$
\lim_{ x \to \infty } \frac{\frac{3x^2}{x^2} - \frac{x}{x^2} - \frac{2}{x^2}}{\frac{5x^2}{x^2}-\frac{4x}{x^2}+\frac{1}{x^2}}
$$
After cancellations this results in
$$
\lim_{ x \to \infty } \frac{\left( 3-\frac{1}{x}-\frac{2}{x^2} \right)}{5-\frac{4}{x}+\frac{1}{x^2}} = \frac{3}{5}
$$

Ex. 
Find the horizontal asymptotes of $$
f(x) = \frac{\sqrt{ 2x^2 + 1 }}{3x-5}
$$
Start by multiplying 1/x to both sides

1/1 power so it approaches 0

Ex. 

Compute $$
\lim_{ x \to \infty } \sqrt{ x^2+1 }-x
$$
### Indeterminate forms

$$
\frac{0}{0}, \frac{\infty}{\infty}, \infty-\infty, 1^\infty, 0^\infty
$$

### Derivatives and Rates of Change

If $$
m_{pq} = \lim_{ x \to a } \frac{f(x)-f(a)}{x-a}
$$
approaches a number m, then we define the tangent line $l$ to be the line through P with slope m

You can also do a simple substitution to make this formula easier to work with
$$
\lim_{ h \to 0 } \frac{f(a+h)-f(a)}{h} 
$$
Ex.
Find the equation of the tangent line to the hyperbola $y=\frac{3}{x}$ at the point $P(3,1)$

$$
\lim_{ h \to 0 } \frac{\left( \frac{3}{3+h} - \frac{3}{3} \right)}{h} 
$$
$$
\lim_{ h \to 0 } \frac{1}{h}\left( \frac{3-3+h}{3+h} \right)
$$
Cancel the h's

$$
\lim_{ h \to 0 } -\frac{1}{3+h} = \frac{1}{3}
$$
$$
y-1=\frac{-1}{2}(x-3)
$$
Ex.
Recall that position due to gravitational acceleration is given by the function $s(t) = 4.9t^2$, suppose a ball is dropped on a 450m tall skyscraper. Determine the instantaneous velocity of the ball after 5 seconds

$$
v(s) = \lim_{ h \to 0 } \frac{s(5+h)-s(5)}{h}
$$
$$
= \lim_{ h \to 0 } \frac{4.9(5+h)^2-4.9(5)^2}{h}
$$
$$
= \lim_{ h \to 0 } \frac{4.9(25+10h+h^2-25)}{h}
$$
After cancellations this becomes
$$
\lim_{ h \to 0 } 4.9[10+h] = 49 m/s
$$
Determine how fast the ball is moving when it hits the ground

$t=?$
$s(t) = 4.9t^2$
height = 450m

$t \approx 9.6 \sec$

### The Derivative

The derivative of a function at the number a denoted $f'(a)$ is
$$
f'(a)=\lim_{ h \to 0 } \frac{f(a+h)-f(a)}{h}
$$
If the limit exists, it is f'(a) said 'f prime of a'

### Rates of Change

The Greek letter $\Delta$ (Delta) means change

The difference (hell) quotient
$$
\frac{\Delta y}{\Delta x} = \frac{f(x_{2})-f(x_{1})}{x_{2}-x_{1}}
$$
Ex.

If $f(x) = x^3-x$, find the formula for $f'(x)$

$$
f'(x) = \lim_{ h \to 0 } \frac{f(x+h)-f(x)}{h}
$$
$$
f'(x) = \lim_{ h \to 0 } \frac{f((x+h)^3-(x+h))-f(x^3-x)}{h}
$$
$$
f'(x) = \lim_{ h \to 0 } \frac{(x^3+3x^2h+3xh^2+h^3-x-h)-f(x^3-x)}{h}
$$
$$
\lim_{ h \to 0 } \frac{h(3x^2+3xh+h^2-1)}{h}
$$
$$
\lim_{ h \to 0 } 3x^2+3xh+h^2-1
$$
$$
\lim_{ h \to 0 } 3x^2+3x(0)-0^2-1
$$
$$
\lim_{ h \to 0 } 3x^2-1
$$

Ex.

If $f(x)=\sqrt{ x }$, find the formula for $f'(x)$ (its $\frac{1}{2\sqrt{ x }}$)

$$
f'(x) = \lim_{ h \to 0 } \frac{\sqrt{ x+h }-\sqrt{ x }}{h}
$$
$$
f'(x) = \lim_{ h \to 0 } \frac{\sqrt{ x+h }-\sqrt{ x }}{h} \cdot \frac{\sqrt{ x+h }+\sqrt{ x }}{\sqrt{ x+h }+\sqrt{ x }}
$$
$$
\lim_{ h \to 0 } \frac{(x+h)-x}{h(\sqrt{ x+h }+\sqrt{ x })}
$$
$$
\lim_{ h \to 0 } \frac{1}{\sqrt{ x+h }+\sqrt{ x }}
$$
$$
\lim_{ h \to 0 } \frac{1}{\sqrt{ x+0 }+\sqrt{ x }}
$$
$$
\lim_{ h \to 0 } \frac{1}{\sqrt{ x }+\sqrt{ x }} = \frac{1}{2\sqrt{ x }}
$$

A function f is differentiable at a if $f'(a)$ exists. f is differentiable on the open interval $(a,b)$ or $(a,\infty)$ or $(-\infty,a)$ or $(-\infty,\infty)$ if it is differentiable at every point

Determine where the function $f(x)=|x|$ is differentiable

If $f$ is differentiable at $x=a$, then f is continuous at $x=a$.

Every differentiable function is continuous but not every continuous function is differentiable

### Higher Order Derivatives

Simply put, you can take derivatives of derivatives (sometimes)

Definition: 
Consider a function f that is twice differentiable. Then we define the second derivative as $(f'(x))'=f''(x)$

Ex.

If $f(x)=x^3-x$ compute $f''(x)$

$f'(x)=3x^2-1$, $f''(x) =6x$

However we must prove it

$$
f''(x)=\lim_{ h \to 0 } \frac{f'(x+h)-f'(x)}{h}
$$
$$
\lim_{ h \to 0 } \frac{3(x+h)^2-1-(3x^2-1)}{h}
$$
$$
\lim_{ h \to 0 } \frac{3x^2+6xh+3h^2-1-3x^2-1}{h}
$$
$$
\lim_{ h \to 0 } \frac{h(6x+3h)}{h}
$$
$$
\lim_{ h \to 0 } 6x+3h = 6x+3(0)=6x
$$
$$
f''(x)=6x
$$
$$
f'''(x)=6
$$
$$
f^{(4)}=0
$$
