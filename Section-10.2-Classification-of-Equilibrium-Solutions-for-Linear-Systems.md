In Section 10.1, we learned to find equilibrium solutions for systems of differential equations. A *nonlinear* system could have any number of equilibrium solutions, but a *linear* system has only one: $\large \left<0,0\right>$. 

In Section 10.3, we will learn to classify the equilibrium solutions for nonlinear systems. For now, we will see the different possible classifications for the $\large \left<0,0\right>$ equilibrium of a linear system. 

# Stability

More than the other classifications to follow, we care about the stability of the equilibrium solution. We know that if we start at an equilibrium solution $\large \left< x(0),y(0)\right> =\left<0,0\right>$, we will stay there for all $\large t$. We define stability why what happens if we start *near* an equilibrium solution. 

* If solutions near the equilibrium solution move away from the equilibrium, the equilibrium is <ins>unstable</inf>.
* If solutions near the equilibrium solution do not move away from the equilibrium, the equilibrium is <ins>stable</inf>.

For a physical example, consider the photos below of a pendulum. Both show the pendulum in an equilibrium position. But the equilibrium on the left is stable (if start a pendulum in motion near this equilibrium position, it will oscillate a bit and settle back into the equilibrium position). The equilibrium on the right is unstable (if we start a pendulum near this equilibrium position, it will move away from the equilibrium). 

IMAGES

>[!IMPORTANT]
>The stability of the $\large \left< 0,0 \right>$ equilibrium of $\large \vec{x}'(t)=A\vec{x}(t)$ depends entirely on the eigenvalues of $\large A$. If either of the eigenvalues is positive (or has a positive real part), the $\large \left< 0, 0 \right>$ equilibrium solution is *unstable*. If both eigenvalues (or their real part) are greater than or equal to 0, the solution is *stable*. 

# Additional Classifications

In addition to the big classification of stability, there are four types of equilibrium solutions for systems of DEs: nodes, saddles, spirals, and centers. Let's take a look at each one:

1. If both eigenvalues are real and have the same sign, the equilibrium is known as a <ins>node</ins>:
>* If $\large \lambda_1, \lambda_2 > 0$ we have an *unstable node* (also known as a *source*).
>* If $\large \lambda_1, \lambda_2 < 0$ we have a *stable node* (also known as a *sink*).

Here we see the phase portrait for an unstable node on the left and a stable node on the right:

IMAGES

2. If both eigenvalues are real, one is positive and one is negative, the equilibrium is known as a <ins>saddle</ins>. A saddle is unstable. Here we see the phase portrait for a saddle:

IMAGE

3. If the eigenvalues are complex $\large \lambda_{1,2}=\alpha\pm \beta i$, the equilibrium is known as a <ins>spiral</ins>:
>* If $\large \alpha > 0$ we have an *unstable spiral*.
>* If $\large \alpha < 0$ we have a *stable spiral*.

Here we see the phase portrait for an unstable spiral on the left and a stable spiral on the right:

IMAGES

4. If the eigenalues are strictly complex (the real part is 0) $\large \lambda_{1,2}=\pm \beta i$, the equilibrium is known as a <ins>center</ins>. A center is stable. Here we see the phase portrait for a center:

IMAGE

# The Trace-Determinant Plane

As we see above, the full classification of the $\large \left< 0, 0 \right>$ equilibrium depends on the eigenvalues of $\large A$. Finding eigenvalues can be time consuming. If we only want the classification $\large \left< 0, 0 \right>$ equilibrium (and not the full solution of the system), we can use a trick to classify the solution quickly.

Recall: the *trace* of a matrix $\large A$, denoted $\large \tau(A)$ is the sum of the elements on the diagonal of $\large A$. We will see in class that 