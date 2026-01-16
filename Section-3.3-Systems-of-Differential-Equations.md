This section is really just a little sneak peak at Chapters 8 and 10. Why is it here instead of there? Only our textbook author knows...

# Multiple Dependent Variables

Up to this point, every situation we've modeled involves a single dependent variable we care about. In many situations, however, there are multiple interacting dependent variables we care about. When that happens, our models are *systems* of differential equations. In math, the word system just means more than one. 

Here are some physical examples of systems of DEs:

* Instead of a single species, we may be interested in two species competing for the same resources. Instead of a single dependent variable, we have two interrelated dependent variables, one for each species.
* In an HVAC problem, we might care about the temperature in each room of a house. There may be 10 different temperatures we'd like to track, and they are all related to each other since heat flows between neighboring rooms.
* The solar system: we want to track the x,  y, and z positions of 9 planets and the sun, so we have 30 dependnent variables! They all interact with each other through gravity.

Mathematically, a system of DEs looks like this:

$$
\large
\begin{aligned}
x' &= 3x - 4y \\
y' &= -x + 2y
\end{aligned}
$$

In this example, the rate of change of $\large x(t)$ depends on both $\large x(t)$ and $\large y(t)$. This system is called a *coupled* system because the dependent variables are intertwined or interdependent; that is, we need to know both $\large x$ and $\large y$ to find out about $\large x'$ and $\large y'$. In a coupled system, we have to solve the entire system simultaneously. We will learn some techniques for this in Chapters 8 and 10. 

For now, there is one type of problem we can set up and solve...

# Double Tank Mixing

We've done tank mixing with a single tank. When we have two connected tanks, we get a system of DEs. The quantity of salt in tank A is one dependent variable, and the amount in tank B is another. This can lead to a system of DEs we can solve. 

Consider the following problem:

> Tanks A and B connected as shown in the diagram. Tank A holds 300 gallons of brine and initially contains 10 pounds of salt. Tank B holds 80 gallons of brine and initially contains 5 pounds of salt. Brine with a concentration of 3 pounds/gallon is poured into Tank A at a rate of 3 gallons/minute. Tank A drains into Tank B at a rate of 3 gallons/minute, and brine drains out of Tank B at a rate of 3 gallons/minute. Find $\large A(t)$ and $\large B(t)$, the amount of salt in tanks A and B at time $\large t$.


