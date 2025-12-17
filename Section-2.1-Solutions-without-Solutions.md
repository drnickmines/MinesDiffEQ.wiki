In Chapter 2, we will learn four techniques for solving first order DEs. But first, it should be mentioned that many (most, even!) DEs cannot be solved! Today, we will study two ways in which we can find out about the behavior of a solution without knowing the solution.

# Direction Fields

The general form for a first order DE is $\large y'(t) = f(t,y)$. What does $\large y'(t) = f(t,y)$ really tell us? It gives us the slope of the solution at any point! We can use this to know the directions the solutions go in.

Here's an example: $\large y'=t+\sqrt{y}$. We don't know the solution $\large y(t)$, but we know its slope $\large y'(t)$ at any point. Let's make a table of values:

| $(t,y)$ | slope $f'(t)=t+\sqrt{y}$ |
| --- | --- |
| $(1,2)$ | $2+\sqrt{1}=3$ |
| $(4,0)$ | $0+\sqrt{4}=2$ |
| $(0,-3)$ | $-3+\sqrt{0}=-3$|
---------------------------------------

We can represent each slope with an arrow in the direction of the slope. These arrows point in the direction of the solution at that point:

<img width="550" height="413" alt="slopeField" src="https://github.com/user-attachments/assets/b58cc728-d2d8-46fb-9cab-6489b430e893" />

Now, we could do many more points this way, but it makes more sense to have a computer do this. When we plot the slope of the solution at many points, we call the picture a <ins>direction field</ins> or <ins>slope field<ins>.

Here is the slope field for $\large y'=2x-y$:

<img width="800" height="800" alt="slopeField2" src="https://github.com/user-attachments/assets/cf320058-c918-4af2-b514-1ff545ba91be" />

From the slope field, we can see the general behavior of solutions, even though we don't have the solution! 

# Autonomous Equations, Phase Lines, and Stability