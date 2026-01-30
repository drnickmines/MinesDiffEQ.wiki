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

found that the change of variables $\displaystyle\large u(t) = y(t)^{1-n}$ will allow us to solve any DE of the above form. Our aim is to replace all the $\large y(t)$ and $\large y'(t)$ teams with $\large  u(t)$ and $\large u'(t)$ terms. The chain rule is our key to make this work; we take the derivative of $\large u(t)=y(t)^{1-n}$ using the power rule for the outside function (the $\large y(t)$ is our "inside function" for the chain rule). 

$$\large \displaystyle u'(t) = (1-n)y(t)^{-n}y'(t)$$

We can rearrange this to solve for $\large y'(t)$:

$$\large y'(t) = \frac{u'(t)y(t)^n}{1-n}$$

With that calculation, we will be able to replace all $\large y(t)$ and $\large y'(t)$ pieces in the DE with $\large u(t)$ and $\large u'(t)$. Follow these steps:

>1. Replace the $\large y'(t)$ using our chain rule result above: $\large \displaystyle y'(t) = \frac{u'(t)y(t)^n}{1-n}$.
>2. Isolate the $\large u'(t)$ by multiplying through by $\large (1-n)$ and dividing through by $\large y(t)^n$.
>3. The middle term will have a $\large y(t)^{1-n}$. Replace this with $\large u(t)$ according to the definition of $\large u(t)$. 

The result is the following linear DE in $\large u(t)$:

> [!IMPORTANT]
> 
> $$\large u'(t) + p(t)(1-n)u(t) = q(t)$$


Since this is a linear DE, we can now use the method of integrating factors (or possibly the method of undetermined coefficients if we have constant coefficients in our DE) to solve for $\large u(t)$. As a final step, we write the solution in terms of $\large y(t)$, the original dependent variable.

In the following video, we solve the Bearnoulli equation $\large xy'+4y=x^4y^2$ (these are long problems, and this video is the longest of the semester so far at 7 minutes):

<div align="center">
      <a href="https://youtu.be/25UYXSmIvOE">
     <img 
      src="https://img.youtube.com/vi/25UYXSmIvOE/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

>[!NOTE]
> This works even if $\large n$ is a fraction!

# Method Selection

We have seen all four of the methods we will learn:

* Separation of variables for separable equations.
* Integrating factor method for linear equations.
* MUC for constant coefficient, linear equations.
* Bernoulli for any nonlinear equation of the form $\large y''+p(t)y'=q(t)y^n$ where $\large n$ is not 0 or 1.
* Some equations are both separable and linear (for example, $\large y'=3-4y$). For these, we can pick either approach.
* Some equations can be done with both integrating factors and MUC. For these, we can pick either approach. We recommend MUC because there's no integration involved. Remember: **MUC only works if we have a constant coefficient equation.**
* Some equations can be done with both separation of variables and Bernoulli. For these, we can pick either approach. We recommend Bernoulli because we think it's usually a bit easier on these problems. 


# Section Outcomes

I can:
* Recognize when a DE is in the Bernoulli form.
* Perform a change of variables to transform a Bernoulli DE to a linear DE. 
* Solve a Bernoulli DE (or IVP).
* Choose a correct solution technique for a given DE.