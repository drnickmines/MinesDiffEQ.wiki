Now that we've been introduced to Laplace transforms, we will see how they can help us solve DEs.

The process is simple enough to write (but problems tend to get messy and long):

> 1. Use the table to take the Laplace transform of the DE (both sides). This transforms our differential equation in $\large y(t)$ into an algebraic equation in $\large Y(s)$.
> 2. Solve for $\large Y$.
> 3. Take the inverse Laplace transform of both sides to get the solution $\large y(t)$.

Here's the process in action on a simple example:

<div align="center">
      <a href="https://youtu.be/cL6VFvjz2io">
     <img 
      src="https://img.youtube.com/vi/cL6VFvjz2io/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

This simple example illustrates the process. Most problems will be messier, as we'll see. 

>[!NOTE]
>Note that we got the entire solution to the IVP at once (no general solution and then plugging in ICs). Note also that we get the whole solution without breaking it up into a homogeneous solution and a particular solution.

# Example with Partial Fractions

The simple example above shows the steps, but the actual problems will almost always involve the algebraic tricks from [Section 7.2](https://github.com/drnickmines/MinesDiffEQ/wiki/Section-7.2-Tricks-for-Inverse-Laplace-Transforms). We'll do one example here that requires a partial fraction decomposition, and we'll do one in class that requires completing the square. 

>[!WARNING]
>Full Laplace transform problems are the longest problems of the semester. This video is the first we've made over 10 minutes long!

<div align="center">
      <a href="https://youtu.be/c-oWYHJGdcI">
     <img 
      src="https://img.youtube.com/vi/c-oWYHJGdcI/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

Again, these are long problems. We need to get comfortable with each step. 

>[!NOTE]
>We still haven't' seen any *new* DEs in Chapter 7 (anything we couldn't do using Chapter 4 techniques). That will change tomorrow when we learn to solve DEs that have discontinuous forcing terms.

# Section Outcomes

I can:
* Solve IVPs using Laplace transform methods, including problems involving partial fractions or completing the square.
