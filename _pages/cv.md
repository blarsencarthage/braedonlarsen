---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 2
---

<!-- Content matches assets/pdf/cv.pdf (CV of 2026-12-01). Source draft: professionalVault "40. Professional Resources/Fall 26 CV - Draft III.md". -->

<p><a href="{{ '/assets/pdf/cv.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Download CV (PDF)</a></p>

## Education

**Carthage College**, Kenosha, WI · Aug 2023 – May 2027 · CGPA: 3.640

- **Bachelor of Science — Physics** · Primary Major GPA: 3.635
  - Thesis: In development · Spring 2027
- **Bachelor of Arts — Applied Engineering**
  - Thesis: Development of a Warm Gas Thruster Test Stand · Fall 2026 · Advisor: Dr. R. Crowley
- **Minor — Mathematics**

## Research Experience

**NASA OSTEM MOSAICS EP4 Intern** — Johnson Space Center · Houston, TX · Jun 2026 – Aug 2026

- _Microgravity Ullage Trapping Technology_ · PI: Dr. Kevin Crosby
  - Project goal: use a phased array of ultrasonic transducers to generate a pressure null that traps gas nucleated from liquid propellant, creating phase separation of liquid and gas in microgravity for refueling operations
  - Wrote Python flight software for the experiment flight computer, taking spacecraft inputs over RS-422
  - Commanded the relay power distribution board and arbitrary waveform generators, sequencing subsystem power-up and experiment start from the flight timeline
  - Extended data analysis to determine 3D bubble size and position in the cylindrical tank from optical cameras using multiple camera perspectives
  - Developed a resonant-radiation-force model of a 100 kHz phased-array acoustic trap to predict pressure-null generation locations inside a bounded model of the tank

**NASA OSTEM MOSAICS Intern** — Johnson Space Center · Houston, TX · Jun 2025 – Aug 2025

- _Microgravity Ullage Trapping Technology_ · PI: Dr. Kevin Crosby
  - Developed theoretical models of single-bubble behavior of nucleated gas volume within a tank of FC-72 with ultrasonic acoustic fields propagating through it
  - Determined early sizing constraints for the upper experimental compartment and data collection systems, based on predicted bubble size, dissolved gas volume, and payload size limits
  - Developed 2D bubble position and size analysis in Python using TrackPy and OpenCV to feed design decisions
- _Intuitive Machines IM-3 Modal Propellant Gauging Test Stand_ · Jun 2025 – Jul 2025 · PI: Eric Hurlbert
  - Project goal: test stand for measuring the modal response of a tank vibrated by white noise as fluid levels change, improved to give Intuitive Machines test data for their avionics
  - Redesigned and rebuilt an existing modal propellant gauging (MPG) test stand, including changes to damping of pumps and actuators, shielding of high-current electronics, and reinforcement of the structural frame
  - Produced experimental data identifying the relationship between the modal response of the tank and the amount of fluid present, while accounting for sloshing of the tank
  - Collaborated with avionics engineers at Intuitive Machines to provide usable test data to run through their custom-designed MPG avionics

**Student Researcher — Carthage Microgravity Lab** · Kenosha, WI · Aug 2024 – Present

- _Microgravity Ullage Trapping Technology_ · May 2025 – Present · PI: Dr. Kevin Crosby
  - Extended data analysis techniques developed over the summer to account for third-dimension effects, such as differing amounts of refraction and differences in observed diameter based on distance from the camera
  - Performed ray tracing simulations to guide camera placement within the experimental compartment and to quantify the effects of refraction on observed bubble diameter
- _Microgravity Ullage Detection (MUD)_ · Fall 2024 – Spring 2026 · PI: Dr. Kevin Crosby
  - Project goal: use piezoelectric (PZT) patches to determine the location of a gas-phase ullage within a tank of differing liquid percentages in microgravity
  - Assembled the payload's electrical systems, bench-testing each component's performance against tolerances before integration
  - Wrote testing documentation and CAD FEA results for power budgeting and load allowances in accordance with Blue Origin flight requirements
  - Updated C flight software on Raspberry Pi OS payload computers for newer hardware
