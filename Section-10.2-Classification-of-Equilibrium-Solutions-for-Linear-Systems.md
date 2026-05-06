In Section 10.1, we learned to find equilibrium solutions for systems of differential equations. A *nonlinear* system could have any number of equilibrium solutions, but a *linear* system has only one: $\large \left<0,0\right>$. 

In Section 10.3, we will learn to classify the equilibrium solutions for nonlinear systems. For now, we will see the different possible classifications for the $\large \left<0,0\right>$ equilibrium of a linear system. 

# Stability

More than the other classifications to follow, we care about the stability of the equilibrium solution. We know that if we start at an equilibrium solution $\large \left< x(0),y(0)\right> =\left<0,0\right>$, we will stay there for all $\large t$. We define stability why what happens if we start *near* an equilibrium solution. 

* If solutions near the equilibrium solution move away from the equilibrium, the equilibrium is <ins>unstable</inf>.
* If solutions near the equilibrium solution do not move away from the equilibrium, the equilibrium is <ins>stable</inf>.

For a physical example, consider the pendulum below. There are two equilibrium positions: straight down and straight up. The straight down equilibrium is stable (if we start a pendulum in motion near this equilibrium position, it will oscillate a bit and settle back into the equilibrium position). The straight up equilibrium is unstable (if we start a pendulum near this equilibrium position, it will move away from the equilibrium). 

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/4d7c4d72-868f-4cda-bb2b-698dbb162d24" alt="pendulum" width="200">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Pendulum-no-text.gif</sub></sub>
</div>

>[!IMPORTANT]
>The stability of the $\large \left< 0,0 \right>$ equilibrium of $\large \vec{x}'(t)=A\vec{x}(t)$ depends entirely on the eigenvalues of $\large A$. If either of the eigenvalues is positive (or has a positive real part), the $\large \left< 0, 0 \right>$ equilibrium solution is *unstable*. If both eigenvalues (or their real part) are greater than or equal to 0, the solution is *stable*. 

# Additional Classifications

In addition to the big classification of stability, there are four types of equilibrium solutions for systems of DEs: nodes, saddles, spirals, and centers. Let's take a look at each one:

## Nodes

If both eigenvalues are real and have the same sign, the equilibrium is known as a <ins>node</ins>:
>* If $\large \lambda_1, \lambda_2 > 0$ we have an *unstable node* (also known as a *source*).
>* If $\large \lambda_1, \lambda_2 < 0$ we have a *stable node* (also known as a *sink*).

Here we see the phase portrait for an unstable node on the left and a stable node on the right:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/da6a0778-6566-45a9-99ff-0333cfca44f1" alt="unstableNode" width="400">
<img src="https://github.com/user-attachments/assets/9c45e386-1a72-4d37-8648-0d7b61338732" alt="stableNode" width="400">
</div>


## Saddles

If both eigenvalues are real with one positive and one negative, the equilibrium is known as a <ins>saddle</ins>. A saddle is unstable. Here we see the phase portrait for a saddle:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/e45ecae0-ee75-4adc-bcdd-1ee0cd761434" alt="saddle" width="400">
</div>

## Spirals

If the eigenvalues are complex $\large \lambda_{1,2}=\alpha\pm \beta i$, the equilibrium is known as a <ins>spiral</ins>:
>* If $\large \alpha > 0$ we have an *unstable spiral*.
>* If $\large \alpha < 0$ we have a *stable spiral*.

Here we see the phase portrait for an unstable spiral on the left and a stable spiral on the right:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/b98ccd0d-1558-40a6-8924-43089154fdf1" alt="unstableSpiral" width="400">
<img src="https://github.com/user-attachments/assets/698b512d-3f26-40ba-a02c-c4cd2e2530b7" alt="stableSpiral" width="400">
</div>

## Centers

If the eigenalues are strictly complex $\large \lambda_{1,2}=\pm \beta i$ (the real part is 0), the equilibrium is known as a <ins>center</ins>. A center is stable. Here we see the phase portrait for a center:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/13948742-f91c-4149-9c75-96c943020a21" alt="center" width="400">
</div>

# The Trace-Determinant Plane

As we see above, the full classification of the $\large \left< 0, 0 \right>$ equilibrium depends on the eigenvalues of $\large A$. Finding eigenvalues can be time consuming. If we only want the classification $\large \left< 0, 0 \right>$ equilibrium (and not the full solution of the system), we can use a trick to classify the solution quickly.

Notation: let us use $\large \Delta$ to denote the determinant of $\large A$ and $\large \tau$ as the trace of $\large A$ (recall: the trace of $\large A$ is the sum of the elements on its diagonal).

We will see in class that the combination $\large \tau^2-4\Delta$ is enough to classify the $\large \left<0 , 0 \right>$ equilibrium solution. This is good news because both $\large \tau$ and $\large \Delta$ are easy and quick to compute.

The diagram below, known as the *trace-determinant* plane, is our map to quick classification via $\large \tau$ and $\large \Delta$. 

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/5d9dc684-502a-421e-89d4-b4b62188ee23" alt="trace-determinant plane" width="600">

<sup><sup>Image from: https://commons.wikimedia.org/wiki/File:Stability_Diagram.png</sub></sub>
</div>

>[!NOTE]
>This diagram uses alternate popular names: source for an unstable node, sink for a stable node, spiral source for an unstable spiral, and spiral sink for a stable spiral.

The diagram takes a small bit of getting used to. Here's how to use it efficiently:

1. Find $\large \tau$ and $\large \Delta$
2. If $\Delta<0$, we have a saddle (unstable).
3. If $\Delta > 0$ and $\tau=0$, we have a center (stable).
4. If $\Delta > 0$ and $\tau>0$, we are on the unstable side of things. If $\Delta > 0$ and $\tau<0$, we are on the stable side of things. We still need to determine whether we have a node or a spiral:
>* If $\large \tau^2-4\Delta \ge 0 $, we have a node.
>* If $\large \tau^2-4\Delta < 0 $, we have a spiral.

In the video, we see how to quickly use the trace-determinant place to classify the $\large \left< 0, 0 \right>$ equilibrium solution of a linear system of DEs. 

<div align="center">
      <a href="https://youtu.be/iz99ah34Eg4">
     <img 
      src="https://github.com/user-attachments/assets/b7c4354c-0b05-482a-aed1-67ba2def5f00" 
      alt="trace determinant plane" 
      style="width:100%;">
      </a>
    </div>

# Section Outcomes

I can:
* Fully classify the $\large \left< 0, 0 \right>$ equilibrium solution of the linear system $\large \vec{x}'=A\vec{x}$, either by finding the eigenvalues of $\large A$ or by using the trace and the determinant of $\large A$. 
* Recognize from a phase portrait whether an equilibrium solution is stable or unstable and whether it is a node, saddle, spiral, or center.
* Sketch a phase portrait for an equilibrium of any of our classifications.