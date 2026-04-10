Now that we can find equilibrium solutions for nonlinear autonomous systems, and we know about classifications for equilibrium solutions, we are ready to classify the equilibrium solutions for nonlinear, autonomous systems.

>[!IMPORTANT]
>Since we typically can't *solve* nonlinear systems, the techniques of this section are essential for understanding how nonlinear systems behave.

Nonlinear systems are complicated things, often with many equilibrium solutions. Here are some examples of phase portraits for nonlinear systems:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7c90e870-d70d-4b8e-be72-9c945bc44c8d" alt="nonlinearPhase" width="275">
<img src="https://github.com/user-attachments/assets/2af4198b-9782-46f8-ae24-c0b389c58c70" alt="nonlinearPhase" width="275">
<img src="https://github.com/user-attachments/assets/ec6415e6-0290-426c-ba45-acd78af0e310" alt="nonlinearPhase" width="275">
</div>


Our goal of this section is to be able to find and classify the equilibrium solutions of nonlinear systems so that we can know how solutions will behave near each equilibrium solution. This will often allow us to answer questions such as:

* Do the solutions stay bounded or go to infinity?
* Do the solutions oscillate?
* Do solutions asymptotically approach certain values?
* How do these behaviors depend on initial conditions?

# The Jacobian

Our general nonlinear, autonomous system of two DEs is:

$$\large \begin{align}
x' &= P(x,y)\\
y' &= Q(x,y)\\
\end{align}
$$

Or, we may just write the above as a vector function:

$$\large \vec{x}'=\vec{f}(\vec{x})$$

## A Calculus Reminder

Our technique is based on a key idea from Calculus: 

The <ins>local linearization</ins> of $\large f(x)$: 

$$\large f(x) \approx f(a)+f'(a)(x-a)$$

This approximation is valid for $\large x\approx a$. It is also known as the <ins>tangent line approximation</ins> or the <ins>first degree Taylor polynomial</ins>. Here's an illustration that we all saw back in calculus:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/9013246a-4cd1-4233-b724-04e6bb926f3f" alt="linearApprox" width="325">
</div>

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

## Local Linearization Near an Equilibrium Solution

Now, let's take our nonlinear system and apply the local linearization approximation at an equilibrium solution $\large \vec{a}$ (so we know $\large \vec{f}(\vec{a})=\vec{0}$):

$$\large \begin{align}
\vec{x}'&=\vec{f}(\vec{x})\\
&\approx \vec{f}(\vec{a})+J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})\\
&=\vec{0} + J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})\\
&=J_{\vec{f}}(\vec{a})(\vec{x}-\vec{a})\\
\end{align}
$$

This leads us to **the key idea of this section**:

>[!IMPORTANT]
> Near an equilibrium solution, a nonlinear system **behaves like the linear system $\large \vec{x}'=J\vec{x}$**. In particular, the classification of the equilibrium of $\large \vec{x}'=J\vec{x}$ will match (with a few exceptions outlined below) the classification of the equilibrium for the full, nonlinear system.

# The New Trace Determinant Plane

The key idea stated above gives us an approach for a nonlinear, autonomous system:

1. Find the equilibrium solutions
2. Find the Jacobian
3. Evaluate the Jacobian at one of the equilibrium solutions
4. Use the trace-determinant place to classify the equilibrium solution 

The steps include everything we need about this technique with just one exception:

>[!WARNING]
>This technique is based on an approximation: the nonlinear system behaves *approximately* like the linear system $\large \vec{x}'=J\vec{x}$ near an equilibrium solution (the closer we are to the equilibrium, the more our system will behave like the linearization). For cases on borders in the trace-determinant plane, there is no way to be certain of the correct classification without more investigation.

Two of the border cases in question are:
* If our technique suggests our nonlinear system has a center, we actually may have an unstable spiral or a stable spiral. 
* If our technique suggests we have a degenerate node (the case when $\large \tau^2=4\Delta$), we may have a node or a spiral.

The plots below illustrate the uncertain cases for linearizations of nonlinear systems.

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/a66b0ce9-2760-4530-9af4-7d510fec12fb" alt="trace det plane" width="425">
<img src="https://github.com/user-attachments/assets/56cd5173-d542-4ee4-9998-0ba11bcfd58f" alt="trace det plane2" width="425">
</div>

For these boundary cases on homeworks and tests, we should report "unknown" for the classification of the equilibrium solution. 

# An Example

We will use the following example and run through the steps two videos:

$$\large \begin{align}
x'&=x^2-2xy\\
y'&=-xy^2+2y\\
\end{align}
$$

In the first video, we find the equilibrium solutions:

<div align="center">
      <a href="https://youtu.be/rG2zizFz-dQ">
     <img 
      src="https://img.youtube.com/vi/rG2zizFz-dQ/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

Next, we find the Jacobian and use it to classify each of the equilibrium solutions:

<div align="center">
      <a href="https://youtu.be/rG2zizFz-dQ">
     <img 
      src="https://img.youtube.com/vi/rG2zizFz-dQ/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>


# What do we do with these classifications?

With the equilibrium solutions and their classification, we have a general idea of how the nonlinear system behaves. In the example from the video, we know that if we have ICs close to $\large (-2,-1)$, the solutions will be decaying oscillations approching $\large x=-2$ and $\large y=-1$. We can do a quick sketch of a phase portrait, knowing we have a saddle at $\large (2,1)$ and a stable spiral at $\large (-2,-1)$. 

Here's the actual phase portrait for this system. Note that the $\large (0,0)$ equilibrium, which we could not classify but knew to be unstable, is definitely unstable as expected. Note the correct location and classification of the other two equilibrium solutions. 

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/e99dd870-df90-47e7-8b7f-7a49a40b915f" alt="nonlinearPhase" width="500">
</div>

# Section Outcomes

I can:

* Compute the Jacobian of a nonlinear autonomous system.
* Classify equilibrium solutions for nonlinear autonomous systems using the Jacobian.
* Correctly identify when an equilibrium solution cannot be classified using the Jacobian (the border cases).
