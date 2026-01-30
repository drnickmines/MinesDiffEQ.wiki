In this section, we focus on general solutions of 2nd order, linear, homogeneous, constant coefficient DEs:

$$\large ay''+by'+cy=0$$

The solutions are found by inspection. This ends up being one of the nicer solution techniques of the semester, and we can derive it here with just a bit or work. 

# Identify the right type of function to try as a solution

Think it through for a moment. Why can't we have a power or polynomial $\large y(t)=t^n$ as a solution?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

>If we take a derivative of a power function, we get a function with one power lower. So $\large y''$, $\large y'$, and $\large y$ will all be functions of different powers. We can't combine these (no like terms!), so they can't add up to 0!

<p>&nbsp;</p>
</details>

Think again. Why won't a sine function $\large y(t)=\sin(t)$ work?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

>With derivatives $\large y''$, $\large y'$, and $\large y$, we'll have two cosines and one sine. We can't add those together to get 0!

<p>&nbsp;</p>
</details>

Think one more time (thinking makes my head hurt!). What common function might work? 

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

>An exponential function remains the same (up to a constant) when we take derivatives of it, so if we have $\large y(t) = e^{rt}$, the derivatives $\large y''$, $\large y'$, and $\large y$ will all still contain $\large e^{rt}$. The common terms can be combined, and maybe they can add up to 0!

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
&\Rightarrow ar^2e^{rt}+bre^{rt}+ce^{rt}=0\\
&\Rightarrow e^{rt}\left(ar^2+br+c\right)=0\\
&\Rightarrow ar^2+br+c=0\\
\end{align}$$

We see that if $\large e^{rt}$ is to be a solution of our DE, $\large r$ must satisfy a quadratic equation (which is called the <ins>characteristic polynomial</ins>) $\large ar^2+br+c=0$. We have our solution!

>[!IMPORTANT]
>Solutions of the second order, linear, homogeneous, constant coefficient DE $\large ay''+by'+cy=0$ are the exponential functions $\large y(t)=e^{rt}$ where $\large r$ is a root of the characteristic polynomial $\large ar^2+br+c=0$. 

# General Solution

Now, we know a general solution requires two linearly independent solutions. Fortunately, a quadratic equation has two roots! The two roots will give us our two linearly independent solutions. There are three cases of roots we can get from a quadratic equation: (1) real, distinct roots, (2) real, repeated roots, and (3) complex conjugate roots. We'll learn how to handle the first two cases today, and we'll do the complex case next time.

# Real, Distinct Roots

If the quadratic $\large ar^2+br+c=0$ has two real, distinct roots $\large r_1$ and $\large r_2$, the general solution of $\large ay''+by'+cy=0$ is

$$\large y(t)=c_1e^{r_1t}+c_2e^{r_2t}$$

Here's a video showing this case:

<div align="center">
      <a href="https://youtu.be/SRjRHs3C-Sc">
     <img 
      src="https://img.youtube.com/vi/7K5375NDgG4/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

And here are some plots showing what these solutions can look like:


<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/02e942a2-47ed-4ec5-b353-c9a067eee157" alt="realDistinctSols" width="400">
<img src="https://github.com/user-attachments/assets/a41d1081-301a-49b5-8b22-2352f4886ab0" alt="realDistinctSols2" width="400">
</div>

We see that these solutions are exponentially growing (if either $\large r_1>0$ or $\large r_2>0$) or decaying (if $\large r < 0$).

# Real, Repeated Roots

If the quadratic $\large ar^2+br+c=0$ has two real, repeated roots $\large r_1=r_2=r$, we have only one solution. We still need a second, linearly independent solution. Turns out, a simple extra $\large t$ always does the trick (you can see this from a technique called *reduction of order* which we are not studying this semester, but it is Section 4.2 in the textbook). The general solution of $\large ay''+by'+cy=0$ is

$$\large y(t)=c_1e^{rt}+c_2te^{rt}$$

Here's a video showing this case:

<div align="center">
      <a href="https://youtu.be/1_iNNKFLm4Y">
     <img 
      src="https://img.youtube.com/vi/1_iNNKFLm4Y/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

And here are some plots showing what these solutions can look like:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/8f5e595f-965d-4a77-9d3a-4717d0db08a2" alt="realRepeatedSols" width="400">
<img src="https://github.com/user-attachments/assets/ff7cbae4-f23b-486a-b0c6-ba242cfa0e17" alt="realRepeatedSols2" width="400">
</div>

We see that these solutions are exponentially growing (if $\large r>0$) or decaying (if $\large r < 0$).

>[!NOTE]
>This technique requires finding the roots of quadratic polynomials, which is reviewed here: [Real and Complex Roots](https://github.com/drnickmines/MinesDiffEQ/wiki/Real-and-Complex-Roots)

# Section Outcomes

I can:
* Solve 2nd order, linear, homogeneous, constant coefficient DEs or IVPs.
* Visaulize plots of the solutions.
