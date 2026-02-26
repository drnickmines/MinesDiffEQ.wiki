For first order DEs, we first learned a bit of theory (Chapter 1), followed by solution techniques (Chapter 2), and we ended with applications (Chapter 3). We will follow the same pattern for second order DEs.

Second order DEs are common in science and engineering because Newton's Second Law, $\large F = mx''(t)$, is a second order DE. So any situation involving forces and dynamics is modeled using 2nd order DEs.

We will focus only on 2nd order DEs, but everything we do in Chapters 4 and 7 extends naturally to 3rd, 4th, etc. order DEs.

# Second Order, Linear, Constant Coefficient DEs

The equations we will focus on have this form:

$$\large ay''+by'+cy=f(t)$$

These are second order and linear. They are also <ins>constant coefficient</ins> equations, meaning the coefficients of $\large y''$,  $\large y'$, and $\large  y$ are just constants rather than functions of $\large t$.

If the right hand side is nonzero, as in the equation $\large \displaystyle \frac{d^2y}{dx^2}-2\frac{dy}{dx}+3y=4\sin(2t)$, we call the equation <ins>nonhomogeneous</ins>. The corresponding <ins>homogeneous</ins> equation is the same equation with the right hand side set to 0: $\large \displaystyle \frac{d^2y}{dx^2}-2\frac{dy}{dx}+3y=0$.

This terminology is helpful because our solution techniques will involve first finding the solution of homogeneous equations in order to get the full solution to nonhomogeneous DEs.

# BVPs vs IVPs

The general solution of a second order, linear DE will have two constants in it, $\large c_1$ and $\large c_2$. For this reason, a second order IVP will have two ICs *at the same value* of the independent variable, $\large y(1)=3$ and $\large y'(1)=-2$, for example.

There is another type of problem with second order DEs, a <ins>boundary value problem</ins> or BVP. A BVP also has two conditions, called boundary conditions or BCs, but they are *not* at the same value of the independent variable. A set of BCs may look like $\large y(1)=3$ and $\large y(4)=2$. This class focuses entirely on IVPs, but BVPs have their uses in many fields as well. 

# About Homogeneous DEs

The following is true for any homogeneous, linear, 2nd order DE:

>[!NOTE]
>* The constant function $\large y(t)=0$ is always a solution (check it!), called the <ins>trivial solution</ins>.
>* If $\large y(t)$ is a solution, so is $\large Cy(t)$ for any constant $\large C$.
>* If $\large y_1(t)$ and $\large y_2(t)$ are solutions, so is $\large y(t)=c_1y_1(t)+c_2y_2(t)$. This is the defining characteristic of linear DEs and is called the <ins>Principle of Superposition</ins>.

# Linear Independence and General Solutions

Two functions are called <ins>linearly independent</ins> if one is not a constant multiple of the other. For a second order, linear, homogeneous DE, any two linearly independent solutions $\large y_1(t)$ and $\large y_2(t)$ make up what we call a <ins>fundamental set of solutions</ins>. 

>[!IMPORTANT]
>If $\large y_1(t)$ and $\large y_2(t)$ are a fundamental set of solutions to a DE, then the general solution of the DE is $\large y(t)=c_1y_1(t)+c_2y_2(t)$.

In the next section, we will see how to solve 2nd order, linear, constant coefficient, homogeneous DEs, and we will need to remember that the general solution always involves two linearly independent solutions. 

# The Wronksian

It's usually pretty easy to verify that two functions are linearly independent (they are not constant multiples of each other). But with more functions, things get trickier - both the definition of linear independence and the analysis of it. 

To show that functions are linearly independent, we use something called the <ins>Wronskian</ins>. The Wronskian of two functions $\large f(x)$ and $\large g(x)$ is a determinant of a matrix:

$$
\large
W=
\begin{vmatrix}
f(x) & g(x) \\
f'(x) & g'(x)
\end{vmatrix}
$$

If the Wronskian of $\large f(x)$ and $\large g(x)$ is not zero for any value of $\large x$, then $\large f(x)$ and $\large g(x)$ are linearly independent at that value of $\large x$. The following video gives an example of the type of problem you will see in homework:

<div align="center">
      <a href="https://youtu.be/fBcyToWR9EA">
     <img 
      src="https://img.youtube.com/vi/fBcyToWR9EA/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

>[!WARNING]
>There is an arithmetic error in the video above...sorry about that. It doesn't change the result;  the Wronskian is still nonzero.

# Section Outcomes

I can:
* Identify a second order, linear, constant coefficient, homogeneous DE.
* Recall the definitions of homogeneous, nonhomogeneous, linearly independent, and fundamental set of solutions.
* Recall that two linearly independent solutions are necessary to form the general solution of a second order, linear, constant coefficient, homogeneous DE.
* Use ICs to find $\large c_1$ and $\large c_2$ in a second order IVP. 
* Show that two functions are linearly independent using the Wronskian.
