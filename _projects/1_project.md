---
---
layout: page
title: 9 DoF Data Glove
description: 'Built off <a href="https://github.com/pollen-robotics/grabette-poc" target="_blank">Pollen Robotics</a> design, however with different electronic hardware'
img: assets/img/glove_full.jpeg
importance: 1
category: work
related_publications: true
---

<style>
  @import url("https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400..700;1,400..700&display=swap");
  body {
    background-color: #d7bfdc !important;
    font-family: "Lora", serif !important;
  }
  body, h1, h2, h3, h4, p, li, strong, b, .post-description, .caption {
    color: #1c1c1d !important;
  }
  .post-header a, article a {
    color: #3b1d5e !important;
    text-decoration: underline;
  }
</style>

During my research internship at the [Machines in Motion Laboratory](https://www.machinesinmotion.org/), I engineered a 9 Degrees of Freedom (DoF) data collection glove to facilitate imitation learning.

<div class="row mt-3 justify-content-center">
<div class="col-sm-8 mt-3 mt-md-0">
{% include figure.liquid loading="eager" path="assets/img/glove_full.jpeg" title="9 DoF Data Glove" class="img-fluid rounded z-depth-1" %}
</div>
</div>
<div class="caption">
The assembled 9 DoF data collection glove with custom electronics and sensors.
</div>
    The final, fully assembled 9 DoF data collection glove.
</div>
### 1. Concept: Universal Manipulation Interface (UMI)
Training robotic policies via teleoperation is often slow and expensive. To solve this, I helped develop a system that uses a human hand as a stand-in for a robot's end-effector. The device records the gripper state, visual context, and trajectory of a robotic end-effector without requiring actual motors or actuators.

### 2. Hardware Architecture
While the physical chassis was adopted from Pollen Robotics , I integrated entirely different  electronics to capture  accurate telemetry in a tight timeline. 
* **Intel RealSense T265:** Combines two fisheye cameras with a built-in IMU to provide real-time 6 DoF pose estimation (X, Y, Z, roll, pitch, yaw). 
* **RGB Camera:** Captures the visual scene so the robotic policy can learn the visual context of when and where to act.
* **AS5600 Magnetic Position Sensors:** Record angle data using a small magnet positioned below each encoder.
* **Processing Units:** An Arduino Teensy reads the AS5600 data and passes it to a Raspberry Pi. The Pi acts as the central brain to route the incoming camera and encoder data[.

### 3. Data Synchronization Pipeline
A requirement for training an accurate policy is synchronizing data, as the T265, RGB camera, and AS5600 sensors all sample at different rates. 
* To solve this, the Raspberry Pi assumes all sensor readings within a single loop iteration occur simultaneously and stamps them with a single exact timestamp.
  
### 3.   Calibration and Real Time Verification
Once the data was streaming into the Raspberry Pi, I needed to verify whether this data was correct in real time- numbers in my terminal do not tell me whether the sensors on the glove are actually working or not. I made a digital twin in MuJoCo that uses real time data from the sensors to display the glove's movements.

- This sanity check was needed to see if there was jittery tracking, mis-calibrated encoder offsets, or a flipped axis, all of which would have hindered the accuracy of the collected data.

<div class="row mt-3">
    <div class="col-sm-12 mt-3 mt-md-0 d-flex justify-content-center">
        <iframe
            width="315"
            height="560"
            src="https://www.youtube.com/embed/S5Cph4bKyYo"
            title="MuJoCo Digital Twin"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
            class="rounded z-depth-1">
        </iframe>
    </div>
</div>
<div class="caption">
    Real-time MuJoCo digital twin mirroring the physical gripper's movements.
</div>

### 5. Verification & Visualization
Using the glove, I executed and recorded telemetry for simple manipulation tasks, such as placing a ball inside a basket and cleaning a whiteboard. However, before a policy can be trained, the recorded data must be filtered or "cleaned" to ensure that it is accurate. To ensure accuracy, I fed data from certain episodes (some of the episodes I just recorded for a really long time to stress test everything) into ReRun which showed me the whole 3d trajectory of the T265 pose and the encoder states. 

In the videos below, I trace out a square shape. Notice how the X and Y coordinates change. 
<div class="row mt-3">
    <div class="col-sm-12 mt-3 mt-md-0 d-flex justify-content-center">
        <iframe
            width="640"
            height="360"
            src="https://www.youtube.com/embed/FJPMidxxlaM"
            title="ReRun X axis"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
            class="rounded z-depth-1">
        </iframe>
    </div>
</div>
<div class="caption">
    Real-time visualization of synchronized wrist camera feed and X-axis pose data in Rerun.
</div>
<div class="row mt-3">
    <div class="col-sm-12 mt-3 mt-md-0 d-flex justify-content-center">
        <iframe
            width="640"
            height="360"
            src="https://www.youtube.com/embed/IfC2it1Vwhs"
            title="ReRun Y axis"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
            class="rounded z-depth-1">
        </iframe>
    </div>
</div>
<div class="caption">
    Real-time visualization of synchronized wrist camera feed and Y-axis pose data in Rerun.
</div>



### 5. Engineering Challenges
* **Design Pivot:** I initially designed a form-fitted gripper, but pivoted to the current design due to the difficulty of cleanly embedding the encoders. 
* **Hardware Compatibility:** The system required troubleshooting communication pipelines, as the Raspberry Pi was fundamentally incompatible with the T265 initially, and a lack of available USB ports caused hardware conflicts.
  <div class="row mt-3">
    <div class="col-sm-12 mt-3 mt-md-0 d-flex justify-content-center">
        <iframe
            width="315"
            height="560"
            src="https://www.youtube.com/embed/0Qs-Ijga0do"
            title="Old gripper design"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
            class="rounded z-depth-1">
        </iframe>
    </div>
</div>
<div class="caption">
    Initial form-fitted 3D-printed gripper prototype before pivoting to the final chassis design.
</div>
