Back in Section 1.3, we developed DE models for population growth, radiactive decay, heating/cooling, disease spread, and tank mixing. Now that we have the tools to solve the DEs involved, we will return to the models. In this section, we focus on the linear models (growth/decay, heating/cooling, and tank mixing).

There could be many questions of interest for a modeling situation: Can we land this rover on Mars? Will a vaccination campaign prevent an epidemic? In our homework and on tests, we will primarily do problems like the following heating/cooling question:

<div align="center">
      <a href="https://youtu.be/nMH-pQQHh6o">
     <img 
      src="https://img.youtube.com/vi/nMH-pQQHh6o/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

>[!NOTE]
>We see in the video a multistep process:
>1. Formulate the model (write down the DE)
>2. Solve the DE.
>3. Use the extra information given in the problem to find the rate constant (the constant of proportionality in the model).
>4. Use the IC to find the constant.
>5. Use the solution to answer whatever question was asked.

# Solution techniques

We have three techniques that *may* work for a linear DE: separation of variables, integrating factors, and MUC. Think about each of our models; which technique(s) will work to solve this model?

* Growth/decay: $\large y'=ky$. 

<details> 
  <summary>What techniques can we use (click to see the answer)? </summary>

<br>
<p align="center">
   Answer: All three can be used (I prefer separation of variables).
</p>

</details>

* Heating/cooling: $\large T'=k(T-T_{\text{surrounding}})$

<details> 
  <summary>What techniques can we use (click to see the answer)? </summary>

<br>
<p align="center">
   Answer: All three can be used (I prefer separation of variables).
</p>

</details>

* Tank mixing with equal flow rates in and out: $\large A'=a-b\frac{A}{c}$

<details> 
  <summary>What techniques can we use (click to see the answer)? </summary>

<br>
<p align="center">
   Answer: All three can be used (I prefer integrating factors).
</p>

</details>

* Tank mixing with unequal flow rates in and out: $\large A'=a-b\frac{A}{c-dt}$

<details> 
  <summary>What techniques can we use (click to see the answer)? </summary>

<br>
<p align="center">
   Answer: Only integrating factors can be used (it is not separable for separation of variables, and it does not have constant coefficients for MUC).
</p>

</details>

# Section Outcomes

I can:
* Formulate and solve first order linear models (groth/decay, heating/cooling, and tank mixing).
* Answer questions about the solutions (interpret solutions in context of the physical problem).


