## Hi, I'm Tuna 👋

**Mechanical engineering student at Politecnico di Torino**, also studying **Business Management at Università di Torino**.
I'm a hands-on engineer: I've spent years turning designs into real parts — CAD to CNC and 3D printing in our family workshop, robots for FRC / VEX / FLL / Robotex, and now engineering simulation and evaluation tasks for AI training.

🌐 [tunasahin.com](https://tunasahin.com) · 🧰 [Work with me](https://tunasahin.com/work-with-me/) · ✍️ [Blog](https://tunasahin.com/blog/) · 📱 [MechCalc](https://tunasahin.com/mechcalc/)

🧮 **Try them in the browser:** [column buckling](https://tunasahin.com/projects/column-buckling/) · [shaft fatigue](https://tunasahin.com/projects/fatigue-life/) · [airfoil](https://tunasahin.com/projects/airfoil-panel-method/) · [beam FEM](https://tunasahin.com/projects/beam-fem/) · [STL print estimate](https://tunasahin.com/projects/stl-print-cost/) · [DXF check](https://tunasahin.com/projects/dxf-check/) · [tolerance stack-up](https://tunasahin.com/projects/tolerance-stack/) · [G-code check](https://tunasahin.com/projects/gcode-check/) · [shop scheduler](https://tunasahin.com/projects/shop-scheduler/) · [robot arm](https://tunasahin.com/projects/robot-arm-control/) · [sheet nesting](https://tunasahin.com/projects/sheet-nest/) · [stock policy](https://tunasahin.com/projects/stock-policy/). Each one runs the project's own code, checked against the Python version.

### 🔧 What I work on

- **Engineering simulation** — CFD and finite element analysis, built from first principles and validated against published benchmarks
- **AI training & evaluation** — designing and reviewing engineering-focused RL benchmark tasks for frontier AI models (CFD, mechanics, numerical methods)
- **Design → manufacturing** — SolidWorks modelling, CNC machining and FDM 3D printing; I also design and print my own parts and STL models
- **Robotics** — four competition programs in high school (FRC, VEX, FLL, Robotex)

### 💼 Experience

**AI Training — Reviewer** · *Mercor* · 2026 – present<br>
Started as a writer of expert-level engineering tasks and rubrics for training and evaluating frontier AI models; promoted to **reviewer** with trusted status — auditing other experts' tasks for correctness, ambiguity, difficulty and grading robustness.

**Mechanical Engineering Expert — Multimodal AI Evaluation** · *AfterQuery* · 2026 – present<br>
Writing and reviewing mechanical-engineering evaluation tasks for multimodal AI models, where the question depends on engineering figures as well as text.

**RL Benchmark Task Author** · *Labelbox / Alignerr* · Jul – Aug 2026<br>
Built CFD-based reinforcement-learning benchmark environments with automated, reference-data graders and CI validation gates.

**Design & Manufacturing** · *Family workshop* · ongoing<br>
Design-to-part jobs: SolidWorks modelling, CNC machining and 3D printing.

**Freelance CAD & Engineering** · *Self-employed, Italy* · Dec 2026 – present<br>
Available as a registered freelancer in Italy for CAD modelling, technical drawings and engineering calculations. [What I can help with →](https://tunasahin.com/work-with-me/)

**3D Design & Printing** · *Own projects* · Feb 2026 – present<br>
Designing and printing my own parts and STL models — from CAD to slicing, print settings and testing.

### 🎓 Certifications

- **Mercor** — Introduction to Agents · Mastering Model Mechanics · Building Better AI with Human Expertise · Shaping Safe and Aligned AI
- **Anthropic Academy** — Claude 101 · Claude Code 101 · AI Fluency: Framework & Foundations
- **Hugging Face** — AI Agents Course (Unit 1: Fundamentals of Agents) · LLM Course (Ch. 1 Fundamentals of LLMs, Ch. 3 Fine-tuning Language Models)

### 📌 Featured projects

| Project | What it shows |
|---|---|
| [**engineering-ai-evals**](https://github.com/tunassahin/engineering-ai-evals) | Open, verifiable ME benchmark for AI models — rubric-graded text tasks + image tasks with controlled perturbations that expose models not reading the figure. SketchBench generates them at any size, with perturbed and distractor variants and a model runner. First result: Gemini 3.5 Flash-Lite solves 297 of 300. [Play against it](https://tunasahin.com/play/) |
| [**eval-board**](https://github.com/tunassahin/eval-board) | The benchmark as a small multi-user web service: accounts, hashed API keys, JSON API, graded reports that never leak answers, leaderboards, team workspaces with private benchmarks, and a task review flow where every answer is checked by the author's own calculation and approved by a second person. FastAPI + PostgreSQL + Docker, 88 tests in CI on SQLite and PostgreSQL. [Live demo →](https://eval-board.onrender.com) |
| [**airfoil-panel-method**](https://github.com/tunassahin/airfoil-panel-method) | 2D airfoil aerodynamics from scratch: linear vortex panel method + integral boundary layer (Thwaites, Michel, Head, Squire–Young). Lift within 0.02 % of an exact Kármán–Trefftz solution; NACA 0012 drag within 7 % of wind-tunnel data |
| [**fatigue-life**](https://github.com/tunassahin/fatigue-life) | High-cycle fatigue for steel parts: Marin factors, notch sensitivity, Goodman / Gerber / ASME-elliptic / Soderberg, fatigue shaft sizing, rainflow counting (matches the ASTM E1049 example) and Miner's rule. Worked example: a static check says 16.6 mm, fatigue needs 25.9 mm |
| [**column-buckling**](https://github.com/tunassahin/column-buckling) | Euler, Johnson's parabola and the secant formula for real columns, checked by a finite-element eigenvalue solver (Hermite elements + geometric stiffness, h⁴ convergence). Worked example: a 2 mm load offset takes 11 % of a push rod's capacity |
| [**natural-convection-cavity**](https://github.com/tunassahin/natural-convection-cavity) | Buoyancy-driven CFD from scratch (Navier–Stokes + energy, staggered grid, exact DCT pressure solve), validated against de Vahl Davis (1983) and Le Quéré (1991) up to Ra = 10⁷ — second-order grid convergence, extrapolated Nu within 0.04 % |
| [**printed-beam-topology**](https://github.com/tunassahin/printed-beam-topology) | Predict → print → test: four equal-mass beams (solid, Vierendeel, Warren truss, SIMP topology-optimised) analysed with a from-scratch Q4 FEM; STL files and the plan for a three-point bending test included, measurements to come |
| [**beam-fem**](https://github.com/tunassahin/beam-fem) | 1D finite element solver (Hermite beam elements) verified against closed-form solutions for 7 load/support cases |
| [**heat-sink-cfd**](https://github.com/tunassahin/heat-sink-cfd) | CFD design study: optimum fin spacing for plate-fin heat sinks from a validated developing-flow solver (f·Re = 96, Nu = 7.54) |
| [**cylinder-vortex-shedding**](https://github.com/tunassahin/cylinder-vortex-shedding) | Lattice Boltzmann CFD (D2Q9, numba) for unsteady flow past a cylinder — Strouhal number inside the Schäfer & Turek (1996) benchmark range |
| [**lid-driven-cavity-cfd**](https://github.com/tunassahin/lid-driven-cavity-cfd) | 2D Navier–Stokes solver (projection method) validated against Ghia et al. (1982) — within 0.017 U on a 65×65 grid |
| [**mechcalc**](https://github.com/tunassahin/mechcalc) 📱 | Machine-design calculator as a native SwiftUI iPhone app (submitted to the App Store) and an offline web app: bolt torque, shaft diameter, beam deflection, heat-sink fin spacing. [Open the web version →](https://tunasahin.com/mechcalc/) |
| [**machine-design-calcs**](https://github.com/tunassahin/machine-design-calcs) | Tested Python library for shafts, bolted joints, spur gears and beam deflection (Shigley / ISO 898-1) |
| [**stl-print-cost**](https://github.com/tunassahin/stl-print-cost) | CLI that estimates an FDM print straight from an STL — mesh volume, filament mass and print time |
| [**dxf-check**](https://github.com/tunassahin/dxf-check) | Checks a 2D DXF before laser or CNC cutting: open or crossing outlines, lines drawn twice, holes and webs too small for the sheet, cutting order and time. Own DXF reader with splines, ellipses and nested blocks, exact arc geometry, 55 tests |
| [**tolerance-stack**](https://github.com/tunassahin/tolerance-stack) | Tolerance stack-ups: worst case, RSS, statistical (Cp, mean shift, non-normal parts) and seeded Monte Carlo, plus allocation by ISO 286 grades. 45 tests |
| [**gcode-check**](https://github.com/tunassahin/gcode-check) | Reads G-code like a controller, flags mistakes (missing feed, bad arcs, rapids in material, out of travel) and times it with a Grbl-style acceleration planner. 31 tests |
| [**shop-scheduler**](https://github.com/tunassahin/shop-scheduler) | Job-shop scheduling: 8 dispatching rules and tabu search for makespan or tardiness, checked against optima proven by OR-Tools CP-SAT. 169 tests |
| [**robot-arm-control**](https://github.com/tunassahin/robot-arm-control) | Two-link robot arm from scratch: kinematics, Lagrangian dynamics, five controllers from PID to computed torque, and what a wrong payload does to them. 28 tests |
| [**sheet-nest**](https://github.com/tunassahin/sheet-nest) | True-shape nesting of DXF parts on a bit grid, openings included, compared with published benchmarks and checked with exact distances. 20 tests |
| [**stock-policy**](https://github.com/tunassahin/stock-policy) | When to reorder and how much: EOQ, fill-rate reorder points and the exact (s, S) optimum, with a simulation that shows where the textbook misses its target. 134 tests |

### 🛠️ Toolbox

`SolidWorks` · `Fusion 360` · `MATLAB` · `Python (NumPy, numba, Matplotlib, pytest)` · `OpenFOAM` · `Swift / SwiftUI` · `FastAPI` · `PostgreSQL` · `Docker` · `Git & GitHub Actions` · `CNC` · `FDM 3D printing`

### 📫 Open to

Freelance CAD / engineering work, simulation and technical-writing projects, and AI-training roles that need real engineering judgement. See [what I can help with](https://tunasahin.com/work-with-me/) or email **contact@tunasahin.com**.

### ✍️ Latest writing

- [Why the textbook reorder point misses its own target](https://tunasahin.com/blog/2026/12/reorder-point-misses-its-target/)
- [0.19 mm or 84 mm: what a robot arm loses when it doesn't know its payload](https://tunasahin.com/blog/2026/12/robot-arm-wrong-payload/)
- [A quarter less steel: nesting sheet parts with very long integers](https://tunasahin.com/blog/2026/12/nesting-with-big-integers/)
- [There is no best dispatching rule: scheduling one day in a machine shop](https://tunasahin.com/blog/2026/12/no-best-dispatching-rule/)
- [From a benchmark folder to a service: building Eval Board](https://tunasahin.com/blog/2026/12/eval-board/)
- [16.6 mm or 25.9 mm? Why a shaft needs fatigue design](https://tunasahin.com/blog/2026/12/why-the-shaft-needs-to-be-thicker/)
- [One set of formulas, three places: building MechCalc](https://tunasahin.com/blog/2026/12/mechcalc-one-set-of-formulas/)
- [Lift is easy, drag is hard: an airfoil code from scratch](https://tunasahin.com/blog/2026/12/airfoil-panel-method/)
- [How far apart should heat-sink fins be?](https://tunasahin.com/blog/2026/12/heat-sink-fin-spacing/)
