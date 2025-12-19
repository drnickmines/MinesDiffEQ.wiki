In this section, we will see a second approach for certain linear DEs. Why a second approach?

1. It can be easier on certain problems
2. We'll see the method again when we get to 2nd order DEs later this semester.

The method is called the <ins>Method of Undetermined Coefficients</ins> or <ins>MUC</ins>. We can use it on equations of the form:

$$\large y'+ay=q(t)$$

>[!NOTE]
>* The coefficient of the $\large y$ must be a _constant_, which is not true for linear DEs in general. 
>* The right hand side $\large q(t)$ must be an exponential function, a sine or cosine function, a polynomial, or some combination of those functions. 

Ler's illustrate the method with an example: $\large 2y'+6y=e^{-t}$.

* Step 1: put the DE in standard form, $\large y'+3y=\frac{1}{2}e^{-t}$.
* Step 2: the first part of the solution, which we call $\large y_h(t)$, is always $\large Ce^{-at}$. Here we have $\large y_h(t) = Ce^{-3t}$
* Step 3: the second part of the solution, which we call $\large y_p(t)$, depends on what we have for the right hand side $\large q(t)$. We want something that could satisfy the DE. The video shows how we arrive at the fact that $\large y_p(t)$ must be an exponential function $\large Ae^{-t}$.

Video

* Step 4: plug $\large y_p(t) into the DE to see what value of $\large A$ (the undetermined coefficient) will work.
* Step 5: our complete general solution is $\large y(t) = y_h(t)+y_p(t)$. In our example we have $\large y(t) = Ce^{-3t}+\frac{1}{4}e^{-t}$.