- _Modal Propellant Gauging — Propellant Refueling On-Orbit Transfer Operations (MPG–PROTO)_ · Fall 2024 – Fall 2026 · PI: Dr. Kevin Crosby
  - Project goal: develop the relation between the modal response of a tank at a static fill level and that of tanks at fractional fill levels under microgravity conditions
  - Serviced and repaired the payload after its 4th suborbital flight and, after the final 5th flight, decommissioned the payload to make it safe for display
  - Diagnosed and fixed hardware faults in ground testing before the 5th flight, including short circuits from the high g-loads the payload experienced during emergency separation
  - Analyzed flight video data to determine the fluid fill level using video markers and the timeline of mission events

## Teaching Experience

**Preceptor, PHY3200 Classical Mechanics** — Carthage College · Fall 2026 · Instructor: Dr. Jean Quashnock

- Led one weekly precept session (10 students, 2 hrs/week) outside lecture
- Reviewed lecture content and taught extension material from _Classical Mechanics_ by John R. Taylor
- Worked through textbook and homework problems in detail and held one-on-one sessions by appointment

## Publications

- Wheeler, J. L., Brown, J. W., Romero-Calvo, Á., Bonnett, O., Farmer, S., **Larsen, B.**, Alvarez, J., and Crosby, K., "Acoustic Ullage Management for Microgravity Tank Venting: Design, Modeling, and Preliminary Experiments," _AIAA SciTech 2027 Forum_, Orlando, FL, Jan. 2027. (Accepted)
- **Larsen, B.**, and Crosby, K., "MUTT Optics and Data Analysis Techniques," _JURPA_ (in preparation)

## Presentations

- **Larsen, B.**, and Crosby, K., "Geometric Feature Finding for 3D Bubble Localization in Acoustic Microgravity Phase-Separation" — Midstates Undergraduate Research Symposium, St. Louis, MO · Nov 2026
- EP Branch Intern Exit Presentations, EP4 Intern Exit Pitch — Houston, TX · Aug 2026
- Alvarez, J., Bonnett, O., Klinepeter, G., and **Larsen, B.**, "Development of a Suborbital Payload for Acoustic Phase Separation" — MOSAICS Student Symposium, Houston, TX · Jul 2026
- Flight Readiness Review, Microgravity Ullage Trapping Technology, NASA TechLeap Review Panel — Atlanta, GA · May 2026
- Critical Design Review, Microgravity Ullage Trapping Technology, NASA TechLeap Review Panel — Kenosha, WI · Jan 2026
- **Larsen, B.**, Bonnett, O., and Crosby, K., "Applying the Crocker-Grier Feature Finding Algorithm for Data Analysis of Resonant Acoustic Control of Dissolved-Gas Nucleation for Propellant Transfer Operations" — Physics and Astronomy Congress (PhysCon), Denver, CO · Oct 2025
- OSTEM Intern Exit Presentation, Microgravity Ullage Trapping Technology EP4 Progress Update — Houston, TX · Aug 2025
- Alvarez, J., Bonnett, O., Farmer, S., Farr, S., and **Larsen, B.**, "Acoustic Phase Separation for In-Space Refueling" — MOSAICS Student Symposium, Houston, TX · Jul 2025

## Projects

**Applied Engineering Thesis — Development of a Warm Gas Thruster Test Stand** · Aug – Dec 2026 ([more]({{ '/portfolio/engineering-thesis/' | relative_url }}))

- Designed a benchtop resistojet test stand to measure specific impulse gains in small-scale thrusters under added heat from a gas heat exchanger, and developed a CAD model in Onshape
- Designed a custom copper-block heat exchanger to improve the specific impulse of the exhaust gas
- Constrained the system to produce ~10 N of thrust using a mass flow rate of 14 g/s at 250 psig input pressure
- Predicted an 8.6% improvement in exhaust specific impulse after engaging the heat exchanger, based on flow and heat-transfer calculations

**WSGC Collegiate Rocket Launch — Team Lead** · Nov 2025 – Apr 2026 ([more]({{ '/portfolio/rocket-launch/' | relative_url }}))

- Managed a six-person team, covering scheduling, deliverables, and timelines, and taught new members rocketry practices and how to work on an engineering team
- Wrote design documentation justifying design decisions for both a critical design review and a flight readiness review
- Oversaw subteam presentations on design decisions and led discussions on the pros and cons of their decisions
- Led flight software development in C on an Arduino Nano that actuated control surfaces to orient the rocket in response to IMU orientation, acceleration, and mission time
- Achieved an apogee of 2800 ft vs the 3200 ft target, with a successful deployment of the active control system rolling 90 degrees and back, then passively maintaining the current roll

