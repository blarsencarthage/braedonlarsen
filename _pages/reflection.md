---
layout: page
permalink: /reflection/
title: Reflection
nav: true
nav_order: 3
---

<!-- Banner: the photo of me presenting behind the page title (same photo as the Home banner). -->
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
      url("{{ '/assets/img/banner.jpg' | relative_url }}") center / cover no-repeat;
  }
  .post > .post-header .post-title,
  .post > .post-header .post-description {
    color: #fff !important;
  }
</style>

<!-- Capstone Reflection: copied from Reflections/Capstone Reflection - Draft II.md (2026-12-11). -->

## Capstone Reflection

When I started at Carthage, I came in as a double B.S. in physics and engineering with minors in biology and mathematics. I didn't really know what it meant to be a physicist. I knew I enjoyed physics, in particular astronomy from my time in Science Olympiad, but as a kid who liked math, I was only ever told by adults to become an engineer and never told to consider being a scientist.

I learned what it meant to study physics quickly. After plotting out all of my courses and considering which classes best aligned with what I wanted to do, I arrived at a B.S. in Physics and a B.A. in Applied Engineering, a combination only truly practical at a liberal arts school like Carthage.

Settling my majors by my sophomore year left the next big question of what I wanted to do after Carthage. That question was much harder to answer, so I took on new responsibilities and explored different fields. This is where I picked up research with the Microgravity Lab, first on the Microgravity Ullage Detection (MUD) and MPG-PROTO payloads, and eventually my two NASA internships at Johnson Space Center.

Early in my work on MUTT, Dr. Crosby asked me to research bubble nucleation and determine how it affected the design of the project's tank. I had not yet taken the upper-level courses much of the work required, but I did the research over the course of a week and came up with my own conclusion. When I asked him what he thought of my process, he told me my content was okay, but he needed documentation showing how my understanding progressed, because I had made mistakes in my assumptions and he couldn't see where they entered. After this, I began writing down or dictating my thoughts as I have them and revising my notes to build my knowledge, a habit I have kept on every project since.

Later on MUTT, my first benchtop camera design failed. Refraction through the fluid and the cuvette distorted apparent bubble diameters by over 21%, and a single camera couldn't separate a bubble's size from its depth. I redesigned the system around multiple synchronized cameras and a ray-tracing model of the refraction. It was the first time I used the measurements and theory of physics and the design and experimentation of engineering on the same problem.

What I have learned from this work is that I want to pursue a PhD in alternative propulsion technologies for spacecraft, specifically researching and developing new methods for electric and plasma based propulsion. I know I want this, not because I want a title, but because I enjoy doing the hard tasks of research. I want to work at a problem that is incredibly difficult and have the freedom to ask questions and, to some extent, learn what I want when I want.

Having made this decision, I shifted toward understanding how to succeed beyond a classroom and deepened my commitment to research and extracurriculars for the rest of my undergraduate career. MUTT gave me the opportunity to perform original research on a unique topic, and leading the Collegiate Rocket Launch team with Dr. Quashnock taught me far more about managing people than any class had.

Teaching changed how I learn as well. As a preceptor, I was asked to help tutor sections of algebra-based physics, and I worked with multiple students who proclaimed that they didn't like or want to do "math". Working with them, I had to change my approach to teaching and realize that physics isn't just the "math" behind equations. Being able to teach a topic requires a far more comprehensive understanding than learning it yourself, and I have explained my research the same way since, adjusting it for every audience from a classroom to NASA's review panels.

Working on research, extracurriculars, and two STEM degrees, however, came at a cost I didn't anticipate. In the spring of my junior year, I was leading the rocket team, serving as president of both the Society of Physics Students and the Rocketry Club, and preparing MUTT for its Flight Readiness Review, and for the first time I began to feel burned out. I have always had a really strong ability to focus, and I pride myself on how much my time management skills have developed throughout my undergraduate career. Even so, I found there is a physical limit to how much I can do well, and I was splitting my time across everything instead of giving any one task my full attention.

Finding that limit presented me with a new challenge: how do I maintain a work-life balance while still taking on enough complex work to be satisfied with it? That question has been my primary search over the past year, and the answer is not finished. What I do know is that while my tolerance for overwork is higher than many others', I have to acknowledge when I have hit my limit, and understand it ahead of time so that overwork does not become common.

Looking back, I came to Carthage not knowing what a physicist actually does, and I am leaving with an answer because I have spent three years doing it. My own answer is a combination of the measurements and theory of physics with the design and experimentation of engineering, and the large-scale problems of research are where that combination works best.

The part of my growth I did not plan for was learning my limits. Handing the rocket team to other members this fall was the first time I chose to do less so that the rest of my work would be better, and I am still working out what a sustainable pace looks like. I now try to find my limit before I pass it instead of after.

That is why I feel ready for a PhD. I do not expect it to be easy, and I do not expect to have the answers. I am ready because I know how I work. I need a hard problem, regular check-ins with room to work and document in between, and the discipline to stop before I burn out. MUTT left me with questions I could not answer in an internship, such as whether the acoustic field could be measured directly without disturbing it, and a PhD is where I can own those questions in full.

My research has followed spacecraft propellants, first how they behave in microgravity, then how adding heat raises their specific impulse. Now, I want to follow propellants further, as they are energized into plasmas, and ask how much of that energy reaches the exhaust.

My goal after a PhD is to lead research in propulsion, likely returning to NASA, this time at Glenn or Marshall, where I could contribute to electric propulsion for crewed exploration. I started college unsure whether a kid who liked math and astronomy could become a scientist, and I am finishing it ready to be one.
