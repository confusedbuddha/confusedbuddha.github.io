---
layout: page
title: Physical Motion Rectifier
description: Mechanical Rectifier to Dampen Unsteady Rotational Input.
img: assets/img/rectifier/assembly_cover.png
importance: 3
category: work
related_publications: false
---

<style>
  @import url('https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;0,700;1,400&display=swap');

  body, .post, .post-content {
    background-color: #d7bfdc !important;
    font-family: 'Lora', serif !important;
    color: #1f1f1f !important;
  }

  .post-header h1, .post-header .post-description, h2, h3, h4 {
    font-family: 'Lora', serif !important;
    color: #1a1a1a !important;
  }

  .post-content table {
    width: 100%;
    border-collapse: collapse;
    margin: 1.5rem 0;
    background-color: rgba(255, 255, 255, 0.55);
    border-radius: 6px;
    overflow: hidden;
  }

  .post-content th, .post-content td {
    border: 1px solid rgba(31, 31, 31, 0.2);
    padding: 0.65rem 0.9rem;
    text-align: left;
    color: #1f1f1f !important;
  }

  .post-content th {
    background-color: rgba(31, 31, 31, 0.08);
    font-weight: 700;
  }

  .btn-report {
    display: inline-block;
    padding: 0.6rem 1.2rem;
    margin-top: 0.5rem;
    background-color: #1f1f1f;
    color: #ffffff !important;
    text-decoration: none;
    border-radius: 6px;
    font-weight: 600;
    transition: opacity 0.2s ease;
  }

  .btn-report:hover {
    opacity: 0.85;
    text-decoration: none;
  }

  .caption {
    color: #333333 !important;
    font-size: 0.9rem;
    font-style: italic;
    text-align: center;
    margin-top: 0.4rem;
  }
</style>

**Tools & Fabrication:** Onshape CAD, 3D Printing (PLA), Optical Breadboard Integration, Arduino 

<a href="{{ '/assets/pdf/Group8_MechaniCAL__Final-Report.pdf' | relative_url }}" class="btn-report" target="_blank">View Full Technical Report (PDF)</a>

---

## Project Objective

Inspired by electrical rectifiers that smooth alternating current into steady direct current, this project set out to build a purely mechanical motion rectifier. The device accepts an unsteady, unidirectional rotational input from a motor shaft and translates it into a smoother, more constant output angular velocity.

All custom structural and transmission components were modeled in **Onshape** and 3D printed with no purchased additions, constrained to an **8 × 8 in. aluminum optical breadboard** alongside provided bearings, two 8 mm shafts, fasteners, and four 1-lb weights.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/assembly_views.png" title="CAD Side and Front Views" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Side and front CAD views of the final Physical Motion Rectifier assembly modeled in Onshape.
</div>

---


## Mechanical Architecture & Subsystems

The system forms a mechanical negative feedback loop: as input speed increases, centrifugal force swings the weighted governor arms outward, pushing a sliding sleeve downward. That vertical motion lowers a spinning output paddle deeper into a finned water tank, increasing hydrodynamic drag and inducing controlled slip between the driving friction cylinder and the output wheel.

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/exploded_views.png" title="Exploded Sub-Assemblies" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Exploded CAD views of the governor, output, friction cylinder, and gear subsystems.</div>
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/governor_hardware.jpg" title="Flyball Governor Hardware" class="img-fluid rounded z-depth-1" %}
    <div class="caption">3D-printed flyball governor arms in neutral "fold-in" and spinning configurations.</div>
  </div>
</div>

* **Flyball Governor & Sliding Sleeve:** Interconnected outer and inner lever arms constrained to an ~75° "fold-in" geometry convert shaft speed into vertical sleeve translation. A pulley like extrusion at the base of the sleeve captures the output arm while allowing independent rotation.
* **Output Arm & Hydrodynamic Paddle:** A snap fit clip links the output arm to the governor sleeve. At the opposite end, a press fit bearing supports a vertical shaft carrying the friction-driven output wheel on top and a submerged paddle on the bottom.
* **Friction Cylinder & Pulley-Gear Drive:** To avoid a long, lossy gear train across the breadboard, a 1:1 spur gear pair drives an intermediate pulley connected to the friction cylinder shaft via 4–6 rubber bands. The output wheel contacts the textured cylinder surface without gear teeth so it can both slip and translate vertically.
* **1:1 Bevel Gear Input & Structural Stability:** A pair of 1:1 bevel gears redirects horizontal motor rotation by 90° onto the vertical main shaft. After high voltage testing cracked an unfilleted base, the shaft stands were redesigned with stress relieving fillets, slotted mounting holes for bevel gear alignment, and a tapped four legged support table with an upper bearing seat.

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/bevel_gears.jpg" title="Meshed 1:1 Bevel Gears" class="img-fluid rounded z-depth-1" %}
    <div class="caption">1:1 3D-printed bevel gear interface transferring horizontal motor torque to the vertical main shaft.</div>
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/output_arm.jpg" title="Output Arm and Paddle" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Output arm bearing seat, friction wheel, and drag paddle assembly.</div>
  </div>
