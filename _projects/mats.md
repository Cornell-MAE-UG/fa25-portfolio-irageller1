---
layout: project
title: Torque Wrench Design and Analysis
description: Creating a vaiable torque wrench
technologies: [Mechanical Design]
image: /assets/images/radio-machine.jpg
show_header_image: false
---

<div class="project-jump-box">
  <p><strong>Contents (clickable)</strong></p>
  <ul class="project-jump-outline">
    <li><a href="#client-pitch">Base Design</a></li>
    <li><a href="#functional-prototype">My Design</a></li>
    <li><a href="#client-report">Reflection</a></li>
  </ul>
</div>

<p class="odp-intro">
As a class, we were tasked with analyzing a base torque wrench design both with analytical calculations and FEA, then to come up with our own design to meet specific constraints and valadate with analytical calculations and FEA.
</p>

<div class="odp-page" markdown="1">

<hr class="section-divider" />

<h2 id="client-pitch">Base Design</h2>

<h3 id="proposed-statement">Hand Calculations</h3>

The analysis done on the provided base design is carried out by the MATLAB script shown below. It takes the wrench design's length of 16", width of 0.45" and thickness of 0.5", and applies a torque of 600 in-lbf. For the analysis, the wrench is treated as a beam in pure bending, ignoring any stress concentrations created by the true boundary conditions.


**MATLAB Hand Calculations:** 

```matlab
% Script formatting made nicer by ChatGPT

clear; clc;

%% Material and Geometry Inputs  

name = 'M42 Steel';  % Material name  

M = 600;             % Maximum torque (in-lbf)  
L = 16;              % Length to load application (in)  
h = 0.45;            % Width (in)  
b = 0.5;             % Thickness (in)  

E = 32E6;            % Young's modulus (psi)  
nu = 0.29;           % Poisson's ratio  
su = 370E3;          % Yield or ultimate strength (psi)  
KIC = 15E3;          % Fracture toughness (psi*sqrt(in))  
sfatigue = 150E3;    % Fatigue strength at 10^5 cycles, R = -1 (psi)  

%% Design Requirements  

a = 0.04;            % Assumed crack depth (in)  
Y = 1.12;            % Edge crack geometry correction factor  

delta_min = 1;       % Minimum required deflection (in)  
Xo = 2;              % Required strength safety factor  
XK = 2;              % Required crack growth safety factor  
XS = 1.5;            % Required fatigue safety factor  

%% Cross-Sectional Properties  

A = b*h;             % Cross-sectional area (in^2)  
I = b*h^3/12;        % Area moment of inertia (in^4)  
c = h/2;             % Distance to outermost fiber (in)  

%% Stress and Deflection Analysis  

F = M/L;                       % Applied force (lbf)  
delta = F*L^3/(3*E*I);         % Load point deflection (in)
sigma_max = M*c/I;             % Maximum normal stress (psi)  

%% Strength Analysis  

SF_strength = su/sigma_max;  

%% Crack Growth Analysis  

KI = Y*sigma_max*sqrt(pi*a);
SF_crack = KIC/KI;  

%% Fatigue Analysis  

% Fully reversed loading (R = -1)  
sigma_a = sigma_max;  
sigma_m = 0;  

SF_fatigue = sfatigue/sigma_a;  

%% Margins of Safety  

MS_deflection = delta/delta_min - 1;  
MS_strength = SF_strength/Xo - 1;  
MS_crack = SF_crack/XK - 1;  
MS_fatigue = SF_fatigue/XS - 1;  

%% Outputs  

fprintf('Material: %s\n\n', name);  

fprintf('Stress and deflection analysis\n\n');  

fprintf('load point deflection = %.3f in', delta);  
if delta < delta_min  
    fprintf('  (fails this criterion)');  
end  
fprintf('\n');  

fprintf('max normal stress = %.2f ksi\n', sigma_max/1000);  

fprintf('\nSafety factor results\n\n');  

fprintf('safety factor for strength = %.2f', SF_strength);  
if SF_strength < Xo  
    fprintf('  (fails this criterion)');  
end  
fprintf('\n');  

fprintf('safety factor for crack growth = %.2f', SF_crack);  
if SF_crack < XK  
    fprintf('  (fails this criterion)');  
end  
fprintf('\n');  

fprintf('safety factor for fatigue = %.2f', SF_fatigue);  
if SF_fatigue < XS  
    fprintf('  (fails this criterion)');  
end  
fprintf('\n');  

%% Overall Design Evaluation  

fprintf('\nMargins of safety\n\n');  

fprintf('Deflection margin = %.3f\n', MS_deflection);  
fprintf('Strength margin   = %.3f\n', MS_strength);  
fprintf('Crack margin      = %.3f\n', MS_crack);  
fprintf('Fatigue margin    = %.3f\n', MS_fatigue);  

if all([MS_deflection, MS_strength, MS_crack, MS_fatigue] >= 0)  
    fprintf('\nDESIGN PASSES ALL REQUIREMENTS\n');  
else  
    fprintf('\nDESIGN FAILS REQUIREMENTS\n');  
end  
```


