
Way back in [Section 2.1](https://github.com/drnickmines/MinesDiffEQ/wiki/Section-2.1-Solutions-without-Solutions), we learned about autonomous DEs. These are DEs where the indepdendent variable (for us, usually $\large t$) does not appear explicitly on the right hand side. We learned a set of steps to help us understand the behavior of autonomous DEs:

1. Find the equilibrium solutions
2. Draw a phase line
3. Determine the stability of each equilibrium

We can follow very similar steps for autonomous *systems* of differential equations. We will see Step 1 today, and we will deal with the other two steps in Sections 10.2 and 10.3. 

# Autonomous Systems

The linear systems we worked with in Chapter 8, such as

$$\large \begin{align}
x'(t) & = 3x(t)-y(t)\\
x'(t) & = -2x(t)+5y(t)\\
\end{align}
$$

Are autonomous (no explicit $\large t$ in the RHS). But we can solve these completely with the techniques of Chapter 8. It's the nonlinear autonomous systems we want to focus on now, such as the following:

$$\large \begin{align}
x'(t) & = y(t)\left(3x(t)-1\right)\\
x'(t) & = -2x(t)\left(x(t)+5y(t)\right)\\
\end{align}
$$

Typically, there is no method to solve a nonlinear autonomous system! 