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

VIDEO

# Case: Real, Repeated Eigenvalues

#VIDEO

# Case: Complex Eigenvalues

#VIDEO

# Section Outcomes

I can:
* Solve linear systems of two DEs.



