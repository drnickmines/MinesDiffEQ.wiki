In chapter 7, we will study second order, linear, constant coefficient DEs:

$$\large ay''+by'+cy=f(t)$$

Wait a minute...didn't we already do these in Chapter 4? Yes, we did. Why would we do it again? 

>[!IMPORTANT]
>The Laplace Transform technique allows us to solve DEs with discontinuous forcing terms.

We can do a lot with MUC, but we can't do a circuit driven with these common voltages:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7b1778e8-7440-4629-8e12-6f0ece186ed8" alt="waveforms" width="700">
</div>

In Chapter 7, we will learn how to solve second order, linear, constant coefficient DEs with discontinuous forcing terms. Our plan of attack is:

1. Learn about Laplace transforms (today).
2. Learn how to solve the same kind of DEs that we solved in Chapter 4 using Laplace transforms (next few days).
3. Ramp up to solve DEs with discontinuous forcing terms (in a while).

# Laplace Transforms

The <ins>Laplace Transform</ins> of a function is an *integral transform*. That means it takes a function and spits out a different function with a different independent variable. The Laplace transform of a function $\large y(t)$ is defined as:

$$\large \displaystyle \mathcal{L}\lbrace y(t)\rbrace = Y(s)= \int_0^{\infty} y(t)e^{-st}dt$$



>[!NOTE]
>* We have two notations for the Laplace transform of $\large y(t)$. We use $\large \mathcal{L}\lbrace y(t)\rbrace$ or $\large Y(s)$
>* Notice that $\large y$ is a function of $\large t$, but $\large Y$ is a function of $\large s$. In the definition, we integrate in $\large t$ and plug in the endpoints of integration, so all we are left with is stuff involving $\large s$.

## A quick example

Let's use the definition to find the Laplace transform of $\large y(t)=e^{2t}$.

$$ \displaystyle \large
\begin{align}
\mathcal{L}\lbrace e^{2t}\rbrace &= \int_0^{\infty}e^{2t}e^{-st}dt\\
&= \int_0^{\infty}e^{(2-s)t}dt\\
&= \frac{1}{2-s}\left. e^{(2-s)t}\right|_0^{\infty}\\
& = \frac{e^{-\infty}}{2-s}-\frac{e^{0}}{2-s}\\
& = \frac{1}{s-2}
\end{align}
$$

We do assume here that $\large 2<s$, as assumption that doesn't effect what we need to do with these transforms.

## The Table

Now, imagine doing the example above for a bunch of different functions and storing all the results. Fortunately, others have already done this for us. Our *best friend* for Chapter 7 is this table of Laplace transforms:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/af0ee63d-80a1-4b4c-82d2-8e951cf0c3cb" alt="Laplace" width="1000">
</div>

This table will be used in nearly every problem we see in Chapter 7 (it is linked here [Laplace Transform Table](https://github.com/drnickmines/MinesDiffEQ/wiki/Laplace-Transform-Table)). Look at line #12 in the table; that is the Laplace transform we computed above!

>[!NOTE]
>The table will be provided on Test 2 and on the Final Exam. 

# Laplace Transform of Derivatives

In order for this new, strange thing to be useful with differential equations, we need to be able to find the Laplace transform of a derivative. These are in lines #1 and #2 in the table, and we will derive those results in this video:

<div align="center">
      <a href="https://youtu.be/s-VoksXYn3Q">
     <img 
      src="https://img.youtube.com/vi/s-VoksXYn3Q/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Linearity and the Inverse

The Laplace transform is linear. That is, it distributes like this:

$$\large \mathcal{L}\lbrace c_1y_1(t)+c_2y_2(t) \rbrace= c_1\mathcal{L}\lbrace y_1(t)\rbrace+c_2\mathcal{L}\lbrace y_2(t)\rbrace$$

Finally, the table works both ways. We can take the Laplace transform of $\large y(t)$ by going from left to right in the table. We can also find the <ins>inverse Laplace transform</ins> of $\large Y(s)$ by going from right to left in the table. Look at line 14 in the table above. We can write that in terms of an inverse transform in the following way:

$$\large \displaystyle \mathcal{L}^{-1}\left[ \frac{3}{s^2+9}\right]=\sin(3t)$$

The inverse Laplace transform is also linear, so we can invert a longer function one piece at a time.

With this intro to Laplace transforms, we can move on tomorrow to actually solving DEs with these things.

# Section Outcomes

I can:
* Find the Laplace transform of a function using the definition directly.
* Find the Laplace transform of a function using the table.
* Find the Laplace transform of a combination of functions using linearity.
* Find the inverse Laplace transform of a function using the table.







