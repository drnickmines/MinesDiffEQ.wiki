In this section, we focus on general solutions of 2nd order, linear, homogeneous, constant coefficient DEs:

$$\large ay''+by'+cy=0$$

The solutions are found by inspection. This ends up being one of the nicer solution techniques of the semester, and we can derive it here with just a bit or work. 

# Identify the right type of function to try as a solution

Think it through for a moment. Why can't we have a power or polynomial $\large y(t)=t^n$ as a solution?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

If we take a derivative of a power function, we get a function with one power lower. So $\large y''$, $\large y'$, and $\large y$ will all be functions of different powers. We can't combine these (no like terms!), so they can't add up to 0!

<p>&nbsp;</p>
</details>

Think again. Why won't a sine function $\large y(t)=\sin(nt)$ work?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

The derivatives $\large y''$, $\large y'$, and $\large y$ will contain two cosines and one sine. We can't add those together to get 0!

<p>&nbsp;</p>
</details>

Think one more time (thinking makes my head hurt!). What common function might work? 

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

An exponential function remains the same (up to a constant) when we take derivatives of it, so if we have $\large y(t) = e^{rt}$, the derivatives $\large y''$, $\large y'$, and $\large y$ will all still contain $\large e^{rt}$. The common terms can be combined, and maybe they can add up to 0!

<p>&nbsp;</p>
</details>

# Use an exponential to find the solution

Now, that we have our best candidate $\large y(t)=e^{rt}$, we can try it out. Let's plug this function into the DE above to see if it really can work. Start by computing the derivatives:

$$\large \begin{align}
y(t) &= e^{rt}\\
y'(t) &= re^{rt}\\
y''(t) &= r^2e^{rt}\\
\end{align}$$

Let's plug these into the DE:

$$\large \begin{align}
&ay''(t)+by'(t)+cy(t)=0\\
&\Rightarrow ar^2e^{rt}+bre^{rt}+ce{rt}=0\\
&\Rightarrow e^{rt}\left(ar^2+br+c\right)=0\\
&\Rightarrow ar^2+br+c=0\\
\end{align}$$

We see that if $\large e^{rt}$ is to be a solution of our DE, $\large r$ must satisfy a quadratic equation $\large ar^2+br+c=0$. We have our solution!

>[!IMPORTANT]
>Solutions of the second order, linear, homogeneous, constant coefficient DE $\large ay''+by'+cy=0$ are the exponential functions $\large y(t)=e^{rt}$ where $\large r$ is a root of $\large ar^2+br+c=0$. 

# General Solution

Now, we know a general solution requires two linearly independent solutions. Fortunately, a quadratic equation has two roots! The two roots will give us our two linearly independent solutions. There are three cases of roots we can get from a quadratic equation: (1) real, distinct roots, (2) real, repeated roots, and (3) complex conjugate roots. We'll learn how to handle the first two cases today, and we'll do the complex case next time.

# Real, Distinct Roots

# Real, Repeated Roots


