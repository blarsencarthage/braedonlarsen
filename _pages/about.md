---
layout: about
title: Home
permalink: /
subtitle: B.S. Physics · B.A. Applied Engineering · Minor in Mathematics · Carthage College

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<!-- home-banner-style: banner photo behind the name, and first name not bold. Swap the image by replacing assets/img/banner.jpg. -->
<style>
  .post-title .font-weight-bold {
    font-weight: inherit;
  }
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
      url("{{ '/assets/img/banner.jpg' | relative_url }}") center 45% / cover no-repeat;
  }
  .post > .post-header .post-title,
  .post > .post-header .post-title span,
  .post > .post-header .desc {
    color: #fff !important;
  }
</style>

<!-- Portrait + About Me row: photo on the left, About Me beside it (drops below on phones), on a soft gradient. -->
<style>
  .intro-row {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    align-items: center;
    margin-bottom: 2rem;
    padding: 1.5rem;
    border-radius: 12px;
    background: linear-gradient(135deg, rgba(181, 9, 172, 0.18), rgba(181, 9, 172, 0.02));
    background: linear-gradient(
      135deg,
      color-mix(in srgb, var(--global-theme-color) 22%, transparent),
      color-mix(in srgb, var(--global-theme-color) 3%, transparent)
    );
  }
  .intro-photo {
    flex: 0 0 280px;
    max-width: 100%;
  }
  .intro-photo figure {
    margin: 0;
  }
  .intro-text {
    flex: 1 1 300px;
    min-width: 0;
    font-size: clamp(1.05rem, 0.73rem + 0.71vw, 1.6rem); /* grows with the screen so the text block stays about as tall as the portrait */
    line-height: 1.7;
  }
  .intro-text h2 {
    font-size: 2.4rem;
  }
</style>

