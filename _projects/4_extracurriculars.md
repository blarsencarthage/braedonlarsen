---
layout: page
title: "Extracurricular Projects"
role: "WSGC Collegiate Rocket Launch Team Lead · Society of Physics Students Officer · Space for Teachers Project Hail Mary Design Challenge"
description: "Outside of academics and research, I have taken on roles with three goals: building a community of scientists and engineers as an officer of Carthage's Society of Physics Students (SPS) chapter, gaining design and project management experience as team lead for the WSGC Collegiate Rocket Launch (CRL), and supporting science education by building a demonstration model for a Space for Teachers design challenge."
img: assets/img/cover_extracurriculars.jpg
permalink: /portfolio/extracurriculars/
importance: 4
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
      url("{{ '/assets/img/cover_extracurriculars.jpg' | relative_url }}") center / cover no-repeat;
  }
  .post > .post-header .post-title,
  .post > .post-header .post-description {
    color: #fff !important;
  }
</style>

## Overview

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/rocket_launch.jpg" title="Collegiate Rocket Launch rocket on the pad" class="img-fluid rounded z-depth-1" %}
    <div class="caption">Carthage's CRL teams finished competition rocket on the pad ready for launch</div>
  </div>
  <div class="sec-text" markdown="1">

<!-- DRAFT (presentation, Dec 3): assembled from your grad school essays (UCB Smead Scholars, GT Short Answers). Mostly your sentences; connecting lines are new. -->

Throughout my undergraduate years, I made myself a leader people could come to in and out of the lab. My mentor at Carthage, Dr. Crosby, believes that more people are qualified to do research than get the chance to, so he helps everyone he can reach their research goals, as long as they put in the effort on their end. I share that belief because I have walked that path myself, and I have tried to give others the same chance through my extracurriculars.

These roles also taught me my limits. In Spring 2026 I was leading the Collegiate Rocket Launch team, serving as president of both the Society of Physics Students and the Rocketry Club, and preparing MUTT for its Flight Readiness Review, and I split my time across all of them instead of giving any one my full attention. I learned that even though I can manage a busy schedule and complete deliverables on time, too many vastly different tasks are more than I can handle well. In Fall 2026, I chose to pass leadership of the rocket team to other members and step back into an advisory role. With fewer commitments to split my attention among, I produce higher-quality work on each of them.

My long-term goal is to lead research in propulsion, and I want to run a research group the way I ran these teams, making sure new engineers understand the whys and hows of both the design and the project. I believe academia has a duty to the people within it, to help our fields grow and to make sure everyone who can be a researcher has the chance to be one.

</div>
</div>

<hr>

## WSGC Collegiate Rocket Launch

<div class="sec-row media-right">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/rocket_onboard_camera.jpg" title="View from the rocket onboard camera" class="img-fluid rounded z-depth-1" %}
    <div class="caption">View from the CRL rocket on ascent</div>
  </div>
  <div class="sec-text" markdown="1">

Team Lead · Nov 2025 – Apr 2026

- Managed a six-person team, covering scheduling, deliverables, and timelines, and taught new members rocketry practices and how to work on an engineering team
- Wrote design documentation justifying design decisions for both a critical design review and a flight readiness review
- Oversaw subteam presentations on design decisions and led discussions on the pros and cons of their decisions
- Led flight software development in C on an Arduino Nano that actuated control surfaces to orient the rocket in response to IMU orientation, acceleration, and mission time
- Achieved an apogee of 2800 ft vs the 3200 ft target, with a successful deployment of the active control system rolling 90 degrees and back, then passively maintaining the current roll

As team lead for Carthage's Wisconsin Space Grant Consortium Collegiate Rocket Launch team, I led members with no experience in rocketry or, for many, in any engineering project. Through group discussions and feedback on new members' work, I made the team a place where people learned the whys of engineering design and not just the hows. The team built and launched a rocket that met the project's active control criteria.

</div>
</div>

<hr>

## Society of Physics Students

<div class="sec-row media-left">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/sps_trebuchet.jpg" title="SPS trebuchet" class="img-fluid rounded z-depth-1" %}
    <div class="caption">SPS's in-house built trebuchet for launching pumpkins 150 ft for our annual harvest hurl event</div>
  </div>
  <div class="sec-text" markdown="1">

Secretary · 2024–25 · President · 2025–26 · Treasurer · 2026–27

As President of Carthage's Society of Physics Students chapter, I set its policy and chose events to build a physics and engineering community. At meetings, I made a point to help new members with homework and course advising. The chapter also funded and sent seven members to the 2025 Physics and Astronomy Congress, connecting them with the physics community and graduate schools. I have also served SPS as Secretary and now Treasurer, and served as President of the Carthage Rocketry Club.

</div>
</div>

<hr>

## Space for Teachers: Project Hail Mary

<div class="sec-row media-right">
  <div class="sec-media">
    {% include figure.liquid loading="lazy" path="assets/img/hail_mary_models.jpg" title="Project Hail Mary demo model" class="img-fluid rounded z-depth-1" %}
    <div class="caption">The finished Project Hail Mary demo model packaged to be shipped for presentation at a Yuri's Night Gala</div>
  </div>
  <div class="sec-text" markdown="1">

Demo Model Designer · Oct 2025 – Apr 2026

- Designed and fabricated a 1:72-scale model of the Hail Mary as described in _Project Hail Mary_ by Andy Weir
- Tested the fabricated model with a 1 meter tether length spinning at 3 RPM, using a variable center-of-mass ring adjusted for modular weight placement
- Wrote the operating manual and documentation for the demo model for presentation at a Yuri's Night gala in Los Angeles, CA

I designed and built a 1:72-scale demonstration model for the Space for Teachers Project Hail Mary Design Challenge, which shows teachers how two tethered masses rotating about their center of mass produce a known centrifugal acceleration.

</div>
</div>
