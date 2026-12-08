---
layout: project
title: Lightweight Pedestrian Truss Bridge Design
description: Class project for ENGRD 2020
technologies:
  - None
featured: true   # change to true to always show this project on your home page
image: 	/assets/images/bridge1.png
imagealt: Pratt pedestrian truss bridge design
---

## Project Overview

As part of ENGRD 2020: Statics and Mechanics of Solids at Cornell University, I designed a lightweight pedestrian truss bridge to span a narrow gorge in Ithaca, New York. The objective was to minimize the structural mass while supporting a pedestrian load of 30 kN, maintaining a minimum factor of safety of 2.0, and limiting vertical deflection to 25 mm.

## Design Process

Throughout this project, I compared different truss configurations, materials, and cross-sectional geometries to determine an efficient structural design. I used static equilibrium, axial stress analysis, Euler buckling, and the unit-load method to evaluate the structural performance of the bridge.

The final design consists of two symmetrical Pratt trusses constructed from ASTM A36 steel with hollow rectangular cross sections.

## Final Design and Results

The Pratt truss configuration was selected to reduce the risk of buckling in longer diagonal members. Hollow rectangular cross sections were selected because they provide buckling resistance while reducing structural mass by approximately 74.8% compared to solid rectangular cross sections.

| Parameter | Final Design | Requirement |
|---|---:|---:|
| Bridge span | 12 m | 12 m |
| Truss height | 2.5 m | 2–3 m |
| Bridge width | 2 m | 2 m |
| Pedestrian load | 30 kN | 30 kN |
| Minimum factor of safety | 2.58 | 2.0 |
| Vertical deflection | 1.97 mm | Maximum 25 mm |
| Total truss mass | 409.17 kg | Minimize |

The final design satisfies all specified requirements within the planar truss model. Further optimization could involve using smaller cross sections for members experiencing tension or relatively small compressive forces.

## Engineering Design and Calculations

The following PDF documents my design process, including:

- Preliminary sketches and truss configuration selection
- Dimensioned drawings and free-body diagrams
- Member force analysis
- Material and cross-sectional geometry comparisons
- Structural rigidity verification
- Structural mass and self-weight calculations
- Yielding and buckling analyses
- Vertical deflection analysis
- Design iterations and final engineering drawings
- Engineering recommendations

[View Complete Engineering Design Report (PDF)](https://aj686-bot.github.io/portfolio/assets/portfolio_final.pdf)

## Computational Analysis

The actual and virtual member forces were calculated using static equilibrium equations. Google Sheets was then used to organize these values and calculate the vertical deflection of the bridge using the unit-load method. The complete spreadsheet, including the formulas and intermediate calculations, is linked below for reference and verification.

[View Structural Analysis and Deflection Spreadsheet](https://drive.google.com/file/d/1y7oW1v6q-0OZUCFw5bGdIVJjY47iboG3/view?usp=sharing)
