Now that we can find equilibrium solutions for nonlinear autonomous systems, and we know about classifications for equilibrium solutions, we are ready to classify the equilibrium solutions for nonlinear, autonomous systems.

>[!IMPORTANT]
>Since we typically can't *solve* nonlinear systems, the techniques of this section are essential for understanding how nonlinear systems behave.

# The Jacobian

Our general nonlinear, autonomous system of two DEs is:

$$\large \begin{align}
x' &= P(x,y)\\
y' &= Q(x,y)\\
\end{align}
$$

Or, we may just write the above as a vector valued function:

$$\large \vec{x}'=\vec{f}(\vec{x})$$

## A Calculus Reminder

Our technique is based on a key idea from Calculus: 

The <ins>local linearization</ins> of $\large f(x)$: 

$$\large f(x) \approx f(a)+f'(a)(x-a)$$

This approximation is valid for $\large x\approx a$. It is also known as the <ins>tangent line approximation</ins> or the <ins>first degree Taylor polynomial</ins>. Here's an illustration that we all saw back in calculus:

IMAGE

## A Higher Dimensional Version

We can do a similar local linearization for our $\large \vec{f}(\vec{x})$, and it looks like this:

$$\large \vec{f}(\vec{x})\approx \vec{f}(\vec{a})+J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})$$

This approximation is valid for $\large \vec{x}\approx\vec{a}$. The $\large J_{\vec{f}}$ here is a matrix called the <ins>Jacobian</ins> of $\large \vec{f}$:

$$\large \vec{f}=\begin{bmatrix}
P(x,y)\\
Q(x,y)\\
\end{bmatrix} \hspace{.5in} J_{\vec{f}}=\begin{bmatrix}
\frac{\partial P}{\partial x} & \frac{\partial P}{\partial y}\\
\frac{\partial Q}{\partial x} & \frac{\partial Q}{\partial y}\\
\end{bmatrix}
$$

>[!NOTE]
>The Jacobian matrix contains all the possible first order derivatives of $\large P$ and $\large Q$.

Consider the nonlinear, autonomous system:

The Jacobian for this system is:


## Local Linearization Near an Equilibrium Solution

Once again, our nonlinear system is:

$$\large \vec{x}'=\vec{f}(\vec{x})$$

If $\large \vec{a}$ is an equilibrium solution, we have 

$$\large \vec{f}(\vec{a})=\vec{0}$$

The local linearization at an equilibrium solution $\large \vec{a}$ of our system of DEs is:

$$\large \begin{align}
\vec{x}'&\approx \vec{f}(\vec{a})+J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})\\
&=\vec{0} + J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})\\
&=J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})\\
\end{align}
$$

This leads us to **the key idea of this section**:

>[!IMPORTANT]
> Near an equilibrium solution, a nonlinear system behaves like the linear system $\large \vec{x}'=J\vec{x}$



# The New Trace Determinant Plane

The key idea stated above gives us an approach:

1. 