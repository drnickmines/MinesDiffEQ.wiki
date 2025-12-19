Today, we learn the Integratinf Factor Method, a method that works for _any linear_ DE. The form for a first order, linear DE is:

$$\large y'+p(t)y=q(t)$$

>[!WARNING]
This method only works if we start _exactly_ in the general form shown above. If the coefficient of $\large y'$ is not 1, we must make it 1!

At the heart of the method is the definition of a function we call an <ins>integrating factor</ins>. Using the $\large p(t)$ from the DE listed above, the integrating factor is defined as:

$$\large \displaystyle \mu(t) = e^{\int p(t)dt}$$

The method involves various integrals and relies on the following product rule from calculus:

$$\large \displaystyle \left( y(t)e^{\int p(t)dt}\right)'=y'(t)e^{\int p(t)dt}+y(t)p(t)e^{\int p(t)dt}$$

The best way to learn this method is to see it! Here's a video example:

The steps are:

1. Make sure the DE is in the right form!
2. Form the integrating factor $\large \mu(t)=e^{\int p(t) dt}$
3. Multiply the entire DE by the integrating factor.
4. Integrate both sides. Because of the product rule above, the left hand side will be $\large \left( y(t)e^{\int p(t)dt}\right)$ after integrating both sides. 
5. Solve for $\large y(t)$

Here's another example:

>[!NOTE]
* This is for _linear_ first order DEs only
* Remember to make the coefficient of $\large y'$ a 1
* We often end up using exponent/log rules in the integrating factor

The exponent/log rules that come in handy are shown below:
* $\large e^{\ln(t)}=t$
* $\large e^{t+\ln(t)}=e^te^{\ln(t)}=te^t$
* $\large e^{-2\ln(t)}=e^{\ln(t^{-2})}=\frac{1}{t^2}$