We learned the method of undetermined coefficients for first order DEs [earlier this semester](https://github.com/drnickmines/MinesDiffEQ/wiki/Bonus-Section:-The-Method-of-Undetermined-Coefficients-(MUC)). We can also use this method for second order, linear, constant coefficient, nonhomogeneous, differential equations. 

We have good and bad news:

* Good news: The method is the same! 
* Bad news: it's messier with second derivatives involved.

# MUC

As a reminder, we are looking for the solution of DEs like $\large ay''+by'+cy=f(t)$. The general solution will always be:

$$\large y(t) = y_h(t)+y_p(t)$$

* $\large y_h(t)$ is the solution of the corresponding homogeneous equation $\large ay''+by'+cy=0$. We find this using the approach of [Section 4.3](https://github.com/drnickmines/MinesDiffEQ/wiki/Section-4.3,-Part-1.-Real-solutions-of-2nd-Order-DEs) (the characteristic polynomial method).
* $\large y_p(t)$ is the particular solution we get from MUC.

To get $y_p(t)$, we use the correct form from the table, we plug it into the DE, and we solve for the undetermined coefficients.

|$\large f(t)$|$\large y_p(t)$ form|
|---|---|
|$\large e^{4t}$|$\large Ae^{4t}$|
|$\large \sin(2t)$ or $\large \cos(2t)$|$\large A\sin(2t)+B\cos(2t)$|
|$\large t$|$\large At+B$|
|$\large t^3$|$\large At^3+Bt^2+Ct+D$|
|$\large t^2e^{-t}$|$\large (At^2+Bt+C)e^{-t}$|
|$\large t^2\sin(3t)$|$\large (At^2+Bt+C)\sin(3t)+(Dt^2+Et+F)\cos(3t)$|
|$\large e^{-2t}+\sin(t)$|$\large Ae^{-2t}+B\sin(t)+C\cos(t)$|

Here's an example with a 2nd order DE: 

<div align="center">
      <a href="https://youtu.be/AnAlaMnzBro">
     <img 
      src="https://img.youtube.com/vi/AnAlaMnzBro/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Extra t

Recall that if the $\large y_p(t)$ form is alreay a part of $\large y_h(t)$, we need to add an extra $\large t$ to our $\large y_p(t)$. Here's an example of that:

Here are a few scenarios that outline where the extra $\large t$ will go:

* For $\large y''+3y'+2y=3e^{-2t}$, we have $\large y_h(t)=c_1e^{-t}+c_2e^{-2t}$. What should we use for $\large y_p(t)$?

<details>
  <summary>Click to see the answer</summary>


<p>&nbsp;</p>

> The table suggests we use $\large y_p(t)=Ae^{-2t}$, but this is already a part of the homogeneous solution! So we use $\large y_p(t)=Ate^{-2t}$ instead.

<p>&nbsp;</p>
</details>

* For $\large y''+4y=2\cos(2t)$, we have $\large y_h(t)=c_1\cos(2t)+c_2\sin(2t)$. What should we use for $\large y_p(t)$?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

> The table suggests we use $\large y_p(t) = A\cos(2t)+B\sin(2t)$, but this is already a part of the homogeneous solution! So we use $\large y_p(t) = At\cos(2t)+Bt\sin(2t)$. This problem stinks because the derivatives all require product rules, so you end up with a ton of terms to keep track of.

<p>&nbsp;</p>
</details>

* For $\large y''-6y'+9y=e^{3t}$, we have $\large y_h(t)=c_1e^{3t}+c_2te^{3t}$. What should we use for $\large y_p(t)$?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

> The table suggests $\large y_p(t)=Ae^{3t}$, but that is already part of the homogeneous solution. So we want to use an extra t: $\large y_p(t)=Ate^{3t}$. But wait! This is also already part of the homogeneous solution! So we use $\large y_p(t) = At^2e^{3t}$. Crazy.

<p>&nbsp;</p>
</details>


# Section Outcomes

I can:
* Solve 2nd order, linear, nonhomogeneous, constant coefficient DEs or IVPs using MUC.
