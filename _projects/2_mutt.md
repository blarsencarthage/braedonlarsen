---
layout: page
title: "2025 & 2026 NASA OSTEM Internships – Microgravity Ullage Trapping Technology"
role: "NASA OSTEM MOSAICS Intern · Summer 2025 & 2026 · Johnson Space Center, Houston, TX"
description: "During both summer internships, I worked in the Propulsion Systems Branch at NASA's Johnson Space Center on Microgravity Ullage Trapping Technology (MUTT), a suborbital payload that uses ultrasound to separate gas from liquid propellant in microgravity. I developed computer vision algorithms to measure bubbles, programmed the payload's flight software, and designed its optical diagnostics."
img: assets/img/cover_mutt.jpg
permalink: /portfolio/mutt/
importance: 2
---

<!-- Layout: each section is two columns, images on one side and text on the other (sides alternate by section).
     The text column is always the same width and never wraps under an image. On phones the columns stack. -->
<style>
  .sec-row {
    display: flex;
    gap: 2rem;
    align-items: flex-start;
    margin: 0.5rem 0 1rem;
  }
  .sec-row.media-right {
    flex-direction: row-reverse;
  }
  .sec-media {
    flex: 0 0 38%;
    max-width: 38%;
  }
  .sec-media figure {
    margin-bottom: 0.25rem;
    text-align: center;
  }
  .sec-media img {
    max-height: 440px;
    width: auto !important;
    max-width: 100%;
  }
  .sec-media .caption {
    margin-bottom: 1.25rem;
  }
  .sec-text {
    flex: 1 1 0;
    min-width: 0;
  }
  @media (max-width: 768px) {
    .sec-row,
    .sec-row.media-right {
      flex-direction: column;
    }
    .sec-media {
      flex-basis: auto;
      max-width: 100%;
      width: 100%;
    }
  }
</style>

<!-- Banner: the cover photo behind the page title. Swap the image by changing the file name below. -->
<style>
  /* Full-width banner: the photo is drawn on a pseudo-element as wide as the window, while the title keeps the normal page margins. */
  html,
  body {
    overflow-x: clip;
  }
  .post > .post-header {
    position: relative;
    isolation: isolate;
    padding: 7rem 2rem 1.5rem;
    margin-bottom: 2rem;
  }
  .post > .post-header::before {
    content: "";
    position: absolute;
    z-index: -1;
    top: 0;
    bottom: 0;
    left: 50%;
    width: 100vw;
    margin-left: -50vw;
    background:
      linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)),
      url("{{ '/assets/img/cover_mutt.jpg' | relative_url }}") center / cover no-repeat;
  }
  .post > .post-header .post-title,
  .post > .post-header .post-description {
    color: #fff !important;
  }
</style>

## Project Overview

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/microgravity_payload_bench.jpg" title="M.U.T.T. payload on the bench" class="img-fluid rounded z-depth-1" %}
    <div class="caption">MUTT suborbital payload on workbench at JSC undergoing waveform generator testing</div>
  </div>
  <div class="sec-text" markdown="1">

NASA TechLeap Prize project · PI: Dr. Kevin Crosby · Project ongoing at Carthage's Microgravity Lab

**Project goal:** Use a phased array of ultrasonic transducers to generate a pressure null that traps gas nucleated from liquid propellant, creating phase separation of liquid and gas in microgravity for refueling operations.

</div>
</div>

<hr>

## 2025: Modeling and 2D Analysis

<div class="sec-row media-right">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/mutt_bubble_tracking.png" title="Bubble tracking with TrackPy" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Example of bubble tracking using the Python package TrackPy, where points of suddenly bright light are seen as "bubbles".</div>
  </div>
  <div class="sec-text" markdown="1">

- Developed theoretical models of single-bubble behavior of nucleated gas volume within a tank of FC-72 with ultrasonic acoustic fields propagating through it
- Determined early sizing constraints for the upper experimental compartment and data collection systems, based on predicted bubble size, dissolved gas volume, and payload size limits
- Developed 2D bubble position and size analysis in Python using TrackPy and OpenCV to feed design decisions

</div>
</div>

<hr>

## 2026: Flight Software and 3D Analysis

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/mutt_phase_waves.jpg" title="Acoustic drive signals on the oscilloscope" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Oscilloscope screen of waveform generator channels from the MUTT suborbital payload</div>
  </div>
  <div class="sec-text" markdown="1">

- Wrote Python flight software for the experiment flight computer, taking spacecraft inputs over RS-422
- Commanded the relay power distribution board and arbitrary waveform generators, sequencing subsystem power-up and experiment start from the flight timeline
- Extended data analysis to determine 3D bubble size and position in the cylindrical tank from optical cameras using multiple camera perspectives
- Developed a resonant-radiation-force model of a 100 kHz phased-array acoustic trap to predict pressure-null generation locations inside a bounded model of the tank

</div>
</div>

<hr>

## Presentations & Publications

<div class="sec-row media-right">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/mutt_physcon_poster.jpg" title="M.U.T.T. poster at PhysCon 2025" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Me next to my poster on computer vision algorithms for MUTT at the 2025 Physics and Astronomy Congress</div>
  </div>
  <div class="sec-text" markdown="1">

**Publications**

- Wheeler, J. L., Brown, J. W., Romero-Calvo, Á., Bonnett, O., Farmer, S., **Larsen, B.**, Alvarez, J., and Crosby, K., "Acoustic Ullage Management for Microgravity Tank Venting: Design, Modeling, and Preliminary Experiments," _AIAA SciTech 2027 Forum_, Orlando, FL, Jan. 2027. (Accepted)
- **Larsen, B.**, and Crosby, K., "MUTT Optics and Data Analysis Techniques," _JURPA_ (in preparation)

