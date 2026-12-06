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


**MATLAB:** 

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

**FEA Output**

The FEM deformation result below confirms that the wrench doesn't have enough defelction.

<div class="odp-breakout">
    <img src="{{ '/assets/images/BaselineDeformation.png' | relative_url }}" alt="ANSYS Deformation" class="center-image odp-hero-image" width="40%"/>
</div>

The FEM result below shows the normal stress in the wrench. The stress shown here is much larger than that from the hand calculations.

<div class="odp-breakout">
    <img src="{{ '/assets/images/BaselineStress.png' | relative_url }}" alt="ANSYS Normal Stress" class="center-image odp-hero-image" width="40%"/>
</div>

<hr class="subsection-divider" />

<h3 id="questions">Questions:</h3>

1. **How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

   Answer

2. **How do the FEM and hand calculated displacements compare? If they differ, why?**

   Answer


<hr class="subsection-divider" />

<hr class="section-divider" />

<h2 id="functional-prototype">My Design</h2>

**Final design**

Here is the final design of my wrench and a drawing with key dimensions

<div class="odp-breakout">
    <img src="{{ '/assets/images/cadflic.png' | relative_url }}" alt="CAD picture" class="center-image odp-hero-image" width="40%"/>
</div>
<div class="odp-breakout">
    <img src="{{ '/assets/images/Dimensions.png' | relative_url }}" alt="Drawing Picture" class="center-image odp-hero-image" width="40%"/>
</div>

**Material**

explain material used and properties

**hand calcs**

New Matlab input:  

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

The image below shows the setup for the FEA

<div class="odp-breakout">
    <img src="{{ '/assets/images/setup.png' | relative_url }}" alt="FEA Setup" class="center-image odp-hero-image" width="40%"/>
</div>

**Contor plot from fea**

The image below confirms there is acceptable deflection

<div class="odp-breakout">
    <img src="{{ '/assets/images/myDeformation.png' | relative_url }}" alt="custom deformation" class="center-image odp-hero-image" width="40%"/>
</div>

The image below confirms that the FOS > 2

<div class="odp-breakout">
    <img src="{{ '/assets/images/myStress.png' | relative_url }}" alt="custom stress" class="center-image odp-hero-image" width="40%"/>
</div>

**fea summary**

put in cad photo

**weight and such**



<hr class="subsection-divider" />

<h2 id="client-report">Reflection</h2>

1. **What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

   Answer

2. **What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

   Answer

3. **Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

   Answer

4. **As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

   Answer
