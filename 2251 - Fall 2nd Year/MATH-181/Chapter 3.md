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

### Derivatives of Trig Functions

$\sin(x)$
$$
\frac{d}{dx} \sin(x) = \cos(x)
$$
$\cos(x)$
$$
\frac{d}{dx}\cos(x)=-\sin(x)
$$
$\tan(x)$
$$
\frac{d}{dx}\tan(x) = \sec^2x
$$
$\csc(x)$
$$
\frac{d}{dx}\csc(x)=-\csc \cdot \cot(x)
$$
$\sec(x)$
$$
\frac{d}{dx}\sec(x)=\tan(x) \sec(x)
$$
$\cot(x)$
$$
\frac{d}{dx}\cot(x)=-\csc^2(x)
$$

## Chain Rule (FUCKKKKKKKKKKK)

If $f$ and $g$ are differentiable functions of x, then the composition $f(g(x))$ is differentiable. Moreover:
$$
\frac{d}{dx}f(g(x)) = f'g(x) \cdot g'(x)
$$
Ex.
Compute $\frac{d}{dx} \sin(x^2)$
$$
\frac{d}{dx}\sin(x^2)= \cos(x^2) \cdot 2x = 2x\cos(x^2)
$$

Ex.
Compute $\frac{d}{dx}\sin^2x$

$$
\frac{d}{dx}\sin^2x=2\sin x \cdot \cos x=\sin 2x
$$

## Implicit Differentiation (FUCK YOU EVEN MORE)

Ex. Compute $\frac{dy}{dx}$ if $x^2 + y^2 = 25$
$$
\frac{d}{dx} x^2+y^2 = \frac{d}{dx}25
$$
$$
2x + 2y \cdot \frac{dy}{dx} = 0
$$
Basically for every y term you differentiate, add $\frac{dy}{dx}$ to it and then solve for it

### Logarithms and Inverse Trig Functions

$$
\frac{d}{dx} \log_{b}x = \frac{1}{x\ln b}
$$

### Log Differentiation

Example

$$
\ln y = \ln\left( \frac{x^{3/4} \cdot (x^2+1)^{1/2}}{(3x + 2)^5} \right)
$$
$$
\ln y = \ln(x^{3/4}) + \ln((x^2+1)^{1/2}) - 5\ln(3x+2)
$$
$$
\ln y=\frac{3}{4}\ln(x)+\frac{1}{2}\ln(x^2+1)-5\ln(3x+2)
$$
Now do implicit differentiation
$$
\frac{1}{y} \cdot \frac{dy}{dx} = \frac{3}{4} \cdot \frac{1}{x} + \frac{1}{2} \cdot \frac{2x}{x^2+1} - 5 \frac{3}{3x+2}
$$
Solve for dy/dx
$$
\frac{dy}{dx} = y[\dots] = \frac{x^{3/4} \cdot (x^2+1)^{1/2}}{(3x+2)^5} \cdot \frac{3}{4} \cdot \frac{1}{x} + \frac{1}{2}\dots
$$
Ex. 
Differentiate $y=x^x$

$$
\ln y=\ln(x^x)
$$
$$
\ln y=x\ln x
$$
$$
\frac{1}{y} \cdot \frac{dy}{dx} = x\cdot \frac{1}{x} + \ln x + 1
$$
$$
\frac{dy}{dx} = y(1+\ln x) = x^x(1 + \ln x)
$$
## Inverse Trig Derivatives

arcsin
$$
\frac{d}{dx}(\sin y) = \frac{d}{dx}x
$$
$$
\cos y \cdot \frac{dy}{dx} = 1
$$
$$
\frac{dy}{dx} = \frac{1}{\cos y}
$$
$$
\frac{dy}{dx} = \frac{1}{\sqrt{ 1-x^2 }}
$$

arccos
$$
\frac{d}{dx}\arccos x=\frac{-1}{\sqrt{ 1-x^2 }}
$$
arctan
$$
\frac{d}{dx}\arctan x=\frac{1}{1+x^2}
$$
arccsc
$$
\frac{d}{dx}\frac{-1}{x\sqrt{ x^2-1 }}
$$
arccsc
$$
\frac{d}{dx}\frac{1}{x\sqrt{ x^2-1 }}
$$

arccot
$$
\frac{d}{dx}\arctan x=\frac{-1}{1+x^2}
$$
Ex.
Find the derivative of $g(x) = \ln(xe^{-3x})$


## Linear Approximations and Differentials

The linear approximation of a function is given by
$$
L(x) = f'(a)(x-a)+f(a) = mx+b
$$

Ex.
Find the linearization of $f(x) = \sqrt{ x+3 }$ at $a=1$ Use this to approximate the value $\sqrt{ 3.98 }$ and $\sqrt{ 4.05 }$

$$
y-f(1) = f'(1)(x-1)
$$
$$
y=L(x)=\frac{1}{4}x+\frac{7}{4}
$$
