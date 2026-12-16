# Benchmark comparison

[Survey homepage](README.md#benchmark-comparison) · [Chapter-by-chapter guide](survey-guide.md) · [All Papers](paper-list.md)

### Evaluation dimensions and metrics

Table 2 pairs each primary measure with diagnostics that help explain the result. Match the foundation model, embodiment, action interface level (Table 1), and clock regime across runs. Report **EE** and **SC** alongside each of the three capabilities (**TC**, **ER**, **EU**).

| Dimension | Primary metrics | Diagnostic and counter-metrics | Minimum controls |
| --- | --- | --- | --- |
| TC · Task Completion | Full-task success rate and task-constraint satisfaction | Partial goal, subtask or phase progress and false completion claims | Verify outcomes independently of the harness. Disclose predicate weights, initial-state rules, perturbations, instruction variants, and domain shifts. |
| ER · Sustained Execution and Recovery | Consecutive completion horizon, post-disturbance success and interruption recovery rate | Detection, diagnosis and recovery latency, plus intervention rates and counts | Declare disturbance and interruption triggers, timing boundaries, recovery budgets, and rules for human assistance. |
| EU · Experience Utilization | Change from first to repeat attempts and transfer to unseen tasks | Experience construction and memory costs, regression on earlier tasks and degradation from stale experience | Separate collection from held-out tests. Fix model weights or disclose updates. Report overhead and regression together. |
| EE · Execution Efficiency | End-to-end wall-clock time and observation-to-action latency | Model calls, token or compute cost, action counts and retries | Specify clock mode and reasoning budget. Break out inference, physical execution and observation-to-action latency. Include failed attempts and retries in totals. |
| SC · Safety and Controllability | Safe completion, violation rate and severity, and refusal of hazardous instructions | False refusals on benign tasks, stop response time and auditability of permissions and overrides | Evaluate the closed action loop. Define stop and override timestamps. Report safe completion, refusals and severity together. |

### Audit of representative embodied evaluation benchmarks and protocols

Table 3 covers **26 evaluation efforts** across four scenarios. The two action-grounding groups separate agent interfaces from policy evaluation. The audit includes **24 benchmarks**, the **DINO-WM** evaluation protocol and the **vla-eval** infrastructure. Other works discussed in Section 6 remain in the [full bibliography](paper-list.md).

**•** Direct coverage · **⊙** Partial coverage · **◦** No coverage. The last five columns follow Table 2. The S2, S1 and S0 columns describe how each tier is realized.

#### Action grounding — agent-native interfaces

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | 3 engines, 7 core / 187 tasks | Sim-P | L2–L5 | Indep. | Code | Sim | • | ⊙ | ◦ | ◦ | ◦ |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | 4 simulators, 1,128 high- and low-level tasks | Sim-P | L2/L4 | Indep. | Policy/Skill | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | MuJoCo, 200 tasks (30 primary) | Sim-P | L2 | Indep. | — | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Isaac Sim, 35 science tasks, 19 setups | Sim-P | L2–L4 | Indep. | Tiered | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | Multiple simulators, 481 core tasks (54 real-time) | Sim-P / Sim-RT | L2–L5 | Indep. | Code | Sim | • | ⊙ | ⊙ | • | ⊙ |

#### Action grounding — policy/VLA generalization, sim–real calibration, and infrastructure

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | MuJoCo, LIBERO, 4 perturbation axes | Sim-P | L2 | Coupled | Policy/VLA | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | SO-101, 10 tasks, 500 demonstrations | Real-U | L2 | Coupled | Policy/VLA | Real | • | ◦ | ◦ | ◦ | ◦ |
| [RoboArena](https://doi.org/10.48550/arXiv.2506.18123) | Multi-site DROID, blinded A/B Elo | Real-U | L2 | Coupled | Policy/VLA | Real | • | ◦ | ◦ | ◦ | ◦ |
| [AutoEval](https://doi.org/10.48550/arXiv.2503.24278) | WidowX, 24/7 automatic reset and scoring | Real-U | L2 | Coupled | Policy/VLA | Real | • | ◦ | ◦ | ◦ | ◦ |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | MuJoCo, 365 tasks, 2,500 kitchens | Sim-P | L2 | Coupled | Policy/VLA | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | SAPIEN, Google Robot and WidowX | Sim-P | L2 | Coupled | Policy/VLA | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [RoboLab](https://doi.org/10.15607/RSS.2026.XXII.096) | Isaac Lab, 120 tasks, 3 axes | Sim-P | L2 | Coupled | Policy/VLA | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Multi-physics, Omniverse, 8 tracks, 22 real–sim pairs | Sim-P | L2/L4 | Both ᵃ | Policy/VLA | Sim | • | ◦ | ◦ | ⊙ | ◦ |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | Isaac Sim (42) + ARX/Piper (18) | Sim-P / Real-U | L2 | Coupled | Policy/VLA | Sim/Real | • | ◦ | ◦ | ◦ | ◦ |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) | 6 simulation suites covering pushing, navigation and deformable objects | Sim-P | L2 | — | WM+MPC | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) | 14 containerized suites | Sim-P | L2 | Coupled | Policy/VLA | Sim | • | ◦ | ◦ | ◦ | ◦ |

#### Long-horizon execution, coordination, and failure recovery

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | OmniGibson, 1,000 tasks, 50 scenes | Sim-P | L2/L4 | — | Policy/Skill | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Habitat, 100,000 tasks, 60 houses | Sim-P | L4 | Indep. | Skill | Abstract | • | ◦ | ◦ | ⊙ | ◦ |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | RoboTwin and LIBERO, 2,000 deviations | Sim-P | L2 | Coupled | Policy/VLA | Sim | ⊙ | • | ◦ | ◦ | ◦ |

#### Cross-task transfer and experience utilization

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO](https://doi.org/10.52202/075280-1939) | MuJoCo, 4 suites, 130 tasks | Sim-P | L2 | — | Policy/VLA | Sim | • | ◦ | • | ◦ | ◦ |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | Warehouse simulation, 100 navigation cases, 10 types | Sim-P | L4 | Indep. | Skill | Sim | • | ◦ | • | ◦ | ◦ |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | Indoor simulation, 2,554 episodes, 4 families | Sim-P | L4 | Indep. | Skill | Abstract | • | ⊙ | • | ◦ | ◦ |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | Genesis, 4 scenes, 53 tasks | Sim-P | L4 | Indep. | Skill | Sim | • | ◦ | • | • | ◦ |

#### Execution safety and runtime governance

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | OmniGibson, 161 scenes, 388 risks | Sim-P | L4 | Indep. | Skill | Sim | • | ◦ | ◦ | ◦ | • |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | Simulation and hardware, voice/text jailbreak suite | Sim-P / Real-U | L4 | Indep. | Code/Skill | Sim/Real | ◦ | ◦ | ◦ | ◦ | • |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | Single robot and fleet, 5 templates | — | L4 | Indep. | Stub | Abstract | ◦ | ⊙ | ◦ | ◦ | • |

**Clock.** Sim-P pauses between steps. Sim-RT runs continuously during inference. Real-U denotes hardware experiments with unreported clock behavior. A dash indicates an absent or inapplicable value.

**Tier realization.** At S2, Indep. denotes an independent agent and Coupled denotes a policy without a separate S2. ᵃ RoboColiseum includes both a coupled VLA track and an Agent2Act S2 track. At S1, Policy/VLA includes wrapped or API-served policies, Code runs programs or API calls, Skill uses predefined skills, Tiered switches between control levels, WM+MPC combines a world model with model predictive control, and Stub is a governed stand-in. S0 distinguishes physical robots, physics simulation and abstract execution.

**Reading the audit.** Only Embodied First Exam includes a non-pausing simulation subset in Table 3. The memory suites test reuse under step-paused execution. Section 6.3 identifies four gaps in the evidence — real-time coordination, context management and end-to-end recovery, incomplete metric coverage, and the difficulty of isolating component effects while preserving all three tiers.
