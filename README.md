<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Fluids Study Archive: four university fluid mechanics courses, sorted by unit and compiled into bookmarked PDFs" width="100%">
</picture>

<p align="center">
  <a href="#recommended-study-path"><img alt="Start here: study path" src="https://img.shields.io/badge/start_here-study_path-1F6FB2?style=flat-square"></a>
  <a href="#courses"><img alt="4 courses" src="https://img.shields.io/badge/courses-4-0E8A7E?style=flat-square"></a>
  <img alt="788 PDFs" src="https://img.shields.io/badge/PDFs-788-0F1B2D?style=flat-square">
  <a href="#munson-chapter-map"><img alt="Textbook: Munson 9th ed. SI" src="https://img.shields.io/badge/textbook-Munson_9e_SI-7A8699?style=flat-square"></a>
  <a href="#sources-and-license"><img alt="MIT folders: CC BY-NC-SA 4.0" src="https://img.shields.io/badge/MIT_folders-CC_BY--NC--SA_4.0-A0AEC0?style=flat-square"></a>
</p>

## About

I'm learning fluid mechanics from **Munson, Young and Okiishi's *Fundamentals of Fluid Mechanics*, 9th edition (SI version)**.
Along the way I collected the best open university course materials I could find and organized them so that every topic can be studied the same way: textbook first, then progressively harder problems with full solutions.

Everything here is a PDF you can read online or download. Each course comes in two forms:

- **`By-Unit/`**: one folder per unit with the original PDFs and a README table that pairs every problem with its solution
- **`Compiled/`**: the same material merged into a few PDFs in course order, with bookmarks, for reading straight through or printing

## Recommended study path

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/study-path-dark.png">
  <img src="assets/study-path-light.png" alt="Recommended study path: 1 textbook concepts, 2 textbook problems, 3 Purdue ME 30900, 4 MIT OpenCourseWare" width="100%">
</picture>

For each topic:

1. **Textbook concepts.** Read the chapter in Munson.
2. **Textbook problems.** Work Munson's end-of-chapter problems before looking anywhere else.
3. **Purdue ME 30900.** Watch the lecture videos, then work the matching worked examples. Each one has a brief and a detailed solution.
4. **MIT OpenCourseWare.** Go deeper, in this order: **MIT 1.060** (undergraduate; its textbook is also by Young, Munson and Okiishi), the fluids part of **MIT 16.01** (aerodynamics), then **MIT 2.25** (graduate).