**Script output:**

```text
Material: M42 Steel  

Stress and deflection analysis  

load point deflection = 0.421 in  (fails this criterion)  
max normal stress = 35.56 ksi  

Safety factor results  

safety factor for strength = 10.41  
safety factor for crack growth = 1.06  (fails this criterion)  
safety factor for fatigue = 4.22  

Margins of safety  

Deflection margin = -0.579  
Strength margin   = 4.203  
Crack margin      = -0.469  
Fatigue margin    = 1.812  

DESIGN FAILS REQUIREMENTS  
```

So, as shown above the maximum normal stress is 35.56 ksi (which provides a SF for yield of >2) and a deflection of 0.421in.

**FEA Output**

The FEM deformation result below confirms that the wrench doesn't have enough defelction.

<div class="odp-breakout">
    <img src="{{ '/assets/images/BaselineDeformation.png' | relative_url }}" alt="ANSYS Deformation" class="center-image odp-hero-image" width="40%"/>
</div>

The FEM result below shows the normal stress in the wrench. The max stress shown here is much larger than that from the hand calculations.

<div class="odp-breakout">
    <img src="{{ '/assets/images/BaselineStress.png' | relative_url }}" alt="ANSYS Normal Stress" class="center-image odp-hero-image" width="40%"/>
</div>

Combined summary: max stress of 96ksi, and max deflection of 0.4667in.

<hr class="subsection-divider" />

<h3 id="questions">Questions:</h3>

1. **How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

The FEM and hand calculated maximum normal stresses are significantly different. Finding the percent difference:

`|(35.6-96.2)/([35.6+96.2]/2)| * 100% = 92%`

This large difference is due to the stress concentrations that reveal themselves through the the FEM. Because of the sharp corners of the wrench with no fillet, there is an immense stress concentration that wasn't accounted for in the simple hand calculation.

2. **How do the FEM and hand calculated displacements compare? If they differ, why?**

These values are similar, but but them FEM displacement is slightly larger. Finding the percent difference:

`|(0.42-0.47)/([0.42+0.47]/2)| * 100% = 10%`

This is much less of a difference than before, and the under estimation of the hand calculations is likely due to the fact that it doesn't account for deflection from shear stress. Also, the difference in the modeling of the boundary conditions likely contributed to the difference.

<hr class="subsection-divider" />

<hr class="section-divider" />

<h2 id="functional-prototype">My Design</h2>

**Final design**

Here is the final design of my wrench and a drawing with key dimensions. This geometry was the result of iteration on the original design, but with the material described below. This provides >1in of deflection, and keeps the FOS against yield above 2. The extra material in a circle around the drive enables a larger fillet radius off of the drive and decrease the stress concentration.

<div class="odp-breakout">
    <img src="{{ '/assets/images/cadflic.png' | relative_url }}" alt="CAD picture" class="center-image odp-hero-image" width="40%"/>
</div>
<div class="odp-breakout">
    <img src="{{ '/assets/images/Dimensions.png' | relative_url }}" alt="Drawing Picture" class="center-image odp-hero-image" width="40%"/>
</div>

**Material**

