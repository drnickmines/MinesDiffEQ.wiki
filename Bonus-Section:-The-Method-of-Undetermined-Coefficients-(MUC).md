In this section, we will see a second approach for certain linear DEs. Why a second approach?

1. It can be easier on certain problems
2. We'll see the method again when we get to 2nd order DEs later this semester.

The method is called the <ins>Method of Undetermined Coefficients</ins> or <ins>MUC</ins>. We can use it on equations of the form:

$$\large y'+ay=f(t)$$

>[!NOTE]
>* The coefficient of the $\large y$ must be a _constant_, which is not true for linear DEs in general. 
>* The right hand side $\large f(t)$ must be an exponential function, a sine or cosine function, a polynomial, or some combination of those functions. 
>* It is once again important that we start _exactly_ in this form (so we may need to divide to make the coefficient of $\large y'$ a one).

The method breaks the general solution up into two parts: $\large y(t) = y_h(t)+y_p(t)$. 

* $\large y_h(t)$ is called the <ins>homogeneous solution</ins>, and it is the general solution of $\large y'+ay=0$. **It is always** $\large \mathbf{y_h(t) = Ce^{-at}}$. 
* $\large y_p(t)$ is called the <ins>particular solution</ins>, and MUC is a technique for finding it.

In the video, we see how to use MUC to solve: $\large 2y'+6y=e^{-t}$:

<div align="center">
      <a href="https://youtu.be/Og050CS3aGg">
     <img 
      src="https://img.youtube.com/vi/Og050CS3aGg/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

We see from the video that the processes is fairly formulaic, but we do need to know the form to use for $\large y_p(t)$. This table includes examples to cover the possibilities we may encounter:

|$`\large f(t)`$|$\large y_p(t)$ form|
|---|---|
|$\large e^{4t}$|$\large Ae^{4t}$|
|$\large \sin(2t)$ or $\large \cos(2t)$|$\large A\sin(2t)+B\cos(2t)$|
|$\large t$|$\large At+B$|
|$\large t^3$|$\large At^3+Bt^2+Ct+D$|
|$\large t^2e^{-t}$|$\large (At^2+Bt+C)e^{-t}$|
|$\large t^2\sin(3t)$|$\large (At^2+Bt+C)\sin(3t)+(Dt^2+Et+F)\cos(3t)$|
|$\large e^{-2t}+\sin(t)$|$\large Ae^{-2t}+B\sin(t)+C\cos(t)$|

# The exception

>[!WARNING]
> There is one situation where the $\large y_p(t)$ form from the table is incorrect. If the form for $\large y_p(t)$ is already taken by $\large y_h(t)$, the $\large y_p(t)$ won't work! In this case, we need to add an extra $\large t$ to the $\large y_p(t)$ form, and then it will work out just fine.

Here's an example of when and how we use the "extra t":

<div align="center">
      <a href="https://youtu.be/aGA0DZ87htM">
     <img 
      src="https://img.youtube.com/vi/aGA0DZ87htM/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Method Selection

We have seen all four of the methods we will learn:

* Separation of variables for separable equations.
* Integrating factor method for linear equations.
* MUC for *constant coefficient*, linear equations.
* Some equations are both separable and linear (for example, $\large y'=3-4y$). For these, we can pick either approach.
* Some equations can be done with both integrating factors and MUC. For these, we can pick either approach. We recommend MUC because there's no integration involved. Remember: **MUC only works if we have a constant coefficient equation.**

# Section Outcomes

I can:
* Solve appropriate linear equations with MUC.
* Know the proper form for $\large y_p(t)$, including cases where we need the extra t.
* Select an appropriate solution technique for a given DE.
