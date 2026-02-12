We have one more thing to work on prior to actually solving DEs with Laplace transforms. We need to learn four tricks that come in handy with inverse Laplace transforms. Remember, you can access the table here: [Laplace Transform Table](https://github.com/drnickmines/MinesDiffEQ/wiki/Laplace-Transform-Table).

As a reminder, for an inverse Laplace transform, we are going from the right to the left in the table. So we can use line #17:

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|17.|$\large e^{at}\cos(kt)$|$\large\displaystyle \frac{(s-a)}{(s-a)^2+k^2}$|

to compute the following inverse Laplace transform:

$$\large \mathcal{L}^{-1}\left[ \frac{s+3}{(s+3)^2+10}\right]=e^{-3t}\cos(\sqrt{10}t)$$

>[!WARNING]
>Most inverse Laplace transforms will not work out this cleanly. For most, we need to manipulate the expression to fit the table.

# Algebraic Tricks in Laplace Problems

As mentioned, the problems we'll do will get messier than the example in the video above. There are four algebraic "tricks" that come up repeatedly in these problems. These are all ways to take $\large Y(s)$ and rewrite it into a form that is on the table. This will be the pivotal step (and the most difficult step) in solving DEs with Laplace transforms.

## Trick #1: Multiply/Divide by the same number

It is common to be close to something on the table but not quite there. As an example, consider

$$\large Y(s) = \frac{3}{s^2+16}$$

This looks like it should fit line #14 on the Laplace table:

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|14.|$\large \sin(kt)$|$\large\displaystyle \frac{k}{s^2+k^2}$|

But it doesn't quite fit because it has a 3 in the numerator instead of a 4 (the $\large k$ in the numerator must match the $\large k^2$ in the denominator). The solution is to multiply and divide by 4 to force this into the right form for the table:

$$\large Y(s) = \frac{3}{s^2+16}=\frac{3}{s^2+16}\frac{4}{4}=\frac{3}{4}\frac{4}{s^2+16}$$

Now we can get the inverse Laplace transform:

$$\large y(t) = \frac{3}{4}\sin(4t)$$

## Trick #2: Add and subtract the same quantity

Consider this example:

$$\large Y(s) = \frac{4s-5}{(s+2)^2+9}$$

Look at the table...what lines does this look closest to? It what ways does it *not* fit those lines in the table?

<details>
  <summary>Click to see the answer</summary>


<p>&nbsp;</p>

It looks like it's close to lines #17 and $18 in the table. 

|Number|function $\large y(t)$|Laplace transform $\large Y(s)$|
|---|---|---|
|17.|$\large e^{at}\cos(kt)$|$\large\displaystyle \frac{(s-a)}{(s-a)^2+k^2}$|
|18.|$\large e^{at}\sin(kt)$|$\large\displaystyle \frac{k}{(s-a)^2+k^2}$|

For #17, we'd need an $\large (s+2)$ in the numerator to go with the $\large (s+2)$ in the numerator. For #18, we'd need a 3 in the numerator to go with the 9 in the denominator. 

<p>&nbsp;</p>
</details>

Here's what we do, we'll force the $\large (s+2)$ into the numerator:

$$\large Y(s) = \frac{4(s+2)-13}{(s+2)^2+9}$$

We replaced the $\large s$ with our desired $\large (s+2)$. When we did that, we *actually added 8* to the numerator because of the 4 times the $\large (s+2)$. So we subtracted 8 to even it out, giving us a -13 in the numerator. Now, we break up the fraction:

$$\large Y(s) = \frac{4(s+2)-13}{(s+2)^2+9}=4\frac{(s+2)}{(s+2)^2+9}-13\frac{1}{(s+2)^2+9}$$

Now the first term fits #17 in the table. The next term still needs a 3 in the numerator, and we use our multiply/divide trick for this:

$$\large Y(s) = 4\frac{(s+2)}{(s+2)^2+9}-13\frac{1}{(s+2)^2+9}\frac{3}{3}=4\frac{(s+2)}{(s+2)^2+9}-\frac{13}{3}\frac{3}{(s+2)^2+9}$$

Now, we can use #17 and #18 to get our inverse Laplace transform:

$$\large y(t) = 4e^{-2t}\cos(3t)-\frac{13}{3}e^{-2t}\sin(3t)$$

## Trick #3: Partial Fractions

Consider this example:

$$\large Y(s) = \frac{s}{(s-1)(s^2+3)}$$

This really isn't close to fitting anything in the table. We need to split it up with a partial fraction decomposition.

$$\large Y(s) = \frac{A}{s-1}+\frac{Bs+C}{s^2+3}=\frac{1}{4}\frac{1}{s-1}-\frac{1}{4}\frac{s}{s^2+3}+\frac{3}{4}\frac{1}{s^2+3}$$

Here, we just reported the result of the partial fraction decomposition. You can see the actual work for the partial fraction decomposition in the second video here: ADD LINK HERE

We now have three terms that look ready or nearly ready for the table (lines #12, #13, and #14). The last term needs a $\large sqrt{3}$ in the numerator, so we do the multiply/divide trick. Our inverse is:

$$\large y(t) = \frac{1}{4}e^t-\frac{1}{4}\cos(\sqrt{3}t)+\frac{3}{4\sqrt{3}}\sin(\sqrt{3}t)$$

## Trick #4: Complete the square

Consider this example:

$$\large Y(s) = \frac{3s+2}{s^2-4s+9}$$

The denominator doesn't factor (if it did, this would be a partial fraction decomposition problem!). We will complete the square instead (divide the coefficient of the $s$ term by 2, square it, and add/subtract that amount in the denominator in order to make a perfect square):

$$\large Y(s) = \frac{3s+2}{s^2-4s+4+9-4}=\frac{3s+2}{(s-2)^2+5}$$

This is now ready for our add/subtract trick and our multiply/divide trick:

$$\large Y(s) =\frac{3(s-2)+8}{(s-2)^2+5}=3\frac{(s-2)}{(s-2)^2+5}+\frac{8}{\sqrt{5}}\frac{\sqrt{5}}{(s-2)^2+5}$$

We can now invert using the table:

$$\large y(t) = 3e^{2t}\cos(\sqrt{5}t)+\frac{8}{\sqrt{5}}e^{2t}\sin(\sqrt{5}t)$$

# Section Outcomes

I can:
* Find inverse Laplace transforms using any of the four algebraic tricks necessary.