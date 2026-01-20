We've seen that solutions of 2nd order, linear, homogeneous, constant coefficient DEs:

$$\large ay''+by'+cy=0$$

depend on the roots of the quadratic $\large ar^2+br+c=0$. We look at the two cases where the roots are real. Let's get that third case - the complex numbers case - taken care of!

>[!NOTE]
>There is a brief review of complex numbers here: [Complex Numbers](https://github.com/drnickmines/MinesDiffEQ/wiki/Complex-Numbers).

# Complex Conjugate Roots

The quadtratic equation is:

$$\large \displaystyle r_{1,2}=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$$

If $\large b^2-4ac<0$, we will have complex conjugate roots of the form $\large \alpha\pm \beta i$. Following our pattern, we get a general solution $\large y(t) = c_1e^{(\alpha+\beta i)t}+c_2e^{(\alpha-\beta i)t}$. This works mathematically, but it's not a great solution for us. We started with real numbers, and we will be modeling real scenarios, we do not want complex numbers in our solutions!

Fortunately, Euler's formula $\large e^{it}=\cos(t)+i\sin(t)$ can help us. Through this formula along with the principle of superposition, we are able to arrive at a *real* general solution:

$$\large y(t) = c_1e^{\alpha t}\cos(\beta t)+c_2e^{\alpha t}\sin(\beta t)$$

Here's a video showing an example of this complex root case:

And here are some plots of what these solutions can look like:

These are oscillating solutions. They can be purely oscillatory (if the real part $\large \alpha=0$), they can be growing oscillations (if $\large \alpha>0$), or decaying oscillations (if $\large \alpha <0$).


# Section Outcomes

I can:
* Solve 2nd order, linear, homogeneous, constant coefficient DEs or IVPs.
* Visaulize plots of the solutions.
