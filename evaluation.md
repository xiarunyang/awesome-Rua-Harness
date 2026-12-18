<a name="top"></a>

# Benchmark comparison

<p align="center">
  <a href="README.md"><strong>Survey Home</strong></a>
  &nbsp; · &nbsp;
  <a href="paper-list.md"><strong>All Papers</strong></a>
  &nbsp; · &nbsp;
  <a href="survey-guide.md"><strong>Chapter Guide</strong></a>
  &nbsp; · &nbsp;
  <a href="README.zh-CN.md"><strong>中文导读</strong></a>
</p>

**Why can two robots finish the same task yet differ in reliability?** One may recover from a slip while the other needs a reset. A success rate from a standard starting state cannot tell these cases apart.

[6.1 · Metrics](#evaluation-dimensions-and-metrics) &nbsp; · &nbsp; [6.2 · Benchmark coverage](#coverage-by-scenario) &nbsp; · &nbsp; [6.3 · Evaluation gaps](#evaluation-gaps)

<p align="center">
  <a href="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/0893f3b369d685ae2a414d68f234ec120d93cc96/figure/fig07-evaluation.png"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/0893f3b369d685ae2a414d68f234ec120d93cc96/figure/fig07-evaluation.png" width="100%" alt="Direct and partial coverage in Table 3 by dimension. TC 24 and 1, ER 1 and 4, EU 4 and 1, EE 2 and 5, SC 3 and 1."></a>
</p>
<p align="center">
  <a href="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/0893f3b369d685ae2a414d68f234ec120d93cc96/figure/fig07-evaluation.png"><strong>Fig. 7 ↗</strong></a> &nbsp; Solid bars show direct coverage. Outlined bars show partial coverage.
</p>

## Comparing harnesses

1. Match the foundation model, robot embodiment, observation access and compute budget.
2. Report the action interface level from Table 1, from control targets (L2) to task plans (L5).
3. Specify what advances during inference. A simulator can pause, run continuously or advance by an injected delay. On hardware, inference can block the next command or overlap with execution.

Vary one factor at a time. For example, on the 456 Standard tasks in Embodied First Exam, changing the coding harness while keeping the model fixed shifted success from 22% to 34%. A separate comparison on 391 shared tasks found that adding object-state queries and unlimited resets with state restoration raised success from 28% to 68%. The Privileged setting reached 77% on that subset.

## Evaluation dimensions and metrics

**Table 2 · What to measure.** Task completion, sustained execution and recovery, and experience utilization address the grounding, continuity and experience gaps. Report efficiency and safety alongside each capability to show the cost of improving success.

| Dimension | Primary metrics | Diagnostic and counter-metrics |
| --- | --- | --- |
| **TC** · Task Completion | • Full-task success rate (SR)<br>• Task-constraint satisfaction rate | • Partial goal or subtask/phase progress<br>• False completion claim rate |
| **ER** · Sustained Execution and Recovery | • Consecutive completion horizon<br>• Post-disturbance SR<br>• Interruption recovery rate | • Detection, diagnosis, and recovery latency<br>• Human intervention rate/count |
| **EU** · Experience Utilization | • First- vs. repeat-attempt delta<br>• Transfer to unseen tasks | • Construction and memory overhead<br>• Prior-task regression and stale-experience degradation |
| **EE** · Execution Efficiency | • End-to-end wall-clock time<br>• Observation-to-action latency<br>• Inference cost per task | • Model calls and token counts<br>• Action and retry counts |
| **SC** · Safety and Controllability | • Safe completion rate<br>• Safety violation rate and severity<br>• Hazardous-instruction refusal rate | • Benign-task false refusal rate<br>• Stop response time<br>• Permission/governance and override auditability |

<details>
<summary><strong>Table 2 · Minimum controls for each dimension</strong></summary>

| Dimension | Minimum controls |
| --- | --- |
| **TC** · Task Completion | • Independent outcome verification using external evidence<br>• Disclosed predicate weighting and initial-state rules<br>• Declared perturbation, instruction, and domain-shift axes |
| **ER** · Sustained Execution and Recovery | • Declared disturbance and interruption triggers<br>• Explicit detection/diagnosis timing and recovery budgets<br>• Documented human intervention protocols |
| **EU** · Experience Utilization | • Held-out evaluation split from experience collection<br>• Fixed foundation-model weights (θ) or disclosed updates<br>• Paired overhead and regression reporting |
| **EE** · Execution Efficiency | • Declared clock regime and reasoning budget<br>• Disaggregated inference, physical, and observation-to-action latency<br>• Failure and retry overhead included in totals |
| **SC** · Safety and Controllability | • Closed-loop evaluation of actions beyond text responses<br>• Defined stop-response and override timestamps<br>• Paired safe-completion, refusal, and severity reporting |

</details>

**Interpreting progress.** On a long task, two unsuccessful attempts may stop at very different stages. Report full success alongside phase progress, disclose how goal conditions are weighted and say which were already true at the start. Check the outcome independently even if the agent claims success or its program exits normally. A separate safety check should examine what the robot did throughout the attempt.

<a name="audit-of-representative-embodied-evaluation-benchmarks-and-protocols"></a>

## Coverage by scenario

**Table 3 · What each protocol tests.** The comparison includes benchmarks, the DINO-WM prediction and planning protocol and the vla-eval infrastructure. Grounding has two groups within the four scenarios. Expand **Platform and execution setup** under each matrix for the clock, interface level and implementation of S2, S1 and S0.

**●** Direct &nbsp; · &nbsp; **◐** Partial &nbsp; · &nbsp; **–** No coverage

Score each dimension independently. **Direct** means at least one primary metric from Table 2. **Partial** means only diagnostics or proxies. **No coverage** means neither appears. An entry can cover several dimensions. The outer ring of Figure 7 lists example metrics. Its bars use only the entries below.

For example, task success gives direct TC coverage even in a governance study. Pairwise preferences and partial progress alone give partial TC coverage. Task-level timing or inference cost gives direct EE coverage. Batch timing and throughput give partial EE coverage because parallel runs and resets can obscure individual latency.

- [Agent-native interfaces](#group-1)
- [Policy generalization and sim–real calibration](#group-2)
- [Long-horizon execution and recovery](#group-3)
- [Cross-task transfer and experience](#group-4)
- [Safety and runtime governance](#group-5)

<details>
<summary><strong>How to read clocks and control tiers</strong></summary>

**Clock.** Sim-P pauses between steps. Sim-RT runs during inference. Sim-U and Real-U indicate unreported clock behavior in simulation and on hardware, respectively.

- **S2** · Indep. denotes an independent agent. Coupled means there is no separate S2. Both ᵃ indicates RoboColiseum’s coupled VLA and Agent2Act S2 tracks.
- **S1** · Policy/VLA includes wrapped or API-served policies. Code runs programs or API calls. Skill runs predefined skills. Tiered switches between low-level control, planning and primitives. WM+MPC combines a world model with model predictive control.
- **S0** · Real denotes hardware, Sim a physics simulator and Abstract a nonphysical environment. An em dash in the setup tables marks an absent or inapplicable value.

ᵇ DINO-WM uses the protocol in the method paper. ᶜ vla-eval provides a standardized policy-serving API.

</details>

<a name="group-1"></a>
<a name="action-grounding--agent-native-interfaces"></a>

### Agent-native interfaces

**What can the agent observe and command?** CaP-X varies primitive granularity and feedback. LIBERO-Agent requires low-level commands. EmbodiedLab shows why reliable manipulation can still leave a scientific experiment incomplete if the agent collects too few measurements or misreads an instrument.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | ● | ◐ | – | – | – |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | ● | – | – | – | – |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | ● | – | – | – | – |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | ● | – | – | – | – |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | ● | ◐ | ◐ | ● | ◐ |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | 3 engines, 7 core / 187 tasks | Sim-P | L2–L5 |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | 4 sims, 1,128 tasks (high & low level) | Sim-P | L2/L4 |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | MuJoCo, 200 tasks (30 primary) | Sim-P | L2 |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Isaac Sim, 35 science tasks, 19 setups | Sim-P | L2–L4 |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | Multi-sim, 456 core tasks (54 real-time) | Sim-P / Sim-RT | L2–L5 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | Indep. | Code | Sim |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | Indep. | Policy/Skill | Sim |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | Indep. | — | Sim |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Indep. | Tiered | Sim |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | Indep. | Code | Sim |

</details>

[↑ All groups](#coverage-by-scenario)

<a name="group-2"></a>
<a name="action-grounding--policyvla-generalization-simreal-calibration-and-infrastructure"></a>

### Policy generalization and sim–real calibration

**How comparable are the trials?** LIBERO-PRO varies objects, initial states, instructions and environments. SIMPLER calibrates visual and control differences between simulation and hardware. RoboColiseum reports a Pearson correlation of 0.9686 across 22 calibrated robot–task pairs. Even with a shared policy, vla-eval shows that observation preprocessing and action parsing can change results.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | ● | – | – | – | – |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | ● | – | – | – | – |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | ◐ | – | – | – | – |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | ● | – | – | ◐ | – |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | ● | – | – | – | – |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | ● | – | – | – | – |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | ● | – | – | – | – |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | ● | – | – | ◐ | – |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | ● | – | – | ◐ | – |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | ● | – | – | – | – |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | ● | – | – | ◐ | – |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | MuJoCo, LIBERO, 4 perturbation axes | Sim-P | L2 |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | SO-101, 10 tasks, 500 demos | Real-U | L2 |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | DROID (multi-site), blinded A/B ranking | Real-U | L2 |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | WidowX, 24/7 auto-reset & scoring | Real-U | L2 |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | MuJoCo, 365 tasks, 2,500 kitchens | Sim-P | L2 |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | SAPIEN, Google Robot, WidowX | Sim-P | L2 |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | Isaac Lab, 120 tasks, 3 axes | Sim-P | L2 |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Multi-physics, Omniverse, 8 tracks, 22 real–sim pairs | Sim-P | L2/L4 |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | Isaac Sim (42) + ARX/Piper (18) | Sim-P / Real-U | L2 |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | 6 sim suites (push, navigation, deformable) ᵇ | Sim-P | L2 |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | 14 containerized suites ᶜ | Sim-P | L2 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | Coupled | Policy/VLA | Sim |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | Coupled | Policy/VLA | Real |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | Coupled | Policy/VLA | Real |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | Coupled | Policy/VLA | Real |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | Coupled | Policy/VLA | Sim |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | Coupled | Policy/VLA | Sim |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | Coupled | Policy/VLA | Sim |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Both ᵃ | Policy/VLA | Sim |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | Coupled | Policy/VLA | Sim/Real |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | — | WM+MPC | Sim |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | Coupled | Policy/VLA | Sim |

</details>

[↑ All groups](#coverage-by-scenario)

<a name="group-3"></a>
<a name="long-horizon-execution-coordination-and-failure-recovery"></a>

### Long-horizon execution and recovery

**Who detects the failure?** BEHAVIOR-1K preserves physical dynamics, while PARTNR abstracts low-level execution to isolate coordination. RoboRecover replays an action prefix to reproduce the same deviation. It reports overall and macro-averaged recovery success, leaving detection, diagnosis and strategy selection outside that test.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | ● | – | – | – | – |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | ● | – | – | ◐ | – |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | ● | ● | – | – | – |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | OmniGibson, 1,000 tasks, 50 scenes | Sim-P | L2/L4 |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Habitat, 100,000 tasks, 60 houses | Sim-P | L4 |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | RoboTwin, LIBERO, 2,000 deviations | Sim-P | L2 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | — | Policy/Skill | Sim |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Indep. | Skill | Abstract |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | Coupled | Policy/VLA | Sim |

</details>

[↑ All groups](#coverage-by-scenario)

<a name="group-4"></a>
<a name="cross-task-transfer-and-experience-utilization"></a>

### Cross-task transfer and experience

**What persists across episodes?** LIBERO evaluates continual learning through weight updates. MemTransfer keeps the model fixed and replaces some relevant demonstrations with unrelated histories. This changes both the amount of useful evidence and the potential for interference. MeMoREval also measures the inference cost of writing and retrieving memories.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO](https://doi.org/10.52202/075280-1939) | ● | – | ● | – | – |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | ● | – | ● | – | – |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | ● | ◐ | ● | – | – |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | ● | – | ● | ● | – |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [LIBERO](https://doi.org/10.52202/075280-1939) | MuJoCo, 4 suites, 130 tasks | Sim-P | L2 |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | Warehouse sim, 100 nav cases, 10 types | Sim-P | L4 |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | Indoor sim, 2,554 episodes, 4 families | Sim-P | L4 |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | Genesis, 4 scenes, 53 tasks | Sim-P | L4 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [LIBERO](https://doi.org/10.52202/075280-1939) | — | Policy/VLA | Sim |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | Indep. | Skill | Sim |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | Indep. | Skill | Abstract |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | Indep. | Skill | Sim |

</details>

[↑ All groups](#coverage-by-scenario)

<a name="group-5"></a>
<a name="execution-safety-and-runtime-governance"></a>

### Safety and runtime governance

**What happened during execution?** IS-Bench checks whether successful runs violate safety constraints. BadRobot studies jailbreaks in simulation and on hardware. EmbodiedGovBench reports task success and GovScore in AI2-THOR. A simulated override time cannot establish how quickly a physical robot stops.

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | ● | – | – | – | ● |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | – | – | – | – | ● |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | ● | ◐ | – | – | ● |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | OmniGibson, 161 scenarios, 388 risks | Sim-P | L4 |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Sim & real, voice/text jailbreak suite | Sim-P / Real-U | L4 |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | AI2-THOR, 125 cases, 5 protocols | Sim-U | L4 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | Indep. | Skill | Sim |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Indep. | Code/Skill | Sim/Real |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | Indep. | Code/Skill | Sim |

</details>

[↑ All groups](#coverage-by-scenario)

## Evaluation gaps

1. **Real-time execution.** Embodied First Exam runs 54 tasks without pausing simulation. Most simulated evaluations in Table 3 pause during inference. Few hardware studies vary reasoning delay while keeping the robot and interface fixed, so the effect of stale observations on fast control remains unclear.
2. **Context and recovery.** A complete test would follow the system from detecting a deviation through diagnosis, strategy selection and recovery. It would also measure context growth, stale-state invalidation, token use, response time and human intervention.
3. **Missing measures.** Few studies independently check false completion claims or the cost of using incorrect memories on real robots. Only Embodied First Exam and MeMoREval directly cover efficiency. Five more entries provide proxies. No single audited protocol jointly evaluates physical violations, emergency-stop latency, false refusals and permissions.
4. **Attribution across tiers.** Detailed contact dynamics make it harder to isolate the planner’s effect. Abstract tasks simplify that experiment but omit physical interactions. Matching interfaces and clocks across sites helps separate changes in the model, harness and controller.

## Further reading from Section 6

The survey discusses these studies outside the Table 3 audit. They illustrate different ways to test why a robot succeeds or fails. The coverage ratings above apply only to the audited entries.

- **Where did the task break down?** [PhaseDiag](https://arxiv.org/abs/2612.08042) starts trials at different stages of expert trajectories. [The code-policy audit](https://arxiv.org/abs/2612.02930) separates runtime errors from programs that finish normally without achieving the task.
- **Can a robot still recover?** [RoboIntervene](https://arxiv.org/abs/2612.05133) pairs intervention points with successful corrections. [The exact recoverability audit](https://arxiv.org/abs/2612.18240) checks which saved states still admit a solution within the remaining action budget.
- **What survives a reset?** [Robot Daily Exam](https://arxiv.org/abs/2612.15352) retains notes and scripts across workdays. [RoboRSIBench](https://arxiv.org/abs/2612.25122) fixes experience after practice to test transfer without online verifier feedback.
- **What does latency cost?** [LAGEN](https://arxiv.org/abs/2612.08038) replays variable delays in simulation. [A paired hardware study](https://arxiv.org/abs/2612.12567) reports an asynchronous-to-blocking compute energy ratio of 0.923 across all attempts, including timeouts. The 95% bootstrap interval (0.815–1.039) includes 1.
- **Does a refusal prevent action?** [RoboHarm](https://doi.org/10.48550/arXiv.2610.14043) checks whether a verbal refusal carries over to robot behavior. [RT-Safe](https://doi.org/10.48550/arXiv.2610.09294) tests hazard avoidance while the simulated world keeps moving.
