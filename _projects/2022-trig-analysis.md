---
layout: project
title: Wind Turbine Blade Design
description: MAE 4272 Wind Turbine Design
image: /assets/images/windturbineimage.png
---

*MAE 4272 | Fall 2026 | Four-person team*

## Project Overview

Our team designed a three-blade, fixed-speed wind turbine to maximize average power across a specified wind-speed distribution. The design was constrained by a 6-inch blade span, a 2,000 rpm operating limit, brake torque capacity, and material strength.

## Design Process

We selected a design wind speed of 5.35 m/s using a Weibull wind distribution, then applied optimum rotor theory and NACA 4412 airfoil data to determine blade taper and twist. We used blade-element analysis to select a 1,290 rpm operating point and estimated a bending safety factor of approximately 14 before fabrication.

<img src="{{ '/assets/images/windone.png' | relative_url }}" alt="Wind turbine blade geometry" style="width: 100%; max-width: 800px; display: block; margin: 20px auto;">

## Testing & Results

We tested the 3D-printed blades in Cornell’s Big Blue wind tunnel at 3.75, 4.4, and 5.33 m/s, recording torque and rotational speed with LabVIEW during brake-load sweeps. Peak measured power was 0.54 W versus 3.55 W predicted, at 2,170 rpm rather than the target speed. The blades remained undamaged, but stalled before reaching the design speed. We identified low-Reynolds-number aerodynamic effects as the likely primary cause and proposed using representative airfoil data and greater stall margin in a redesign.

<img src="{{ '/assets/images/windtwo.png' | relative_url }}" alt="Predicted versus measured turbine power" style="width: 100%; max-width: 800px; display: block; margin: 20px auto;">

## My Contribution

I contributed to performance analysis by plotting power coefficient against rotor speed for the reference blade and evaluating discrepancies between our predicted and measured performance. I also helped write the final report and prepare the presentation.
