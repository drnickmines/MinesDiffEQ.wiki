We have two nonlinear models:

* Epidemiology: $\large y' = ky(N-y)$
* Logistic Population Growth:  $\large \displaystyle y'=ky\left(1-\frac{y}{C}\right)$

>[!NOTE]
>These two DEs are the same! We use the same model for the two situations, so we really only have one nonlinear model!

The model can be solved either by separation of variables or a Bernoulli transformation. It is a long process either way, but we think the Bernoulli approach is a bit quicker and easier. It's too long for a video, so we will do it one way in class and lead you through it the other way. 

We can do a phase line analysis of the solutions, and we can see that the family of solutions looks something like this:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/014d9a9c-42d1-4cac-89d7-d509d4360f5d" alt="logistic" width="400">
</div>

The entire population eventually gets sick, or, in the case of population modeling, the population approaches the carrying capacity. The solutions we arrive at will have this behavior, and they will be of the form:

$$\large \displaystyle y(t) = \frac{a}{b+ce^{-dt}}$$

for constants $\large a, b, c, d$. Functions of this form are called *logistic functions*.

# Section Outcomes

I can:

* Formulate and solve first order nonlinear models (epidemiology, logistic growth).
* Answer questions about the solutions (interpret solutions in context of the physical problem).

