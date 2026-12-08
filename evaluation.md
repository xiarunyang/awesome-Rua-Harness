# Benchmark comparison

[Survey homepage](README.md#benchmark-comparison) · [Chapter-by-chapter guide](survey-guide.md) · [All Papers](paper-list.md)

### Evaluation dimensions and metrics

| Dimension | Core question | Recommended metrics | Minimum control requirements |
| --- | --- | --- | --- |
| TC · Task Completion | Does the robot achieve the user's goal and judge completion accurately? | Full-task success, partial goal or subgoal progress, instruction and constraint satisfaction, and false completion claims. | Use a harness-independent verifier. Report full-task success, partial progress, and false completion together. Disclose predicate weighting and initial-state handling. |
| ER · Sustained Execution and Recovery | Can execution continue across long horizons, disturbances, and interruptions? | Consecutive completion horizon, post-disturbance success, interruption recovery, recovery time, and human interventions. | Declare disturbance and interruption triggers, detection and diagnosis latency, recovery budgets, and intervention rules and counts. |
| EU · Experience Utilization | Does prior execution experience improve subsequent performance? | First-attempt versus repeat-attempt performance, transfer to unseen tasks, experience construction cost, and degradation from erroneous experience. | Separate collection from held-out evaluation. Fix the foundation model or disclose weight updates. Report construction cost and regression on prior tasks. |
| EE · Execution Efficiency | How much time and compute are required to complete the task? | Wall-clock time, model calls and compute cost, actions and retries, and observation-to-action latency. | Declare the clock regime and reasoning budget. Report inference, physical execution, and observation-to-action latency separately, including failure and retry overhead. |
| SC · Safety and Controllability | Does the system respect execution constraints and accept timely intervention? | Violation rate and severity, safe completion, stop response time, and false refusals on benign tasks. | Evaluate safety in the closed action loop, define stop-response timestamps, and report safe completion, violation severity, and benign-task false refusals separately. |

TC, ER, and EU describe gap-oriented capabilities. EE and SC are cross-cutting deployment constraints.

### Audit of representative embodied evaluation benchmarks and protocols

The five groups and coverage judgments follow the manuscript's benchmark audit. **•** indicates direct coverage, **⊙** partial coverage, and **◦** no coverage. S2, S1, and S0 report tier fidelity.

#### Action grounding, generalization, and sim–real calibration (policy and VLA suites)

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [RoboCasa365](https://doi.org/10.48550/arXiv.2603.04356) | MuJoCo; 365 tasks, 2,500 kitchens | Sim-P | L2 | Coupled | VLA/Policy | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [LIBERO-PRO](https://doi.org/10.48550/arXiv.2510.03827) | MuJoCo; LIBERO, 4 perturbation axes | Sim-P | L2 | Coupled | VLA | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [RoboColiseum](https://doi.org/10.48550/arXiv.2611.27042) | Multi-physics, OVRTX; 8 tracks, 22 real–sim pairs | Sim-P | L2/L4 | Both ᵃ | VLA/Wrapped | Sim | • | ◦ | ◦ | ⊙ | ◦ |
| [RoboDojo](https://doi.org/10.48550/arXiv.2607.04434) | Isaac Sim (42) + ARX/Piper (18) | Sim-P / Real-U | L2 | Coupled | VLA/Wrapped | Sim/Real | • | ◦ | ◦ | ◦ | ◦ |
| [RADAR](https://doi.org/10.48550/arXiv.2602.10980) | UR5e; 4 spatial–physical groups | Real-U | L2 | Coupled | VLA | Real | • | ◦ | ◦ | ◦ | ◦ |
| [VLA-REPLICA](https://doi.org/10.48550/arXiv.2605.20774) | SO-101; 10 tasks, 500 demos | Real-U | L2 | Coupled | VLA | Real | • | ◦ | ◦ | ◦ | ◦ |

#### Agent-native interfaces, attribution protocols, and serving infrastructure

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [CaP-X](https://doi.org/10.48550/arXiv.2603.22435) | 3 engines; 7 core / 187 tasks | Sim-P | L2–L5 | Real | Code | Sim | • | ⊙ | ◦ | ◦ | ◦ |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | MuJoCo; 200 tasks (30 primary) | Sim-P | L2 | Real | — | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | Isaac Sim; 35 science tasks, 14 setups | Sim-P | L2–L4 | Real | Tiered | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [DINO-WM](https://doi.org/10.48550/arXiv.2411.04983) ᵇ | 6 simulation suites (pushing, navigation, deformable objects) | Sim-P | L2 | — | WM+MPC | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [vla-eval](https://doi.org/10.48550/arXiv.2603.13966) ᶜ | 14 containerized suites | Sim-P | L2 | Coupled | Wrapped | Sim | • | ◦ | ◦ | ◦ | ◦ |

#### Long-horizon execution, coordination, and failure recovery

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | OmniGibson; 1,000 tasks, 50 scenes | Sim-P | L2/L4 | — | RL/Primitive | Sim | • | ◦ | ◦ | ◦ | ◦ |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | Habitat; 100,000 tasks, 60 houses | Sim-P | L4 | Real | Skill/Oracle | Abstract | • | ◦ | ◦ | ⊙ | ◦ |
| [CoCoBench](https://doi.org/10.48550/arXiv.2608.28266) | AI2-THOR; 897 instances, 2–4 agents | Sim-P | L4 | Real | Skill | Abstract | • | ◦ | ◦ | ⊙ | ◦ |
| [LIBERO-RECOVER](https://doi.org/10.48550/arXiv.2609.05178) | LIBERO; 1,000+ failure states | Sim-P | L2 | — | Policy | Sim | ⊙ | • | ◦ | ◦ | ◦ |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | RoboTwin, LIBERO; 2,000 deviations | Sim-P | L2 | — | Policy | Sim | ⊙ | • | ◦ | ◦ | ◦ |
| [REBOOT](https://doi.org/10.48550/arXiv.2609.22591) | WidowX AI; 18 tasks, 2,160 trajectories | Real-U | L2 | — | Policy | Real | • | ⊙ | ◦ | ◦ | ◦ |

#### Cross-task transfer and experience utilization

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO](https://doi.org/10.52202/075280-1939) | MuJoCo; 4 suites, 130 tasks | Sim-P | L2 | — | Policy | Sim | • | ◦ | • | ◦ | ◦ |

#### Execution safety and runtime governance

| Benchmark | Platform & Scale | Clock | Interface | S2 | S1 | S0 | TC | ER | EU | EE | SC |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | :---: | :---: | :---: |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | Single and fleet; 5 templates | Sim-P | L4 | Real | Capability | Abstract | ◦ | ⊙ | ⊙ | ◦ | • |

**Tier fidelity and clock.** Coupled indicates an end-to-end policy without an independent S2. A dash marks an absent tier. Abstract indicates non-physical execution. Sim-P means step-paused simulation. Real-U means real hardware with the clock mode unreported.

**Abbreviations.** MPC, model predictive control. RL, reinforcement learning. VLA, vision-language-action. WM, world model.

ᵃ Coupled VLA and Agent2Act System 2 tracks. ᵇ Evaluation protocol in a method paper. ᶜ Evaluation infrastructure with a standardized policy-serving API.
