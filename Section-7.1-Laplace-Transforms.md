In chapter 7, we will study second order, linear, constant coefficient DEs:

$$\large ay''+by'+cy=f(t)$$

Wait a minute...didn't we already do these in Chapter 4? Yes, we did. Why would we do it again? 

>[!IMPORTANT]
>The Laplace Transform technique allows us to solve DEs with discontinuous forcing terms

We can do a lot with MUC, but we can't do a circuit driven with these voltages:

IMAGE

In Chapter 7, we will learn how to solve second order, linear, constant coefficient DEs with discontinuous forcing terms. Our plan of attack is:

1. Learn about Laplace transforms (today).
2. Learn how to solve the same kind of DEs that we solved in Chapter 4 using Laplace transforms (next few days).
3. Ramp up to solve DEs with discontinuous forcing terms (in a while).

# Laplace Transforms

The <ins>Laplace Transform</ins> of a function is an *integral transform*. That means it takes a function and spits out a different function with a different independent variable. The Laplace transform of a function $\large y(t)$ is defined as:

$$\large \displaystyle \mathcal{L}\{y(t)\}$ = Y(s)= \int_0^{\infty} y(t)e^{-st}dt$$

$$
\large \mathcal{L}\!\left\{y(t)\right\} = Y(s)
= \int_0^{\infty} y(t)e^{-st}\,dt
$$


>[!NOTE]
>* We have two notations for the Laplace transform of $\large y(t)$. We use a capital L $\large $\mathcal{L}\{y(t)\}$$ or just a capital Y $\large Y(s)$
>* Notice that $\large y$ is a function of $\large t$, but $\large Y$ is a function of $\large s$. In the definition, we integrate in $\large t$ and plug in the endpoints of integration, so all we are left with is $\large s$.




