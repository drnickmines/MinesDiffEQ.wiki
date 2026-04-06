Now that we can find and classify equilibrium solutions for nonlinear autonomous systems of DEs, we can look at applications. We'll look at two applications: population models and the pendulum. We'll start today with populations.

# Predator Prey Model

We saw populations before back in Chapter 3, but that was for a single species (a single dependent variable and a single DE). We can now look at *interactive species*. Consider an ecosystem with foxes and rabbits. We'll let $\large x(t)$ represent the number of rabbits at time $\large t$, and $\large y(t)$ will be the number of foxes.

We use the following model to show the interactions of these two species:

$$\large \begin{align}
x'(t) & = \alpha x(t)-\beta x(t)y(t)\\
y'(t) & = -\lambda y(t)+\gamma x(t)y(t)\\
\end{align}
$$