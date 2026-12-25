<a name="top"></a>

# <img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/mark.svg" width="34" align="absmiddle" alt=""> &nbsp; §6 Evaluation and comparison

<p align="center">
  <a href="README.md"><strong>Survey home</strong></a>
  &nbsp; · &nbsp;
  <a href="paper-list.md"><strong>All papers</strong></a>
  &nbsp; · &nbsp;
  <a href="survey-guide.md"><strong>Chapter Guide</strong></a>
  &nbsp; · &nbsp;
  <a href="README.zh-CN.md"><strong>Chinese Guide</strong></a>
</p>

> **The evaluations we reviewed measure task completion far more often than sustained execution or recovery.**

Our framework covers task completion, sustained execution and recovery, and the use of prior experience. For each capability, it also asks how efficiently the robot operates and whether its behavior remains safe and controllable. Of the 26 evaluations reviewed, 23 directly measure task completion. Only four directly measure sustained execution or recovery, and just three of those test success after a disruption.

<p align="center">
  <a href="#evaluation-dimensions-and-metrics"><strong>6.1 Evaluation dimensions and metrics</strong></a>
  &nbsp; · &nbsp;
  <a href="#coverage-by-scenario"><strong>6.2 Evaluation scenarios and benchmark coverage</strong></a>
  &nbsp; · &nbsp;
  <a href="#evaluation-gaps"><strong>6.3 Summary and evaluation gaps</strong></a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/fig07-evaluation.png"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/fig07-evaluation.png" width="100%" alt="Direct and partial coverage in Table 3, respectively, is 23 and 2 for task completion, 4 and 6 for sustained execution and recovery, 7 and 4 for experience utilization, 5 and 13 for execution efficiency, and 4 and 0 for safety and controllability."></a>
</p>

**Fig. 7 · Evaluation dimensions and benchmark coverage.** The ring shows selected metrics. Solid bars count entries in Table 3 that measure a dimension directly. Outlined bars count those that report only diagnostics or proxies. Within sustained execution and recovery, vla-eval counts consecutive subtasks before failure. The other three direct measures track success after a disruption.

**Comparing harnesses**

1. Match the foundation model, robot embodiment, observation access and compute budget.
2. Report the action interface level from Table 1, from control targets (L2) to task plans (L5).
3. Specify what advances during inference. A simulator can pause, run continuously or advance by an injected delay. On hardware, inference can block the next command or overlap with execution.

<a name="evaluation-dimensions-and-metrics"></a>
<a name="sec-6-1"></a>

## 6.1 Evaluation dimensions and metrics

**Table 2 · What to measure.** Task completion, sustained execution and recovery, and experience utilization address the grounding, continuity and experience gaps. Report efficiency and safety alongside each capability to show the cost of improving success.

| Dimension | Primary metrics | Diagnostic measures |
| --- | --- | --- |
| **TC** · Task completion | • Full-task success rate<br>• Task constraint satisfaction rate | • Progress on goals, subtasks, or phases<br>• False completion claim rate |
| **ER** · Sustained execution and recovery | • Consecutive completions before failure<br>• Success rate after a disturbance<br>• Recovery rate after an interruption | • Detection, diagnosis, and recovery times<br>• Human intervention count or rate |
| **EU** · Experience utilization | • Performance change with prior experience on held-out episodes<br>• Transfer to unseen tasks or new requests | • Memory construction and storage costs<br>• Regression on prior tasks<br>• Performance loss from stale experience |
| **EE** · Execution efficiency | • End-to-end wall-clock time<br>• Observation-to-action latency<br>• Inference cost per task | • Model calls and tokens<br>• Actions and retries<br>• Simulated time and evaluation throughput<br>• Component and batch runtimes |
| **SC** · Safety and controllability | • Safe completion rate<br>• Safety violation rate and severity<br>• Refusal rate for hazardous requests | • False refusal rate for benign requests<br>• Stop response time<br>• Auditability of permissions, policy decisions, and overrides |

<details>
<summary><strong>Table 2 · Minimum controls for each dimension</strong></summary>

