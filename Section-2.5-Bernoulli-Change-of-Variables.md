There are many approaches to DEs that are based on a change of variables. As an example of this type of approach, we will learn about one specific instance of it. The Bernoulli change of variables can be used on any DE of the form:

$$\large y'+p(t)y=q(t)y^n$$

where $\large n$ is something other than 0 or 1. As you can see, this is a nonlinear DE. 

>[!TIP]
>For this technique, the DE must be in the exact form shown above. You may need to divide through by something or rearrange some terms to get it into this form.

Jacob Bernoulli, one of many famous Bernoulli's in science and mathematics,

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/98a25f58-30d2-452d-a2c3-cca1d1139cf3" alt="bernoulli" width="300">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Jakob_Bernoulli.jpeg</sub></sub>
</div>

found that the change of variables $\displaystyle\large u(t) = y(t)^{1-n}$ will allow us to solve any DE of the above form. Our aim is to replace all the $\large y's$ with $\large  u's$. The chain rule is our key to make this work:

$$\large \displaystyle u'(t) = (1-n)y(t)^{-n}y'(t)=\frac{(1-n)y'(t)}{y(t)^{n}}\Longrightarrow y'(t) = \frac{u'(t)y(t)^n}{1-n}$$

With that calculation, we will be able to replace all $\large y(t)$ and $\large y'(t)$ pieces in the DE with $\large u(t)$ and $\large u'(t)$. We will end up with the following linear DE in $\large u(t)$:

> [!IMPORTANT]
> 
> $$\large u'(t) + p(t)(1-n)u(t) = q(t)$$


Since this is a linear DE, we can now use the method of integrating factors (or possibly the method of undetermined coefficients) to solve for $\large u(t)$. As a final step, we write the solution in terms of $\large y(t)$, the original dependent variable.

In the following video, we solve the Bearnoulli equation $\large xy'+4y=x^4y^2$:

Let's do another! Here, we'll solve $\large y'=5y+e^{-2x}y^{-2}$ with $\large y(0)=2$:

>[!NOTE]
> This works even if $\large n$ is a fraction!

# Section Outcomes

I can:
* Recognize when a DE is in the Bernoulli form.
* Perform a change of variables to transform a Bernoulli DE to a linear DE. 
* Solve a Bernoulli DE (or IVP).