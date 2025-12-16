A <ins>mathematical model</ins> is an equation attempting to describe some behavior. Many models in science, engineering, and economics are DEs. In this section, we look at models involving first order DEs. 

>[!NOTE]
>Today, we only create and discuss the models. We will learn to solve them in Chapters 2 and 3.

Newton's 2nd Law $\large F = mx''$ is a mathematical model attempting to describe the reaction of an object to an applied force. It happens to be a very good model, meaning it accurately describes the phenomenon in question. 

# Population Models

How do popoulations grow? If there are a lot of people, the population grows quickly. If there are few people, it grows slowly. With this in mind, we model population growth rates as proportional to the population:

$$\large P'(t) = kP(t)$$

In English, the equation above reads: "The rate of change of the population at time $\large t$ is proportional to the population itself at time $\large t$." 

# Decay

What if a quantity decays in proportion to the amount present? We get

$$\large P'(t) = -kP(t)$$

This may model radioactive decay, the amount of medicine in the bloodstream, or the charge on a capacitor.

# Newton's Law of Heating/Cooling

Newton hypothesized that the temperature of an object will grow/decay at a rate proportional to the _difference_ between the temperature of the object and the temperature of its surroundings. 

See if you can turn the sentence above into a DE...

<details>
  <summary>Click to see the DE</summary>


<p>&nbsp;</p>

  <div align="center">

  $$\large T'(t)=k\left(T(t)-T_{\text{surroundings}}\right)$$

  </div>

<p>&nbsp;</p>
</details>
 