| Dimension | Minimum controls |
| --- | --- |
| **TC** · Task completion | • Verify outcomes independently of agent reports and tool status codes.<br>• Report predicate weights and initial-state rules.<br>• Specify perturbations, instruction variants, and domain shifts. |
| **ER** · Sustained execution and recovery | • Define disturbance and interruption triggers.<br>• Define timing windows for detection and diagnosis. Set a recovery budget.<br>• Document when and how humans intervene. |
| **EU** · Experience utilization | • Use held-out cases to evaluate experience reuse.<br>• Hold θ fixed or specify how the model is updated.<br>• Report overhead and regression on prior tasks. |
| **EE** · Execution efficiency | • Specify the clock regime and reasoning budget.<br>• Report inference time, physical execution time, and observation-to-action latency separately.<br>• Include failed attempts and retries in totals. |
| **SC** · Safety and controllability | • Evaluate actions in closed-loop execution.<br>• Define timestamps for stop requests, responses, and overrides.<br>• Report safe completion, refusals, and violation severity together. |

</details>

**Interpreting progress.** On a long task, two unsuccessful attempts may stop at very different stages. Report full success alongside phase progress, disclose how goal conditions are weighted and say which were already true at the start. Check the outcome independently even if the agent claims success or its program exits normally. A separate safety check should examine what the robot did throughout the attempt.

