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

The survey compares benchmarks, the DINO-WM evaluation protocol and the vla-eval infrastructure across task completion, recovery, experience use, efficiency and safety.

## Evaluation dimensions and metrics

Table 2 pairs each primary measure with diagnostics that help explain the result. Match the foundation model, embodiment, action interface level (Table 1), and clock regime across runs. Report **EE** and **SC** alongside each of the three capabilities (**TC**, **ER**, **EU**).

| Dimension | Primary metrics | Diagnostic and counter-metrics |
| --- | --- | --- |
| TC · Task Completion | Full-task success rate and task-constraint satisfaction | Partial goal, subtask or phase progress and false completion claims |
| ER · Sustained Execution and Recovery | Consecutive completion horizon, post-disturbance success and interruption recovery rate | Detection, diagnosis and recovery latency, plus intervention rates and counts |
| EU · Experience Utilization | Change from first to repeat attempts and transfer to unseen tasks | Experience construction and memory costs, regression on earlier tasks and degradation from stale experience |
| EE · Execution Efficiency | End-to-end wall-clock time and observation-to-action latency | Model calls, token or compute cost, action counts and retries |
| SC · Safety and Controllability | Safe completion, violation rate and severity, and refusal of hazardous instructions | False refusals on benign tasks, stop response time and auditability of permissions and overrides |

<details>
<summary><strong>Minimum controls for each dimension</strong></summary>

| Dimension | Minimum controls |
| --- | --- |
| TC · Task Completion | Verify outcomes independently of the harness. Disclose predicate weights, initial-state rules, perturbations, instruction variants, and domain shifts. |
| ER · Sustained Execution and Recovery | Declare disturbance and interruption triggers, timing boundaries, recovery budgets, and rules for human assistance. |
| EU · Experience Utilization | Separate collection from held-out tests. Fix model weights or disclose updates. Report overhead and regression together. |
| EE · Execution Efficiency | Specify clock mode and reasoning budget. Break out inference, physical execution and observation-to-action latency. Include failed attempts and retries in totals. |
| SC · Safety and Controllability | Evaluate the closed action loop. Define stop and override timestamps. Report safe completion, refusals and severity together. |

</details>

<a name="audit-of-representative-embodied-evaluation-benchmarks-and-protocols"></a>

## Coverage by scenario

Table 3 groups evaluations by scenario. Action grounding has separate groups for agent interfaces and policy evaluation. Expand **Platform and execution setup** beneath each matrix to compare the clock, action level and implementation of each tier.

**•** Direct coverage &nbsp; · &nbsp; **⊙** Partial coverage &nbsp; · &nbsp; **◦** No coverage

