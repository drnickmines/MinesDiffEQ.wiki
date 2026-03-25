
Way back in [Section 2.1](https://github.com/drnickmines/MinesDiffEQ/wiki/Section-2.1-Solutions-without-Solutions), we learned about autonomous DEs. These are DEs where the indepdendent variable (for us, usually $\large t$) does not appear explicitly on the right hand side. We learned a set of steps to help us understand the behavior of autonomous DEs:

1. Find the equilibrium solutions
2. Draw a phase line
3. Determine the stability of each equilibrium

We can follow very similar steps for autonomous *systems* of differential equations. We will see Step 1 today, and we will deal with the other two steps in Sections 10.2 and 10.3. 

# Autonomous Systems

The linear systems we worked with in Chapter 8, such as

$$\large \begin{align}
x'(t) & = 3x(t)-y(t)\\
y'(t) & = -2x(t)+5y(t)\\
\end{align}
$$

Are autonomous (no explicit $\large t$ in the RHS). But we can solve these completely with the techniques of Chapter 8. It's the nonlinear autonomous systems we want to focus on now, such as the following:

$$\large \begin{align}
x'(t) & = y(t)\left(3x(t)-1\right)\\
y'(t) & = -2x(t)\left(x(t)+5y(t)\right)\\
\end{align}
$$

Typically, there is no method to solve a nonlinear autonomous system! Over the next few sections, we'll learn how to find and classify equilibrium solutions for autonomous systems, and this will allow us to understand the behavior of solutions even without having the solutions.

# Equilibrium Solutions

To find the equilibrium solutions for a nonlinear autonomous system, simply set the right hand sides to 0 and solve for $\large x$ and $\large y$. There will often be multiple solutions (which doesn't happen for linear systems). Here's an example:

<div align="center">
      <a href="https://youtu.be/kq_za6x6n7Y">
     <img 
      src="https://img.youtube.com/vi/kq_za6x6n7Y/0.jpg" 
      alt="Equil. Solutions" 
      style="width:100%;">
      </a>
    </div>

As we see in the video, the process is:

1. Set the right hand side of each equation to 0. We now have two algebraic equations.
2. Pick one of the two algebraic equations to start with (whichever looks more friendly). Factoring whatever we can in the two equations will help.
3. Get all the possibilites from that first equation (and value for $\large x$ or $\large y$ that will make the first equation equal 0). These might be values like $\large x=2$ or $\large  y=0$, or they might be relationships like $\large x=y$.
4. Plug each possibility from the first equation into the second equation, and see what combinations lead to 0 in both equations.

>[!NOTE]
>For a *linear* system, $\left< 0,0\right>$ is always the only equilibrium solution. 

In Sections 10.2 and 10.3, we will see how to classify these equilibrium solutions.

# Section Outcomes

I can:
* Find equilibrium solutions for an autonomous system of DEs.