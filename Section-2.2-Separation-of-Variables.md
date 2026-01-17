Now that we've seen the theory and some models for first order DEs, it's time to start learning how we can solve them! Remember, when we find a solutions of a DE, we are essentially "undoing" a derivative. So, it shouldn't surprise you to hear that many solution techniques involve integrals.

Our first technique is called separation of variables. It's a really simple idea, but sometimes the algebra and calculus is tricky! The steps are

1. Pretend $\large \frac{dy}{dt}$ is a fraction (it's not; it's a function!)
2. Put all the $\large y$'s on one side (including the $\large dy$) and all the $\large t$'s on the other side (including the $\large dt$).
3. Integrate both sides. 

Here's an example:

<div align="center">
      <a href="https://youtu.be/mCZ549Gz0Ec">
     <img 
      src="https://img.youtube.com/vi/mCZ549Gz0Ec/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

>[!NOTE]
>* This can work on any DE, linear or nonlinear, that is separable.
>* Not every 1st order DE is separable!
>* Sometimes, we can solve for $\large y(t)$ in the end. Sometimes we can't. If we can't, we leave the solution as an _implicit solution_.
>* Don't forget the constant of integration $\large C$
>* If, while doing algebra, we get $\large 2C$ or $\large e^C$ or $\large \frac{C}{4}$ or some other combination of constants, we just relabel that new combination as $\large C$, a new constant.

Here's an example of a DE that is not separable: $\large y'+2yt+3=t$. Go ahead, try to completely separate the $\large y$'s and $\large t$'s. You can't do it! 

# Section Outcomes

I can:
* Recognize when a DE is separable.
* Solve DEs or IVPs using separation of variables (we will be expected to do integrals involving substitution, integration by parts, and partial fraction decompositions).
