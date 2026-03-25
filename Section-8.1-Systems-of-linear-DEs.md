Back in [Section 3.3](https://github.com/drnickmines/MinesDiffEQ/wiki/Section-3.3-Systems-of-Differential-Equations), we were introduced to systems of DEs. We need systems of DEs when we have multiple dependent variables of interest. Here, we repeat the examples we presented back in Chapter 3:

* Instead of a single species, we may be interested in two species in the same ecosystem, such as the predator/prey relationship shown in the picture. Instead of a single population, we have two interrelated populations to track.

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/ee3eb240-a701-4f14-bb45-93c88df3a943" alt="predator" width="300">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:SnowyOwlAmericanBlackDuck.jpg</sub></sub>
</div>

* In an HVAC problem, we might care about the temperature in each room of a house. There may be 10 different temperatures we'd like to track, and they are all related to each other since heat flows between neighboring rooms.

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/c8b3039e-90ec-480d-94fb-374da1f77918" alt="HVAC" width="300">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Figure_3-_Example_of_the_Connectivity_of_a_Heating,_Ventilation,_and_Air-Conditioning_System_via_the_Internet_(15713104463).jpg</sub></sub>
</div>

* The solar system: we want to track the x,  y, and z positions of 9 planets and the sun, so we have 30 
dependnent variables! They all interact with each other through gravity.


<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/60ebec14-592f-4eae-87e1-77cc07984ce5" alt="solarSys" width="400">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Solar_System_graphic_by_NASA_(wide).png</sub></sub>
</div>

# Another Type of System

There is another reason we care about systems of DEs. *Any higher order DE can be written as a system of DEs.* The video shows how we can turn a mass-spring 2nd order differential equation $\large y''+2y'+3y=\cos(t)$ into a system of two first order differential equations:

<div align="center">
      <a href="https://youtu.be/lPLO2VFEW4w">
     <img 
      src="https://img.youtube.com/vi/lPLO2VFEW4w/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

Because of this, you will notice definite similarities between the types of solutions we encounter for systems in Chapter 8 and those we saw for second order equations in Chapter 4.

# Linear vs Nonlinear

We want to classify systems as linear or nonlinear. Here is an example of each type of system:

* A linear system:

$$
\large
\begin{aligned}
x' &= 3x - 4y \\
y' &= -x + 2y
\end{aligned}
$$

* A nonlinear system:

$$
\large
\begin{aligned}
x' &= 3x - 4xy \\
y' &= -x + 2xy
\end{aligned}
$$

Chapter 8 will deal with linear systems, and Chapter 10 will look at the analysis of nonlinear systems. 

# Linear Systems and Linear Algebra

Let's return to the linear system presented above: 

$$
\large
\begin{aligned}
x'(t) &= 3x(t) - 4y(t) \\
y'(t) &= -x(t) + 2y(t)
\end{aligned}
$$

This is an *autonomous*, *linear*, *constant coefficient*, *homogeneous* system of 2 DEs. We will only study systems of this type in Chapter 8. Based on our knowledge of matrix multiplication, we can write this system as:

$$\large \vec{x}'(t)=A\vec{x}(t) \hspace{.2in} \text{    with    } \hspace{.2in} A=\begin{bmatrix}
3 & -4 \\
-1 & 2 \\
\end{bmatrix} \hspace{.2in}\text{  and  }\hspace{.2in} \vec{x}(t) = \begin{bmatrix}
x(t) \\
y(t) \\
\end{bmatrix}
$$

We need to be comfortable going between the two ways of representing a system. As a quick check, what system is represented by this equation?

$$
\large \vec{x}'=
\begin{bmatrix}
3 & 2\\
-1 & 1 \\
\end{bmatrix} \vec{x}
$$

<details>
<summary>Click to see the answer</summary>


```
x' = 3x + 2y
y' = -x + y
```

</details>

For an IVP, we need initial conditions for both dependent variables. Our notation will be:

$$
\large \vec{x}'=
\begin{bmatrix}
3 & 2\\
-1 & 1 \\
\end{bmatrix} \vec{x} \hspace{.2in}\text{   with   }\hspace{.2in} \vec{x}(0)=
\begin{bmatrix}
1 \\
2 \\
\end{bmatrix}
$$

>[!WARNING]
>This kind of linear algebra representation of a system is possible only for linear systems. We cannot use *linear* algebra to represent *nonlinear* systems.


# Solutions to IVPs

For a function $\large \vec{x}(t)$ to be a solution to a system IVP, we need two things:

1. $\large \vec{x}(t)$ must satisfy the system of DEs.
2. $\large \vec{x}(t)$ must satisfy the ICs.

In the following video, we will see how we can show that 

$$
\large \vec{x}=
\begin{bmatrix}
e^{3t} + e^{-t}\\
2e^{3t} - 2e^{-t}\\
\end{bmatrix}
$$

is a solution of the IVP:

$$
\large \vec{x}'=
\begin{bmatrix}
1 & 1\\
4 & 1 \\
\end{bmatrix} \vec{x} \hspace{.2in}\text{   with   }\hspace{.2in} \vec{x}(0)=
\begin{bmatrix}
2 \\
0 \\
\end{bmatrix}
$$

<div align="center">
      <a href="https://youtu.be/3thD_kw-XoQ">
     <img 
      src="https://img.youtube.com/vi/3thD_kw-XoQ/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# General Solution

For a system of two DEs, our general solution will look like:

$$\large \vec{y}(t)=c_1\vec{y_1}(t)+c_2\vec{y_2}(t)$$

where $\large \vec{y_1}(t)$ and $\large \vec{y_2}(t)$ are two *linearly independent* solutions to the system of differential equations.

We once again use the Wronskian to show that two solutions are linearly independent:

$$\large W(\vec{y_1},\vec{y_2})=
\begin{vmatrix} 
\vec{y_1} & \vec{y_2}
\end{vmatrix}
$$

Here, each solution goes in a column of the matrix. If $\large W(\vec{y_1},\vec{y_2})\ne 0$, the two solutions are linearly independent. The following video shows an example of how we can use this to establish linear independence:

<div align="center">
      <a href="https://youtu.be/t9KJYUa_W04">
     <img 
      src="https://img.youtube.com/vi/t9KJYUa_W04/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Section Outcomes

I can:

* Convert a higher order DE into a system of DEs.
* Represent a linear system of DEs in matrix-vector form or in scalar form.
* Verify that a given vector is a solution to a system of DEs.
* Use the Wronskian to verify that two solutions are linearly independent.