The final piece of our Laplace transform puzzle is another type of forcing term. We'd like to model the action of giving an instantaneous jolt of energy into our system - an impulse force. In an RLC circuit, maybe this is just a zap of voltage. In a mass-spring system, it could be someone just hitting the mass:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7bb7d91e-249f-4370-b729-e9508650a473" alt="lightning" width="350">

<img src="https://github.com/user-attachments/assets/d4cfc7c2-11bf-4475-86b6-d8a5cfb7d318" alt="speedBag" width="300">

<sup><sup>Images from: https://commons.wikimedia.org/wiki/File:Lightning_Pritzerbe_01_(MK).jpg and https://commons.wikimedia.org/wiki/File:US_Navy_110325-N-7544A-044_Master-at-Arms_2nd_Class_Nancy_Mora_works_out_on_a_speed_bag.jpg</sub></sub>
</div>

We model impulse forces with something called a <ins>delta function</ins>. The delta function $\large \delta(t)$ is not actually a function! It's a tricky thing to define, and the precise definition requires graduate level mathematics. But we can think of it as a spike like this one:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/2d864fa8-25e6-467d-bdad-cba4d3e1f00c" alt="impulse" width="400">

</div>

A key fact of delta functions is that $\large \int_{-\infty}^{\infty} \delta (t-a)f(t)dt=f(a)$. Because we know what deltas do inside integrals, we can compute Laplace transforms of these things.

# Transforms and Inverses

The transform of a delta function is given in line #20:

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|20.|$\large \delta(t-a)$|$\large\displaystyle e^{-as}$|


Our transforms in problems including delta functions will involve an exponential times another function $\large e^{-as}Y(s)$. That means we use line #5 for the inverse, just like we did for step functions in the previous section

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|5.|$\large U(t-a)y(t-a)$|$\large\displaystyle e^{-as}Y(s)$|


# Differential Equations with Delta Functions

Our actual DE problems are not very different than the problems in the previous section, but the Laplace transforms are a bit easier. Let's see an example with $\large y''+5y=\delta(t-4\pi)$ with $\large y(0)=1/2$ and $\large y'(0)=0$.

>[!NOTE]
>Before we see the solution, let's think about it a bit. We are hitting this system at $\large t=$, so we should see a response in the solution at that time. Even though the applied force is instantaneous, we expect the effect to last a while after the force is applied.

<div align="center">
      <a href="https://youtu.be/EE-0L9p_UGE">
     <img 
      src="https://img.youtube.com/vi/EE-0L9p_UGE/0.jpg" 
      alt="IVP with Step Function" 
      style="width:100%;">
      </a>
    </div>

Here's a plot of the solution. We can see the effect of the instantaneous kick of energy at time $\large t=4\pi$ (notice the slight increase in amplitude at that time):

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/27d73780-5d5d-4577-83fb-e71f174d4832" alt="deltaSol" width="400">
</div>

Here are two more. On the left, an overdamped system that we hit with a delta force at $\large t=5$. On the right, an underdamped system, initially at rest, that gets a delta kick at $\large t=10$:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/55d9a75b-9aab-4c71-90bb-81c637871dc0" alt="deltaSol2" width="400">
<img src="https://github.com/user-attachments/assets/daf5bf81-81eb-415c-9923-75af86cf9a01" alt="deltaSol3" width="400">
</div>

# Section Outcomes

I can:
* Solve DEs with delta function forcing terms.
* Interpret a delta function forcing term as an instantaneous jolt of energy into the system.
* Recognize plots of solutions to problems with delta function forcing terms.
