Now that we can find and classify equilibrium solutions for nonlinear autonomous systems of DEs, we can look at applications. We'll look at two applications: population models and the pendulum. We'll start today with populations.

# Predator Prey Model

We saw populations before back in Chapter 3, but that was for a single species (a single dependent variable and a single DE). We can now look at *interactive species*. Consider an ecosystem with foxes and rabbits. We'll let $\large x(t)$ represent the number of rabbits at time $\large t$, and $\large y(t)$ will be the number of foxes.

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/79e4bd7f-0921-43d1-9e90-6e0fd9f4de23"
           alt="Bunny"
           width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/a080e41e-ad52-4fbc-a22d-66238b4e3c70"
           alt="Fox"
           width="300">
    </td>
  </tr>
</table>

<sub>
<strong>Figure.</strong>
Images from Wikipedia Commons:
<a href="https://commons.wikimedia.org/wiki/File:Bunny_rabbit_at_Alligator_Bay,_Beauvoir,_France.jpg">
Bunny
</a>
(left) and
<a href="https://commons.wikimedia.org/wiki/File:Red_Fox_Portrait.png">
Red Fox
</a>
(right).
</sub>

<br>
<br>

We will build this model one step at a time and then analyze it.

## Just Rabbits

If we have only rabbits, we expect them to multiply like rabbits! So we start with simple exponential growth:

$$\large x'(t)=\alpha x(t)$$

We know from chapters two and three that this population will grow exponentially. 

## Add Foxes

Now, if we add foxes to the mix, some percentange of interactions between rabbits and foxes will lead to fewer rabbits. We typically model population interactions with a product:

$$\large x'(t)=\alpha x(t)-\beta x(t)y(t)$$

We now have two terms - one positive and one negative (and the negative term is nonlinear!). If $\large y(t)$ is large, the negative term might be larger in magnitude than the growth term, and the overall rate of change of the rabbit population may be negative. On the other hand, if there aren't many foxes, the $\large x'(t)$ growth term will remain positive.

## The Full Model

We have an equation for rabbits; let's add one for the foxes. This is the final predator-prey model.

$$\large \begin{align}
x'(t) & = \alpha x(t)-\beta x(t)y(t)\\
y'(t) & = -\lambda y(t)+\gamma x(t)y(t)\\
\end{align}
$$

Look at the fox equation; it also has one positive and one negative term. But the signs are reversed. If there are no rabbits, the foxes have no food. They eat grass and die. We see that if $\large x(t)$ is small, the growth rate of the foxes will be negative. On the other hand, if there are a lot of rabbits, $\large y'(t)$ will be positive overall, and the fox population will thrive.

## Analysis

Now that we have a model, we should analyze it. Let's work on the following specific predator-prey model:

$$\large \begin{align}
x'(t) & = 3x(t)-2x(t)y(t)\\
y'(t) & = -5y(t)+3x(t)y(t)\\
\end{align}
$$

In the following video, we take the customary steps to analyze a nonlinear system (find and classify the equilibrium solutions):

<div align="center">
      <a href="https://youtu.be/4A_WPReEGbI">
     <img 
      src="https://img.youtube.com/vi/4A_WPReEGbI/0.jpg" 
      alt="Predator Prey" 
      style="width:100%;">
      </a>
    </div>

With predator-prey models, one of the equilibrium solutions cannot be classified with a Jacobian. From the phase portrait, however, we can see that the equilibrium is a center. Here is the phase portrait as well as solutions vs. time for a particular set of initial conditions:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/f4f6ce33-1cb7-4e0c-940e-f5430d84b5ec" alt="PredatorPreyGif" width="800">
</div>

Look at the solutions above. Explain why this periodic behavior makes sense.

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>When there are a lot of rabbits, the foxes feast, and their population grows. This causes the rabbit population to die off. When the rabbits die off, the foxes have no food, so their population decreases. Once the fox population is low, the rabbit population is able to grow, and we are back where we started!

<p>&nbsp;</p>
</details>

# Variations on Predator-Prey

## Other Population Behaviors

The predator-prey system is a type of population model known as a <ins>Lotka-Volterra</ins> model. By simply changing signs in the model, we can model other population dynamics such as symbiosis (mutualism or parasitism) or competition.

Think about the signs and their impact on species growth rates, and answer the following questions:

What dynamics are modeled with the following system?

$$\large \begin{align}
x'(t) & = 6x(t)-2x(t)y(t)\\
y'(t) & = 3y(t)-x(t)y(t)\\
\end{align}
$$

<details>
  <summary>Click to see the answer</summary>


<p>&nbsp;</p>

>In this system, both species do well on their own (positive growth rates) but are slowed down by the other species. This is an example of a competition model.

<p>&nbsp;</p>
</details>

What dynamics are modeled with the following system?

$$\large \begin{align}
x'(t) & = -4x(t)+2x(t)y(t)\\
y'(t) & = -3y(t)+5x(t)y(t)\\
\end{align}
$$

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

>In this system, neither species does well on its own (negative growth rates), but each species is helped by the other. This is mutual symbiosis.

<p>&nbsp;</p>
</details>

## Logistic Growth

With a single population in Chapter 1, we started with exponential growth but then added a carrying capacity to have *logistic growth*:

$$\large y'(t) = ky(t)\left(1-\frac{y(t)}{C}\right)$$

This is a more realistic population model since it doesn't grow to $\large \infty$. We can make a similar modification to our population models. Perhaps the rabbits in our predator-prey model face ecological constraints. We could add a carrying capacity to that population:

$$\large \begin{align}
x'(t) & = \alpha x(t)\left(1-\frac{x(t)}{C}\right)-\beta x(t)y(t)\\
y'(t) & = -\lambda y(t)+\gamma x(t)y(t)\\
\end{align}
$$

The analysis is the same: find and classify the equilibrium solutions. But the model is more realistic and useful. We may see logistic terms in our HW and/or test problems.


# Section Outcomes

I can:
* Correctly identify a population model (predator-prey, competition, symbiosis, etc.).
* Analyze a population model: find equilibrium solutions, classify them, and interpret the results in terms of the populations.
* Sketch/interpret a phase portrait for a population model. 