
Today, we will see one big definition and one big theorem.

# Initial Value Problems

We saw in Section 1.1 that DEs typically have infinitely many solutions. Here's a plot showing many of the infinitely many solutions that make up the general solution of $\large 2y'+ty=2$:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/464c2eab-a467-4bbb-a9ec-7c20f0dac730" alt="genSol" width="400">
</div>

How can we know which solution is the solution we care about? Notice that in the plot above, no one solution crosses over another. If we pick any $\large (x,y)$ point, there is only one solution that passes through that point. This fact motivates the following definition:

> **An <ins>Initial Value Problem</ins> (IVP)** consists of two things:
>
> 1. A differential equation  
> 2. A point $\large (t_0, y_0)$ the solution must pass through, called an  
>    <ins>initial condition</ins> (IC)
>
> A solution of an IVP is a function that (1) satisfies the differential equation and (2) goes through the given point.

Here are a few examples of IVPs:

* $\large y'=-3y+\cos(x)$ with $\large y(0)=1$ (so, we seek a function that passes through the point (0,1))
* $\large \frac{dy}{dt}+y=0$ with $\large y(3)=10$ (note: the IC doesn't have to be for $\large t=0$, despite the word "initial")
* $\large y''+3y'+4y=7$ with $\large y(0)=1$ and $\large y'(0)=3$ (note: a second order DE requires two ICs!)

Typically, a DE has infinitely many solutions, and an IVP typically has just one (the one member of the general solution that passes through the given point).

The following video shows how to use ICs to find, from the general solution, the one solution of an IVP:

<div align="center">
      <a href="https://youtu.be/z4V0YNm8qeA">
     <img 
      src="https://img.youtube.com/vi/z4V0YNm8qeA/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Existence/Uniqueness

Please watch this short video about why we care about theory in DiffEQ:

<div align="center">
      <a href="https://youtu.be/Ou5ek3-b6lg">
     <img 
      src="https://img.youtube.com/vi/Ou5ek3-b6lg/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

With IVPs, we want to know that solutions exist before we go searching for them. That is, we care about <ins>existence</ins> of a solution. We also want to know, if we have a solution, that it is the only solution. This is called <ins>uniqueness</ins>. 

Now, consider this example: $\large y'=t\sqrt{y}$ with $\large y(0)=0$. It is true (verify this!) that both $\large y(t) = \frac{t^4}{16}$ and $\large y(t)=0$ are solutions of this IVP (that is, they satisfy both the DE and the IC). 

We said that IVPs typically have just one solution, but here's an IVP with at least two! We have existence but not uniqueness! Turns out, we are only guaranteed existence and uniqueness under certain conditions.

## Existence/Uniqueness Theorem for First Order IVPs
The existence/uniqueness theorem:

>The setting: we have a first order IVP:
>* $\large y'=f(t,y)$
>* $\large y(t_0)=y_0$
>
>Conditions: The right hand side $\large f(t,y)$ and its partial derivative $\large\frac{\partial f}{\partial y}(t,y)$ are both continuous at $\large (t_0,y_0)$
>
>Conclusion: The IVP has (existence) a unique solution (uniqueness) on some time interval containing $\large t_0$. 

>[!NOTE]
>1. If one of the conditions is not met, say $\large f(t,y)$ is not continuous at $\large (t_0,y_0)$, there still may be a unique solution; it just isn't guaranteed by the theorem. 
>2. The conditions involve $\large f(t,y)$, the right hand side of the DE. That is the function we check. 
>3. $\large \frac{\partial f}{\partial y}$ is called the partial derivative of $\large f$ with respect to $\large y$. It is found by pretending $\large t$ is a constant and by taking a derivative with respect to $\large y$. This is the only part of Calc III in this course.

The following video shows how to use this theorem.

<div align="center">
      <a href="https://youtu.be/40NUkfJfVDo">
     <img 
      src="https://img.youtube.com/vi/40NUkfJfVDo/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Section Outcomes

I can:
* Find the solution of an IVP given the general solution of the DE and the ICs.
* Use the existence/uniqueness theorem to determine whether an IVP is guaranteed to have a unique solution.

