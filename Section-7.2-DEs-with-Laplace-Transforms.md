Now that we've been introduced to Laplace transforms, we will see how they can help us solve DEs.

The process is simple enough to write (but problems tend to get messy and long):

> 1. Use the table to take the Laplace transform of the DE (both sides). This transforms our differential equation in $\large y(t)$ into an algebraic equation in $\large Y(s)$.
> 2. Solve for $\large Y$.
> 3. Take the inverse Laplace transform of both sides to get the solution $\large y(t)$.

Here's the process in action on a simple example:

VIDEO

That simple example shows the process, but it does not show the complications. As mentioned, the problems tend to get messy. There are four algebraic "tricks" that come up repeatedly in these problems.

# Algebraic Tricks in Laplace Problems

## Multiply/Divide by the same number

It is common to be close to something on the table but not quite there. As an example, consider

$$\large Y = \frac{3}{s^2+16}$$

This looks like it should fit line #14 on the Laplace table:

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|14.|$\large \sin(kt)$|$\large\displaystyle \frac{k}{s^2+k^2}$|

But it doesn't quite fit because it has a 3 in the numerator instead of a 4 (the $\large k$ in the numerator must match the $\large k^2$ in the denominator). The solution is to multiply and divide by 4 to force this into the right form for the table:

$$\large Y(s) = \frac{3}{s^2+16}=\frac{3}{s^2+16}\frac{4}{4}=\frac{3}{4}\frac{4}{s^2+16}$$

Now we can get the inverse Laplace transform:

$$\large y(t) = \frac{3}{4}\sin(4t)$$

