---
layout: page
title: Physical Motion Rectifier
description: Mechanical speed-regulation system using a 3D-printed flyball governor, friction cylinder, and water drag tank
img: assets/img/rectifier/assembly_cover.png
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
  body, h1, h2, h3, h4, p, li, strong, b, .post-description, .caption, th, td {
    color: #1c1c1d !important;
  }
  .post-header a, article a {
    color: #3b1d5e !important;
    text-decoration: underline;
  }
</style>

Working alongside Chloe Lee and Allegra Wong, I helped design and fabricate a purely mechanical motion rectifier. Inspired by electrical rectifiers that smooth alternating current into steady direct current, the system takes an unsteady, unidirectional rotational input from a motor shaft and attempts to convert it into a smooth, constant output angular velocity.

<div class="row mt-3 justify-content-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rectifier/assembly_views.png" title="Physical Motion Rectifier CAD" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Side and front CAD views of the final Physical Motion Rectifier assembly modeled in Onshape.
</div>

### 1. Concept & Design Selection
Every part had to be modeled in Onshape and 3D printed with zero purchased components, fitting onto an 8 × 8 inch aluminum optical breadboard using only provided bearings, two 8 mm shafts, fasteners, and four 1-lb weights.

We evaluated three mechanical architectures using an engineering decision matrix:
- **Bike Gear (17 / 25):** An automatic derailleur-style gear shifter driven by a flyball governor. Discarded due to the difficulty of printing stiff, precise plastic gears.
- **Friction Brake (19 / 25):** A governor-driven spring pressing a friction pad directly against the output disk.
- **Flyball Governor + Water Tank (19.5 / 25):** Selected for its buildability and compact vertical footprint. As input speed rises, a flyball governor pushes a spinning paddle deeper into a finned water tank, creating hydrodynamic drag that induces controlled slip at the output wheel.

### 2. Mechanical Architecture
The system operates as a purely mechanical negative-feedback loop divided into four core subsystems:
- **Flyball Governor & Sliding Sleeve:** Outer and inner lever arms constrained to an ~75° "fold-in" geometry convert shaft speed into downward sleeve motion via centrifugal force. A pulley-shaped extrusion on the sleeve captures the output arm while letting it rotate independently.
- **Output Arm & Hydrodynamic Paddle:** A snap-fit clip attaches the output arm to the sleeve. The opposite end houses a press-fit bearing carrying a vertical shaft with the friction-driven output wheel on top and a submerged drag paddle on the bottom.
- **Friction Cylinder & Pulley-Gear Drive:** Instead of a long gear train across the breadboard, a 1:1 spur gear pair drives an intermediate pulley linked to the textured friction cylinder via 4–6 rubber bands. Because the output wheel contacts the cylinder through surface friction rather than gear teeth, it can slip and translate vertically at the same time.
- **Bevel Gears & Stability Mounts:** A 1:1 bevel gear pair redirects horizontal motor rotation by 90° onto the vertical main shaft. After high-voltage testing cracked an unfilleted shaft base, we added stress-relieving fillets, slotted mounting holes for bevel alignment, and a tapped four-legged support table with an upper bearing seat.

<div class="row mt-3 justify-content-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rectifier/governor_hardware.jpg" title="Flyball Governor Hardware" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            3D-printed flyball governor arms in neutral "fold-in" and spinning positions.
        </div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rectifier/bevel_gears.jpg" title="Meshed Bevel Gears" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            1:1 3D-printed bevel gear interface transferring motor torque to the vertical main shaft.
        </div>
    </div>
</div>

### 3. Testing & Outcome Analysis
We logged angular displacement over time using an Arduino Serial Reader at 115200 baud under two power regimes, a regulated 10 V supply and an unregulated (>10 V) wall supply, comparing the rectified system against the unrectified baseline:
- **10 V Regulated:** The rectifier lowered overall output speed (10.21–17.94 rad/s vs. 29.51–36.18 rad/s baseline), but oscillation amplitude increased from **6.67 rad/s** to **7.63 rad/s**.
- **Unregulated (>10 V):** Overall speed again dropped (15.94–24.20 rad/s vs. 46.44–52.67 rad/s baseline), while oscillation amplitude rose from **6.23 rad/s** to **8.26 rad/s**.

<div class="row mt-3 justify-content-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rectifier/plot_10v.png" title="10V Test Comparison" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Angular displacement vs. time at 10 V regulated input.
        </div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/rectifier/plot_unregulated.png" title="Unregulated Voltage Test Comparison" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Angular displacement vs. time at unregulated (>10 V) input.
        </div>
    </div>
</div>

### 4. Engineering Challenges & Future Work
Although the flyball governor reliably responded to speed changes and lowered the sleeve as intended, several physical factors amplified output fluctuations rather than dampening them:
- **Limited Submersion Stroke:** The "fold-in" arm geometry capped vertical sleeve travel at roughly 3.4 cm (~1 inch), leaving the paddle too shallow in low-viscosity water to produce meaningful drag. Longer governor arms would allow deeper submersion.
- **Structural Vibration & Tolerances:** High-speed base shaking, loose 3D-printed tolerances, and unconstrained arm degrees of freedom caused wobble and inconsistent contact pressure between the friction cylinder and output wheel.
- **Gear Alignment & Mechanical Advantage:** Minor misalignment in the plastic 1:1 bevel gears introduced periodic torque spikes. Future iterations would add a reductive gear ratio to increase flywheel inertia, tighten tolerances with mechanical stops, and add a spring between the output arm and paddle to absorb sudden vertical jerks.

### 5. Detailed Report
You can read the full 25-page technical report below—including the complete design matrix criteria, CAD subsystem iterations, Plectica systems diagram, and experimental data—or [open the PDF in a new tab]({{ '/assets/pdf/Group8_MechaniCAL__Final-Report.pdf' | relative_url }}).

<div class="row mt-3">
    <div class="col-sm-12 mt-3 mt-md-0 d-flex justify-content-center">
        <iframe
            width="100%"
            height="700"
            src="{{ '/assets/pdf/Group8_MechaniCAL__Final-Report.pdf' | relative_url }}#view=FitH"
            title="Physical Motion Rectifier Final Report"
            frameborder="0"
            class="rounded z-depth-1">
        </iframe>
    </div>
</div>
<div class="caption">
    Complete final technical report for the Physical Motion Rectifier (Group 8).
</div>
