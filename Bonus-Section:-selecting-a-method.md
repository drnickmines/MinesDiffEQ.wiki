We have learned four methods for solving first order DEs:

* Separation of variables
* Integrating factors
* Method of undetermined coefficients (MUC)
* Bernoulli transformation

This page is dedicated to helping us decide which technique to use. Here is our decision flowchart:

<p align="center">
  <img src="https://github.com/user-attachments/assets/2ffc2c27-40cf-43e9-a34e-5800211fdb69" 
       alt="Flow Chart" 
       width="1000">
</p>

The flow chart may look intimidating...in reality, with enough practice (the practice from in class problems and HW should be sufficient, but you can get a bit more using old exams) this will be internalized and automatic.

# Multiple Options and Advice

There are various boxes in the flow chart that suggest multiple possible approaches. This is true. In general, we suggest the following:

* If MUC is an option, choose MUC. It's the easiest method for most first order DEs.
* If a DE just doesn't fit the $\large y'+p(t)y=q(t)y^n$ or $\large y'+p(t)y=q(t)$ forms, it is probably separable, and we should work towards separating the variables.

# Tank Mixing

Our tank mixing problems all take one of two forms:

* If the fluid flow rate into the tank equals the fluid flow rate out, our tank DE will have a form like this:

$$\large A'(t) = 6-\frac{2A}{75}$$

* If the fluid flow rate into the rank is not equal to the flow rate out (the volume in the tank is either increasing or decreasing), our tank DE will have a form like this:

$$\large A'(t) = 6-\frac{4A}{150-2t}$$

Since the second scenario should only be done with integrating factors (it could be approached with separation of variables, but it's messier), we recommend just using integrating factors on all tank mixing problems.

# Quiz