</div>

---

## Experimental Testing & Results

System performance was measured via an **Arduino Serial Reader at 115200 baud** under two input regimes: a regulated **10 V** power supply and an **unregulated (>10 V)** wall outlet supply, comparing the rectified output against the unrectified baseline.

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/plot_10v.png" title="10V Regulated Test Comparison" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Angular displacement vs. time at 10 V regulated input (Rectified vs. Baseline).</div>
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/rectifier/plot_unregulated.png" title="Unregulated Voltage Test Comparison" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Angular displacement vs. time at unregulated (>10 V) input (Rectified vs. Baseline).</div>
  </div>
</div>

| Test Condition | System | Max (rad/s) | Min (rad/s) | Amplitude (rad/s) |
| :--- | :--- | :---: | :---: | :---: |
| **10 V Regulated** | Mechanical Rectifier | 17.94 | 10.21 | 7.63 |
| **10 V Regulated** | Baseline (No Rectifier) | 36.18 | 29.51 | 6.67 |
| **Unregulated (>10 V)** | Mechanical Rectifier | 24.20 | 15.94 | 8.26 |
| **Unregulated (>10 V)** | Baseline (No Rectifier) | 52.67 | 46.44 | 6.23 |

### Analysis of Findings

While the flyball governor reliably translated higher rotational speeds into downward sleeve motion and reduced overall output speed, the rectifier **increased oscillation amplitude** in both trials (7.63 vs. 6.67 rad/s at 10 V; 8.26 vs. 6.23 rad/s unregulated). Key root causes identified through testing:

* **Limited Submersion Stroke:** The "fold-in" arm geometry restricted total sleeve travel to roughly **3.4 cm**, leaving the paddle too shallow in low-viscosity water to generate meaningful damping drag.
* **Structural Vibration & Unconstrained DOFs:** High-speed base shaking and loose 3D-printed joint tolerances caused arm wobble and inconsistent normal force between the friction cylinder and output wheel.
* **Bevel Gear Alignment:** Minor misalignment in the plastic 1:1 bevel gears introduced periodic torque spikes and slipping.

---

## Future Improvements

1. **Reductive Gear Ratio & Flywheel Inertia:** Replacing the 1:1 gear trains with a reductive ratio would increase output torque and rotational inertia, passively filtering high-frequency speed fluctuations.
2. **Extended Governor Stroke:** Lengthening the flyball governor arms would plunge the paddle significantly deeper into the tank, enabling measurable hydrodynamic drag.
3. **Compliant Suspension Coupling:** Adding a spring between the output arm and paddle would absorb abrupt vertical jerks when input speed spikes.
4. **Tighter Tolerances & Mechanical Stops:** Constraining stray arm degrees of freedom with physical guides and reinforcing the breadboard mounts would stabilize friction-wheel contact pressure.

---

## Detailed Report

Below is the complete technical report:

<div class="pdf-container">
  <iframe
    src="{{ '/assets/pdf/Group8_MechaniCAL__Final-Report.pdf' | relative_url }}#view=FitH"
    title="Physical Motion Rectifier Final Technical Report">
    <p>
      Your browser does not support inline PDF previews.
      <a href="{{ '/assets/pdf/Group8_MechaniCAL__Final-Report.pdf' | relative_url }}" target="_blank">Download the PDF here</a>.
    </p>
  </iframe>
</div>

<p style="text-align: center;">
  <a href="{{ '/assets/pdf/Group8_MechaniCAL__Final-Report.pdf' | relative_url }}" class="btn-report" target="_blank">Open Full Report in New Tab (PDF)</a>
</p>
