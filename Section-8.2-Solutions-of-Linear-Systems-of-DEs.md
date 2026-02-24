In this section, we will learn to solve the linear system of DEs:

$$\large \vec{x}'(t)=A\vec{x}(t)$$

Specifically, this is a system of linear, constant coefficient, first order, homogeneous, autonomous differential equations! Remember, 


$$\large \vec{x}'(t)=\begin{bmatrix}
1 & 2 \\
3 & 4 \\
\end{bmatrix}\vec{x}(t)
$$

is our matrix representation of the system:

$$
\large
\begin{aligned}
x'(t) &= x(t) + 2y(t) \\
y'(t) &= 3x(t) + 4y(t)
\end{aligned}
$$

# Solutions

>[!NOTE]
> First, note that $\large \vec{x}(t)=\vec{0}$ is always a solution of $\large \vec{x}'(t)=A\vec{x}(t)$. It is the only equilibrium solution of this system.

In class, we will see that solutions to this system have the following form:

$$\large \vec{x}(t)=\vec{v}e^{\lambda t}$$

where $\large \lambda$ and $\large \vec{v}$ are the eigenvalues and corresponding eigenvectors of $\large A$. 

For systems of 2 equations, the eigenvalues are roots of a second degree characteristic polynomial. There are three possibilities for the eigenvlaues, leading to three cases for solutions. 

# Case: Real, Distinct Eigenvalues

This is the most straightforward of the three cases. If we have two distinct, real eigenvalues, the general solution is:

$$\large \vec{x}(t)=c_1\vec{v_1}e^{\lambda_1 t}+c_2\vec{v_2}e^{\lambda_2 t}$$

The following video shows an example of this case:

VIDEO

We see that solutions in this case are either exponentially growing or decaying (or possibly constant in the case of $\large \lambda=0$).

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/333b179b-5887-4ef2-a90c-54a34ec2e37b" alt="realCase1" width="250">
<img src="https://github.com/user-attachments/assets/98441677-1d11-4e8f-bdbd-86248fe1884e" alt="realCase2" width="250">
<img src="https://github.com/user-attachments/assets/69e22892-81e0-479c-89b0-91c7972c0468" alt="realCase3" width="250">
</div>


# Case: Real, Repeated Eigenvalues

If the real eigenvalue is repeated, the situation is more difficult. It would be great if an "extra t" would solve the problem like it did back in Chapter 4. There is an extra t involved, but we'll see in class that it actually requires a bit more work. In the end, we'll see that the general solution in this case is:

$$\large \vec{x}(t)=c_1\vec{v}e^{\lambda t}+c_2\left(\vec{v}te^{\lambda t}+\vec{\eta}e^{\lambda t}\right)$$

Here, the vector $\large \vec{\eta}$ is called a <ins>generalized eigenvector</ins>, and it is the solution of the system of equations represented by

$$\large \left(A-\lambda I\right)\vec{\eta}=\vec{v}$$

The video shows an example of how to compute these solutions:

VIDEO

Solutions in this case are also exponentially growing or decaying.

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/96a5be39-7ca7-489d-8428-262c73fdcb39" alt="repeatCase1" width="250">
<img src="https://github.com/user-attachments/assets/4e7efc6b-9760-4b83-b246-26f0097bba26" alt="repeatCase2" width="250">
</div>

# Case: Complex Eigenvalues

Now, suppose the eigenvalues are complex conjudgates $\large \alpha \pm \beta i$ with complex conjugate eigenvectors $\large \vec{a}\pm \vec{b}i$. The two linearly independent solutions should be $\large \vec{x_1}(t) = (\vec{a}+\vec{b}i)e^{(\alpha+\beta i)t}$ and $\large \vec{x_1}(t) = (\vec{a}-\vec{b}i)e^{(\alpha-\beta i)t}$.

These are fine, but we want real solutions! We can get real solutions using Euler's formula and the principle of superposition (much how we did it in Chapter 4), and the general solution is:

$$
\large
\begin{align}
\vec{x}(t) &= c_1e^{\alpha t}\left(\vec{a}\cos(\beta t)-\vec{b}\sin(\beta t)\right)\\
& + c_2e^{\alpha t}\left(\vec{a}\sin(\beta t)+\vec{b}\cos(\beta t)\right)\\
\end{align}
$$

This is messy. It really just should be memorized, unfortunately. The video shows an example:

VIDEO

Solutions in this case are exponentially growing or decaying oscillations (or steady oscillations if $\large \alpha=0$). 

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/c4d7b445-d7f3-4378-9b9d-af71095bc8e6" alt="complexCase1" width="250">
<img src="https://github.com/user-attachments/assets/045fea63-7678-4c49-adfc-3bb817d79315" alt="complexCase2" width="250">
<img src="https://github.com/user-attachments/assets/971f0649-4ec0-45a1-b601-9ce01cffcbe6" alt="complexCase3" width="250">
</div>

# Section Outcomes

I can:
* Solve linear systems of two DEs.
* Visualize solutions as exponential growth, exponential decay, or growing/decaying oscillations.



