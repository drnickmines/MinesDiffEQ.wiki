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

  <strong>Step 1: Use a log rule to combine the logarithms:</strong>  
  
  $$\large \displaystyle \ln\left(\frac{x}{x+1}\right)=2$$

  <p>&nbsp;</p>

  <strong>Step 2: Exponentiate both sides to get rid of the log</strong>  
  
  $$\large \displaystyle e^{\ln\left(\frac{x}{x+1}\right)}=\frac{x}{x+1}=e^2$$

  <p>&nbsp;</p>

  <strong>Step 3:Multiply both sides by $\large (x+1)$ and distribute:

  $$\large \displaystyle x = e^2(x+1) = xe^2 + e^2$$

  <p>&nbsp;</p>

  <strong>Step 4:Move all $\large x$-terms to one side, factor, and divide:

  $$\large \displaystyle x - xe^2 = e^2$$

  $$\large \displaystyle \Rightarrow x(1 - e^2) = e^2$$

  $$\large \displaystyle \Rightarrow x = \frac{e^2}{1 - e^2}$$

  <p>&nbsp;</p>
</details>

* Simplify $\large e^{2\ln(x)}$

<details>
  <summary><strong>Click to see the solution</strong></summary>

  <p>&nbsp;</p>

There is a temptation to think the exponential and log cancel each other and to say $\large e^{2\ln(x)}=2x$. This is not correct!

The expoential and log are inverse functions, but the 2 is in the way. We need an exponential of a log, not an expoential of 2 times a log. So we use one of our log rules to put the coefficient on the log inside the log as an exponent:

$$\large e^{2\ln(x)}=e^{\ln(x^2)}$$

Now we have the expoential of a log, and these cancel. Our result is:

$$\large e^{2\ln(x)}=e^{\ln(x^2)}=x^2$$

That expression simplifies nicely to just $\large x^2$.

</details>
