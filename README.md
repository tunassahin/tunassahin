## Hi, I'm Tuna

I'm a developer in Turin. I build open tests that catch wrong engineering answers from AI, and I write and review the engineering problems that models are trained and tested on. I grew up between our family workshop, where we take parts from CAD to CNC and 3D print, and robotics competitions (FRC, VEX, FLL, Robotex).

[tunasahin.com](https://tunasahin.com) · [Work with me](https://tunasahin.com/work-with-me/) · [Blog](https://tunasahin.com/blog/) · [MechCalc](https://tunasahin.com/mechcalc/)

Fourteen of the projects run in the browser: [question tolerances](https://tunasahin.com/projects/go-no-go/) · [answer graders](https://tunasahin.com/projects/grader-check/) · [column buckling](https://tunasahin.com/projects/column-buckling/) · [shaft fatigue](https://tunasahin.com/projects/fatigue-life/) · [airfoil](https://tunasahin.com/projects/airfoil-panel-method/) · [beam FEM](https://tunasahin.com/projects/beam-fem/) · [STL print estimate](https://tunasahin.com/projects/stl-print-cost/) · [DXF check](https://tunasahin.com/projects/dxf-check/) · [tolerance stack-up](https://tunasahin.com/projects/tolerance-stack/) · [G-code check](https://tunasahin.com/projects/gcode-check/) · [shop scheduler](https://tunasahin.com/projects/shop-scheduler/) · [robot arm](https://tunasahin.com/projects/robot-arm-control/) · [sheet nesting](https://tunasahin.com/projects/sheet-nest/) · [stock policy](https://tunasahin.com/projects/stock-policy/). They are JavaScript ports, checked against the Python versions.

### Experience

**AI training, reviewer** · *Mercor* · 2026 – present<br>
I started by writing expert-level engineering tasks and rubrics, then became a reviewer with trusted status. I check other experts' tasks: is the answer right, is the question clear, is it hard enough, and does the rubric grade it fairly.

**Mechanical engineering expert** · *AfterQuery* · 2026 – present<br>
I write and review mechanical engineering tasks for multimodal AI models, where the answer depends on a figure as well as the text.

**RL benchmark task author** · *Labelbox / Alignerr* · Jul – Aug 2026<br>
I built CFD benchmark environments for reinforcement learning, graded automatically against reference data and validated in CI.

**Design & manufacturing** · *Family workshop* · ongoing<br>
Jobs from the design to the finished part: SolidWorks, CNC machining and 3D printing.

**Freelance CAD & engineering** · *Self-employed, Italy* · Dec 2026 – present<br>
CAD models, technical drawings and engineering calculations. [What I can help with →](https://tunasahin.com/work-with-me/)

**3D design & printing** · *Own projects* · Feb 2026 – present<br>
I design and print my own parts and STL models, from CAD to slicing and testing.

### Certifications

- Mercor: Introduction to Agents, Mastering Model Mechanics, Building Better AI with Human Expertise, Shaping Safe and Aligned AI
- Claude Academy: Building with the Claude API, Tool use with the Messages API, Build an MCP server, Model Context Protocol: Advanced topics, Claude Code in action, AI capabilities and limitations
- Hugging Face: AI Agents Course (Unit 1: Fundamentals of Agents), LLM Course (Ch. 1 Fundamentals of LLMs, Ch. 3 Fine-tuning Language Models)

### Projects

| Project | What it does |
|---|---|
| [**engineering-ai-evals**](https://github.com/tunassahin/engineering-ai-evals) | Tests whether AI models read an engineering drawing or guess. Every beam drawing has a twin with one load changed. SketchBench generates hundreds of them and runs a model on them. Six models so far on 160 hard drawings: from 125 right (Gemini 3.5 Flash-Lite) to all 160 (Gemma 4 31B). [Play against it](https://tunasahin.com/play/) or [take the dataset](https://huggingface.co/datasets/tunassahin/sketchbench) |
| [**eval-board**](https://github.com/tunassahin/eval-board) | The benchmark as a web service. You submit a model's answers and get a graded report that never shows the right ones. [Six real models](https://eval-board.onrender.com/b/sketchbench-hard) are on it. Teams can keep private benchmarks and review each other's tasks. I attacked my own copy, and what I found is fixed and [written down](https://github.com/tunassahin/eval-board#security). FastAPI, PostgreSQL, Docker, 108 tests. [Live demo →](https://eval-board.onrender.com) |
| [**go-no-go**](https://github.com/tunassahin/go-no-go) | Checks the tolerance of a question like a go/no-go gauge: every right answer has to fit, no wrong one may. It found a wrong answer that my own benchmark had counted as right. 62 tests |
| [**grader-check**](https://github.com/tunassahin/grader-check) | 650 replies that test the program behind a benchmark score. All seven common graders I tried accept 87.97 kN·m for 87.97 N·m; the one in the repo reads units, and works as a scorer in Inspect AI. It also checks the arithmetic in worked answer keys. 160 tests |
| [**airfoil-panel-method**](https://github.com/tunassahin/airfoil-panel-method) | Lift and drag of a wing section with a vortex panel method and a boundary layer. Lift is within 0.02 % of an exact Kármán–Trefftz solution, NACA 0012 drag within 7 % of wind-tunnel data |
| [**fatigue-life**](https://github.com/tunassahin/fatigue-life) | High-cycle fatigue for steel parts, from the endurance limit to rainflow counting and Miner's rule. In the example a static check says 16.6 mm and fatigue needs 25.9 mm |
| [**column-buckling**](https://github.com/tunassahin/column-buckling) | Euler, Johnson's parabola and the secant formula, checked by a finite-element eigenvalue solver. In the example a load 2 mm off centre takes 11 % of a push rod's capacity |
| [**natural-convection-cavity**](https://github.com/tunassahin/natural-convection-cavity) | Air between a hot and a cold wall, with my own Navier–Stokes and energy solver. The extrapolated Nusselt number is within 0.04 % of Le Quéré (1991) at Ra = 10⁷ |
| [**printed-beam-topology**](https://github.com/tunassahin/printed-beam-topology) | Four beams of equal mass (solid, Vierendeel, Warren truss, topology-optimised), a FEM prediction for each and STL files to print. The bending test isn't done yet |
| [**beam-fem**](https://github.com/tunassahin/beam-fem) | 1D finite element solver (Hermite beam elements) verified against closed-form solutions for 7 load/support cases |
| [**heat-sink-cfd**](https://github.com/tunassahin/heat-sink-cfd) | How far apart heat-sink fins should be, from my own CFD solver for the flow between two of them |
| [**cylinder-vortex-shedding**](https://github.com/tunassahin/cylinder-vortex-shedding) | Lattice Boltzmann CFD for the vortices behind a cylinder. The shedding frequency is inside the Schäfer & Turek (1996) range |
| [**lid-driven-cavity-cfd**](https://github.com/tunassahin/lid-driven-cavity-cfd) | 2D Navier–Stokes solver, within 0.017 U of Ghia et al. (1982) on a 65×65 grid |
| [**mechcalc**](https://github.com/tunassahin/mechcalc) | Machine-design calculator as a native SwiftUI iPhone app (submitted to the App Store) and an offline web app: bolt torque, shaft diameter, beam deflection, heat-sink fin spacing. [Open the web version →](https://tunasahin.com/mechcalc/) |
| [**machine-design-calcs**](https://github.com/tunassahin/machine-design-calcs) | Tested Python library for shafts, bolted joints, spur gears and beam deflection (Shigley / ISO 898-1) |
| [**stl-print-cost**](https://github.com/tunassahin/stl-print-cost) | Estimates filament and print time from an STL, before you open a slicer |
| [**dxf-check**](https://github.com/tunassahin/dxf-check) | Checks a 2D DXF before laser or CNC cutting: open or crossing outlines, lines drawn twice, holes and webs too small for the sheet, numbers that don't match the drawing, cutting order and time. My own DXF reader, with splines, ellipses and nested blocks. `pip install dxfcheck`, and it works from Claude. 148 tests |
| [**tolerance-stack**](https://github.com/tunassahin/tolerance-stack) | Tolerance stack-ups: worst case, RSS, statistical (Cp, mean shift, non-normal parts) and seeded Monte Carlo, plus allocation by ISO 286 grades. 45 tests |
| [**gcode-check**](https://github.com/tunassahin/gcode-check) | Finds mistakes in G-code (missing feed, bad arcs, rapids in material, out of travel) and times it with acceleration included. 33 tests |
| [**shop-scheduler**](https://github.com/tunassahin/shop-scheduler) | Job-shop scheduling: 8 dispatching rules and tabu search for makespan or tardiness, checked against optima proven by OR-Tools CP-SAT. 179 tests |
| [**robot-arm-control**](https://github.com/tunassahin/robot-arm-control) | A simulated two-link robot arm with five controllers, and what happens when they don't know the payload. 28 tests |
| [**sheet-nest**](https://github.com/tunassahin/sheet-nest) | Nests DXF parts by their real shape, openings included. 7 to 13 % longer than the best known results on most published sets. 20 tests |
| [**stock-policy**](https://github.com/tunassahin/stock-policy) | When to reorder and how much: EOQ, fill-rate reorder points and the exact (s, S) optimum, with a simulation that shows where the textbook misses its target. 140 tests |

### Toolbox

`SolidWorks` · `Fusion 360` · `MATLAB` · `Python (NumPy, numba, Matplotlib, pytest)` · `OpenFOAM` · `Swift / SwiftUI` · `FastAPI` · `PostgreSQL` · `Docker` · `Git & GitHub Actions` · `CNC` · `FDM 3D printing`

### Open to

Freelance CAD and engineering work, simulation and technical-writing projects, and AI-training roles. See [what I can help with](https://tunasahin.com/work-with-me/) or email contact@tunasahin.com.

### Latest writing

- [It read the drawing right, then answered something else](https://tunasahin.com/blog/2026/12/almost-symmetrical/)
- [Why the textbook reorder point misses its own target](https://tunasahin.com/blog/2026/12/reorder-point-misses-its-target/)
- [0.19 mm or 84 mm: what a robot arm loses when it doesn't know its payload](https://tunasahin.com/blog/2026/12/robot-arm-wrong-payload/)
- [A quarter less steel: nesting sheet parts with very long integers](https://tunasahin.com/blog/2026/12/nesting-with-big-integers/)
- [There is no best dispatching rule: scheduling one day in a machine shop](https://tunasahin.com/blog/2026/12/no-best-dispatching-rule/)
- [From a benchmark folder to a service: building Eval Board](https://tunasahin.com/blog/2026/12/eval-board/)
- [16.6 mm or 25.9 mm? Why a shaft needs fatigue design](https://tunasahin.com/blog/2026/12/why-the-shaft-needs-to-be-thicker/)
- [One set of formulas, three places: building MechCalc](https://tunasahin.com/blog/2026/12/mechcalc-one-set-of-formulas/)
- [Lift is easy, drag is hard: an airfoil code from scratch](https://tunasahin.com/blog/2026/12/airfoil-panel-method/)
- [How far apart should heat-sink fins be?](https://tunasahin.com/blog/2026/12/heat-sink-fin-spacing/)