<div class="intro-row">
  <div class="intro-photo">
    {% include figure.liquid loading="eager" path="assets/img/prof_pic.jpg" title="Braedon Larsen" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="intro-text" markdown="1">

## About Me

I am a graduating senior with the class of 2027 from Carthage College with a B.S in Physics and B.A in Applied Engineering with a minor in mathematics. I choose physics and engineering as I have always enjoyed large open ended problems and combining both of these fields provides me with many. After graduation, I plan to pursue a PhD researching advanced spacecraft propulsion methodologies focusing on experimental diagnostic systems. I have prepared myself for this next step by gaining research experience in microgravity fluids and spacecraft propulsion systems during my undergraduate.

  </div>
</div>

## Skills Summary

<!-- Skills dropdowns: click a category to open it. -->
<style>
  details.skills {
    margin-bottom: 1rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  details.skills > summary {
    font-size: 1.5rem;
    cursor: pointer;
    padding: 0.25rem 0 0.5rem;
  }
  details.skills[open] > summary {
    margin-bottom: 0.5rem;
  }
</style>

<details class="skills" markdown="1">
<summary>Technical Skills</summary>

- **Technical Writing**
  - Fluent in writing in Latex and Markdown for drafting and preparation of academic writing.
- **Engineering Design**
  - Familiar with multiple different CAD software for drafting and design of parts
  - CAD: SOLIDWORKS, Autodesk Fusion and Inventor, Onshape, KiCad
  - Knowledge of engineering documentation and report writing ([Applied Engineering Degree]({{ '/portfolio/applied-engineering/' | relative_url }}))
- **Computer Programming**
  - Formal coursework lead to projects developing in: Java, C, C#, Swift, Python, and MATLAB
  - Programming and Analysis: Python (NumPy, Pandas, TrackPy, OpenCV, Matplotlib), C, C#, MATLAB (Phased Array Toolbox, Data Plotting), Java, JavaScript (WebUI Design), LabVIEW (LXI Interfacing), Mathematica
  - Software development of experimental control software for suborbital payload written in Python and C ([M.U.T.T.]({{ '/portfolio/mutt/' | relative_url }}))
- **Flight and Embedded Systems**
  - C and Python flight software, Linux, Raspberry Pi, Arduino, Windows IoT Services
- **Manufacturing Equipment**
  - FDM 3D printing, CO2 laser cutting, 3-Axis Milling, Carpentry Tools, Stick Welding, Electronics Soldering
- **Project and Information Management**
  - Managed several repos for research projects using Git on Github
  - Monday.com, Agile Development, Git, LaTeX, Obsidian.md, Todoist

</details>

<details class="skills" markdown="1">
<summary>Transferable Skills</summary>

- **Communication**
  - Coordinated CRL team and managed project deliverables and deadlines ([Extracurricular Projects]({{ '/portfolio/extracurriculars/' | relative_url }}))
- **Presentation Skills**
  - Prepared and presented formal oral and poster presentations for academic conferences
  - Prepared lectures to be given in class as part of both ([Academic Work and Teaching]({{ '/portfolio/in-class-work/' | relative_url }}))
- **Teaching**
  - Undertaken preceptor role for upper level physics courses teaching peers additional content and tutoring gaps in knowledge from lecture
- **Independent Learning**
  - Learned Finite Element and Monte Carlo simulation skills for creating acoustic fluid simulations ([M.U.T.T.]({{ '/portfolio/mutt/' | relative_url }}))

</details>

<details class="skills" markdown="1">
<summary>Research &amp; Physics Skills</summary>

- **Data Analysis**
  - Researched, designed, and tested data analysis algorithms for detecting gas colloids in cylindrical tanks using optical cameras ([M.U.T.T.]({{ '/portfolio/mutt/' | relative_url }}))
- **Simulation and Modeling**
  - COMSOL Multiphysics, SOLIDWORKS Simulation, Autodesk FEA, Blender Cycles Ray-Tracing, Python Optimization and Parameter Space Mapping
- **Experimental Design**
  - Designed and tested optical rigging system for calculating 3D "refraction field" to measure the change in apparent size of objects from within cylindrical tank. ([M.U.T.T.]({{ '/portfolio/mutt/' | relative_url }}))
  - Lab Equipment: Instron Material Testing Systems, Armfield C30 Wind Tunnel, Pickering LXI Cabinet, Arbitrary Waveform Generators, Oscilloscopes
- **Literature Research**
  - Developed research hypotheses and searched to find suitable pieces of literature and extract pertinent information from them on multiple occasions.

</details>

<!--
Photo reel: cycles every 5 seconds (pauses while the mouse is over it). To edit a slide, change its file name (src) or caption (data-caption).
To add a slide, copy one <img ...> line. Images are shown whole, so portrait and landscape photos both fit.
-->
<div class="reel" id="photo-reel">
  <div class="reel-frame">
    <img class="reel-slide active" src="{{ '/assets/img/nasa_photo.jpg' | relative_url }}" alt="NASA headshot" data-caption="NASA Portrait from my time as a OSTEM intern">
    <img class="reel-slide" src="{{ '/assets/img/nasa_shuttle_pose.jpg' | relative_url }}" alt="Space Shuttle trainer at Johnson Space Center" data-caption="Me next to a space shuttle simulator at JSC's Mission Control Center">
    <img class="reel-slide" src="{{ '/assets/img/nasa_group.jpg' | relative_url }}" alt="OSTEM interns at Johnson Space Center" data-caption="Carthage students at our OSTEM internships at JSC from left to right: Gabe K., Owen B., Braedon L., Juliana A.">
    <img class="reel-slide" src="{{ '/assets/img/mutt_physcon_poster.jpg' | relative_url }}" alt="M.U.T.T. poster at PhysCon 2025" data-caption="Me next to my poster on computer vision algorithms for MUTT at the 2025 Physics and Astronomy Congress">
    <img class="reel-slide" src="{{ '/assets/img/cover_extracurriculars.jpg' | relative_url }}" alt="Collegiate Rocket Launch" data-caption="Me next to my Tripoli level I cerifacation rocket">
    <img class="reel-slide" src="{{ '/assets/img/sps_trebuchet.jpg' | relative_url }}" alt="SPS trebuchet" data-caption="SPS's in-house built trebuchet for launching pumpkins 150 ft for our annual harvest hurl event">
    <img class="reel-slide" src="{{ '/assets/img/physcon_group.jpg' | relative_url }}" alt="Carthage SPS members at PhysCon 2025" data-caption="SPS members attending the 2025 Physics and Astronomy Congress in Denver, CO Left to right: Jordan B., Brookelyn V., Teagan S., Braedon L. (me), Ty S., Skylar F., and Owen B.">
    <img class="reel-slide" src="{{ '/assets/img/purdue_group.jpg' | relative_url }}" alt="Group at Purdue University" data-caption="SPS members attending the 2025 Cu*IP conference at Purdue University">
    <button class="reel-btn reel-prev" type="button" aria-label="Previous photo">&#8249;</button>
    <button class="reel-btn reel-next" type="button" aria-label="Next photo">&#8250;</button>
  </div>
  <div class="caption reel-caption"></div>
  <div class="reel-dots"></div>
</div>

<style>
  .reel {
    max-width: 720px;
    margin: 2rem auto 0;
  }
  .reel-frame {
    position: relative;
    aspect-ratio: 4 / 3;
    border-radius: 8px;
    overflow: hidden;
    background: rgba(0, 0, 0, 0.06);
  }
  .reel-slide {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: contain;
    opacity: 0;
    transition: opacity 0.8s ease;
  }
  .reel-slide.active {
    opacity: 1;
  }
  .reel-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    border: 0;
    border-radius: 50%;
    width: 2.25rem;
    height: 2.25rem;
    font-size: 1.5rem;
    line-height: 1;
    color: #fff;
    background: rgba(0, 0, 0, 0.45);
    cursor: pointer;
  }
  .reel-prev {
    left: 0.5rem;
  }
  .reel-next {
    right: 0.5rem;
  }
  .reel-dots {
    text-align: center;
  }
  .reel-dots button {
    width: 0.6rem;
    height: 0.6rem;
    margin: 0 0.25rem;
    padding: 0;
    border: 0;
    border-radius: 50%;
    background: var(--global-divider-color);
    cursor: pointer;
  }
  .reel-dots button.active {
    background: var(--global-theme-color);
  }
</style>

<script>
  (function () {
    var reel = document.getElementById("photo-reel");
    if (!reel) return;
    var slides = reel.querySelectorAll(".reel-slide");
    var caption = reel.querySelector(".reel-caption");
    var dotsBox = reel.querySelector(".reel-dots");
    var i = 0;
    var timer = null;
    var dots = [];
    slides.forEach(function (_, k) {
      var b = document.createElement("button");
      b.type = "button";
      b.setAttribute("aria-label", "Show photo " + (k + 1));
      b.addEventListener("click", function () {
        show(k);
        restart();
      });
      dotsBox.appendChild(b);
      dots.push(b);
    });
    function show(k) {
      i = (k + slides.length) % slides.length;
      slides.forEach(function (s, n) {
        s.classList.toggle("active", n === i);
      });
      dots.forEach(function (d, n) {
        d.classList.toggle("active", n === i);
      });
      caption.textContent = slides[i].getAttribute("data-caption") || "";
    }
    function restart() {
      clearInterval(timer);
      if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
      timer = setInterval(function () {
        show(i + 1);
      }, 5000);
    }
    reel.querySelector(".reel-prev").addEventListener("click", function () {
      show(i - 1);
      restart();
    });
    reel.querySelector(".reel-next").addEventListener("click", function () {
      show(i + 1);
      restart();
    });
    reel.addEventListener("mouseenter", function () {
      clearInterval(timer);
    });
    reel.addEventListener("mouseleave", restart);
    show(0);
    restart();
  })();
</script>
