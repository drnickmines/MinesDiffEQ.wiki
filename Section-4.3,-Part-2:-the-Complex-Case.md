We've seen that solutions of 2nd order, linear, homogeneous, constant coefficient DEs:

$$\large ay''+by'+cy=0$$

depend on the roots of the quadratic $\large ar^2+br+c=0$. We look at the two cases where the roots are real. Let's get that third case - the complex numbers case - taken care of!

>[!NOTE]
>There is a brief review of complex numbers here: [Complex Numbers](https://github.com/drnickmines/MinesDiffEQ/wiki/Complex-Numbers).

# Complex Conjugate Roots

The quadtratic equation is:

$$\large \displaystyle r_{1,2}=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$$

If $\large b^2-4ac<0$, we will have complex conjugate roots of the form $\large \alpha\pm \beta i$. Following our pattern, we get a general solution $\large y(t) = c_1e^{(\alpha+\beta i)t}+c_2e^{(\alpha-\beta i)t}$. This works mathematically, but it's not a great solution for us. We started with real numbers, and we will be modeling real scenarios, we do not want complex numbers in our solutions!

Fortunately, Euler's formula $\large e^{it}=\cos(t)+i\sin(t)$ can help us. Through this formula along with the principle of superposition, we are able to take the complex solution above arrive at a *real* general solution:

$$\large y(t) = c_1e^{\alpha t}\cos(\beta t)+c_2e^{\alpha t}\sin(\beta t)$$

Here's a video showing an example of this complex root case:

<div align="center">
      <a href="https://youtu.be/ek8fTTshptg">
     <img 
      src="https://img.youtube.com/vi/ek8fTTshptg/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

And here are some plots of what these solutions can look like:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7d4ac0e9-8a5a-432e-af16-23a37111631a" alt="Oscillation" width="275">
<img src="https://github.com/user-attachments/assets/6a49e3fd-9cac-422e-8217-35fa384acd82" alt="growingOscillation" width="275">
<img src="https://github.com/user-attachments/assets/d27db31e-69be-42d1-8da9-80ef734b6ddd" alt="decayingOscillation" width="275">
</div>

These are oscillating solutions. They can be purely oscillatory (if the real part $\large \alpha=0$), they can be exponentially growing oscillations (if $\large \alpha>0$), or exponentially decaying oscillations (if $\large \alpha <0$).


# Section Outcomes

I can:
* Solve 2nd order, linear, homogeneous, constant coefficient DEs or IVPs.
* Visaulize plots of the solutions.