The material used for my wrench design is Ti-6Al-4V, cast. This was selected due to its high strength to weight ratio, to help pass yield margins, and then its low stiffness compared to steel, so it achieves the desired deflection. Additionally, it being a cast material makes it easy to mass manufacture. Lastly, this material is very strong against fatigue and fracture failure to help pass those requirements.

**Hand Calculations**

New Matlab input into the script above:  

```matlab
name = 'Cast Ti-6Al-4V';  

M = 600;  
L = 16;  
h = 0.40;  
b = 0.50;  

E = 16.7E6;  
nu = 0.34;  
su = 114E3;       % Yield strength  
KIC = 94.2E3;     % Fracture toughness  
sfatigue = 92E3;  % Conservative fatigue strength  

a = 0.04;  
Y = 1.12;  
```

Output:  

```text
Material: Cast Ti-6Al-4V  

Stress and deflection analysis  

load point deflection = 1.150 in  
max normal stress = 45.00 ksi  

Safety factor results  

safety factor for strength = 2.53  
safety factor for crack growth = 5.27  
safety factor for fatigue = 2.04  

Margins of safety  

Deflection margin = 0.150  
Strength margin   = 0.267  
Crack margin      = 1.636  
Fatigue margin    = 0.363  

DESIGN PASSES ALL REQUIREMENTS  
```

**Diagram of FEA**

The image below shows how the boundary conditions and loads were set up for the FEM. At location A (yellow) a displacement of 0in is enforced in all directions. At location B (red) a 37.5lbf load is applied, as the lever arm is still 16in.

<div class="odp-breakout">
    <img src="{{ '/assets/images/setup.png' | relative_url }}" alt="FEA Setup" class="center-image odp-hero-image" width="40%"/>
</div>

**Contour plot from FEA**

The image below is the contour plot of normal stress. Stress at various point along the length of the wrench match up with values that can be found from beam bending stress hand calculations. The stress concentration at the drive have been significantly reduced, but the stress is still higher than expected, but the margins are positive.

<div class="odp-breakout">
    <img src="{{ '/assets/images/myStress.png' | relative_url }}" alt="custom stress" class="center-image odp-hero-image" width="40%"/>
</div>

**FEA summary**

See above for the stress contour. Below is the deflection result, which illustrates acceptable deflection.

<div class="odp-breakout">
    <img src="{{ '/assets/images/myDeformation.png' | relative_url }}" alt="custom deformation" class="center-image odp-hero-image" width="40%"/>
</div>

Combined summary: max stress of 76ksi, and max deflection of 1.1392in. All requirements are met.

**Weight, Cost, and Environment**

From solidworks, the volume of the wrench is 3.87 in^3. From granta, the material is 0.16 lb/in^3. So the wrench weighs 0.62 lb. 

Based on the cost of 11.6 $/lb, the wrench costs $7.18.

The material can be recycled

The material has excelent metal casting ability (which is how it would be made), and it also is machinable if needed.

The material is excellently corrosion resistant against fresh and salt water, weak acids, weak alkalis, and organic solvents.


<hr class="subsection-divider" />

<h2 id="client-report">Reflection</h2>

1. **What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

I would want to consider the ergonomics of the handle of the design. Being able to survive mechanically is the bare minimum in terms of consumer products, so people won't buy my design if it isn't comforatable and easy to use. So, I would look into how to incorporate a more rounded handle into the design potencially with a rubber sleave.

2. **What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

I would need to learn a lot more about the casting process to make this wrench on a large scale. I would need to learn how to make the negative molds, and then ensure that my casting process is good enough that there are minimal voids and other casting defects.

3. **Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

If my job depended on it, I would ask people I know who have the knowledge I'm missing. If I couldn't get all of the info I needed from that, I would also likely get a textbook on casting to make sure that all of the knowledge I need about casting and its typical processes are available to me.

4. **As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is essential for engineers for two main reasons. First, there is an infinite amount of processes and methods that are the best approach for a given situation, so its imposible to ever know everything about everything. Second, there is constantly new methods and materials being developed, so to make sure you are using the best method for a given process you need to be constantly learning to stay up to date.