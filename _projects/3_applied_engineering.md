---
layout: page
title: "Applied Engineering Degree"
role: "EGR 2700 & 2710 Engineering Practice I & II: Warehouse Cart Project · EGR 4900 Engineering Thesis: Development of a Warm Gas Thruster Test Stand"
description: "Alongside my physics major, I am completing a B.A. in Applied Engineering, which has given me practical experience in engineering design and experimentation. Two standout projects are the experimental testing I led in Engineering Practice and the test stand I designed for my engineering thesis."
img: assets/img/cover_applied_engineering.jpg
permalink: /portfolio/applied-engineering/
importance: 3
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
      url("{{ '/assets/img/cover_applied_engineering.jpg' | relative_url }}") center / cover no-repeat;
  }
  .post > .post-header .post-title,
  .post > .post-header .post-description {
    color: #fff !important;
  }
</style>

## Overview

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/eng_practice_cart.jpg" title="Prototype warehouse cart" class="img-fluid rounded z-depth-1" %}
    <div class="caption">The finished prototype from Engineering Practice's warehouse cart project</div>
  </div>
  <div class="sec-text" markdown="1">

<!-- DRAFT (presentation, Dec 3): assembled from your grad school essays (your Reflection No. 3, OSU Writing Sample, OSU SoP). Mostly your sentences; connecting lines are new. -->

This portfolio discusses how working within a physics degree has shaped me, but equally as important to the person I am nearing the end of college is my work in engineering. There have been several impactful experiences in engineering that have taught me lessons I would have never learned in physics. The first major experience that comes to my mind is the Engineering Practice courses taught by Dr. Lavorata.

</div>
</div>

<hr>

## Engineering Practice

<div class="sec-row media-right">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/eng_practice_wheel_rig.jpg" title="Wheel wear test rig" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Experimental test aperatus developed for Engineering Practice dubbed "The Wheel Destroyer", to test the rate at which material was lost on the wheels over the same amount of time in testing</div>
    {% include figure.liquid loading="lazy" path="assets/img/eng_practice_wheel_wear_plot.png" title="EES 6in - Log of Diameter vs Time" class="img-fluid rounded z-depth-1" %}
    <div class="caption">The graphed data from testing cart wheels, data shows the log of the diameter of the wheel over the amount of time it was tested on the wheel destroyer</div>
  </div>
  <div class="sec-text" markdown="1">

Experimentation Lead · EGR 2700 & EGR 2710 · Aug 2024 – May 2025

- Designed and built a custom test rig to measure decay in caster wheel diameter using a 20 lb static load with a fixed time interval for each wheel
- Measured decay rates across 4 wheel types and identified the wheel with the slowest decay, which lost 7.8 mm of diameter over 40 minutes of experimental runtime on a belt-fed abrasive surface
- Justified the selection of the wheel with the slowest decay rate based on additional ergonomic and maneuverability testing of a prototype cart with those wheels mounted

This series of two classes was designed to be a comprehensive engineering project experience from project proposal to a final prototype design. While there were many lessons I learned in project planning and management, the biggest lesson I learned was documentation. In engineering, there are commonly several large reports and presentations given to stakeholders throughout the project development cycle to ensure that you are keeping to some standard of what they envision for the project. The ease in preparing these reports is directly correlated to how well your group has maintained strict and large quantities of notes regarding design decisions, calculations, and general thought processes.

I did not fully take this lesson into my research at first. Early on in my research on MUTT, my PI, Dr. Crosby, asked me to research the concept of bubble nucleation and determine how it affected the design decisions for the project's tank dimensions. I had not yet taken the upper-level courses much of the work required, but I did the research over the course of a week and came up with my own conclusion about what tank diameters would produce the best reflections for our purposes. Afterwards, I asked him what he thought of my process. He told me that my content was okay, but he needed documentation showing how my understanding progressed, because I had made mistakes in my assumptions of how material coefficients modify reflection for acoustic waves and he couldn't see where they entered. I did have some documentation, but it didn't build a clear picture of the evolution of my thinking over that week.

Skipping thorough documentation of my reasoning helped me get to an answer faster, which works in courses where the ideas are presented in approachable chunks. For research, however, I needed that documentation to go back and understand how I arrived at my conclusions. After this, I began organizing my knowledge by writing down or dictating my thoughts as I have them, and then revising my notes to build my knowledge on the subject. I have found that in research, depending on the environment, projects can get less structured and more chaotic, and there is less motivation to keep up with documentation practices. Because of this, I make it my effort to document thoroughly and effectively, so that beyond my own time on a particular project, my work is remembered and accessible to others. Having to write out processes or ideas also gives a different perspective for sanity-checking than when the idea is only in your head. Engineering documentation can slow you down in some ways, but it helps ensure you never have to backtrack over yourself.

These courses gave me something my physics coursework did not. They taught me to treat a project as something other people need to follow, review, and build on, which is exactly what research requires.

</div>
</div>

<hr>

## Engineering Thesis

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/thesis_cad.png" title="Warm gas thruster test stand CAD" class="img-fluid rounded z-depth-1" %}
    <div class="caption">CAD Model of my engineering thesis experiment of a Warm Gas Thruster experimental test stand</div>
  </div>
  <div class="sec-text" markdown="1">

EGR 4900 · Aug – Dec 2026 · Advisor: Dr. R. Crowley

- Designed a benchtop resistojet test stand to measure specific impulse gains in small-scale thrusters under added heat from a gas heat exchanger, and developed a CAD model in Onshape
- Designed a custom copper-block heat exchanger to improve the specific impulse of the exhaust gas
- Constrained the system to produce ~10 N of thrust using a mass flow rate of 19 g/s at a chamber pressure of 130 psig
- Predicted a 6.9% improvement in exhaust specific impulse after engaging the heat exchanger, based on flow and heat-transfer calculations

My engineering thesis built on this experience with a project of my own. Working in JSC's Propulsion Systems branch, I rebuilt a propellant gauging test stand for the Intuitive Machines IM-3 lunar lander, and this project led me to choose and independently design a warm-gas (electrothermal) thruster test stand for my thesis. The stand is designed to measure the specific impulse gain from heating the propellant before it reaches the nozzle. I sized the heater as a copper-block heat exchanger and chose a thrust of ~10 N, and my flow and heat-transfer model predicted a 6.9% gain in specific impulse. As the first project where I had to take requirements and make a quantitative prediction on my own, it taught me about both defending design decisions and thermal propulsion, specifically how much performance comes from adding energy to propellant.

<i class="fa-solid fa-file-pdf"></i> [Engineering thesis final report: Development of a "Warm" Gas Thruster Test Stand (PDF)]({{ '/assets/pdf/larsen_thesis_final_report.pdf' | relative_url }})

</div>
</div>

<!-- PDF viewer: scrollable preview of the document; the link above it downloads/opens the full file. -->
<div class="pdf-viewer" style="margin: 0.5rem 0 1.5rem;">
  <object data="{{ '/assets/pdf/larsen_thesis_final_report.pdf' | relative_url }}" type="application/pdf" style="width: 100%; height: 75vh; min-height: 480px; border: 1px solid var(--global-divider-color); border-radius: 8px;">
    <p>Your browser can't show the PDF here. <a href="{{ '/assets/pdf/larsen_thesis_final_report.pdf' | relative_url }}">Open the thesis final report (PDF)</a>.</p>
  </object>
</div>
