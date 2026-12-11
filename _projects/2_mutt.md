---
layout: page
title: "2025 & 2026 OSTEM Internships - Microgravity Ullage Trapping Technology"
role: "2025 NASA OSTEM MOSAICS Intern · Johnson Space Center, Houston, TX · Jun 2025 – Aug 2025"
description: "placeholder"
img: assets/img/cover_mutt.jpg
permalink: /portfolio/mutt/
importance: 2
---

<!-- Image layout: each image floats beside the text that follows it, alternating sides (fig-left / fig-right). On phones they stack full width. -->
<style>
  .fig-left,
  .fig-right {
    width: 45%;
    margin-bottom: 1rem;
  }
  .fig-left {
    float: left;
    margin-right: 1.5rem;
  }
  .fig-right {
    float: right;
    margin-left: 1.5rem;
  }
  .fig-clear {
    clear: both;
  }
  @media (max-width: 576px) {
    .fig-left,
    .fig-right {
      float: none;
      width: 100%;
      margin: 1rem 0;
    }
  }
</style>

<!-- Banner: the cover photo behind the page title. Swap the image by changing the file name below. -->
<style>
  .post > .post-header {
    background:
      linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)),
      url("{{ '/assets/img/cover_mutt.jpg' | relative_url }}") center / cover no-repeat;
    border-radius: 8px;
    padding: 7rem 2rem 1.5rem;
    margin-bottom: 2rem;
  }
  .post > .post-header .post-title,
  .post > .post-header .post-description {
    color: #fff !important;
  }
</style>

## Overview

<div class="fig-left">
  {% include figure.liquid loading="lazy" path="assets/img/microgravity_payload_bench.jpg" title="M.U.T.T. payload on the bench" class="img-fluid rounded z-depth-1" %}
  <div class="caption">placeholder</div>
</div>

placeholder

<div class="fig-clear"></div>

<hr>

## What I Did

<div class="fig-right">
  {% include figure.liquid loading="lazy" path="assets/img/mutt_bubble_tracking.png" title="Bubble tracking with TrackPy" class="img-fluid rounded z-depth-1" %}
  <div class="caption">placeholder</div>
</div>

NASA Techleap Prize Project (Project ongoing at Carthage)

- Extended theoretical models of acoustic fluid dynamics to predict resonant bubble nucleation behavior in microgravity environments
- Developed Python-based computer vision tools using TrackPy and OpenCV to extract quantitative data from experimental video footage of bubble dynamics
- Performed COMSOL Multiphysics simulations of pressure wave propagation in microgravity fluids to validate theoretical derivations
- Designed data acquisition subsystems and refined payload requirements for future sub-orbital flight experiments

<div class="fig-clear"></div>

<hr>

## Results

<div class="fig-left">
  {% include figure.liquid loading="lazy" path="assets/img/mutt_phase_waves.jpg" title="Acoustic drive signals on the oscilloscope" class="img-fluid rounded z-depth-1" %}
  <div class="caption">placeholder</div>
</div>

placeholder

<div class="fig-clear"></div>

<hr>

## Reflection

<!-- DRAFT (presentation, Dec 3): assembled from your grad school essays (OSU SoP, GT Short Answers, OSU Writing Sample). Mostly your sentences; connecting lines are new. -->

<div class="fig-right">
  {% include figure.liquid loading="lazy" path="assets/img/nasa_group.jpg" title="OSTEM interns at Johnson Space Center" class="img-fluid rounded z-depth-1" %}
  <div class="caption">placeholder</div>
</div>

My most formative research experience has been Microgravity Ullage Trapping Technology (MUTT), a suborbital payload scheduled to fly with Virgin Galactic. MUTT occupied most of both NASA OSTEM internships at Johnson Space Center and the academic year in between, and it continues in-house at Carthage's Microgravity Lab under Dr. Crosby.

Without gravity, gas and liquid in a tank do not separate on their own, so a spacecraft cannot vent gas without also losing propellant. MUTT investigates the viability of using an ultrasonic phased array to produce a pressure trap within the fluid of a propellant tank long enough to hold nucleated gas, inducing phase separation in microgravity so that gas can be vented during refueling. My PI, Dr. Crosby, had me develop the diagnostics that would verify trapping in microgravity, program the Python flight software for the payload, and help develop simulations of the acoustic field.

<div class="fig-left">
  {% include figure.liquid loading="lazy" path="assets/img/nasa_shuttle_pose.jpg" title="Space Shuttle trainer at Johnson Space Center" class="img-fluid rounded z-depth-1" %}
  <div class="caption">placeholder</div>
</div>

The payload's mass, volume, and power limitations ruled out laser-based methods such as holography, leaving optical cameras as the only diagnostic. My first benchtop design used a 20,000 fps high-speed camera to image the wave of nucleation as the acoustic wave traveled through a cuvette of fluid. My measurements disagreed with my predictions. Refraction through the fluid and the cuvette, combined with the unknown depth of each bubble, distorted apparent diameters by over 21%, depending on each bubble's position in the cuvette and the frequency of the acoustic field used to nucleate it. A single camera couldn't separate a bubble's size from its depth, so the planned method for flight would not work.

<div class="fig-right">
  {% include figure.liquid loading="lazy" path="assets/img/mutt_physcon_poster.jpg" title="M.U.T.T. poster at PhysCon 2025" class="img-fluid rounded z-depth-1" %}
  <div class="caption">placeholder</div>
</div>

I redesigned the flight system around multiple synchronized cameras and the tank's known geometry. Using a ray-tracing model to account for the system's refraction, I reconstructed each bubble's 3D position, corrected the sizes of 0.03 to 0.1 mm bubbles against calibration targets of known diameter, and mapped how the error grows with occlusion and distance from the cameras. I have presented this research at PhysCon and Midstates, and presented MUTT's Critical Design Review and Flight Readiness Review to NASA's TechLeap review panel. This methodology is the basis of a first-author paper in preparation and appears in a co-authored AIAA SciTech 2027 paper on the broader project.

The simulations taught me a second lesson. Using COMSOL Multiphysics to model acoustic fields, I had to understand the parameters I entered, but the underlying "math engine" that drives my model's results stayed behind the curtain for me as the end user. This failed me when my model showed massive, unexpected pressure amplitudes I couldn't account for. I ultimately found that the way COMSOL calculated reflections compounded, leading to a vast overestimate. Since then, rather than simulating an entire system or proposed design, I first ask what key questions a model must answer and how to constrain its variables with the simplest model.

This work built what I consider my strongest skills, developing diagnostic tools for environments where observation is difficult and combining those observations with predictions based on simulations and models. I have met disagreement between measurement and prediction many times since, and when measurements fall outside a prediction's expected bounds, I use the disagreement to find what the prediction missed. MUTT also left me with questions, such as whether a hydrophone could measure the acoustic field directly rather than reconstructing it from bubble behavior, without perturbing the field it measures. These questions were outside the scope of the project, and they are a large part of why I want to pursue a PhD, where I can own the full scope of a project, learn to ask and answer my own questions and judge which ones matter, and have the time to fully study them.

<div class="fig-clear"></div>