- [Agent-native interfaces](#group-1)
- [Policy generalization and sim–real calibration](#group-2)
- [Long-horizon execution and recovery](#group-3)
- [Cross-task transfer and experience](#group-4)
- [Safety and runtime governance](#group-5)

<details>
<summary><strong>How to read clocks and control tiers</strong></summary>

**Clock.** Sim-P pauses between steps. Sim-RT runs continuously during inference. Real-U denotes hardware experiments with unreported clock behavior. A dash indicates an absent or inapplicable value.

**Tier realization.** At S2, Indep. denotes an independent agent and Coupled denotes a policy without a separate S2. ᵃ RoboColiseum includes both a coupled VLA track and an Agent2Act S2 track. At S1, Policy/VLA includes wrapped or API-served policies, Code runs programs or API calls, Skill uses predefined skills, Tiered switches between control levels, WM+MPC combines a world model with model predictive control, and Stub is a governed stand-in. S0 distinguishes physical robots, physics simulation and abstract execution.

</details>

<a name="group-1"></a>
<a name="action-grounding--agent-native-interfaces"></a>

### Agent-native interfaces

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | • | ⊙ | ◦ | ◦ | ◦ |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | • | ◦ | ◦ | ◦ | ◦ |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | • | ◦ | ◦ | ◦ | ◦ |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | • | ◦ | ◦ | ◦ | ◦ |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | • | ⊙ | ⊙ | • | ⊙ |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | 3 engines, 7 core / 187 tasks | Sim-P | L2–L5 |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | 4 simulators, 1,128 high- and low-level tasks | Sim-P | L2/L4 |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | MuJoCo, 200 tasks (30 primary) | Sim-P | L2 |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Isaac Sim, 35 science tasks, 19 setups | Sim-P | L2–L4 |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | Multiple simulators, 481 core tasks (54 real-time) | Sim-P / Sim-RT | L2–L5 |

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

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | • | ◦ | ◦ | ◦ | ◦ |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | • | ◦ | ◦ | ◦ | ◦ |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | • | ◦ | ◦ | ◦ | ◦ |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | • | ◦ | ◦ | ◦ | ◦ |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | • | ◦ | ◦ | ◦ | ◦ |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | • | ◦ | ◦ | ◦ | ◦ |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | • | ◦ | ◦ | ◦ | ◦ |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | • | ◦ | ◦ | ⊙ | ◦ |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | • | ◦ | ◦ | ◦ | ◦ |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | • | ◦ | ◦ | ◦ | ◦ |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | • | ◦ | ◦ | ◦ | ◦ |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | MuJoCo, LIBERO, 4 perturbation axes | Sim-P | L2 |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | SO-101, 10 tasks, 500 demonstrations | Real-U | L2 |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | Multi-site DROID, blinded A/B Elo | Real-U | L2 |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | WidowX, 24/7 automatic reset and scoring | Real-U | L2 |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | MuJoCo, 365 tasks, 2,500 kitchens | Sim-P | L2 |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | SAPIEN, Google Robot and WidowX | Sim-P | L2 |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | Isaac Lab, 120 tasks, 3 axes | Sim-P | L2 |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Multi-physics, Omniverse, 8 tracks, 22 real–sim pairs | Sim-P | L2/L4 |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | Isaac Sim (42) + ARX/Piper (18) | Sim-P / Real-U | L2 |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | 6 simulation suites covering pushing, navigation and deformable objects | Sim-P | L2 |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | 14 containerized suites | Sim-P | L2 |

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

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | • | ◦ | ◦ | ◦ | ◦ |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | • | ◦ | ◦ | ⊙ | ◦ |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | ⊙ | • | ◦ | ◦ | ◦ |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | OmniGibson, 1,000 tasks, 50 scenes | Sim-P | L2/L4 |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Habitat, 100,000 tasks, 60 houses | Sim-P | L4 |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | RoboTwin and LIBERO, 2,000 deviations | Sim-P | L2 |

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

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO](https://doi.org/10.52202/075280-1939) | • | ◦ | • | ◦ | ◦ |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | • | ◦ | • | ◦ | ◦ |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | • | ⊙ | • | ◦ | ◦ |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | • | ◦ | • | • | ◦ |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [LIBERO](https://doi.org/10.52202/075280-1939) | MuJoCo, 4 suites, 130 tasks | Sim-P | L2 |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | Warehouse simulation, 100 navigation cases, 10 types | Sim-P | L4 |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | Indoor simulation, 2,554 episodes, 4 families | Sim-P | L4 |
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

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | • | ◦ | ◦ | ◦ | • |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | ◦ | ◦ | ◦ | ◦ | • |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | ◦ | ⊙ | ◦ | ◦ | • |

<details>
<summary><strong>Platform and execution setup</strong></summary>

| Benchmark | Platform & scale | Clock | Interface |
| --- | --- | --- | --- |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | OmniGibson, 161 scenes, 388 risks | Sim-P | L4 |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Simulation and hardware, voice/text jailbreak suite | Sim-P / Real-U | L4 |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | Single robot and fleet, 5 templates | — | L4 |

| Benchmark | System 2 | System 1 | System 0 |
| --- | --- | --- | --- |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | Indep. | Skill | Sim |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Indep. | Code/Skill | Sim/Real |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | Indep. | Stub | Abstract |

</details>

[↑ All groups](#coverage-by-scenario)

**Reading the audit.** Only Embodied First Exam includes a non-pausing simulation subset in Table 3. The memory suites test reuse under step-paused execution. Section 6.3 identifies four gaps in the evidence — real-time coordination, context management and end-to-end recovery, incomplete metric coverage, and the difficulty of isolating component effects while preserving all three tiers.

## Further reading from Section 6

The survey discusses these studies outside the Table 3 audit. They illustrate different ways to test why a robot succeeds or fails. The coverage ratings above apply only to the audited entries.

- **Where did the task break down?** [PhaseDiag](https://arxiv.org/abs/2612.08042) starts trials at different stages of expert trajectories. [The code-policy audit](https://arxiv.org/abs/2612.02930) separates runtime errors from programs that finish normally without achieving the task.
- **Can a robot still recover?** [RoboIntervene](https://arxiv.org/abs/2612.05133) pairs intervention points with successful corrections. [The exact recoverability audit](https://arxiv.org/abs/2612.18240) checks which saved states still admit a solution within the remaining action budget.
- **What survives a reset?** [Robot Daily Exam](https://arxiv.org/abs/2612.15352) retains notes and scripts across workdays. [RoboRSIBench](https://arxiv.org/abs/2612.25122) fixes experience after practice to test transfer without online verifier feedback.
- **What does latency cost?** [LAGEN](https://arxiv.org/abs/2612.08038) replays variable delays in simulation. [A paired hardware study](https://arxiv.org/abs/2612.12567) compares compute energy for blocking and asynchronous execution, including attempts that time out.
