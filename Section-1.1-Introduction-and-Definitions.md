Differential equations is a field of mathematics that is useful in any dynamic (changing) situation. It uses calculus (derivatives and integrals) to model things like projectile motion, electricity and magnetism, fluid dynamics, quantum mechanics, population growth, epidemiology, etc. Here are a few examples:

<details>
<summary>▶️ Watch MATH225 Tank video</summary>

https://mediaspace.mines.edu/media/MATH225%20%7C%20Tank/1_8fuhurfl

</details>


Fluid dynamimcs is modeled with the Navier Stokes equation, a partial differential equation:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/ed46c00b-900b-4042-b0c6-a0ea53e2c98b" alt="aero" width="400">

<sup><sup>Image from: https://gqaviation.org/articles/f/basic-aerodynamics-of-an-aircraft-%7C-by-joshua-denton</sub></sub>
</div>

The Schodinger equation is used to model all effects in quantum mechanics (such as this quantim computer).

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/c84e591f-9427-412a-985f-b38fe00b29de" alt="quantComp" width="400">

<sup><sup>Image from: https://www.nature.com/articles/d41586-021-03476-5</sub></sub>
</div>

DEs are a common tool for modeling an epidemic, such as the covid outbreak modeled here:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/b71b781e-14f7-4326-b572-68ec79ac14c3" alt="covidSIR" width="400">

<sup><sup>Image from: https://www.medrxiv.org/content/10.1101/2020.06.01.20118893v3.full</sub></sub>
</div>

>[!NOTE]
>The most famous DE of all time is Newton's Second Law:
>$$\large F(t) = ma(t)=mx''(t)$$


Our class will follow a pattern of theory/definitions, solution techniques, and then applications. We will repeat this pattern three times this semester.

# Definitions

## Differential equations

A <ins>Differential Equation</ins>, or DE is an equation with a derivative in it. Here are some examples:

* $\large y'(t) + 3y(t) = \cos(t)$
* $\large \frac{d^2y}{dx^2}+\left(\frac{dy}{dx}\right)^2=10$
* $\large \frac{\partial u}{\partial t} =\frac{\partial^2 u}{\partial x^2}$

As you can see, a DE can involve any number of derivatives, higher order derivatives, and partial derivatives. A DE containing regular, Calc I style derivatives is called an <ins>Ordinary Differential Equation</ins>, or ODE. Here are some ODEs:

* $\large y''(t) - y'(t) + y(t) = 0$
* $\large \frac{dy}{dx}=y(t)+e^t$

A DE containing partial derivatives is called a <ins>Partial Differential Equation</ins>, or PDE. Here are some PDEs:

* $\large \frac{\partial u}{\partial t}-u\frac{\partial u}{\partial x} = u^2$
* $\large u_{xx}+u_{yy}+U_{zz}=0$

In MATH225, we will study ODEs only. There is a class for PDEs, MATH455, and you can take it after this semester!

## Variables

An ODE has two variables. For $\large y'(x)+2y(x)=\sin(2x)$, the <ins>independent variable</ins> is $\large x$ and the <ins>dependent variable</ins> is $\large y$. The dependent variable is also known as the <ins>solution</ins> of the DE.

## Classifications

In addition to the ODE/PDE labels, we classify DEs according to <ins>order</ins> and <ins>linearity</ins>:

The <ins>order</ins> of a DE is the order of the highest order derivative present in the DE. Examples:

* $\large y''(t) + y'(t)y(t)^3=4$ is a second order DE
* $\large \frac{d^3y}{dt^3}+\frac{dy}{dt}=e^{3t}$ is a third order DE

A DE is <ins>linear</ins> if the _dependent variable_ and its derivatives appear linearly (meaning $\large y$, $\large y'$, $\large y''$, etc. appear only as terms like $\large c(t) y(t)$). A DE is <ins>nonlinear</ins> if it is not linear (it contains nonlinear combinations of the dependent variable such as $\large y^2$, $\large yy'$, $\large 1/y$, $\sin(y)$, $\large e^y$,etc.). Here are some examples of linear and nonlinear DEs:

Linear:
* $\large y''+3y'+t^2y=\cos(t)$ 
* $\large y'=\frac{2}{t}y$ 

Nonlinear:
* $\large y''+3(y')^2+t^2y=\cos(t)$
* $\large y'=\frac{2}{y}t$ 

>[!IMPORTANT]
>Remember: it is only the dependent variable that determines whether a DE is linear or nonlinear. The independent variable plays no role here.

The following video shows what will be required of you in terms of classification of DEs:

<div align="center">
      <a href="https://youtu.be/EhGglkXatas?si=y6Vfx83ApDy68nRW">
     <img 
      src="https://img.youtube.com/vi/EhGglkXatas/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# The Goal of DiffEQ problems

A DE tells us about how quantities change. It gives us a relationship that is satisfied between a function, its derivatives, and an independent variable. Our goal is summarized below:

* Given: information about $\large y'$ (or $\large y''$ or $\large y'''$ or...)
* Goal: find $\large y(t)$ itself (the solution)

Consider this example:

We drop an object. What do we know about it? Do we know $\large y(t)$, it's position at any given time? No! Physics does not directly give us the position of the object, it only gives us the acceleration: $\large y''(t)=-g$. This is a DE! We'd like to take this information about derivatives of $\large y(t)$ and get back to $\large y(t)$ itself.

We need to be able to determine whether a given function is a solution of a given DE. The following video provides an example of how this is done:

<div align="center">
      <a href="https://youtu.be/EhGglkXatas?si=y6Vfx83ApDy68nRW">
     <img 
      src="https://img.youtube.com/vi/EhGglkXatas/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

In the video, we see that $\large y(t) = te^t$ is a solution of the DE $\large y''=2y'-y$. We could also show that $\large y(t)=4e^t$ is a solution. So is $\large y(t)= -2te^t$. In fact, $\large y(t) = ae^t+bte^t$ is a solution for _any_ constants $\large a$ and $\large b$ (try it!). 

_In general, a DE will have infinitely many solutions_, but they are often all of the same form (in this case, all solutions are of the form $\large y(t) = ae^t+bte^t$). We call this general form the <ins>general solution</ins>. 

# Section Outcomes

I can:
* Identify the indpendent and dependent variables for an ODE
* Work with either notation for a derivative ($\large y'(x)$ or $\large \frac{dy}{dt}$)
* Determine the order of a DE
* Determine whether a DE is linear or nonlinear
* Show that a given function is a solution of a given DE
