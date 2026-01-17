Today, we learn the Integratinf Factor Method, a method that works for _any linear_ DE. The form for a first order, linear DE is:

$$\large y'+p(t)y=q(t)$$

>[!WARNING]
This method only works if we start _exactly_ in the general form shown above. If the coefficient of $\large y'$ is not 1, we must make it 1!

At the heart of the method is the definition of a function we call an <ins>integrating factor</ins>. Using the $\large p(t)$ from the DE listed above, the integrating factor is defined as:

$$\large \displaystyle \mu(t) = e^{\int p(t)dt}$$

The method involves various integrals and relies on the following product rule from calculus:

$$\large \displaystyle \left( y(t)e^{\int p(t)dt}\right)'=y'(t)e^{\int p(t)dt}+y(t)p(t)e^{\int p(t)dt}$$

The best way to learn this method is to see it! Here's a video example:

<div align="center">
      <a href="https://youtu.be/mN8Y-4mUGDs">
     <img 
      src="https://img.youtube.com/vi/mN8Y-4mUGDs/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

The steps are:

1. Make sure the DE is in the right form!
2. Form the integrating factor $\large \mu(t)=e^{\int p(t) dt}$.
3. Multiply the entire DE by the integrating factor.
4. Integrate both sides. Because of the product rule above, the left hand side will be $\large y(t)\mu(t)$ after integrating both sides. Remember a $\large +C$ constant of integration on the integral on the right hand side.
5. Solve for $\large y(t)$.
6. Plug in the IC to find $\large C$ (if we have an IVP).

>[!NOTE]
>* This is for _linear_ first order DEs only.
>* Remember to make the coefficient of $\large y'$ a 1.
>* Remember the constant of integration on the right hand side integral.
>* We often end up using exponent/log rules in the integrating factor.

The exponent/log rules that come in handy are shown below:
* $\large e^{\ln(t)}=t$
* $\large e^{t+\ln(t)}=e^te^{\ln(t)}=te^t$
* $\large e^{-2\ln(t)}=e^{\ln(t^{-2})}=\frac{1}{t^2}$

# Method Selection

We have two methods so far:

* Separation of variables for separable equations
* Integrating factor method for linear equations
* Some equations are both separable and linear (for example, $\large y'=3-4y$). For these, we can pick either approach.

# Section Outcomes

I can:
* Solve linear DEs using the integrating factor method
