This is just a quick reminder of the log/exponent rules that will come up regularly this semester. 

# The Exponent Rules

* $\large e^0=1$
* $\large e^{-x}=\frac{1}{e^x}$
* $\large e^{x+y}=e^xe^y$
* $\large e^{x-y}= e^xe^{-y}=\frac{e^x}{e^y}$
* $\large \left(e^x\right)^y = e^{xy}$

#  The Log Rules

* $\large \ln(1)=0$
* $\large \ln(x)+\ln(y)=\ln(xy)$
* $\large \ln(x)-\ln(y)=\ln\left(\frac{x}{y}\right)$
* $\large y\ln(x) = \ln(x^y)$
* $\large e^{\ln(x)}=x$

# Some examples

We will encounter problems like the following this semester:

* Solve the following equation for $\large x$: $\large \ln(x)-\ln(x+1)=2$.

<details>
  <summary><strong>Click to see the solution</strong></summary>

  <p>&nbsp;</p>

  <strong>Step 1: Combine the logarithms</strong>  
  <p>
  Using the log rule, we write
  </p>

  $$
  \ln\!\left(\frac{x}{x+1}\right)=2
  $$

  <p>&nbsp;</p>

  <strong>Step 2: Exponentiate both sides</strong>  
  <p>
  To eliminate the logarithm, exponentiate:
  </p>

  $$
  e^{\ln\left(\frac{x}{x+1}\right)}=\frac{x}{x+1}=e^2
  $$

  <p>&nbsp;</p>

  <strong>Step 3: Clear the denominator</strong>  
  <p>
  Multiply both sides by <em>(x+1)</em> and distribute:
  </p>

  $$
  x = e^2(x+1) = xe^2 + e^2
  $$

  <p>&nbsp;</p>

  <strong>Step 4: Solve for <em>x</em></strong>  
  <p>
  Move all <em>x</em>-terms to one side, factor, and divide:
  </p>

  $$
  x - xe^2 = e^2
  $$

  $$
  x(1 - e^2) = e^2
  $$

  $$
  x = \frac{e^2}{1 - e^2}
  $$

  <p>&nbsp;</p>
</details>


<details>

<summary>Click to see solution</summary>

We first combine the two log terms on the left with our log rule: $\large \ln\left(\frac{x}{x+1}\right)=2$.

Next, we exponentiate both sides of the equation to get rid of the log: $\large e^{\ln\left(\frac{x}{x+1}\right)}=\frac{x}{x+1}=e^2$.

Now, we multiply through by $\large (x+1)$ and distribute: $\large x=e^2(x+1)=xe^2+e^2$.

Finally, move all the $\large x's$ to the left, factor, and divide to solve: $\large x-xe^2=e^2\Rightarrow x(1-e^2)=e^2\Rightarrow x = \frac{e^2}{1-e^2}$

</details>

* Simplify $\large e^{2\ln(x)}$