**Space for Teachers: Project Hail Mary — Demo Model Designer** · Oct 2025 – Apr 2026 ([more]({{ '/portfolio/project-hail-mary/' | relative_url }}))

- Designed and fabricated a 1:72-scale model of the Hail Mary as described in _Project Hail Mary_ by Andy Weir
- Tested the fabricated model with a 1 meter tether length spinning at 3 RPM, using a variable center-of-mass ring adjusted for modular weight placement
- Wrote the operating manual and documentation for the demo model for presentation at a Yuri's Night gala in Los Angeles, CA

**Engineering Practice I and II Cumulative Project — Experimentation Lead** · Aug 2024 – May 2025 ([more]({{ '/portfolio/engineering-practice/' | relative_url }}))

- Designed and built a custom test rig to measure decay in caster wheel diameter using a 20 lb static load with a fixed time interval for each wheel
- Measured decay rates across 4 wheel types and identified the wheel with the slowest decay, which lost 7.8 mm of diameter over 40 minutes of experimental runtime on a belt-fed abrasive surface
- Justified the selection of the wheel with the slowest decay rate based on additional ergonomic and maneuverability testing of a prototype cart with those wheels mounted

## Technical and Course Reports

- **Larsen, B.**, "Relaxation Method for Solving Poisson's Equation of Electric and Magnetic Potentials" — PHY4300, Electricity and Magnetism · Apr 2026
- **Larsen, B.**, and Farmer, S., "When Ionized Oil Proved Quantization: Data Analysis Techniques in Ionized Drops of Oil for Determining Electron Charge" — PHY4120, Experimental Physics · Jan 2026
- **Larsen, B.**, "Identification of Variable Materials Using Materials Lab Techniques" — EGR3100, Engineering Materials · Dec 2025
- **Larsen, B.**, "The Most Abundant and Useful Fluid Around: A Thermodynamic Analysis of Water and the Rankine Cycle" — PHY3300, Thermal Physics · Dec 2025

## Awards and Honors

- **Carthage College Department of Physics and Astronomy** — TechLeap Fellowship · May 2026
- **Carthage College Department of Physics and Astronomy** — Excellent Scholarship Award · May 2026
- **Wisconsin Space Grant Consortium** — Undergraduate Scholarship Award · Spring 2026
- **Carthage College Department of Physics and Astronomy** — MOSAICS Fellowship · May 2025
- **Carthage College Department of Physics and Astronomy** — Outstanding Society of Physics Students Member · May 2025

## Skills

- **Programming and Analysis:** Python (NumPy, Pandas, TrackPy, OpenCV, Matplotlib), C, C#, MATLAB (Phased Array Toolbox, Data Plotting), Java, JavaScript (WebUI Design), LabVIEW (LXI Interfacing), Mathematica
- **Simulation and Modeling:** COMSOL Multiphysics, SOLIDWORKS Simulation, Autodesk FEA, Blender Cycles Ray-Tracing, Python Optimization and Parameter Space Mapping
- **Flight and Embedded Systems:** C and Python flight software, Linux, Raspberry Pi, Arduino, Windows IoT Services
- **Project and Information Management:** Monday.com, Agile Development, Git, LaTeX, Obsidian.md, Todoist
- **Manufacturing Equipment:** FDM 3D printing, CO2 laser cutting, 3-Axis Milling, Carpentry Tools, Stick Welding, Electronics Soldering
- **Lab Equipment:** Instron Material Testing Systems, Armfield C30 Wind Tunnel, Pickering LXI Cabinet, Arbitrary Waveform Generators, Oscilloscopes
- **CAD:** SOLIDWORKS, Autodesk Fusion and Inventor, Onshape, KiCad

## Activities and Leadership

- **Society of Physics Students, Carthage Chapter** — Secretary · 2024–25, President · 2025–26, Treasurer · 2026–27
- **Carthage Rocketry Club** — President · 2025–26
- **Carthage Wind Orchestra** — Principal Euphonium · 2024 – Present
- **Carthage Philharmonic Orchestra** — Visiting Euphonium · Spring 2025