**Presentations**

- **Larsen, B.**, and Crosby, K., "Geometric Feature Finding for 3D Bubble Localization in Acoustic Microgravity Phase-Separation" — Midstates Undergraduate Research Symposium, St. Louis, MO · Nov 2026
- EP Branch Intern Exit Presentations, EP4 Intern Exit Pitch — Houston, TX · Aug 2026
- Alvarez, J., Bonnett, O., Klinepeter, G., and **Larsen, B.**, "Development of a Suborbital Payload for Acoustic Phase Separation" — MOSAICS Student Symposium, Houston, TX · Jul 2026
- Flight Readiness Review, Microgravity Ullage Trapping Technology, NASA TechLeap Review Panel — Atlanta, GA · May 2026
- Critical Design Review, Microgravity Ullage Trapping Technology, NASA TechLeap Review Panel — Kenosha, WI · Jan 2026
- **Larsen, B.**, Bonnett, O., and Crosby, K., "Applying the Crocker-Grier Feature Finding Algorithm for Data Analysis of Resonant Acoustic Control of Dissolved-Gas Nucleation for Propellant Transfer Operations" — Physics and Astronomy Congress (PhysCon), Denver, CO · Oct 2025
- OSTEM Intern Exit Presentation, Microgravity Ullage Trapping Technology EP4 Progress Update — Houston, TX · Aug 2025
- Alvarez, J., Bonnett, O., Farmer, S., Farr, S., and **Larsen, B.**, "Acoustic Phase Separation for In-Space Refueling" — MOSAICS Student Symposium, Houston, TX · Jul 2025

</div>
</div>

<hr>

## Reflection

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/nasa_group.jpg" title="OSTEM interns at Johnson Space Center" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Carthage students at our OSTEM internships at JSC from left to right: Gabe K., Owen B., Braedon L., Juliana A.</div>
    {% include figure.liquid loading="lazy" path="assets/img/nasa_shuttle_pose.jpg" title="Space Shuttle trainer at Johnson Space Center" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Me next to a space shuttle simulator at JSC's Mission Control Center</div>
  </div>
  <div class="sec-text" markdown="1">

<!-- DRAFT (presentation, Dec 3): assembled from your grad school essays (OSU SoP, GT Short Answers, OSU Writing Sample). Mostly your sentences; connecting lines are new. -->

My most formative research experience has been MUTT, a suborbital payload scheduled to fly with Virgin Galactic that occupied most of both NASA OSTEM internships and the academic year in between.

Without gravity, gas and liquid in a tank do not separate on their own, so a spacecraft cannot vent gas without also losing propellant. My PI, Dr. Crosby, had me develop the diagnostics that would verify trapping in microgravity, program the Python flight software for the payload, and help develop simulations of the acoustic field.

The payload's mass, volume, and power limitations ruled out laser-based methods such as holography, leaving optical cameras as the only diagnostic. My first benchtop design used a 20,000 fps high-speed camera to image the wave of nucleation as the acoustic wave traveled through a cuvette of fluid. While predicting the diameter of a gas bubble nucleated in fluid by an acoustic field, I found that my measurements disagreed with my predictions. Refraction through the fluid and the cuvette, combined with the unknown depth of each bubble, distorted apparent diameters by over 21%, depending on each bubble's position in the cuvette and the frequency of the acoustic field used to nucleate it. A single camera couldn't separate a bubble's size from its depth, so the planned method for flight would not work.

I redesigned the flight system around multiple synchronized cameras and the tank's known geometry. Using a ray-tracing model to account for the system's refraction, I reconstructed each bubble's 3D position, corrected the sizes of 0.03 to 0.1 mm bubbles against calibration targets of known diameter, and mapped how the error grows with occlusion and distance from the cameras. This methodology is the basis of a first-author paper in preparation and appears in a co-authored AIAA SciTech 2027 paper on the broader project.

The simulations taught me a second lesson. During my first OSTEM internship, I attended "lessons learned" lectures on the design of old propulsion systems, and how they shape current design standards at NASA. One was led by a propulsion engineer who spent his entire career on the RS-25 engine, from the Shuttle Program through Artemis. He discussed how "spoiled" engineers are by modern computational tools such as CFD and FEA.

He showed that with these tools' better understanding of the physics, tolerances and factors of safety can be known and controlled more tightly. However, he argued these improvements came at the cost of the engineers' own knowledge, with the steps that led to the tools' conclusions being "behind the curtain," as he put it.

In my case, using COMSOL Multiphysics to model acoustic fields, I had to understand the parameters I entered. However, the underlying "math engine" that drives my model's results stayed behind the curtain for me as the end user. This failed me when my model showed massive, unexpected pressure amplitudes I couldn't account for. I ultimately found that the way COMSOL calculated reflections compounded, leading to a vast overestimate. Since then, rather than simulating an entire system or proposed design, I first ask what key questions a model must answer and how to constrain its variables with the simplest model, the choice his generation was forced to make.

This work built what I consider my strongest skills, developing diagnostic tools for environments where observation is difficult and combining those observations with predictions based on simulations and models. I have met disagreement between measurement and prediction many times since, and when measurements fall outside a prediction's expected bounds, I use the disagreement to find what the prediction missed. MUTT also left me with questions, such as whether a hydrophone could measure the acoustic field directly rather than reconstructing it from bubble behavior, without perturbing the field it measures. These questions were outside the scope of the project, and they are a large part of why I want to pursue a PhD, where I can own the full scope of a project, learn to ask and answer my own questions and judge which ones matter, and have the time to fully study them.

</div>
</div>
