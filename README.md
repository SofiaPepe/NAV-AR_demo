# AR walking navigation tasks

Three navigation tasks in **see-through augmented reality** that people complete by physically walking around a real room. I designed and built them in Unity for my PhD at Sapienza University of Rome to separate two things that standard tests usually mix: **choosing a route** and **executing it**, alongside topographical memory.

> **Status:** PhD project (Study 3 of my thesis), data collection ongoing. Results are not published yet, so this repository shows how the tasks work, not the data or the code.

| ACPP | BRPP | WalCT-AR |
|---|---|---|
| ![ACPP headset view](docs/images/acpp_headset_view.png) | ![BRPP headset view](docs/images/brpp_headset_view_2.png) | ![WalCT-AR headset view](docs/images/walct-ar_headset_view.png) |

*What the participant sees through the headset: virtual floor squares overlaid on the real laboratory floor.*

## Why walking, and why AR

Most navigation tests are done on paper or on a screen, while real navigation involves walking, turning and keeping track of your own movement. Navigation and gait are also among the abilities affected early in Alzheimer's disease, which makes ecologically valid measures of them clinically interesting.

AR keeps the real room visible, so people walk naturally and safely, while the software controls exactly what is shown and records every choice and movement.

## The three tasks

![Overview of the three AR tasks and their trial workflow](docs/images/task_overview.png)

*Overview of the three tasks, stage by stage (from my PhD thesis). Violet: the presented or learned sequence; orange: the participant's response. Insets show the headset view. The diagrams explain the tasks and are not individual movement records.*

### Alternating-Color Path-Planning Task (ACPP)
Planning without a memory load. Each trial shows 6–12 coloured squares: two green, plus red and blue ones. The participant starts from one green square, goes to a red one, then alternates red and blue, visits every coloured square once and ends on the other green square, taking the shortest route they can. Ten fixed configurations, presented in randomised order.

### Blocked-Route Path-Planning Task (BRPP)
Replanning a learned route. The participant first learns a seven-square sequence by walking it until it is reproduced correctly three times in a row. In the test trials, one or two squares of the sequence are blocked and only the blocked squares are shown. The participant must rebuild the sequence, keeping every other square in its original position and replacing each blocked one with a free square, again minimising the route length. Eight configurations: four with one blocked square, four with two.

<img src="docs/images/brpp_headset_view_1.png" alt="BRPP headset view" width="420">

### Walking Corsi Test in AR (WalCT-AR)
Topographical memory. An AR version of the Walking Corsi Test ([Piccardi et al., 2013](https://doi.org/10.1007/s10072-012-1175-x)), a locomotor version of the Corsi block-tapping test. Squares light up in sequence and the participant reproduces the sequence by walking to them. Sequences start at length 2 and get longer after a correct trial; the test stops after two errors at the same length. The result is the participant's maximum span.

## Setup

- **Engine:** Unity 6 (C#), with the Unity Input System and TextMeshPro
- **Headset:** PICO 4 Enterprise in video see-through mode (OpenXR PICO passthrough)
- **Layout:** 30 × 30 cm virtual floor squares. ACPP and BRPP use 18 squares in a 5 × 3 m doubled-Corsi layout; WalCT-AR uses 9 squares over 2.5 × 3 m
- **Interaction:** the participant walks onto a square and confirms the choice with the handheld controller
- **Calibration:** at the start of each session the virtual layout is aligned to the participant's starting position and heading, so the squares always sit in the same place on the real floor
- **Randomisation:** in ACPP and BRPP, trial order is shuffled with a seed derived from the participant code, so each participant's order is random but reproducible

## What the app records

The app saves one CSV file per session on the headset, with one row per trial containing:

- the sequence or configuration shown and the squares the participant selected, in order
- the time of each selection and the total response time
- whether the trial was correct and followed the rules
- time spent standing still
- the participant's horizontal position (X, Z) sampled during the trial, in calibrated room coordinates

From these logs the analysis derives **sequence optimality** (how close the chosen order of squares is to the shortest legal one), **locomotor directness** (how efficient the walked path is), **rule compliance**, **sequence-memory errors** (BRPP) and **maximum span** (WalCT-AR). For ACPP, the app also computes the optimal legal path for each configuration.

## Try it

**[▶ Try the interactive demo in your browser](https://sofiapepe.github.io/NAV-AR_demo/)**

A desktop version of the three tasks: walk around a virtual copy of the testing room with the keyboard and mouse (or the on-screen buttons on a phone) and try two example trials of each task, with the same rules and scores as the AR version. Layouts and trials in the demo are illustrative and differ from the research versions, and no data are collected.

## Code

The tasks were built in Unity 6 (C#) with AI-assisted development in VS Code. The source code is not public while the study is unpublished; it will be released after publication. If you are interested in using the tasks for research, please get in touch.

## Credits

Designed and developed by **Sofia Pepe** at the Spatial Cognition Lab, Department of Psychology, Sapienza University of Rome, under the supervision of **Prof. Laura Piccardi**. The study was approved by the CERT Ethics Committee of Sapienza University of Rome.

## License and reuse

© 2026 Sofia Pepe. All rights reserved. Text and images in this repository may not be reused without permission.

## Contact

[LinkedIn](https://www.linkedin.com/in/sofia-pepe-b626172b8/) · [Google Scholar](https://scholar.google.com/citations?user=WqnmFqMAAAAJ) · sofia.pepe@live.it
