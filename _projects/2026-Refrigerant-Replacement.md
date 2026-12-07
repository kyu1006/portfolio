---
layout: project
title: Automobile Air-Conditioning System
description: Analyzing the changes that occur in an automobile's air-conditioning system when its refrigerant is changed from R-134a to R-1234yf.
technologies:
  - Table values from textbooks
featured: false   # change to true to always show this project on your home page
image: /assets/images/refrig-replacement-project/refrig-front-cover.png
imagealt: An image showcasing a car's air-conditioning system at work.
---

As a culminating project in my ENGRD 2210: Thermodynamics class, I am tasked to identify and analyze the changes that occur when the refrigerant for an automobile's air-conditioning system is changed from R-134a to R-1234yf. 

For this project, the calculations for the R-134a refrigerant's pressure and relevant values are given, and I have to find the operating conditions and performance of the R-1234yf replacement system. In addition, I am also told the following assumptions, conditions, and fixed design parameters about the air-conditioning system:

- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated liquid leaves the condenser (zero liquid subcooling).
- The expansion valve is isenthalpic: h4 = h3
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

| Parameter | Specified Value for R-134a and R-1234yf systems |
| --- | --- |
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 ºC |
| Condenser saturation temperature | 50 ºC |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency | 0.75 |
| Expansion valve | Isenthalpic |

**R-134a's State Properties**

| State | Description | **P** (bar abs) | **T** (ºC) | **h** (kJ/kg) |
| --- | --- | --- | --- | --- |
| 1 | Saturated vapor, compressor inlet | 3.626 | 5 | 250.665 |
| 2s | Isentropic compressor outlet | 13.189 | - | 277.33
| 2 | Actual compressor outlet | 13.189 | - | 286.22 |
| 3 | Saturated liquid, condenser outlet | 13.189 | 50 | 121.465 |
| 4 | Expansion-valve outlet | 3.626 | - | 121.465 |

**R-134a's Baseline Summary**

| **Quantity** | **R-134a result** |
| --- | --- |
| Evaporator Pressure (bar absolute) | 3.626 |
| Condenser Pressure (bar absolute) | 13.189 |
| Refrigeration Effect (kJ/kg) | 129.20 | 
| Refrigerant Mass Flow Rate (kg/s) | 0.05031 |
| Compressor Discharge Enthalpy (kJ/kg) | 286.22 |
| Compressor Power (kW) | 1.79 |
| Cooling COP | 3.63 |
| Condenser Heat Rejection (kW) | 8.29 |
| Compressor Inlet Volume Flow (m^3/h) | 10.19 |
| Compressor Pressure Ratio | 3.64 |

**Part A: Determining the R-1234yf's operating pressures**

Here, I started to calculate the operating values and performance for R-1234yf, the replacement refrigerant. 

First, I determined R-1234yf's operating pressures from the given R-1234yf saturated-temperature tables: 

| Type of Operating Pressure | Value |
| --- | --- |
| Evaporator Pressure at 5 ºC | 3.73 bars |
| Condenser Pressure at 50 ºC | 13.02 bars |

These pressures then gave me the compressor pressure ratio of 3.49, which is less than the compressure pressure ratio of 3.64 for R134a. The work for this part is shown below:

![Photo of Given Design Parameters]({{ "/assets/images/refrig-replacement-project/refrig-parta3.png" | relative_url }}){: .inline-image-c } 

**Part B: Determining the four thermodynamic states**

In this section, I proceeded to determine specific state values for R-1234yf for states 1, 3, 4, 2s, and 2. My work is shown below:

![Photo of Given Design Parameters]({{ "/assets/images/refrig-replacement-project/refrig-partb.png" | relative_url }}){: .inline-image-c } 

Therefore:

**R-1234yf's State Properties**

| State | Description | **P** (bar abs) | **T** (ºC) | **h** (kJ/kg) | **s** (kJ/kgK) | **v** (m^3/kg) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 | 366.50 | 1.599 | 0.0482 |
| 2s | Isentropic compressor outlet | 13.02 | - | 388.32 | 1.599 | 0 |
| 2 | Actual compressor outlet | 13.02 | - | 395.59 | - | - |
| 3 | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85 | - | - |
| 4 | Expansion-valve outlet | 3.73 | 5 | 121.465 | - | - |

**Part C: Calculating R-1234yf's system performance**

In this section, I proceeded to calculate the performance of R-1234yf by determining the refrigeration effect, required refrigerant mass flow rate, compressor power, cooling COP, condenser heat-rejection rate, and compressor inlet volumetric flow rate. My work is attached below:

![Photo of Given Design Parameters]({{ "/assets/images/refrig-replacement-project/refrig-partc1.png" | relative_url }}){: .inline-image-c } 

![Photo of Given Design Parameters]({{ "/assets/images/refrig-replacement-project/refrig-partc2.png" | relative_url }}){: .inline-image-c } 

Below is a table that puts the performance of R-134a and R-1234yf side by side for better visual comparison:

| **Quantity** | **R-134a** | **R-1234yf** |
| --- | --- | --- |
| Evaporator Pressure (bar absolute) | 3.626 | 3.49 |
| Condenser Pressure (bar absolute) | 13.189 | 13.02 |
| Refrigeration Effect (kJ/kg) | 129.20 | 96.65 |
| Refrigerant Mass Flow Rate (kg/s) | 0.05031 | 0.067 |
| Compressor Discharge Enthalpy (kJ/kg) | 286.22 | 395.59 |
| Compressor Power (kW) | 1.79 | 1.956 |
| Cooling COP | 3.63 | 3.32 |
| Condenser Heat Rejection (kW) | 8.29 | 8.456 |
| Compressor Inlet Volume Flow (m^3/h) | 10.19 | 11.52 |
| Compressor Pressure Ratio | 3.64 | 3.49 |

**Part D: Evaluating the Conversion**

In this final part, I compared the R-1234yf values and performance data with the R-134a baseline by finding the percent change for these values: required refrigerant mass flow rate, compressor inlet volumetric flow rate, compressor power, cooling COP, required condenser heat-rejection, and operating pressures. 

*These calculated percent changes are the required changes needed to convert the air-conditioning system from using R-134a to R-1234yf:*  

![Photo of Given Design Parameters]({{ "/assets/images/refrig-replacement-project/refrig-partd.png" | relative_url }}){: .inline-image-c } 

![Photo of Given Design Parameters]({{ "/assets/images/refrig-replacement-project/refrig-partd8.png" | relative_url }}){: .inline-image-c } 




