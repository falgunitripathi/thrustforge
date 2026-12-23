---
title: 'ThrustForge: an interactive, browser-based gas-turbine cycle solver for teaching jet propulsion'
tags:
  - JavaScript
  - Python
  - React
  - jet propulsion
  - gas turbines
  - thermodynamics
  - engineering education
authors:
  - name: Falguni Tripathi
    orcid: 0009-0001-8169-1266
    affiliation: 1
affiliations:
  - name: School of Mechanical Engineering, Lovely Professional University, Jalandhar, Punjab, India
    index: 1
date: 19 December 2026
bibliography: paper.bib
---

# Summary

ThrustForge is an open-source, interactive website that solves the
design-point thermodynamic cycle of air-breathing jet engines in the
browser. A student picks an engine, a flight condition and component
parameters such as compressor pressure ratio, turbine inlet temperature
and component efficiencies, and the whole cycle re-solves instantly:
stagnation temperature and pressure at every station, fuel-air ratio,
thrust, thrust-specific fuel consumption (TSFC), and thermal, propulsive
and overall efficiencies. Every displayed number can be clicked to show
the formula that produced it, with the values substituted, in the style
of a textbook worked solution.

The site covers eight engine families: turbojet, turboprop, turboshaft,
turbofan, propfan, turboramjet, ramjet and scramjet. It also offers
variants that are usually only described in words in lecture notes: an
afterburner, a two-spool turbojet, and mixed-flow, geared and
three-spool turbofans. It is a static site with no server, so it runs on
any device with a web browser and costs nothing to host or use. It is
live at <https://falgunitripathi.github.io/thrustforge/>.

# Statement of Need

Gas-turbine cycle analysis is a core topic in undergraduate mechanical
and aerospace engineering courses. Students usually meet it through
long, hand-calculated worked examples [@ganesan2010; @saravanamuttoo2017;
@mattingly2006]. Each example fixes one set of inputs, so a student
rarely sees how the answer *changes* when a parameter changes, for
example why raising the bypass ratio lowers TSFC, or at what flight Mach
number a ramjet overtakes a turbojet. Repeating a full calculation by
hand for each "what if" takes too long to build that intuition.

Existing tools leave a gap for this audience. Professional
cycle-analysis programs such as GasTurb [@kurzke_gasturb] are powerful
but commercial, and they are built for engineers who already know the
subject. Free educational simulators such as NASA's EngineSim
[@nasa_enginesim] are approachable but cover fewer engine types and do
not show the formula behind each number. ThrustForge aims to sit between
the two. It is free and open, it covers the full range of engines in a
typical B.Tech propulsion syllabus, and it keeps the calculation
transparent, so a student can check any value against their own notes.

ThrustForge is meant to be used alongside a lecture course: by
instructors to demonstrate trends live in class, and by students to
check homework answers and explore parameter effects on their own.

# Features and use in teaching

- **Clickable formulas.** Each result opens a panel with the governing
  equation, the substituted values and a plain-language explanation.
- **Station-by-station engine diagram.** An expandable diagram labels
  each station as a numbered step and redraws when the student changes
  the layout, for example from an axial to a centrifugal compressor.
  Station tables and plots show how stagnation temperature and pressure
  change through the engine.
- **Built-in theory.** Clicking a term opens a plain-language
  explanation, and each engine has a short introduction with examples of
  where it is used.
- **Comparisons.** Students can compare two engines at the same flight
  condition, compare fuels (including a custom heating value for a new
  fuel), and view a "Which engine wins?" chart of
  TSFC against flight Mach number that shows each engine's natural speed
  range.
- **Parameter sweeps and saved configurations** for every engine, so a
  trend can be plotted rather than calculated point by point.
- **Real-engine presets.** Approximate published figures for engines
  such as the CFM56, T56, J79, J58 and Olympus 593 can be loaded so
  students can compare the simplified model with real hardware and
  discuss why the two differ.
- **Guided tour and challenges.** A short first-visit tour explains the
  page, and seven "try this" challenges set open-ended tasks, such as
  bringing turbofan TSFC below a target value.
- **Shareable links.** Every configuration is stored in the URL, so an
  instructor can send a class a link to an exact starting point.
- **Downloads.** Students can download a report of their configuration
  and a formula sheet listing every equation that engine uses, for
  revision or for checking hand calculations.

ThrustForge was released publicly in October 2026 and announced with an
open call for bug reports and physics feedback. Early visitors have come
mainly from India, and about half have used it on a phone, which
supports the decision to make every page work on small screens. It has
not yet been used in a structured classroom setting. The author plans to
trial it in an undergraduate propulsion course, and the shareable links,
guided tour and challenges were designed so that it works both for
in-class demonstration and for self-study.

# Implementation and verification

The physics was first written as a Python package with an automated
pytest suite of 125 tests, then ported module by module to JavaScript so
the website needs no server. The site is built with React and Vite and
deployed to GitHub Pages by GitHub Actions. To stop the two
implementations drifting apart, a parity script runs a set of engine
configurations through both and compares every intermediate and final
value to a relative tolerance of 10^-9^.

Formulas follow standard undergraduate references, chiefly Ganesan's
*Gas Turbines* [@ganesan2010] and the NPTEL course *Introduction to
Airbreathing Propulsion* [@de_nptel]. For an external check, the solver
reproduces Worked Example 7.5 of Ganesan [@ganesan2010], a complete
single-spool turbojet design point, matching the published station
values, thrust and specific fuel consumption to within rounding.
Comparing the two sources also exposed places where textbooks use
different but legitimate conventions, for instance for intake
efficiency and choked-nozzle exit temperature. ThrustForge implements
both conventions and documents which one is the default and why, which
is itself a useful discussion point for students.

The model is deliberately limited to what an undergraduate course
covers: single design-point analysis with constant gas properties in
the cold and hot sections, and the ISA troposphere. Reheat, regenerative
and intercooled cycles and turbine blade cooling are left out so as not
to overload a first course.

# Story of the project

The idea for ThrustForge came from the author's own experience as an
undergraduate. Gas-turbine numericals often run to two or three pages,
and keeping track of which formula applies at which engine station was
a constant source of confusion. A worked example also gives only one
answer: it never shows how the whole cycle responds when a single input
changes. The project was planned in August 2026, and coding began in
September with the aim of building an interactive solver for one
engine, the turbojet. The first version had
no diagram or visual aids, only numbers. Building it proved so enjoyable
that the scope grew one engine at a time to all eight families, with
spool and flow variants, an afterburner, and an engine diagram that
redraws with every choice. Later additions, such as built-in theory,
engine introductions with real-world examples, a guided tour and
challenges, were aimed at newcomers who may never have studied a jet
engine before. The complete version was released in October 2026.

# AI usage disclosure

Generative AI was used in developing this software and in preparing
this paper. Most of the source code, including the Python solver, its
JavaScript port and the website, was written with the help of Claude
Code (Anthropic), working under the author's direction. The author chose
the scope and features, decided which formulas and references to follow,
tested the site, and checked results against published textbook
examples, which the automated tests confirm. This paper was drafted with
the same assistant from the author's own notes and narration, then
reviewed and edited by the author. The author takes full responsibility
for the software and the paper.

# Acknowledgements

<!-- TODO: thank anyone who helped, e.g. your professor or testers.
Remove this section if empty. -->

# References
