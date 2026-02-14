We now know how to solve normal DEs using Laplace transforms, but we already knew how to do that in Chapter 4! It's time to see what these are really used for.

In various situations, but especially in circuits, we want forcing terms that look like these:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/39b2e4df-43bc-4f41-80a5-191de91b7e9c" alt="stepDelta" width="900">
</div>

We can't deal with this using MUC, but we can do them with Laplace transforms. We will need a few things first.

# Step Functions

Traditionally, we write discontinuous functions in this way: 

$$
\large
f(t) =
\begin{cases}
t & 0 \le t < 2 \\
e^{-2t} & 2 \le t < 3 \\
2 & 3 \le t
\end{cases}
$$


Piecewise functions of this form are not in our Laplace table! To deal with these terms, we need to write the functions in terms of *step functions*:

$$\large U(t-a) = 
\begin{cases} 
0 & 0 \le t < a \\ 
1 & a \le t 
\end{cases}$$

$\large U(t-a)$ is called a <ins>step function</ins> because it steps up at $\large t=a$ (it "turns on" at $\large t=a$). Here's the plot:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/e847b90f-baa5-4d79-af28-f01ce340ec8b" alt="step" width="400">
</div>

We can write any piecewise defined function in terms of step functions. The $\large f(t)$ above can be written as:

$$\large 
\begin{align}
f(t) &= 
\begin{cases}
t & 0 \le t < 2 \\
e^{-2t} & 2 \le t < 3 \\
2 & 3 \le t
\end{cases}\\
&=t - tU(t-2) + e^{-2t}U(t-2) -e^{-2t}U(t-3) + 2U(t-3) \\
\end{align}
$$

>[!TIP]
>We can think of it in this way: initially, $\large f(t)=t$. Then, at time $\large t=2$, we "turn off" the $\large t$ and "turn on" an $\large e^{-2t}$. Then, at time $\large t=3$, we "turn off" the $\large e^{-2t}$ and "turn on" a $\large 2$.

# Laplace Transforms of Step Functions and Delta Functions

This is fun and all, but why do we bother with step functions? We have step functions in our table of Laplace transforms! Specifically, we use the alternate to line #5 (down at the bottom of the table) to find transforms of step functions. 

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|Alternate 5.|$\large U(t-a)y(t)$|$\large\displaystyle e^{-as}\mathcal{L}\lbrace y(t+a) \rbrace$|

Essentially, if there is a step function $\large U(t-a)$, we replace $\large t$ with $\large t+a$ in our function $\large y(t)$ and take the Laplace transform of that result. This can be a bit tricky, so we'll look at a few examples. 

$$\large \displaystyle \mathcal{L}\lbrace U(t-3)\sin(2(t-3))\rbrace = e^{-3s}\mathcal{L}\lbrace \sin(2(t+3-3)) \rbrace=e^{-3s}\mathcal{L}\lbrace \sin(2t) \rbrace =e^{-3s}\frac{2}{s^2+4}$$

>[!TIP]
>We can think of the $\large U(t-3)$ as being transformed to an $\large e^{-3s}$. This isn't strictly how it works - it works through the integral that is the Laplace transform - but it's helpful to think of it this way.

Here's a slightly longer example:

$$ \large \displaystyle 
\begin{align} \mathcal{L}\lbrace U(t-2)(t^2-4t+7)\rbrace &= e^{-2s}\mathcal{L}\lbrace (t+2)^2 - 4(t+2) + 7\rbrace \\
&= e^{-2s}\mathcal{L}\lbrace t^2 + 4t + 4 - 4t - 8 + 7\rbrace \\
&= e^{-2s}\mathcal{L}\lbrace t^2 + 3\rbrace \\
&= e^{-2s}\left(\frac{2!}{s^3} + \frac{3}{s}\right)
\end{align}
$$

# Inverse Transforms

The last step of solving a DE problem with Laplace transforms is the inverse. The Laplace transform of things involving step functions involve $\large e^{-as}$. We'll need to compute inverse Laplace transforms of things involving $\large e^{-as}$. We use line #5 in the table for the inverse transforms:

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|5.|$\large U(t-a)y(t-a)$|$\large\displaystyle e^{-as}Y(s)$|

In the video, we compute the inverse Laplace transform of $\large \displaystyle Y(s)=\frac{e^{-2s}}{s^2+s-2}$:

VIDEO

>[!TIP]
>For an inverse involving an $\large e^{-as}$, turn the $\large e^{-as}$ into a $\large U(t-a)$. Then, take the inverse of the remaining function as we normally would, but replace $\large t$ with $\large (t-a)$ at the end.

# Differential Equations

We now have the tools to solve DEs with step functions in the forcing terms. In the video, we solve $\large y''+4y=U(t-\pi)\sin(t-\pi)$ with $\large y(0)=0$ and $\large y'(0)=0$.

>[!NOTE]
>Let's think about this problem before we jump in...there is no initial position or initial velocity. If this is a mass-spring problem, the mass will start at equilibrium and stay there. But there is a forcing term to make it move. That force "turns on" at time $\large t=\pi$, so we should expect to see something in our solution turn on at $\large t=\pi$.

VIDEO

# Section Outcomes

I can:
* Write a piecewise defined function in terms of step functions $\large U(t-a)$.
* Find Laplace transforms of functions involving step functions.
* Find inverse Laplace transforms for functions involving $\large e^{-as}$
* Solve IVPs with step functions in the the forcing term.