The [chapter map](#munson-chapter-map) shows where each Munson chapter is covered in every course.

## Courses

| Course | Level | What's inside | Browse |
|:--|:--|:--|:--|
| **[Purdue ME 30900](PURDUE_ME30900/)**<br><sub>Introduction to Fluid Mechanics · Prof. Carl Wassgren</sub> | Undergraduate | Readings, lecture notes, 282 worked examples with solutions, lecture videos, the 1,682-page notes book | [14 units](PURDUE_ME30900/By-Unit/) · [compiled](PURDUE_ME30900/Compiled/) |
| **[MIT 1.060](MIT_1.060/)**<br><sub>Engineering Mechanics II · Spring 2006</sub> | Undergraduate | 34 sets of lecture notes, 10 recitations, 9 problem sets with solutions, tests and finals | [7 units + exams](MIT_1.060/By-Unit/) · [compiled](MIT_1.060/Compiled/) |
| **[MIT 16.01 Fluids](MIT_16.01_Fluids/)**<br><sub>Unified Engineering, fluid mechanics · 2005–06</sub> | Undergraduate (aero) | 41 sets of lecture notes, muddy points, concept questions, problems with solutions, 4 quizzes | [8 units + quizzes](MIT_16.01_Fluids/By-Unit/) · [compiled](MIT_16.01_Fluids/Compiled/) |
| **[MIT 2.25](MIT_2.25/)**<br><sub>Advanced Fluid Mechanics · Fall 2013</sub> | Graduate | 13 problem sets, 2 quizzes and a final, all with solutions, plus class notes | [12 units](MIT_2.25/By-Unit/) · [compiled](MIT_2.25/Compiled/) |

```text
fluids-study-archive/
├── PURDUE_ME30900/     By-Unit/ (14 units)          Compiled/ (readings, notes, examples, notes book)
├── MIT_1.060/          By-Unit/ (7 units + exams)   Compiled/ (notes, problem sets, solutions, recitations, exams)
├── MIT_16.01_Fluids/   By-Unit/ (8 units + quizzes) Compiled/ (notes, problems, solutions, quizzes)
└── MIT_2.25/           By-Unit/ (12 units)          Compiled/ (all problems, all solutions, class notes)
```

## Munson chapter map

Where each chapter of Munson (9th edition, SI version) is covered in each course. Every link opens that unit's folder.

| Munson chapter | Purdue ME 30900 | MIT 1.060 | MIT 16.01 | MIT 2.25 |
|:--|:--|:--|:--|:--|
| **1** Introduction | [Basics](PURDUE_ME30900/By-Unit/01_Basics/)<br>[Kinematics & Viscosity](PURDUE_ME30900/By-Unit/03_Kinematics-and-Viscosity/) | [Properties & Hydrostatics](MIT_1.060/By-Unit/01_Fluid-Properties-and-Hydrostatics/) | [Basics & Aero Forces](MIT_16.01_Fluids/By-Unit/01_Fluid-Basics-and-Aerodynamic-Forces/) | [Continuum & Kinematics](MIT_2.25/By-Unit/01_Continuum-and-Kinematics/)<br>[Surface Tension](MIT_2.25/By-Unit/11_Surface-Tension/) |
| **2** Fluid Statics | [Fluid Statics](PURDUE_ME30900/By-Unit/02_Fluid-Statics/) | [Properties & Hydrostatics](MIT_1.060/By-Unit/01_Fluid-Properties-and-Hydrostatics/) | [Basics & Aero Forces](MIT_16.01_Fluids/By-Unit/01_Fluid-Basics-and-Aerodynamic-Forces/) | [Fluid Statics](MIT_2.25/By-Unit/02_Fluid-Statics/) |
| **3** Elementary Fluid Dynamics: The Bernoulli Equation | [Bernoulli](PURDUE_ME30900/By-Unit/06_Bernoulli/) | [Mass & Bernoulli](MIT_1.060/By-Unit/02_Mass-Conservation-and-Bernoulli/) | [Bernoulli & Potential Flow](MIT_16.01_Fluids/By-Unit/05_Bernoulli-and-Potential-Flow/) | [Inviscid Flow & Bernoulli](MIT_2.25/By-Unit/03_Inviscid-Flow-and-Bernoulli/) |
| **4** Fluid Kinematics | [Kinematics & Viscosity](PURDUE_ME30900/By-Unit/03_Kinematics-and-Viscosity/)<br>[Conservation of Mass](PURDUE_ME30900/By-Unit/04_Conservation-of-Mass/) | [Mass & Bernoulli](MIT_1.060/By-Unit/02_Mass-Conservation-and-Bernoulli/) | [Kinematics & Vorticity](MIT_16.01_Fluids/By-Unit/04_Kinematics-and-Vorticity/) | [Continuum & Kinematics](MIT_2.25/By-Unit/01_Continuum-and-Kinematics/) |
| **5** Finite Control Volume Analysis | [Conservation of Mass](PURDUE_ME30900/By-Unit/04_Conservation-of-Mass/)<br>[Linear Momentum](PURDUE_ME30900/By-Unit/05_Linear-Momentum/) | [Control Volumes](MIT_1.060/By-Unit/03_Control-Volume-Momentum-and-Energy/) | [Control Volumes](MIT_16.01_Fluids/By-Unit/03_Control-Volume-Analysis/) | [Control Volumes](MIT_2.25/By-Unit/04_Control-Volume-Theorems/) |
| **6** Differential Analysis of Fluid Flow | [Conservation of Mass](PURDUE_ME30900/By-Unit/04_Conservation-of-Mass/)<br>[Navier Stokes](PURDUE_ME30900/By-Unit/07_Navier-Stokes/) | [Navier Stokes](MIT_1.060/By-Unit/07_Navier-Stokes/) | [Kinematics & Vorticity](MIT_16.01_Fluids/By-Unit/04_Kinematics-and-Vorticity/)<br>[Bernoulli & Potential Flow](MIT_16.01_Fluids/By-Unit/05_Bernoulli-and-Potential-Flow/) | [Viscous Flow Equations](MIT_2.25/By-Unit/05_Equations-of-Viscous-Flow/)<br>[Potential Flow](MIT_2.25/By-Unit/08_Potential-Flow/)<br>[Vorticity & Circulation](MIT_2.25/By-Unit/09_Vorticity-and-Circulation/) |
| **7** Dimensional Analysis, Similitude, and Modeling | [Dimensional Analysis](PURDUE_ME30900/By-Unit/08_Dimensional-Analysis/) | — | [Dimensional Analysis](MIT_16.01_Fluids/By-Unit/02_Dimensional-Analysis/) | [Dimensional Analysis](MIT_2.25/By-Unit/06_Dimensional-Analysis/) |
| **8** Viscous Flow in Pipes | [Pipe Flows](PURDUE_ME30900/By-Unit/11_Pipe-Flows/)<br>[Flow Measurements](PURDUE_ME30900/By-Unit/12_Flow-Measurements/) | [Pipes, Pumps & Turbines](MIT_1.060/By-Unit/04_Pipe-Flow-Pumps-and-Turbines/) | — | [Viscous Flow Equations](MIT_2.25/By-Unit/05_Equations-of-Viscous-Flow/) |
| **9** Flow over Immersed Bodies | [Boundary Layers](PURDUE_ME30900/By-Unit/09_Boundary-Layers/)<br>[Lift & Drag](PURDUE_ME30900/By-Unit/10_Lift-and-Drag/) | [Drag & Lift](MIT_1.060/By-Unit/05_Drag-and-Lift/) | [Airfoils](MIT_16.01_Fluids/By-Unit/06_Airfoils/)<br>[Wings & Performance](MIT_16.01_Fluids/By-Unit/07_Wings-and-Aircraft-Performance/) | [Boundary Layers](MIT_2.25/By-Unit/10_Boundary-Layers/) |
| **10** Open-Channel Flow | — | [Open Channel Flow](MIT_1.060/By-Unit/06_Open-Channel-Flow/) | — | — |
| **11** Compressible Flow | [Compressible Flow](PURDUE_ME30900/By-Unit/14_Compressible-Flow/) | — | [Compressible Flow](MIT_16.01_Fluids/By-Unit/08_Compressible-Flow/) | — |
| **12** Turbomachines | [Fluid Machinery](PURDUE_ME30900/By-Unit/13_Fluid-Machinery/) | [Pipes, Pumps & Turbines](MIT_1.060/By-Unit/04_Pipe-Flow-Pumps-and-Turbines/) | — | — |

<sub>The map follows topics, not exact section numbers. A dash means the course does not cover that chapter.</sub>

## Downloading

- **One file:** open it and use the download button (*Download raw file*) at the top right.
- **Everything:** green **Code** button → **Download ZIP** (about 1 GB).

## Printing

Some Purdue example PDFs were made with Word for Mac, and some laser printers drop their figures (arrows, shapes, labels) even though they look fine on screen.
If that happens, print from Adobe Acrobat Reader with **Print → Advanced → Print As Image** turned on.

## Sources and license

- **MIT folders** (MIT 1.060, MIT 16.01 Fluids, MIT 2.25) come from [MIT OpenCourseWare](https://ocw.mit.edu/) and are licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The compilations and reorganization in those folders are shared under the same license. Each folder's `LICENSE.md` gives the full attribution:
  - Ole Madsen and David Gonzalez-Rodriguez, [*1.060 Engineering Mechanics II*](https://ocw.mit.edu/courses/1-060-engineering-mechanics-ii-spring-2006/), Spring 2006 ([license](MIT_1.060/LICENSE.md))
  - Mark Drela et al., [*16.01 Unified Engineering I–IV*](https://ocw.mit.edu/courses/16-01-unified-engineering-i-ii-iii-iv-fall-2005-spring-2006/), Fall 2005–Spring 2006, fluid mechanics part ([license](MIT_16.01_Fluids/LICENSE.md))
  - Gareth McKinley, [*2.25 Advanced Fluid Mechanics*](https://ocw.mit.edu/courses/2-25-advanced-fluid-mechanics-fall-2013/), Fall 2013 ([license](MIT_2.25/LICENSE.md))
- **PURDUE_ME30900**: © Carl Wassgren, Purdue University. The originals are public on the [course page](https://engineering.purdue.edu/~wassgren/teaching/ME30900/), with no open license stated. They are collected here, with attribution, for non-commercial study, and **will be taken down at the copyright holder's request** (please open an Issue).
- Munson's textbook is not included. This repository is not affiliated with Purdue University, MIT, or the textbook's authors and publisher. Please don't use it commercially.
- The banner and diagrams were made for this repository. The banner's streamlines are computed potential flow past a Joukowski airfoil.
