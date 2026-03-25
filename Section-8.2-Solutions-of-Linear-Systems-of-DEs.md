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

<div align="center">
      <a href="https://youtu.be/1GvZR5q-pvU">
     <img 
      src="https://img.youtube.com/vi/1GvZR5q-pvU/0.jpg" 
      alt="Real Distinct Eigenvalues" 
      style="width:100%;">
      </a>
    </div>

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

>[!WARNING]
> With eigenvectors, we know that any nonzero multiple of the eigenvector is also an eigenvector. For *generalized eigenvectors* there are still infinitely many, but they are not multiples of each other. 

>[!TIP]
> For a generalized eigenvector, unlike the actual eigenvector, we can often choose either $\large \eta_1$ or $\large \eta_2$ to be zero and get a nonzero value for the other.

The video shows an example of how to compute these solutions:

<div align="center">
      <a href="https://youtu.be/W4U7Y5ulGpw">
     <img 
      src="https://img.youtube.com/vi/W4U7Y5ulGpw/0.jpg" 
      alt="Real Repeated Eigenvalues" 
      style="width:100%;">
      </a>
    </div>

Solutions in this case are also exponentially growing or decaying.

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/96a5be39-7ca7-489d-8428-262c73fdcb39" alt="repeatCase1" width="250">
<img src="https://github.com/user-attachments/assets/4e7efc6b-9760-4b83-b246-26f0097bba26" alt="repeatCase2" width="250">
</div>

>[!NOTE]
>In our next reading, we will look at the case of complex eigenvalues.

# Section Outcomes

I can:
* Solve linear systems of two DEs.
* Visualize solutions as exponential growth, exponential decay, or growing/decaying oscillations.



