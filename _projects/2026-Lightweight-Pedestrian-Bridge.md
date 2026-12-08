---
layout: project
title: Lightweight Pedestrian Bridge
description: Designed a truss assembly and configuration for a lightweight pedestrain bridge over a narrow bridge in Ithaca, NY.
technologies:
  - Table values from textbooks
featured: false   # change to true to always show this project on your home page
image: /assets/images/bridge-project/bridge-front-cover.png
imagealt: A picture that demonstrates how my designed bridge is supposed to look like in real life.
---

As a culminating project in my ENGRD 2020: Statics and Mechanics of Materials class, I was hired to design a lightweight pedestrain bridge over a narrow gorge in Ithaca, NY. The goal of this project is to design a suitable truss assembly, such as each truss member's length, cross sectional area, and material, while minimizing the weight of the entire bridge. 

For this project, I was given the following parameters:

![Photo of Given Design Parameters]({{ "/assets/images/bridge-project/bridge-design-requirements.png" | relative_url }}){: .inline-image-c } 

From here, I researched possible bridge designs that are suitable for lightweight pedestrian bridges and found the following bridge configurations:

<p align="center">
  <img src="/assets/images/bridge-project/bridge-config-examples.png" alt="Photo of Examplar Bridge Configurations" width="500">
</p>

Out of all the above examplar design configurations, I chose to utilize the Pratt configuration on the top left corner. I chose this configuration because it is a fairly simple design that can cut down weight but still be stable.

In accordance with the given design parameters, the below showcases a preliminary sketch of the bridge with its dimensions and rough appearance with the truss members:

<p align="center">
  <img src="/assets/images/bridge-project/bridge-initial-sketch.png" alt="Photo of Initial Bridge Sketch/Design" width="500">
</p>

Calculations for the reaction forces at the supports using force and moment equilibriums:

<p align="center">
  <img src="/assets/images/bridge-project/bridge-reactionforcesfbd.png" alt="Reaction Force Calculations" width="500">
</p>

Then, I drew another FBD that is focused on the truss assembly and found the tension and compression forces in each member using force equilibrium and the method of joints. Since I chose a symmetrical design and divided the bridge into 6 parts of equal length (2 meters), each downward force at the truss joints is 4.29 N. In addition, there is also the maximum downward load of 30 N. For this project, I defined tension as positive and compression as negative. 

![Photo of Reaction Force Calculations]({{ "/assets/images/bridge-project/bridge-trussforces1.png" | relative_url }}){: .inline-image-c } 

![Photo of Reaction Force Calculations]({{ "/assets/images/bridge-project/bridge-trussforces2.png" | relative_url }}){: .inline-image-c } 

Since the bridge is symmetrical with even force loadings, the tension and compression on one side has to be equal to the tension and compression of the other side. Below is a table that demonstrates the tension and compression forces existing within each truss member:

| Truss | Force (kN) | Force Type |
| --- | --- | --- |
| DC | 15.15 | Compression |
| EC | 10.71 | Tension |
| GE | 10.71 | Tension |
| DE | 4.29 | Tension |
| DF | 17.13 | Compression |
| GD | 9.08 | Tension |
| **IG** | **17.13** | **Tension** |
| FG | 2.13 | Compression |
| IF | 3.01 | Tension
| **HF** | **19.26** | **Compression** |
| IH | 0 | Zero force member | 

From this, the greatest tension load came out to be **17.13 kN** while the greatest compression load came out to **19.26 kN.** Knowing the greatest tension and compression loads in the entire truss assembly, this information is then used to find the actual dimensions of each truss member that is either undergoing tensile or compressive forces. 

- Structural Steel (ASTM-A36) was chosen to be the primary material for all the truss members since it offers an affordable, easy-to-fabricate steel with dependable strength for a lightweight pedestrian bridge, with a:
  - Yield Stress of 250 MPA
  - Young's Modulus of 200 GPA
  - Density of 7,860 kg/m^3

Below are calculations to finding the truss dimensions through the factor of safety, yielding stress, as well as buckling considerations; for this calculation, a square cross sectional area for the truss members is assumed. 
*While the FOS is very high right now, there is more elaboration and discussion of this later.*

![Photo of Truss Dimension Calculations]({{ "/assets/images/bridge-project/bridge-trussdimensioncalcs.png" | relative_url }}){: .inline-image-c } 

**Area: 0.003081 m^2**
- **b = h = 0.0555 m**

As shown, since the maximum buckling load with the calculate truss areas is way bigger than the maximum compressive load of 17.13 kN, there is little concern of buckling and thus the current dimension of the truss works so far for both members undergoing tensile and compressive loads.

Now that we have the maximum tensile and compressive loads in each member and the cross sectional area dimensions of each member, the uni-load method is used to address the bridge's maximum deflection of 25 mm. Using the current cross sectional area dimensions and the formula for uni-load method, we use this to find if the current dimensions will yield a vertical deflection of less than 25 mm or if it will go beyond 25 mm and fail. 

First, method of joints is used to find the uni-tensile and compressive loads:

![Photo of Uniload Method Calculations]({{ "/assets/images/bridge-project/bridge-uniloadcalc1.png" | relative_url }}){: .inline-image-c } 

Then, applying the uni-load formula to find the theoretical deflections based on current calculated truss cross sectional area dimensions:

![Photo of Uniload Method Calculations]({{ "/assets/images/bridge-project/bridge-uniloadcalc2.png" | relative_url }}){: .inline-image-c } 

As shown, since the theoretical vertical deflection from the calculated truss cross sectional area dimensions is way smaller than 25 mm, there is also little concern of the bridge failing due to vertical deflections that exceeds the limit.

Since the area and dimensions of each individual truss has been determined, we move on to finding the weight of the entire bridge using the density of structural steel and volume of each part of the bridge:

![Photo of Weight Calculations]({{ "/assets/images/bridge-project/bridge-weightcalcs.png" | relative_url }}){: .inline-image-c } 

Since the overall weight, including the walkway and other side's trusses, is 7905.699 kg, this design is feasible for a small pedestrian bridge.

**Final truss design and configurations**

![Photo of Weight Calculations]({{ "/assets/images/bridge-project/bridge-finaltrussconfig.png" | relative_url }}){: .inline-image-c }

| **Parameter** | **Value** |
| --- | --- |
| Length of Horizontal & Vertical Trusses | 2m |
| Length of Diagonal Trusses | 2.83m |
| Cross Sectional Area (Square) | 0.003081 m^2 |

**Future Considerations and Recommendations:**
- Going back to the high FOS, in the future, more materials other than structural steel should be considered to obtain a FOS that is not overly large like 45 while outputting a reasonable cross sectional area for each truss member. 
- For maximum safety during the Ithaca seasonal temperature changes, sealants should be incorporated into the walkway/bridge body to account for thermal expansion. 