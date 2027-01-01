---
layout: page
title: Transient Thermal FEA — Turducken Cooking Challenge
description: Dual skewer design and Ansys transient thermal FEA to cook a turducken evenly without charring
img: assets/img/turducken_gradient.png
importance: 3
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

Designed a pair of electrically powered resistive heating skewers and an oven cooking schedule to bring a 40.6 lb refrigerated (38°F) turducken, layered with turkey, 50/50 duck-chicken ("ducken"), and potato-cranberry stuffing, to a uniform food safe temperature (≥165°F) while minimizing exterior and core charring (≥300°F). Combining hand calculations, a Python thermal RC circuit model, Altair HyperMesh meshing, and Ansys Mechanical transient thermal FEA with APDL post processing, our team cut cooking time roughly in half compared to oven only cooking and achieved 100% cooked mass in 6.27 hours.

<div class="row mt-3 justify-content-center">
<div class="col-sm-8 mt-3 mt-md-0">
{% include figure.liquid loading="eager" path="assets/img/turducken_gradient.png" title="End-of-Cook Cross-Sectional Thermal Gradient" class="img-fluid rounded z-depth-1" %}
</div>
</div>
<div class="caption">
End-of-cook (6.27 hr) cross-sectional temperature contour showing the core reaching 165.45°F while limiting hot spots to the thin outer tips.
</div>

## Key Design & Analysis Highlights

- ** Skewers:** Designed two identical 0.375 in diameter skewers using a food-grade passivated 316 stainless steel sheath, nichrome heating wire, and MgO insulation. Only the central 8 in of each skewer is actively heated to target the dense core without burning the outer turkey layer.
- **Optimized Cooking Schedule:** Operates in a 450°F oven (loosely tented in foil, ε = 0.09) with both skewers ON for 4.5 hours, then OFF for the remaining 1.77 hours—allowing stored internal heat to diffuse smoothly into the coldest regions without overheating the skewer walls.
- **Analytical & Numerical Verification:** Built a 3 node spherical thermal RC circuit in Python (`scipy.integrate.solve_ivp`) to prove the single node lumped capacitance model breaks down due to internal conduction resistance, then resolved full 3D geometry in HyperMesh (438,133 Tet4 elements, 7 mm nominal) and Ansys with temperature-dependent ASHRAE food properties and a -405 W/m² evaporative cooling flux.
- ** APDL Post Processing:** Wrote a `/POST1` APDL script to loop across all transient time steps, track each element's peak temperature, and compute volume and mass weighted cooked (≥165°F) and cumulative burned percentages.

## Baseline vs. Final Dual-Skewer Results (at 6.27 Hours)

| Metric | Requirement / Target | Baseline (Oven Only) | Final Dual-Skewer Design |
| :--- | :--- | :---: | :---: |
| **Total Cooking Time** | Minimize | > 6.27 hr *(~10 hr est.)* | 6.27 hr (22,580 s) |
| **Final Minimum Temp** | ≥ 165°F | 71.86°F *(Raw)* | 165.45°F *(Pass)* |
| **Final Average Temp** | < 300°F | ~211°F | 238.03°F |
| **Peak Temperature** | Minimize ≥ 300°F | 357.09°F | 449.93°F *(pre-shutoff)* / 357.13°F *(end)* |
| **Cooked Volume / Mass (≥165°F)** | 100% | 76.77% / 76.95% | 100% / 100% |
| **Burned Volume / Mass (≥300°F)** | Minimize | 3.76% / 3.78% | 6.15% / 6.17% |

## Meshing, Transient Progression & Results

<div class="row mt-3">
<div class="col-sm-6 mt-3 mt-md-0">
{% include figure.liquid loading="eager" path="assets/img/turducken_mesh.png" title="Tetrahedral Mesh Cross-Section" class="img-fluid rounded z-depth-1" %}
</div>
<div class="caption">
Left: Cross-sectional HyperMesh Tet4 mesh showing the turkey, ducken, stuffing layers, and skewer cavities. Right: Transient temperature history showing the 4.5 hr skewer shutoff and core crossing 165°F at 6.27 hr.
</div>
<div class="col-sm-6 mt-3 mt-md-0">
{% include figure.liquid loading="eager" path="assets/img/turducken_burned.png" title="Burned Regions Above 300°F" class="img-fluid rounded z-depth-1" %}
</div>
</div>
<div class="caption">
Left: Zoomed-in 3D element view along the skewer cavity showing immediate thermal relaxation after the 4.5 hr shutoff. Right: Regions exceeding 300°F confined to the protruding wing tips and thin rear end (6.15% by volume).
</div>

## Full Report

The full report below covers the thermal property derivations, Python RC circuit verification, HyperMesh setup, transient Ansys FEA results, and custom APDL post-processing script.

<div class="mt-3">
<iframe
  src="{{ '/assets/pdf/turducken_report.pdf' | relative_url }}"
  width="100%"
  height="800px"
  style="border: none;"
  class="rounded z-depth-1">
</iframe>
</div>

<p class="mt-2">
  <a href="{{ 'assets/pdf/EC_LR_KC_BI_NG_ME_408_FINAL_REPORT.pdf' | relative_url }}" target="_blank">Open full report in a new tab (PDF)</a>
</p>
