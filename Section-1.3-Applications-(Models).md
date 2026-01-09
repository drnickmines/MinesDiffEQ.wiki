A <ins>mathematical model</ins> is an equation attempting to describe some behavior. Many models in science, engineering, and economics are DEs. In this section, we look at models involving first order DEs. 

>[!NOTE]
>Today, we only create and discuss the models. We will learn to solve them in Chapters 2 and 3.

Newton's 2nd Law $\large F = mx''$ is a mathematical model attempting to describe the reaction of an object to an applied force. It happens to be a very good model, meaning it accurately describes the phenomenon in question (it's so good, we call it a law!). 

# Simple Growth

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7480e4c6-1d72-4f5e-a27b-aa063ec8dc7b" alt="petri" width="300">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Physarum_polycephalum_on_a_Petri_dish..jpg</sub></sub>
</div>

How do popoulations grow? If there are a lot of people, the population grows quickly. If there are few people, it grows slowly. With this in mind, we model population growth rates as proportional to the population:

$$\large P'(t) = kP(t)$$

In English, the equation above reads: "The rate of change of the population at time $\large t$ is proportional to the population itself at time $\large t$." Here are two specific examples of this:

* The number of births per day in the USA is proportional to how many people are in the USA.
* The amount of money I gained in interest today is proportional to how much money is in my account.

### Units

In general, units can be helpful in understanding the terms in a model. Say we are modeling the human population of a nation. The units of $\large P'(t)$ are people/day. The units of $\large P(t)$ are people. Since the units of the left hand side and the right hand side of an equation must match, we know the units of $\large k$ are 1/day. 

What if we slightly modify our DE to $\large P'(t)=kP(t)+100$. What are the units of the 100? What does that term represent?

<details>
  <summary>Click to see the answers</summary>


<p>&nbsp;</p>

The units of the 100 would be people/day. Since that term creates a constant increase to the rate of change, it could represent immigration (the influx of people per day).

<p>&nbsp;</p>
</details>


# Decay

What if a quantity decays in proportion to the amount present? We get

$$\large P'(t) = -kP(t)$$

This may model radioactive decay, the amount of medicine in the bloodstream, or the charge on a capacitor.

# Logistic Growth

The simple growth model above can be accurate for some situations, but it will lead to exponential growth for all time. Real populations are more complicated than that! The logistic growth model add a *carrying capacity*:

$$\large y'(t) = ky(t)\left(1-\frac{y(t)}{C}\right)$$

This is a nonlinear model. We will investigate it more later, but for now, notice the following:

* If $\large y(t)>C$, the population shrinks ($\large y'(t)<0$).
* If $\large y(t)<C$, the population grows ($\large y'(t)>0$).


# Newton's Law of Heating/Cooling

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/89d8ccc0-104d-4296-8429-228ba15af2aa" alt="turkey" width="300">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:2021_roast_turkey.jpg</sub></sub>
</div>

Newton hypothesized that the temperature of an object will grow/decay at a rate proportional to the _difference_ between the temperature of the object and the temperature of its surroundings. 

See if you can turn the sentence above into a DE...

<details>
  <summary>Click to see the DE</summary>


<p>&nbsp;</p>

  <div align="center">

  $$\large T'(t)=k\left(T(t)-T_{\text{surroundings}}\right)$$

  </div>

<p>&nbsp;</p>
</details>

# Epidemiology Model

Many of the models used in epidemiology (by the CDC, for example) are DEs. Here, we'll look at a very simple one. 

Let's have $\large y(t)$ represent the number of people infected with a disease at time $\large t$. Let $\large N$ be the size of the population of interest. Then $\large x(t)=N-y(t)$ is the number of people _not_ infected.

How does disease spread? When a member of the $\large y(t)$ infected population comes into contact with a member of the $\large x(t)$ healthy population, there's a chance of infection. We model these interactions with a product, as shown:

$$\large y'(t) = kx(t)y(t)$$

In English, this equation reads "The read of change of the infected population (in new cases per day) is proportional to the number of interactions between the healthy and infected populations."

This nonlinear model has two dependent variables in it, $\large x(t)$ and $\large y(t)$. We can fix this, since we know $\large x(t)=N-y(t)$:

$$\large y'(t) = ky(t)(N-y(t))$$

>[!NOTE]
>This is the first of our models that is nonlinear!

# Tank Mixing

There is a problem that is universal in Intro DiffEQ. It is beloved by all! Read the following tank mixing problem description:

>We pour brine (saltwater) with a concentration of 2 lbs/gallon into a 300 gallon mixing tank at a rate of 4 gallons per minute. The solution is well mixed, and we drain the solution out of the bottom of the tank at a rate of 4 gallons/minute. Find a DE model for $\large A(t)$, the amount of salt (in lbs) present in the tank at time $\large t$. 

The following video will outline how to do this tank mixing problem:

<div align="center">
      <a href="https://youtu.be/HggphYNPQ-I">
     <img 
      src="https://img.youtube.com/vi/HggphYNPQ-I/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

Here's a link to an XKCD joke about the tank mixing problems: [https://xkcd.com/2974/](https://xkcd.com/2974/)


# Section Outcomes

I can:
* Recall and write any of first order models described in this section
* Interpret the terms of these first order models
* Formulate the model (DE) for a tank mixing prolbem




 