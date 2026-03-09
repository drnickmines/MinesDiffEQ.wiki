Last time, we saw how to solve the system $\large y'(t)=Ay(t)$ if $\large A$ has real eigenvalues. Today, we will tackle the complex case. 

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

<div style="background:#f6f8fa; padding:12px 18px; border-radius:6px; display:inline-block;">

$$
\large
\begin{align}
\vec{x}(t) &= c_1e^{\alpha t}\left(\vec{a}\cos(\beta t)-\vec{b}\sin(\beta t)\right)\\
& + c_2e^{\alpha t}\left(\vec{a}\sin(\beta t)+\vec{b}\cos(\beta t)\right)
\end{align}
$$

</div>

<div style="background:#eef6ff; border-left:4px solid #2f81f7; padding:16px; border-radius:6px;">

$$
\large
\begin{align}
\vec{x}(t) &= c_1e^{\alpha t}\left(\vec{a}\cos(\beta t)-\vec{b}\sin(\beta t)\right)\\
& + c_2e^{\alpha t}\left(\vec{a}\sin(\beta t)+\vec{b}\cos(\beta t)\right)
\end{align}
$$

</div>

<div style="background-color:#f6f8fa; padding:16px; border-radius:6px;">

$$
\large
\begin{align}
\vec{x}(t) &= c_1e^{\alpha t}\left(\vec{a}\cos(\beta t)-\vec{b}\sin(\beta t)\right)\\
& + c_2e^{\alpha t}\left(\vec{a}\sin(\beta t)+\vec{b}\cos(\beta t)\right)
\end{align}
$$

</div>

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