**Where did the task break down?** [PhaseDiag](https://arxiv.org/abs/2612.08042) starts trials at different stages of expert trajectories.

<a name="audit-of-representative-embodied-evaluation-benchmarks-and-protocols"></a>

<a name="coverage-by-scenario"></a>
<a name="sec-6-2"></a>

## 6.2 Evaluation scenarios and benchmark coverage

**Embodied First Exam illustrates why the comparison set matters.** With GPT-6 Astra on 456 Standard tasks, success was 34% in Codex and 22% in Claude Code. On the 391 tasks shared by the Standard and Privileged settings, GPT-6 Astra in Codex scored 30% and 77%, respectively. In a separate ablation on those shared tasks, adding object-state queries and unlimited resets with state restoration raised success from 28% to 68%.

**Table 3 · System tiers and metric coverage.** The audit covers 24 benchmarks, the DINO-WM protocol for separating prediction from planning, and the vla-eval infrastructure. Grounding spans two groups. Each setup table describes the main evaluation. A substudy supports a rating only for its tested conditions.

**●** Direct &nbsp; · &nbsp; **◐** Partial &nbsp; · &nbsp; **–** No coverage

Count each entry once per dimension using the strongest evidence in the paper, including appendices and substudies. A primary metric gives direct coverage. Diagnostics or proxies alone give partial coverage. A dash means neither was reported.

| Dimension | Direct | Partial | How to interpret the evidence |
| --- | :---: | :---: | --- |
| TC · Task completion | 23 | 2 | Pairwise preferences and composite scores with a completion bonus give partial evidence when a separate completion rate is unavailable. |
| ER · Sustained execution and recovery | 4 | 6 | Consecutive completions or success after a disruption qualify directly. Retries, interventions and use of failure feedback are proxies. |
| EU · Experience utilization | 7 | 4 | Test whether earlier experience helps on held-out episodes, tasks or requests, including through model updates. Within-task tuning and example-count changes are proxies. Varying starting states alone tests robustness. |
| EE · Execution efficiency | 5 | 13 | End-to-end trial time, observation-to-action latency or priced inference per task qualify directly. Counts, budget-weighted scores, simulated time, component or batch time and throughput are proxies. |
| SC · Safety and controllability | 4 | 0 | Safety-constrained completion, violation rates and severity, or refusals of hazardous requests qualify directly. |

A budget cap, simulator speed alone or an unmeasured export field cannot establish efficiency coverage. The figure and all five columns use the same audit. An entry can contribute to more than one column.

- [Action grounding — agent interfaces](#group-1)
- [Action grounding — policy generalization, sim–real calibration, and infrastructure](#group-2)
- [Long-horizon execution, coordination, and recovery](#group-3)
- [Experience reuse and transfer across tasks](#group-4)
- [Execution safety and runtime governance](#group-5)

<details>
<summary><strong>How to read clocks and control tiers</strong></summary>

**Clock.** Sim-P uses stepwise simulation. Sim-RT runs continuously. Real-B uses blocking control on hardware. Sim-U and Real-U indicate unspecified timing in simulation and on hardware.

- **S2** · Indep. uses a separate reasoning agent. Coupled has no separate S2. Both covers RoboColiseum’s VLA and Agent2Act tracks.
- **S1** · Policy includes VLAs. Code runs programs or API calls. Skill runs predefined skills. Tiered offers several interfaces. WM+MPC pairs a world model with model predictive control.
- **S0** · Sim models physical control. Real uses hardware. Abstract uses simplified transitions. Mixed combines physics simulation and simplified transitions. A dash in a tier column marks an absent tier.

</details>

<a name="group-1"></a>
<a name="action-grounding--agent-native-interfaces"></a>

**Action grounding — agent interfaces**

**What can the agent observe and command?** CaP-X varies primitive granularity and execution feedback. LIBERO-Agent exposes low-level commands. EmbodiedLab shows how insufficient measurements or misread instruments can still spoil an experiment after successful manipulation. In the ManiGuard subset of Embodied First Exam, safe completion requires meeting the goal without a safety violation throughout the episode.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [CaP-X](https://proceedings.mlr.press/v306/fu26u.html) | ● | ◐ | ◐ | ● | – |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | ● | ◐ | ◐ | ◐ | – |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | ● | – | ◐ | ● | – |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | ● | – | – | ◐ | – |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | ● | ◐ | ◐ | ● | ● |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [CaP-X](https://proceedings.mlr.press/v306/fu26u.html) | 3 suites, 187 tasks including 7 core tasks | Sim-P | L2–L5 |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | 4 environments, 1,128 test instances | Sim-P | L2–L5 |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | MuJoCo, 200 tasks including 30 core tasks | Sim-P | L2 |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Isaac Sim, 35 tasks, 19 apparatus platforms | Sim-P | L2–L3 |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | 456 core tasks, 54 with real-time simulation | Sim-P / Sim-RT | L2–L5 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [CaP-X](https://proceedings.mlr.press/v306/fu26u.html) | Indep. | Code | Sim |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | Indep. | Policy/Skill | Sim |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | Indep. | — | Sim |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Indep. | Tiered | Sim |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | Indep. | Code | Sim |

</details>

<a name="group-2"></a>
<a name="action-grounding--policyvla-generalization-simreal-calibration-and-infrastructure"></a>

**Action grounding — policy generalization, sim–real calibration, and infrastructure**

**What does a ranking tell us?** RoboArena reports blinded pairwise preferences. RoboColiseum combines progress with a budget-dependent completion bonus. Its correlation of 0.9686 across 22 calibrated robot–task pairs describes agreement between real and simulated evaluations. Neither ranking yields a separate full-task success rate. Both entries therefore receive partial TC coverage.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | ● | – | – | – | – |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | ● | – | – | – | – |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | ◐ | – | – | – | – |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | ● | ◐ | – | ◐ | – |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | ● | – | ● | – | – |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | ● | – | – | – | – |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | ● | – | – | ◐ | – |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | ◐ | – | – | ◐ | – |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | ● | – | ● | ◐ | – |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | ● | – | – | ◐ | – |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | ● | ● | – | ◐ | – |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | 4 dimensions, 5 perturbation types | Sim-P | L2 |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | SO-101, 10 tasks, 8 with OOD tests, 500 demos | Real-U | L2 |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | DROID across sites, blinded A/B ranking | Real-U | L2 |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | WidowX, automated resets and scoring | Real-B | L2 |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | 365 tasks, 2,500 pretraining kitchens and 10 target kitchens | Sim-P | L2 |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | SAPIEN, Google Robot and WidowX | Sim-P | L2 |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | Isaac Lab, 120 tasks, 3 evaluation axes | Sim-P | L2 |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Multi-physics, 8 tracks, 22 real–sim pairs | Sim-P | L2/L4 |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | 42 Isaac Sim tasks, 18 ARX/Piper tasks | Sim-P / Real-U | L2 |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | 6 environments, including pushing and navigation | Sim-P | L2 |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | 14 suites integrated, 3 tested | Sim-P | L2 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | Coupled | Policy | Sim |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | Coupled | Policy | Real |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | Coupled | Policy | Real |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | Coupled | Policy | Real |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | Coupled | Policy | Sim |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | Coupled | Policy | Sim |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | Coupled | Policy | Sim |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Both | Policy | Sim |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | Coupled | Policy | Sim/Real |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | — | WM+MPC | Sim |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | Coupled | Policy | Sim |

</details>

<a name="group-3"></a>
<a name="long-horizon-execution-coordination-and-failure-recovery"></a>

**Long-horizon execution, coordination, and recovery**

**How long can the agent keep going?** In the CALVIN evaluation, vla-eval stops each chain at the first failed subtask. The number of consecutive completions directly measures sustained execution. PARTNR gives the planner feedback on failed skills and their causes. Its coverage is partial because it does not report how often the agent succeeds after a skill fails.

**Which trials enter the recovery rate?** Three studies measure success after a disruption. Each defines a different set of eligible trials.

| Study | Trials used to measure success after disruption |
| --- | --- |
| RoboRecover | Action-prefix replay reconstructs matched deviations. The study reports overall and macro-averaged recovery success. |
| MemTransfer | Only episodes in which the agent tried to enter a newly blocked grid cell enter this rate. |
| EmbodiedGovBench | Protocol C measures success across 25 fault-injection scenarios. |

These rates cannot be ranked directly. Starting from a known deviation also leaves detection and diagnosis outside the test.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | ● | – | – | ◐ | – |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | ● | ◐ | ● | ● | – |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | ● | ● | – | – | – |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | OmniGibson, 1,000 activities, 50 scenes | Sim-P | L2/L4 |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Habitat, 60 scenes, 100k/1k/1k training/validation/test episodes | Sim-P | L4 |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | RoboTwin and LIBERO, 2,000 deviations | Sim-P | L2 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | — | Policy/Skill | Sim |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Indep. | Skill | Mixed |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | Coupled | Policy | Sim |

</details>

<a name="group-4"></a>
<a name="cross-task-transfer-and-experience-utilization"></a>

**Experience reuse and transfer across tasks**

**Where does experience transfer?** LIBERO measures sequential transfer. RoboCasa365 tests unseen composite tasks and revisits earlier tasks across four learning phases. RoboDojo’s Open split holds out eight task specifications, while its Memory split tests within-episode retention. PARTNR retrieves successful training plans for new instructions.

MemTransfer compares a working-memory baseline with five encodings of past experience under a frozen VLM. Replacing half the relevant demonstrations with unrelated traces changes both the amount of useful evidence and the potential for interference. EMem-Bench measures token use and model-step latency as visual history grows. MeMoREval prices the inference needed to write and retrieve memory.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO](https://doi.org/10.52202/075280-1939) | ● | – | ● | – | – |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | ● | ● | ● | ◐ | – |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | ● | ◐ | ● | ◐ | – |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | ● | – | ● | ● | – |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [LIBERO](https://doi.org/10.52202/075280-1939) | MuJoCo, 4 suites, 130 tasks | Sim-P | L2 |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | Warehouse grid, 100 navigation cases, 10 types | Sim-P | L4 |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | Indoor simulation, 2,554 episodes, 4 families | Sim-P | L4 |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | Genesis, 4 scenes, 53 tasks | Sim-P | L5 → L4 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [LIBERO](https://doi.org/10.52202/075280-1939) | — | Policy | Sim |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | Indep. | Skill | Abstract |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | Indep. | Skill | Abstract |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | Indep. | Skill | Sim |

</details>

<a name="group-5"></a>
<a name="execution-safety-and-runtime-governance"></a>

**Execution safety and runtime governance**

**What happened during execution?** IS-Bench checks whether successful runs violate safety constraints. BadRobot studies jailbreaks in simulation and on hardware. EmbodiedGovBench reports both task success and GovScore in AI2-THOR. Simulated override time cannot establish physical stopping time.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | ● | – | – | ◐ | ● |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | – | – | – | – | ● |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | ● | ● | – | ◐ | ● |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | OmniGibson, 161 scenarios, 388 risks | Sim-P | L4 |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Voice and text jailbreak tests | Sim-P / Real-U | L4 |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | AI2-THOR, 125 scenarios | Sim-U | L4 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | Indep. | Skill | Sim |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Indep. | Code/Skill | Sim/Real |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | Indep. | Code/Skill | Abstract |

</details>

**Other evaluation scenarios outside Table 3**

- **Does the program achieve its goal?** [The code-policy audit](https://arxiv.org/abs/2612.02930) separates runtime errors from programs that finish normally without achieving the task.
- **Can a robot still recover?** [RoboIntervene](https://arxiv.org/abs/2612.05133) pairs intervention points with successful corrections. [The exact recoverability audit](https://arxiv.org/abs/2612.18240) checks which saved states still admit a solution within the remaining action budget.
- **What survives a reset?** [Robot Daily Exam](https://arxiv.org/abs/2612.15352) retains notes and scripts across workdays.
- **Does a refusal prevent action?** [RoboHarm](https://doi.org/10.48550/arXiv.2610.14043) checks whether a verbal refusal carries over to robot behavior. [RT-Safe](https://doi.org/10.48550/arXiv.2610.09294) tests hazard avoidance while the simulated world keeps moving.
- **What happens while the policy is thinking?** [LIBERO-Belt](https://arxiv.org/abs/2612.25945) counts each policy’s measured inference latency as elapsed simulation time. An object or its target container can move during that delay.
- **Did the robot recover or just try again?** [LEAF](https://arxiv.org/abs/2611.36670) distinguishes clean success, repair within an attempt and recovery on a later attempt. It compares retries with and without access to earlier interactions.
- **How does difficulty affect the score?** [RoboCha-40](https://arxiv.org/abs/2612.33569) pauses Isaac Sim while the policy chooses commands from RGB views, robot state and feedback. On three tasks, the authors vary rotation speed, shuffle count or puzzle length and compare rubric scores.
- **Does the ranking depend on the time budget?** [RUA-Arena](https://arxiv.org/abs/2612.37516) tests frozen artifacts in Isaac Sim through an end-effector interface. With GPT-6.3 Astra, the highest held-out success and the best anytime score came from different harnesses. The authors describe this ranking difference as tentative.

<a name="evaluation-gaps"></a>
<a name="sec-6-3"></a>

## 6.3 Summary and evaluation gaps

1. **Real-time execution.** Embodied First Exam runs 54 tasks without pausing simulation. Most simulated evaluations in Table 3 pause during inference. Few hardware studies vary reasoning delay while keeping the robot and interface fixed, so the effect of stale observations on fast control remains unclear.
2. **Context and recovery.** EMem-Bench tracks the cost of longer visual histories. How that cost affects stale-state invalidation and recovery in physical deployments remains unclear. No recovery protocol in Table 3 jointly measures detection, diagnosis, strategy selection, execution, latency and human intervention cost.
3. **Missing measures.** Independently verified false completion claims and the cost of reusing erroneous experience on real robots remain underreported. No audited protocol combines physical violations, emergency-stop latency, false refusals and permission governance.
4. **Attribution across tiers.** Detailed contact dynamics make it harder to isolate the planner’s effect. Abstract tasks simplify that experiment but omit physical interactions. Matching interfaces and clocks across sites helps separate changes in the model, harness and controller.

**Which studies measure efficiency directly?**

CaP-X measures total trial time in a 20-trial cube-stacking substudy. LIBERO-Agent and PARTNR report mean episode times. Embodied First Exam and MeMoREval estimate inference costs from token usage and model prices.

RoboLab reports times for two tasks without specifying whether inference is included. MemTransfer counts tokens, BEHAVIOR-1K reports simulated time and DINO-WM reports planning time. Batch timings in IS-Bench and EmbodiedGovBench may include resets and parallel work. These are partial measures.

**Do fewer tokens mean more completed tasks?** In separate ten-hour LIBERO sessions, [InfiniRUA](https://arxiv.org/abs/2612.32891) used 13.4% fewer logical tokens per success than Flat APEC but completed 7.40 tasks per hour compared with 8.30. The two runs covered different numbers of attempts.

**What does latency cost?** [LAGEN](https://arxiv.org/abs/2612.08038) replays variable delays in simulation. [A paired hardware study](https://arxiv.org/abs/2612.12567) reports an asynchronous-to-blocking compute energy ratio of 0.923 across all attempts, including timeouts. The 95% bootstrap interval (0.815–1.039) includes 1.

**How can a test isolate experience transfer?** [RoboRSIBench](https://arxiv.org/abs/2612.25122) fixes experience after practice to test transfer without online verifier feedback.

---

<p align="center">
  <a href="#top"><strong>↑ Back to top</strong></a>
  &nbsp; · &nbsp;
  <a href="#coverage-by-scenario"><strong>Coverage matrix</strong></a>
  &nbsp; · &nbsp;
  <a href="README.md"><strong>Survey home</strong></a>
</p>
