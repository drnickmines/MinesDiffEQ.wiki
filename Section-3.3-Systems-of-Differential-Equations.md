This section is really just a little sneak peak at Chapters 8 and 10. Why is it here instead of there? Only our textbook author knows...

# Multiple Dependent Variables

Up to this point, every situation we've modeled involves a single dependent variable. In many situations, however, there are multiple interacting dependent variables we care about. When that happens, our models are *systems* of differential equations.

Here are some physical examples of systems of DEs:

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

Mathematically, a system of DEs looks like this:

$$
\large
\begin{aligned}
x' &= 3x - 4y \\
y' &= -x + 2y
\end{aligned}
$$

In this example, the rate of change of $\large x(t)$ depends on both $\large x(t)$ and $\large y(t)$. This system is called a *coupled* system because the dependent variables are intertwined or interdependent; that is, we need to know both $\large x$ and $\large y$ to find out about $\large x'$ and $\large y'$. In a coupled system, we have to solve the entire system simultaneously. We will learn some techniques for this in Chapters 8 and 10. 

For now, there is one type of system of DEs we will set up and solve...

# Double Tank Mixing

We've done tank mixing with a single tank. When we have two connected tanks, we get a system of DEs. The quantity of salt in tank A is one dependent variable, and the amount in tank B is another. This can lead to a system of DEs we can solve. 

Consider the following problem and the picture that goes with it:

> Tanks A and B connected as shown in the diagram. Tank A holds 300 gallons of brine and initially contains 10 pounds of salt. Tank B holds 80 gallons of brine and initially contains 5 pounds of salt. Brine with a concentration of 3 pounds/gallon is poured into Tank A at a rate of 3 gallons/minute. Tank A drains into Tank B at a rate of 3 gallons/minute, and brine drains out of Tank B at a rate of 3 gallons/minute. Find $\large A(t)$ and $\large B(t)$, the amount of salt in tanks A and B at time $\large t$.

There are three steps to solve this problem, and we've made a video for each step:

Step 1: Set up the system of DEs:

<div align="center">
      <a href="https://youtu.be/i-jNogNTtsc">
     <img 
      src="https://img.youtube.com/vi/i-jNogNTtsc/0.jpg" 
      alt="Double Tank 1" 
      style="width:100%;">
      </a>
    </div>

Step 2: Solve first first DE (the uncoupled DE)...apologies, the Lightboard video was lost, so here's an iPad replacement for now:

<div align="center">
      <a href="https://youtu.be/ehYY-xUHq8U">
     <img 
      src="https://img.youtube.com/vi/ehYY-xUHq8U/0.jpg" 
      alt="Double Tank 2" 
      style="width:100%;">
      </a>
    </div>

Step 3: Plug the solution of the first DE into the second DE, and solve the second DE:

<div align="center">
      <a href="https://youtu.be/xRRbXHAeLxc">
     <img 
      src="https://img.youtube.com/vi/xRRbXHAeLxc/0.jpg" 
      alt="Double Tank 3" 
      style="width:100%;">
      </a>
    </div>


# Section Outcomes

I can:
* Set up a system of DEs for a double tank mixing problem.
* Solve a double tank mixing problem if the DEs are not fully coupled.


