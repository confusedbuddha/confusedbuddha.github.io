---
layout: page
title: 9.25 MW Wind Turbine Tower Design & FEA
description: Structural optimization and Ansys FEA of a 525 ft tapered steel wind turbine tower and bolted base flange
img: assets/img/me408_windturbine_tower.png
importance: 2
category: work
related_publications: false
---

<style>
  @import url("https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400..700;1,400..700&display=swap");

  body {
    background-color: #d7bfdc !important;
    font-family: "Lora", serif !important;
  }

  body, h1, h2, h3, h4, p, li, strong, b, th, td, .post-description, .caption {
    color: #1c1c1d !important;
  }

  table, th, td {
    border-color: #7a5c85 !important;
  }

  .post-header a, article a {
    color: #3b1d5e !important;
    text-decoration: underline;
  }
</style>

<div class="row mt-3 justify-content-center">
<div class="col-sm-8 mt-3 mt-md-0">
{% include figure.liquid loading="eager" path="assets/img/me408_windturbine_tower.png" title="Wind Turbine Tower Thermal Deformation" class="img-fluid rounded z-depth-1" %}
</div>
</div>
<div class="caption">
Directional thermal deformation of the 525 ft wind turbine tower at 115°F (1.15 in max vertical expansion).
</div>

Designed and optimized a 525-foot tapered tubular steel tower and bolted base flange for a 9.25 MW onshore wind turbine, balancing material and weight reduction against strict structural, buckling, and modal safety requirements. Using analytical hand calculations alongside Ansys FEA (shell modeling for the full tower and 3D solid modeling for the base plate), our team validated the structure under normal (70 mph) and extreme (135 mph) wind loads across a -10°F to 115°F operating temperature range.

<div class="row mt-3 justify-content-center">
<div class="col-sm-8 mt-3 mt-md-0">
{% include figure.liquid loading="eager" path="assets/img/turbine_deflection.png" title="Extreme Weather Tower Deflection" class="img-fluid rounded z-depth-1" %}
</div>
</div>
<div class="caption">
Tower deflection contour under extreme wind loading (135 mph at -10°F), reaching a maximum tip deflection of 16.85 in.
</div>

## Key Design & Analysis Highlights

- **Structural Architecture:** Tapered AISI 4340 carbon steel shell (45 ft base OD to 30 ft top ID, 2.1 in wall thickness) split into six 87.5 ft transportable sections and reinforced with 20 full-height internal T-stiffeners to maximize rigidity without exceeding wall-thickness limits.
- **Extreme Load Performance (135 mph, -10°F):** Achieved a maximum tip deflection of 16.85 in, a minimum yield Factor of Safety (FoS) of 3.8 (req. ≥ 1.65), and a buckling FoS of 12.45.
- **Modal & Failure Safety:** Verified a 0.53 Hz first natural frequency under a 2 blade failure scenario, safely clearing the 0.15–0.50 Hz (1P/2P) rotor operating range to prevent resonance during emergency shutdown. Note that the two blade failure scenario occurs when one of the blades falls off leaving two blades left and changing the vertical load on the tower. This introduces severe rotational imbalance and can trigger resonance and uncontrollable shaking before the turbine can be shut off. 
- **Base Flange & Thermal Management:** Engineered a 598 in OD, 29 in thick circular base plate anchored by 200 4-inch ASTM A354 Grade BD bolts, incorporating 0.22 in radially slotted bolt holes to relieve thermal expansion stresses.

## Design Requirements vs. Results

| Metric | Requirement / Limit | Simulated Result | Status |
| :--- | :--- | :--- | :---: |
| **Max Tip Deflection (Normal, 70 mph)** | ≤ 12.60 in (L/500) | 5.12 in | Pass |
| **Max Tip Deflection (Extreme, 135 mph)** | ≤ 17.03 in (L/370) | 16.85 in | Pass |
| **Max Equivalent Stress (Normal)** | ≤ 41,212 psi | 25,290 psi | Pass |
| **Max Equivalent Stress (Extreme)** | ≤ 41,212 psi | 32,692 psi | Pass |
| **Tower Yield FoS (Normal / Extreme)** | ≥ 1.65 | 4.9 / 3.8 | Pass |
| **Buckling FoS (Normal / Extreme)** | ≥ 8.0 | 17.61 / 12.45 | Pass |
| **1st Natural Frequency (2-Blade Failure)** | Outside 0.30–0.50 Hz | 0.53 Hz | Pass |
| **Thermal Height Change (-10°F / 115°F)** | ≤ 12.60 in | -2.55 in / +1.14 in | Pass |
| **Base Plate Structural FoS** | ≥ 1.65 | 1.7 | Pass |
| **Bolt / Weld Hardware FoS** | ≥ 6.0 | 8.2 *(hand calc)* | Pass |

## Full Report

The full report below covers the hand calculations, tower and flange models, and results for each load case.

<div class="mt-3">
<iframe
  src="{{ 'assets/pdf/CAE_MIDTERM_REPORT_LR_AW_RH_PJ_AS.pdf' | relative_url }}"
  width="100%"
  height="800px"
  style="border: none;"
  class="rounded z-depth-1">
</iframe>
</div>

<p class="mt-2">
  <a href="{{ '/assets/pdf/wind_turbine_report.pdf' | relative_url }}" target="_blank">Open full report in a new tab (PDF)</a>
</p>
