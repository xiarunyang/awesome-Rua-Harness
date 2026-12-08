# All Papers

[Survey homepage](README.md)

All 187 references are grouped by their primary role in the survey. Numbers in brackets follow the manuscript bibliography. A star marks a work with a bilingual note in the [Selected Papers](README.md#selected-papers).

## Table of Contents

- [Foundations and analytical framework](#foundations-and-analytical-framework)
  - [Robotics and generalist models](#robotics-and-generalist-models)
- [Interaction interfaces and action grounding](#interaction-interfaces-and-action-grounding)
  - [Action interfaces and execution contracts](#action-interfaces-and-execution-contracts)
  - [Perception and observation contracts](#perception-and-observation-contracts)
- [Runtime orchestration and task continuity](#runtime-orchestration-and-task-continuity)
  - [State and context organization](#state-and-context-organization)
  - [Scheduling and skill handoffs](#scheduling-and-skill-handoffs)
  - [Monitoring, safety, and recovery](#monitoring-safety-and-recovery)
- [Experience reuse and continual learning](#experience-reuse-and-continual-learning)
  - [Experience representation, storage, and retrieval](#experience-representation-storage-and-retrieval)
  - [Harness adaptation and capability evolution](#harness-adaptation-and-capability-evolution)
  - [Training data and feedback loops](#training-data-and-feedback-loops)
- [Evaluation benchmarks and protocols](#evaluation-benchmarks-and-protocols)
  - [Grounding, generalization, and simulation-to-real evaluation](#grounding-generalization-and-simulation-to-real-evaluation)
  - [Interfaces, serving, and timing](#interfaces-serving-and-timing)
  - [Long-horizon coordination, recovery, and knowledge transfer](#long-horizon-coordination-recovery-and-knowledge-transfer)
  - [Safety and governance](#safety-and-governance)

## Foundations and analytical framework

Background in robot learning, foundation models, and cross-tier system design.

### Robotics and generalist models

- [1] Springer Handbook of Robotics [Paper](https://doi.org/10.1007/978-3-319-32552-1)
- [2] Probabilistic Robotics
- [3] Integrated Task and Motion Planning [Paper](https://doi.org/10.1146/annurev-control-091420-084139)
- [4] End-to-End Training of Deep Visuomotor Policies [Paper](https://doi.org/10.48550/arXiv.1504.00702)
- [5] Diffusion Policy: Visuomotor Policy Learning via Action Diffusion [Paper](https://doi.org/10.1177/02783649241273668) ★
- [6] How to Train Your Robot with Deep Reinforcement Learning: Lessons We Have Learned [Paper](https://doi.org/10.1177/0278364920987859)
- [7] PaLM-E: An Embodied Multimodal Language Model [Paper](https://doi.org/10.48550/arXiv.2303.03378)
- [8] RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control [Paper](https://doi.org/10.48550/arXiv.2307.15818) ★
- [9] OpenVLA: An Open-Source Vision-Language-Action Model [Paper](https://doi.org/10.48550/arXiv.2406.09246) ★
- [10] π₀: A Vision-Language-Action Flow Model for General Robot Control [Paper](https://doi.org/10.15607/RSS.2025.XXI.010)
- [11] FAST: Efficient Action Tokenization for Vision-Language-Action Models [Paper](https://doi.org/10.15607/RSS.2025.XXI.012)
- [12] π₀.₅: A Vision-Language-Action Model with Open-World Generalization [Paper](https://doi.org/10.48550/arXiv.2504.16054)
- [13] Learning Interactive Real-World Simulators [Paper](https://doi.org/10.48550/arXiv.2310.06114)
- [14] DINO-WM: World Models on Pre-Trained Visual Features Enable Zero-Shot Planning [Paper](https://doi.org/10.48550/arXiv.2411.04983)
- [25] Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware [Paper](https://doi.org/10.15607/RSS.2023.XIX.016)
- [27] Open X-Embodiment: Robotic Learning Datasets and RT-X Models [Paper](https://doi.org/10.1109/ICRA57147.2024.10611477)
- [28] DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset [Paper](https://doi.org/10.15607/RSS.2024.XX.050)
- [29] An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond [Paper](https://doi.org/10.48550/arXiv.2609.24170)
- [30] Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy [Paper](https://research.nvidia.com/labs/srl/projects/astranomy/)
- [31] Envisioning Agentic Robotics: A New Era of Robotic Systems [Paper](https://doi.org/10.48550/arXiv.2611.18359) ★
- [32] Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds [Paper](https://roboprobe.org/blog/self-improving-embodied-agents/)

## Interaction interfaces and action grounding

How decisions and observations are grounded in robot capabilities and execution contracts.

### Action interfaces and execution contracts

- [15] OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics [Paper](https://doi.org/10.15607/RSS.2024.XX.091) ★
- [22] Do As I Can, Not As I Say: Grounding Language in Robotic Affordances [Paper](https://doi.org/10.48550/arXiv.2204.01691) ★
- [23] VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models [Paper](https://doi.org/10.48550/arXiv.2307.05973) ★
- [24] Code as Policies: Language Model Programs for Embodied Control [Paper](https://doi.org/10.1109/ICRA48891.2023.10160591) ★
- [35] Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens [Paper](https://doi.org/10.48550/arXiv.2610.01939) ★
- [37] Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents [Paper](https://doi.org/10.48550/arXiv.2607.08448)
- [46] Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners [Paper](https://doi.org/10.48550/arXiv.2307.01928) ★
- [47] TidyBot: Personalized Robot Assistance with Large Language Models [Paper](https://doi.org/10.1007/s10514-023-10139-z)
- [48] Grounding Complex Natural Language Commands for Temporal Tasks in Unseen Environments [Paper](https://doi.org/10.48550/arXiv.2302.11649)
- [49] A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation [Paper](https://doi.org/10.1109/JRA.1987.1087068)
- [50] Impedance Control: An Approach to Manipulation: Part I — Theory [Paper](https://doi.org/10.1115/1.3140702)
- [51] Robot Operating System 2: Design, Architecture, and Uses in the Wild [Paper](https://doi.org/10.1126/scirobotics.abm6074)
- [52] The XBot2 Real-Time Middleware for Robotics [Paper](https://doi.org/10.1016/j.robot.2023.104379)
- [53] Behavior Generation with Latent Actions [Paper](https://doi.org/10.48550/arXiv.2403.03181)
- [54] Learning Variable Compliance Control From a Few Demonstrations for Bimanual Robot with Haptic Feedback Teleoperation System [Paper](https://doi.org/10.48550/arXiv.2406.14990)
- [55] Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2209.05451)
- [56] Dynamical Movement Primitives: Learning Attractor Models for Motor Behaviors [Paper](https://doi.org/10.1162/NECO_a_00393)
- [57] ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2409.01652) ★
- [58] CLIPort: What and Where Pathways for Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2109.12098)
- [59] SkiROS2: A Skill-Based Robot Control Platform for ROS [Paper](https://doi.org/10.1109/IROS55552.2023.10342216) ★
- [60] LLM+P: Empowering Large Language Models with Optimal Planning Proficiency [Paper](https://doi.org/10.48550/arXiv.2304.11477)
- [61] ProgPrompt: Generating Situated Robot Task Plans Using Large Language Models [Paper](https://doi.org/10.1109/ICRA48891.2023.10161317)
- [62] Executable Code Actions Elicit Better LLM Agents [Paper](https://doi.org/10.48550/arXiv.2402.01030)
- [63] HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World [Paper](https://doi.org/10.48550/arXiv.2610.23479) ★
- [64] Towards Long-Horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models [Paper](https://doi.org/10.48550/arXiv.2605.13119)
- [65] AR-WAM: A Visual-Conditioned Agent-Ready World Action Model for Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2609.23578)
- [66] InteractVLA: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2611.22584) ★
- [67] Democratizing Robot-Use Agents: A Unified Harness with Open Models [Paper](https://doi.org/10.48550/arXiv.2611.01560) ★
- [68] cuRobo: Parallelized Collision-Free Robot Motion Generation [Paper](https://doi.org/10.1109/ICRA48891.2023.10160765)
- [69] Real-Time Execution of Action Chunking Flow Policies [Paper](https://doi.org/10.52202/085713-1122) ★
- [70] VLMs are Native Action Models: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding [Paper](https://doi.org/10.48550/arXiv.2610.12832)
- [71] Know Your Body: A Harness for Direct and Self-Improving Robot Control with VLMs [Paper](https://doi.org/10.48550/arXiv.2609.28530)
- [72] Make π₀.₅ Learn to Call Astra for Reliable Robot Manipulation [Paper](https://doi.org/10.48550/arXiv.2610.14117)
- [73] Make Code as Policy Great Again: Frontier Agents Write, Call, and Evolve Robot Tools [Paper](https://doi.org/10.48550/arXiv.2609.39018)
- [74] Compile Once, Run Cheap: Frozen, Portable Skills for Embodied Agents, and What Recursive Self-Improvement Adds [Paper](https://doi.org/10.48550/arXiv.2610.25114)
- [75] RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement [Paper](https://doi.org/10.48550/arXiv.2609.27612)
- [76] DynaHarness: A Dynamic Physical Harness for Self-Evolving Robot Agents [Paper](https://doi.org/10.48550/arXiv.2609.40306)
- [80] Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents [Paper](https://doi.org/10.48550/arXiv.2611.34778) ★
- [93] MagicSim: A Unified Infrastructure for Executable Embodied Interaction [Paper](https://doi.org/10.48550/arXiv.2606.17511)
- [94] EVA-Client: A Unified Data Collection, Inference, and Deployment Framework for Embodied Policies on Real Robots [Paper](https://doi.org/10.48550/arXiv.2607.02646)
- [95] MujocoROS2Control: Seamless MuJoCo Integration with ROS 2 for Robot Simulation and Control [Paper](https://doi.org/10.21105/joss.09140)
- [187] RIO: Flexible Real-Time Robot I/O for Cross-Embodiment Robot Learning [Paper](https://doi.org/10.15607/RSS.2026.XXII.164) ★

### Perception and observation contracts

- [78] PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs [Paper](https://doi.org/10.48550/arXiv.2402.07872)
- [79] MOKA: Open-World Robotic Manipulation through Mark-Based Visual Prompting [Paper](https://doi.org/10.15607/RSS.2024.XX.062)
- [81] ConceptFusion: Open-set Multimodal 3D Mapping [Paper](https://doi.org/10.15607/RSS.2023.XIX.066) ★
- [82] Visual Language Maps for Robot Navigation [Paper](https://doi.org/10.1109/ICRA48891.2023.10160969)
- [83] RoboPoint: A Vision-Language Model for Spatial Affordance Prediction in Robotics [Paper](https://doi.org/10.48550/arXiv.2406.10721)
- [84] AnyGrasp: Robust and Efficient Grasp Perception in Spatial and Temporal Domains [Paper](https://doi.org/10.1109/TRO.2023.3281153)
- [85] Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation [Paper](https://doi.org/10.48550/arXiv.2611.29377) ★
- [86] Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation [Paper](https://doi.org/10.15607/RSS.2025.XXI.052)
- [87] Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection [Paper](https://doi.org/10.1007/978-3-031-72970-6_3)
- [88] SAM 2: Segment Anything in Images and Videos [Paper](https://doi.org/10.48550/arXiv.2408.00714)
- [89] CoTracker3: Simpler and Better Point Tracking by Pseudo-Labelling Real Videos [Paper](https://doi.org/10.1109/ICCV51701.2025.00568)
- [90] Depth Anything V2 [Paper](https://doi.org/10.52202/079017-0688)
- [91] FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects [Paper](https://doi.org/10.1109/CVPR52733.2024.01692)
- [92] TIGeR: Tool-Integrated Geometric Reasoning in Vision-Language Models for Robotics [Paper](https://doi.org/10.48550/arXiv.2510.07181)
- [101] Hydra: A Real-time Spatial Perception System for 3D Scene Graph Construction and Optimization [Paper](https://doi.org/10.48550/arXiv.2201.13360)
- [102] SceneGraphFusion: Incremental 3D Scene Graph Prediction from RGB-D Sequences [Paper](https://doi.org/10.48550/arXiv.2103.14898)
- [104] ConceptGraphs: Open-Vocabulary 3D Scene Graphs for Perception and Planning [Paper](https://doi.org/10.48550/arXiv.2309.16650) ★
- [105] Clio: Real-time Task-Driven Open-Set 3D Scene Graphs [Paper](https://doi.org/10.48550/arXiv.2404.13696)

## Runtime orchestration and task continuity

How runtime state, scheduling, verification, and recovery keep tasks coherent across control rates.

### State and context organization

- [100] ContextFlow: Hierarchical Task-State Alignment for Long-Horizon Embodied Agents [Paper](https://doi.org/10.48550/arXiv.2605.19314) ★
- [103] ADM-Planner: LLM-Guided Long-Horizon Planning for Mobile Manipulators with Attention-Enhanced Dynamic Memory [Paper](https://doi.org/10.48550/arXiv.2609.29212)
- [106] HELM: Harness-Enhanced Long-horizon Memory for Vision-Language-Action Manipulation [Paper](https://doi.org/10.48550/arXiv.2604.18791) ★
- [107] ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation [Paper](https://doi.org/10.1109/ICRA55743.2025.11127706)
- [108] GOAT: GO to Any Thing [Paper](https://doi.org/10.15607/RSS.2024.XX.073)
- [109] REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction [Paper](https://doi.org/10.48550/arXiv.2306.15724) ★
- [110] NativeMEM: Native Memory Compression for Long-Horizon Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2607.06678)
- [111] Efficient Long-Horizon Vision-Language-Action Models via Static-Dynamic Disentanglement [Paper](https://doi.org/10.48550/arXiv.2602.03983)
- [112] Divide-and-Remember: Recursive Action-Relevant Memory for Long-Horizon VLA Policies [Paper](https://doi.org/10.48550/arXiv.2610.00982)
- [113] Memory Without Curation: Learning Multi-Stream Latent Memory for Robot Policies [Paper](https://doi.org/10.48550/arXiv.2610.14406)

### Scheduling and skill handoffs

- [114] VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference [Paper](https://doi.org/10.48550/arXiv.2512.01031) ★
- [115] FlashVLA: Streaming Action Decoding for Fast and Asynchronous VLA Inference [Paper](https://doi.org/10.48550/arXiv.2608.27384)
- [116] Kairos: A Scalable Serving System for Physical AI [Paper](https://doi.org/10.48550/arXiv.2605.11381)
- [117] VLA-RAIL: A Real-Time Asynchronous Inference Linker for VLA Models and Robots [Paper](https://doi.org/10.48550/arXiv.2512.24673)
- [118] Don't Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory [Paper](https://doi.org/10.48550/arXiv.2608.16889) ★
- [119] RoboHarness: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning [Paper](https://doi.org/10.48550/arXiv.2607.18060) ★
- [121] IndoorR2X: Indoor Robot-to-Everything Coordination with LLM-Driven Planning [Paper](https://doi.org/10.48550/arXiv.2603.20182)
- [132] Behavior Trees in Robotics and AI: An Introduction [Paper](https://doi.org/10.48550/arXiv.1709.00084) ★

### Monitoring, safety, and recovery

- [16] Safe Learning in Robotics: From Learning-Based Control to Safe Reinforcement Learning [Paper](https://doi.org/10.1146/annurev-control-042920-020211)
- [18] Inner Monologue: Embodied Reasoning through Planning with Language Models [Paper](https://doi.org/10.48550/arXiv.2207.05608) ★
- [19] Vision-Language Models as Success Detectors [Paper](https://doi.org/10.48550/arXiv.2303.07280) ★
- [122] Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection [Paper](https://doi.org/10.1109/CVPR52734.2025.00649) ★
- [123] RoboReward: General-Purpose Vision-Language Reward Models for Robotics [Paper](https://doi.org/10.48550/arXiv.2601.00675)
- [124] Robometer: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons [Paper](https://doi.org/10.48550/arXiv.2603.02115)
- [125] PhyAgentOS: A Self-Evolving Operating System for Embodied Agents with Decoupled Cognitive Planning and Physical Execution [Paper](https://doi.org/10.48550/arXiv.2607.16636)
- [126] RoboBRIDGE: A Modular Framework for Bridging Policies to Robust Real-World Robotic Agents [Paper](https://doi.org/10.48550/arXiv.2607.27881) ★
- [127] Real-Time Anomaly Detection and Reactive Planning with Large Language Models [Paper](https://doi.org/10.15607/RSS.2024.XX.114) ★
- [128] SOTER: A Runtime Assurance Framework for Programming Safe Robotics Systems [Paper](https://doi.org/10.1109/DSN.2019.00027) ★
- [130] FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2608.26645)
- [131] From Reaction to Anticipation: Proactive Failure Recovery through Agentic Task Graph for Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2605.11951)
- [133] Yell At Your Robot: Improving On-the-Fly from Language Corrections [Paper](https://doi.org/10.48550/arXiv.2403.12910)
- [134] Don't Yell at Your Robot: Physical Correction as the Collaborative Interface for Language Model Powered Robots [Paper](https://doi.org/10.48550/arXiv.2412.12602)

## Experience reuse and continual learning

How trajectories and interventions become usable evidence, reusable skills, or policy updates.

### Experience representation, storage, and retrieval

- [21] Continual Learning for Robotics: Definition, Framework, Learning Strategies, Opportunities and Challenges [Paper](https://doi.org/10.1016/j.inffus.2019.12.004) ★
- [38] Voyager: An Open-Ended Embodied Agent with Large Language Models [Paper](https://doi.org/10.48550/arXiv.2305.16291)
- [135] Recover, Discover, Plan: Learning Skills and Concepts from Robot Failures [Paper](https://doi.org/10.48550/arXiv.2606.18328)
- [136] Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections [Paper](https://doi.org/10.1109/ICRA57147.2024.10610455) ★
- [137] Synapse: Trajectory-as-Exemplar Prompting with Memory for Computer Control [Paper](https://doi.org/10.48550/arXiv.2306.07863)
- [138] Reflexion: Language Agents with Verbal Reinforcement Learning [Paper](https://doi.org/10.52202/075280-0377)
- [139] Agent Workflow Memory [Paper](https://doi.org/10.48550/arXiv.2409.07429)
- [140] ExpeL: LLM Agents Are Experiential Learners [Paper](https://doi.org/10.1609/aaai.v38i17.29936)
- [141] Generative Agents: Interactive Simulacra of Human Behavior [Paper](https://doi.org/10.1145/3586183.3606763)
- [142] On the Effectiveness of Retrieval, Alignment, and Replay in Manipulation [Paper](https://doi.org/10.1109/LRA.2024.3349832)
- [143] MessyMem: Learning-from-Doing Memory for Mobile Manipulation [Paper](https://doi.org/10.48550/arXiv.2609.15976) ★
- [144] VLM Agents Generate Their Own Memories: Distilling Experience into Embodied Programs of Thought [Paper](https://doi.org/10.52202/079017-2418)

### Harness adaptation and capability evolution

- [145] DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines [Paper](https://doi.org/10.48550/arXiv.2310.03714)
- [146] Optimizing Generative AI by Backpropagating Language Model Feedback [Paper](https://doi.org/10.1038/s41586-025-08661-4)
- [147] Automated Design of Agentic Systems [Paper](https://doi.org/10.48550/arXiv.2408.08435)
- [148] AFlow: Automating Agentic Workflow Generation [Paper](https://doi.org/10.48550/arXiv.2410.10762)
- [149] Gödel Agent: A Self-Referential Agent Framework for Recursively Self-Improvement [Paper](https://doi.org/10.18653/v1/2025.acl-long.1354)
- [150] Self-Harness: Harnesses That Improve Themselves [Paper](https://doi.org/10.48550/arXiv.2606.09498)
- [151] Lifelong Robot Library Learning: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models [Paper](https://doi.org/10.48550/arXiv.2406.18746) ★
- [152] GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness for Variational Automation Tasks [Paper](https://doi.org/10.48550/arXiv.2607.05369)
- [153] Embodied Lifelong Learning for Task and Motion Planning [Paper](https://doi.org/10.48550/arXiv.2307.06870)
- [154] ASPIRE: Agentic Skills Discovery for Robotics [Paper](https://doi.org/10.48550/arXiv.2607.00272)
- [155] Self-Evolving Embodied Agents via Skill-Harness Evolution [Paper](https://doi.org/10.48550/arXiv.2608.11350)
- [156] Zetta ζ: An Efficient Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence [Paper](https://doi.org/10.48550/arXiv.2608.16590)
- [157] ENPIRE: Agentic Robot Policy Self-Improvement in the Real World [Paper](https://doi.org/10.48550/arXiv.2606.19980)

### Training data and feedback loops

- [17] AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents [Paper](https://doi.org/10.48550/arXiv.2401.12963) ★
- [158] WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning [Paper](https://doi.org/10.48550/arXiv.2411.02337)
- [159] DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning [Paper](https://doi.org/10.48550/arXiv.2406.11896)
- [160] Fleet-DAgger: Interactive Robot Fleet Learning with Scalable Human Supervision [Paper](https://proceedings.mlr.press/v205/hoque23a.html) ★
- [161] Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning [Paper](https://doi.org/10.1126/scirobotics.ads5033) ★
- [162] REBOOT: Reuse Data for Bootstrapping Efficient Real-World Dexterous Manipulation [Paper](https://proceedings.mlr.press/v229/hu23a.html)
- [163] Deep RL at Scale: Sorting Waste in Office Buildings with a Fleet of Mobile Manipulators [Paper](https://doi.org/10.15607/RSS.2023.XIX.022)
- [164] π*₀.₆: A VLA That Learns From Experience [Paper](https://doi.org/10.48550/arXiv.2511.14759) ★
- [165] Learning While Deploying: Fleet-Scale Reinforcement Learning for Generalist Robot Policies [Paper](https://doi.org/10.48550/arXiv.2605.00416)
- [166] Learning from Fleet Experience: A Collective Learning Paradigm for Robots [Paper](https://doi.org/10.48550/arXiv.2610.25736)
- [167] Co-Evolving Robot Orchestrators and Policies through Deployment [Paper](https://doi.org/10.48550/arXiv.2610.09228)
- [168] MimicGen: A Data Generation System for Scalable Robot Learning Using Human Demonstrations [Paper](https://proceedings.mlr.press/v229/mandlekar23a.html) ★
- [169] Reconciling Reality through Simulation: A Real-To-Sim-to-Real Approach for Robust Manipulation [Paper](https://doi.org/10.15607/RSS.2024.XX.015)
- [170] Worlds in One Demo: A Synthetic Data Engine for Learning Open-World Mobile Manipulation [Paper](https://doi.org/10.48550/arXiv.2607.13154)
- [171] SMART: Zero-Shot Sim-to-Real Articulated Object Manipulation via Large-Scale Synthetic Pretraining [Paper](https://doi.org/10.48550/arXiv.2610.07652)
- [172] Guava: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness [Paper](https://doi.org/10.48550/arXiv.2606.18363)
- [173] F4R: Failure-Driven Recognition, Reconstruction, Refinement, and Redeployment for Continual Robot Self-Improvement [Paper](https://doi.org/10.48550/arXiv.2609.35575)
- [174] EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation [Paper](https://doi.org/10.48550/arXiv.2609.38905)
- [175] ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills [Paper](https://doi.org/10.15607/RSS.2025.XXI.066)
- [184] OnEvoMemory: Evolving Memory through Online Robot Rollouts for Pretrained Robot Policies [Paper](https://doi.org/10.48550/arXiv.2608.08749)

## Evaluation benchmarks and protocols

Benchmarks and infrastructure for probing task completion, timing, recovery, and physical safety.

### Grounding, generalization, and simulation-to-real evaluation

- [26] RADAR: Benchmarking Vision-Language-Action Generalization via Real-World Dynamics, Spatial-Physical Intelligence, and Autonomous Evaluation [Paper](https://doi.org/10.48550/arXiv.2602.10980)
- [36] Embodied First Exam [Paper](https://doi.org/10.48550/arXiv.2611.12177)
- [40] Seeing Is Not Reaching: Instruction Shortcuts Override Visual Grounding in Vision-Language-Action Models [Paper](https://doi.org/10.48550/arXiv.2611.32206)
- [43] RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies [Paper](https://doi.org/10.48550/arXiv.2607.04434)
- [97] Demonstrating GPU Parallelized Robot Simulation and Rendering for Generalizable Embodied AI with ManiSkill3 [Paper](https://doi.org/10.15607/RSS.2025.XXI.021) ★
- [99] RoboColiseum: Co-evolution of Simulation, Evaluation, and Models [Paper](https://doi.org/10.48550/arXiv.2611.27042)
- [177] RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots [Paper](https://doi.org/10.48550/arXiv.2603.04356)
- [178] LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization [Paper](https://doi.org/10.48550/arXiv.2510.03827) ★
- [179] VLA-REPLICA: A Low-Cost, Reproducible Benchmark for Real-World Evaluation of Vision-Language-Action Models [Paper](https://doi.org/10.48550/arXiv.2605.20774) ★

### Interfaces, serving, and timing

- [39] CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation [Paper](https://doi.org/10.48550/arXiv.2603.22435) ★
- [41] VLALagBench: Understanding When and Why VLA Inference Latency Matters [Paper](https://doi.org/10.48550/arXiv.2611.03103)
- [77] Embodied Skill Bench: Benchmarking How Well Agents with Embodied Skills Perform on Physical Tasks [Paper](https://doi.org/10.48550/arXiv.2610.16238)
- [96] vla-eval: A Unified Evaluation Harness for Vision-Language-Action Models [Paper](https://doi.org/10.48550/arXiv.2603.13966)
- [98] RoboClock: A Unified Benchmark for Time-Aware Robotic Intelligence [Paper](https://doi.org/10.48550/arXiv.2611.32233) ★
- [180] LIBERO-Agent: Evaluating General-Purpose Agents for Direct Embodied Manipulation [Paper](https://doi.org/10.48550/arXiv.2609.39507)
- [181] EmbodiedLab: Beyond Manipulation, Benchmarking Embodied Agents That Act to Know [Paper](https://doi.org/10.48550/arXiv.2610.35385)

### Long-horizon coordination, recovery, and knowledge transfer

- [20] LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models [Paper](https://doi.org/10.48550/arXiv.2609.05178) ★
- [42] RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations [Paper](https://doi.org/10.48550/arXiv.2609.28952) ★
- [44] What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents [Paper](https://doi.org/10.48550/arXiv.2610.12561)
- [45] LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning [Paper](https://doi.org/10.52202/075280-1939) ★
- [120] PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-Agent Tasks [Paper](https://doi.org/10.48550/arXiv.2411.00081) ★
- [129] REBOOT: From Failure to Recovery: A Dataset and Benchmark for Precision Assembly [Paper](https://doi.org/10.48550/arXiv.2609.22591) ★
- [176] BEHAVIOR-1K: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation [Paper](https://proceedings.mlr.press/v205/li23a.html) ★
- [182] CoCoBench: A Cooperative Coordination Benchmark for Embodied Multi-Agent Task Planning [Paper](https://doi.org/10.48550/arXiv.2608.28266)

### Safety and governance

- [33] RT-Safe: Benchmarking Agent Safety in Real-Time Embodied Environment [Paper](https://doi.org/10.48550/arXiv.2610.09294)
- [34] Refuses in Chat, Complies with Arms: LLM Refusal Does Not Survive Robot Control [Paper](https://doi.org/10.48550/arXiv.2610.14043)
- [183] EmbodiedGovBench: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems [Paper](https://doi.org/10.48550/arXiv.2604.11174) ★
- [185] LEASH: Stay Safe in Agentic Robotics [Paper](https://doi.org/10.48550/arXiv.2611.14115)
- [186] SafeManip: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation [Paper](https://doi.org/10.48550/arXiv.2605.12386)
