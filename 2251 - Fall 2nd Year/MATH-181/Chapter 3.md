# Derivatives & Derivative Rules

## Basic Derivative Rules

### Constant Rule

The derivative of any constant is 0

Ex.
$$
\lim_{ h \to 0 } \frac{c-c}{h}=0 = \frac{d}{dx} (c) = 0
$$
$$
c=cx^0
$$
### Basic Power Rule

The derivative of any power of 1 is 1, since $x=x^1$

Ex. 
$$
\frac{d}{dx}(x) = 1
$$

Ex.
Find the derivative of $x^2$

$$
\frac{d}{dx}(x^2) = 2x
$$

Ex. 
Find the derivative of $x^3$
$$
\frac{d}{dx}(x^3)=3x^2
$$
Definition
For any positive integer $n$ (it actually works for all real numbers but regardless)
$$
\frac{d}{dx}(x^n)=nx^{n-1}
$$
This is by far the most important rule for derivatives in all of calculus

It also works for negative integers
$$
\frac{d}{dx}\left( \frac{1}{x} \right) = -\frac{1}{x^2}=-x^{-2}=\frac{d}{dx}(x^{-1})
$$
and square roots
$$
\frac{d}{dx}(\sqrt{ x })=\frac{1}{2\sqrt{ x }}
$$
This means that the power rule holds for **ALL** real numbers

### Constant Multiple Rule

If $c$ is any constant and $f$ is a differentiable function, then
$$
\frac{d}{dx}(c \cdot f(x)) = c \cdot \frac{d}{dx} (f(x))
$$
### The Sum/Difference Rule

If $f$ and $g$ are differentiable functions, then
$$
\frac{d}{dx}[f(x) \pm g(x)] = \frac{d}{dx}[f(x)] \pm \frac{d}{dx}[g(x)]
$$

Ex. 
Compute the derivative of $f(x) = 12x^5-4x^4+10x^3-6x+5$
$$
\frac{d}{dx}[f(x)]=60x^4-16x^3+30x^2-6
$$
### Exponential Functions

The derivative of $e^x$ is $e^x$
$$
\frac{d}{dx}[e^x]=e^x
$$
For other logarithmic functions
$$
\frac{d}{dx}[b^x] = b^x \cdot \ln(b)
$$

### The Product Rule

If $f(x)$ and $g(x)$ are differentiable functions, then
$$
\frac{d}{dx}[f(x) \cdot g(x)] = f(x) \cdot \frac{d}{dx}[g(x)] + g(x) \cdot \frac{d}{dx}[f(x)]
$$
or
$$
(fg)' = fg' + gf' = fg' +f'g
$$

Ex. 
Compute $\frac{d}{dx} xe^x$

$$
\frac{d}{dx}[xe^x] = x \cdot e^x + e^x \cdot 1
$$
$$
\frac{d}{dx}[xe^x] = xe^x + e^x
$$
### Quotient Rule

The formula of quotient rule is as follows
$$
\frac{d}{dx}\left[ \frac{f(x)}{g(x)} \right] = \frac{\left( g(x)\cdot \frac{d}{dx}f(x) - f(x) \cdot \frac{d}{dx}g(x) \right)}{(g(x))^2}
$$

Ex. 
Compute the derivative of $y= \frac{3x^2+2\sqrt{ x }}{x}$

$$
\frac{d}{dx} = \frac{\left( x \cdot \frac{d}{dx}[3x^2+2x^{1/2}] - (3x^2+2x^{1/2}) \cdot \frac{d}{dx}[x] \right)}{x^2}
$$
$$
\frac{x \cdot \left( 6x + \frac{1}{x^{1/2}} \right) - (3x^2 + 2x^{1/2}) - 1}{x^2}
$$
$$
6x + \frac{1}{x^{3/2}}-3x-\frac{2}{x^{3/2}} = 3-x^{-3/2}
$$
