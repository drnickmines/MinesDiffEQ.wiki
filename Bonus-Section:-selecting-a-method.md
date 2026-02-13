We have learned four methods for solving first order DEs:

* Separation of variables
* Integrating factors
* Method of undetermined coefficients (MUC)
* Bernoulli transformation

This page is dedicated to helping us decide which technique to use. Here is our decision flowchart:

<p align="center">
  <img src="https://github.com/user-attachments/assets/fffdc04d-346b-4814-9c3e-463993809fc4" 
       alt="Flow Chart" 
       width="2000">
</p>

The flow chart may look intimidating...in reality, with enough practice (the practice from in class problems, HW, and some test prep should be sufficient) this will be internalized and automatic.

>[!NOTE]
> We could create a flow chart with many more branches if we add "Is it separable?" all over the place. As you can see, separation of variables is something of a wildcard; it can be used on any separable DE (any DE that can be written $\large F(y)dy=G(t)dt$).

# Multiple Options

There are various boxes in the flow chart that suggest multiple possible approaches. This is true, and it's generally just a matter of preference in these cases. In general, we suggest the following:

* Separation of variables on linear problems is usually not too bad (usually involves natural logs).
* MUC vs Integrating Factors is really just a matter of preference for most problems. But on this problem (which is not separable) we strongly recommend MUC: $$\large y'+2y=\cos(3t)$$. If we use integrating factors, we'll end up needing to compute $\large \int e^{-2t}\cos(3t)dt$, which requires integration by parts twice and a trickly bit of logic. If we use MUC, it's pretty straightforward.
* If a HW or exam DE just can't be made to fit the $\large y'+p(t)y=q(t)y^n$ or $\large y'+p(t)y=q(t)$ forms, it is probably separable, and we should work towards separating the variables.

# Tank Mixing

Our tank mixing problems all take one of two forms:

* If the fluid flow rate into the tank equals the fluid flow rate out, our tank DE will have a form like this, which is very approachable with MUC:

$$\large A'(t) = 6-\frac{2A}{75}$$

* If the fluid flow rate into the rank is not equal to the flow rate out (the volume in the tank is either increasing or decreasing), our tank DE will have a form like this:

$$\large A'(t) = 6-\frac{3A}{150-2t}$$

The second scenario can only be done with integrating factors since we don't have a constant coefficient on the $\large A(t)$!

# Quiz

For each DE, list the techniques we could use:

* $\large y'+2y=xe^{-2x}$

<details>
  <summary>Click to see the answer</summary>


<p>&nbsp;</p>

>Here, we have a linear DE. We can't separate the variables, so we can either use integrating factors or MUC (it is constant coefficient - the 2 on the y).

<p>&nbsp;</p>
</details>

* $\large  y'+t^2y-3y=0$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>Here, we have a linear DE. If we factor the $\large y$ out of the second two terms, we see that we can separate the variables. So we can use separation of variables or integrating factors (but not MUC since it's not constant coefficient on the $\large y$). 

<p>&nbsp;</p>
</details>

* $\large y'=y(t+y)$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>Here, we have a nonlinear DE (we have a $\large y^2$ in there). We can't separate the variables, so it must be Bernoulli. We can move things around to get it into the right form for Bernoulli.

<p>&nbsp;</p>
</details>

* $\large y' = \frac{3x^2}{y^2+x^3y^2}$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>This looks like separation of variables all the way. Factor the $\large y^2$ out in the denominator, and it works.

<p>&nbsp;</p>
</details>

* $\large ty'+y^3=y$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>This is nonlinear (the $\large y^3$). It is separable, so we could use separation of variables. We could also get it into the right form for Bernoulli. So we can choose.

<p>&nbsp;</p>
</details>

* $\large 4y'+t^2y=\sqrt{y}$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>Nonlinear (the $\large \sqrt{y}$). Just divide through by 4, and it's ready for Bernoulli. 

<p>&nbsp;</p>
</details>

* $\large (x^2+1)y'+3xy=6x$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>This is linear, not constant coefficient. We can use integrating factors. Or, we could move the $\large 3xy$ to the other side, factor ouf the x, and separate the variables. 

<p>&nbsp;</p>
</details>

# Section Outcomes

I can:
* Choose an appropriate solution technique for first order DEs.