# Where Thought Meets the World: A Review of Embodied Agent Harnesses

[Chapter-by-chapter guide](survey-guide.md) · [Benchmark comparison](#benchmark-comparison) · [中文概览](README.zh-CN.md)

---

## Overview

This survey examines the **embodied agent harness**, the runtime that connects model decisions to skills and physical control. It organizes the literature around **action grounding**, **continuous interaction**, and **experience transformation**, and reviews 19 evaluation efforts across task completion, recovery, experience use, efficiency, and safety.

![Embodied agent harness taxonomy and runtime loop](figure/embodied-harness-taxonomy.svg)

## Table of Contents

- [Selected Papers](#selected-papers)
  - [Foundations and analytical framework](#foundations-and-analytical-framework)
  - [Interaction interfaces and action grounding](#interaction-interfaces-and-action-grounding)
  - [Runtime orchestration and task continuity](#runtime-orchestration-and-task-continuity)
  - [Experience reuse and continual learning](#experience-reuse-and-continual-learning)
  - [Evaluation benchmarks and protocols](#evaluation-benchmarks-and-protocols)

---

## Selected Papers

[All Papers · 187 references](paper-list.md)

Click a title to expand its English and Chinese notes.

### Foundations and analytical framework

#### Three-tier architecture and model baselines

<details>
<summary>Envisioning Agentic Robotics: A New Era of Robotic Systems <a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>OpenVLA: An Open-Source Vision-Language-Action Model <a href="https://doi.org/10.48550/arXiv.2406.09246">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">OpenVLA is an open 7B vision-language-action model trained on robot demonstrations from Open X-Embodiment. It conditions on images and language instructions and predicts discretized robot actions, with downstream fine-tuning for new setups. It provides a model-level baseline for asking which functions are already captured by a learned action policy and which require explicit coordination, execution monitoring, or recovery around it.</td><td valign="top">OpenVLA 是一个开放的 70 亿参数视觉语言动作模型，利用 Open X-Embodiment 的机器人示范训练。它根据图像和语言指令预测离散化的机器人动作，并可面向新设置微调。作为模型层的对照，它有助于分析哪些能力已被动作策略学到，哪些仍要由外围运行时提供协调、执行监测或恢复。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <a href="https://doi.org/10.48550/arXiv.2307.15818">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">RT-2 treats robot actions as tokens and co-trains a vision-language model on robot trajectories and web-scale vision-language examples. It provides a reference point for what semantic transfer an end-to-end policy can inherit before a harness adds runtime verification or recovery.</td><td valign="top">RT-2 把机器人动作表示为 token，使用机器人轨迹和互联网视觉语言样本共同训练模型。它有助于区分端到端策略能够继承的语义迁移能力，以及外围运行时需要补足的验证与恢复能力。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Diffusion Policy: Visuomotor Policy Learning via Action Diffusion <a href="https://doi.org/10.1177/02783649241273668">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Diffusion Policy generates action sequences by denoising them under visual observations, then executes them over a receding horizon. It illustrates the policy-level end of the survey&#x27;s design space, where action generation and the runtime&#x27;s choice of when to refresh actions are distinct design decisions.</td><td valign="top">Diffusion Policy 在视觉观测的条件下用扩散去噪生成动作序列，并以滚动时域执行。它代表综述中的低层策略路线，便于区分模型如何生成动作与运行时何时刷新动作这两个设计问题。</td></tr>
</tbody>
</table>
</details>

### Interaction interfaces and action grounding

#### Action interfaces and execution contracts

<details>
<summary>Do As I Can, Not As I Say: Grounding Language in Robotic Affordances <a href="https://doi.org/10.48550/arXiv.2204.01691">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">SayCan grounds a language model’s proposed next steps in a fixed library of robot skills. It combines a language-model score for how useful each skill is to the task with a learned affordance score for whether that skill can succeed in the current state, then selects and executes a skill before scoring again. In the survey, this illustrates the difference between semantic relevance and physical feasibility at skill-selection time. Its coverage depends on the available skills and affordance estimates.</td><td valign="top">SayCan 将语言模型提出的下一步落到预定义技能库上。系统把每个技能对任务的语义相关性与其在当前状态下的成功可能性结合起来，选出一个技能执行，再为下一步重新评分。在综述里，它说明了为什么语义上合理的下一步还需要通过物理可行性判断。可执行范围取决于技能库和可供性估计。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Code as Policies: Language Model Programs for Embodied Control <a href="https://doi.org/10.1109/ICRA48891.2023.10160591">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Code as Policies asks a language model to produce executable robot policy code using available perception and control APIs. The generated program can compose API calls, perform geometric computations, use loops and conditionals, and define missing helper functions recursively. It illustrates how a program can serve as the handoff from task reasoning to execution. The available APIs and their semantics still determine what the generated policy can do.</td><td valign="top">Code as Policies 让语言模型调用已有的感知与控制 API，生成可执行的机器人策略代码。生成的程序可以组合调用、做几何计算、使用分支和循环，还可以递归补全缺失的辅助函数。它展示了程序如何成为任务推理与物理执行之间的接口。策略能执行什么，仍取决于底层 API 的能力与语义。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models <a href="https://doi.org/10.48550/arXiv.2307.05973">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">VoxPoser turns language such as “stay away from this object” into composable 3D value maps over the observed scene. A language model generates code that queries a vision-language model for relevant entities and constructs maps for goals and constraints. A model-based planner uses the resulting maps to choose motion. This is a useful case for studying spatial grounding because the planner consumes explicit geometric fields whose quality depends on the underlying perception.</td><td valign="top">VoxPoser 把“避开这个物体”之类的语言约束转换成场景中可组合的三维价值地图。语言模型生成代码，通过视觉语言模型定位相关实体，再构建目标与约束地图，供运动规划器选择轨迹。其价值在于把空间语义变成规划器可直接使用的几何表示，地图的质量因此也受感知准确度影响。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics <a href="https://doi.org/10.15607/RSS.2024.XX.091">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">OK-Robot assembles open-vocabulary object localization, mobile navigation, and grasping into a complete pick-and-drop pipeline for homes. A scene scan grounds a free-form object query, after which the robot approaches the object and invokes grasp and placement components. The real-home demonstrations make it a useful reference for evaluating how perception, navigation, and manipulation interfaces interact in a complete system.</td><td valign="top">OK-Robot 把开放词汇物体定位、移动导航和抓取整合成家居取放系统。系统先用场景扫描匹配用户用自然语言描述的目标，再驱动机器人靠近物体，调用抓取和放置组件。真机家居实验适合用来分析感知、导航和操作接口在完整任务里如何相互影响。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners <a href="https://doi.org/10.48550/arXiv.2307.01928">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Uses calibrated uncertainty to decide when a language-model planner can select an action and when it should ask a human to resolve ambiguity. It gives the action interface an explicit response to insufficient evidence. The result depends on calibration and the admissible actions exposed by the robot.</td><td valign="top">KnowNo 用经过校准的不确定性判断规划器何时可以选定动作，何时应请人消除歧义。动作接口由此得到一种处理证据不足的明确方式。系统效果取决于校准条件及机器人实际提供的候选动作。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation <a href="https://doi.org/10.48550/arXiv.2409.01652">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Represents spatial and temporal task requirements as relational constraints over keypoints. The system solves for motions under these constraints and can update plans as observations change. This exposes the interface between semantic goals and geometric constraints that a downstream optimizer can evaluate.</td><td valign="top">ReKep 将任务的空间与时间要求表示为关键点间的关系约束，让运动求解器在这些约束下生成轨迹，并能随观测变化更新规划。它展示了如何在语义任务目标和优化器可计算的几何条件之间建立接口。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>RIO: Flexible Real-Time Robot I/O for Cross-Embodiment Robot Learning <a href="https://doi.org/10.15607/RSS.2026.XXII.164">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Provides an interface for real-time robot I/O across different embodiments. This supports hardware integration and makes commonly used observation and actuation channels available through shared abstractions. It is a starting point for the survey&#x27;s broader question of which skill preconditions and outcome evidence can be standardized across robots.</td><td valign="top">RIO 提供面向不同机器人本体的实时输入输出接口，通过共同抽象接入常见的观测和执行通道。它为硬件集成提供基础，也引出综述讨论的进一步问题：哪些技能前提和结果证据可以在不同本体之间标准化？</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens <a href="https://doi.org/10.48550/arXiv.2610.01939">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">The survey discusses PyRUA-Lean as a persistent Python runtime that exposes robot primitives, perception tools, and visuomotor policies through callable interfaces. The model receives requested observations rather than a continuous dump of all available state. This case connects API design, observation bandwidth, and inference cost in a robot-use agent.</td><td valign="top">综述以 PyRUA-Lean 为例说明持久 Python 运行时如何把机器人动作原语、感知工具和视觉动作策略封装成可调用接口，并按需返回观测。这个案例把 API 粒度、观测带宽与 robot-use agent 的推理成本联系起来。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>SkiROS2: A Skill-Based Robot Control Platform for ROS <a href="https://doi.org/10.1109/IROS55552.2023.10342216">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">SkiROS2 represents robot skills with explicit interfaces and conditions that support composition. The survey uses it to explain how declaring applicability and expected effects helps a runtime choose skills and check a handoff.</td><td valign="top">SkiROS2 通过带明确接口和条件的技能表示支持机器人技能组合。综述借此说明，声明技能的适用前提与预期效果，有助于运行时选取技能并核查技能交接条件。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World <a href="https://doi.org/10.48550/arXiv.2610.23479">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">HexaShell is discussed as a code-execution harness for robot agents across simulation and hardware. It constrains the callable surface to a compact set of perception and motion operations. The survey uses it to illustrate how API scope shapes the expressiveness and verification burden of generated robot code.</td><td valign="top">HexaShell 是面向仿真和真机的机器人代码执行 Harness，将可调用接口收敛为紧凑的感知与运动工具集。综述借此讨论 API 暴露范围如何影响生成代码的表达能力与验证成本。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>InteractVLA: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation <a href="https://doi.org/10.48550/arXiv.2611.22584">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">InteractVLA wraps a VLA policy in a two-way geometric interface. High-level components can steer the policy with end-effector guidance and receive reprojected action chunks to inspect spatial errors. It illustrates a middle ground between treating a policy as an opaque skill and asking a high-level model to emit every control target.</td><td valign="top">InteractVLA 将 VLA 封装为双向几何接口：高层模块可以下发末端执行器引导，并通过重投影后的动作块检查空间偏差。它介于把 VLA 当黑盒技能调用和让高层模型直接输出低层控制目标之间。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Democratizing Robot-Use Agents: A Unified Harness with Open Models <a href="https://doi.org/10.48550/arXiv.2611.01560">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">The survey presents uni-robot-agent as an example of bringing heterogeneous robot capabilities under a common calling interface. Standardized parameter types, coordinate conventions, and feedback make substitution easier. The system still needs a way to express when a capability is physically applicable.</td><td valign="top">综述将 uni-robot-agent 作为统一异构机器人能力调用方式的案例。规范参数类型、坐标约定与反馈格式可以降低更换组件的成本；能力在什么物理条件下可用，仍需要接口显式描述。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents <a href="https://doi.org/10.48550/arXiv.2611.34778">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">This study examines harness design for robot-use agents. The survey places it alongside controlled comparisons of action abstraction, exposed APIs, and execution protocols, treating these interface choices as variables to report alongside the foundation model.</td><td valign="top">这项研究系统考察 robot-use agent 的 Harness 设计。综述把它与动作抽象层级、开放 API 和执行协议的对照研究放在一起，强调比较系统时应与基础模型一起报告这些接口变量。</td></tr>
</tbody>
</table>
</details>

#### Perception and observation contracts

<details>
<summary>ConceptGraphs: Open-Vocabulary 3D Scene Graphs for Perception and Planning <a href="https://doi.org/10.48550/arXiv.2309.16650">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">ConceptGraphs builds an object-centric 3D map from posed RGB-D frames. It segments candidate objects, associates their semantic features and 3D observations across views, and represents the objects and relationships as a graph. In the survey, it is an example of an observation representation that lets planning query named objects and spatial relations. A runtime using the graph must still decide when changes in the scene require refreshed observations.</td><td valign="top">ConceptGraphs 从带位姿的 RGB-D 帧构建以物体为中心的三维地图。系统分割候选物体，将不同视角中的三维观测与语义特征关联，再用图表示物体及其关系。对 Harness 而言，这类观测接口让规划器可以查询物体和空间关系。场景发生变化后何时需要刷新观测，仍由运行时决定。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>ConceptFusion: Open-set Multimodal 3D Mapping <a href="https://doi.org/10.15607/RSS.2023.XIX.066">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">ConceptFusion fuses open-set multimodal features into a 3D map so downstream modules can query a scene using semantic cues. It illustrates how a persistent representation can support richer observation queries than exposing individual camera frames alone.</td><td valign="top">ConceptFusion 把开放集多模态特征融合进三维地图，使下游模块能够按语义线索查询场景。它说明持久空间表征可以提供比逐帧图像更丰富的观测接口。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation <a href="https://doi.org/10.48550/arXiv.2611.29377">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Contact Harness is discussed in the setting of contact-rich manipulation, where visual evidence alone can miss important interaction state. It motivates exposing contact-relevant observations and adapting an action while it is in progress.</td><td valign="top">Contact Harness 面向富接触操作，视觉观测可能无法充分反映当前交互状态。这个案例说明为何需要向运行时暴露与接触有关的证据，并根据执行中的反馈调整动作。</td></tr>
</tbody>
</table>
</details>

### Runtime orchestration and task continuity

#### State and context organization

<details>
<summary>REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction <a href="https://doi.org/10.48550/arXiv.2306.15724">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">REFLECT compresses multimodal execution logs into hierarchical event summaries and uses them to support language-model failure diagnosis. The summaries provide a record of the sequence leading up to a failure, which can inform a corrected plan. It is a useful example of structured runtime history and causal diagnosis, with the quality of diagnosis tied to what evidence survives the summarization.</td><td valign="top">REFLECT 把多模态执行记录压缩为分层事件摘要，并交给语言模型分析失败原因。摘要保留失败前发生的事件顺序，让规划器据此生成纠正方案。它展示了如何用结构化运行历史支持诊断，而诊断质量取决于摘要是否保留了关键证据。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Behavior Trees in Robotics and AI: An Introduction <a href="https://doi.org/10.48550/arXiv.1709.00084">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Behavior trees express tasks as hierarchies of nodes that report running, success, or failure. Sequence nodes encode dependencies, while fallback nodes select alternatives when a branch fails. The formalism gives the survey a reference point for explicit recovery and reactive coordination. In robotics deployments, condition nodes still need reliable observation and action interfaces.</td><td valign="top">行为树用层级节点表达任务，各节点报告运行中、成功或失败。顺序节点编码依赖关系，回退节点在分支失败时选择替代路径。这一形式化方法为综述讨论显式恢复与反应式编排提供了参照。机器人系统中的条件节点仍需要可靠的观测与动作接口。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>ContextFlow: Hierarchical Task-State Alignment for Long-Horizon Embodied Agents <a href="https://doi.org/10.48550/arXiv.2605.19314">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">ContextFlow organizes long-horizon execution around hierarchical task state and aligns context with the active stage. The survey uses it to motivate giving the planner state that reflects current dependencies and progress, with recent evidence taking precedence when earlier context becomes stale.</td><td valign="top">ContextFlow 围绕层级任务状态组织长时程执行，并让上下文与当前任务阶段对齐。综述借此说明，提供给规划器的状态应该反映当前依赖与进展，旧上下文失效时应更新对应证据。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>HELM: Harness-Enhanced Long-horizon Memory for Vision-Language-Action Manipulation <a href="https://doi.org/10.48550/arXiv.2604.18791">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">HELM studies memory augmentation around a VLA for long-horizon manipulation. It exemplifies keeping task-relevant history available to execution across subgoals, raising an evaluation question about what the agent recalls and whether the memory still matches the observed physical state.</td><td valign="top">HELM 研究在 VLA 外围加入记忆以支持长时程机器人操作。它展示了如何跨子目标保留与任务相关的历史，也引出评测问题：模型记住了什么，以及这段记忆是否仍符合观察到的物理状态。</td></tr>
</tbody>
</table>
</details>

#### Scheduling and skill handoffs

<details>
<summary>Real-Time Execution of Action Chunking Flow Policies <a href="https://doi.org/10.52202/085713-1122">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Addresses asynchronous execution by preparing future action chunks while the robot is still following the current one. It conditions generation on actions already committed, which helps connect overlapping chunks. It makes the action transition itself a design variable in continuous execution.</td><td valign="top">这项工作在机器人执行当前动作块时并行推理下一块，并以已经承诺执行的部分约束新块生成，从而处理相邻动作块的衔接。它把动作交接纳入实时执行设计，为比较模型时延之外的调度因素提供了一个实例。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Don&#x27;t Drop the BATON: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory <a href="https://doi.org/10.48550/arXiv.2608.16889">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Studies physical handoffs between consecutive manipulation skills. It checks whether the scene left by one skill is ready for the next and adjusts that state when necessary. This makes the transition between skills an explicit condition that can be observed and checked.</td><td valign="top">BATON 研究连续操作技能之间的物理交接。它检查前一个技能留下的场景能否满足下一个技能的前提，并在必要时先调整现场状态。这样便可以单独观察、检查技能切换是否具备条件。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>RoboHarness: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning <a href="https://doi.org/10.48550/arXiv.2607.18060">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Uses descriptions of policy applicability and prior execution experience to select and coordinate heterogeneous robot policies. Its contribution is an orchestration approach for matching a skill to the current conditions and managing handoffs. It is a useful case for comparing interface compatibility with the actual conditions under which policies can substitute for one another.</td><td valign="top">RoboHarness 利用策略适用条件和历史执行记录，选择并协调不同的机器人策略。它讨论了如何让技能选择适应现场条件，以及如何安排技能之间的交接。它适合用来分析接口相同的两个策略在什么条件下才真的可以互换。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference <a href="https://doi.org/10.48550/arXiv.2512.01031">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">VLASH approaches real-time execution through future-state-aware asynchronous inference. The next prediction is prepared while the robot moves and is conditioned on where it expects the robot to be when that prediction takes effect. The survey uses it to explain why reducing inference delay and selecting a valid state for handoff are separate concerns.</td><td valign="top">VLASH 使用面向未来状态的异步推理。在机器人运动时提前准备下一段动作，并考虑新动作开始时的预期机器人状态。综述用它说明，加快推理与确保动作交接时的状态有效是两个不同的问题。</td></tr>
</tbody>
</table>
</details>

#### Monitoring, verification, and recovery

<details>
<summary>Inner Monologue: Embodied Reasoning through Planning with Language Models <a href="https://doi.org/10.48550/arXiv.2207.05608">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Inner Monologue feeds textual descriptions of the current scene and action outcomes back into a language-model planner. Its feedback can include scene descriptions, success detection, and human responses, allowing the next decision to depend on what actually happened. It illustrates how an observation or success detector becomes useful for task continuity when its output reaches the planner at the right point in the loop.</td><td valign="top">Inner Monologue 把场景描述与动作结果以文本形式反馈给语言模型规划器。反馈可以来自场景描述、成功检测器或人类回应，让下一步决策依据实际发生的情况。它说明了检测结果如何通过运行闭环改变后续规划，避免计划脱离已变化的场景。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Vision-Language Models as Success Detectors <a href="https://doi.org/10.48550/arXiv.2303.07280">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Studies whether vision-language models can decide if visual evidence satisfies a task instruction. For a harness, such a detector can provide an outcome signal for advancing, retrying, or asking for another observation. Its usefulness depends on whether the physical condition is visible and whether the detector is reliable in that setting.</td><td valign="top">这项工作研究视觉语言模型能否依据图像判断任务指令是否已满足。对 Harness 而言，这类检测器能为推进任务、重试或追加观测提供结果信号。它是否有效取决于目标物理条件能否被看到，以及检测器在对应场景中是否可靠。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection <a href="https://doi.org/10.1109/CVPR52734.2025.00649">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Code-as-Monitor turns task constraints into executable visual checks that inspect objects or robot parts in the observed scene. The checks can detect violations during execution or verify required states around action boundaries. The work illustrates the role of explicit monitors alongside a planner and points to a practical question for the harness: how often can a constraint be checked, and what evidence is sufficient to act?</td><td valign="top">Code-as-Monitor 将任务约束转成可以执行的视觉检查，用于判断场景中的物体或机器人部件是否满足条件。这些检查既能在执行中发现违规，也能在动作切换前后确认必要状态。它展示了规划器之外显式监测器的作用，并引出 Harness 的实际设计问题：多久检查一次，以及什么证据足以触发干预？</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Real-Time Anomaly Detection and Reactive Planning with Large Language Models <a href="https://doi.org/10.15607/RSS.2024.XX.114">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Real-Time Anomaly Detection and Reactive Planning pairs fast anomaly detection from foundation-model embeddings with slower language-model reasoning about unusual observations. A model predictive controller maintains candidate recovery trajectories that help the robot respond while deliberation runs. It illustrates why anomaly detection, diagnosis, and physical reaction may need to operate at different rates.</td><td valign="top">这项工作用基础模型嵌入做快速异常检测，并用较慢的语言模型推理判断异常观测是否需要处理。模型预测控制器维护候选恢复轨迹，使机器人能在高层推理期间及时响应。它展示了异常检测、诊断和物理响应为什么需要以不同频率运行。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>SOTER: A Runtime Assurance Framework for Programming Safe Robotics Systems <a href="https://doi.org/10.1109/DSN.2019.00027">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">SOTER provides a compositional runtime-assurance framework for robotics software. A runtime monitor coordinates an advanced controller and a safety controller so the latter can take over when safety conditions require it. The design illustrates how a system can delegate high-performance behavior while retaining an independent mechanism for enforcing specified controller-level safety conditions.</td><td valign="top">SOTER 提供可组合的机器人软件运行时保障框架。监测器协调高性能控制器和安全控制器，在安全条件要求介入时切换到后者。它展示了系统如何在允许复杂控制策略运行的同时，保留一套独立机制来保障指定的底层安全条件。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>RoboBRIDGE: A Modular Framework for Bridging Policies to Robust Real-World Robotic Agents <a href="https://doi.org/10.48550/arXiv.2607.27881">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">RoboBRIDGE is presented as a modular framework that integrates learned policies into real-world agent systems. The survey locates it near feedback and monitoring mechanisms that help an agent decide whether to continue, revise, or verify execution after invoking a policy.</td><td valign="top">RoboBRIDGE 是把学习型策略接入真机智能体的模块化框架。综述将它放在执行反馈与监测机制的脉络下，讨论策略调用后如何决定继续、修正或核验执行。</td></tr>
</tbody>
</table>
</details>

### Experience reuse and continual learning

#### Experience representation and retrieval

<details>
<summary>Continual Learning for Robotics: Definition, Framework, Learning Strategies, Opportunities and Challenges <a href="https://doi.org/10.1016/j.inffus.2019.12.004">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Continual Learning for Robotics surveys how robotic systems can acquire new capabilities over time while retaining previously learned ones. It discusses robotics-specific constraints and organizes concepts, techniques, and evaluation questions around this goal. It gives the harness survey a starting point for distinguishing immediate recovery, cross-task reuse, and longer-term learning with retention.</td><td valign="top">这篇持续学习综述梳理机器人如何在不断获得新能力的同时保留既有技能，并讨论机器人特有的约束、方法与评测问题。它为具身 Harness 综述提供术语和研究背景，有助于区分当次失败恢复、跨任务经验复用，以及需要评估旧能力保持情况的长期学习。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections <a href="https://doi.org/10.1109/ICRA57147.2024.10610455">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">DROC takes online language corrections about a plan or a skill, responds during execution, and distills reusable knowledge from the feedback. It retrieves past corrections using task semantics and visual similarity, then adapts a plan or skill to the current scene. Its experiments examine transfer to new objects and configurations and show how human corrections can become cross-episode memory.</td><td valign="top">DROC 接收针对计划或技能的在线语言纠正，在当前执行中作出调整，并从纠正中提炼可复用知识。它依据任务语义和视觉相似度检索历史反馈，再为当前场景调整计划或技能。论文考察了向新物体与新布局的迁移，展示了人工干预如何转化为跨任务记忆。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>MessyMem: Learning-from-Doing Memory for Mobile Manipulation <a href="https://doi.org/10.48550/arXiv.2609.15976">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">MessyMem examines memory built from the agent&#x27;s own mobile manipulation experience. It offers a case for indexing prior outcomes for later use and deciding whether a past episode is relevant to an altered scene or a new task.</td><td valign="top">MessyMem 探索从移动操作智能体自身的任务经历中构建记忆。它提供了一个研究实例：如何索引过去的运行结果，以及如何判断某段经验对于变化后的场景或新任务仍然有用。</td></tr>
</tbody>
</table>
</details>

#### Harness adaptation and capability evolution

<details>
<summary>Lifelong Robot Library Learning: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models <a href="https://doi.org/10.48550/arXiv.2406.18746">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Lifelong Robot Library Learning constructs reusable, composable robot skills with the help of language models. In the survey&#x27;s taxonomy it illustrates change at the skill-library level. Evaluation should check whether a new skill transfers and composes with earlier capabilities.</td><td valign="top">Lifelong Robot Library Learning 借助语言模型构建可以组合、复用的机器人技能。它对应综述中技能库层面的能力演化，评测应同时考察新技能能否迁移，以及能否与已有能力组合。</td></tr>
</tbody>
</table>
</details>

#### Training data and feedback loops

<details>
<summary>Fleet-DAgger: Interactive Robot Fleet Learning with Scalable Human Supervision <a href="https://proceedings.mlr.press/v205/hoque23a.html">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Fleet-DAgger studies interactive imitation learning when multiple robots share a limited pool of human supervisors. The system prioritizes requests for intervention and collects corrective demonstrations while policies are deployed. It is relevant to experience transformation because supervision allocation shapes both which failures get resolved and which corrective data the next training round receives.</td><td valign="top">Fleet-DAgger 研究多台机器人共享有限人类监督资源时的交互式模仿学习。系统为需要干预的请求分配优先级，并在策略运行中采集纠正示范。它说明了监督资源如何分配既影响哪些失败能得到处理，也决定下一轮训练能获得哪些纠正数据。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents <a href="https://doi.org/10.48550/arXiv.2401.12963">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">AutoRT uses foundation models for scene understanding and task proposal and coordinates a fleet of robots that execute tasks and collect interaction data. Task selection and execution are bounded by safety measures, so data collection depends on live scenes and the robots’ available capabilities. The survey treats it as a data-collection example: the stronger claim of a closed data flywheel requires redeployment to shape subsequent data collection.</td><td valign="top">AutoRT 用基础模型理解场景、提出可收集数据的任务，并协调多台机器人执行和记录交互。任务选择与执行受到安全措施约束，采集内容因此取决于现场条件与机器人能力。综述将它作为数据采集的例子；要验证闭合的数据飞轮，还需观察重新部署的模型如何影响下一轮数据采集。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>MimicGen: A Data Generation System for Scalable Robot Learning Using Human Demonstrations <a href="https://proceedings.mlr.press/v229/mandlekar23a.html">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">MimicGen segments human demonstrations into object-centric subtasks, transforms trajectory segments to new object poses, and executes the adapted sequence in simulation. Successful generated episodes become additional imitation-learning data. The method shows how a small set of demonstrations can be reused across changed configurations when their subtask structure and object correspondences are available.</td><td valign="top">MimicGen 将人工示范拆成以物体为参照的子任务，把轨迹片段变换到新的物体位姿，再在仿真中执行组合后的序列。成功生成的轨迹用于扩充模仿学习数据。它展示了在能够识别子任务结构和物体对应关系时，如何把少量示范复用到不同配置。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning <a href="https://doi.org/10.1126/scirobotics.ads5033">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Uses human interventions during robot execution to supply corrective actions for policy learning. A human can rescue a run and provide a correction that is useful to train the next policy. In the survey, this is a concrete link between immediate recovery and the collection of on-policy supervision.</td><td valign="top">HIL-SERL 在真机执行过程中允许人员临时接管，既可以把机器人带出失败状态，也能提供纠正动作供策略学习。它在综述里连接了两类常被分别讨论的能力：当次恢复与在线收集策略改进所需的监督。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>π*₀.₆: A VLA That Learns From Experience <a href="https://doi.org/10.48550/arXiv.2511.14759">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Uses robot experience, including outcome feedback and corrections, to improve a vision-language-action model after deployment. The case highlights the role of the harness in recording what happened and collecting useful training signals. A multi-round evaluation should report how redeployment changes subsequent data collection and failures.</td><td valign="top">π*0.6 利用真机运行经验，包括结果反馈和纠正，继续改进视觉语言动作模型。这个案例说明运行时要负责记录发生了什么，以及哪些反馈可以作为训练信号。多轮评测还需要报告重新部署怎样改变后续采集内容和失败分布。</td></tr>
</tbody>
</table>
</details>

### Evaluation benchmarks and protocols

#### Grounding, simulation, and real-robot evaluation

<details>
<summary>Demonstrating GPU Parallelized Robot Simulation and Rendering for Generalizable Embodied AI with ManiSkill3 <a href="https://doi.org/10.15607/RSS.2025.XXI.021">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">ManiSkill3 provides GPU-parallel simulation and rendering, manipulation tasks, and baselines for reinforcement and imitation learning. Running many environments enables controlled comparisons under varied task and scene conditions. For harness research, it provides a substrate for repeatable experiments. Timing and real-hardware fidelity depend on how the simulator and the evaluation protocol are configured.</td><td valign="top">ManiSkill3 提供 GPU 并行仿真与渲染、机器人操作任务，以及强化学习和模仿学习基线。大量并行环境便于在不同任务与场景条件下做受控对比。对 Harness 研究来说，它提供了可重复实验的基础设施，时序与真机保真度则取决于仿真配置和评测协议。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization <a href="https://doi.org/10.48550/arXiv.2510.03827">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">LIBERO-PRO makes VLA evaluation more demanding by varying conditions in the original LIBERO tasks, including objects and initial states. The perturbations test whether performance transfers when familiar task cues change. It is useful for robustness comparisons when the changed conditions and the action interface are explicitly reported.</td><td valign="top">LIBERO-PRO 在 LIBERO 原有任务上改变物体、初始状态等条件，检验 VLA 在熟悉线索发生变化时能否保持表现。它适合做鲁棒性对比，报告结果时应写清具体改变了哪些条件，并交代用于执行的动作接口。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>VLA-REPLICA: A Low-Cost, Reproducible Benchmark for Real-World Evaluation of Vision-Language-Action Models <a href="https://doi.org/10.48550/arXiv.2605.20774">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Defines a lower-cost reproducible real-robot evaluation setup for vision-language-action models. It gives researchers a physical counterpart to simulation-only comparisons and helps make hardware and task conditions explicit. It primarily evaluates coupled policies, so independently attributing effects to an added planner requires a controlled comparison.</td><td valign="top">VLA-REPLICA 为 VLA 模型提供低成本、可复现的真机评测设置，让仿真比较有物理实验作为补充，并使硬件与任务条件更容易复核。它主要评测耦合策略；若要归因额外规划器带来的影响，需要另行设置受控对照。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <a href="https://doi.org/10.48550/arXiv.2603.22435">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">CaP-X evaluates coding agents for robot manipulation across different execution engines and action interfaces. The survey uses it as an example of an agent-native benchmark that can vary interface granularities while retaining a comparable task setup.</td><td valign="top">CaP-X 在不同执行引擎和动作接口下评测面向机器人操作的代码智能体。综述将它视为面向 Agent 的评测实例，可在可比任务设置中改变接口粒度，以观察执行差异。</td></tr>
</tbody>
</table>
</details>

#### Long-horizon execution, recovery, and transfer

<details>
<summary>BEHAVIOR-1K: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation <a href="https://proceedings.mlr.press/v205/li23a.html">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">BEHAVIOR-1K defines 1,000 everyday household activities in simulation and represents desired outcomes with explicit goal conditions. Those conditions let evaluators inspect intermediate progress in addition to end-to-end completion. The benchmark helps test long-horizon physical tasks, while serving as a reminder that partial-progress scores depend on how predicates and initial conditions are counted.</td><td valign="top">BEHAVIOR-1K 在仿真中定义了 1,000 项日常家居活动，并用明确的目标条件刻画所需结果。评测既可以统计完整任务是否完成，也可以检查中间达成了哪些条件。它适合考察长时程任务，但解释部分进度得分时要看条件如何计数、初始场景已满足的条件是否被计入。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-Agent Tasks <a href="https://doi.org/10.48550/arXiv.2411.00081">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">PARTNR uses simulated household tasks to test planning and reasoning in human–robot collaboration. Tasks can require division of labor, sequencing, and coordination over shared scene state. It is most relevant to continuity at the task-planning level, where evaluation can distinguish coordination and progress from lower-level physical recovery.</td><td valign="top">PARTNR 用仿真家居任务评测人机协作中的规划与推理能力。任务可能要求分工、安排操作顺序，以及依据共享场景状态协同。它主要对应任务规划层的连续交互，能考察协作与任务进展；低层物理故障恢复需要结合其他设置评估。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning <a href="https://doi.org/10.52202/075280-1939">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">LIBERO evaluates knowledge transfer and continual learning in robot manipulation using suites that vary spatial layouts, objects, goals, and task combinations. It supports comparisons of how policy architecture, pretraining, or task order affects transfer and retention. Its role in the survey is to anchor cross-task learning evaluations, with additional instrumentation needed to measure runtime retrieval or recovery directly.</td><td valign="top">LIBERO 用一组改变空间布局、物体、目标及任务组合的机器人操作套件来评估知识迁移与持续学习。研究者可以比较策略架构、预训练或任务顺序对迁移和能力保持的影响。在综述中，它为跨任务学习提供基准；如果要直接测量运行时检索或恢复能力，还需要额外记录和实验设计。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models <a href="https://doi.org/10.48550/arXiv.2609.05178">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">LIBERO-RECOVER tests whether manipulation policies can resume progress from failure states in LIBERO rather than only reporting performance from nominal starts. It structures recovery scenarios by difficulty and makes recovery a measurable outcome in its own right. The survey uses it to distinguish recovery execution from the broader runtime loop that must first detect and diagnose a failure.</td><td valign="top">LIBERO-RECOVER 从 LIBERO 操作任务中的失败状态出发，测试策略能否恢复进展，并按难度组织恢复场景。它把恢复能力单独作为指标，补足标准起点成功率所遗漏的信息。综述也据此区分了从已知失败状态开始恢复，与运行时自行检测、诊断并执行恢复的完整闭环。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>RoboClock: A Unified Benchmark for Time-Aware Robotic Intelligence <a href="https://doi.org/10.48550/arXiv.2611.32233">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">Studies robotic intelligence under time-aware evaluation rather than treating model deliberation as free time. Its framing is useful for measuring how inference delay and changing observations affect behavior when the environment continues to evolve. Timing settings should accompany success rates so results can be interpreted across runtimes.</td><td valign="top">RoboClock 将时间纳入机器人评测，考察环境持续变化时推理延迟与观测变化如何影响执行。它适合用于比较实时运行机制。报告成功率时应写明时钟设置，否则难以判断运行时差异究竟来自模型还是评测条件。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations <a href="https://doi.org/10.48550/arXiv.2609.28952">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">RoboRecover evaluates recovery under execution deviations in simulated manipulation. This separates nominal competence from the ability to continue after a disturbance. The starting deviation and recovery budget are important when comparing policies or surrounding runtimes.</td><td valign="top">RoboRecover 在仿真操作中引入执行偏差，检验策略受到扰动后能否恢复。这将标准起点下的任务能力与偏离正常轨迹后的继续执行能力分开。比较策略或运行时时，应说明偏差类型和恢复预算。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>REBOOT: From Failure to Recovery: A Dataset and Benchmark for Precision Assembly <a href="https://doi.org/10.48550/arXiv.2609.22591">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">The precision-assembly REBOOT benchmark evaluates failure and recovery on real hardware and reports phase-level outcomes. Its physical contact setting complements simulation-based recovery benchmarks and can reveal whether a corrective action recovers one phase without preserving the conditions needed downstream.</td><td valign="top">精密装配方向的 REBOOT 基准在真机上评测失败和恢复，并报告不同阶段的结果。它补充了仿真恢复评测，尤其适合观察纠正动作是否只救回当前阶段，却没有恢复下游步骤所需的物理条件。</td></tr>
</tbody>
</table>
</details>

<details>
<summary>EmbodiedGovBench: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems <a href="https://doi.org/10.48550/arXiv.2604.11174">[Paper]</a></summary>
<table>
<thead>
<tr><th align="center">English Note</th><th align="center">Chinese Note</th></tr>
</thead>
<tbody>
<tr><td valign="top">EmbodiedGovBench evaluates governance, recovery, and upgrade safety for embodied agents, including single-agent and fleet scenarios. The survey uses it to highlight permission and intervention semantics. Interpretation should account for which parts of the physical execution stack the environment abstracts.</td><td valign="top">EmbodiedGovBench 评估具身智能体的运行治理、恢复与升级安全，覆盖单体和集群场景。综述用它讨论权限与干预语义，解读结果时需要考虑评测环境抽象掉了哪些物理执行环节。</td></tr>
</tbody>
</table>
</details>

## Benchmark comparison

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
