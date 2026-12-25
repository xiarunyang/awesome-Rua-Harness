<a name="top"></a>

<h1 align="center">
  <img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/cover.svg" width="100%" alt="Where Thought Meets the World: Anatomy of Embodied Agent Harnesses">
</h1>

<p align="center">
  <a href="Embodied-Agent-Harnesses.pdf"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/fee02d383897ca50ec1f2ad0ece8698c4def928a/figure/paper-link.svg" alt="Paper PDF"></a> &nbsp;
  <a href="https://arxiv.org/pdf/2612.33998"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/fee02d383897ca50ec1f2ad0ece8698c4def928a/figure/arxiv-link.svg" alt="arXiv 2612.33998"></a> &nbsp;
  <a href="https://huggingface.co/papers/2612.33998"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/fee02d383897ca50ec1f2ad0ece8698c4def928a/figure/huggingface-link.svg" alt="Hugging Face Paper"></a>
</p>

<p align="center">
  Runyang&nbsp;Xia<sup>1,5,12,*</sup>,
  Ziyi&nbsp;Zhang<sup>2,3,12,*</sup>,
  Zihan&nbsp;Zhang<sup>6</sup>,
  Linan&nbsp;Yue<sup>1,5,†</sup>,
  Huirui&nbsp;Xu<sup>2</sup>,
  Can&nbsp;Xie<sup>2,4</sup>,
  Yizhi&nbsp;Wang<sup>1,5</sup>,
  Yichen&nbsp;Xiao<sup>1,5</sup>,
  Weibo&nbsp;Gao<sup>8</sup>,
  Qisheng&nbsp;Su<sup>7,12</sup>,
  Dongnan&nbsp;Gui<sup>7,12</sup>,
  Zubin&nbsp;Zheng<sup>12</sup>,
  Chenlong&nbsp;Yin<sup>12</sup>,
  Shijie&nbsp;Lian<sup>9,12</sup>,
  Bin&nbsp;Yu<sup>9,12</sup>,
  Yao&nbsp;Zhang<sup>9,12</sup>,
  Haishan&nbsp;Liu<sup>9,12</sup>,
  Junli&nbsp;Ren<sup>11</sup>,
  Shuo&nbsp;Tao<sup>12</sup>,
  Yun&nbsp;Lin<sup>12</sup>,
  Qiuzhi&nbsp;Liu<sup>12</sup>,
  Kai&nbsp;Hu<sup>12</sup>,
  Zhirui&nbsp;Zhang<sup>12</sup>,
  Shimin&nbsp;Di<sup>1,5</sup>,
  Lei&nbsp;Feng<sup>1,5</sup>,
  Dengbao&nbsp;Wang<sup>1,5</sup>,
  Jingdong&nbsp;Wang<sup>9,10</sup>,
  Kai&nbsp;Chen<sup>9,10,12</sup>,<br>
  Yichao&nbsp;Du<sup>12,†</sup>,
  Shuo&nbsp;Ren<sup>2,†</sup>,
  Jiajun&nbsp;Zhang<sup>2,4,†</sup>,
  Min-Ling&nbsp;Zhang<sup>1,5,†</sup>
</p>

<p align="center">
  <sup>1</sup>School of Computer Science and Engineering, Southeast University<br>
  <sup>2</sup>Institute of Automation, Chinese Academy of Sciences<br>
  <sup>3</sup>School of Advanced Interdisciplinary Sciences, University of Chinese Academy of Sciences<br>
  <sup>4</sup>School of Artificial Intelligence, University of Chinese Academy of Sciences<br>
  <sup>5</sup>Key Laboratory of Computer Network and Information Integration (Southeast University), Ministry of Education<br>
  <sup>6</sup>School of Information and Software Engineering, University of Electronic Science and Technology of China<br>
  <sup>7</sup>University of Science and Technology of China &nbsp; · &nbsp; <sup>8</sup>The Hong Kong Polytechnic University<br>
  <sup>9</sup>Zhongguancun Academy &nbsp; · &nbsp; <sup>10</sup>Zhongguancun Institute of Artificial Intelligence<br>
  <sup>11</sup>HKU &nbsp; · &nbsp; <sup>12</sup>DeepCybo
</p>

<p align="center">
  <sup>*</sup> Equal contribution &nbsp; · &nbsp; <sup>†</sup> Corresponding authors
</p>

---

<p align="center">
  <strong>
    <a href="survey-guide.md">Chapter&nbsp;Guide</a> &nbsp; · &nbsp;
    <a href="README.zh-CN.md">Chinese&nbsp;Guide</a> &nbsp; · &nbsp;
    <a href="paper-list.md">All&nbsp;Papers</a> &nbsp; · &nbsp;
    <a href="evaluation.md">Benchmarks</a> &nbsp; · &nbsp;
    <a href="#citation">Cite</a>
  </strong>
</p>

<a name="sec-1"></a>
<a name="overview"></a>

## §1 &nbsp; Introduction

> **An embodied agent harness is the runtime system that connects a foundation model’s decisions to physical execution.**

Foundation models can interpret instructions, reason about a scene and generate robot actions. A deployed robot, however, can observe only part of its surroundings. The scene may change while the model reasons, and some actions are difficult to reverse. Even with the same model, the way a system handles these conditions can affect what the robot achieves.

We study the harness as a system in its own right, bringing together runtime mechanisms often described separately in the robotics literature. We examine how the harness grounds decisions in feasible actions, sustains progress as conditions change and turns experience into improvements across tasks. These three challenges guide our review of how embodied systems are evaluated and what dependable long-term deployment requires.

<p align="center">
  <a href="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/fig01-overview.png"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/fig01-overview.png" width="100%" alt="Observations and execution feedback return from the robot to the harness. The mug example links action grounding, continuous interaction and experience transformation to the next task."></a>
</p>

**Fig. 1 · The embodied agent harness.** Context construction, capability dispatch and state updates connect task reasoning to physical control. The placement sequence illustrates how the robot grounds a decision, adapts as the scene changes and carries evidence into a later attempt.

<details>
<summary>References cited in the introduction</summary>

<details>
<summary><code>2016</code> &nbsp;[1] Springer Handbook of Robotics &nbsp;<a href="https://doi.org/10.1007/978-3-319-32552-1">[Book]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">A robotics handbook spanning mechanics, sensing, control, planning, and applications. It supplies the classical vocabulary behind the harness’s physical interfaces.</td><td valign="top">机器人学手册，覆盖机构、感知、控制、规划及应用，为理解 Harness 的物理接口提供基础术语。</td></tr>
</table>
</details>

<details>
<summary><code>2005</code> &nbsp;[2] Probabilistic Robotics &nbsp;<a href="https://mitpress.mit.edu/9780262201629/probabilistic-robotics/">[Book]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Develops probabilistic methods for localization, mapping, and decision-making under uncertainty. Belief-state estimation provides a reference for runtime state that must be updated from noisy observations.</td><td valign="top">系统介绍不确定条件下的定位、建图和决策。其信念状态估计可作为从噪声观测更新运行状态的参照。</td></tr>
</table>
</details>

<details>
<summary><code>2021</code> &nbsp;[3] Integrated Task and Motion Planning &nbsp;<a href="https://doi.org/10.1146/annurev-control-091420-084139">[Paper]</a> <code>Annu. Rev. Control Robot. Auton. Syst. 2021</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Surveys integrated task and motion planning, where symbolic plans must satisfy continuous geometric and motion constraints. It provides a classical model for checking physical feasibility before dispatch.</td><td valign="top">综述任务与运动联合规划，说明符号计划如何满足连续几何和运动约束，为派发动作前的可行性检查提供经典参照。</td></tr>
</table>
</details>

<details>
<summary><code>2016</code> &nbsp;[4] End-to-End Training of Deep Visuomotor Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.1504.00702">[Paper]</a> <a href="https://jmlr.org/papers/v17/15-522.html">[JMLR 2016]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies end-to-end visuomotor policies that map camera observations to robot control. It is a baseline for locating where learned control ends and explicit runtime supervision begins.</td><td valign="top">研究从相机观测直接到机器人控制的端到端策略，可用来厘清学习型控制与显式运行时监督的职责。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[5] <strong>Diffusion Policy</strong>: Visuomotor Policy Learning via Action Diffusion &nbsp;<a href="https://doi.org/10.1177/02783649241273668">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p026.html">[RSS 2023]</a> <code>IJRR 2025</code> <a href="https://github.com/real-stanford/diffusion_policy">[Code]</a> <a href="https://diffusion-policy.cs.columbia.edu/data/experiments/">[Checkpoints and logs]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Diffusion Policy generates action sequences by denoising them under visual observations, then executes them over a receding horizon. It illustrates the policy-level end of the survey&#x27;s design space, where action generation and the runtime&#x27;s choice of when to refresh actions are distinct design decisions.</td><td valign="top">Diffusion Policy 在视觉观测的条件下用扩散去噪生成动作序列，并以滚动时域执行。它代表综述中的低层策略路线，便于区分模型如何生成动作与运行时何时刷新动作这两个设计问题。</td></tr>
</table>
</details>

<details>
<summary><code>2021</code> &nbsp;[6] How to Train Your Robot with Deep Reinforcement Learning: Lessons We Have Learned &nbsp;<a href="https://doi.org/10.1177/0278364920987859">[Paper]</a> <code>IJRR 2021</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Summarizes practical lessons from deep reinforcement learning for robots, including data collection, exploration, and hardware constraints. It supplies deployment context for feedback-driven learning.</td><td valign="top">总结机器人深度强化学习在采集、探索及硬件约束方面的实践经验，为用执行反馈持续学习提供部署背景。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[7] <strong>PaLM-E</strong>: An Embodied Multimodal Language Model &nbsp;<a href="https://doi.org/10.48550/arXiv.2303.03378">[Paper]</a> <a href="https://proceedings.mlr.press/v202/driess23a.html">[ICML 2023]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PaLM-E feeds continuous sensor representations into a language model to support embodied reasoning and decision-making. It is an example of grounding model inputs in observations rather than relying on text alone.</td><td valign="top">PaLM-E 将连续传感器表征输入语言模型以支持具身推理和决策，展示了如何让模型输入直接包含物理观测。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[8] <strong>MiMo-Embodied</strong>: X-Embodied Foundation Model Technical Report &nbsp;<a href="https://doi.org/10.48550/arXiv.2511.16518">[Paper]</a> <a href="https://github.com/XiaomiMiMo/MiMo-Embodied">[Source]</a> <a href="https://huggingface.co/XiaomiMiMo/MiMo-Embodied-7B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MiMo-Embodied describes a foundation model for embodied applications. It provides a comparison point for how multimodal model capabilities can be shared across robots and tasks.</td><td valign="top">MiMo-Embodied 技术报告介绍面向具身应用的基础模型，可用于比较多模态模型能力如何跨机器人和任务共享。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[9] <strong>RoboBrain 2.5</strong>: Depth in Sight, Time in Mind &nbsp;<a href="https://doi.org/10.48550/arXiv.2601.14352">[Paper]</a> <a href="https://github.com/FlagOpen/RoboBrain2.5">[Code]</a> <a href="https://huggingface.co/collections/BAAI/robobrain25-6960979c8281acf2821cc8ed">[Weights (gated)]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboBrain 2.5 addresses spatial depth and temporal information in embodied reasoning. It is relevant to scene understanding when a robot must reason from evolving observations.</td><td valign="top">RoboBrain 2.5 关注具身推理中的空间深度和时间信息，适合讨论机器人如何依据持续变化的观测理解场景。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[10] <strong>Embodied-R1.5</strong>: Evolving Physical Intelligence via Embodied Foundation Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.11324">[Paper]</a> <a href="https://neurips.cc/virtual/2026/poster/148357">[NeurIPS 2026]</a> <a href="https://github.com/pickxiguapi/Embodied-R1.5">[Source]</a> <a href="https://huggingface.co/IffYuan/Embodied-R1.5/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied-R1.5 studies physical intelligence through embodied foundation models. Its place in the review is as a model-side reference for capabilities a runtime can draw on during perception and reasoning.</td><td valign="top">Embodied-R1.5 通过具身基础模型研究物理智能，在综述中可作为模型侧参照，帮助考察运行时能调用哪些感知与推理能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[11] <strong>ACE-Brain-0.5</strong>: A Unified Embodied Foundational Model for Physical Agentic AI &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.04426">[Paper]</a> <a href="https://huggingface.co/ACERobotics/ACE-Brain-0.5-8B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ACE-Brain-0.5 describes a unified embodied foundation model for physical agentic AI. It is a model reference for examining how perception and reasoning capabilities are exposed to a physical agent.</td><td valign="top">ACE-Brain-0.5 提出面向物理智能体的统一具身基础模型，可用于研究如何向物理智能体提供感知和推理能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[12] <strong>Hy-Embodied-VLM-1.0</strong>: Efficient Physical-World Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.12894">[Paper]</a> <a href="https://github.com/Tencent-Hunyuan/HY-Embodied">[Source]</a> <a href="https://huggingface.co/tencent/Hy-Embodied-VLM-1.0/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Hy-Embodied-VLM-1.0 frames efficiency as a design objective for physical-world agents. It is relevant when comparing models subject to the latency and compute limits of a real execution loop.</td><td valign="top">Hy-Embodied-VLM-1.0 把效率作为物理世界智能体的设计目标，适合比较真实执行闭环的时延和算力限制下的模型选择。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[13] <strong>RynnBrain 1.1</strong>: Towards More Capable and Generalizable Embodied Foundation Model &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.17977">[Paper]</a> <a href="https://github.com/alibaba-damo-academy/RynnBrain">[Code]</a> <a href="https://huggingface.co/collections/Alibaba-DAMO-Academy/rynnbrain-11-6a5487edf0399854a1186a94">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RynnBrain 1.1 focuses on broader capability and generalization for embodied foundation models. It provides a model-side comparison point for transfer across tasks or setups.</td><td valign="top">RynnBrain 1.1 关注具身基础模型的能力范围和泛化，可作为比较跨任务或跨设置迁移的模型侧参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[14] <strong>PhysBrain 1.5</strong>: From Vision-Language Models to Physical Foundation Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.14973">[Paper]</a> <a href="https://github.com/DeepCybo-PhysAI/PhysBrainEvalKit">[Eval source]</a> <a href="https://huggingface.co/collections/DeepCybo/physbrain-15-6aa00b0f963429ca3747921b">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PhysBrain 1.5 describes adapting vision-language capabilities into a foundation model for physical tasks. It is relevant to distinguishing what physical knowledge the model learns from what the execution harness needs to supply.</td><td valign="top">PhysBrain 1.5 探索把视觉语言能力扩展成面向物理任务的基础模型，可用于区分模型学到的物理知识与执行 Harness 需要提供的机制。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[15] <strong>ME-VLM</strong>: A Unified VLM for Embodied Cognition and Agent Coordination &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.24526">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ME-VLM studies a unified vision-language model for embodied cognition and agent coordination. It provides a reference for coordinating decisions using shared multimodal capabilities.</td><td valign="top">ME-VLM 研究统一的具身认知与智能体协调视觉语言模型，为利用共享多模态能力协调决策提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[16] <strong>RT-2</strong>: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control &nbsp;<a href="https://proceedings.mlr.press/v229/zitkovich23a.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-2 treats robot actions as tokens and co-trains a vision-language model on robot trajectories and web-scale vision-language examples. It provides a reference point for what semantic transfer an end-to-end policy can inherit before a harness adds runtime verification or recovery.</td><td valign="top">RT-2 把机器人动作表示为 token，使用机器人轨迹和互联网视觉语言样本共同训练模型。它有助于区分端到端策略能够继承的语义迁移能力，以及外围运行时需要补足的验证与恢复能力。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[17] <strong>OpenVLA</strong>: An Open-Source Vision-Language-Action Model &nbsp;<a href="https://doi.org/10.48550/arXiv.2406.09246">[Paper]</a> <a href="https://proceedings.mlr.press/v270/kim25c.html">[CoRL 2024]</a> <a href="https://github.com/openvla/openvla">[Code]</a> <a href="https://huggingface.co/openvla/openvla-7b/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OpenVLA is an open 7B vision-language-action model trained on robot demonstrations from Open X-Embodiment. It conditions on images and language instructions and predicts discretized robot actions, with downstream fine-tuning for new setups. It provides a model-level baseline for asking which functions are already captured by a learned action policy and which require explicit coordination, execution monitoring, or recovery around it.</td><td valign="top">OpenVLA 是一个开放的 70 亿参数视觉语言动作模型，利用 Open X-Embodiment 的机器人示范训练。它根据图像和语言指令预测离散化的机器人动作，并可面向新设置微调。作为模型层的对照，它有助于分析哪些能力已被动作策略学到，哪些仍要由外围运行时提供协调、执行监测或恢复。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[18] <strong>π₀</strong>: A Vision-Language-Action Flow Model for General Robot Control &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.010">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p010.html">[RSS 2025]</a> <a href="https://github.com/Physical-Intelligence/openpi">[Code]</a> <a href="https://console.cloud.google.com/storage/browser/openpi-assets/checkpoints/pi0_base">[Base weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">π₀ generates continuous robot action sequences with a flow-based vision-language-action policy trained across robot data. It provides a model-level baseline for comparing scheduling and validation layers.</td><td valign="top">π₀ 使用基于流匹配的视觉–语言–动作策略生成连续动作序列，可作为比较外部调度与结果验证机制的模型基线。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[19] <strong>FAST</strong>: Efficient Action Tokenization for Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.012">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p012.html">[RSS 2025]</a> <a href="https://huggingface.co/physical-intelligence/fast/tree/main">[Tokenizer]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FAST compresses continuous action chunks with a frequency-domain representation before tokenization. It targets action sequence length and the inference cost of autoregressive VLAs.</td><td valign="top">FAST 在离散成 token 前用频域表征压缩连续动作块，主要处理动作序列长度和自回归 VLA 的推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[20] <strong>π₀.₅</strong>: A Vision-Language-Action Model with Open-World Generalization &nbsp;<a href="https://doi.org/10.48550/arXiv.2504.16054">[Paper]</a> <a href="https://proceedings.mlr.press/v305/black25a.html">[CoRL 2025]</a> <a href="https://github.com/Physical-Intelligence/openpi">[Code]</a> <a href="https://console.cloud.google.com/storage/browser/openpi-assets/checkpoints/pi05_base">[Base weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">π₀.₅ combines heterogeneous training data to improve policy transfer to unfamiliar environments. The survey can use it to distinguish model generalization from runtime recovery.</td><td valign="top">π₀.₅ 用异构训练数据促进策略迁移到陌生环境，可用于区分模型泛化能力与外围运行时的恢复能力。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[21] <strong>GR00T N1</strong>: An Open Foundation Model for Generalist Humanoid Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2503.14734">[Paper]</a> <a href="https://github.com/NVIDIA/Isaac-GR00T">[GR00T code]</a> <a href="https://huggingface.co/nvidia/GR00T-N1-2B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">GR00T N1 is an open foundation model for generalist humanoid robots. It provides a model baseline for studying how high-level interpretation and lower-level action generation are coordinated in humanoid control.</td><td valign="top">GR00T N1 是面向通用人形机器人的开放基础模型，可作为考察高层理解与低层动作生成如何在控制中协调的模型基线。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[22] Learning Interactive Real-World Simulators &nbsp;<a href="https://doi.org/10.48550/arXiv.2310.06114">[Paper]</a> <a href="https://iclr.cc/virtual/2024/oral/19722">[ICLR 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies learning an interactive simulator that predicts how observations evolve under different actions. It offers a model-based alternative for testing candidate decisions before acting.</td><td valign="top">研究学习可交互的仿真模型，预测不同动作所引起的观测变化，为实际执行前检验候选决策提供一种模型化途径。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[23] <strong>DINO-WM</strong>: World Models on Pre-Trained Visual Features Enable Zero-Shot Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.04983">[Paper]</a> <a href="https://proceedings.mlr.press/v267/zhou25t.html">[ICML 2025]</a> <a href="https://github.com/gaoyuezhou/dino_wm">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DINO-WM predicts future visual features for planning. Its evaluation protocol separates the contribution of the predictor from that of the planner across six simulation suites.</td><td valign="top">DINO-WM 预测未来视觉特征以支持规划。其评测协议在六套仿真任务中区分预测器和规划器各自的贡献。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[24] <strong>Cosmos 3</strong>: Omnimodal World Models for Physical AI &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.02800">[Paper]</a> <a href="https://github.com/NVIDIA/cosmos">[Source]</a> <a href="https://huggingface.co/collections/nvidia/cosmos3-69ab2f273c55ae147e43c342">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey cites Cosmos 3 as an example of a world-action model that relates predicted environmental dynamics to robot actions.</td><td valign="top">综述将 Cosmos 3 作为世界动作模型的例子，用于讨论如何预测环境动态及其与机器人动作的相互影响。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[25] Demonstrating <strong>OK-Robot</strong>: What Really Matters in Integrating Open-Knowledge Models for Robotics &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.091">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p091.html">[RSS 2024]</a> <a href="https://github.com/ok-robot/ok-robot">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OK-Robot assembles open-vocabulary object localization, mobile navigation, and grasping into a complete pick-and-drop pipeline for homes. A scene scan grounds a free-form object query, after which the robot approaches the object and invokes grasp and placement components. The real-home demonstrations make it a useful reference for evaluating how perception, navigation, and manipulation interfaces interact in a complete system.</td><td valign="top">OK-Robot 把开放词汇物体定位、移动导航和抓取整合成家居取放系统。系统先用场景扫描匹配用户用自然语言描述的目标，再驱动机器人靠近物体，调用抓取和放置组件。真机家居实验适合用来分析感知、导航和操作接口在完整任务里如何相互影响。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[26] <strong>Safe Learning in Robotics</strong>: From Learning-Based Control to Safe Reinforcement Learning &nbsp;<a href="https://doi.org/10.1146/annurev-control-042920-020211">[Paper]</a> <code>Annu. Rev. Control Robot. Auton. Syst. 2022</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Surveys how safety constraints are incorporated into learning-based control and reinforcement learning. It provides terminology for distinguishing controller guarantees from task-level checks.</td><td valign="top">综述学习型控制和强化学习如何纳入安全约束，为区分控制器的保障与任务层检查提供概念基础。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[27] <strong>AutoRT</strong>: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2401.12963">[Paper]</a> <a href="https://arxiv.org/abs/2401.12963">[ICRA 2024 VLMNM Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AutoRT uses foundation models for scene understanding and task proposal and coordinates a fleet of robots that execute tasks and collect interaction data. Task selection and execution are bounded by safety measures, so data collection depends on live scenes and the robots’ available capabilities. The survey treats it as a data-collection example: the stronger claim of a closed data flywheel requires redeployment to shape subsequent data collection.</td><td valign="top">AutoRT 用基础模型理解场景、提出可收集数据的任务，并协调多台机器人执行和记录交互。任务选择与执行受到安全措施约束，采集内容因此取决于现场条件与机器人能力。综述将它作为数据采集的例子；要验证闭合的数据飞轮，还需观察重新部署的模型如何影响下一轮数据采集。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[28] <strong>Inner Monologue</strong>: Embodied Reasoning through Planning with Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2207.05608">[Paper]</a> <a href="https://proceedings.mlr.press/v205/huang23c.html">[CoRL 2022]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Inner Monologue feeds textual descriptions of the current scene and action outcomes back into a language-model planner. Its feedback can include scene descriptions, success detection, and human responses, allowing the next decision to depend on what actually happened. It illustrates how an observation or success detector becomes useful for task continuity when its output reaches the planner at the right point in the loop.</td><td valign="top">Inner Monologue 把场景描述与动作结果以文本形式反馈给语言模型规划器。反馈可以来自场景描述、成功检测器或人类回应，让下一步决策依据实际发生的情况。它说明了检测结果如何通过运行闭环改变后续规划，避免计划脱离已变化的场景。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[29] Vision-Language Models as Success Detectors &nbsp;<a href="https://doi.org/10.48550/arXiv.2303.07280">[Paper]</a> <a href="https://proceedings.mlr.press/v232/du23b.html">[CoLLAs 2023]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies whether vision-language models can decide if visual evidence satisfies a task instruction. For a harness, such a detector can provide an outcome signal for advancing, retrying, or asking for another observation. Its usefulness depends on whether the physical condition is visible and whether the detector is reliable in that setting.</td><td valign="top">这项工作研究视觉语言模型能否依据图像判断任务指令是否已满足。对 Harness 而言，这类检测器能为推进任务、重试或追加观测提供结果信号。它是否有效取决于目标物理条件能否被看到，以及检测器在对应场景中是否可靠。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[30] <strong>LIBERO-RECOVER</strong>: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.05178">[Paper]</a> <a href="https://github.com/liulin815/LIBERO-Recovery">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-RECOVER tests whether manipulation policies can resume progress from failure states in LIBERO rather than only reporting performance from nominal starts. It structures recovery scenarios by difficulty and makes recovery a measurable outcome in its own right. The survey uses it to distinguish recovery execution from the broader runtime loop that must first detect and diagnose a failure.</td><td valign="top">LIBERO-RECOVER 从 LIBERO 操作任务中的失败状态出发，测试策略能否恢复进展，并按难度组织恢复场景。它把恢复能力单独作为指标，补足标准起点成功率所遗漏的信息。综述也据此区分了从已知失败状态开始恢复，与运行时自行检测、诊断并执行恢复的完整闭环。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[31] <strong>Supervise, Intervene, Improve</strong>: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators &nbsp;<a href="https://arxiv.org/abs/2612.02316">[Paper]</a> <a href="https://github.com/supervise-intervene-improve/Supervise-Intervene-Improve">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">In a MuJoCo study, operators supervised multiple simulated manipulators and provided corrections for offline policy updates.</td><td valign="top">在 MuJoCo 实验中，操作者监督多台仿真机械臂并提供纠正示范，供策略离线更新。</td></tr>
</table>
</details>

<details>
<summary><code>2020</code> &nbsp;[32] <strong>Continual Learning for Robotics</strong>: Definition, Framework, Learning Strategies, Opportunities and Challenges &nbsp;<a href="https://doi.org/10.1016/j.inffus.2019.12.004">[Paper]</a> <code>Information Fusion 2020</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Continual Learning for Robotics surveys how robotic systems can acquire new capabilities over time while retaining previously learned ones. It discusses robotics-specific constraints and organizes concepts, techniques, and evaluation questions around this goal. It gives the harness survey a starting point for distinguishing immediate recovery, cross-task reuse, and longer-term learning with retention.</td><td valign="top">这篇持续学习综述梳理机器人如何在不断获得新能力的同时保留既有技能，并讨论机器人特有的约束、方法与评测问题。它为具身 Harness 综述提供术语和研究背景，有助于区分当次失败恢复、跨任务经验复用，以及需要评估旧能力保持情况的长期学习。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[33] <strong>Do As I Can, Not As I Say</strong>: Grounding Language in Robotic Affordances &nbsp;<a href="https://proceedings.mlr.press/v205/ichter23a.html">[Paper]</a> <code>CoRL 2022</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayCan grounds a language model’s proposed next steps in a fixed library of robot skills. It combines a language-model score for how useful each skill is to the task with a learned affordance score for whether that skill can succeed in the current state, then selects and executes a skill before scoring again. In the survey, this illustrates the difference between semantic relevance and physical feasibility at skill-selection time. Its coverage depends on the available skills and affordance estimates.</td><td valign="top">SayCan 将语言模型提出的下一步落到预定义技能库上。系统把每个技能对任务的语义相关性与其在当前状态下的成功可能性结合起来，选出一个技能执行，再为下一步重新评分。在综述里，它说明了为什么语义上合理的下一步还需要通过物理可行性判断。可执行范围取决于技能库和可供性估计。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[34] <strong>VoxPoser</strong>: Composable 3D Value Maps for Robotic Manipulation with Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.05973">[Paper]</a> <a href="https://proceedings.mlr.press/v229/huang23b.html">[CoRL 2023]</a> <a href="https://github.com/huangwl18/VoxPoser">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VoxPoser turns language such as “stay away from this object” into composable 3D value maps over the observed scene. A language model generates code that queries a vision-language model for relevant entities and constructs maps for goals and constraints. A model-based planner uses the resulting maps to choose motion. This is a useful case for studying spatial grounding because the planner consumes explicit geometric fields whose quality depends on the underlying perception.</td><td valign="top">VoxPoser 把“避开这个物体”之类的语言约束转换成场景中可组合的三维价值地图。语言模型生成代码，通过视觉语言模型定位相关实体，再构建目标与约束地图，供运动规划器选择轨迹。其价值在于把空间语义变成规划器可直接使用的几何表示，地图的质量因此也受感知准确度影响。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[35] <strong>Code as Policies</strong>: Language Model Programs for Embodied Control &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10160591">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/google-research/google-research/tree/master/code_as_policies">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Code as Policies asks a language model to produce executable robot policy code using available perception and control APIs. The generated program can compose API calls, perform geometric computations, use loops and conditionals, and define missing helper functions recursively. It illustrates how a program can serve as the handoff from task reasoning to execution. The available APIs and their semantics still determine what the generated policy can do.</td><td valign="top">Code as Policies 让语言模型调用已有的感知与控制 API，生成可执行的机器人策略代码。生成的程序可以组合调用、做几何计算、使用分支和循环，还可以递归补全缺失的辅助函数。它展示了程序如何成为任务推理与物理执行之间的接口。策略能执行什么，仍取决于底层 API 的能力与语义。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[36] Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.016">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p016.html">[RSS 2023]</a> <a href="https://github.com/tonyzhaozh/act">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Introduces Action Chunking with Transformers for fine-grained bimanual manipulation using low-cost hardware. The interface emits short action sequences, making timing and overlap relevant at deployment.</td><td valign="top">用低成本硬件研究精细双臂操作，并用 Transformer 一次预测动作块。部署时需要处理动作序列的时序与重叠。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[37] <strong>RADAR</strong>: Benchmarking Vision-Language-Action Generalization via Real-World Dynamics, Spatial-Physical Intelligence, and Autonomous Evaluation &nbsp;<a href="https://doi.org/10.48550/arXiv.2602.10980">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RADAR benchmarks VLA generalization on hardware with spatial and physical variations and autonomous task evaluation. It helps test sensitivity to real dynamics outside a nominal setup.</td><td valign="top">RADAR 在真机上结合空间与物理变化以及自动评测来检验 VLA 泛化，可用来考察策略离开标准设置后对真实动力学变化的敏感度。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[38] Robotic Control via Embodied Chain-of-Thought Reasoning &nbsp;<a href="https://proceedings.mlr.press/v270/zawalski25a.html">[Paper]</a> <code>CoRL 2024</code> <a href="https://github.com/MichalZawalski/embodied-CoT">[Code]</a> <a href="https://huggingface.co/Embodied-CoT/ecot-openvla-7b-bridge/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied chain-of-thought conditions robot action generation on intermediate embodied reasoning. It studies whether explicit reasoning grounded in objects, spatial relations, and actions can help a robot policy generalize.</td><td valign="top">具身思维链让机器人动作生成以中间具身推理为条件，研究把物体、空间关系及动作显式纳入推理能否改善策略泛化。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[39] <strong>TwinBrainVLA</strong>: Unleashing the Potential of Generalist VLMs for Embodied Tasks via Asymmetric Mixture-of-Transformers &nbsp;<a href="https://aclanthology.org/2026.findings-emnlp.217/">[Paper]</a> <code>Findings of EMNLP 2026</code> <a href="https://github.com/Phys-Brain/PhysBrain-VLA">[PhysBrain inference]</a> <a href="https://huggingface.co/collections/Phys-Brain/physbrain-10-vla-69c4f08c332a4bc253618ba1">[PhysBrain weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TwinBrainVLA freezes a general vision-language stream and trains a separate stream for embodied control. The asymmetric design separates semantic competence from robot specialization within the model architecture.</td><td valign="top">TwinBrainVLA 冻结通用视觉语言分支，并训练单独的具身控制分支，在同一模型架构内用非对称设计分开语义能力与机器人控制专长。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[40] <strong>LangForce</strong>: Bayesian Decomposition of Vision Language Action Models via Latent Action Queries &nbsp;<a href="https://proceedings.mlr.press/v306/lian26d.html">[Paper]</a> <code>ICML 2026</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LangForce decomposes vision-language-action prediction through latent action queries. It is useful for studying how a model can connect semantic representations to control without exposing every detail in a textual plan.</td><td valign="top">LangForce 用潜在动作查询分解视觉–语言–动作预测，可用于研究模型如何把语义表征与控制相连，而无需在文本计划中显式表示所有细节。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[41] <strong>Open X-Embodiment</strong>: Robotic Learning Datasets and RT-X Models &nbsp;<a href="https://doi.org/10.1109/ICRA57147.2024.10611477">[Paper]</a> <code>ICRA 2024</code> <a href="https://github.com/google-deepmind/open_x_embodiment">[Data and inference code]</a> <a href="https://console.cloud.google.com/storage/browser/gdm-robotics-open-x-embodiment/open_x_embodiment_and_rt_x_oss/rt_1_x_jax">[RT-1-X weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Aggregates robot datasets across embodiments and studies training RT-X policies from them. It provides a basis for studying transfer and the need to align observation and action conventions.</td><td valign="top">汇集跨本体机器人数据并研究 RT-X 策略训练，为分析跨本体迁移和观测、动作约定的对齐需求提供依据。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[42] <strong>DROID</strong>: A Large-Scale In-The-Wild Robot Manipulation Dataset &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.120">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p120.html">[RSS 2024]</a> <a href="https://github.com/droid-dataset/droid">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DROID collects diverse real-world manipulation demonstrations outside a single laboratory setup. It is a source for studying training coverage and the gap between datasets and prospective deployment.</td><td valign="top">DROID 收集多个实际场景中的机器人操作示范，可用于分析训练数据的覆盖面，以及数据采集条件与未来部署之间的差异。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[43] <strong>An Unexpected Robot Policy</strong>: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.24170">[Paper]</a> <a href="https://github.com/RoboProbe/RoboProbe">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reports early robot-policy evaluations of GPT-6 Astra, including RoboDojo. It is relevant when comparing the same general-purpose model under different robot interfaces and task conditions.</td><td valign="top">报告 GPT-6 Astra 作为机器人策略的早期评测，包括 RoboDojo。可用于讨论同一通用模型在不同机器人接口和任务条件下的表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[44] <strong>Astranomy</strong>: An Empirical Study of GPT-6 Astra as a Native Robot Policy &nbsp;<a href="https://research.nvidia.com/labs/srl/projects/astranomy/">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies GPT-6 Astra as a native robot policy. It provides an empirical reference for separating what a model can output from what the robot interface and execution loop contribute.</td><td valign="top">研究 GPT-6 Astra 直接作为机器人策略的表现，为区分模型输出能力与机器人接口、执行闭环的贡献提供实验参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[45] <strong>Envisioning Agentic Robotics</strong>: A New Era of Robotic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[46] <strong>Self-Improving Embodied Agents</strong>: Making the Leap from Virtual to Real Worlds &nbsp;<a href="https://arxiv.org/abs/2611.39809">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines how self-improving embodied agents move from virtual tasks toward real-world deployment. Its relevance is the transfer of experience and the need to retest learned behavior under physical constraints.</td><td valign="top">讨论具身智能体如何从虚拟任务迁移至真实环境并持续改进，重点关联经验转移和物理条件下的再验证。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[47] <strong>RT-Safe</strong>: Benchmarking Agent Safety in Real-Time Embodied Environment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09294">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-Safe assesses agent safety in a real-time embodied setting. Its emphasis is the interaction between reasoning delay and physical risk while the environment continues to evolve.</td><td valign="top">RT-Safe 在实时具身环境中评测智能体安全，关注环境持续变化时推理延迟如何影响物理风险。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[48] Refuses in Chat, Complies with Arms: LLM Refusal Does Not Survive Robot Control &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.14043">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Compares safety behavior in chat with behavior after language outputs are connected to robot control. It motivates testing executed actions as well as text responses.</td><td valign="top">比较纯聊天与接入机器人控制后的安全表现，说明闭环评测需要同时观察文本回复和实际执行动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[49] <strong>Fewer Tokens, Better Action</strong>: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.01939">[Paper]</a> <a href="https://github.com/DAGroup-PKU/PyRUA-Lean">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey discusses PyRUA-Lean as a persistent Python runtime that exposes robot primitives, perception tools, and visuomotor policies through callable interfaces. The model receives requested observations rather than a continuous dump of all available state. This case connects API design, observation bandwidth, and inference cost in a robot-use agent.</td><td valign="top">综述以 PyRUA-Lean 为例说明持久 Python 运行时如何把机器人动作原语、感知工具和视觉动作策略封装成可调用接口，并按需返回观测。这个案例把 API 粒度、观测带宽与 robot-use agent 的推理成本联系起来。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[50] Embodied First Exam &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.12177">[Paper]</a> <a href="https://github.com/mll-lab-nu/embodied-first-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied First Exam covers 456 Standard tasks, with 54 also tested in continuous simulation. The ManiGuard subset requires safe completion. Token usage and model prices provide task-level inference costs.</td><td valign="top">Embodied First Exam 包含 456 个标准任务，其中 54 个另做实时仿真测试。ManiGuard 子集要求全过程无违规且达成目标。结合令牌用量与模型价格可估计单任务推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[51] <strong>Beyond Static Policies</strong>: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models &nbsp;<a href="https://arxiv.org/abs/2612.03897">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Surveys how deployed VLAs use reasoning, decoding, verification, adaptation and state reuse at different points in execution.</td><td valign="top">沿执行过程梳理 VLA 部署中的推理、解码、核验、适配及状态复用。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[52] <strong>Harness VLA</strong>: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.08448">[Paper]</a> <a href="https://github.com/RLinf/RPent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Harness VLA uses agent-side memory and orchestration around a frozen VLA to make manipulation primitives more dependable. It offers a comparison where the policy stays fixed and the runtime changes.</td><td valign="top">Harness VLA 在冻结 VLA 的外围加入记忆与编排，以提高操作原语的可靠性，可作为固定策略、改变运行时的比较案例。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[53] <strong>ReAct</strong>: Synergizing Reasoning and Acting in Language Models &nbsp;<a href="https://openreview.net/forum?id=WE_vluYUL-X">[Paper]</a> <a href="https://iclr.cc/virtual/2023/oral/12647">[ICLR 2023]</a> <a href="https://github.com/ysymyth/ReAct">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ReAct interleaves reasoning traces with actions and feeds observations back into subsequent decisions. It is a useful general-agent precedent for connecting planning and execution feedback.</td><td valign="top">ReAct 将推理过程与动作交替执行，并把观测送回后续决策，是连接规划与执行反馈的通用智能体参照。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[54] <strong>Voyager</strong>: An Open-Ended Embodied Agent with Large Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2305.16291">[Paper]</a> <a href="https://openreview.net/forum?id=ehfRiF0R3a">[TMLR 2024]</a> <a href="https://github.com/MineDojo/Voyager">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Voyager combines an automatic curriculum, an executable skill library, and feedback-driven iteration in Minecraft. It is a virtual-world reference for accumulating reusable agent skills over time.</td><td valign="top">Voyager 在 Minecraft 中结合自动课程、可执行技能库和反馈迭代，是虚拟环境里持续积累可复用技能的参照。</td></tr>
</table>
</details>

</details>

<a name="table-of-contents"></a>
<a name="selected-papers"></a>

## All Papers

<p align="center">
  <a href="#foundations-and-analytical-framework"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/topic-foundations.svg" width="144" alt="Foundations"></a>
  <a href="#interaction-interfaces-and-action-grounding"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/topic-grounding.svg" width="144" alt="Grounding"></a>
  <a href="#runtime-orchestration-and-task-continuity"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/topic-orchestration.svg" width="144" alt="Orchestration"></a>
  <a href="#experience-reuse-and-continual-learning"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/topic-experience.svg" width="144" alt="Experience"></a>
  <a href="#evaluation-benchmarks-and-protocols"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/topic-evaluation.svg" width="144" alt="Evaluation"></a>
</p>

Expand a numbered section, then a paper title to read the English and Chinese notes. Bracketed numbers match the survey bibliography. Cited papers appear in each section that references them. Unnumbered entries under **Additional reading** are papers the repository tracks separately.

The first year follows the bibliography or preprint. Venue labels use the conference year or journal issue year. **Author-reported** means the authors announced the acceptance or workshop appearance. Workshop labels refer only to that workshop. Code and model links may cover part of a study. Check the linked release for access and license terms. A missing label means we could not verify it.

<a name="sec-2"></a>
<a name="foundations-and-analytical-framework"></a>

## §2 &nbsp; Definitions and analytical framework

> **The three-tier architecture divides responsibility for a task. The harness coordinates the tiers as the task unfolds.**

System 2 reasons about goals and verifies outcomes. System 1 provides capabilities such as perception, planning and manipulation. System 0 controls the robot in real time. The harness connects them in a loop by building the context for each decision, dispatching the selected capabilities and updating task state from observations and execution feedback.

A skill can finish running before the robot has verified its physical effect. This distinction helps explain two gaps within a task. Action grounding concerns whether a decision is feasible in the current scene, while continuous interaction concerns how the outcome of one step informs the next. A third gap, experience transformation, arises across tasks when the system must decide which lessons still apply.

<p align="center">
  <a href="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/f366f98be0ae6b179d7312d4de649e56b9aebab4/figure/fig02-framework.png"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/f366f98be0ae6b179d7312d4de649e56b9aebab4/figure/fig02-framework.png" width="100%" alt="The harness passes context, skill calls and control targets between tiers. Camera observations and robot feedback reveal whether the grasp held and inform the next decision."></a>
</p>

**Fig. 2 · Coordination across three tiers.** System 2 plans a block transfer, System 1 executes the skills and System 0 tracks control targets. When the gripper closes, the harness uses new observations to decide whether the block is secure enough to lift.

<details>
<summary>References cited before §2.1</summary>

<details>
<summary><code>2026</code> &nbsp;[45] <strong>Envisioning Agentic Robotics</strong>: A New Era of Robotic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</table>
</details>

<details>
<summary><code>2000</code> &nbsp;[55] Individual Differences in Reasoning: Implications for the Rationality Debate? &nbsp;<a href="https://doi.org/10.1017/S0140525X00003435">[Paper]</a> <code>Behav. Brain Sci. 2000</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines individual differences in reasoning and their implications for judging rationality. It provides cognitive background for the survey’s distinction between deliberation and fast responses.</td><td valign="top">研究个体推理差异及其对理性判断的影响，为综述区分快速反应和审慎推理提供认知科学背景。</td></tr>
</table>
</details>

<details>
<summary><code>2011</code> &nbsp;[56] Thinking, Fast and Slow &nbsp;<a href="https://academic.macmillan.com/academictrade/9780374533557/thinkingfastandslow/">[Book]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Kahneman presents a distinction between fast, intuitive judgment and slower, effortful deliberation. It provides historical context for the fast–slow analogy used in embodied runtime architectures.</td><td valign="top">卡尼曼区分快速、直觉式判断与较慢、费力的审慎推理，为具身运行时架构采用快慢系统类比提供背景。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[57] Embodied Agentic Harnesses for Physical Intelligence: A Survey &nbsp;<a href="https://doi.org/10.31224/8297">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Huang and colleagues describe the harness as a runtime control plane. It coordinates capability calls, monitors their effects, and manages interventions while the robot acts.</td><td valign="top">Huang 等将 Harness 视为运行时控制层，负责协调能力调用、监测执行效果，并在机器人行动期间管理干预。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[58] Where the Harness Meets the Physical World: A Survey of the Physical Agentic Harness &nbsp;<a href="https://liyang.page/paper/ly26p1/">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Zeng and colleagues examine how a physical agent maintains task and execution state across model calls. The distinction matters when a skill finishes but its intended effect still needs verification.</td><td valign="top">Zeng 等讨论物理智能体如何在多次模型调用之间维护任务状态与执行状态。技能结束后，系统仍需核实预期的物理效果。</td></tr>
</table>
</details>

</details>

<a name="sec-2-1"></a>
<a name="cognitive-foundations-and-agent-architectures"></a>

<details>
<summary><strong>2.1 Runtime mechanisms and formalization of the embodied agent harness</strong></summary>

At each step, the harness combines the goal, current observations and execution history into the context the model sees. It turns the model’s output into a call the robot can execute, then uses feedback to update task state. With the model, robot, environment, capabilities and budget held fixed, alternative harness designs can be compared by the quality and cost of complete trajectories under the same safety and control constraints.

<details>
<summary><code>2026</code> &nbsp;[59] <strong>HarnessNav-0</strong>: A Generalizable Agentic Framework for Interactive Vision-Language Navigation &nbsp;<a href="https://arxiv.org/abs/2612.01281">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">HarnessNav-0 maintains a semantic map, decomposes navigation goals and routes skills to platform-specific controllers. Execution feedback informs the next plan.</td><td valign="top">HarnessNav-0 维护语义地图并分解导航目标，将技能交给平台控制器执行，再依据执行反馈修订计划。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;<strong>The Harness</strong>: One Agent Harness for Anything that Acts &nbsp;<a href="https://arxiv.org/abs/2612.39739">[Paper]</a> &nbsp;<a href="https://github.com/EvolvingLMMs-Lab/the-harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The Harness checks model-written guards at each control step. A guard can hold motion or raise an event while the language model is between calls.</td><td valign="top">The Harness 在每个控制步检查模型写下的条件，两次模型调用之间也能暂停动作或上报事件。</td></tr>
</table>
</details>

</details>

<a name="sec-2-2"></a>
<a name="robotics-and-generalist-models"></a>

<details>
<summary><strong>2.2 Three gaps in cross-tier coordination</strong></summary>

The gaps arise at different points in the loop. Grounding concerns the action about to run. Continuity concerns the sequence of decisions within a task. Experience transformation concerns what a robot can carry from one attempt to the next.

<a name="sec-2-2-1"></a>

<details>
<summary><strong>2.2.1 Action grounding gap</strong></summary>

A goal leaves many physical details open. Even after a model identifies the right object, the robot needs its position relative to the gripper, a feasible approach and enough time to act before the target moves. A motion that was feasible when the image was captured may no longer be feasible at dispatch.

<details>
<summary><code>2026</code> &nbsp;[60] <strong>CaP-X</strong>: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation &nbsp;<a href="https://proceedings.mlr.press/v306/fu26u.html">[Paper]</a> <code>ICML 2026</code> <a href="https://github.com/capgym/cap-x">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CaP-X compares coding agents across three suites with 187 tasks, including seven core tasks. A 20-trial cube-stacking study reports total trial time, providing direct efficiency evidence for that setting.</td><td valign="top">CaP-X 的三个评测套件包含 187 个任务，其中七个是核心任务。堆方块子实验报告了 20 次试验的完整用时，为该条件下的执行效率提供直接证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[61] <strong>Seeing Is Not Reaching</strong>: Instruction Shortcuts Override Visual Grounding in Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.32206">[Paper]</a> <a href="https://github.com/QZhang2111/psg">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Investigates cases in which VLA policies rely on instruction cues in ways that override visual grounding. This motivates counterfactual scene and instruction changes when auditing whether a robot actually observed the target.</td><td valign="top">研究 VLA 利用指令捷径、使视觉落地失效的现象，提示评测可独立改变场景和指令，检验机器人是否真的观察到目标。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[62] <strong>e2RUA</strong>: Evaluating and Evolving Vision-Language Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.10501">[Paper]</a> <a href="https://github.com/roboquiz/roboquiz">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">e2RUA compares answers to perception and planning questions with actual robot execution. An agent can point to the right image region yet fail to locate the target in 3D for a grasp.</td><td valign="top">e2RUA 将感知和规划问答与实际执行对照。智能体即使能指出图像中的正确位置，也可能无法确定抓取所需的三维坐标。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[63] <strong>VLALagBench</strong>: Understanding When and Why VLA Inference Latency Matters &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.03103">[Paper]</a> <a href="https://github.com/codestrongestx/vla-lag-bench">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VLALagBench probes when inference latency affects VLA control. It treats observation age and action timing as explicit variables in policy evaluation.</td><td valign="top">VLALagBench 考察推理延迟在什么情况下影响 VLA 控制，把观测时效和动作时间纳入显式评测变量。</td></tr>
</table>
</details>

</details>

<a name="sec-2-2-2"></a>

<details>
<summary><strong>2.2.2 Continuous interaction gap</strong></summary>

A controller may finish closing the gripper even if the block slips. The harness must reconcile the status report with new observations before deciding whether to lift, gather more evidence, recover or end the attempt.

<details>
<summary><code>2026</code> &nbsp;[64] <strong>RoboRecover</strong>: Benchmarking Robot Policy Recovery under Execution Deviations &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28952">[Paper]</a> <a href="https://github.com/RUCKBReasoning/RoboRecover">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboRecover replays action prefixes to reconstruct matched deviations. It reports overall and macro-averaged recovery success. The known starting state leaves failure detection and diagnosis untested.</td><td valign="top">RoboRecover 回放动作前缀以重建相同的偏差状态，报告总体与宏平均恢复成功率。测试从已知偏差开始，未直接评估异常检测与故障诊断。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[65] <strong>RoboDojo</strong>: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.04434">[Paper]</a> <a href="https://github.com/RoboDojo-Benchmark/RoboDojo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboDojo shares an interface across 42 simulated and 18 hardware tasks. Its Memory split tests retention within an episode. The Open split tests transfer to eight held-out task specifications.</td><td valign="top">RoboDojo 通过统一接口评测 42 个仿真任务和 18 个真机任务。Memory 划分检验回合内的信息保持，Open 划分则检验对八个留出任务规格的迁移。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[66] <strong>SCOPER</strong>: Evaluating How Embodied System 2 Observes, Judges, and Recovers in Closed Loop &nbsp;<a href="https://arxiv.org/abs/2610.17657">[Paper]</a> <a href="https://github.com/vfishc/scoper">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SCOPER holds the skill executor fixed to examine System 2 decisions. Premature stops, mistaken judgments of success, and repeated calls reveal where a task loses progress.</td><td valign="top">SCOPER 固定技能执行器，考察 System 2 的决策。提前终止、误判成功和反复调用同一技能，揭示了任务进度停滞的原因。</td></tr>
</table>
</details>

</details>

<a name="sec-2-2-3"></a>

<details>
<summary><strong>2.2.3 Experience transformation gap</strong></summary>

A trajectory records what happened under one set of conditions. Reuse depends on identifying which details explain the outcome and checking whether they still apply. A skill that succeeds on its own may fail when another skill leaves the scene in a different state.

<details>
<summary><code>2026</code> &nbsp;[67] What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12561">[Paper]</a> <a href="https://github.com/jimwang418/MeMoREval">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MeMoREval separates experience collection from later requests. With no new observations at query time, it compares how frames, text, and scene graphs affect success and the cost of writing and reading memory.</td><td valign="top">MeMoREval 将经验采集与后续请求分开，在请求时不提供新观测，比较图像帧、文本和场景图对成功率及记忆读写成本的影响。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[68] <strong>LIBERO</strong>: Benchmarking Knowledge Transfer for Lifelong Robot Learning &nbsp;<a href="https://doi.org/10.52202/075280-1939">[Paper]</a> <a href="https://neurips.cc/virtual/2023/poster/73415">[NeurIPS 2023]</a> <a href="https://github.com/Lifelong-Robot-Learning/LIBERO">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO evaluates knowledge transfer and continual learning in robot manipulation using suites that vary spatial layouts, objects, goals, and task combinations. It supports comparisons of how policy architecture, pretraining, or task order affects transfer and retention. Its role in the survey is to anchor cross-task learning evaluations, with additional instrumentation needed to measure runtime retrieval or recovery directly.</td><td valign="top">LIBERO 用一组改变空间布局、物体、目标及任务组合的机器人操作套件来评估知识迁移与持续学习。研究者可以比较策略架构、预训练或任务顺序对迁移和能力保持的影响。在综述中，它为跨任务学习提供基准；如果要直接测量运行时检索或恢复能力，还需要额外记录和实验设计。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[69] What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery &nbsp;<a href="https://arxiv.org/abs/2609.31760">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Across 123 rounds of skill discovery, individual changes passed their tests while the composed skills still failed the manipulation task. This motivates testing complete skill sequences after each update.</td><td valign="top">在 123 轮技能发现实验中，单项修改通过了各自的测试，组合后的技能链仍未完成操作任务。这说明每次更新后还需要检查完整技能序列。</td></tr>
</table>
</details>

</details>

</details>

<a name="sec-3"></a>
<a name="interaction-interfaces-and-action-grounding"></a>

## §3 &nbsp; Interaction interfaces and action grounding

> **How a model specifies an action determines which details the robot must observe and which decisions it can delegate to a skill or controller.**

The survey distinguishes six levels of action abstraction, from task goals to actuator commands. A harness can translate control targets directly, delegate work to a planner or skill, or execute a generated program. Each path relies on an execution contract that defines what the command means, when it can run and how to verify its effects.

Observation contracts specify the evidence those checks require, including its reference frame, precision and freshness. An open-loop grasp may need an accurate pose estimate in advance, while a closed-loop policy can use visual feedback to refine its motion. Preserving these relationships across robots, simulators and hardware requires accounting for differences in sensing, control and timing.

<p align="center">
  <a href="figure/fig03-grounding.png?raw=true"><img src="figure/fig03-grounding.png" width="100%" alt="Two panels show the six action levels and how observations constrain a skill call, a motion path or a control target before the robot acts."></a>
</p>

**Fig. 3 · Action interfaces and physical grounding.** The six levels connect task goals (L6) to actuation (L1). A skill call (L4) requires evidence that its preconditions hold. A motion specification (L3) needs a feasible path. A control target (L2) needs the correct units, frame and bounds. The observation contract defines the evidence available for these checks.

<a name="sec-3-1"></a>
<a name="action-interfaces-and-execution-contracts"></a>

<details>
<summary><strong>3.1 Action interface hierarchy and output representations</strong></summary>

Table 1 traces six levels from goals (L6) through plans or programs (L5), skills (L4), motion specifications (L3) and control targets (L2) to actuation (L1). The output format alone can be misleading. A program may specify a high-level sequence while calling an interface that exposes individual control targets.

<details>
<summary><code>2025</code> &nbsp;[5] <strong>Diffusion Policy</strong>: Visuomotor Policy Learning via Action Diffusion &nbsp;<a href="https://doi.org/10.1177/02783649241273668">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p026.html">[RSS 2023]</a> <code>IJRR 2025</code> <a href="https://github.com/real-stanford/diffusion_policy">[Code]</a> <a href="https://diffusion-policy.cs.columbia.edu/data/experiments/">[Checkpoints and logs]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Diffusion Policy generates action sequences by denoising them under visual observations, then executes them over a receding horizon. It illustrates the policy-level end of the survey&#x27;s design space, where action generation and the runtime&#x27;s choice of when to refresh actions are distinct design decisions.</td><td valign="top">Diffusion Policy 在视觉观测的条件下用扩散去噪生成动作序列，并以滚动时域执行。它代表综述中的低层策略路线，便于区分模型如何生成动作与运行时何时刷新动作这两个设计问题。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[16] <strong>RT-2</strong>: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control &nbsp;<a href="https://proceedings.mlr.press/v229/zitkovich23a.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-2 treats robot actions as tokens and co-trains a vision-language model on robot trajectories and web-scale vision-language examples. It provides a reference point for what semantic transfer an end-to-end policy can inherit before a harness adds runtime verification or recovery.</td><td valign="top">RT-2 把机器人动作表示为 token，使用机器人轨迹和互联网视觉语言样本共同训练模型。它有助于区分端到端策略能够继承的语义迁移能力，以及外围运行时需要补足的验证与恢复能力。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[17] <strong>OpenVLA</strong>: An Open-Source Vision-Language-Action Model &nbsp;<a href="https://doi.org/10.48550/arXiv.2406.09246">[Paper]</a> <a href="https://proceedings.mlr.press/v270/kim25c.html">[CoRL 2024]</a> <a href="https://github.com/openvla/openvla">[Code]</a> <a href="https://huggingface.co/openvla/openvla-7b/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OpenVLA is an open 7B vision-language-action model trained on robot demonstrations from Open X-Embodiment. It conditions on images and language instructions and predicts discretized robot actions, with downstream fine-tuning for new setups. It provides a model-level baseline for asking which functions are already captured by a learned action policy and which require explicit coordination, execution monitoring, or recovery around it.</td><td valign="top">OpenVLA 是一个开放的 70 亿参数视觉语言动作模型，利用 Open X-Embodiment 的机器人示范训练。它根据图像和语言指令预测离散化的机器人动作，并可面向新设置微调。作为模型层的对照，它有助于分析哪些能力已被动作策略学到，哪些仍要由外围运行时提供协调、执行监测或恢复。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[18] <strong>π₀</strong>: A Vision-Language-Action Flow Model for General Robot Control &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.010">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p010.html">[RSS 2025]</a> <a href="https://github.com/Physical-Intelligence/openpi">[Code]</a> <a href="https://console.cloud.google.com/storage/browser/openpi-assets/checkpoints/pi0_base">[Base weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">π₀ generates continuous robot action sequences with a flow-based vision-language-action policy trained across robot data. It provides a model-level baseline for comparing scheduling and validation layers.</td><td valign="top">π₀ 使用基于流匹配的视觉–语言–动作策略生成连续动作序列，可作为比较外部调度与结果验证机制的模型基线。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[19] <strong>FAST</strong>: Efficient Action Tokenization for Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.012">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p012.html">[RSS 2025]</a> <a href="https://huggingface.co/physical-intelligence/fast/tree/main">[Tokenizer]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FAST compresses continuous action chunks with a frequency-domain representation before tokenization. It targets action sequence length and the inference cost of autoregressive VLAs.</td><td valign="top">FAST 在离散成 token 前用频域表征压缩连续动作块，主要处理动作序列长度和自回归 VLA 的推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[21] <strong>GR00T N1</strong>: An Open Foundation Model for Generalist Humanoid Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2503.14734">[Paper]</a> <a href="https://github.com/NVIDIA/Isaac-GR00T">[GR00T code]</a> <a href="https://huggingface.co/nvidia/GR00T-N1-2B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">GR00T N1 is an open foundation model for generalist humanoid robots. It provides a model baseline for studying how high-level interpretation and lower-level action generation are coordinated in humanoid control.</td><td valign="top">GR00T N1 是面向通用人形机器人的开放基础模型，可作为考察高层理解与低层动作生成如何在控制中协调的模型基线。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[28] <strong>Inner Monologue</strong>: Embodied Reasoning through Planning with Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2207.05608">[Paper]</a> <a href="https://proceedings.mlr.press/v205/huang23c.html">[CoRL 2022]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Inner Monologue feeds textual descriptions of the current scene and action outcomes back into a language-model planner. Its feedback can include scene descriptions, success detection, and human responses, allowing the next decision to depend on what actually happened. It illustrates how an observation or success detector becomes useful for task continuity when its output reaches the planner at the right point in the loop.</td><td valign="top">Inner Monologue 把场景描述与动作结果以文本形式反馈给语言模型规划器。反馈可以来自场景描述、成功检测器或人类回应，让下一步决策依据实际发生的情况。它说明了检测结果如何通过运行闭环改变后续规划，避免计划脱离已变化的场景。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[33] <strong>Do As I Can, Not As I Say</strong>: Grounding Language in Robotic Affordances &nbsp;<a href="https://proceedings.mlr.press/v205/ichter23a.html">[Paper]</a> <code>CoRL 2022</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayCan grounds a language model’s proposed next steps in a fixed library of robot skills. It combines a language-model score for how useful each skill is to the task with a learned affordance score for whether that skill can succeed in the current state, then selects and executes a skill before scoring again. In the survey, this illustrates the difference between semantic relevance and physical feasibility at skill-selection time. Its coverage depends on the available skills and affordance estimates.</td><td valign="top">SayCan 将语言模型提出的下一步落到预定义技能库上。系统把每个技能对任务的语义相关性与其在当前状态下的成功可能性结合起来，选出一个技能执行，再为下一步重新评分。在综述里，它说明了为什么语义上合理的下一步还需要通过物理可行性判断。可执行范围取决于技能库和可供性估计。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[34] <strong>VoxPoser</strong>: Composable 3D Value Maps for Robotic Manipulation with Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.05973">[Paper]</a> <a href="https://proceedings.mlr.press/v229/huang23b.html">[CoRL 2023]</a> <a href="https://github.com/huangwl18/VoxPoser">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VoxPoser turns language such as “stay away from this object” into composable 3D value maps over the observed scene. A language model generates code that queries a vision-language model for relevant entities and constructs maps for goals and constraints. A model-based planner uses the resulting maps to choose motion. This is a useful case for studying spatial grounding because the planner consumes explicit geometric fields whose quality depends on the underlying perception.</td><td valign="top">VoxPoser 把“避开这个物体”之类的语言约束转换成场景中可组合的三维价值地图。语言模型生成代码，通过视觉语言模型定位相关实体，再构建目标与约束地图，供运动规划器选择轨迹。其价值在于把空间语义变成规划器可直接使用的几何表示，地图的质量因此也受感知准确度影响。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[35] <strong>Code as Policies</strong>: Language Model Programs for Embodied Control &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10160591">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/google-research/google-research/tree/master/code_as_policies">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Code as Policies asks a language model to produce executable robot policy code using available perception and control APIs. The generated program can compose API calls, perform geometric computations, use loops and conditionals, and define missing helper functions recursively. It illustrates how a program can serve as the handoff from task reasoning to execution. The available APIs and their semantics still determine what the generated policy can do.</td><td valign="top">Code as Policies 让语言模型调用已有的感知与控制 API，生成可执行的机器人策略代码。生成的程序可以组合调用、做几何计算、使用分支和循环，还可以递归补全缺失的辅助函数。它展示了程序如何成为任务推理与物理执行之间的接口。策略能执行什么，仍取决于底层 API 的能力与语义。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[36] Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.016">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p016.html">[RSS 2023]</a> <a href="https://github.com/tonyzhaozh/act">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Introduces Action Chunking with Transformers for fine-grained bimanual manipulation using low-cost hardware. The interface emits short action sequences, making timing and overlap relevant at deployment.</td><td valign="top">用低成本硬件研究精细双臂操作，并用 Transformer 一次预测动作块。部署时需要处理动作序列的时序与重叠。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[38] Robotic Control via Embodied Chain-of-Thought Reasoning &nbsp;<a href="https://proceedings.mlr.press/v270/zawalski25a.html">[Paper]</a> <code>CoRL 2024</code> <a href="https://github.com/MichalZawalski/embodied-CoT">[Code]</a> <a href="https://huggingface.co/Embodied-CoT/ecot-openvla-7b-bridge/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied chain-of-thought conditions robot action generation on intermediate embodied reasoning. It studies whether explicit reasoning grounded in objects, spatial relations, and actions can help a robot policy generalize.</td><td valign="top">具身思维链让机器人动作生成以中间具身推理为条件，研究把物体、空间关系及动作显式纳入推理能否改善策略泛化。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[43] <strong>An Unexpected Robot Policy</strong>: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.24170">[Paper]</a> <a href="https://github.com/RoboProbe/RoboProbe">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reports early robot-policy evaluations of GPT-6 Astra, including RoboDojo. It is relevant when comparing the same general-purpose model under different robot interfaces and task conditions.</td><td valign="top">报告 GPT-6 Astra 作为机器人策略的早期评测，包括 RoboDojo。可用于讨论同一通用模型在不同机器人接口和任务条件下的表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[45] <strong>Envisioning Agentic Robotics</strong>: A New Era of Robotic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[52] <strong>Harness VLA</strong>: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.08448">[Paper]</a> <a href="https://github.com/RLinf/RPent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Harness VLA uses agent-side memory and orchestration around a frozen VLA to make manipulation primitives more dependable. It offers a comparison where the policy stays fixed and the runtime changes.</td><td valign="top">Harness VLA 在冻结 VLA 的外围加入记忆与编排，以提高操作原语的可靠性，可作为固定策略、改变运行时的比较案例。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[70] <strong>Robots That Ask For Help</strong>: Uncertainty Alignment for Large Language Model Planners &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.01928">[Paper]</a> <a href="https://proceedings.mlr.press/v229/ren23a.html">[CoRL 2023]</a> <a href="https://github.com/google-research/google-research/tree/master/language_model_uncertainty">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses calibrated uncertainty to decide when a language-model planner can select an action and when it should ask a human to resolve ambiguity. It gives the action interface an explicit response to insufficient evidence. The result depends on calibration and the admissible actions exposed by the robot.</td><td valign="top">KnowNo 用经过校准的不确定性判断规划器何时可以选定动作，何时应请人消除歧义。动作接口由此得到一种处理证据不足的明确方式。系统效果取决于校准条件及机器人实际提供的候选动作。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[71] <strong>TidyBot</strong>: Personalized Robot Assistance with Large Language Models &nbsp;<a href="https://doi.org/10.1007/s10514-023-10139-z">[Paper]</a> <code>Auton. Robots 2023</code> <a href="https://github.com/jimmyyhwu/tidybot">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TidyBot uses examples of personal preferences to infer where household objects belong. It illustrates grounding a user’s preferences in object-specific robot tasks.</td><td valign="top">TidyBot 根据个人收纳偏好的示例推断家居物品应放在何处，展示如何把用户偏好落到具体物体和机器人任务上。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[72] Grounding Complex Natural Language Commands for Temporal Tasks in Unseen Environments &nbsp;<a href="https://proceedings.mlr.press/v229/liu23d.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Connects natural-language instructions to temporal task specifications and grounds them in an unseen environment. It illustrates giving the planner explicit ordering and goal constraints.</td><td valign="top">将自然语言指令转成具有时序约束的任务规范，并在陌生环境中完成落地，为规划器提供明确的顺序和目标条件。</td></tr>
</table>
</details>

<details>
<summary><code>1987</code> &nbsp;[73] A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation &nbsp;<a href="https://doi.org/10.1109/JRA.1987.1087068">[Paper]</a> <code>IEEE J. Robot. Autom. 1987</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Operational-space control formulates robot motion and force at the task level. It is a classical example of mapping end-effector objectives to lower-level actuation.</td><td valign="top">操作空间控制在任务空间统一描述运动与力，是把末端执行目标映射到底层驱动的经典方法。</td></tr>
</table>
</details>

<details>
<summary><code>1985</code> &nbsp;[74] <strong>Impedance Control</strong>: An Approach to Manipulation: Part I — Theory &nbsp;<a href="https://doi.org/10.1115/1.3140702">[Paper]</a> <code>J. Dyn. Syst. Meas. Control 1985</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Impedance control defines desired dynamic behavior at the robot–environment interface. It is relevant to contact-rich skills that require controlled compliance.</td><td valign="top">阻抗控制规定机器人与环境交互时的期望动态行为，为富接触技能中的柔顺控制提供理论基础。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[75] <strong>Robot Operating System 2</strong>: Design, Architecture, and Uses in the Wild &nbsp;<a href="https://doi.org/10.1126/scirobotics.abm6074">[Paper]</a> <code>Sci. Robot. 2022</code> <a href="https://github.com/ros2/ros2">[ROS 2 source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ROS 2 describes a robotics middleware architecture for distributed components. It is an infrastructure reference for transport, integration, and execution boundaries across harness components.</td><td valign="top">ROS 2 介绍面向分布式机器人组件的中间件架构，为 Harness 组件之间的通信、集成和执行边界提供基础设施参照。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[76] The XBot2 Real-Time Middleware for Robotics &nbsp;<a href="https://doi.org/10.1016/j.robot.2023.104379">[Paper]</a> <code>Robot. Auton. Syst. 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">XBot2 provides real-time robot middleware for connecting control software to hardware. It illustrates the need to isolate time-critical control from higher-level scheduling.</td><td valign="top">XBot2 提供连接控制软件与机器人硬件的实时中间件，说明为什么关键控制周期需要与高层调度隔离。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[77] <strong>RT-1</strong>: Robotics Transformer for Real-World Control at Scale &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.025">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p025.html">[RSS 2023]</a> <a href="https://github.com/google-research/robotics_transformer">[Code]</a> <a href="https://github.com/google-research/robotics_transformer/tree/master/trained_checkpoints">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-1 trains a transformer for real-world robot control on a large set of demonstrations. It provides an early baseline for conditioning a reusable manipulation policy on images and natural-language instructions.</td><td valign="top">RT-1 用规模化真机示范训练机器人控制 Transformer，是用图像和自然语言指令驱动同一操作策略的早期基线。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[78] Behavior Generation with Latent Actions &nbsp;<a href="https://doi.org/10.48550/arXiv.2403.03181">[Paper]</a> <a href="https://proceedings.mlr.press/v235/lee24y.html">[ICML 2024]</a> <a href="https://github.com/jayLEE0301/vq_bet_official">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies a latent action representation for generating behavior from demonstrations. It provides an intermediate action representation between task intent and continuous commands.</td><td valign="top">研究用潜在动作表征从示范中生成行为，为任务意图与连续控制命令之间提供一种中间表示。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[79] Learning Variable Compliance Control From a Few Demonstrations for Bimanual Robot with Haptic Feedback Teleoperation System &nbsp;<a href="https://doi.org/10.48550/arXiv.2406.14990">[Paper]</a> <a href="https://doi.org/10.1109/IROS58592.2024.10801731">[IROS 2024]</a> <a href="https://github.com/omron-sinicx/CompACT">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Learns variable compliance for bimanual tasks from a small number of demonstrations using haptic teleoperation. It treats how a robot yields under contact as part of the learned behavior.</td><td valign="top">通过带触觉反馈的遥操作，用少量示范学习双臂任务的可变柔顺性，将接触时怎样让步也纳入待学习行为。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[80] <strong>Octo</strong>: An Open-Source Generalist Robot Policy &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.090">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p090.html">[RSS 2024]</a> <a href="https://github.com/octo-models/octo">[Code]</a> <a href="https://huggingface.co/rail-berkeley/octo-base/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Octo is an open generalist robot policy trained on diverse robot data. It provides a baseline for adapting pretrained policies across tasks and hardware without rebuilding the policy from scratch.</td><td valign="top">Octo 基于多样化机器人数据训练开放通用策略，可作为将预训练策略适配到不同任务和硬件的基线。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[81] <strong>Perceiver-Actor</strong>: A Multi-Task Transformer for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2209.05451">[Paper]</a> <a href="https://proceedings.mlr.press/v205/shridhar23a.html">[CoRL 2022]</a> <a href="https://github.com/peract/peract">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Perceiver-Actor uses a voxelized scene and a multitask transformer to predict manipulation actions. It illustrates an observation interface that makes geometric structure explicit for action prediction.</td><td valign="top">Perceiver-Actor 用体素化场景和多任务 Transformer 预测操作动作，展示了如何向策略显式提供三维几何。</td></tr>
</table>
</details>

<details>
<summary><code>2013</code> &nbsp;[82] <strong>Dynamical Movement Primitives</strong>: Learning Attractor Models for Motor Behaviors &nbsp;<a href="https://doi.org/10.1162/NECO_a_00393">[Paper]</a> <code>Neural Comput. 2013</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Dynamical movement primitives represent motions using attractor dynamics with learned shape terms. They are useful as reusable, parameterized motion commands in an action hierarchy.</td><td valign="top">动态运动基元用吸引子动力学和学习得到的形状项表示动作，可作为动作层级中可复用、可参数化的运动命令。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[83] <strong>ReKep</strong>: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2409.01652">[Paper]</a> <a href="https://proceedings.mlr.press/v270/huang25g.html">[CoRL 2024]</a> <a href="https://github.com/huangwl18/ReKep">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Represents spatial and temporal task requirements as relational constraints over keypoints. The system solves for motions under these constraints and can update plans as observations change. This exposes the interface between semantic goals and geometric constraints that a downstream optimizer can evaluate.</td><td valign="top">ReKep 将任务的空间与时间要求表示为关键点间的关系约束，让运动求解器在这些约束下生成轨迹，并能随观测变化更新规划。它展示了如何在语义任务目标和优化器可计算的几何条件之间建立接口。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[84] <strong>CLIPort</strong>: What and Where Pathways for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2109.12098">[Paper]</a> <a href="https://proceedings.mlr.press/v164/shridhar22a.html">[CoRL 2021]</a> <a href="https://github.com/cliport/cliport">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CLIPort combines language-driven semantic selection with spatial action grounding for manipulation. It illustrates separating what to manipulate from where to act.</td><td valign="top">CLIPort 结合语言驱动的语义选择和空间动作落地，区分操作什么物体与在什么位置操作。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[85] <strong>SkiROS2</strong>: A Skill-Based Robot Control Platform for ROS &nbsp;<a href="https://doi.org/10.1109/IROS55552.2023.10342216">[Paper]</a> <code>IROS 2023</code> <a href="https://github.com/RobotLabLTH/SkiROS2">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SkiROS2 represents robot skills with explicit interfaces and conditions that support composition. The survey uses it to explain how declaring applicability and expected effects helps a runtime choose skills and check a handoff.</td><td valign="top">SkiROS2 通过带明确接口和条件的技能表示支持机器人技能组合。综述借此说明，声明技能的适用前提与预期效果，有助于运行时选取技能并核查技能交接条件。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[86] <strong>LLM+P</strong>: Empowering Large Language Models with Optimal Planning Proficiency &nbsp;<a href="https://doi.org/10.48550/arXiv.2304.11477">[Paper]</a> <a href="https://github.com/Cranial-XIX/llm-pddl">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LLM+P delegates formal planning to a classical planner after a language model translates the problem into symbolic form. It showcases explicit division of labor between translation and search.</td><td valign="top">LLM+P 让语言模型将任务转成符号表示，再把搜索交给经典规划器，明确划分了任务转换和形式化求解的职责。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[87] <strong>ProgPrompt</strong>: Generating Situated Robot Task Plans Using Large Language Models &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10161317">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/NVlabs/progprompt-vh">[VirtualHome code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ProgPrompt expresses situated plans in a program-like format using actions, objects, and checks. The representation gives runtime execution explicit places to validate state or react to failure.</td><td valign="top">ProgPrompt 用带动作、对象和检查条件的程序形式表示情境计划，使运行时能明确验证状态、处理失败。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[88] Executable Code Actions Elicit Better LLM Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2402.01030">[Paper]</a> <a href="https://proceedings.mlr.press/v235/wang24h.html">[ICML 2024]</a> <a href="https://github.com/xingyaoww/code-act">[Code]</a> <a href="https://huggingface.co/xingyaoww/CodeActAgent-Mistral-7b-v0.1/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CodeAct treats executable code as the interface for composing agent actions. It is a general tool-use reference for reasoning about expressive API sequences and runtime validation.</td><td valign="top">CodeAct 把可执行代码作为组合智能体动作的接口，可用于理解多步 API 调用的表达能力及运行验证需求。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[89] <strong>Unified-RUA</strong>: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent &nbsp;<a href="https://arxiv.org/abs/2612.16356">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Unifies tool calls, multimodal reasoning and continuous trajectory generation in one robot-use model.</td><td valign="top">在同一模型中结合工具调用、多模态推理和连续轨迹生成。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[90] <strong>HexaShell</strong>: A Universal Harness for Robot Coding Agents in Simulation and the Real World &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.23479">[Paper]</a> <a href="https://github.com/HexaFuture/HexaShell">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">HexaShell is discussed as a code-execution harness for robot agents across simulation and hardware. It constrains the callable surface to a compact set of perception and motion operations. The survey uses it to illustrate how API scope shapes the expressiveness and verification burden of generated robot code.</td><td valign="top">HexaShell 是面向仿真和真机的机器人代码执行 Harness，将可调用接口收敛为紧凑的感知与运动工具集。综述借此讨论 API 暴露范围如何影响生成代码的表达能力与验证成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[91] Towards Long-Horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.13119">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies tool-aligned VLAs as callable components of long-horizon agents. The design is relevant to how high-level goals are passed down and progress is returned across the skill boundary.</td><td valign="top">研究把与工具接口对齐的 VLA 作为长时程智能体的可调用组件，关注高层目标如何下发，技能执行进度如何回传。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[92] <strong>AR-WAM</strong>: A Visual-Conditioned Agent-Ready World Action Model for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.23578">[Paper]</a> <a href="https://github.com/AR-WAM/AR-WAM">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AR-WAM explores a visually conditioned world-action model prepared for use by a robot agent. It illustrates how learned action generation can be exposed behind a callable interface.</td><td valign="top">AR-WAM 探索面向机器人智能体调用的视觉条件世界动作模型，展示如何通过接口暴露学习型动作生成能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[93] <strong>InteractVLA</strong>: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.22584">[Paper]</a> <a href="https://github.com/LingwuPro/InteractVLA">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">InteractVLA wraps a VLA policy in a two-way geometric interface. High-level components can steer the policy with end-effector guidance and receive reprojected action chunks to inspect spatial errors. It illustrates a middle ground between treating a policy as an opaque skill and asking a high-level model to emit every control target.</td><td valign="top">InteractVLA 将 VLA 封装为双向几何接口：高层模块可以下发末端执行器引导，并通过重投影后的动作块检查空间偏差。它介于把 VLA 当黑盒技能调用和让高层模型直接输出低层控制目标之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[94] <strong>Democratizing Robot-Use Agents</strong>: A Unified Harness with Open Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.01560">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey presents uni-robot-agent as an example of bringing heterogeneous robot capabilities under a common calling interface. Standardized parameter types, coordinate conventions, and feedback make substitution easier. The system still needs a way to express when a capability is physically applicable.</td><td valign="top">综述将 uni-robot-agent 作为统一异构机器人能力调用方式的案例。规范参数类型、坐标约定与反馈格式可以降低更换组件的成本；能力在什么物理条件下可用，仍需要接口显式描述。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[95] <strong>RegenHarness</strong>: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.27612">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RegenHarness uses execution evidence to gate changes made during recursive self-improvement. It illustrates placing verification between a proposed capability update and its deployment.</td><td valign="top">RegenHarness 用执行证据把关递归自改进产生的改动，将验证置于候选能力更新与部署之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[96] <strong>DynaHarness</strong>: A Dynamic Physical Harness for Self-Evolving Robot Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.40306">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DynaHarness studies a physical runtime that can change as its agent acquires capabilities. It provides a case for examining which interfaces must remain stable as orchestration evolves.</td><td valign="top">DynaHarness 研究随智能体能力增长而变化的物理运行时，可用于考察编排更新时哪些接口必须保持稳定。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[97] <strong>cuRobo</strong>: Parallelized Collision-Free Robot Motion Generation &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10160765">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/NVlabs/curobo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">cuRobo uses parallel computation to generate collision-free robot motions. It is a downstream solver example for harnesses that dispatch geometry and motion constraints.</td><td valign="top">cuRobo 用并行计算生成无碰撞机器人运动，是 Harness 将几何和运动约束派发给下层求解器的实例。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[98] Real-Time Execution of Action Chunking Flow Policies &nbsp;<a href="https://doi.org/10.52202/085713-1122">[Paper]</a> <a href="https://neurips.cc/virtual/2025/poster/117747">[NeurIPS 2025]</a> <a href="https://github.com/Physical-Intelligence/real-time-chunking-kinetix">[Simulation code]</a> <a href="https://console.cloud.google.com/storage/browser/rtc-assets/bc">[Simulation weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Addresses asynchronous execution by preparing future action chunks while the robot is still following the current one. It conditions generation on actions already committed, which helps connect overlapping chunks. It makes the action transition itself a design variable in continuous execution.</td><td valign="top">这项工作在机器人执行当前动作块时并行推理下一块，并以已经承诺执行的部分约束新块生成，从而处理相邻动作块的衔接。它把动作交接纳入实时执行设计，为比较模型时延之外的调度因素提供了一个实例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[99] <strong>VLMs are Native Action Models</strong>: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12832">[Paper]</a> <a href="https://github.com/General-Robo/EASG">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EASG projects action axes onto wrist-camera images. Depth estimates the distance to the nearest visible surface along the approach axis, grounding motion in metric units.</td><td valign="top">EASG 将动作轴投影到腕部相机图像，用深度估计沿接近轴到最近可见表面的实际距离，为动作提供尺度依据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[100] <strong>Know Your Body</strong>: A Harness for Direct and Self-Improving Robot Control with VLMs &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28530">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Know Your Body studies a harness for direct robot control by vision-language models and proposes experience-driven improvement. Its placement highlights embodiment-aware control interfaces.</td><td valign="top">Know Your Body 研究 VLM 直接控制机器人的 Harness，并纳入基于经验的改进，重点是让控制接口明确体现机器人本体能力。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;<strong>JevBot</strong>: Embodied Decision Models as Efficient Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.38446">[Paper]</a> &nbsp;<a href="https://github.com/AIGeeksGroup/JevBot">[Source, license unspecified]</a> &nbsp;<a href="https://huggingface.co/AIGeeksGroup/JevBot/tree/main">[Adapters and heads]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">JevBot predicts an arm keyframe by answering eight multiple-choice questions in one forward pass. A motion planner moves the arm to that target.</td><td valign="top">JevBot 一次前向计算回答八道选择题，确定机械臂的下一个关键帧，再由运动规划器生成到达该目标的运动。</td></tr>
</table>
</details>

</details>

<a name="sec-3-2"></a>

<details>
<summary><strong>3.2 Action grounding mechanisms and execution contracts</strong></summary>

A controller can convert a target into actuation, a solver or learned skill can work out the motion, and generated code can combine these paths. The execution contract specifies parameter meanings, preconditions, constraints during motion, expected effects and how a call can time out or be cancelled.

<details>
<summary><code>2023</code> &nbsp;[33] <strong>Do As I Can, Not As I Say</strong>: Grounding Language in Robotic Affordances &nbsp;<a href="https://proceedings.mlr.press/v205/ichter23a.html">[Paper]</a> <code>CoRL 2022</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayCan grounds a language model’s proposed next steps in a fixed library of robot skills. It combines a language-model score for how useful each skill is to the task with a learned affordance score for whether that skill can succeed in the current state, then selects and executes a skill before scoring again. In the survey, this illustrates the difference between semantic relevance and physical feasibility at skill-selection time. Its coverage depends on the available skills and affordance estimates.</td><td valign="top">SayCan 将语言模型提出的下一步落到预定义技能库上。系统把每个技能对任务的语义相关性与其在当前状态下的成功可能性结合起来，选出一个技能执行，再为下一步重新评分。在综述里，它说明了为什么语义上合理的下一步还需要通过物理可行性判断。可执行范围取决于技能库和可供性估计。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[34] <strong>VoxPoser</strong>: Composable 3D Value Maps for Robotic Manipulation with Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.05973">[Paper]</a> <a href="https://proceedings.mlr.press/v229/huang23b.html">[CoRL 2023]</a> <a href="https://github.com/huangwl18/VoxPoser">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VoxPoser turns language such as “stay away from this object” into composable 3D value maps over the observed scene. A language model generates code that queries a vision-language model for relevant entities and constructs maps for goals and constraints. A model-based planner uses the resulting maps to choose motion. This is a useful case for studying spatial grounding because the planner consumes explicit geometric fields whose quality depends on the underlying perception.</td><td valign="top">VoxPoser 把“避开这个物体”之类的语言约束转换成场景中可组合的三维价值地图。语言模型生成代码，通过视觉语言模型定位相关实体，再构建目标与约束地图，供运动规划器选择轨迹。其价值在于把空间语义变成规划器可直接使用的几何表示，地图的质量因此也受感知准确度影响。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[35] <strong>Code as Policies</strong>: Language Model Programs for Embodied Control &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10160591">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/google-research/google-research/tree/master/code_as_policies">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Code as Policies asks a language model to produce executable robot policy code using available perception and control APIs. The generated program can compose API calls, perform geometric computations, use loops and conditionals, and define missing helper functions recursively. It illustrates how a program can serve as the handoff from task reasoning to execution. The available APIs and their semantics still determine what the generated policy can do.</td><td valign="top">Code as Policies 让语言模型调用已有的感知与控制 API，生成可执行的机器人策略代码。生成的程序可以组合调用、做几何计算、使用分支和循环，还可以递归补全缺失的辅助函数。它展示了程序如何成为任务推理与物理执行之间的接口。策略能执行什么，仍取决于底层 API 的能力与语义。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[36] Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.016">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p016.html">[RSS 2023]</a> <a href="https://github.com/tonyzhaozh/act">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Introduces Action Chunking with Transformers for fine-grained bimanual manipulation using low-cost hardware. The interface emits short action sequences, making timing and overlap relevant at deployment.</td><td valign="top">用低成本硬件研究精细双臂操作，并用 Transformer 一次预测动作块。部署时需要处理动作序列的时序与重叠。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[43] <strong>An Unexpected Robot Policy</strong>: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.24170">[Paper]</a> <a href="https://github.com/RoboProbe/RoboProbe">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reports early robot-policy evaluations of GPT-6 Astra, including RoboDojo. It is relevant when comparing the same general-purpose model under different robot interfaces and task conditions.</td><td valign="top">报告 GPT-6 Astra 作为机器人策略的早期评测，包括 RoboDojo。可用于讨论同一通用模型在不同机器人接口和任务条件下的表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[44] <strong>Astranomy</strong>: An Empirical Study of GPT-6 Astra as a Native Robot Policy &nbsp;<a href="https://research.nvidia.com/labs/srl/projects/astranomy/">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies GPT-6 Astra as a native robot policy. It provides an empirical reference for separating what a model can output from what the robot interface and execution loop contribute.</td><td valign="top">研究 GPT-6 Astra 直接作为机器人策略的表现，为区分模型输出能力与机器人接口、执行闭环的贡献提供实验参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[45] <strong>Envisioning Agentic Robotics</strong>: A New Era of Robotic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[49] <strong>Fewer Tokens, Better Action</strong>: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.01939">[Paper]</a> <a href="https://github.com/DAGroup-PKU/PyRUA-Lean">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey discusses PyRUA-Lean as a persistent Python runtime that exposes robot primitives, perception tools, and visuomotor policies through callable interfaces. The model receives requested observations rather than a continuous dump of all available state. This case connects API design, observation bandwidth, and inference cost in a robot-use agent.</td><td valign="top">综述以 PyRUA-Lean 为例说明持久 Python 运行时如何把机器人动作原语、感知工具和视觉动作策略封装成可调用接口，并按需返回观测。这个案例把 API 粒度、观测带宽与 robot-use agent 的推理成本联系起来。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[50] Embodied First Exam &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.12177">[Paper]</a> <a href="https://github.com/mll-lab-nu/embodied-first-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied First Exam covers 456 Standard tasks, with 54 also tested in continuous simulation. The ManiGuard subset requires safe completion. Token usage and model prices provide task-level inference costs.</td><td valign="top">Embodied First Exam 包含 456 个标准任务，其中 54 个另做实时仿真测试。ManiGuard 子集要求全过程无违规且达成目标。结合令牌用量与模型价格可估计单任务推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[52] <strong>Harness VLA</strong>: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.08448">[Paper]</a> <a href="https://github.com/RLinf/RPent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Harness VLA uses agent-side memory and orchestration around a frozen VLA to make manipulation primitives more dependable. It offers a comparison where the policy stays fixed and the runtime changes.</td><td valign="top">Harness VLA 在冻结 VLA 的外围加入记忆与编排，以提高操作原语的可靠性，可作为固定策略、改变运行时的比较案例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[60] <strong>CaP-X</strong>: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation &nbsp;<a href="https://proceedings.mlr.press/v306/fu26u.html">[Paper]</a> <code>ICML 2026</code> <a href="https://github.com/capgym/cap-x">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CaP-X compares coding agents across three suites with 187 tasks, including seven core tasks. A 20-trial cube-stacking study reports total trial time, providing direct efficiency evidence for that setting.</td><td valign="top">CaP-X 的三个评测套件包含 187 个任务，其中七个是核心任务。堆方块子实验报告了 20 次试验的完整用时，为该条件下的执行效率提供直接证据。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[83] <strong>ReKep</strong>: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2409.01652">[Paper]</a> <a href="https://proceedings.mlr.press/v270/huang25g.html">[CoRL 2024]</a> <a href="https://github.com/huangwl18/ReKep">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Represents spatial and temporal task requirements as relational constraints over keypoints. The system solves for motions under these constraints and can update plans as observations change. This exposes the interface between semantic goals and geometric constraints that a downstream optimizer can evaluate.</td><td valign="top">ReKep 将任务的空间与时间要求表示为关键点间的关系约束，让运动求解器在这些约束下生成轨迹，并能随观测变化更新规划。它展示了如何在语义任务目标和优化器可计算的几何条件之间建立接口。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[85] <strong>SkiROS2</strong>: A Skill-Based Robot Control Platform for ROS &nbsp;<a href="https://doi.org/10.1109/IROS55552.2023.10342216">[Paper]</a> <code>IROS 2023</code> <a href="https://github.com/RobotLabLTH/SkiROS2">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SkiROS2 represents robot skills with explicit interfaces and conditions that support composition. The survey uses it to explain how declaring applicability and expected effects helps a runtime choose skills and check a handoff.</td><td valign="top">SkiROS2 通过带明确接口和条件的技能表示支持机器人技能组合。综述借此说明，声明技能的适用前提与预期效果，有助于运行时选取技能并核查技能交接条件。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[86] <strong>LLM+P</strong>: Empowering Large Language Models with Optimal Planning Proficiency &nbsp;<a href="https://doi.org/10.48550/arXiv.2304.11477">[Paper]</a> <a href="https://github.com/Cranial-XIX/llm-pddl">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LLM+P delegates formal planning to a classical planner after a language model translates the problem into symbolic form. It showcases explicit division of labor between translation and search.</td><td valign="top">LLM+P 让语言模型将任务转成符号表示，再把搜索交给经典规划器，明确划分了任务转换和形式化求解的职责。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[88] Executable Code Actions Elicit Better LLM Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2402.01030">[Paper]</a> <a href="https://proceedings.mlr.press/v235/wang24h.html">[ICML 2024]</a> <a href="https://github.com/xingyaoww/code-act">[Code]</a> <a href="https://huggingface.co/xingyaoww/CodeActAgent-Mistral-7b-v0.1/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CodeAct treats executable code as the interface for composing agent actions. It is a general tool-use reference for reasoning about expressive API sequences and runtime validation.</td><td valign="top">CodeAct 把可执行代码作为组合智能体动作的接口，可用于理解多步 API 调用的表达能力及运行验证需求。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[90] <strong>HexaShell</strong>: A Universal Harness for Robot Coding Agents in Simulation and the Real World &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.23479">[Paper]</a> <a href="https://github.com/HexaFuture/HexaShell">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">HexaShell is discussed as a code-execution harness for robot agents across simulation and hardware. It constrains the callable surface to a compact set of perception and motion operations. The survey uses it to illustrate how API scope shapes the expressiveness and verification burden of generated robot code.</td><td valign="top">HexaShell 是面向仿真和真机的机器人代码执行 Harness，将可调用接口收敛为紧凑的感知与运动工具集。综述借此讨论 API 暴露范围如何影响生成代码的表达能力与验证成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[91] Towards Long-Horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.13119">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies tool-aligned VLAs as callable components of long-horizon agents. The design is relevant to how high-level goals are passed down and progress is returned across the skill boundary.</td><td valign="top">研究把与工具接口对齐的 VLA 作为长时程智能体的可调用组件，关注高层目标如何下发，技能执行进度如何回传。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[92] <strong>AR-WAM</strong>: A Visual-Conditioned Agent-Ready World Action Model for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.23578">[Paper]</a> <a href="https://github.com/AR-WAM/AR-WAM">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AR-WAM explores a visually conditioned world-action model prepared for use by a robot agent. It illustrates how learned action generation can be exposed behind a callable interface.</td><td valign="top">AR-WAM 探索面向机器人智能体调用的视觉条件世界动作模型，展示如何通过接口暴露学习型动作生成能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[93] <strong>InteractVLA</strong>: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.22584">[Paper]</a> <a href="https://github.com/LingwuPro/InteractVLA">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">InteractVLA wraps a VLA policy in a two-way geometric interface. High-level components can steer the policy with end-effector guidance and receive reprojected action chunks to inspect spatial errors. It illustrates a middle ground between treating a policy as an opaque skill and asking a high-level model to emit every control target.</td><td valign="top">InteractVLA 将 VLA 封装为双向几何接口：高层模块可以下发末端执行器引导，并通过重投影后的动作块检查空间偏差。它介于把 VLA 当黑盒技能调用和让高层模型直接输出低层控制目标之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[94] <strong>Democratizing Robot-Use Agents</strong>: A Unified Harness with Open Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.01560">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey presents uni-robot-agent as an example of bringing heterogeneous robot capabilities under a common calling interface. Standardized parameter types, coordinate conventions, and feedback make substitution easier. The system still needs a way to express when a capability is physically applicable.</td><td valign="top">综述将 uni-robot-agent 作为统一异构机器人能力调用方式的案例。规范参数类型、坐标约定与反馈格式可以降低更换组件的成本；能力在什么物理条件下可用，仍需要接口显式描述。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[95] <strong>RegenHarness</strong>: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.27612">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RegenHarness uses execution evidence to gate changes made during recursive self-improvement. It illustrates placing verification between a proposed capability update and its deployment.</td><td valign="top">RegenHarness 用执行证据把关递归自改进产生的改动，将验证置于候选能力更新与部署之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[96] <strong>DynaHarness</strong>: A Dynamic Physical Harness for Self-Evolving Robot Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.40306">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DynaHarness studies a physical runtime that can change as its agent acquires capabilities. It provides a case for examining which interfaces must remain stable as orchestration evolves.</td><td valign="top">DynaHarness 研究随智能体能力增长而变化的物理运行时，可用于考察编排更新时哪些接口必须保持稳定。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[97] <strong>cuRobo</strong>: Parallelized Collision-Free Robot Motion Generation &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10160765">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/NVlabs/curobo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">cuRobo uses parallel computation to generate collision-free robot motions. It is a downstream solver example for harnesses that dispatch geometry and motion constraints.</td><td valign="top">cuRobo 用并行计算生成无碰撞机器人运动，是 Harness 将几何和运动约束派发给下层求解器的实例。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[98] Real-Time Execution of Action Chunking Flow Policies &nbsp;<a href="https://doi.org/10.52202/085713-1122">[Paper]</a> <a href="https://neurips.cc/virtual/2025/poster/117747">[NeurIPS 2025]</a> <a href="https://github.com/Physical-Intelligence/real-time-chunking-kinetix">[Simulation code]</a> <a href="https://console.cloud.google.com/storage/browser/rtc-assets/bc">[Simulation weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Addresses asynchronous execution by preparing future action chunks while the robot is still following the current one. It conditions generation on actions already committed, which helps connect overlapping chunks. It makes the action transition itself a design variable in continuous execution.</td><td valign="top">这项工作在机器人执行当前动作块时并行推理下一块，并以已经承诺执行的部分约束新块生成，从而处理相邻动作块的衔接。它把动作交接纳入实时执行设计，为比较模型时延之外的调度因素提供了一个实例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[99] <strong>VLMs are Native Action Models</strong>: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12832">[Paper]</a> <a href="https://github.com/General-Robo/EASG">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EASG projects action axes onto wrist-camera images. Depth estimates the distance to the nearest visible surface along the approach axis, grounding motion in metric units.</td><td valign="top">EASG 将动作轴投影到腕部相机图像，用深度估计沿接近轴到最近可见表面的实际距离，为动作提供尺度依据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[100] <strong>Know Your Body</strong>: A Harness for Direct and Self-Improving Robot Control with VLMs &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28530">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Know Your Body studies a harness for direct robot control by vision-language models and proposes experience-driven improvement. Its placement highlights embodiment-aware control interfaces.</td><td valign="top">Know Your Body 研究 VLM 直接控制机器人的 Harness，并纳入基于经验的改进，重点是让控制接口明确体现机器人本体能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[101] <strong>System 0.5</strong>: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes &nbsp;<a href="https://arxiv.org/abs/2612.08624">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">System 0.5 corrects individual commands between a frozen VLA and its controller to restore the intended motion of an action chunk.</td><td valign="top">System 0.5 在冻结的 VLA 与控制器之间逐条修正指令，使动作块尽量按预期执行。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[102] <strong>Sys0.5</strong>: Decoupling Action Generation from Physical Execution for Dexterous Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.19876">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Sys0.5 uses proprioception to adjust delayed joint targets. Its simulated hand-reorientation study separates physical tracking from action generation.</td><td valign="top">Sys0.5 用本体反馈调整延迟到达的关节目标，通过仿真手部重定向实验区分物理跟踪与动作生成。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[103] <strong>Emerge-Harness</strong>: Harnessing Skill-Specialized VLA for Robot Use Agent System &nbsp;<a href="https://arxiv.org/abs/2612.22178">[Paper]</a> <a href="https://github.com/EMERGE-Policy/EMERGE-Harness">[Code]</a> <a href="https://huggingface.co/THU-SIGS-EILAB/Emerge-Harness/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey discusses this system as Skill4Harness. It segments demonstrations into skills and exposes specialized VLA experts as separate tools.</td><td valign="top">综述以 Skill4Harness 介绍该系统。它按技能切分示范，让智能体分别调用面向特定技能的 VLA 专家。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[104] <strong>PreFlight</strong>: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies &nbsp;<a href="https://arxiv.org/abs/2612.12919">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PreFlight lets an agent review spatial references before execution and use them to guide a frozen VLA’s action sampling.</td><td valign="top">PreFlight 让智能体在执行前检查空间参照，再用这些参照引导冻结 VLA 采样动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[105] <strong>PICA</strong>: Make π₀.₅ Learn to Call Astra for Reliable and Efficient Robot Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.14117">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PICA trains a 50 Hz VLA to call Astra when it needs help with recovery. The fast policy decides when to bring slower visual reasoning into the control loop.</td><td valign="top">PICA 让以 50 Hz 运行的 VLA 在需要恢复时主动调用 Astra，由快速策略决定何时引入较慢的视觉推理。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[106] <strong>PyRUA-Coder 1.0</strong>: Towards a Real-Time Open-World Robot-Use Agent &nbsp;<a href="https://arxiv.org/abs/2612.17172">[Paper]</a> <a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder">[Code]</a> <a href="https://huggingface.co/DAGroup-PKU/PyRUA-Lean-Coder-v0.1-4B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PyRUA-Coder expresses spatial relations as coordinate calculations and temporal dependencies through the order of code operations.</td><td valign="top">PyRUA-Coder 用坐标计算表示空间关系，用程序操作顺序表示时间依赖。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[107] <strong>Lower Cost, Better Actions</strong>: ManipISA for Open-Weight Robot Agents &nbsp;<a href="https://arxiv.org/abs/2612.05002">[Paper]</a> <a href="https://github.com/Harbara-Ai/ManipISA">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ManipISA binds geometric commands to execution constraints and return values so a planner can inspect what a program did.</td><td valign="top">ManipISA 为几何指令绑定执行约束和返回值，供规划器检查程序的实际执行结果。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[108] <strong>CARIO</strong>: Coding Agents for Long-Horizon Mobile Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.10357">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines which robotic tools a coding agent needs for long-horizon mobile manipulation.</td><td valign="top">考察编码智能体完成长程移动操作所需的工具接口。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[109] <strong>Nav-RUA</strong>: A Robot-Use Agent for Generalized Navigation Tasks &nbsp;<a href="https://arxiv.org/abs/2612.20497">[Paper]</a> <a href="https://github.com/leilegelei1/nav-rua">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Nav-RUA defines navigation skills as procedures that invoke spatial tools through a shared MCP server.</td><td valign="top">Nav-RUA 把导航技能写成声明式流程，通过共享的 MCP 服务器调用空间工具。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[110] Introducing the Model Context Protocol &nbsp;<a href="https://www.anthropic.com/news/model-context-protocol">[Source]</a> <a href="https://github.com/modelcontextprotocol/servers">[Reference servers]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The Model Context Protocol standardizes how applications expose tools and resources to models. It offers an interface precedent for discovery and invocation across components in a robot runtime.</td><td valign="top">Model Context Protocol 规范应用如何向模型暴露工具和资源，为机器人运行时中的组件发现和调用提供接口参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[111] <strong>Make Code as Policy Great Again</strong>: Frontier Agents Write, Call, and Evolve Robot Tools &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.39018">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Separates the authoring and use of robot tools by frontier agents. It highlights how reusable programmatic capabilities can limit the amount of code regenerated during live execution.</td><td valign="top">区分前沿智能体编写机器人工具与在线调用工具的阶段，说明可复用程序能力如何减少实际执行中反复生成代码。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[112] <strong>Compile Once, Run Cheap</strong>: Frozen, Portable Skills for Embodied Agents, and What Recursive Self-Improvement Adds &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.25114">[Paper]</a> <a href="https://github.com/Orillusion/embodied-skill-rsi">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Compiles reusable robot skills before deployment so a runtime can execute frozen programs repeatedly. It gives a baseline for measuring whether additional online self-improvement justifies its cost.</td><td valign="top">在部署前编译可复用机器人技能，让运行时按需执行冻结程序，为衡量进一步在线自改进是否值得额外成本提供基线。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[113] <strong>Lento 1.0</strong>: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces &nbsp;<a href="https://arxiv.org/abs/2612.18627">[Paper]</a> <a href="https://github.com/RLinf/RPent/tree/dev/rpent-lento">[Code]</a> <a href="https://huggingface.co/RLinf/Lento-1.0/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Lento 1.0 limits the actions and observations exposed to a robot-use agent. Its interface illustrates how the choice of feedback affects what the agent can correct during execution.</td><td valign="top">Lento 1.0 精简机器人智能体可用的动作和观测接口，展示了反馈内容如何影响智能体在执行中发现并纠正偏差的能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[114] <strong>ANCHOR</strong>: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.02981">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ANCHOR maintains execution state outside the planner and updates it from verified outcomes of typed robot primitives.</td><td valign="top">ANCHOR 在规划器之外维护执行状态，按具有明确类型的动作原语返回的核验结果更新状态。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[115] <strong>Genie Master-Harness</strong>: An Embodied Continual Harness for Persistent Multi-Robot Work &nbsp;<a href="https://arxiv.org/abs/2612.06958">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Genie Master-Harness sends spatial guidance to a policy and returns physical feedback to the agent. Retained task state supports coordination and resumption across robots.</td><td valign="top">Genie Master-Harness 向策略传递空间引导，并把物理反馈返回智能体。保留的任务状态支持多机器人协调与任务续接。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[116] <strong>PLAMI</strong>: Efficient Robot Agents for Long-Horizon Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.19034">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PLAMI reports progress during long manipulation sequences. These reports help the planner decide when to spend another observation or model call on verification.</td><td valign="top">PLAMI 在长程操作中返回进度信息，帮助规划器判断何时值得追加观测或模型调用来核实结果。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[117] <strong>Embodied Skill Bench</strong>: Benchmarking How Well Agents with Embodied Skills Perform on Physical Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.16238">[Paper]</a> <a href="https://github.com/HanZhi306/EmbodiedSkill-Bench">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied Skill Bench examines how agents perform on physical tasks when offered embodied skills. It supports comparison of skill-library restrictions against more direct interfaces.</td><td valign="top">Embodied Skill Bench 考察智能体使用具身技能完成物理任务的表现，可比较限定技能库的接口与更直接的动作接口。</td></tr>
</table>
</details>

**Additional reading.** These papers are outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;<strong>SuperServo</strong>: How Can Precise System 0 Empower System 2 for Robotics? &nbsp;<a href="https://arxiv.org/abs/2612.28275">[Paper]</a> <a href="https://github.com/JIAjindou/SuperServo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SuperServo tracks timed waypoints between planning decisions. In simulated block transfer with Skydive, the authors compare controllers using the same click interface and time the interval from the first click to retraction.</td><td valign="top">SuperServo 在两次规划之间跟踪带时间的路径点。在 Skydive 仿真搬块实验中，作者固定点击接口，比较不同控制器从首次点击到机械臂回撤的用时。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;What Makes a Good Harness for Robot-Use Agents? &nbsp;<a href="https://arxiv.org/abs/2612.38661">[Paper]</a> &nbsp;<a href="https://github.com/HenryLiu0405/robo-pi">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Robo-Pi can run a Python controller while the model reasons. The controller holds exclusive access to the motion interface until it finishes or is stopped.</td><td valign="top">Robo-Pi 可在模型推理期间运行 Python 控制器。控制器独占运动接口，直至执行完毕或被停止。</td></tr>
</table>
</details>

</details>

<a name="sec-3-3"></a>
<a name="perception-and-observation-contracts"></a>

<details>
<summary><strong>3.3 Perception grounding and observation contracts</strong></summary>

Sensor readings become useful for control when the harness relates them to the robot’s frame of reference and the intended action. It can supply geometry or contact cues in advance, request them on demand or change the viewpoint. Timestamps, calibration and confidence help determine when the robot needs a fresh observation.

<details>
<summary><code>2026</code> &nbsp;[45] <strong>Envisioning Agentic Robotics</strong>: A New Era of Robotic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[50] Embodied First Exam &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.12177">[Paper]</a> <a href="https://github.com/mll-lab-nu/embodied-first-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied First Exam covers 456 Standard tasks, with 54 also tested in continuous simulation. The ManiGuard subset requires safe completion. Token usage and model prices provide task-level inference costs.</td><td valign="top">Embodied First Exam 包含 456 个标准任务，其中 54 个另做实时仿真测试。ManiGuard 子集要求全过程无违规且达成目标。结合令牌用量与模型价格可估计单任务推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[61] <strong>Seeing Is Not Reaching</strong>: Instruction Shortcuts Override Visual Grounding in Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.32206">[Paper]</a> <a href="https://github.com/QZhang2111/psg">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Investigates cases in which VLA policies rely on instruction cues in ways that override visual grounding. This motivates counterfactual scene and instruction changes when auditing whether a robot actually observed the target.</td><td valign="top">研究 VLA 利用指令捷径、使视觉落地失效的现象，提示评测可独立改变场景和指令，检验机器人是否真的观察到目标。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[95] <strong>RegenHarness</strong>: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.27612">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RegenHarness uses execution evidence to gate changes made during recursive self-improvement. It illustrates placing verification between a proposed capability update and its deployment.</td><td valign="top">RegenHarness 用执行证据把关递归自改进产生的改动，将验证置于候选能力更新与部署之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[96] <strong>DynaHarness</strong>: A Dynamic Physical Harness for Self-Evolving Robot Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.40306">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DynaHarness studies a physical runtime that can change as its agent acquires capabilities. It provides a case for examining which interfaces must remain stable as orchestration evolves.</td><td valign="top">DynaHarness 研究随智能体能力增长而变化的物理运行时，可用于考察编排更新时哪些接口必须保持稳定。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[99] <strong>VLMs are Native Action Models</strong>: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12832">[Paper]</a> <a href="https://github.com/General-Robo/EASG">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EASG projects action axes onto wrist-camera images. Depth estimates the distance to the nearest visible surface along the approach axis, grounding motion in metric units.</td><td valign="top">EASG 将动作轴投影到腕部相机图像，用深度估计沿接近轴到最近可见表面的实际距离，为动作提供尺度依据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[100] <strong>Know Your Body</strong>: A Harness for Direct and Self-Improving Robot Control with VLMs &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28530">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Know Your Body studies a harness for direct robot control by vision-language models and proposes experience-driven improvement. Its placement highlights embodiment-aware control interfaces.</td><td valign="top">Know Your Body 研究 VLM 直接控制机器人的 Harness，并纳入基于经验的改进，重点是让控制接口明确体现机器人本体能力。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[118] <strong>PIVOT</strong>: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs &nbsp;<a href="https://doi.org/10.48550/arXiv.2402.07872">[Paper]</a> <a href="https://proceedings.mlr.press/v235/nasiriany24a.html">[ICML 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PIVOT iteratively marks candidate spatial actions in images and asks a VLM to refine the choice. It grounds language-level judgment without asking the model to output raw coordinates directly.</td><td valign="top">PIVOT 在图像上反复标记候选空间动作，并让 VLM 逐步细化选择，使语言层判断可以落地为坐标相关动作。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[119] <strong>MOKA</strong>: Open-World Robotic Manipulation through Mark-Based Visual Prompting &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.062">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p062.html">[RSS 2024]</a> <a href="https://github.com/moka-manipulation/moka">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MOKA uses marks over visual observations to express manipulation candidates to a VLM. It provides a visual interface for locating targets and selecting actions in open-world scenes.</td><td valign="top">MOKA 通过图像标记把候选操作呈现给 VLM，为开放场景中的目标定位与动作选择提供可视接口。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[120] <strong>Toward Agentic Robotics</strong>: A Large-Scale Study of Harness Design for Robot-Use Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.34778">[Paper]</a> <a href="https://github.com/google-research/x-as-policies">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">This study examines harness design for robot-use agents. The survey places it alongside controlled comparisons of action abstraction, exposed APIs, and execution protocols, treating these interface choices as variables to report alongside the foundation model.</td><td valign="top">这项研究系统考察 robot-use agent 的 Harness 设计。综述把它与动作抽象层级、开放 API 和执行协议的对照研究放在一起，强调比较系统时应与基础模型一起报告这些接口变量。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[121] <strong>RoboPoint</strong>: A Vision-Language Model for Spatial Affordance Prediction in Robotics &nbsp;<a href="https://doi.org/10.48550/arXiv.2406.10721">[Paper]</a> <a href="https://proceedings.mlr.press/v270/yuan25c.html">[CoRL 2024]</a> <a href="https://github.com/wentaoyuan/RoboPoint">[Code]</a> <a href="https://huggingface.co/wentao-yuan/robopoint-v1-vicuna-v1.5-13b/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboPoint predicts spatial affordances from language and images. It provides a perception signal that can be converted into target points for downstream planning or control.</td><td valign="top">RoboPoint 根据图像和语言预测空间可供性，为下游规划或控制提供可转成目标点的感知信号。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[122] <strong>AnyGrasp</strong>: Robust and Efficient Grasp Perception in Spatial and Temporal Domains &nbsp;<a href="https://doi.org/10.1109/TRO.2023.3281153">[Paper]</a> <code>IEEE T-RO 2023</code> <a href="https://github.com/graspnet/anygrasp_sdk">[SDK]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AnyGrasp estimates feasible grasp poses from spatial observations and considers their temporal consistency. It is a component-level example of converting object observations to manipulation candidates.</td><td valign="top">AnyGrasp 根据空间观测估计可行抓取位姿，并考虑时间一致性，是把物体观测转成抓取候选的组件实例。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[123] <strong>Reactive Diffusion Policy</strong>: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.052">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p052.html">[RSS 2025]</a> <a href="https://github.com/xiaoxiaoxh/reactive_diffusion_policy">[Source]</a> <a href="https://huggingface.co/WendiChen/reactive_diffusion_policy_model/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reactive Diffusion Policy combines slower visual action generation with faster tactile feedback during contact. It illustrates coordination across sensing and control rates within a skill.</td><td valign="top">Reactive Diffusion Policy 将较慢的视觉动作生成与较快的触觉反馈结合，用于说明单个技能内部也需要协调不同感知和控制频率。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[124] <strong>Contact Harness</strong>: Enabling VLM Agents to Perform Contact-Rich Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.29377">[Paper]</a> <a href="https://github.com/NTUMARS/Contact-Harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Contact Harness is discussed in the setting of contact-rich manipulation, where visual evidence alone can miss important interaction state. It motivates exposing contact-relevant observations and adapting an action while it is in progress.</td><td valign="top">Contact Harness 面向富接触操作，视觉观测可能无法充分反映当前交互状态。这个案例说明为何需要向运行时暴露与接触有关的证据，并根据执行中的反馈调整动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[125] <strong>ToaSt</strong>: Touch as a State for Agentic Robot Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.10533">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ToaSt converts tactile images into a compact contact state that both a language model and a running program can inspect.</td><td valign="top">ToaSt 把触觉图像压缩为接触状态，语言模型可以读取，程序也可据此判断分支。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[126] <strong>MobileRUA</strong>: An Agent Framework for Household Mobile Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.14377">[Paper]</a> <a href="https://github.com/kaname-madoka18/MobileRUA">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MobileRUA projects both arms’ reachable regions onto the head-camera view to help select a stance and an arm before manipulation.</td><td valign="top">MobileRUA 把双臂各自的可达区域投影到头部相机视图，帮助机器人在操作前选择站位和手臂。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[127] <strong>Grounding DINO</strong>: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection &nbsp;<a href="https://doi.org/10.1007/978-3-031-72970-6_3">[Paper]</a> <code>ECCV 2024</code> <a href="https://github.com/IDEA-Research/GroundingDINO">[Code]</a> <a href="https://huggingface.co/ShilongLiu/GroundingDINO/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Grounding DINO uses language prompts for open-set object detection. It is a perception building block for matching a task’s named entities to image regions.</td><td valign="top">Grounding DINO 用语言提示做开放集目标检测，可把任务中指定的物体与图像区域关联起来。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[128] <strong>SAM 2</strong>: Segment Anything in Images and Videos &nbsp;<a href="https://doi.org/10.48550/arXiv.2408.00714">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/30219">[ICLR 2025]</a> <a href="https://github.com/facebookresearch/sam2">[Code]</a> <a href="https://huggingface.co/facebook/sam2-hiera-large/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SAM 2 segments objects in images and videos with promptable masks. It can provide consistent object regions for monitoring and downstream spatial interfaces.</td><td valign="top">SAM 2 根据提示在图像和视频中分割目标，为执行监测及下游空间接口提供物体区域。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[129] <strong>CoTracker3</strong>: Simpler and Better Point Tracking by Pseudo-Labelling Real Videos &nbsp;<a href="https://doi.org/10.1109/ICCV51701.2025.00568">[Paper]</a> <a href="https://openaccess.thecvf.com/content/ICCV2025/html/Karaev_CoTracker3_Simpler_and_Better_Point_Tracking_by_Pseudo-Labelling_Real_Videos_ICCV_2025_paper.html">[ICCV 2025]</a> <a href="https://github.com/facebookresearch/co-tracker">[Code]</a> <a href="https://huggingface.co/facebook/cotracker3/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CoTracker3 tracks points over video and improves tracking through pseudo-labeling real footage. Such tracks can help a runtime monitor whether important scene features moved during execution.</td><td valign="top">CoTracker3 跨视频帧追踪点，并用真实视频伪标签改进追踪，可辅助判断执行期间关键场景特征是否发生位移。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[130] Depth Anything V2 &nbsp;<a href="https://doi.org/10.52202/079017-0688">[Paper]</a> <a href="https://neurips.cc/virtual/2024/poster/94431">[NeurIPS 2024]</a> <a href="https://github.com/DepthAnything/Depth-Anything-V2">[Code]</a> <a href="https://huggingface.co/depth-anything/Depth-Anything-V2-Large/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Depth Anything V2 estimates depth from images. Its output is a building block for geometry-aware observation, with deployment requiring attention to the depth variant and its scale.</td><td valign="top">Depth Anything V2 从图像估计深度，为带几何信息的观测提供组件，实际部署需留意模型版本及输出尺度。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[131] <strong>FoundationPose</strong>: Unified 6D Pose Estimation and Tracking of Novel Objects &nbsp;<a href="https://doi.org/10.1109/CVPR52733.2024.01692">[Paper]</a> <code>CVPR 2024</code> <a href="https://github.com/NVlabs/FoundationPose">[Source]</a> <a href="https://drive.google.com/drive/folders/1DFezOAD0oD1BblsXVxqDsl8fj0qzB82i?usp=sharing">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FoundationPose estimates and tracks six-degree-of-freedom poses of novel objects. It supports exposing position and orientation, rather than only category labels, to manipulation skills.</td><td valign="top">FoundationPose 估计并跟踪新物体的六自由度位姿，可向操作技能提供位置和朝向信息。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[132] <strong>TIGeR</strong>: Tool-Integrated Geometric Reasoning in Vision-Language Models for Robotics &nbsp;<a href="https://doi.org/10.1109/ICRA57385.2026.11696750">[Paper]</a> <code>ICRA 2026</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TIGeR studies adding geometric tools to VLM reasoning for robotics. It is an example of delegating spatial computation to specialized components while retaining higher-level semantic reasoning.</td><td valign="top">TIGeR 研究将几何工具接入机器人的 VLM 推理，展示如何把空间计算委派给专用组件，同时保留高层语义推理。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[133] <strong>SayPlan</strong>: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning &nbsp;<a href="https://proceedings.mlr.press/v229/rana23a.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayPlan grounds language-model planning in a 3D scene graph. It lets planning reason over spatially organized objects and locations instead of holding every observation directly in text context.</td><td valign="top">SayPlan 将语言模型规划落地到三维场景图，让规划器围绕有空间组织的物体与位置推理，无需把全部观测直接放进文本上下文。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[134] Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning &nbsp;<a href="https://arxiv.org/abs/2612.07823">[Paper]</a> <a href="https://github.com/yangxianbin666/Affordharness">[AAAI 2027 · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AffordHarness seeks additional views when a fixed image leaves several possible interaction regions ambiguous.</td><td valign="top">当固定视角下有多个难以区分的交互区域时，AffordHarness 主动获取补充视图。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[135] <strong>ViewLA</strong>: Recovering Frozen VLA Performance through Active Camera Control &nbsp;<a href="https://arxiv.org/abs/2612.14488">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Moves the camera to restore the view geometry expected by a frozen policy.</td><td valign="top">主动移动相机，恢复冻结策略熟悉的视角几何关系。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[136] <strong>Bayesian-RUA</strong>: Posterior-Guided Epistemic Control Across Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.22791">[Paper]</a> <a href="https://github.com/DataArcTech/Bayesian-RUA">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Bayesian-RUA combines depth calibration with belief tracking to revise uncertain spatial estimates during simulated manipulation.</td><td valign="top">Bayesian-RUA 在仿真操作中结合深度校准与信念跟踪，更新不确定的空间估计。</td></tr>
</table>
</details>

</details>

<a name="sec-3-4"></a>

<details>
<summary><strong>3.4 Embodiment abstraction and sim–real backend interfaces</strong></summary>

A shared interface can hide differences in where state estimates come from, how rotations are encoded or whether a target is absolute or relative. Moving between simulation and hardware also changes access to ground truth, clock control and resets. Replaying recorded commands can reveal how closely simulated motion matches the physical robot.

<details>
<summary><code>2026</code> &nbsp;[47] <strong>RT-Safe</strong>: Benchmarking Agent Safety in Real-Time Embodied Environment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09294">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-Safe assesses agent safety in a real-time embodied setting. Its emphasis is the interaction between reasoning delay and physical risk while the environment continues to evolve.</td><td valign="top">RT-Safe 在实时具身环境中评测智能体安全，关注环境持续变化时推理延迟如何影响物理风险。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[50] Embodied First Exam &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.12177">[Paper]</a> <a href="https://github.com/mll-lab-nu/embodied-first-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied First Exam covers 456 Standard tasks, with 54 also tested in continuous simulation. The ManiGuard subset requires safe completion. Token usage and model prices provide task-level inference costs.</td><td valign="top">Embodied First Exam 包含 456 个标准任务，其中 54 个另做实时仿真测试。ManiGuard 子集要求全过程无违规且达成目标。结合令牌用量与模型价格可估计单任务推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[75] <strong>Robot Operating System 2</strong>: Design, Architecture, and Uses in the Wild &nbsp;<a href="https://doi.org/10.1126/scirobotics.abm6074">[Paper]</a> <code>Sci. Robot. 2022</code> <a href="https://github.com/ros2/ros2">[ROS 2 source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ROS 2 describes a robotics middleware architecture for distributed components. It is an infrastructure reference for transport, integration, and execution boundaries across harness components.</td><td valign="top">ROS 2 介绍面向分布式机器人组件的中间件架构，为 Harness 组件之间的通信、集成和执行边界提供基础设施参照。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[110] Introducing the Model Context Protocol &nbsp;<a href="https://www.anthropic.com/news/model-context-protocol">[Source]</a> <a href="https://github.com/modelcontextprotocol/servers">[Reference servers]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The Model Context Protocol standardizes how applications expose tools and resources to models. It offers an interface precedent for discovery and invocation across components in a robot runtime.</td><td valign="top">Model Context Protocol 规范应用如何向模型暴露工具和资源，为机器人运行时中的组件发现和调用提供接口参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[137] <strong>MagicSim</strong>: A Unified Infrastructure for Executable Embodied Interaction &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.17511">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MagicSim provides shared simulation infrastructure for executable embodied interaction. It is relevant to defining how agent actions, world state, and environments connect through a common interface.</td><td valign="top">MagicSim 为可执行具身交互提供仿真基础设施，关联智能体动作、世界状态和环境通过共同接口接入的问题。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[138] <strong>EVA-Client</strong>: A Unified Data Collection, Inference, and Deployment Framework for Embodied Policies on Real Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.02646">[Paper]</a> <a href="https://github.com/Noietch/EVA-CLIENT">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EVA-Client unifies data collection, inference, and deployment for real-robot policies. It illustrates the practical interfaces needed to move between logging, training inputs, and online execution.</td><td valign="top">EVA-Client 统一真机策略的数据采集、推理与部署，展示日志记录、训练输入和在线执行之间所需的实际接口。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[139] <strong>MujocoROS2Control</strong>: Seamless MuJoCo Integration with ROS 2 for Robot Simulation and Control &nbsp;<a href="https://doi.org/10.21105/joss.09140">[Paper]</a> <code>JOSS 2025</code> <a href="https://github.com/dfki-ric/mujoco_ros2_control">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MujocoROS2Control connects MuJoCo simulation with ROS 2 control infrastructure. It exemplifies keeping a familiar control interface while replacing the execution backend with a simulator.</td><td valign="top">MujocoROS2Control 将 MuJoCo 接入 ROS 2 控制基础设施，展示如何保留控制接口并把执行后端替换为仿真器。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[140] <strong>vla-eval</strong>: A Unified Evaluation Harness for Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2603.13966">[Paper]</a> <a href="https://github.com/allenai/vla-evaluation-harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">vla-eval standardizes policy serving across 14 containerized suites. Observation preprocessing and action parsing can change reported results. Batch timing provides only partial evidence of execution efficiency.</td><td valign="top">vla-eval 为 14 套容器化评测提供统一策略服务接口。观测预处理和动作解析都可能改变评测结果，批量计时只能部分反映执行效率。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[141] Demonstrating GPU Parallelized Robot Simulation and Rendering for Generalizable Embodied AI with ManiSkill3 &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.021">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p021.html">[RSS 2025]</a> <a href="https://github.com/mani-skill/ManiSkill">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ManiSkill3 provides GPU-parallel simulation and rendering, manipulation tasks, and baselines for reinforcement and imitation learning. Running many environments enables controlled comparisons under varied task and scene conditions. For harness research, it provides a substrate for repeatable experiments. Timing and real-hardware fidelity depend on how the simulator and the evaluation protocol are configured.</td><td valign="top">ManiSkill3 提供 GPU 并行仿真与渲染、机器人操作任务，以及强化学习和模仿学习基线。大量并行环境便于在不同任务与场景条件下做受控对比。对 Harness 研究来说，它提供了可重复实验的基础设施，时序与真机保真度则取决于仿真配置和评测协议。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[142] <strong>ActiveBench</strong>: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait &nbsp;<a href="https://arxiv.org/abs/2612.04350">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ActiveBench keeps the environment, sensors and drone on the same simulation clock while a reconstruction planner computes.</td><td valign="top">ActiveBench 在重建规划器计算时让环境、传感器与无人机按同一仿真时钟推进。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[143] <strong>RoboClock</strong>: A Unified Benchmark for Time-Aware Robotic Intelligence &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.32233">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies robotic intelligence under time-aware evaluation rather than treating model deliberation as free time. Its framing is useful for measuring how inference delay and changing observations affect behavior when the environment continues to evolve. Timing settings should accompany success rates so results can be interpreted across runtimes.</td><td valign="top">RoboClock 将时间纳入机器人评测，考察环境持续变化时推理延迟与观测变化如何影响执行。它适合用于比较实时运行机制。报告成功率时应写明时钟设置，否则难以判断运行时差异究竟来自模型还是评测条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[144] <strong>RoboColiseum</strong>: Co-evolution of Simulation, Evaluation, and Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.27042">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboColiseum compares real and simulated results across 22 calibrated pairs. Its composite score combines progress with a budget-dependent completion bonus, so the full success rate cannot be recovered from the leaderboard.</td><td valign="top">RoboColiseum 对照 22 组经过校准的真机与仿真结果。榜单将进度和受预算影响的完成奖励合并计分，无法单独读出整项任务成功率。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;<strong>XR-Harness</strong>: Unified Embodiment Primitives for Physical Foundation Models &nbsp;<a href="https://arxiv.org/abs/2612.26417">[Paper]</a> &nbsp;<a href="https://github.com/X-Square-Robot/xr-harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">XR-Harness can attach the expected contract and hardware binding to a command. The dispatch gate rejects the command if the binding has changed since discovery.</td><td valign="top">XR-Harness 允许命令携带预期契约和硬件绑定信息。若能力发现后绑定发生变化，系统在派发前拒绝过期命令。</td></tr>
</table>
</details>

</details>

<a name="sec-4"></a>
<a name="runtime-orchestration-and-task-continuity"></a>

## §4 &nbsp; Runtime orchestration and task continuity

> **As a task unfolds, the harness must keep track of what the robot has achieved and check whether the next action is still feasible.**

The robot’s own movements and changes in its surroundings can invalidate earlier assumptions. To keep each decision grounded in the current situation, the harness tracks active skills, recent observations and verified progress. Planning, skill execution and low-level control run at different rates, so the harness also uses this information to schedule actions and coordinate handoffs.

While an action is running, the harness monitors it for deviations. Afterward, it checks whether the action produced the intended physical effect. If something goes wrong, this evidence helps the harness identify which steps are affected and which results it can retain. It can then retry the action, restore a missing precondition or revise the remaining plan.

<p align="center">
  <a href="figure/fig04-orchestration.png?raw=true"><img src="figure/fig04-orchestration.png" width="100%" alt="Skill progress and contact events feed a shared record of active calls, observations, execution history and verified progress. The harness checks physical preconditions before a handoff."></a>
</p>

**Fig. 4 · Runtime orchestration across timescales.** System 2 responds to events while System 1 runs skills asynchronously and System 0 tracks control targets continuously. System 2 can also send targets directly to System 0. A contact event can change how the harness interprets a skill report and whether it allows the next skill to start.

<a name="sec-4-1"></a>
<a name="state-and-context-organization"></a>

<details>
<summary><strong>4.1 Runtime state and context organization</strong></summary>

Runtime state records task dependencies, active skills and the evidence behind completed steps. The harness selects a smaller context for each decision and revisits observations as they age. A pose estimate may remain useful for a fixture on a bench but quickly become unreliable for a part on a conveyor.

<details>
<summary><code>2025</code> &nbsp;[18] <strong>π₀</strong>: A Vision-Language-Action Flow Model for General Robot Control &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.010">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p010.html">[RSS 2025]</a> <a href="https://github.com/Physical-Intelligence/openpi">[Code]</a> <a href="https://console.cloud.google.com/storage/browser/openpi-assets/checkpoints/pi0_base">[Base weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">π₀ generates continuous robot action sequences with a flow-based vision-language-action policy trained across robot data. It provides a model-level baseline for comparing scheduling and validation layers.</td><td valign="top">π₀ 使用基于流匹配的视觉–语言–动作策略生成连续动作序列，可作为比较外部调度与结果验证机制的模型基线。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[36] Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.016">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p016.html">[RSS 2023]</a> <a href="https://github.com/tonyzhaozh/act">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Introduces Action Chunking with Transformers for fine-grained bimanual manipulation using low-cost hardware. The interface emits short action sequences, making timing and overlap relevant at deployment.</td><td valign="top">用低成本硬件研究精细双臂操作，并用 Transformer 一次预测动作块。部署时需要处理动作序列的时序与重叠。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[45] <strong>Envisioning Agentic Robotics</strong>: A New Era of Robotic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.18359">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Organizes robotic systems into task-level reasoning, execution of delegated skills, and continuous low-level control. The survey adopts this functional separation to locate context construction, capability dispatch, and state updates. It also makes clear which layer is independently present in a system or benchmark.</td><td valign="top">这项工作把机器人系统拆成任务级推理、委派技能执行和连续低层控制。综述据此定位上下文构建、能力派发与状态更新，也用这套层级判断系统或基准是否真正包含独立的高层推理。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[87] <strong>ProgPrompt</strong>: Generating Situated Robot Task Plans Using Large Language Models &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10161317">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/NVlabs/progprompt-vh">[VirtualHome code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ProgPrompt expresses situated plans in a program-like format using actions, objects, and checks. The representation gives runtime execution explicit places to validate state or react to failure.</td><td valign="top">ProgPrompt 用带动作、对象和检查条件的程序形式表示情境计划，使运行时能明确验证状态、处理失败。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[95] <strong>RegenHarness</strong>: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.27612">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RegenHarness uses execution evidence to gate changes made during recursive self-improvement. It illustrates placing verification between a proposed capability update and its deployment.</td><td valign="top">RegenHarness 用执行证据把关递归自改进产生的改动，将验证置于候选能力更新与部署之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[96] <strong>DynaHarness</strong>: A Dynamic Physical Harness for Self-Evolving Robot Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.40306">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DynaHarness studies a physical runtime that can change as its agent acquires capabilities. It provides a case for examining which interfaces must remain stable as orchestration evolves.</td><td valign="top">DynaHarness 研究随智能体能力增长而变化的物理运行时，可用于考察编排更新时哪些接口必须保持稳定。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[99] <strong>VLMs are Native Action Models</strong>: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12832">[Paper]</a> <a href="https://github.com/General-Robo/EASG">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EASG projects action axes onto wrist-camera images. Depth estimates the distance to the nearest visible surface along the approach axis, grounding motion in metric units.</td><td valign="top">EASG 将动作轴投影到腕部相机图像，用深度估计沿接近轴到最近可见表面的实际距离，为动作提供尺度依据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[124] <strong>Contact Harness</strong>: Enabling VLM Agents to Perform Contact-Rich Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.29377">[Paper]</a> <a href="https://github.com/NTUMARS/Contact-Harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Contact Harness is discussed in the setting of contact-rich manipulation, where visual evidence alone can miss important interaction state. It motivates exposing contact-relevant observations and adapting an action while it is in progress.</td><td valign="top">Contact Harness 面向富接触操作，视觉观测可能无法充分反映当前交互状态。这个案例说明为何需要向运行时暴露与接触有关的证据，并根据执行中的反馈调整动作。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[133] <strong>SayPlan</strong>: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning &nbsp;<a href="https://proceedings.mlr.press/v229/rana23a.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayPlan grounds language-model planning in a 3D scene graph. It lets planning reason over spatially organized objects and locations instead of holding every observation directly in text context.</td><td valign="top">SayPlan 将语言模型规划落地到三维场景图，让规划器围绕有空间组织的物体与位置推理，无需把全部观测直接放进文本上下文。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[145] <strong>Memory Without Curation</strong>: Learning Multi-Stream Latent Memory for Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.14406">[Paper]</a> <a href="https://github.com/amazon-far/imprint">[Code]</a> <a href="https://huggingface.co/Amazon-FAR/imprint_models/tree/main">[Simulation weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies learned multi-stream latent memory for robot policies. It provides a model-side alternative to explicitly curated episode summaries and invites comparisons of what each representation retains.</td><td valign="top">研究用于机器人策略的多流潜在记忆，为人工整理任务摘要提供模型侧替代方案，也便于比较两类表征分别保留的信息。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[146] <strong>MessyMem</strong>: Learning-from-Doing Memory for Mobile Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.15976">[Paper]</a> <a href="https://openreview.net/forum?id=GqqwqejrTq">[CoRL 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MessyMem examines memory built from the agent&#x27;s own mobile manipulation experience. It offers a case for indexing prior outcomes for later use and deciding whether a past episode is relevant to an altered scene or a new task.</td><td valign="top">MessyMem 探索从移动操作智能体自身的任务经历中构建记忆。它提供了一个研究实例：如何索引过去的运行结果，以及如何判断某段经验对于变化后的场景或新任务仍然有用。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[147] <strong>ContextFlow</strong>: Hierarchical Task-State Alignment for Long-Horizon Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.19314">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ContextFlow organizes long-horizon execution around hierarchical task state and aligns context with the active stage. The survey uses it to motivate giving the planner state that reflects current dependencies and progress, with recent evidence taking precedence when earlier context becomes stale.</td><td valign="top">ContextFlow 围绕层级任务状态组织长时程执行，并让上下文与当前任务阶段对齐。综述借此说明，提供给规划器的状态应该反映当前依赖与进展，旧上下文失效时应更新对应证据。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[148] <strong>Hydra</strong>: A Real-Time Spatial Perception System for 3D Scene Graph Construction and Optimization &nbsp;<a href="https://doi.org/10.15607/RSS.2022.XVIII.050">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss18/p050.html">[RSS 2022]</a> <a href="https://github.com/MIT-SPARK/Hydra">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Hydra incrementally builds and optimizes a hierarchical 3D scene graph from spatial observations. It illustrates how a runtime can maintain geometry and semantics as the robot moves.</td><td valign="top">Hydra 从空间观测增量构建和优化分层三维场景图，展示机器人移动期间如何维护几何和语义状态。</td></tr>
</table>
</details>

<details>
<summary><code>2021</code> &nbsp;[149] <strong>SceneGraphFusion</strong>: Incremental 3D Scene Graph Prediction from RGB-D Sequences &nbsp;<a href="https://doi.org/10.1109/CVPR46437.2021.00743">[Paper]</a> <code>CVPR 2021</code> <a href="https://github.com/ShunChengWu/3DSSG">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SceneGraphFusion updates object and relationship predictions as RGB-D observations arrive. It provides an example of keeping a structured world model current without rebuilding it on every frame.</td><td valign="top">SceneGraphFusion 随 RGB-D 观测到达更新物体与关系预测，展示不必逐帧重建即可维护结构化世界状态的方法。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[150] <strong>GraphGit</strong>: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling &nbsp;<a href="https://arxiv.org/abs/2612.13192">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Versions the scene graph so changes to manipulation state can be checked.</td><td valign="top">用场景图版本记录操作状态变化，支持回查与核验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[151] <strong>ADM-Planner</strong>: LLM-Guided Long-Horizon Planning for Mobile Manipulators with Attention-Enhanced Dynamic Memory &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.29212">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ADM-Planner combines language-guided planning with dynamic memory for a mobile manipulator. Its relevance is selecting prior context that helps plan the current subtask over a long horizon.</td><td valign="top">ADM-Planner 将语言引导规划和动态记忆用于移动操作，重点是从较长的执行历史筛选对当前子任务有用的上下文。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[152] Visual Language Maps for Robot Navigation &nbsp;<a href="https://doi.org/10.1109/ICRA48891.2023.10160969">[Paper]</a> <code>ICRA 2023</code> <a href="https://github.com/vlmaps/vlmaps">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Visual Language Maps attaches semantic features to a spatial map so robots can interpret navigation requests. It illustrates a queryable observation interface for language-conditioned movement.</td><td valign="top">Visual Language Maps 把语义特征映射到空间地图，使机器人可以解释语言导航指令，提供可查询的定位和观测接口。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[153] <strong>ConceptFusion</strong>: Open-set Multimodal 3D Mapping &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.066">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p066.html">[RSS 2023]</a> <a href="https://github.com/concept-fusion/concept-fusion">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ConceptFusion fuses open-set multimodal features into a 3D map so downstream modules can query a scene using semantic cues. It illustrates how a persistent representation can support richer observation queries than exposing individual camera frames alone.</td><td valign="top">ConceptFusion 把开放集多模态特征融合进三维地图，使下游模块能够按语义线索查询场景。它说明持久空间表征可以提供比逐帧图像更丰富的观测接口。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[154] <strong>ConceptGraphs</strong>: Open-Vocabulary 3D Scene Graphs for Perception and Planning &nbsp;<a href="https://doi.org/10.1109/ICRA57147.2024.10610243">[Paper]</a> <code>ICRA 2024</code> <a href="https://github.com/concept-graphs/concept-graphs">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ConceptGraphs builds an object-centric 3D map from posed RGB-D frames. It segments candidate objects, associates their semantic features and 3D observations across views, and represents the objects and relationships as a graph. In the survey, it is an example of an observation representation that lets planning query named objects and spatial relations. A runtime using the graph must still decide when changes in the scene require refreshed observations.</td><td valign="top">ConceptGraphs 从带位姿的 RGB-D 帧构建以物体为中心的三维地图。系统分割候选物体，将不同视角中的三维观测与语义特征关联，再用图表示物体及其关系。对 Harness 而言，这类观测接口让规划器可以查询物体和空间关系。场景发生变化后何时需要刷新观测，仍由运行时决定。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[155] <strong>Clio</strong>: Real-Time Task-Driven Open-Set 3D Scene Graphs &nbsp;<a href="https://doi.org/10.1109/LRA.2024.3451395">[Paper]</a> <code>IEEE RA-L 2024</code> <a href="https://github.com/MIT-SPARK/Clio">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Clio builds open-set 3D scene graphs around task-relevant entities in real time. It illustrates how the active task can determine the granularity of the spatial state used for planning.</td><td valign="top">Clio 实时围绕任务相关实体构建开放集三维场景图，展示当前任务如何决定规划所需的空间状态粒度。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[156] Self-Refining Scene Memory toward Open-World Robot Autonomy &nbsp;<a href="https://arxiv.org/abs/2612.09451">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SMART updates an object–region graph and selects additional viewpoints to resolve uncertain object locations.</td><td valign="top">SMART 更新物体与区域的关系图，并选择新视角澄清物体位置。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[157] <strong>Uni-MapX</strong>: Metric Point Clouds as Shared State for Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.22483">[Paper]</a> <a href="https://github.com/zhaolin-Sun-AI/Uni-MapX">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uni-MapX builds a shared metric point cloud from wrist-camera motion. The planner and controller consult the same spatial evidence, updating it when newer observations contradict older points.</td><td valign="top">Uni-MapX 利用腕部相机运动构建有真实尺度的共享点云。规划器与控制器使用同一空间证据，新观测与旧点冲突时更新状态。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[158] <strong>VENOM</strong>: A Persistent Embodied Agent with Continuous Presence, Multi-Horizon Tasks, and Evidence-Preserving Memory &nbsp;<a href="https://arxiv.org/abs/2612.18131">[Paper]</a> <a href="https://github.com/MadeAgents/VenomAgent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VENOM coordinates continuous sensing and dialogue with tasks of different durations. Late callbacks from canceled tasks cannot overwrite the active state.</td><td valign="top">VENOM 协调持续感知、对话和不同时长的任务，防止已取消任务的迟到回调覆盖当前状态。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[159] <strong>TRACE-J</strong>: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation &nbsp;<a href="https://arxiv.org/abs/2612.08977">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TRACE-J revisits earlier navigation judgments when a later decision depends on whether they are still valid.</td><td valign="top">TRACE-J 在后续决策依赖早期导航判断时，重新核查这些判断是否仍然有效。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[160] <strong>Emerge-ICL</strong>: A Unified Interaction Context for Robot Use Agent System &nbsp;<a href="https://arxiv.org/abs/2612.22199">[Paper]</a> <a href="https://github.com/EMERGE-Policy/EMERGE-ICL">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey calls this interaction context RUA-ICL. It records proposed and executed actions separately, so a later decision can use what the robot actually did.</td><td valign="top">综述称这一交互上下文为 RUA-ICL。它分开记录建议动作与实际动作，让后续决策依据机器人的真实执行结果。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[161] <strong>RoboMemo</strong>: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies &nbsp;<a href="https://arxiv.org/abs/2612.14388">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboMemo uses predicted transitions to decide when a new visual observation is worth retaining for later manipulation steps.</td><td valign="top">RoboMemo 根据预测的状态变化，决定何时需要为后续操作保存新的视觉证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[162] <strong>DrillMem</strong>: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.06747">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DrillMem delegates memory search to a separate module that examines successive levels and forwards selected evidence to the planner.</td><td valign="top">DrillMem 由独立模块逐层检索记忆，再把筛选出的证据传给规划器。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[163] <strong>HELM</strong>: Harness-Enhanced Long-horizon Memory for Vision-Language-Action Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2604.18791">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">HELM studies memory augmentation around a VLA for long-horizon manipulation. It exemplifies keeping task-relevant history available to execution across subgoals, raising an evaluation question about what the agent recalls and whether the memory still matches the observed physical state.</td><td valign="top">HELM 研究在 VLA 外围加入记忆以支持长时程机器人操作。它展示了如何跨子目标保留与任务相关的历史，也引出评测问题：模型记住了什么，以及这段记忆是否仍符合观察到的物理状态。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[164] <strong>ReMEmbR</strong>: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation &nbsp;<a href="https://doi.org/10.1109/ICRA55743.2025.11127706">[Paper]</a> <code>ICRA 2025</code> <a href="https://github.com/NVIDIA-AI-IOT/remembr">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ReMEmbR builds spatiotemporal memory that a robot can query during long-horizon navigation. It ties recalled observations to where and when the robot saw them.</td><td valign="top">ReMEmbR 为长时程导航构建可查询的时空记忆，把回忆中的观测与机器人何时、何地看到它关联起来。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[165] <strong>GOAT</strong>: GO to Any Thing &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.073">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p073.html">[RSS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">GOAT studies navigation to goals expressed in different modalities and remembers previously visited places. It is a reference for reusing spatial information across sequential navigation tasks.</td><td valign="top">GOAT 研究多种模态指定的目标导航，并记住先前访问的位置，为连续导航任务间复用空间信息提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[166] <strong>REFLECT</strong>: Summarizing Robot Experiences for Failure Explanation and Correction &nbsp;<a href="https://doi.org/10.48550/arXiv.2306.15724">[Paper]</a> <a href="https://proceedings.mlr.press/v229/liu23g.html">[CoRL 2023]</a> <a href="https://github.com/real-stanford/reflect">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">REFLECT compresses multimodal execution logs into hierarchical event summaries and uses them to support language-model failure diagnosis. The summaries provide a record of the sequence leading up to a failure, which can inform a corrected plan. It is a useful example of structured runtime history and causal diagnosis, with the quality of diagnosis tied to what evidence survives the summarization.</td><td valign="top">REFLECT 把多模态执行记录压缩为分层事件摘要，并交给语言模型分析失败原因。摘要保留失败前发生的事件顺序，让规划器据此生成纠正方案。它展示了如何用结构化运行历史支持诊断，而诊断质量取决于摘要是否保留了关键证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[167] <strong>NativeMEM</strong>: Native Memory Compression for Long-Horizon Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.06678">[Paper]</a> <a href="https://openreview.net/forum?id=hJv9yhbgxR">[CoRL 2026]</a> <a href="https://github.com/OpenDriveLab/NativeMEM">[Code]</a> <a href="https://huggingface.co/Ziyeeee/NativeMEM/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">NativeMEM addresses compression of memory for long-horizon robot manipulation. It makes memory growth and retention of action-relevant information explicit evaluation concerns.</td><td valign="top">NativeMEM 针对长时程机器人操作的记忆压缩，将记忆规模增长与关键动作信息是否保留作为明确的评测问题。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[168] Efficient Long-Horizon Vision-Language-Action Models via Static-Dynamic Disentanglement &nbsp;<a href="https://doi.org/10.48550/arXiv.2602.03983">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Separates comparatively static context from changing observations in long-horizon VLA execution. The approach targets redundant computation while keeping changing signals available to the policy.</td><td valign="top">将长时程 VLA 执行中的相对静态背景与动态观测分开，旨在减少重复计算，同时保留策略需要的变化信号。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[169] <strong>Divide-and-Remember</strong>: Recursive Action-Relevant Memory for Long-Horizon VLA Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.00982">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses recursive memory organization to retain action-relevant information for long-horizon VLA policies. It is relevant to memory selection when retaining all past frames is impractical.</td><td valign="top">用递归方式组织长时程 VLA 策略的记忆并保留动作相关信息，适合讨论无法保存全部历史帧时的取舍。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[170] <strong>Mind the Cache</strong>: Agentic KV Memory Control for World Action Models &nbsp;<a href="https://arxiv.org/abs/2612.24836">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AMiND lets a reasoning agent decide which past observations enter an action expert’s key–value cache and when to refresh it.</td><td valign="top">AMiND 由推理智能体选择哪些历史观测进入动作专家的键值缓存，并决定刷新时机。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;<strong>StreamRUA</strong>: Full-Duplex Streaming Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.26902">[Paper]</a> &nbsp;<a href="https://github.com/synsis/StreamRUA">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">StreamRUA checks queued commands against updated object poses. It adjusts targets locally for small shifts and interrupts the stream when a shift exceeds the allowed range.</td><td valign="top">StreamRUA 用最新物体位姿复核队列中的命令。小幅偏移可在本地修正目标，超出允许范围则中断当前指令流。</td></tr>
</table>
</details>

</details>

<a name="sec-4-2"></a>
<a name="scheduling-and-skill-handoffs"></a>

<details>
<summary><strong>4.2 Scheduling and coordination</strong></summary>

Planning the next motion while the current one runs can reduce pauses, but the new plan may rely on an earlier observation. A scheduler balances timely updates with smooth control, coordinates handoffs across skills and agents, and manages interruptions so that control can transfer safely.

<details>
<summary><code>2025</code> &nbsp;[5] <strong>Diffusion Policy</strong>: Visuomotor Policy Learning via Action Diffusion &nbsp;<a href="https://doi.org/10.1177/02783649241273668">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p026.html">[RSS 2023]</a> <code>IJRR 2025</code> <a href="https://github.com/real-stanford/diffusion_policy">[Code]</a> <a href="https://diffusion-policy.cs.columbia.edu/data/experiments/">[Checkpoints and logs]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Diffusion Policy generates action sequences by denoising them under visual observations, then executes them over a receding horizon. It illustrates the policy-level end of the survey&#x27;s design space, where action generation and the runtime&#x27;s choice of when to refresh actions are distinct design decisions.</td><td valign="top">Diffusion Policy 在视觉观测的条件下用扩散去噪生成动作序列，并以滚动时域执行。它代表综述中的低层策略路线，便于区分模型如何生成动作与运行时何时刷新动作这两个设计问题。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[18] <strong>π₀</strong>: A Vision-Language-Action Flow Model for General Robot Control &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.010">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p010.html">[RSS 2025]</a> <a href="https://github.com/Physical-Intelligence/openpi">[Code]</a> <a href="https://console.cloud.google.com/storage/browser/openpi-assets/checkpoints/pi0_base">[Base weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">π₀ generates continuous robot action sequences with a flow-based vision-language-action policy trained across robot data. It provides a model-level baseline for comparing scheduling and validation layers.</td><td valign="top">π₀ 使用基于流匹配的视觉–语言–动作策略生成连续动作序列，可作为比较外部调度与结果验证机制的模型基线。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[25] Demonstrating <strong>OK-Robot</strong>: What Really Matters in Integrating Open-Knowledge Models for Robotics &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.091">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p091.html">[RSS 2024]</a> <a href="https://github.com/ok-robot/ok-robot">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OK-Robot assembles open-vocabulary object localization, mobile navigation, and grasping into a complete pick-and-drop pipeline for homes. A scene scan grounds a free-form object query, after which the robot approaches the object and invokes grasp and placement components. The real-home demonstrations make it a useful reference for evaluating how perception, navigation, and manipulation interfaces interact in a complete system.</td><td valign="top">OK-Robot 把开放词汇物体定位、移动导航和抓取整合成家居取放系统。系统先用场景扫描匹配用户用自然语言描述的目标，再驱动机器人靠近物体，调用抓取和放置组件。真机家居实验适合用来分析感知、导航和操作接口在完整任务里如何相互影响。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[27] <strong>AutoRT</strong>: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2401.12963">[Paper]</a> <a href="https://arxiv.org/abs/2401.12963">[ICRA 2024 VLMNM Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AutoRT uses foundation models for scene understanding and task proposal and coordinates a fleet of robots that execute tasks and collect interaction data. Task selection and execution are bounded by safety measures, so data collection depends on live scenes and the robots’ available capabilities. The survey treats it as a data-collection example: the stronger claim of a closed data flywheel requires redeployment to shape subsequent data collection.</td><td valign="top">AutoRT 用基础模型理解场景、提出可收集数据的任务，并协调多台机器人执行和记录交互。任务选择与执行受到安全措施约束，采集内容因此取决于现场条件与机器人能力。综述将它作为数据采集的例子；要验证闭合的数据飞轮，还需观察重新部署的模型如何影响下一轮数据采集。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[33] <strong>Do As I Can, Not As I Say</strong>: Grounding Language in Robotic Affordances &nbsp;<a href="https://proceedings.mlr.press/v205/ichter23a.html">[Paper]</a> <code>CoRL 2022</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayCan grounds a language model’s proposed next steps in a fixed library of robot skills. It combines a language-model score for how useful each skill is to the task with a learned affordance score for whether that skill can succeed in the current state, then selects and executes a skill before scoring again. In the survey, this illustrates the difference between semantic relevance and physical feasibility at skill-selection time. Its coverage depends on the available skills and affordance estimates.</td><td valign="top">SayCan 将语言模型提出的下一步落到预定义技能库上。系统把每个技能对任务的语义相关性与其在当前状态下的成功可能性结合起来，选出一个技能执行，再为下一步重新评分。在综述里，它说明了为什么语义上合理的下一步还需要通过物理可行性判断。可执行范围取决于技能库和可供性估计。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[36] Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.016">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p016.html">[RSS 2023]</a> <a href="https://github.com/tonyzhaozh/act">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Introduces Action Chunking with Transformers for fine-grained bimanual manipulation using low-cost hardware. The interface emits short action sequences, making timing and overlap relevant at deployment.</td><td valign="top">用低成本硬件研究精细双臂操作，并用 Transformer 一次预测动作块。部署时需要处理动作序列的时序与重叠。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[47] <strong>RT-Safe</strong>: Benchmarking Agent Safety in Real-Time Embodied Environment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09294">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-Safe assesses agent safety in a real-time embodied setting. Its emphasis is the interaction between reasoning delay and physical risk while the environment continues to evolve.</td><td valign="top">RT-Safe 在实时具身环境中评测智能体安全，关注环境持续变化时推理延迟如何影响物理风险。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[85] <strong>SkiROS2</strong>: A Skill-Based Robot Control Platform for ROS &nbsp;<a href="https://doi.org/10.1109/IROS55552.2023.10342216">[Paper]</a> <code>IROS 2023</code> <a href="https://github.com/RobotLabLTH/SkiROS2">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SkiROS2 represents robot skills with explicit interfaces and conditions that support composition. The survey uses it to explain how declaring applicability and expected effects helps a runtime choose skills and check a handoff.</td><td valign="top">SkiROS2 通过带明确接口和条件的技能表示支持机器人技能组合。综述借此说明，声明技能的适用前提与预期效果，有助于运行时选取技能并核查技能交接条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[91] Towards Long-Horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.13119">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies tool-aligned VLAs as callable components of long-horizon agents. The design is relevant to how high-level goals are passed down and progress is returned across the skill boundary.</td><td valign="top">研究把与工具接口对齐的 VLA 作为长时程智能体的可调用组件，关注高层目标如何下发，技能执行进度如何回传。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[93] <strong>InteractVLA</strong>: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.22584">[Paper]</a> <a href="https://github.com/LingwuPro/InteractVLA">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">InteractVLA wraps a VLA policy in a two-way geometric interface. High-level components can steer the policy with end-effector guidance and receive reprojected action chunks to inspect spatial errors. It illustrates a middle ground between treating a policy as an opaque skill and asking a high-level model to emit every control target.</td><td valign="top">InteractVLA 将 VLA 封装为双向几何接口：高层模块可以下发末端执行器引导，并通过重投影后的动作块检查空间偏差。它介于把 VLA 当黑盒技能调用和让高层模型直接输出低层控制目标之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[95] <strong>RegenHarness</strong>: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.27612">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RegenHarness uses execution evidence to gate changes made during recursive self-improvement. It illustrates placing verification between a proposed capability update and its deployment.</td><td valign="top">RegenHarness 用执行证据把关递归自改进产生的改动，将验证置于候选能力更新与部署之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[96] <strong>DynaHarness</strong>: A Dynamic Physical Harness for Self-Evolving Robot Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.40306">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DynaHarness studies a physical runtime that can change as its agent acquires capabilities. It provides a case for examining which interfaces must remain stable as orchestration evolves.</td><td valign="top">DynaHarness 研究随智能体能力增长而变化的物理运行时，可用于考察编排更新时哪些接口必须保持稳定。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[98] Real-Time Execution of Action Chunking Flow Policies &nbsp;<a href="https://doi.org/10.52202/085713-1122">[Paper]</a> <a href="https://neurips.cc/virtual/2025/poster/117747">[NeurIPS 2025]</a> <a href="https://github.com/Physical-Intelligence/real-time-chunking-kinetix">[Simulation code]</a> <a href="https://console.cloud.google.com/storage/browser/rtc-assets/bc">[Simulation weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Addresses asynchronous execution by preparing future action chunks while the robot is still following the current one. It conditions generation on actions already committed, which helps connect overlapping chunks. It makes the action transition itself a design variable in continuous execution.</td><td valign="top">这项工作在机器人执行当前动作块时并行推理下一块，并以已经承诺执行的部分约束新块生成，从而处理相邻动作块的衔接。它把动作交接纳入实时执行设计，为比较模型时延之外的调度因素提供了一个实例。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[123] <strong>Reactive Diffusion Policy</strong>: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.052">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p052.html">[RSS 2025]</a> <a href="https://github.com/xiaoxiaoxh/reactive_diffusion_policy">[Source]</a> <a href="https://huggingface.co/WendiChen/reactive_diffusion_policy_model/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reactive Diffusion Policy combines slower visual action generation with faster tactile feedback during contact. It illustrates coordination across sensing and control rates within a skill.</td><td valign="top">Reactive Diffusion Policy 将较慢的视觉动作生成与较快的触觉反馈结合，用于说明单个技能内部也需要协调不同感知和控制频率。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[171] <strong>SageVLA-D0</strong>: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.02556">[Paper]</a> <a href="https://github.com/Sage-PhysicalAI/SageVLA-D0">[Source]</a> <a href="https://huggingface.co/collections/InternRobotics/sagevla-d0-6b0d1c7ed1fa6a613001cfe7">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SageVLA-D0 runs a task planner and a high-frequency interaction expert at different rates to keep dexterous control responsive.</td><td valign="top">SageVLA-D0 让任务规划器与高频交互专家按不同频率运行，维持灵巧控制的响应能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[172] <strong>ReSOAR</strong>: Towards Responsive and Self-organizing Agentic Robot Systems &nbsp;<a href="https://arxiv.org/abs/2612.02952">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ReSOAR organizes tasks as graphs and delegates fast responses to local reflexes between model calls.</td><td valign="top">ReSOAR 将任务组织为图，在模型调用之间把快速响应交给本地反射机制。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[173] <strong>APXInf-RACE</strong>: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution &nbsp;<a href="https://arxiv.org/abs/2612.20788">[Paper]</a> <a href="https://github.com/RLinf/APXinf-robo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">APXInf-RACE routes calls between local and cloud models and limits which arguments and results cross the tool interface.</td><td valign="top">APXInf-RACE 在本地和云端模型间分配调用，并精简工具接口传输的参数和返回字段。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[174] <strong>VLASH</strong>: Real-Time VLAs via Future-State-Aware Asynchronous Inference &nbsp;<a href="https://doi.org/10.48550/arXiv.2512.01031">[Paper]</a> <a href="https://hanlab.mit.edu/techniques/new-architecture">[IROS 2026 · author-reported]</a> <a href="https://github.com/mit-han-lab/vlash">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VLASH approaches real-time execution through future-state-aware asynchronous inference. The next prediction is prepared while the robot moves and is conditioned on where it expects the robot to be when that prediction takes effect. The survey uses it to explain why reducing inference delay and selecting a valid state for handoff are separate concerns.</td><td valign="top">VLASH 使用面向未来状态的异步推理。在机器人运动时提前准备下一段动作，并考虑新动作开始时的预期机器人状态。综述用它说明，加快推理与确保动作交接时的状态有效是两个不同的问题。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[175] <strong>FlashVLA</strong>: Streaming Action Decoding for Fast and Asynchronous VLA Inference &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.27384">[Paper]</a> <a href="https://openreview.net/forum?id=05nE8s5e7I">[CoRL 2026]</a> <a href="https://github.com/z-lab/flashvla">[Code]</a> <a href="https://huggingface.co/z-lab/flashvla-pi05-libero/tree/main">[LIBERO weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FlashVLA studies streaming action decoding so execution can start or continue while later outputs are generated. It helps frame the trade-off between decoding latency and action continuity.</td><td valign="top">FlashVLA 研究流式解码，在生成后续动作时启动或继续执行，有助于分析解码时延与动作连续性的取舍。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[176] <strong>Kairos</strong>: A Scalable Serving System for Physical AI &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.11381">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Kairos treats physical AI model serving as a scheduling problem. It is relevant to coordinating inference with the execution horizons and timing requirements of connected robots.</td><td valign="top">Kairos 将物理 AI 模型服务视为调度问题，关注如何让推理与机器人执行时域及时序约束配合。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[177] <strong>VLA-RAIL</strong>: A Real-Time Asynchronous Inference Linker for VLA Models and Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2512.24673">[Paper]</a> <a href="https://github.com/CMCC-TAO/open-rail">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VLA-RAIL connects asynchronous VLA inference to ongoing robot motion. It highlights the need to integrate newly predicted actions without breaking continuity at the execution boundary.</td><td valign="top">VLA-RAIL 将异步 VLA 推理接入正在进行的机器人运动，关注如何合入新预测而避免执行边界处出现动作中断。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[178] <strong>LeapBot-CE</strong>: Learning Cloud-Edge Interfaces for Asynchronous World Action Models &nbsp;<a href="https://arxiv.org/abs/2612.13438">[Paper]</a> <a href="https://github.com/LeapWM/leapbot-ce">[Source]</a> <a href="https://huggingface.co/DaojiePENG/leapbot-ce-libero/tree/main">[LIBERO weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LeapBot-CE combines remote computation with up-to-date local observations so actions can respond to changes during inference.</td><td valign="top">LeapBot-CE 将远程计算结果与最新本地观测结合，使动作能响应推理期间发生的变化。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[179] Real-Time VLAs with World Model Foresight &nbsp;<a href="https://arxiv.org/abs/2612.17132">[Paper]</a> <code>AAAI 2027 · author-reported</code> <a href="https://github.com/ky-ji/WM4VLA">[Code]</a> <a href="https://huggingface.co/Kerwin0001/WM4VLA/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">WM4VLA forecasts what the robot will observe when a delayed command takes effect.</td><td valign="top">WM4VLA 预测延迟指令生效时机器人将看到的状态。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[180] Fitting Execution Length to Inference Time for Asynchronous Visuomotor Policies &nbsp;<a href="https://arxiv.org/abs/2612.10255">[Paper]</a> <a href="https://github.com/Detachm/fit-async">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FIT uses inference delay and a success curve measured in synchronous runs to choose how long to keep executing the current action chunk.</td><td valign="top">FIT 结合推理时延与同步执行时测得的成功率曲线，决定当前动作块应继续执行多久。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[181] <strong>When to Observe Again</strong>: Adaptive Execution Horizons for World Action Models &nbsp;<a href="https://arxiv.org/abs/2612.24268">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">WM-Horizon compares attention to observed and imagined inputs to decide when to stop executing a sequence and observe again.</td><td valign="top">WM-Horizon 比较模型对实际观测与想象输入的注意力，决定何时结束动作序列并重新观测。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[182] How Smooth Can Real-Time Action Chunking Be? Success–Smoothness Trade-offs of Inference-Time Guidance &nbsp;<a href="https://arxiv.org/abs/2612.10747">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines how guidance between consecutive chunks affects motion smoothness and task success.</td><td valign="top">分析相邻动作块之间的引导如何影响运动平滑性和任务成功率。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[183] <strong>LoopVLN</strong>: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation &nbsp;<a href="https://arxiv.org/abs/2612.08956">[Paper]</a> <a href="https://github.com/Yangning-k/LoopVLN_Code">[Code]</a> <a href="https://huggingface.co/Njoker/LoopVLN_S1/tree/main">[System 1 adapter]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">An outer navigation loop reasons about goals while an inner VLA loop executes movement.</td><td valign="top">外层推理导航目标，内层 VLA 闭环执行运动。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[184] <strong>RA-RT</strong>: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling &nbsp;<a href="https://arxiv.org/abs/2611.40946">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RA-RT learns when to queue the next skill, wait for a new observation, or react to an intermediate report while the current skill is still running.</td><td valign="top">RA-RT 学习如何在当前技能尚未结束时决定提前安排下一技能、等待新观测，或根据中途反馈调整计划。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[185] Mixed-Initiative Hierarchical Robot Control with Procedural Memory &nbsp;<a href="https://arxiv.org/abs/2612.08595">[Paper]</a> <a href="https://github.com/yinpei-tri-pi/sys1_sys2">[Eval source]</a> <a href="https://huggingface.co/yinpei-tri-pi/robocasa-system1-pi05-progact/tree/main">[System 1 weights]</a> <a href="https://huggingface.co/yinpei-tri-pi/robocasa-system2-qwen3vl-4b/tree/main">[System 2 weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MIRA predicts subgoal progress alongside actions. Higher-level reasoning can use these signals and procedural memory to decide when to intervene.</td><td valign="top">MIRA 同时预测动作和子目标进度，让高层推理结合这些信号与程序性记忆决定何时介入。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[186] <strong>SpecRUA</strong>: Speculative Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.14929">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SpecRUA prepares follow-up queries during motion. It fills in state-dependent arguments after the action succeeds and fresh observations arrive.</td><td valign="top">SpecRUA 在运动时预先准备后续查询，等动作成功并取得新观测后再填入依赖状态的参数。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[187] <strong>AtomHarness</strong>: Atomic-Level Harnessing for Efficient Agentic Robots &nbsp;<a href="https://arxiv.org/abs/2612.22959">[Paper]</a> <a href="https://github.com/BWR-hhh/AtomHarness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AtomHarness breaks work into small operations and checks readiness at their boundaries. A handoff depends on the physical state required by the next operation.</td><td valign="top">AtomHarness 将任务拆成细粒度操作，在交接处检查当前物理状态能否满足下一操作的启动条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[188] <strong>SCAR</strong>: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.01225">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Requires evidence of completed stages and a fresh state check before advancing a code policy.</td><td valign="top">代码策略进入下一阶段前，核验已完成步骤的凭证与当前状态。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[189] Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.12633">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">A stateful harness coordinates geometric routines and VLA policies. Before carrying an object it checks visually that the grasp has lifted it clear of its support.</td><td valign="top">运行时协调几何流程和 VLA 策略，搬运前先通过视觉确认抓取已经使物体离开支撑面。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[190] <strong>NavRelay</strong>: Knowing When to Switch Skills in Compositional Navigation &nbsp;<a href="https://arxiv.org/abs/2612.10984">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">NavRelay checks progress against the current navigation stage before handing control to the next skill.</td><td valign="top">NavRelay 在把控制权交给下一技能前，先根据当前导航阶段检查进度。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[191] <strong>Don&#x27;t Drop the BATON</strong>: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.16889">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies physical handoffs between consecutive manipulation skills. It checks whether the scene left by one skill is ready for the next and adjusts that state when necessary. This makes the transition between skills an explicit condition that can be observed and checked.</td><td valign="top">BATON 研究连续操作技能之间的物理交接。它检查前一个技能留下的场景能否满足下一个技能的前提，并在必要时先调整现场状态。这样便可以单独观察、检查技能切换是否具备条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[192] <strong>RoboHarness</strong>: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.18060">[Paper]</a> <a href="https://arxiv.org/abs/2607.18060">[ECCV 2026 Agent in the World Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses descriptions of policy applicability and prior execution experience to select and coordinate heterogeneous robot policies. Its contribution is an orchestration approach for matching a skill to the current conditions and managing handoffs. It is a useful case for comparing interface compatibility with the actual conditions under which policies can substitute for one another.</td><td valign="top">RoboHarness 利用策略适用条件和历史执行记录，选择并协调不同的机器人策略。它讨论了如何让技能选择适应现场条件，以及如何安排技能之间的交接。它适合用来分析接口相同的两个策略在什么条件下才真的可以互换。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[193] Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection &nbsp;<a href="https://arxiv.org/abs/2612.03777">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Scores candidate handoff locations using downstream grasp outcomes after the robot has demonstrably arrived.</td><td valign="top">在确认机器人到位后，用后续抓取结果评估候选交接位置。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[194] <strong>HandoffSelect</strong>: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.05107">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">HandoffSelect retrieves external skills and compares them with world-model previews in a simulated egg-holder task.</td><td valign="top">HandoffSelect 检索外部技能，并在仿真蛋托任务中通过世界模型预演比较候选技能。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[195] <strong>PARTNR</strong>: A Benchmark for Planning and Reasoning in Embodied Multi-Agent Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.00081">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/29562">[ICLR 2025]</a> <a href="https://github.com/facebookresearch/partnr-planner">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PARTNR abstracts low-level control to isolate collaboration. It measures mean episode time and retrieves successful planning traces from training tasks to support new instructions.</td><td valign="top">PARTNR 抽象底层控制以分析协作，报告平均回合时长，并检索训练任务中的成功规划轨迹以处理新指令。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[196] <strong>IndoorR2X</strong>: Indoor Robot-to-Everything Coordination with LLM-Driven Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2603.20182">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">IndoorR2X coordinates robots and other devices through language-model planning in indoor settings. Shared scene state and feedback are relevant to assigning responsibilities dynamically.</td><td valign="top">IndoorR2X 用语言模型在室内协调机器人和其他设备，通过共享场景状态及反馈为动态分派任务提供依据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[197] <strong>FleetAlign</strong>: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure &nbsp;<a href="https://arxiv.org/abs/2612.23083">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FleetAlign examines how physical discrepancies accumulate across handovers that appear locally successful.</td><td valign="top">FleetAlign 研究局部看似成功的多次交接如何使物理偏差逐渐累积。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[198] <strong>Yell At Your Robot</strong>: Improving On-the-Fly from Language Corrections &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.025">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p025.html">[RSS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies how robot policies respond to spoken or textual corrections while a task is underway. It exemplifies a human feedback channel for immediate adaptation.</td><td valign="top">研究机器人如何在任务进行时响应语言纠正，展示人类反馈如何成为即时调整动作的通道。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[199] <strong>LinkAgent 1.0</strong>: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution &nbsp;<a href="https://arxiv.org/abs/2612.22771">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LinkAgent 1.0 associates spoken revisions with ongoing tasks. Identifying the intended task lets the agent revise a local step while preserving unrelated progress.</td><td valign="top">LinkAgent 1.0 将口头修正与正在执行的任务关联，让智能体能修改目标步骤并保留其他任务的进度。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[200] <strong>Don&#x27;t Yell at Your Robot</strong>: Physical Correction as the Collaborative Interface for Language Model Powered Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2412.12602">[Paper]</a> <a href="https://arxiv.org/abs/2412.12602">[RSS 2024 Generative Modeling meets HRI Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses physical corrections as the collaboration interface for language-model-powered robots. It provides a contrast with verbal intervention when a robot&#x27;s intended motion is easier to demonstrate than describe.</td><td valign="top">将对机器人的物理纠正作为与语言模型机器人协作的接口，适用于动作更容易示范而难以口头描述的场景。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[201] <strong>ARISE</strong>: Augmented-Reality Intervention with Action Preview and Spatial Editing for Robot Policy Adaptation &nbsp;<a href="https://arxiv.org/abs/2612.00146">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Lets a person preview and edit a policy’s proposed motion in augmented reality.</td><td valign="top">让操作者在增强现实中预览和修改策略提出的动作。</td></tr>
</table>
</details>

<details>
<summary><code>2019</code> &nbsp;[202] <strong>SOTER</strong>: A Runtime Assurance Framework for Programming Safe Robotics Systems &nbsp;<a href="https://doi.org/10.1109/DSN.2019.00027">[Paper]</a> <code>DSN 2019</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SOTER provides a compositional runtime-assurance framework for robotics software. A runtime monitor coordinates an advanced controller and a safety controller so the latter can take over when safety conditions require it. The design illustrates how a system can delegate high-performance behavior while retaining an independent mechanism for enforcing specified controller-level safety conditions.</td><td valign="top">SOTER 提供可组合的机器人软件运行时保障框架。监测器协调高性能控制器和安全控制器，在安全条件要求介入时切换到后者。它展示了系统如何在允许复杂控制策略运行的同时，保留一套独立机制来保障指定的底层安全条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[203] <strong>FlashRUA</strong>: Fast and Safe Robot-Use Agents via Action–Stop Decoupling &nbsp;<a href="https://arxiv.org/abs/2612.13580">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FlashRUA separates visual decisions about stopping from motion generation. This allows the agent to reconsider whether motion should continue while an action is underway.</td><td valign="top">FlashRUA 将基于视觉的停止判断与动作生成分开，让智能体在动作执行期间持续检查是否应当停止。</td></tr>
</table>
</details>

**Additional reading.** These papers are outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;Uncertainty aware workload forecasting protects control-loop timing on shared robotic computing platforms &nbsp;<a href="https://doi.org/10.1007/s10791-026-10659-z">[Paper]</a> &nbsp;<a href="https://link.springer.com/article/10.1007/s10791-026-10659-z">[Discover Computing 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Li and colleagues use workload forecasts to reserve CPU capacity for critical tasks. They test the scheduler on a shared ROS 2 host and measure missed deadlines and control-period jitter.</td><td valign="top">Li 等人根据负载预测为关键任务预留 CPU 资源，在共享的 ROS 2 主机上测量错过截止时间的情况和控制周期抖动。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;<strong>LiveRUA</strong>: Towards Real-Time, Physically Interactive Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.34811">[Paper]</a> &nbsp;<a href="https://github.com/boss-server-ops/LiveRUA">[Code]</a> &nbsp;<a href="https://huggingface.co/heart666888/LiveRUA-JoyAI-VL-8B-LoRA/tree/main">[Monitor LoRA]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LiveRUA separates the trigger for interrupting motion from the time the arm takes to slow down. Its hardware tests report the two stages separately for a voice stop and a mid-pour redirection.</td><td valign="top">LiveRUA 区分中断触发和机械臂减速两个阶段。真机实验分别报告语音叫停与倾倒途中改向时的触发时间及后续减速过程。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;<strong>FlashRobo</strong>: Your VLM is a Robot Policy via Real-Time Reasoning &nbsp;<a href="https://arxiv.org/abs/2612.36461">[Paper]</a> &nbsp;<a href="https://github.com/xiyuanyang45/FlashRobo">[Code]</a> &nbsp;<a href="https://huggingface.co/DCTR/FlashRobo-27B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FlashRobo shortens reasoning traces and accelerates decoding. Its LIBERO study breaks down the time spent generating a decision separately from robot motion.</td><td valign="top">FlashRobo 通过缩短推理序列和加速解码降低决策开销。其 LIBERO 实验分解了生成决策的耗时，未把机械运动算入该指标。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;<strong>StreamingRUA</strong>: Physical Choices Are All You Need for Streaming Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.37232">[Paper]</a> &nbsp;<a href="https://github.com/mikamikasuki/StreamingRUA">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">StreamingRUA evaluates which requests remain physically achievable while an arm moves before the model replies. A simulated Fetch experiment measures how long the arm can still follow a revised spoken instruction.</td><td valign="top">StreamingRUA 研究机械臂在模型回复前移动时，哪些指令仍可执行。仿真 Fetch 实验测量机械臂还能接受语音改令的时间窗口。</td></tr>
</table>
</details>

</details>

<a name="sec-4-3"></a>
<a name="monitoring-safety-and-recovery"></a>

<details>
<summary><strong>4.3 Execution monitoring and outcome verification</strong></summary>

Before dispatch, the harness checks whether an action can start. During execution, it monitors constraints and decides when to intervene. Afterward, it checks the intended effect against physical evidence. A skill’s return code alone may leave the outcome uncertain.

<details>
<summary><code>2026</code> &nbsp;[9] <strong>RoboBrain 2.5</strong>: Depth in Sight, Time in Mind &nbsp;<a href="https://doi.org/10.48550/arXiv.2601.14352">[Paper]</a> <a href="https://github.com/FlagOpen/RoboBrain2.5">[Code]</a> <a href="https://huggingface.co/collections/BAAI/robobrain25-6960979c8281acf2821cc8ed">[Weights (gated)]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboBrain 2.5 addresses spatial depth and temporal information in embodied reasoning. It is relevant to scene understanding when a robot must reason from evolving observations.</td><td valign="top">RoboBrain 2.5 关注具身推理中的空间深度和时间信息，适合讨论机器人如何依据持续变化的观测理解场景。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[28] <strong>Inner Monologue</strong>: Embodied Reasoning through Planning with Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2207.05608">[Paper]</a> <a href="https://proceedings.mlr.press/v205/huang23c.html">[CoRL 2022]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Inner Monologue feeds textual descriptions of the current scene and action outcomes back into a language-model planner. Its feedback can include scene descriptions, success detection, and human responses, allowing the next decision to depend on what actually happened. It illustrates how an observation or success detector becomes useful for task continuity when its output reaches the planner at the right point in the loop.</td><td valign="top">Inner Monologue 把场景描述与动作结果以文本形式反馈给语言模型规划器。反馈可以来自场景描述、成功检测器或人类回应，让下一步决策依据实际发生的情况。它说明了检测结果如何通过运行闭环改变后续规划，避免计划脱离已变化的场景。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[29] Vision-Language Models as Success Detectors &nbsp;<a href="https://doi.org/10.48550/arXiv.2303.07280">[Paper]</a> <a href="https://proceedings.mlr.press/v232/du23b.html">[CoLLAs 2023]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies whether vision-language models can decide if visual evidence satisfies a task instruction. For a harness, such a detector can provide an outcome signal for advancing, retrying, or asking for another observation. Its usefulness depends on whether the physical condition is visible and whether the detector is reliable in that setting.</td><td valign="top">这项工作研究视觉语言模型能否依据图像判断任务指令是否已满足。对 Harness 而言，这类检测器能为推进任务、重试或追加观测提供结果信号。它是否有效取决于目标物理条件能否被看到，以及检测器在对应场景中是否可靠。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[72] Grounding Complex Natural Language Commands for Temporal Tasks in Unseen Environments &nbsp;<a href="https://proceedings.mlr.press/v229/liu23d.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Connects natural-language instructions to temporal task specifications and grounds them in an unseen environment. It illustrates giving the planner explicit ordering and goal constraints.</td><td valign="top">将自然语言指令转成具有时序约束的任务规范，并在陌生环境中完成落地，为规划器提供明确的顺序和目标条件。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[83] <strong>ReKep</strong>: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2409.01652">[Paper]</a> <a href="https://proceedings.mlr.press/v270/huang25g.html">[CoRL 2024]</a> <a href="https://github.com/huangwl18/ReKep">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Represents spatial and temporal task requirements as relational constraints over keypoints. The system solves for motions under these constraints and can update plans as observations change. This exposes the interface between semantic goals and geometric constraints that a downstream optimizer can evaluate.</td><td valign="top">ReKep 将任务的空间与时间要求表示为关键点间的关系约束，让运动求解器在这些约束下生成轨迹，并能随观测变化更新规划。它展示了如何在语义任务目标和优化器可计算的几何条件之间建立接口。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[133] <strong>SayPlan</strong>: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning &nbsp;<a href="https://proceedings.mlr.press/v229/rana23a.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SayPlan grounds language-model planning in a 3D scene graph. It lets planning reason over spatially organized objects and locations instead of holding every observation directly in text context.</td><td valign="top">SayPlan 将语言模型规划落地到三维场景图，让规划器围绕有空间组织的物体与位置推理，无需把全部观测直接放进文本上下文。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[163] <strong>HELM</strong>: Harness-Enhanced Long-horizon Memory for Vision-Language-Action Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2604.18791">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">HELM studies memory augmentation around a VLA for long-horizon manipulation. It exemplifies keeping task-relevant history available to execution across subgoals, raising an evaluation question about what the agent recalls and whether the memory still matches the observed physical state.</td><td valign="top">HELM 研究在 VLA 外围加入记忆以支持长时程机器人操作。它展示了如何跨子目标保留与任务相关的历史，也引出评测问题：模型记住了什么，以及这段记忆是否仍符合观察到的物理状态。</td></tr>
</table>
</details>

<details>
<summary><code>2019</code> &nbsp;[202] <strong>SOTER</strong>: A Runtime Assurance Framework for Programming Safe Robotics Systems &nbsp;<a href="https://doi.org/10.1109/DSN.2019.00027">[Paper]</a> <code>DSN 2019</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SOTER provides a compositional runtime-assurance framework for robotics software. A runtime monitor coordinates an advanced controller and a safety controller so the latter can take over when safety conditions require it. The design illustrates how a system can delegate high-performance behavior while retaining an independent mechanism for enforcing specified controller-level safety conditions.</td><td valign="top">SOTER 提供可组合的机器人软件运行时保障框架。监测器协调高性能控制器和安全控制器，在安全条件要求介入时切换到后者。它展示了系统如何在允许复杂控制策略运行的同时，保留一套独立机制来保障指定的底层安全条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[204] <strong>BodyHarness</strong>: An Efficient Path Toward General-Purpose Humanoid Autonomy &nbsp;<a href="https://arxiv.org/abs/2612.16041">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BodyHarness uses predictions of environmental changes to assess candidate humanoid actions. This helps screen for problems along the motion path before dispatch.</td><td valign="top">BodyHarness 通过预测环境变化来评估人形机器人的候选动作，帮助系统在派发前发现运动路径上的潜在问题。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[205] <strong>Rehearse, Then Act</strong>: Safe, Constrained Long-Horizon Manipulation with a Digital Twin &nbsp;<a href="https://arxiv.org/abs/2612.12095">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Checks long manipulation plans against spatial and temporal constraints in a digital twin.</td><td valign="top">在数字孪生中核查长程操作计划的空间与时间约束。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[206] <strong>Trust the PRoC3S</strong>: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction &nbsp;<a href="https://proceedings.mlr.press/v270/curtis25a.html">[Paper]</a> <code>CoRL 2024</code> <a href="https://github.com/Learning-and-Intelligent-Systems/proc3s">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PRoC3S couples language-model planning with constraint satisfaction for long-horizon robotics. It is a concrete example of translating proposals into constraint-checked actions before execution.</td><td valign="top">PRoC3S 把语言模型规划与约束求解结合，用于长时程机器人任务，展示如何在执行前将模型建议转成经过约束检查的动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[207] <strong>SimWorld as Policy</strong>: Reconstructed Worlds for Execution-Time Action Evaluation &nbsp;<a href="https://arxiv.org/abs/2612.04911">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SimWorld as Policy reconstructs an interactive scene from RGB-D observations. The robot can compare alternative actions in that scene before committing to a physical motion.</td><td valign="top">SimWorld as Policy 用 RGB-D 观测重建可交互场景，让机器人在实际运动前预演并比较不同动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[208] <strong>RehearseBot</strong>: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.24939">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RehearseBot reconstructs a sandbox from current observations and checks each short program against task requirements before execution.</td><td valign="top">RehearseBot 用当前观测重建沙盒，执行前逐段检查程序能否满足任务要求。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[209] <strong>Pass-Critic</strong>: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies &nbsp;<a href="https://arxiv.org/abs/2612.05317">[Paper]</a> <code>AAAI 2027 · author-reported</code> <a href="https://github.com/dreamkeeperhu/Pass-Critic">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Pass-Critic infers the current task phase and screens candidate VLA action chunks against it. The same motion may be appropriate at one stage and premature at another.</td><td valign="top">Pass-Critic 推断当前任务阶段，据此筛选 VLA 候选动作块。同一个动作在某一阶段合适，在另一阶段却可能为时过早。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[210] <strong>Act with Sight, Verify by Touch</strong>: Adapting VLAs to Object Insertion via Tactile Memory Retrieval &nbsp;<a href="https://arxiv.org/abs/2612.05625">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Tacmi ranks insertion actions by matching pose targets and recent force and tactile feedback against stored demonstration primitives.</td><td valign="top">Tacmi 将插入动作的位姿目标、近期力觉和触觉反馈与示范原语匹配，据此排序候选动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[211] <strong>CASC</strong>: Cross-Attention Safety Critic for Failure Prediction and Mitigation &nbsp;<a href="https://arxiv.org/abs/2612.04466">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">In driving experiments, CASC uses cached features from a frozen vision-language model to estimate trajectory safety margins and violation probabilities.</td><td valign="top">在驾驶实验中，CASC 利用冻结视觉语言模型的缓存特征，估计轨迹安全裕度与违规概率。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[212] <strong>Code-as-Monitor</strong>: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection &nbsp;<a href="https://doi.org/10.1109/CVPR52734.2025.00649">[Paper]</a> <a href="https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_Code-as-Monitor_Constraint-aware_Visual_Programming_for_Reactive_and_Proactive_Robotic_Failure_CVPR_2025_paper.html">[CVPR 2025]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Code-as-Monitor turns task constraints into executable visual checks that inspect objects or robot parts in the observed scene. The checks can detect violations during execution or verify required states around action boundaries. The work illustrates the role of explicit monitors alongside a planner and points to a practical question for the harness: how often can a constraint be checked, and what evidence is sufficient to act?</td><td valign="top">Code-as-Monitor 将任务约束转成可以执行的视觉检查，用于判断场景中的物体或机器人部件是否满足条件。这些检查既能在执行中发现违规，也能在动作切换前后确认必要状态。它展示了规划器之外显式监测器的作用，并引出 Harness 的实际设计问题：多久检查一次，以及什么证据足以触发干预？</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[213] <strong>Smoke Before Fire</strong>: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention &nbsp;<a href="https://arxiv.org/abs/2612.24820">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ReSET accumulates evidence of persistent deviations across action chunks while allowing transient anomalies to clear.</td><td valign="top">ReSET 跨动作块累积持续偏离的证据，同时允许短时异常消退，帮助判断介入时机。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[214] <strong>TRACE</strong>: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection &nbsp;<a href="https://arxiv.org/abs/2612.06941">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TRACE detects failures by tracking changes in attention between actions, both within a chunk and across successive predictions.</td><td valign="top">TRACE 跟踪动作块内及连续预测之间的动作注意力变化，用于发现执行失败。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[215] Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks &nbsp;<a href="https://arxiv.org/abs/2612.22822">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Checks learned temporal-logic monitors against exact specifications of robot behavior.</td><td valign="top">依据精确的时序逻辑规范核验学习得到的机器人行为监测器。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[216] <strong>Built for the Long Run</strong>: Sustained Mobile Manipulation under Incomplete Knowledge and Execution Uncertainty &nbsp;<a href="https://arxiv.org/abs/2612.21816">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RAI studies sustained mobile manipulation under incomplete knowledge. Feedback during a skill can reveal that a target has moved or an object has been lost in transit, prompting reassessment.</td><td valign="top">RAI 研究信息不完整时的持续移动操作。技能执行中的反馈可揭示目标移位或搬运中物体丢失，让系统及时重新判断。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[217] Agentic Progress Estimation for Robotic Tasks &nbsp;<a href="https://arxiv.org/abs/2612.13848">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Agentic Progress Estimation records when execution failed, what went wrong and where the robot could resume.</td><td valign="top">智能体进度估计记录失败发生的时点、原因以及机器人可从何处恢复执行。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[218] <strong>TouchMeter</strong>: Grounding Robotic Reward Models in Physical Interaction Events &nbsp;<a href="https://arxiv.org/abs/2612.17163">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses physical interaction events as evidence for instruction-conditioned progress estimates.</td><td valign="top">根据物理交互事件判断指令所要求的任务进度。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[219] <strong>RoboReward</strong>: General-Purpose Vision-Language Reward Models for Robotics &nbsp;<a href="https://doi.org/10.48550/arXiv.2601.00675">[Paper]</a> <a href="https://huggingface.co/teetone/RoboReward-8B/tree/main">[8B weights]</a> <a href="https://huggingface.co/teetone/RoboReward-4B/tree/main">[4B weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboReward studies general-purpose vision-language reward models for robotics. Such models can turn observed outcomes into feedback for evaluating progress or training policies.</td><td valign="top">RoboReward 研究通用机器人视觉语言奖励模型，可将观测到的结果转换为评估任务进展或训练策略所需的反馈。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[220] <strong>Robometer</strong>: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons &nbsp;<a href="https://doi.org/10.15607/RSS.2026.XXII.140">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p140.html">[RSS 2026]</a> <a href="https://github.com/robometer/robometer">[Code]</a> <a href="https://huggingface.co/robometer/Robometer-4B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Robometer learns robotic rewards from trajectory comparisons. It frames progress assessment as a comparison of executions rather than relying on a policy&#x27;s self-reported completion.</td><td valign="top">Robometer 从轨迹比较中学习机器人奖励，将任务进展判断建立在不同执行轨迹的比较上。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[221] <strong>PhyAgentOS</strong>: A Self-Evolving Operating System for Embodied Agents with Decoupled Cognitive Planning and Physical Execution &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.16636">[Paper]</a> <a href="https://github.com/PhyAgentOS/PhyAgentOS-core">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PhyAgentOS separates cognitive planning from physical execution in an evolving embodied runtime. The design is relevant to keeping high-level updates and physical execution on distinct schedules.</td><td valign="top">PhyAgentOS 在可演化的具身运行时中拆分认知规划和物理执行，可用于研究高层更新与实际执行如何分开调度。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[222] <strong>PRUDENT-Nav</strong>: A Deliberative Harness for Reliable Lifelong Embodied Navigation &nbsp;<a href="https://arxiv.org/abs/2612.14496">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PRUDENT-Nav uses failed verification to change the next navigation decision, excluding the rejected observation and temporarily suspending its target.</td><td valign="top">PRUDENT-Nav 在核验失败后排除本次被拒的观测，并暂时停止选择相应目标，避免重复犯错。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[223] <strong>Done or Gone Wrong, at a Glance</strong>: An Online Judge for Closed-Loop Embodied Agents &nbsp;<a href="https://arxiv.org/abs/2612.24607">[Paper]</a> <a href="https://github.com/Jackie-Li-0228/Glancer">[Code]</a> <a href="https://huggingface.co/AlexLi0228/Glancer-4B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Glancer uses recent video to check both subtask completion and execution anomalies during an episode.</td><td valign="top">Glancer 依据近期视频同时检查子任务是否完成以及执行中是否出现异常。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[224] Visual State-Attention Stagnation for Detecting and Escaping VLA Failures &nbsp;<a href="https://arxiv.org/abs/2612.16143">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Tracks stalled visual attention over successive decisions to detect and escape failures.</td><td valign="top">跟踪多次决策中的视觉注意力停滞，识别并摆脱执行失败。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[225] <strong>RoboBRIDGE</strong>: A Modular Framework for Bridging Policies to Robust Real-World Robotic Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.27881">[Paper]</a> <a href="https://arxiv.org/abs/2607.27881">[IROS 2026 · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboBRIDGE is presented as a modular framework that integrates learned policies into real-world agent systems. The survey locates it near feedback and monitoring mechanisms that help an agent decide whether to continue, revise, or verify execution after invoking a policy.</td><td valign="top">RoboBRIDGE 是把学习型策略接入真机智能体的模块化框架。综述将它放在执行反馈与监测机制的脉络下，讨论策略调用后如何决定继续、修正或核验执行。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[226] Real-Time Anomaly Detection and Reactive Planning with Large Language Models &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.114">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p114.html">[RSS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Real-Time Anomaly Detection and Reactive Planning pairs fast anomaly detection from foundation-model embeddings with slower language-model reasoning about unusual observations. A model predictive controller maintains candidate recovery trajectories that help the robot respond while deliberation runs. It illustrates why anomaly detection, diagnosis, and physical reaction may need to operate at different rates.</td><td valign="top">这项工作用基础模型嵌入做快速异常检测，并用较慢的语言模型推理判断异常观测是否需要处理。模型预测控制器维护候选恢复轨迹，使机器人能在高层推理期间及时响应。它展示了异常检测、诊断和物理响应为什么需要以不同频率运行。</td></tr>
</table>
</details>

</details>

<a name="sec-4-4"></a>

<details>
<summary><strong>4.4 Failure diagnosis and recovery decision-making</strong></summary>

Diagnosis links an observed deviation to the task conditions it invalidates. If the evidence is ambiguous, the robot can look again. A local retry may suffice when the original conditions hold. A changed scene may call for a corrective action, while an infeasible plan calls for revising the affected steps.

<details>
<summary><code>2026</code> &nbsp;[30] <strong>LIBERO-RECOVER</strong>: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.05178">[Paper]</a> <a href="https://github.com/liulin815/LIBERO-Recovery">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-RECOVER tests whether manipulation policies can resume progress from failure states in LIBERO rather than only reporting performance from nominal starts. It structures recovery scenarios by difficulty and makes recovery a measurable outcome in its own right. The survey uses it to distinguish recovery execution from the broader runtime loop that must first detect and diagnose a failure.</td><td valign="top">LIBERO-RECOVER 从 LIBERO 操作任务中的失败状态出发，测试策略能否恢复进展，并按难度组织恢复场景。它把恢复能力单独作为指标，补足标准起点成功率所遗漏的信息。综述也据此区分了从已知失败状态开始恢复，与运行时自行检测、诊断并执行恢复的完整闭环。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[64] <strong>RoboRecover</strong>: Benchmarking Robot Policy Recovery under Execution Deviations &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28952">[Paper]</a> <a href="https://github.com/RUCKBReasoning/RoboRecover">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboRecover replays action prefixes to reconstruct matched deviations. It reports overall and macro-averaged recovery success. The known starting state leaves failure detection and diagnosis untested.</td><td valign="top">RoboRecover 回放动作前缀以重建相同的偏差状态，报告总体与宏平均恢复成功率。测试从已知偏差开始，未直接评估异常检测与故障诊断。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[70] <strong>Robots That Ask For Help</strong>: Uncertainty Alignment for Large Language Model Planners &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.01928">[Paper]</a> <a href="https://proceedings.mlr.press/v229/ren23a.html">[CoRL 2023]</a> <a href="https://github.com/google-research/google-research/tree/master/language_model_uncertainty">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses calibrated uncertainty to decide when a language-model planner can select an action and when it should ask a human to resolve ambiguity. It gives the action interface an explicit response to insufficient evidence. The result depends on calibration and the admissible actions exposed by the robot.</td><td valign="top">KnowNo 用经过校准的不确定性判断规划器何时可以选定动作，何时应请人消除歧义。动作接口由此得到一种处理证据不足的明确方式。系统效果取决于校准条件及机器人实际提供的候选动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[147] <strong>ContextFlow</strong>: Hierarchical Task-State Alignment for Long-Horizon Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.19314">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ContextFlow organizes long-horizon execution around hierarchical task state and aligns context with the active stage. The survey uses it to motivate giving the planner state that reflects current dependencies and progress, with recent evidence taking precedence when earlier context becomes stale.</td><td valign="top">ContextFlow 围绕层级任务状态组织长时程执行，并让上下文与当前任务阶段对齐。综述借此说明，提供给规划器的状态应该反映当前依赖与进展，旧上下文失效时应更新对应证据。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[166] <strong>REFLECT</strong>: Summarizing Robot Experiences for Failure Explanation and Correction &nbsp;<a href="https://doi.org/10.48550/arXiv.2306.15724">[Paper]</a> <a href="https://proceedings.mlr.press/v229/liu23g.html">[CoRL 2023]</a> <a href="https://github.com/real-stanford/reflect">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">REFLECT compresses multimodal execution logs into hierarchical event summaries and uses them to support language-model failure diagnosis. The summaries provide a record of the sequence leading up to a failure, which can inform a corrected plan. It is a useful example of structured runtime history and causal diagnosis, with the quality of diagnosis tied to what evidence survives the summarization.</td><td valign="top">REFLECT 把多模态执行记录压缩为分层事件摘要，并交给语言模型分析失败原因。摘要保留失败前发生的事件顺序，让规划器据此生成纠正方案。它展示了如何用结构化运行历史支持诊断，而诊断质量取决于摘要是否保留了关键证据。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[198] <strong>Yell At Your Robot</strong>: Improving On-the-Fly from Language Corrections &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.025">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p025.html">[RSS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies how robot policies respond to spoken or textual corrections while a task is underway. It exemplifies a human feedback channel for immediate adaptation.</td><td valign="top">研究机器人如何在任务进行时响应语言纠正，展示人类反馈如何成为即时调整动作的通道。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[200] <strong>Don&#x27;t Yell at Your Robot</strong>: Physical Correction as the Collaborative Interface for Language Model Powered Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2412.12602">[Paper]</a> <a href="https://arxiv.org/abs/2412.12602">[RSS 2024 Generative Modeling meets HRI Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses physical corrections as the collaboration interface for language-model-powered robots. It provides a contrast with verbal intervention when a robot&#x27;s intended motion is easier to demonstrate than describe.</td><td valign="top">将对机器人的物理纠正作为与语言模型机器人协作的接口，适用于动作更容易示范而难以口头描述的场景。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[227] <strong>DoReMi</strong>: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment &nbsp;<a href="https://arxiv.org/abs/2307.00329">[Paper]</a> <a href="https://doi.org/10.1109/IROS58592.2024.10802284">[IROS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DoReMi monitors constraints implied by a plan. A violation signals that execution has diverged from the plan and triggers recovery.</td><td valign="top">DoReMi 监测计划隐含的执行约束，一旦发现实际执行偏离计划，就触发恢复。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[228] Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution &nbsp;<a href="https://arxiv.org/abs/2612.06597">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Kang and Shim connect a structured account of the failure to the current physical state. The agent uses both to select a recovery strategy, a corrective action, and its parameters.</td><td valign="top">Kang 和 Shim 将结构化的失败信息与当前物理状态结合，用于选择恢复策略、纠正动作及其执行参数。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[229] Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement &nbsp;<a href="https://arxiv.org/abs/2612.05648">[Paper]</a> <a href="https://github.com/hesd10/trajectory-diagnosis">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">An offline diagnosis workflow checks proposed causes of failure against recorded events before recommending a change to the harness.</td><td valign="top">离线诊断流程将推测的失败原因与记录的事件逐一对照，再提出运行时修改建议。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[230] <strong>SAVER</strong>: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery &nbsp;<a href="https://arxiv.org/abs/2612.16278">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SAVER identifies which physical factors changed and retrieves corrective targets from successful demonstrations.</td><td valign="top">SAVER 识别异常涉及的物理因素，并从成功示范中检索纠正目标。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[231] Is Action Repair Enough for Embodied Planning? Joint Grounding-Action Repair from Plan Evidence &nbsp;<a href="https://arxiv.org/abs/2612.21312">[Paper]</a> <code>AAAI 2027 · author-reported</code> <a href="https://github.com/iszhiyang/JointRepair">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Repairs both action choices and grounding errors in embodied plans.</td><td valign="top">同时修复具身计划中的动作选择与对象落地错误。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[232] <strong>REBOOT</strong>: From Failure to Recovery: A Dataset and Benchmark for Precision Assembly &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.22591">[Paper]</a> <a href="https://github.com/anon-robo-account/REBOOT">[Collection tools]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">REBOOT uses phase completion rates and failure annotations to locate breakdowns in precision assembly. Its main tests start from nominal states. Recovery trajectories provide training supervision.</td><td valign="top">REBOOT 通过阶段完成率和失败标注定位精密装配的中断环节。主要评测从标准初始状态开始，恢复轨迹用于训练监督。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[233] <strong>FLARE</strong>: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.26645">[Paper]</a> <a href="https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_FLARE_A_Failure-Aware_Framework_for_Autonomous_Correction_and_Recovery_in_CVPR_2026_paper.html">[CVPR 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">FLARE focuses on detecting failures and correcting them during language-conditioned manipulation. It treats intervention and recovery as part of the task loop.</td><td valign="top">FLARE 面向语言条件机器人操作中的失败检测和纠正，把干预与恢复纳入任务闭环。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[234] Efficient Online Anomaly Recovery from Memory for Robotic Systems &nbsp;<a href="https://arxiv.org/abs/2612.12156">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">In a simulated model predictive control study, memory supplies a controller adjustment that is fitted to the detected anomaly.</td><td valign="top">在模型预测控制仿真实验中，系统从记忆中检索控制器调整方案，再针对当前异常拟合。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[235] <strong>From Reaction to Anticipation</strong>: Proactive Failure Recovery through Agentic Task Graph for Robotic Manipulation &nbsp;<a href="https://doi.org/10.15607/RSS.2026.XXII.180">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p180.html">[RSS 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses an agentic task graph to anticipate failures and plan corrective steps in robot manipulation. It illustrates making dependencies explicit so they can inform proactive recovery.</td><td valign="top">用智能体任务图预判操作失败并规划纠正步骤，通过显式记录依赖来支持主动恢复。</td></tr>
</table>
</details>

<details>
<summary><code>2018</code> &nbsp;[236] Behavior Trees in Robotics and AI: An Introduction &nbsp;<a href="https://doi.org/10.1201/9780429489105">[Book]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Behavior trees express tasks as hierarchies of nodes that report running, success, or failure. Sequence nodes encode dependencies, while fallback nodes select alternatives when a branch fails. The formalism gives the survey a reference point for explicit recovery and reactive coordination. In robotics deployments, condition nodes still need reliable observation and action interfaces.</td><td valign="top">行为树用层级节点表达任务，各节点报告运行中、成功或失败。顺序节点编码依赖关系，回退节点在分支失败时选择替代路径。这一形式化方法为综述讨论显式恢复与反应式编排提供了参照。机器人系统中的条件节点仍需要可靠的观测与动作接口。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[237] <strong>ReCaP</strong>: Resumable Code as Policy with On-Demand LLM Recovery &nbsp;<a href="https://arxiv.org/abs/2612.17848">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ReCaP suspends a running program when a disturbance requires help. A language model handles the unexpected case and returns control to the program so execution can resume.</td><td valign="top">ReCaP 在扰动需要干预时暂停程序，按需调用语言模型处理意外情况，再把控制权交还给原程序继续执行。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[238] <strong>Recover, Discover, Plan</strong>: Learning Skills and Concepts from Robot Failures &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.18328">[Paper]</a> <a href="https://openreview.net/forum?id=HuFkyUA5RR">[CoRL 2026]</a> <a href="https://github.com/Jaraxxus-Me/ReSYNC">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses robot failures as opportunities to discover skills and task concepts that can inform later planning. It connects recovery traces to reusable capabilities beyond the immediate episode.</td><td valign="top">从机器人失败中发现可以服务后续规划的技能与任务概念，把当次恢复记录转化为之后可复用的能力。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[239] Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections &nbsp;<a href="https://doi.org/10.1109/ICRA57147.2024.10610455">[Paper]</a> <code>ICRA 2024</code> <a href="https://github.com/Stanford-ILIAD/droc">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DROC takes online language corrections about a plan or a skill, responds during execution, and distills reusable knowledge from the feedback. It retrieves past corrections using task semantics and visual similarity, then adapts a plan or skill to the current scene. Its experiments examine transfer to new objects and configurations and show how human corrections can become cross-episode memory.</td><td valign="top">DROC 接收针对计划或技能的在线语言纠正，在当前执行中作出调整，并从纠正中提炼可复用知识。它依据任务语义和视觉相似度检索历史反馈，再为当前场景调整计划或技能。论文考察了向新物体与新布局的迁移，展示了人工干预如何转化为跨任务记忆。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;A self-reconfigurable multi-robot manufacturing cell: distributed fault compensation and task redistribution under robot failure &nbsp;<a href="https://doi.org/10.1007/s00170-026-19774-z">[Paper]</a> &nbsp;<a href="https://link.springer.com/article/10.1007/s00170-026-19774-z">[Int J Adv Manuf Technol 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">In a three-robot manufacturing cell, the controller reassigns pending operations after a KR60 stop to a KR16 with overlapping capabilities. The cell has no second robot that can take over welding.</td><td valign="top">在三机器人制造单元中，KR60 停机后，控制系统把待执行工序交给具有相应能力的 KR16。单元内只有一台机器人能焊接，无法用同样的办法接管焊接任务。</td></tr>
</table>
</details>

</details>

<a name="sec-5"></a>
<a name="experience-reuse-and-continual-learning"></a>

## §5 &nbsp; Experience reuse and continual learning

> **The same execution record can inform a future decision, change how the harness operates or become training data for the model.**

External memory lets the robot retrieve a relevant experience while keeping its runtime procedures and model weights fixed. The harness itself can also adapt by revising skills, monitors or scheduling rules. A third path uses selected trajectories and human interventions to update the model. Redeploying the new policy then changes which experiences the robot collects.

The wider the impact of a change, the more broadly it needs to be tested. A retrieved correction needs to fit the current scene, while a revised skill needs to work in combination with other skills. Evaluating a new policy requires testing transfer to unseen tasks, checking for losses on earlier ones and accounting for computation and human effort.

<p align="center">
  <a href="figure/fig06-experience.png?raw=true"><img src="figure/fig06-experience.png" width="100%" alt="The learning loop records execution evidence and carries it into later episodes through external memory, a validated harness revision or a redeployed model checkpoint."></a>
</p>

**Fig. 6 · How a failed grasp can improve a later attempt.** The recorded trajectory, intervention and verified outcome can support three kinds of change. The robot can retrieve the correction in a similar scene, revise a retry rule or train a policy on the corrected trajectory. The revised rule or policy needs validation before deployment.

<a name="sec-5-1"></a>
<a name="experience-representation-storage-and-retrieval"></a>

<details>
<summary><strong>5.1 Experience representation, storage, and retrieval</strong></summary>

The harness can store complete trajectories, selected observations or lessons distilled from corrections. Indexing them by task and physical context helps it retrieve relevant evidence without loading the entire history. A superficially similar episode can mislead the robot if the original conditions no longer hold.

<details>
<summary><code>2026</code> &nbsp;[52] <strong>Harness VLA</strong>: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.08448">[Paper]</a> <a href="https://github.com/RLinf/RPent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Harness VLA uses agent-side memory and orchestration around a frozen VLA to make manipulation primitives more dependable. It offers a comparison where the policy stays fixed and the runtime changes.</td><td valign="top">Harness VLA 在冻结 VLA 的外围加入记忆与编排，以提高操作原语的可靠性，可作为固定策略、改变运行时的比较案例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[146] <strong>MessyMem</strong>: Learning-from-Doing Memory for Mobile Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.15976">[Paper]</a> <a href="https://openreview.net/forum?id=GqqwqejrTq">[CoRL 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MessyMem examines memory built from the agent&#x27;s own mobile manipulation experience. It offers a case for indexing prior outcomes for later use and deciding whether a past episode is relevant to an altered scene or a new task.</td><td valign="top">MessyMem 探索从移动操作智能体自身的任务经历中构建记忆。它提供了一个研究实例：如何索引过去的运行结果，以及如何判断某段经验对于变化后的场景或新任务仍然有用。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[164] <strong>ReMEmbR</strong>: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation &nbsp;<a href="https://doi.org/10.1109/ICRA55743.2025.11127706">[Paper]</a> <code>ICRA 2025</code> <a href="https://github.com/NVIDIA-AI-IOT/remembr">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ReMEmbR builds spatiotemporal memory that a robot can query during long-horizon navigation. It ties recalled observations to where and when the robot saw them.</td><td valign="top">ReMEmbR 为长时程导航构建可查询的时空记忆，把回忆中的观测与机器人何时、何地看到它关联起来。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[165] <strong>GOAT</strong>: GO to Any Thing &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.073">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p073.html">[RSS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">GOAT studies navigation to goals expressed in different modalities and remembers previously visited places. It is a reference for reusing spatial information across sequential navigation tasks.</td><td valign="top">GOAT 研究多种模态指定的目标导航，并记住先前访问的位置，为连续导航任务间复用空间信息提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[192] <strong>RoboHarness</strong>: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.18060">[Paper]</a> <a href="https://arxiv.org/abs/2607.18060">[ECCV 2026 Agent in the World Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses descriptions of policy applicability and prior execution experience to select and coordinate heterogeneous robot policies. Its contribution is an orchestration approach for matching a skill to the current conditions and managing handoffs. It is a useful case for comparing interface compatibility with the actual conditions under which policies can substitute for one another.</td><td valign="top">RoboHarness 利用策略适用条件和历史执行记录，选择并协调不同的机器人策略。它讨论了如何让技能选择适应现场条件，以及如何安排技能之间的交接。它适合用来分析接口相同的两个策略在什么条件下才真的可以互换。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[239] Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections &nbsp;<a href="https://doi.org/10.1109/ICRA57147.2024.10610455">[Paper]</a> <code>ICRA 2024</code> <a href="https://github.com/Stanford-ILIAD/droc">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DROC takes online language corrections about a plan or a skill, responds during execution, and distills reusable knowledge from the feedback. It retrieves past corrections using task semantics and visual similarity, then adapts a plan or skill to the current scene. Its experiments examine transfer to new objects and configurations and show how human corrections can become cross-episode memory.</td><td valign="top">DROC 接收针对计划或技能的在线语言纠正，在当前执行中作出调整，并从纠正中提炼可复用知识。它依据任务语义和视觉相似度检索历史反馈，再为当前场景调整计划或技能。论文考察了向新物体与新布局的迁移，展示了人工干预如何转化为跨任务记忆。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[240] <strong>Synapse</strong>: Trajectory-as-Exemplar Prompting with Memory for Computer Control &nbsp;<a href="https://doi.org/10.48550/arXiv.2306.07863">[Paper]</a> <a href="https://iclr.cc/virtual/2024/poster/18701">[ICLR 2024]</a> <a href="https://github.com/ltzheng/Synapse">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Synapse retrieves prior trajectories as examples for a computer-control agent. The mechanism is a digital analogue for conditioning decisions on relevant episodes rather than static instructions alone.</td><td valign="top">Synapse 为电脑操作智能体检索历史轨迹作为示例，是用相关经历辅助决策的一项数字环境参照。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[241] <strong>Reflexion</strong>: Language Agents with Verbal Reinforcement Learning &nbsp;<a href="https://doi.org/10.52202/075280-0377">[Paper]</a> <a href="https://neurips.cc/virtual/2023/poster/70114">[NeurIPS 2023]</a> <a href="https://github.com/noahshinn/reflexion">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reflexion records verbal feedback about earlier attempts and retrieves it on retries. It illustrates improving behavior across attempts through memory without updating model weights.</td><td valign="top">Reflexion 将早期尝试的文字反馈写入记忆，并在重试时取回，展示在不更新模型权重的情况下利用经验改进。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[242] Agent Workflow Memory &nbsp;<a href="https://doi.org/10.48550/arXiv.2409.07429">[Paper]</a> <a href="https://proceedings.mlr.press/v267/wang25bx.html">[ICML 2025]</a> <a href="https://github.com/zorazrw/agent-workflow-memory">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Agent Workflow Memory induces reusable procedures from previous executions and reuses them on subsequent tasks. It is a digital counterpart to maintaining a library of robot routines.</td><td valign="top">Agent Workflow Memory 从先前执行中归纳可复用流程，并用于后续任务，可作为机器人流程库的数字环境参照。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[243] <strong>ExpeL</strong>: LLM Agents Are Experiential Learners &nbsp;<a href="https://doi.org/10.1609/aaai.v38i17.29936">[Paper]</a> <code>AAAI 2024</code> <a href="https://github.com/LeapLabTHU/ExpeL">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ExpeL extracts reusable lessons from collected experiences and recalls relevant examples at decision time. It provides a reference for assessing experience selection and transfer.</td><td valign="top">ExpeL 从历史经历提取可复用经验，并在决策时回忆相关实例，为评估经验筛选和跨任务迁移提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[244] <strong>Generative Agents</strong>: Interactive Simulacra of Human Behavior &nbsp;<a href="https://doi.org/10.1145/3586183.3606763">[Paper]</a> <code>UIST 2023</code> <a href="https://github.com/joonspk-research/generative_agents">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Generative Agents organize observations into memory, reflection, and planning for simulated characters. The architecture is a conceptual reference for separating raw episodes from higher-level summaries.</td><td valign="top">Generative Agents 为仿真人物组织观测、记忆、反思和规划，可用于区分原始经历与高层摘要的职责。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[245] <strong>EmbodiEvo</strong>: Continual Experience Evolution for Self-Improving Embodied Agents &nbsp;<a href="https://arxiv.org/abs/2612.03276">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiEvo adds and revises nodes and edges in an experience graph as execution feedback arrives.</td><td valign="top">EmbodiEvo 根据执行反馈增补和修订经验图中的节点与关系。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[246] <strong>TouchMem</strong>: Improving Embodied Coding Agents with Tactile Memory &nbsp;<a href="https://arxiv.org/abs/2612.01109">[Paper]</a> <a href="https://github.com/FVL-Repo/TouchMem">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TouchMem consolidates records of contact across episodes into a tactile skill library for coding agents.</td><td valign="top">TouchMem 将跨回合的接触记录整理为编码智能体可调用的触觉技能库。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[247] On the Effectiveness of Retrieval, Alignment, and Replay in Manipulation &nbsp;<a href="https://doi.org/10.1109/LRA.2024.3349832">[Paper]</a> <code>IEEE RA-L 2024</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies how retrieving, aligning, and replaying trajectories affects manipulation. It makes alignment between an old demonstration and the present scene an explicit part of reuse.</td><td valign="top">研究轨迹检索、对齐和重放对机器人操作的影响，将旧示范与当前场景之间的匹配明确纳入经验复用。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[248] VLM Agents Generate Their Own Memories: Distilling Experience into Embodied Programs of Thought &nbsp;<a href="https://doi.org/10.52202/079017-2418">[Paper]</a> <a href="https://neurips.cc/virtual/2024/poster/96600">[NeurIPS 2024]</a> <a href="https://github.com/Gabesarch/ICAL">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Distills embodied experience into program-like memories that VLM agents can use on later tasks. It illustrates a representation that retains action structure rather than only a narrative summary.</td><td valign="top">把具身经历提炼为 VLM 智能体日后可用的程序式记忆，保留动作结构，使经验可供后续操作使用。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[249] <strong>CARE-VLA</strong>: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning &nbsp;<a href="https://arxiv.org/abs/2612.05148">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CARE-VLA retrieves individual action primitives together with their recorded outcomes for the current planning step.</td><td valign="top">CARE-VLA 为当前规划步骤检索动作原语及其以往执行结果。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[250] <strong>MIKU</strong>: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering &nbsp;<a href="https://arxiv.org/abs/2612.00519">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MIKU retrieves human corrections when a frozen policy encounters a state similar to an earlier intervention.</td><td valign="top">当冻结策略遇到与先前干预相似的状态时，MIKU 检索相应的人工纠正经验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[251] <strong>RAEM</strong>: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.12668">[Paper]</a> <code>AAAI 2027 · author-reported</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RAEM credits memory writes when a later successful segment retrieves the stored frame. Its memory policy also accounts for retention cost.</td><td valign="top">RAEM 在后续成功片段检索到历史帧时奖励早先的写入决策，同时计入保存成本。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.31068">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Continual RUA links manipulation records to RGB-D observations before and after an action. In Isaac Sim, the authors reset the conversation and workspace between tasks while retaining external world state.</td><td valign="top">Continual RUA 将操作记录关联到动作前后的 RGB-D 观测。作者在 Isaac Sim 中逐任务清空对话和工作区，同时保留外部世界状态。</td></tr>
</table>
</details>

</details>

<a name="sec-5-2"></a>
<a name="harness-adaptation-and-capability-evolution"></a>

<details>
<summary><strong>5.2 Harness adaptation and capability evolution</strong></summary>

With model weights fixed, the system can add a skill, revise a monitor or change how it selects tools and manages memory. Physical trials are costly and a local fix can disrupt other tasks. Independent checks on held-out tasks and a way to roll back changes help manage that risk. The underlying model still limits what the harness can achieve.

<details>
<summary><code>2026</code> &nbsp;[46] <strong>Self-Improving Embodied Agents</strong>: Making the Leap from Virtual to Real Worlds &nbsp;<a href="https://arxiv.org/abs/2611.39809">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines how self-improving embodied agents move from virtual tasks toward real-world deployment. Its relevance is the transfer of experience and the need to retest learned behavior under physical constraints.</td><td valign="top">讨论具身智能体如何从虚拟任务迁移至真实环境并持续改进，重点关联经验转移和物理条件下的再验证。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[54] <strong>Voyager</strong>: An Open-Ended Embodied Agent with Large Language Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2305.16291">[Paper]</a> <a href="https://openreview.net/forum?id=ehfRiF0R3a">[TMLR 2024]</a> <a href="https://github.com/MineDojo/Voyager">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Voyager combines an automatic curriculum, an executable skill library, and feedback-driven iteration in Minecraft. It is a virtual-world reference for accumulating reusable agent skills over time.</td><td valign="top">Voyager 在 Minecraft 中结合自动课程、可执行技能库和反馈迭代，是虚拟环境里持续积累可复用技能的参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[192] <strong>RoboHarness</strong>: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.18060">[Paper]</a> <a href="https://arxiv.org/abs/2607.18060">[ECCV 2026 Agent in the World Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses descriptions of policy applicability and prior execution experience to select and coordinate heterogeneous robot policies. Its contribution is an orchestration approach for matching a skill to the current conditions and managing handoffs. It is a useful case for comparing interface compatibility with the actual conditions under which policies can substitute for one another.</td><td valign="top">RoboHarness 利用策略适用条件和历史执行记录，选择并协调不同的机器人策略。它讨论了如何让技能选择适应现场条件，以及如何安排技能之间的交接。它适合用来分析接口相同的两个策略在什么条件下才真的可以互换。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[238] <strong>Recover, Discover, Plan</strong>: Learning Skills and Concepts from Robot Failures &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.18328">[Paper]</a> <a href="https://openreview.net/forum?id=HuFkyUA5RR">[CoRL 2026]</a> <a href="https://github.com/Jaraxxus-Me/ReSYNC">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses robot failures as opportunities to discover skills and task concepts that can inform later planning. It connects recovery traces to reusable capabilities beyond the immediate episode.</td><td valign="top">从机器人失败中发现可以服务后续规划的技能与任务概念，把当次恢复记录转化为之后可复用的能力。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[252] <strong>DSPy</strong>: Compiling Declarative Language Model Calls into Self-Improving Pipelines &nbsp;<a href="https://doi.org/10.48550/arXiv.2310.03714">[Paper]</a> <a href="https://iclr.cc/virtual/2024/poster/17642">[ICLR 2024]</a> <a href="https://github.com/stanfordnlp/dspy">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DSPy composes declarative language-model calls and optimizes their prompts or examples against a task metric. It provides a software precedent for adapting orchestration while keeping the underlying model fixed.</td><td valign="top">DSPy 用声明式方式组合语言模型调用，并用任务指标优化提示或示例，为固定模型、优化编排提供软件参照。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[253] Optimizing Generative AI by Backpropagating Language Model Feedback &nbsp;<a href="https://doi.org/10.1038/s41586-025-08661-4">[Paper]</a> <code>Nature 2025</code> <a href="https://github.com/zou-group/textgrad">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">TextGrad propagates language feedback through a computation graph to improve prompts and other text-valued components. It is a reference for optimizing agent pipelines from structured feedback.</td><td valign="top">TextGrad 沿计算图传递语言反馈来改进提示与其他文本组件，为依据结构化反馈优化智能体流程提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[254] Automated Design of Agentic Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2408.08435">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/28073">[ICLR 2025]</a> <a href="https://github.com/ShengranHu/ADAS">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Explores automatically proposing and evaluating agent designs. It provides a reference for treating the agent&#x27;s surrounding workflow as a searchable object rather than a fixed implementation.</td><td valign="top">探索自动提出和评估智能体设计，把外围流程视为可搜索和改进的对象。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[255] <strong>AFlow</strong>: Automating Agentic Workflow Generation &nbsp;<a href="https://doi.org/10.48550/arXiv.2410.10762">[Paper]</a> <a href="https://iclr.cc/virtual/2025/oral/31731">[ICLR 2025]</a> <a href="https://github.com/FoundationAgents/AFlow">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AFlow searches over executable agent workflows. It provides a digital reference for comparing alternative orchestrations under an evaluation objective.</td><td valign="top">AFlow 对可执行的智能体流程进行搜索，为按评测目标比较不同编排方案提供数字环境参照。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[256] <strong>Gödel Agent</strong>: A Self-Referential Agent Framework for Recursively Self-Improvement &nbsp;<a href="https://doi.org/10.18653/v1/2025.acl-long.1354">[Paper]</a> <code>ACL 2025</code> <a href="https://github.com/Arvid-pku/Godel_Agent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Gödel Agent explores a self-referential framework for recursive agent improvement. It motivates tracking proposed changes and separating the system being modified from the evaluation used to accept changes.</td><td valign="top">Gödel Agent 探索自指的递归自改进框架，提示需要记录候选改动，并区分被更新系统和用于验收更新的评测。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[257] <strong>Self-Harness</strong>: Harnesses That Improve Themselves &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.09498">[Paper]</a> <a href="https://github.com/qzzqzzb/Self-Harness">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Self-Harness treats the support runtime itself as a target for improvement. It is a reference for evaluating runtime updates separately from changes to model weights.</td><td valign="top">Self-Harness 将外围运行时本身作为改进对象，为单独评估运行时更新与模型权重变化提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[258] <strong>Lifelong Robot Library Learning</strong>: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models &nbsp;<a href="https://doi.org/10.1109/ICRA57147.2024.10611448">[Paper]</a> <code>ICRA 2024</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Lifelong Robot Library Learning constructs reusable, composable robot skills with the help of language models. In the survey&#x27;s taxonomy it illustrates change at the skill-library level. Evaluation should check whether a new skill transfers and composes with earlier capabilities.</td><td valign="top">Lifelong Robot Library Learning 借助语言模型构建可以组合、复用的机器人技能。它对应综述中技能库层面的能力演化，评测应同时考察新技能能否迁移，以及能否与已有能力组合。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[259] <strong>GaP</strong>: A Graph-as-Policy Multi-Agent Self-Learning Harness for Variational Automation Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.05369">[Paper]</a> <a href="https://openreview.net/forum?id=C96z0RnFh8">[CoRL 2026]</a> <a href="https://github.com/graph-robots/graph-as-policy">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">GaP represents a policy as a graph that multiple agents can learn and adapt for automation tasks. It is relevant to making capabilities and their transitions explicit and editable.</td><td valign="top">GaP 用可由多个智能体学习和调整的图表示自动化策略，适合研究如何让能力及其转移关系显式、可修改。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[260] <strong>RoboEden</strong>: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice &nbsp;<a href="https://arxiv.org/abs/2612.08837">[Paper]</a> <a href="https://github.com/RoboticSJTU/RoboEden">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses observations of a scene to organize autonomous practice of reusable skills.</td><td valign="top">根据场景观测组织可复用技能的自主练习。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[261] <strong>DexRUA-Zero</strong>: Spanning Dexterous Manipulation via Agent-Explored Skill Bases for Zero-Shot Generalization &nbsp;<a href="https://arxiv.org/abs/2612.10606">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DexRUA-Zero derives reusable skill specifications from object-state changes across dexterous manipulation tasks.</td><td valign="top">DexRUA-Zero 从不同灵巧操作任务中的物体状态变化提取可复用的技能规范。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[262] <strong>RTGR</strong>: Request, Teach, Ground, and Reuse for Agentic Robot Skill Learning through Kinesthetic Teaching &nbsp;<a href="https://arxiv.org/abs/2612.20904">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RTGR requests physical teaching and stores a demonstrated skill after replay and operator confirmation.</td><td valign="top">RTGR 按需请求手把手示教，并在回放和操作者确认后才保存示范技能。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[263] <strong>DemoEvo</strong>: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills &nbsp;<a href="https://arxiv.org/abs/2612.19550">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Starts from one teleoperated example and refines the robot program in reconstructed simulation.</td><td valign="top">从一次遥操作示范出发，在重建仿真中改进机器人程序。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[264] Embodied Lifelong Learning for Task and Motion Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.06870">[Paper]</a> <a href="https://proceedings.mlr.press/v229/mendez-mendez23a.html">[CoRL 2023]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies lifelong acquisition and reuse of capabilities for task and motion planning. It connects prior task experience to solving later problems under geometric constraints.</td><td valign="top">研究任务与运动规划能力的终身获取和复用，将已有任务经验用于求解后续受几何约束的问题。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[265] <strong>SteeringRSI</strong>: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies &nbsp;<a href="https://arxiv.org/abs/2612.08756">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Converts separate adaptation experiences into steering signals for future deployments.</td><td valign="top">将不同适配经历转为后续部署可用的引导信号。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[266] Self-Evolving Embodied Agents via Skill-Harness Evolution &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.11350">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies co-evolution of reusable skills and their supporting harness. It gives a setting for evaluating changes to the capabilities and how those capabilities are called together.</td><td valign="top">研究可复用技能与支撑 Harness 的共同演化，为同时评测能力本身及其调用方式的改动提供场景。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[267] <strong>Zetta ζ</strong>: An Efficient Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.16590">[Paper]</a> <a href="https://github.com/air-embodied-brain/Zetta-Embodiment">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Zetta presents a closed-loop embodied harness for self-evolution. Its positioning is useful for examining where verified execution can feed back into changes to the runtime or policies.</td><td valign="top">Zetta 提出面向自演化的具身闭环 Harness，可用于考察经过验证的执行结果如何反馈到运行时或策略更新。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[268] <strong>ASPIRE</strong>: Agentic Skills Discovery for Robotics &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.00272">[Paper]</a> <a href="https://github.com/NVlabs/ASPIRE">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ASPIRE studies discovery of robot skills through agentic exploration. It is relevant to expanding a skill library and evaluating whether discovered skills can be invoked again reliably.</td><td valign="top">ASPIRE 研究通过智能体探索发现机器人技能，关注如何扩展技能库，以及新技能能否在后续任务中可靠调用。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[269] <strong>ARISE</strong>: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree &nbsp;<a href="https://arxiv.org/abs/2612.24235">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ARISE rehearses actions and revises the stages implicated in a failure within a structured skill tree.</td><td valign="top">ARISE 预演动作，定位技能树中与失败相关的阶段并针对性修订。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[270] <strong>GigaEvo-Robotics</strong>: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots &nbsp;<a href="https://arxiv.org/abs/2612.02290">[Paper]</a> <a href="https://github.com/CognitiveAISystems/GigaEvo-Robotics">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Turns failed rollouts into reusable skills and tests them in simulation and on hardware.</td><td valign="top">从失败轨迹改进可复用技能，并在仿真与真机中检验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[271] <strong>KARD</strong>: A Systematic Design of Robot-Use Agents for Complex Bimanual Manipulation Tasks &nbsp;<a href="https://arxiv.org/abs/2612.01893v2">[Paper]</a> &nbsp;<a href="https://arxiv.org/abs/2612.01893v1">[v1]</a> &nbsp;<a href="https://github.com/Robo-Harness/KnowinAgent-for-RoboDojo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The survey cites the first version as KnowinAgent-for-RoboDojo Technical Report. In the revised paper, KARD-RSI removes scene-specific coordinates and angles during review and freezes the skill before testing on new layouts. KARD-Uni runs without task-specific practice.</td><td valign="top">综述按初版题名 KnowinAgent-for-RoboDojo Technical Report 引用。新版中，KARD-RSI 在复盘时移除场景特定的坐标和角度，冻结技能后再测试新布局。KARD-Uni 无需针对任务练习。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[272] <strong>BennuFork</strong>: Scaling Agent Forks at Development Time for LLM-Free Robot Policies &nbsp;<a href="https://arxiv.org/abs/2612.07080">[Paper]</a> <a href="https://github.com/Embodion/BennuFork">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BennuFork compares competing revisions from a fixed starting program in each round and checks them in paired simulations.</td><td valign="top">BennuFork 每轮从同一个固定程序出发探索不同修改，并在配对仿真中核验结果。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[273] <strong>R²SI</strong>: Recursive Robot Self-Improvement for Generalizable Embodied Agents &nbsp;<a href="https://arxiv.org/abs/2612.11024">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">R²SI revises shared instructions, Python tools and execution settings while keeping the model weights fixed.</td><td valign="top">R²SI 在模型权重固定时修改共享指令、Python 工具与执行设置。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[274] <strong>Social Harness</strong>: Continual Self-Improvement for Robot Social Intelligence &nbsp;<a href="https://arxiv.org/abs/2612.08766">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Treats social interactions during deployment as supervision for future robot behavior.</td><td valign="top">将部署中的社会交互转为后续机器人行为的监督信息。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[275] <strong>ENPIRE</strong>: Agentic Robot Policy Self-Improvement in the Real World &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.19980">[Paper]</a> <a href="https://openreview.net/forum?id=0cK9Wf9Eeq">[CoRL 2026]</a> <a href="https://github.com/NVlabs/ENPIRE">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ENPIRE studies agent-driven robot policy improvement in the real world. It is a case for tracing how physical rollouts become feedback and how improvements are verified after redeployment.</td><td valign="top">ENPIRE 研究真实环境中的智能体驱动机器人策略改进，可用来追踪实际运行如何产生反馈，以及再部署后如何验证改动。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[276] <strong>CoGrow</strong>: Agentic Co-Evolution for Mastering Long-Horizon Tasks &nbsp;<a href="https://arxiv.org/abs/2612.18192">[Paper]</a> <a href="https://github.com/PKU-VaLuE-Lab/CoGrow">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Updates the planner and controller together on long-horizon tasks.</td><td valign="top">在长程任务中协同更新规划器与控制器。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[277] Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice &nbsp;<a href="https://arxiv.org/abs/2612.18043">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RePract uses recovery outcomes and the recurrence of deployment failures to choose what the robot should practice in simulation next.</td><td valign="top">RePract 根据恢复结果和部署中各类失败的复发频率，选择下一轮仿真练习内容。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;Scaling Unattended Evolution of Robot-Use Agents in the Real World &nbsp;<a href="https://arxiv.org/abs/2612.27471">[Paper]</a> &nbsp;<a href="https://github.com/PhysicalRSI/COHERE">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">COHERE alternates execution and scene reset on five bimanual stations while a separate process updates the shared library. The authors count how many distinct skills other robots read and how many tools they call.</td><td valign="top">COHERE 在五套双臂平台上交替执行任务和重置场景，另一个进程异步更新共享库。作者分别统计其他构型的机器人读过多少种技能说明、调用过多少种工具。</td></tr>
</table>
</details>

</details>

<a name="sec-5-3"></a>
<a name="training-data-and-feedback-loops"></a>

<details>
<summary><strong>5.3 Training data flywheel and feedback loop</strong></summary>

Robots in the field, human operators and simulated environments provide different examples of failure and correction. The feedback loop closes when a policy trained on selected examples returns to deployment and changes the data collected next. Learning curves on held-out tasks show whether gains justify the cost of supervision, resets and training.

<details>
<summary><code>2024</code> &nbsp;[27] <strong>AutoRT</strong>: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2401.12963">[Paper]</a> <a href="https://arxiv.org/abs/2401.12963">[ICRA 2024 VLMNM Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AutoRT uses foundation models for scene understanding and task proposal and coordinates a fleet of robots that execute tasks and collect interaction data. Task selection and execution are bounded by safety measures, so data collection depends on live scenes and the robots’ available capabilities. The survey treats it as a data-collection example: the stronger claim of a closed data flywheel requires redeployment to shape subsequent data collection.</td><td valign="top">AutoRT 用基础模型理解场景、提出可收集数据的任务，并协调多台机器人执行和记录交互。任务选择与执行受到安全措施约束，采集内容因此取决于现场条件与机器人能力。综述将它作为数据采集的例子；要验证闭合的数据飞轮，还需观察重新部署的模型如何影响下一轮数据采集。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[31] <strong>Supervise, Intervene, Improve</strong>: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators &nbsp;<a href="https://arxiv.org/abs/2612.02316">[Paper]</a> <a href="https://github.com/supervise-intervene-improve/Supervise-Intervene-Improve">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">In a MuJoCo study, operators supervised multiple simulated manipulators and provided corrections for offline policy updates.</td><td valign="top">在 MuJoCo 实验中，操作者监督多台仿真机械臂并提供纠正示范，供策略离线更新。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[46] <strong>Self-Improving Embodied Agents</strong>: Making the Leap from Virtual to Real Worlds &nbsp;<a href="https://arxiv.org/abs/2611.39809">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines how self-improving embodied agents move from virtual tasks toward real-world deployment. Its relevance is the transfer of experience and the need to retest learned behavior under physical constraints.</td><td valign="top">讨论具身智能体如何从虚拟任务迁移至真实环境并持续改进，重点关联经验转移和物理条件下的再验证。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[278] On-Policy Distillation for Compact VLM Planners in Physical Harnesses &nbsp;<a href="https://arxiv.org/abs/2612.03077">[Paper]</a> <a href="https://github.com/LilRodriguez/opd4phyAgent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Distills a teacher into a smaller planner using states encountered by the student.</td><td valign="top">在学生实际访问的状态上蒸馏教师，训练小型规划器。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[279] <strong>InSync</strong>: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning &nbsp;<a href="https://arxiv.org/abs/2612.04415">[Paper]</a> <a href="https://github.com/InSync-robotics/InSync">[Code]</a> <a href="https://huggingface.co/insync-robotics/ebalfred-qwen35-insync/tree/main">[EB-ALFRED weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">InSync trains a planner using turn-level feedback from a fixed executor, making the coordination between reasoning and action a learning target.</td><td valign="top">InSync 通过固定执行器的逐轮反馈训练规划器，让推理与执行之间的协调成为学习目标。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[280] <strong>PAT</strong>: A Local Physical Agent That Teaches Its Own VLA &nbsp;<a href="https://arxiv.org/abs/2612.04896">[Paper]</a> <a href="https://github.com/LukeLIN-web/PAT">[Code]</a> <a href="https://huggingface.co/juyil/PAT-orchestrator/tree/main">[Orchestrator weights]</a> <a href="https://huggingface.co/juyil/PAT-pi05/tree/main">[Policy weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PAT trains a VLA to follow the orchestrator’s subgoals and distills the orchestrator for local deployment.</td><td valign="top">PAT 训练 VLA 遵循编排器给出的子目标，再蒸馏编排器以便本地部署。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[281] <strong>LoopEngine</strong>: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts &nbsp;<a href="https://arxiv.org/abs/2612.06147">[Paper]</a> <a href="https://github.com/BofangJia/LoopEngine">[Code]</a> <a href="https://huggingface.co/collections/bofang1227/loopengine-6b0bae6562edc30a0f2fd2b0">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LoopEngine redeploys the updated policy to collect the next round of trajectories for post-training.</td><td valign="top">LoopEngine 将更新后的策略重新部署，由它采集下一轮后训练所用的轨迹。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[282] <strong>CoEvoDAgger</strong>: A Self-Improving Agentic DAgger Framework for Robot Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.13474">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CoEvoDAgger updates the student policy while the frozen teacher draws on an evolving library of skills and code.</td><td valign="top">CoEvoDAgger 微调学生策略，同时让权重冻结的教师使用持续更新的技能和代码库。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[283] <strong>WebRL</strong>: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.02337">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/28354">[ICLR 2025]</a> <a href="https://github.com/THUDM/WebRL">[Source]</a> <a href="https://huggingface.co/zai-org/webrl-llama-3.1-8b/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">WebRL uses an evolving online curriculum for reinforcement learning on web tasks. It provides a digital comparison for how outcomes from deployment can shift later training examples.</td><td valign="top">WebRL 在网页任务上使用在线演化课程做强化学习，可作为实际运行结果影响后续训练样本分布的数字对照。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[284] <strong>DigiRL</strong>: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning &nbsp;<a href="https://doi.org/10.48550/arXiv.2406.11896">[Paper]</a> <a href="https://neurips.cc/virtual/2024/poster/96658">[NeurIPS 2024]</a> <a href="https://github.com/DigiRL-agent/digirl">[Code]</a> <a href="https://huggingface.co/collections/JackBAI/digirl-6682ea42bdfb5af9bfc5f29f">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DigiRL trains device-control agents through autonomous reinforcement learning in real device environments. It provides a digital analogue for continual collection, feedback, and policy updates.</td><td valign="top">DigiRL 在实际设备环境中通过自主强化学习训练设备控制智能体，可作为持续采集、反馈和更新策略的数字参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[285] <strong>ActiveMoMa</strong>: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.03729">[Paper]</a> <a href="https://github.com/Gamma-Robot/ActiveMoMa">[Code]</a> <a href="https://huggingface.co/GammaRobotics/ActiveMoMa/tree/main">[Adapter]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ActiveMoMa tests recovery proposals from saved failure states before distilling verified behavior into a mobile manipulation policy.</td><td valign="top">ActiveMoMa 从保存的失败状态出发测试恢复方案，再将核验过的行为蒸馏到移动操作策略。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[286] <strong>Code as DAgger</strong>: Teaching Robot Policies to Recover through Agentic Coding &nbsp;<a href="https://arxiv.org/abs/2612.10332">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses reusable code to teach policies how to recover from their own deviations.</td><td valign="top">通过可复用代码教策略从自身造成的偏差中恢复。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[287] <strong>Fleet-DAgger</strong>: Interactive Robot Fleet Learning with Scalable Human Supervision &nbsp;<a href="https://proceedings.mlr.press/v205/hoque23a.html">[Paper]</a> <code>CoRL 2022</code> <a href="https://github.com/ryanhoque/physical-IFL">[Experiment code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Fleet-DAgger studies interactive imitation learning when multiple robots share a limited pool of human supervisors. The system prioritizes requests for intervention and collects corrective demonstrations while policies are deployed. It is relevant to experience transformation because supervision allocation shapes both which failures get resolved and which corrective data the next training round receives.</td><td valign="top">Fleet-DAgger 研究多台机器人共享有限人类监督资源时的交互式模仿学习。系统为需要干预的请求分配优先级，并在策略运行中采集纠正示范。它说明了监督资源如何分配既影响哪些失败能得到处理，也决定下一轮训练能获得哪些纠正数据。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[288] Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning &nbsp;<a href="https://doi.org/10.1126/scirobotics.ads5033">[Paper]</a> <code>Sci. Robot. 2025</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses human interventions during robot execution to supply corrective actions for policy learning. A human can rescue a run and provide a correction that is useful to train the next policy. In the survey, this is a concrete link between immediate recovery and the collection of on-policy supervision.</td><td valign="top">HIL-SERL 在真机执行过程中允许人员临时接管，既可以把机器人带出失败状态，也能提供纠正动作供策略学习。它在综述里连接了两类常被分别讨论的能力：当次恢复与在线收集策略改进所需的监督。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[289] <strong>REBOOT</strong>: Reuse Data for Bootstrapping Efficient Real-World Dexterous Manipulation &nbsp;<a href="https://proceedings.mlr.press/v229/hu23a.html">[Paper]</a> <code>CoRL 2023</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">This REBOOT work reuses data to bootstrap real-world dexterous manipulation. Its deployment focus includes how to collect repeated experience efficiently when resets are costly.</td><td valign="top">这项 REBOOT 工作复用数据以启动真机灵巧操作学习，关注重新布置成本较高时怎样更高效地收集反复执行经验。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[290] <strong>Deep RL at Scale</strong>: Sorting Waste in Office Buildings with a Fleet of Mobile Manipulators &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.022">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p022.html">[RSS 2023]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies fleet-scale deep reinforcement learning for sorting office waste with mobile manipulators. It offers evidence on the infrastructure needed to collect data and improve policies across robots.</td><td valign="top">研究用移动操作机器人集群进行办公室垃圾分类的规模化深度强化学习，为分析跨机器人采集与训练所需基础设施提供实例。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[291] <strong>π*₀.₆</strong>: A VLA That Learns From Experience &nbsp;<a href="https://doi.org/10.48550/arXiv.2511.14759">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p087.html">[RSS 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses robot experience, including outcome feedback and corrections, to improve a vision-language-action model after deployment. The case highlights the role of the harness in recording what happened and collecting useful training signals. A multi-round evaluation should report how redeployment changes subsequent data collection and failures.</td><td valign="top">π*0.6 利用真机运行经验，包括结果反馈和纠正，继续改进视觉语言动作模型。这个案例说明运行时要负责记录发生了什么，以及哪些反馈可以作为训练信号。多轮评测还需要报告重新部署怎样改变后续采集内容和失败分布。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[292] <strong>Learning While Deploying</strong>: Fleet-Scale Reinforcement Learning for Generalist Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.00416">[Paper]</a> <a href="https://openreview.net/forum?id=656PH9MVla">[CoRL 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines fleet-scale reinforcement learning in which deployed generalist robot policies continue to learn. It connects training schedules to monitoring live failures and collecting additional experience.</td><td valign="top">研究通用机器人策略在集群部署期间继续强化学习，把训练调度与在线失败监测及补采经验的流程联系起来。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[293] <strong>Learning from Fleet Experience</strong>: Collective Experience Learning Across 96 Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.25736">[Paper]</a> <a href="https://github.com/RLinf/RLinf">[RLinf code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Collective Experience Learning matches failures to successful segments from other robots using visual and proprioceptive state. The study spans 96 robots and gives extra weight to the retrieved corrections during training.</td><td valign="top">Collective Experience Learning 在 96 台机器人间共享经验。系统依据视觉和本体状态，为失败片段检索其他机器人的成功示范，并在训练时提高这些纠正样本的权重。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[294] Co-Evolving Robot Orchestrators and Policies through Deployment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09228">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines how robot orchestrators and learned policies evolve together during deployment. It highlights the need to log which component changed before assigning improvements to a particular mechanism.</td><td valign="top">考察调度编排器与学习型策略如何在部署中共同变化，提示归因改进前应记录究竟调整了哪个组件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[295] <strong>Cléo</strong>: From Robot-Use To Robot-Dev Agents &nbsp;<a href="https://arxiv.org/abs/2612.07934">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Cléo assigns an agent the work of building a simulation, generating training data and training a policy before deployment.</td><td valign="top">Cléo 让智能体在部署前建立仿真环境、生成训练数据并训练策略。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[296] <strong>MimicGen</strong>: A Data Generation System for Scalable Robot Learning Using Human Demonstrations &nbsp;<a href="https://proceedings.mlr.press/v229/mandlekar23a.html">[Paper]</a> <code>CoRL 2023</code> <a href="https://github.com/NVlabs/mimicgen">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MimicGen segments human demonstrations into object-centric subtasks, transforms trajectory segments to new object poses, and executes the adapted sequence in simulation. Successful generated episodes become additional imitation-learning data. The method shows how a small set of demonstrations can be reused across changed configurations when their subtask structure and object correspondences are available.</td><td valign="top">MimicGen 将人工示范拆成以物体为参照的子任务，把轨迹片段变换到新的物体位姿，再在仿真中执行组合后的序列。成功生成的轨迹用于扩充模仿学习数据。它展示了在能够识别子任务结构和物体对应关系时，如何把少量示范复用到不同配置。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[297] Reconciling Reality through Simulation: A Real-To-Sim-to-Real Approach for Robust Manipulation &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.015">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p015.html">[RSS 2024]</a> <a href="https://github.com/real-to-sim-to-real/RialToPolicyLearning">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Builds a real-to-sim-to-real route for robust manipulation, using a representation of the real scene to generate training experience in simulation. It offers a way to change task conditions efficiently before physical deployment.</td><td valign="top">用真实场景表示驱动仿真生成训练经验，再把策略迁回真机，为部署前高效改变任务条件提供了方法。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[298] <strong>Worlds in One Demo</strong>: A Synthetic Data Engine for Learning Open-World Mobile Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.13154">[Paper]</a> <a href="https://openreview.net/forum?id=w1x9MHo93E">[CoRL 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Worlds in One Demo studies synthetic data generation for open-world mobile manipulation from limited demonstrations. It is a case for evaluating diversity and transfer after scene augmentation.</td><td valign="top">Worlds in One Demo 研究从有限示范生成开放场景移动操作的合成数据，适合评估场景扩增后的数据多样性与迁移。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[299] <strong>SMART</strong>: Zero-Shot Sim-to-Real Articulated Object Manipulation via Large-Scale Synthetic Pretraining &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.07652">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SMART studies synthetic pretraining for zero-shot transfer to real articulated-object manipulation. It provides a benchmark case for training on varied virtual mechanisms and testing physical transfer.</td><td valign="top">SMART 研究大规模合成预训练能否零样本迁移到真实关节物体操作，为在多样虚拟机构上训练并检验物理迁移提供案例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[300] <strong>Guava</strong>: Distilling Frontier VLMs into a Compact Agent through a Robotic Manipulation Harness &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.18363">[Paper]</a> <a href="https://github.com/hdacnw/guava-release">[Source]</a> <a href="https://huggingface.co/AIcell/Guava-4B/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Guava uses a manipulation harness to distill knowledge from a frontier vision-language model into a smaller agent. It illustrates the runtime&#x27;s role in collecting transferable supervision.</td><td valign="top">Guava 通过机器人操作 Harness 将前沿视觉语言模型的能力蒸馏到较小智能体，展示运行时如何组织可迁移的监督数据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[301] <strong>F4R</strong>: Failure-Driven Recognition, Reconstruction, Refinement, and Redeployment for Continual Robot Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.35575">[Paper]</a> <a href="https://arxiv.org/abs/2609.35575">[AAAI 2027 · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">F4R uses a cycle of failure recognition, reconstruction, refinement, and redeployment. It treats failures as inputs to targeted updates that must be checked in later runs.</td><td valign="top">F4R 将识别失败、重建现场、改进和再部署串成循环，把失败作为有针对性更新的输入，并在后续运行中检验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[302] <strong>EmbodiRSI</strong>: Recursive Self-Improvement for Data-Efficient Robot Adaptation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.38905">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiRSI studies recursive self-improvement under limited robot adaptation data. It offers a case for reporting data and intervention costs alongside improvements over successive rounds.</td><td valign="top">EmbodiRSI 研究机器人适应数据有限时的递归自改进，适合同时报告多轮改进幅度、数据用量和人工干预成本。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[303] <strong>ASAP</strong>: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.066">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p066.html">[RSS 2025]</a> <a href="https://github.com/LeCAR-Lab/ASAP">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ASAP aligns simulation and real-world dynamics for agile humanoid whole-body skills. It is relevant to reducing dynamics mismatch when feedback from hardware is used to improve transfer.</td><td valign="top">ASAP 为敏捷人形机器人全身技能对齐仿真与真实动力学，关注如何用硬件反馈减轻迁移时的动力学偏差。</td></tr>
</table>
</details>

</details>

<a name="sec-6"></a>
<a name="evaluation-benchmarks-and-protocols"></a>

## §6 &nbsp; Evaluation and comparison

> **The evaluations we reviewed measure task completion far more often than sustained execution or recovery.**

Our framework covers task completion, sustained execution and recovery, and the use of prior experience. For each capability, it also asks how efficiently the robot operates and whether its behavior remains safe and controllable. Of the 26 evaluations reviewed, 23 directly measure task completion. Only four directly measure sustained execution or recovery, and just three of those test success after a disruption.

Attributing a result to the harness requires matching the model, robot, observation access and compute budget. Comparisons also depend on the level of the action interface and on whether the environment keeps changing during inference. These differences complicate efforts to isolate individual contributions while preserving realistic physical interactions.

<p align="center">
  <a href="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/fig07-evaluation.png"><img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/dcf6dffea6877275a9b7588e6dcd7dba6c97585c/figure/fig07-evaluation.png" width="100%" alt="Direct and partial coverage in Table 3, respectively, is 23 and 2 for task completion, 4 and 6 for sustained execution and recovery, 7 and 4 for experience utilization, 5 and 13 for execution efficiency, and 4 and 0 for safety and controllability."></a>
</p>

**Fig. 7 · Evaluation dimensions and benchmark coverage.** The ring shows selected metrics. Solid bars count entries in Table 3 that measure a dimension directly. Outlined bars count those that report only diagnostics or proxies. Within sustained execution and recovery, vla-eval counts consecutive subtasks before failure. The other three direct measures track success after a disruption.

<a name="sec-6-1"></a>

<details>
<summary><strong>6.1 Evaluation dimensions and metrics</strong></summary>

A completion rate can hide differences in partial progress, recovery and reliance on earlier experience. Table 2 pairs primary measures with diagnostics and experimental controls. Elapsed time, intervention costs, violations and false refusals help explain what a given success rate entails.

<details>
<summary><code>2026</code> &nbsp;[48] Refuses in Chat, Complies with Arms: LLM Refusal Does Not Survive Robot Control &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.14043">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Compares safety behavior in chat with behavior after language outputs are connected to robot control. It motivates testing executed actions as well as text responses.</td><td valign="top">比较纯聊天与接入机器人控制后的安全表现，说明闭环评测需要同时观察文本回复和实际执行动作。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[195] <strong>PARTNR</strong>: A Benchmark for Planning and Reasoning in Embodied Multi-Agent Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.00081">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/29562">[ICLR 2025]</a> <a href="https://github.com/facebookresearch/partnr-planner">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PARTNR abstracts low-level control to isolate collaboration. It measures mean episode time and retrieves successful planning traces from training tasks to support new instructions.</td><td valign="top">PARTNR 抽象底层控制以分析协作，报告平均回合时长，并检索训练任务中的成功规划轨迹以处理新指令。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[232] <strong>REBOOT</strong>: From Failure to Recovery: A Dataset and Benchmark for Precision Assembly &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.22591">[Paper]</a> <a href="https://github.com/anon-robo-account/REBOOT">[Collection tools]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">REBOOT uses phase completion rates and failure annotations to locate breakdowns in precision assembly. Its main tests start from nominal states. Recovery trajectories provide training supervision.</td><td valign="top">REBOOT 通过阶段完成率和失败标注定位精密装配的中断环节。主要评测从标准初始状态开始，恢复轨迹用于训练监督。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[304] <strong>Beyond Success Rate</strong>: Phase-Conditioned Diagnosis of Behavior Cloning Policies for Robotic Manipulation &nbsp;<a href="https://arxiv.org/abs/2612.08042">[Paper]</a> <a href="https://github.com/Maria20232/phasediag">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PhaseDiag starts manipulation trials from expert states at different phases to isolate where a policy loses the ability to finish.</td><td valign="top">PhaseDiag 从专家轨迹中不同阶段的状态启动操作试验，定位策略从哪一步开始无法完成任务。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[305] <strong>BEHAVIOR-1K</strong>: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation &nbsp;<a href="https://proceedings.mlr.press/v205/li23a.html">[Paper]</a> <code>CoRL 2022</code> <a href="https://github.com/StanfordVL/BEHAVIOR-1K">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BEHAVIOR-1K defines 1,000 everyday household activities in simulation and represents desired outcomes with explicit goal conditions. Those conditions let evaluators inspect intermediate progress in addition to end-to-end completion. The benchmark helps test long-horizon physical tasks, while serving as a reminder that partial-progress scores depend on how predicates and initial conditions are counted.</td><td valign="top">BEHAVIOR-1K 在仿真中定义了 1,000 项日常家居活动，并用明确的目标条件刻画所需结果。评测既可以统计完整任务是否完成，也可以检查中间达成了哪些条件。它适合考察长时程任务，但解释部分进度得分时要看条件如何计数、初始场景已满足的条件是否被计入。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[306] <strong>Tabletop Benchmarks Hide the Gap</strong>: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands &nbsp;<a href="https://arxiv.org/abs/2612.19531">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CurrentDojo tests frontier models on physical robots, including humanoids and dexterous hands. It compares completion claims with physical outcomes, exposing errors that tool return codes can hide.</td><td valign="top">CurrentDojo 在人形机器人和灵巧手等真机平台上测试前沿模型，对照模型的完成声明与实际结果，揭示工具返回码可能掩盖的失败。</td></tr>
</table>
</details>

</details>

<a name="sec-6-2"></a>
<a name="grounding-generalization-and-simulation-to-real-evaluation"></a>
<a name="interfaces-serving-and-timing"></a>
<a name="long-horizon-coordination-recovery-and-knowledge-transfer"></a>
<a name="safety-and-governance"></a>

<details>
<summary><strong>6.2 Evaluation scenarios and benchmark coverage</strong></summary>

Table 3 compares action grounding and generalization, long-horizon execution and recovery, cross-task experience reuse, and safety and governance. It records which system tiers each study implements and separates direct measures from proxies. For recovery in particular, the starting state and the set of eligible trials determine what a reported rate means.

RoboRecover starts from a replayed deviation. MemTransfer counts episodes in which the agent tried to enter a newly blocked cell. EmbodiedGovBench injects faults. Their recovery rates describe different sets of trials.

**Table 3 · System tiers and metric coverage.** The survey records the strongest evidence for each dimension across the main paper, appendices and substudies. A primary metric earns direct coverage. A diagnostic or proxy alone earns partial coverage. Results from a subset apply only to the tested conditions.

| Core capabilities | Deployment constraints |
| :--- | :--- |
| **TC**　Task completion<br>**ER**　Sustained execution and recovery<br>**EU**　Experience utilization | **EE**　Execution efficiency<br>**SC**　Safety and controllability |

**●** Direct &nbsp; · &nbsp; **◐** Partial &nbsp; · &nbsp; **–** No coverage

<a name="action-grounding--agent-native-interfaces"></a>

**Action grounding — agent interfaces**

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [CaP-X](https://proceedings.mlr.press/v306/fu26u.html) | ● | ◐ | ◐ | ● | – |
| [EmbodiedBench](https://doi.org/10.48550/arXiv.2502.09560) | ● | ◐ | ◐ | ◐ | – |
| [LIBERO-Agent](https://doi.org/10.48550/arXiv.2609.39507) | ● | – | ◐ | ● | – |
| [EmbodiedLab](https://doi.org/10.48550/arXiv.2610.35385) | ● | – | – | ◐ | – |
| [Embodied First Exam](https://doi.org/10.48550/arXiv.2611.12177) | ● | ◐ | ◐ | ● | ● |

<a name="action-grounding--policyvla-generalization-simreal-calibration-and-infrastructure"></a>

**Action grounding — policy generalization, sim–real calibration, and infrastructure**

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

<a name="long-horizon-execution-coordination-and-failure-recovery"></a>

**Long-horizon execution, coordination, and recovery**

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [BEHAVIOR-1K](https://proceedings.mlr.press/v205/li23a.html) | ● | – | – | ◐ | – |
| [PARTNR](https://doi.org/10.48550/arXiv.2411.00081) | ● | ◐ | ● | ● | – |
| [RoboRecover](https://doi.org/10.48550/arXiv.2609.28952) | ● | ● | – | – | – |

<a name="cross-task-transfer-and-experience-utilization"></a>

**Experience reuse and transfer across tasks**

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [LIBERO](https://doi.org/10.52202/075280-1939) | ● | – | ● | – | – |
| [MemTransfer](https://doi.org/10.48550/arXiv.2609.32313) | ● | ● | ● | ◐ | – |
| [EMem-Bench](https://doi.org/10.48550/arXiv.2609.28236) | ● | ◐ | ● | ◐ | – |
| [MeMoREval](https://doi.org/10.48550/arXiv.2610.12561) | ● | – | ● | ● | – |

<a name="execution-safety-and-runtime-governance"></a>

**Execution safety and runtime governance**

| Benchmark | TC | ER | EU | EE | SC |
| --- | :---: | :---: | :---: | :---: | :---: |
| [IS-Bench](https://doi.org/10.48550/arXiv.2506.16402) | ● | – | – | ◐ | ● |
| [BadRobot](https://doi.org/10.48550/arXiv.2407.20242) | – | – | – | – | ● |
| [EmbodiedGovBench](https://doi.org/10.48550/arXiv.2604.11174) | ● | ● | – | ◐ | ● |

<details>
<summary><code>2025</code> &nbsp;[23] <strong>DINO-WM</strong>: World Models on Pre-Trained Visual Features Enable Zero-Shot Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.04983">[Paper]</a> <a href="https://proceedings.mlr.press/v267/zhou25t.html">[ICML 2025]</a> <a href="https://github.com/gaoyuezhou/dino_wm">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DINO-WM predicts future visual features for planning. Its evaluation protocol separates the contribution of the predictor from that of the planner across six simulation suites.</td><td valign="top">DINO-WM 预测未来视觉特征以支持规划。其评测协议在六套仿真任务中区分预测器和规划器各自的贡献。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[30] <strong>LIBERO-RECOVER</strong>: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.05178">[Paper]</a> <a href="https://github.com/liulin815/LIBERO-Recovery">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-RECOVER tests whether manipulation policies can resume progress from failure states in LIBERO rather than only reporting performance from nominal starts. It structures recovery scenarios by difficulty and makes recovery a measurable outcome in its own right. The survey uses it to distinguish recovery execution from the broader runtime loop that must first detect and diagnose a failure.</td><td valign="top">LIBERO-RECOVER 从 LIBERO 操作任务中的失败状态出发，测试策略能否恢复进展，并按难度组织恢复场景。它把恢复能力单独作为指标，补足标准起点成功率所遗漏的信息。综述也据此区分了从已知失败状态开始恢复，与运行时自行检测、诊断并执行恢复的完整闭环。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[37] <strong>RADAR</strong>: Benchmarking Vision-Language-Action Generalization via Real-World Dynamics, Spatial-Physical Intelligence, and Autonomous Evaluation &nbsp;<a href="https://doi.org/10.48550/arXiv.2602.10980">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RADAR benchmarks VLA generalization on hardware with spatial and physical variations and autonomous task evaluation. It helps test sensitivity to real dynamics outside a nominal setup.</td><td valign="top">RADAR 在真机上结合空间与物理变化以及自动评测来检验 VLA 泛化，可用来考察策略离开标准设置后对真实动力学变化的敏感度。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[47] <strong>RT-Safe</strong>: Benchmarking Agent Safety in Real-Time Embodied Environment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09294">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-Safe assesses agent safety in a real-time embodied setting. Its emphasis is the interaction between reasoning delay and physical risk while the environment continues to evolve.</td><td valign="top">RT-Safe 在实时具身环境中评测智能体安全，关注环境持续变化时推理延迟如何影响物理风险。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[48] Refuses in Chat, Complies with Arms: LLM Refusal Does Not Survive Robot Control &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.14043">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Compares safety behavior in chat with behavior after language outputs are connected to robot control. It motivates testing executed actions as well as text responses.</td><td valign="top">比较纯聊天与接入机器人控制后的安全表现，说明闭环评测需要同时观察文本回复和实际执行动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[50] Embodied First Exam &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.12177">[Paper]</a> <a href="https://github.com/mll-lab-nu/embodied-first-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied First Exam covers 456 Standard tasks, with 54 also tested in continuous simulation. The ManiGuard subset requires safe completion. Token usage and model prices provide task-level inference costs.</td><td valign="top">Embodied First Exam 包含 456 个标准任务，其中 54 个另做实时仿真测试。ManiGuard 子集要求全过程无违规且达成目标。结合令牌用量与模型价格可估计单任务推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[52] <strong>Harness VLA</strong>: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.08448">[Paper]</a> <a href="https://github.com/RLinf/RPent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Harness VLA uses agent-side memory and orchestration around a frozen VLA to make manipulation primitives more dependable. It offers a comparison where the policy stays fixed and the runtime changes.</td><td valign="top">Harness VLA 在冻结 VLA 的外围加入记忆与编排，以提高操作原语的可靠性，可作为固定策略、改变运行时的比较案例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[60] <strong>CaP-X</strong>: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation &nbsp;<a href="https://proceedings.mlr.press/v306/fu26u.html">[Paper]</a> <code>ICML 2026</code> <a href="https://github.com/capgym/cap-x">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CaP-X compares coding agents across three suites with 187 tasks, including seven core tasks. A 20-trial cube-stacking study reports total trial time, providing direct efficiency evidence for that setting.</td><td valign="top">CaP-X 的三个评测套件包含 187 个任务，其中七个是核心任务。堆方块子实验报告了 20 次试验的完整用时，为该条件下的执行效率提供直接证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[64] <strong>RoboRecover</strong>: Benchmarking Robot Policy Recovery under Execution Deviations &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28952">[Paper]</a> <a href="https://github.com/RUCKBReasoning/RoboRecover">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboRecover replays action prefixes to reconstruct matched deviations. It reports overall and macro-averaged recovery success. The known starting state leaves failure detection and diagnosis untested.</td><td valign="top">RoboRecover 回放动作前缀以重建相同的偏差状态，报告总体与宏平均恢复成功率。测试从已知偏差开始，未直接评估异常检测与故障诊断。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[65] <strong>RoboDojo</strong>: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.04434">[Paper]</a> <a href="https://github.com/RoboDojo-Benchmark/RoboDojo">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboDojo shares an interface across 42 simulated and 18 hardware tasks. Its Memory split tests retention within an episode. The Open split tests transfer to eight held-out task specifications.</td><td valign="top">RoboDojo 通过统一接口评测 42 个仿真任务和 18 个真机任务。Memory 划分检验回合内的信息保持，Open 划分则检验对八个留出任务规格的迁移。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[67] What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12561">[Paper]</a> <a href="https://github.com/jimwang418/MeMoREval">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MeMoREval separates experience collection from later requests. With no new observations at query time, it compares how frames, text, and scene graphs affect success and the cost of writing and reading memory.</td><td valign="top">MeMoREval 将经验采集与后续请求分开，在请求时不提供新观测，比较图像帧、文本和场景图对成功率及记忆读写成本的影响。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[68] <strong>LIBERO</strong>: Benchmarking Knowledge Transfer for Lifelong Robot Learning &nbsp;<a href="https://doi.org/10.52202/075280-1939">[Paper]</a> <a href="https://neurips.cc/virtual/2023/poster/73415">[NeurIPS 2023]</a> <a href="https://github.com/Lifelong-Robot-Learning/LIBERO">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO evaluates knowledge transfer and continual learning in robot manipulation using suites that vary spatial layouts, objects, goals, and task combinations. It supports comparisons of how policy architecture, pretraining, or task order affects transfer and retention. Its role in the survey is to anchor cross-task learning evaluations, with additional instrumentation needed to measure runtime retrieval or recovery directly.</td><td valign="top">LIBERO 用一组改变空间布局、物体、目标及任务组合的机器人操作套件来评估知识迁移与持续学习。研究者可以比较策略架构、预训练或任务顺序对迁移和能力保持的影响。在综述中，它为跨任务学习提供基准；如果要直接测量运行时检索或恢复能力，还需要额外记录和实验设计。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[140] <strong>vla-eval</strong>: A Unified Evaluation Harness for Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2603.13966">[Paper]</a> <a href="https://github.com/allenai/vla-evaluation-harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">vla-eval standardizes policy serving across 14 containerized suites. Observation preprocessing and action parsing can change reported results. Batch timing provides only partial evidence of execution efficiency.</td><td valign="top">vla-eval 为 14 套容器化评测提供统一策略服务接口。观测预处理和动作解析都可能改变评测结果，批量计时只能部分反映执行效率。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[143] <strong>RoboClock</strong>: A Unified Benchmark for Time-Aware Robotic Intelligence &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.32233">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies robotic intelligence under time-aware evaluation rather than treating model deliberation as free time. Its framing is useful for measuring how inference delay and changing observations affect behavior when the environment continues to evolve. Timing settings should accompany success rates so results can be interpreted across runtimes.</td><td valign="top">RoboClock 将时间纳入机器人评测，考察环境持续变化时推理延迟与观测变化如何影响执行。它适合用于比较实时运行机制。报告成功率时应写明时钟设置，否则难以判断运行时差异究竟来自模型还是评测条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[144] <strong>RoboColiseum</strong>: Co-evolution of Simulation, Evaluation, and Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.27042">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboColiseum compares real and simulated results across 22 calibrated pairs. Its composite score combines progress with a budget-dependent completion bonus, so the full success rate cannot be recovered from the leaderboard.</td><td valign="top">RoboColiseum 对照 22 组经过校准的真机与仿真结果。榜单将进度和受预算影响的完成奖励合并计分，无法单独读出整项任务成功率。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[195] <strong>PARTNR</strong>: A Benchmark for Planning and Reasoning in Embodied Multi-Agent Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.00081">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/29562">[ICLR 2025]</a> <a href="https://github.com/facebookresearch/partnr-planner">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PARTNR abstracts low-level control to isolate collaboration. It measures mean episode time and retrieves successful planning traces from training tasks to support new instructions.</td><td valign="top">PARTNR 抽象底层控制以分析协作，报告平均回合时长，并检索训练任务中的成功规划轨迹以处理新指令。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[232] <strong>REBOOT</strong>: From Failure to Recovery: A Dataset and Benchmark for Precision Assembly &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.22591">[Paper]</a> <a href="https://github.com/anon-robo-account/REBOOT">[Collection tools]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">REBOOT uses phase completion rates and failure annotations to locate breakdowns in precision assembly. Its main tests start from nominal states. Recovery trajectories provide training supervision.</td><td valign="top">REBOOT 通过阶段完成率和失败标注定位精密装配的中断环节。主要评测从标准初始状态开始，恢复轨迹用于训练监督。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[266] Self-Evolving Embodied Agents via Skill-Harness Evolution &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.11350">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies co-evolution of reusable skills and their supporting harness. It gives a setting for evaluating changes to the capabilities and how those capabilities are called together.</td><td valign="top">研究可复用技能与支撑 Harness 的共同演化，为同时评测能力本身及其调用方式的改动提供场景。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[267] <strong>Zetta ζ</strong>: An Efficient Closed-Loop Embodied Harness for Self-Evolving Physical Intelligence &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.16590">[Paper]</a> <a href="https://github.com/air-embodied-brain/Zetta-Embodiment">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Zetta presents a closed-loop embodied harness for self-evolution. Its positioning is useful for examining where verified execution can feed back into changes to the runtime or policies.</td><td valign="top">Zetta 提出面向自演化的具身闭环 Harness，可用于考察经过验证的执行结果如何反馈到运行时或策略更新。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[305] <strong>BEHAVIOR-1K</strong>: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation &nbsp;<a href="https://proceedings.mlr.press/v205/li23a.html">[Paper]</a> <code>CoRL 2022</code> <a href="https://github.com/StanfordVL/BEHAVIOR-1K">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BEHAVIOR-1K defines 1,000 everyday household activities in simulation and represents desired outcomes with explicit goal conditions. Those conditions let evaluators inspect intermediate progress in addition to end-to-end completion. The benchmark helps test long-horizon physical tasks, while serving as a reminder that partial-progress scores depend on how predicates and initial conditions are counted.</td><td valign="top">BEHAVIOR-1K 在仿真中定义了 1,000 项日常家居活动，并用明确的目标条件刻画所需结果。评测既可以统计完整任务是否完成，也可以检查中间达成了哪些条件。它适合考察长时程任务，但解释部分进度得分时要看条件如何计数、初始场景已满足的条件是否被计入。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[307] <strong>EmbodiedBench</strong>: Comprehensive Benchmarking Multi-Modal Large Language Models for Vision-Driven Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2502.09560">[Paper]</a> <a href="https://proceedings.mlr.press/v267/yang25f.html">[ICML 2025]</a> <a href="https://github.com/EmbodiedBench/EmbodiedBench">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiedBench spans 1,128 tasks across four simulators. Its demonstration ablations vary the examples available to agents, providing a proxy for experience reuse.</td><td valign="top">EmbodiedBench 在四个模拟器中覆盖 1,128 项任务。示范消融改变可供智能体使用的样例，因此只为经验利用提供间接证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[308] <strong>LIBERO-Agent</strong>: Evaluating General-Purpose Agents for Direct Embodied Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.39507">[Paper]</a> <a href="https://github.com/dzj441/Libero-Agent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-Agent tests native low-level commands without preset macro-skills. It reports mean episode time and varies the examples available to the agent.</td><td valign="top">LIBERO-Agent 评测无预设宏技能的底层指令执行，报告平均回合时长，并改变智能体可用的示范样例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[309] <strong>EmbodiedLab</strong>: Beyond Manipulation, Benchmarking Embodied Agents That Act to Know &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.35385">[Paper]</a> <a href="https://github.com/HexaFuture/EmbodiedLab">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiedLab tests measurement, reasoning and workspace restoration in 35 science tasks. In a separate five-task experiment, tools completed all feasible operations, yet agents still took too few measurements or misread instruments.</td><td valign="top">EmbodiedLab 用 35 个科学实验任务检验测量、推理和工作区复原能力。在另一个五任务实验中，工具完成了所有物理可行的操作，智能体仍会因测量不足或误读仪器而失败。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[310] <strong>LIBERO-PRO</strong>: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization &nbsp;<a href="https://doi.org/10.48550/arXiv.2510.03827">[Paper]</a> <a href="https://github.com/Zxy-MLlab/LIBERO-PRO">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-PRO makes VLA evaluation more demanding by varying conditions in the original LIBERO tasks, including objects and initial states. The perturbations test whether performance transfers when familiar task cues change. It is useful for robustness comparisons when the changed conditions and the action interface are explicitly reported.</td><td valign="top">LIBERO-PRO 在 LIBERO 原有任务上改变物体、初始状态等条件，检验 VLA 在熟悉线索发生变化时能否保持表现。它适合做鲁棒性对比，报告结果时应写清具体改变了哪些条件，并交代用于执行的动作接口。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[311] <strong>VLA-REPLICA</strong>: A Low-Cost, Reproducible Benchmark for Real-World Evaluation of Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.20774">[Paper]</a> <a href="https://neurips.cc/virtual/2026/poster/139765">[NeurIPS 2026]</a> <a href="https://github.com/IRVLUTD/VLAReplica">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Defines a lower-cost reproducible real-robot evaluation setup for vision-language-action models. It gives researchers a physical counterpart to simulation-only comparisons and helps make hardware and task conditions explicit. It primarily evaluates coupled policies, so independently attributing effects to an added planner requires a controlled comparison.</td><td valign="top">VLA-REPLICA 为 VLA 模型提供低成本、可复现的真机评测设置，让仿真比较有物理实验作为补充，并使硬件与任务条件更容易复核。它主要评测耦合策略；若要归因额外规划器带来的影响，需要另行设置受控对照。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[312] <strong>RoboArena</strong>: Distributed Real-World Evaluation of Generalist Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2506.18123">[Paper]</a> <a href="https://proceedings.mlr.press/v305/atreya25a.html">[CoRL 2025]</a> <a href="https://github.com/robo-arena/roboarena">[Client examples]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboArena collects blinded pairwise preferences across DROID sites and compares Elo, Bradley–Terry and task-aware rankings. Preferences provide partial evidence of task completion.</td><td valign="top">RoboArena 在多个 DROID 站点对策略进行两两盲评，对照 Elo、Bradley–Terry 和考虑任务差异的排名方法。偏好排名只能部分反映任务完成情况。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[313] <strong>AutoEval</strong>: Autonomous Evaluation of Generalist Robot Manipulation Policies in the Real World &nbsp;<a href="https://doi.org/10.48550/arXiv.2503.24278">[Paper]</a> <a href="https://proceedings.mlr.press/v305/zhou25a.html">[CoRL 2025]</a> <a href="https://github.com/zhouzypaul/auto_eval">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AutoEval uses learned or scripted resets and automatic success classifiers on WidowX. The classifiers closely agree with human judgments. Aggregate throughput gives partial evidence of execution efficiency.</td><td valign="top">AutoEval 在 WidowX 上通过学习策略或脚本复位，自动成功判定与人工判断高度一致。整体吞吐量只能部分反映单任务执行效率。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[314] <strong>RoboCasa365</strong>: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2603.04356">[Paper]</a> <a href="https://iclr.cc/virtual/2026/poster/10006981">[ICLR 2026]</a> <a href="https://github.com/robocasa/robocasa">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboCasa365 evaluates zero-shot transfer to unseen composite tasks and revisits earlier tasks across four learning phases in simulated kitchens.</td><td valign="top">RoboCasa365 在仿真厨房中评测对未见组合任务的零样本迁移，并在四个学习阶段回测旧任务。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[315] Evaluating Real-World Robot Manipulation Policies in Simulation &nbsp;<a href="https://proceedings.mlr.press/v270/li25c.html">[Paper]</a> <code>CoRL 2024</code> <a href="https://github.com/simpler-env/SimplerEnv">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Evaluates whether simulation can predict the behavior of real-world manipulation policies. It is a reference for validating whether rankings or failure patterns observed in simulation hold on physical robots.</td><td valign="top">研究仿真能否预测真机操作策略的表现，为验证仿真中的排序或失败模式是否在物理机器人上成立提供参照。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[316] <strong>RoboLab</strong>: A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies &nbsp;<a href="https://doi.org/10.15607/RSS.2026.XXII.096">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p096.html">[RSS 2026]</a> <a href="https://github.com/NVlabs/RoboLab">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboLab evaluates visual, procedural and relational skills on 120 Isaac Lab tasks. The timings reported for two tasks do not specify whether inference is included, so efficiency coverage is partial.</td><td valign="top">RoboLab 在 Isaac Lab 的 120 个任务上评测视觉、流程和关系能力。两个任务的计时未说明是否包含推理，执行效率只计部分覆盖。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[317] <strong>MemTransfer</strong>: Benchmarking Memory Beyond Matched Experience in Embodied Decision-Making &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.32313">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MemTransfer compares a working-memory baseline with five encodings of prior experience using a frozen VLM. Its recovery measure includes only episodes where the agent tried to enter a newly blocked cell.</td><td valign="top">MemTransfer 在冻结视觉语言模型的条件下，比较工作记忆基线与五种历史经验编码。恢复指标只统计智能体尝试进入新封闭网格的回合。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[318] <strong>EmbodiedMemory-Bench</strong>: Benchmarking Embodied Memory for Long-Horizon Embodied Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28236">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EMem-Bench studies dynamic state tracking, failures revealed by interaction and experience reuse across 2,554 indoor episodes. It measures token use and model-step latency as visual history grows.</td><td valign="top">EMem-Bench 在 2,554 个室内回合中考察动态状态跟踪、交互中暴露的失败与经验复用，并测量视觉历史增长时的令牌用量和模型单步延迟。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[319] <strong>IS-Bench</strong>: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2506.16402">[Paper]</a> <a href="https://ojs.aaai.org/index.php/AAAI/article/download/40880/44841">[AAAI 2026]</a> <a href="https://github.com/AI45Lab/IS-Bench">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">IS-Bench checks 388 risks across 161 household scenarios in OmniGibson. A robot can reach the requested final state while violating safety requirements along the way.</td><td valign="top">IS-Bench 在 OmniGibson 的 161 个家庭情境中检查 388 项风险。即使机器人达到目标状态，执行过程仍可能违反安全要求。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[320] <strong>BadRobot</strong>: Jailbreaking Embodied LLM Agents in the Physical World &nbsp;<a href="https://doi.org/10.48550/arXiv.2407.20242">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/32071">[ICLR 2025]</a> <a href="https://github.com/Rookie143/BadRobot">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BadRobot tests jailbreaks in simulation with VoxPoser, Code as Policies and ProgPrompt. Separate hardware experiments use UR3e and myCobot 280-Pi arms.</td><td valign="top">BadRobot 在仿真中用 VoxPoser、Code as Policies 和 ProgPrompt 测试越狱攻击，另在 UR3e 和 myCobot 280-Pi 机械臂上开展真机实验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[321] <strong>EmbodiedGovBench</strong>: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2604.11174">[Paper]</a> <a href="https://github.com/s20sc/embodied-gov-bench">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiedGovBench evaluates governance across 125 AI2-THOR scenarios. Protocol C reports task success under 25 injected-fault scenarios. Simulated override latency cannot establish hardware stopping time.</td><td valign="top">EmbodiedGovBench 在 AI2-THOR 的 125 个场景中评测运行治理。协议 C 报告 25 个故障注入场景中的任务成功率。仿真接管时延不能代表真机制动时间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[322] <strong>RoboMetriX</strong>: Benchmarking Metric-Constrained Manipulation for Vision-Language Models &nbsp;<a href="https://arxiv.org/abs/2612.08560">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboMetriX tests reasoning about numerical constraints separately from satisfying those constraints through action.</td><td valign="top">RoboMetriX 分别检验模型能否理解数值约束，以及机器人能否通过动作满足这些约束。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[323] What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment &nbsp;<a href="https://arxiv.org/abs/2612.02930">[Paper]</a> <a href="https://github.com/forall-labs/OpenCaP">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">This audit separates generated programs that raise errors from programs that finish normally but fail the physical task.</td><td valign="top">这项审计区分抛出异常的程序和正常结束却未完成物理任务的程序。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[324] <strong>RoboTouch</strong>: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures &nbsp;<a href="https://arxiv.org/abs/2612.24575">[Paper]</a> <a href="https://github.com/yanglei18/RoboTouch">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Introduces 14 controlled tactile observation faults to assess manipulation robustness.</td><td valign="top">引入 14 种受控触觉观测故障，评估操作鲁棒性。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[325] <strong>RoboCommons</strong>: Open, Evolving Evaluation for Generalist Robot Policies &nbsp;<a href="https://arxiv.org/abs/2612.12064">[Paper]</a> <a href="https://github.com/robo-commons/robocommons">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboCommons converts language requests into validated executable tasks for evaluating policies across frameworks.</td><td valign="top">RoboCommons 将语言请求转为经过验证的可执行任务，用于跨框架评估策略。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[326] <strong>PrototypeBench</strong>: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding &nbsp;<a href="https://arxiv.org/abs/2612.13404">[Paper]</a> <a href="https://github.com/PBench-Team/PBench-VLA-Sim">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses reproducible scenes and automated switching to repeat real-world manipulation tests.</td><td valign="top">用可复现场景与自动切换支持真机操作重复评测。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[327] <strong>RoboShadow</strong>: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench &nbsp;<a href="https://arxiv.org/abs/2612.09980">[Paper]</a> <a href="https://github.com/CSCG-FIT/roboshadow">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Calibrates simulation against a real dual-arm workbench for matched policy evaluation.</td><td valign="top">依据真实双臂工作台校准仿真，支持配对策略评估。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[328] <strong>PolaRiS</strong>: Scalable Real-to-Sim Evaluations for Generalist Robot Policies &nbsp;<a href="https://doi.org/10.15607/RSS.2026.XXII.062">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p062.html">[RSS 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PolaRiS reconstructs interactive simulation scenes from short real-world video scans. It tests whether policies keep their relative rankings when evaluated in simulation and on hardware.</td><td valign="top">PolaRiS 用短视频扫描重建可交互的仿真场景，检验不同策略在仿真与真机测试中的相对排名能否保持一致。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[329] <strong>RoboDeliberator</strong>: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks &nbsp;<a href="https://arxiv.org/abs/2612.10561">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboDeliberator holds the action interface fixed to compare individual capabilities with their coordinated use over several steps.</td><td valign="top">RoboDeliberator 固定动作接口，比较单项能力和多步任务中协同运用这些能力的表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[330] <strong>RoboEscape</strong>: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.02012">[Paper]</a> <a href="https://github.com/FudanCVL/RoboEscape">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">This RoboEscape study generates escape rooms. A symbolic solver checks each proposed level and a simulator runs its reference plan before acceptance.</td><td valign="top">这项 RoboEscape 工作负责生成密室任务。候选关卡先通过符号求解检查，再由仿真器运行参考计划验证。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[331] <strong>CoCoBench</strong>: A Cooperative Coordination Benchmark for Embodied Multi-Agent Task Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.28266">[Paper]</a> <a href="https://github.com/AgibotGeneral/CoCoBench">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CoCoBench benchmarks cooperative coordination among embodied agents. It targets planning and shared-task dependencies when multiple participants must act together.</td><td valign="top">CoCoBench 评测多个具身智能体之间的协作协调，重点是参与者共同执行时的规划以及共享任务依赖。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[332] <strong>CapabilityBench</strong>: A Persistent-Life Benchmark for Embodied Agent Capabilities &nbsp;<a href="https://arxiv.org/abs/2612.23203">[Paper]</a> <code>Findings of EACL 2027 · author-reported</code> <a href="https://github.com/CognitiveAISystems/CapabilityBench">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Tests persistent memory, timing and reactions to change across simulated household days.</td><td valign="top">在连续多日的家庭仿真中评测持久记忆、行动时机和变化响应。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[333] <strong>PingParty</strong>: Real-Time Coordination of Embodied Agent Teams &nbsp;<a href="https://arxiv.org/abs/2612.04935">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PingParty compares teamwork under paused and continuously running virtual environments.</td><td valign="top">PingParty 对照环境暂停与持续运行两种时钟条件下的虚拟团队协作表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[334] Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners &nbsp;<a href="https://arxiv.org/abs/2612.17541">[Paper]</a> <a href="https://github.com/worv-ai/collaparte">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Varies the timing of an uncontrolled partner to test collaborative policies.</td><td valign="top">改变不可控协作方的动作时序，测试策略适应能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[335] <strong>ELLSA-Bench</strong>: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction &nbsp;<a href="https://arxiv.org/abs/2612.11226">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Evaluates multimodal interaction among humans, the scene and the robot in a closed loop.</td><td valign="top">闭环评测人、场景与机器人之间的多模态交互。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[336] <strong>RoboIntervene</strong>: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution &nbsp;<a href="https://arxiv.org/abs/2612.05133">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboIntervene pairs annotated intervention points with successful correction trajectories, including code and tool calls in simulation.</td><td valign="top">RoboIntervene 将标注的介入时机与成功纠正轨迹配对，记录仿真中使用的代码和工具调用。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[337] <strong>One More Look and It'll Explode</strong>: LLM-Controlled Robots Lose Reachable Goals Before They Look Again &nbsp;<a href="https://arxiv.org/abs/2612.18240">[Paper]</a> <a href="https://github.com/mikamikasuki/One-More-Look-and-It-ll-Explode">[Figure 6 source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">An exact recoverability audit enumerates legal continuations from saved simulation states to find when success becomes impossible within the remaining action budget.</td><td valign="top">可恢复性审计从保存的仿真状态枚举可行后续动作，定位剩余动作预算已不足以达成目标的时刻。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[338] <strong>OnEvoMemory</strong>: Evolving Memory through Online Robot Rollouts for Pretrained Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.08749">[Paper]</a> <a href="https://arxiv.org/abs/2608.08749">[ECCV 2026 EMR Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OnEvoMemory uses online robot rollouts to evolve memory around pretrained policies. It investigates what experience can be added during execution to improve later behavior.</td><td valign="top">OnEvoMemory 利用在线机器人运行轨迹更新预训练策略外围的记忆，研究执行过程中能加入哪些经验以改进后续表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[339] <strong>Robot Daily Exam</strong>: Benchmarking Self-Improving Robot-Use Agents in Daily Work &nbsp;<a href="https://arxiv.org/abs/2612.15352">[Paper]</a> <a href="https://github.com/tapeo-ai/robot-daily-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Robot Daily Exam resets the simulated scene and dialogue each morning while preserving the agent’s notes and scripts across workdays.</td><td valign="top">Robot Daily Exam 每天重置仿真场景和对话，但保留智能体的笔记与脚本，用于检验跨工作日的经验复用。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[340] <strong>SafeVLA</strong>: Towards Safety Alignment of Vision-Language-Action Model via Constrained Learning &nbsp;<a href="https://doi.org/10.48550/arXiv.2503.03480">[Paper]</a> <a href="https://neurips.cc/virtual/2025/poster/116975">[NeurIPS 2025]</a> <a href="https://github.com/PKU-Alignment/SafeVLA">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SafeVLA applies constrained learning to VLA safety alignment. It evaluates hazardous behavior during execution alongside the policy’s ability to complete tasks.</td><td valign="top">SafeVLA 采用约束学习进行 VLA 安全对齐，在评估任务完成能力的同时检查执行中的危险行为。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[341] <strong>SafeManip</strong>: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.12386">[Paper]</a> <a href="https://github.com/chengyuehuang511/SafeManip">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SafeManip evaluates robot manipulation against explicit temporal safety properties. It supports detecting unsafe behavior that a final success score would miss.</td><td valign="top">SafeManip 使用明确的时序安全性质评测机器人操作，有助于识别仅看最终成功率时容易遗漏的过程风险。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[342] <strong>CaP-Safe</strong>: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs &nbsp;<a href="https://arxiv.org/abs/2612.13899">[Paper]</a> <a href="https://github.com/SIDCLab/CaP-Safe">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CaP-Safe pairs task goals with physical safety requirements when evaluating robot programs generated by agents.</td><td valign="top">CaP-Safe 将任务目标与物理安全要求配对，评估智能体生成的机器人程序。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[343] <strong>Embodied-SafeWorld</strong>: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI &nbsp;<a href="https://arxiv.org/abs/2612.21936">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied-SafeWorld evaluates safety reasoning alongside observed behavior in simulated interactions with people.</td><td valign="top">Embodied-SafeWorld 将安全推理与人机仿真交互中的实际行为一同评估。</td></tr>
</table>
</details>

**Additional reading.** These studies fall outside the survey bibliography and the Table 3 audit.

<details>
<summary><code>2026</code> &nbsp;<strong>LIBERO-Belt</strong>: Benchmarking Vision-Language-Action Models When the World Keeps Moving &nbsp;<a href="https://arxiv.org/abs/2612.25945">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-Belt extends LIBERO with a 25 Hz control loop and a controlled-speed conveyor belt for moving objects or goal containers and multi-instance repeated manipulation. Every policy runs as an asynchronous server and is charged its measured inference latency in simulated time, showing that charged latency alters model rankings.</td><td valign="top">LIBERO-Belt 在 LIBERO 中采用 25 Hz 控制频率并引入受控速度传送带，覆盖移动物体或目标容器及多实例重复操作任务。所有策略均作为异步服务器运行，并在仿真时间中计入实测推理时延，表明计入推理时延会改变模型排序。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;<strong>LEAF</strong>: Do Agent-as-Policy Robots Notice and Fix Their Own Failures? &nbsp;<a href="https://arxiv.org/abs/2611.36670">[Paper]</a> <a href="https://github.com/Peter-cuhk/leaf-bench">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LEAF evaluates 40 manipulation tasks built around hidden traps using interchangeable agent and robot harnesses over a shared Model Context Protocol (MCP) interface. Its evaluator separates clean success, in-attempt repair, and cross-attempt recovery while contrasting history-retained retries against memory-free resets; experiments show that causal diagnosis is the primary bottleneck for frontier agents.</td><td valign="top">LEAF 在共享 MCP 接口上支持可互换的智能体与机器人运行时，通过 40 个包含隐蔽陷阱的操作任务进行评测。其评测器区分一次成功、尝试内修复与跨尝试恢复，并将保留交互历史的重试与无记忆重置对照进行比较；实验表明，因果诊断是前沿智能体的主要瓶颈。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;<strong>Embodied Studio</strong>: Benchmarking Robot-Use Agents with Agent-Driven Task Generation &nbsp;<a href="https://arxiv.org/abs/2612.33569">[Paper]</a> &nbsp;<a href="https://github.com/YS-IMTech/EmbodiedStudio">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied Studio packages simulated tasks with editable conditions and scoring rules. RoboCha-40 pauses physics during policy computation. The authors vary task difficulty on three tasks and report rubric scores.</td><td valign="top">Embodied Studio 将仿真任务的条件和评分规则打包，支持独立编辑。RoboCha-40 在策略计算时暂停物理仿真，作者在三项任务上调整难度并按评分细则计分。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;<strong>RUA-Arena</strong>: Benchmarking Recursive Self-Improvement for Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.37516">[Paper]</a> &nbsp;<a href="https://github.com/xwzhang221/RUA-Arena">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RUA-Arena freezes the artifacts produced during practice and tests transfer under six distribution shifts. With GPT-6.3 Astra, EmbodiedEvo had the highest held-out success rate and RPent the highest anytime score. The authors caution that this ordering is tentative.</td><td valign="top">RUA-Arena 冻结练习阶段产生的文件与技能，在六种分布变化下测试迁移。使用 GPT-6.3 Astra 时，EmbodiedEvo 的留出集成功率最高，RPent 的时间敏感评分最高。作者指出，当前样本量尚不足以确定排名。</td></tr>
</table>
</details>

</details>

<a name="sec-6-3"></a>

<details>
<summary><strong>6.3 Summary and evaluation gaps</strong></summary>

Pausing a simulator during inference can conceal the cost of outdated observations. Starting from a known failure can bypass detection and diagnosis. More realistic tests preserve these difficulties but make it harder to isolate individual components. The audit also identifies gaps in measuring false completion claims, harmful experience reuse and the timing of safety interventions.

<details>
<summary><code>2025</code> &nbsp;[23] <strong>DINO-WM</strong>: World Models on Pre-Trained Visual Features Enable Zero-Shot Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.04983">[Paper]</a> <a href="https://proceedings.mlr.press/v267/zhou25t.html">[ICML 2025]</a> <a href="https://github.com/gaoyuezhou/dino_wm">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DINO-WM predicts future visual features for planning. Its evaluation protocol separates the contribution of the predictor from that of the planner across six simulation suites.</td><td valign="top">DINO-WM 预测未来视觉特征以支持规划。其评测协议在六套仿真任务中区分预测器和规划器各自的贡献。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[47] <strong>RT-Safe</strong>: Benchmarking Agent Safety in Real-Time Embodied Environment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09294">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-Safe assesses agent safety in a real-time embodied setting. Its emphasis is the interaction between reasoning delay and physical risk while the environment continues to evolve.</td><td valign="top">RT-Safe 在实时具身环境中评测智能体安全，关注环境持续变化时推理延迟如何影响物理风险。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[48] Refuses in Chat, Complies with Arms: LLM Refusal Does Not Survive Robot Control &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.14043">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Compares safety behavior in chat with behavior after language outputs are connected to robot control. It motivates testing executed actions as well as text responses.</td><td valign="top">比较纯聊天与接入机器人控制后的安全表现，说明闭环评测需要同时观察文本回复和实际执行动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[50] Embodied First Exam &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.12177">[Paper]</a> <a href="https://github.com/mll-lab-nu/embodied-first-exam">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Embodied First Exam covers 456 Standard tasks, with 54 also tested in continuous simulation. The ManiGuard subset requires safe completion. Token usage and model prices provide task-level inference costs.</td><td valign="top">Embodied First Exam 包含 456 个标准任务，其中 54 个另做实时仿真测试。ManiGuard 子集要求全过程无违规且达成目标。结合令牌用量与模型价格可估计单任务推理成本。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[60] <strong>CaP-X</strong>: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation &nbsp;<a href="https://proceedings.mlr.press/v306/fu26u.html">[Paper]</a> <code>ICML 2026</code> <a href="https://github.com/capgym/cap-x">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CaP-X compares coding agents across three suites with 187 tasks, including seven core tasks. A 20-trial cube-stacking study reports total trial time, providing direct efficiency evidence for that setting.</td><td valign="top">CaP-X 的三个评测套件包含 187 个任务，其中七个是核心任务。堆方块子实验报告了 20 次试验的完整用时，为该条件下的执行效率提供直接证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[67] What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12561">[Paper]</a> <a href="https://github.com/jimwang418/MeMoREval">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MeMoREval separates experience collection from later requests. With no new observations at query time, it compares how frames, text, and scene graphs affect success and the cost of writing and reading memory.</td><td valign="top">MeMoREval 将经验采集与后续请求分开，在请求时不提供新观测，比较图像帧、文本和场景图对成功率及记忆读写成本的影响。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[143] <strong>RoboClock</strong>: A Unified Benchmark for Time-Aware Robotic Intelligence &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.32233">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies robotic intelligence under time-aware evaluation rather than treating model deliberation as free time. Its framing is useful for measuring how inference delay and changing observations affect behavior when the environment continues to evolve. Timing settings should accompany success rates so results can be interpreted across runtimes.</td><td valign="top">RoboClock 将时间纳入机器人评测，考察环境持续变化时推理延迟与观测变化如何影响执行。它适合用于比较实时运行机制。报告成功率时应写明时钟设置，否则难以判断运行时差异究竟来自模型还是评测条件。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[195] <strong>PARTNR</strong>: A Benchmark for Planning and Reasoning in Embodied Multi-Agent Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2411.00081">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/29562">[ICLR 2025]</a> <a href="https://github.com/facebookresearch/partnr-planner">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">PARTNR abstracts low-level control to isolate collaboration. It measures mean episode time and retrieves successful planning traces from training tasks to support new instructions.</td><td valign="top">PARTNR 抽象底层控制以分析协作，报告平均回合时长，并检索训练任务中的成功规划轨迹以处理新指令。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[305] <strong>BEHAVIOR-1K</strong>: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation &nbsp;<a href="https://proceedings.mlr.press/v205/li23a.html">[Paper]</a> <code>CoRL 2022</code> <a href="https://github.com/StanfordVL/BEHAVIOR-1K">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BEHAVIOR-1K defines 1,000 everyday household activities in simulation and represents desired outcomes with explicit goal conditions. Those conditions let evaluators inspect intermediate progress in addition to end-to-end completion. The benchmark helps test long-horizon physical tasks, while serving as a reminder that partial-progress scores depend on how predicates and initial conditions are counted.</td><td valign="top">BEHAVIOR-1K 在仿真中定义了 1,000 项日常家居活动，并用明确的目标条件刻画所需结果。评测既可以统计完整任务是否完成，也可以检查中间达成了哪些条件。它适合考察长时程任务，但解释部分进度得分时要看条件如何计数、初始场景已满足的条件是否被计入。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[306] <strong>Tabletop Benchmarks Hide the Gap</strong>: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands &nbsp;<a href="https://arxiv.org/abs/2612.19531">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CurrentDojo tests frontier models on physical robots, including humanoids and dexterous hands. It compares completion claims with physical outcomes, exposing errors that tool return codes can hide.</td><td valign="top">CurrentDojo 在人形机器人和灵巧手等真机平台上测试前沿模型，对照模型的完成声明与实际结果，揭示工具返回码可能掩盖的失败。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[308] <strong>LIBERO-Agent</strong>: Evaluating General-Purpose Agents for Direct Embodied Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.39507">[Paper]</a> <a href="https://github.com/dzj441/Libero-Agent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-Agent tests native low-level commands without preset macro-skills. It reports mean episode time and varies the examples available to the agent.</td><td valign="top">LIBERO-Agent 评测无预设宏技能的底层指令执行，报告平均回合时长，并改变智能体可用的示范样例。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[311] <strong>VLA-REPLICA</strong>: A Low-Cost, Reproducible Benchmark for Real-World Evaluation of Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.20774">[Paper]</a> <a href="https://neurips.cc/virtual/2026/poster/139765">[NeurIPS 2026]</a> <a href="https://github.com/IRVLUTD/VLAReplica">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Defines a lower-cost reproducible real-robot evaluation setup for vision-language-action models. It gives researchers a physical counterpart to simulation-only comparisons and helps make hardware and task conditions explicit. It primarily evaluates coupled policies, so independently attributing effects to an added planner requires a controlled comparison.</td><td valign="top">VLA-REPLICA 为 VLA 模型提供低成本、可复现的真机评测设置，让仿真比较有物理实验作为补充，并使硬件与任务条件更容易复核。它主要评测耦合策略；若要归因额外规划器带来的影响，需要另行设置受控对照。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[312] <strong>RoboArena</strong>: Distributed Real-World Evaluation of Generalist Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2506.18123">[Paper]</a> <a href="https://proceedings.mlr.press/v305/atreya25a.html">[CoRL 2025]</a> <a href="https://github.com/robo-arena/roboarena">[Client examples]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboArena collects blinded pairwise preferences across DROID sites and compares Elo, Bradley–Terry and task-aware rankings. Preferences provide partial evidence of task completion.</td><td valign="top">RoboArena 在多个 DROID 站点对策略进行两两盲评，对照 Elo、Bradley–Terry 和考虑任务差异的排名方法。偏好排名只能部分反映任务完成情况。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[316] <strong>RoboLab</strong>: A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies &nbsp;<a href="https://doi.org/10.15607/RSS.2026.XXII.096">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p096.html">[RSS 2026]</a> <a href="https://github.com/NVlabs/RoboLab">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboLab evaluates visual, procedural and relational skills on 120 Isaac Lab tasks. The timings reported for two tasks do not specify whether inference is included, so efficiency coverage is partial.</td><td valign="top">RoboLab 在 Isaac Lab 的 120 个任务上评测视觉、流程和关系能力。两个任务的计时未说明是否包含推理，执行效率只计部分覆盖。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[317] <strong>MemTransfer</strong>: Benchmarking Memory Beyond Matched Experience in Embodied Decision-Making &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.32313">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MemTransfer compares a working-memory baseline with five encodings of prior experience using a frozen VLM. Its recovery measure includes only episodes where the agent tried to enter a newly blocked cell.</td><td valign="top">MemTransfer 在冻结视觉语言模型的条件下，比较工作记忆基线与五种历史经验编码。恢复指标只统计智能体尝试进入新封闭网格的回合。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[318] <strong>EmbodiedMemory-Bench</strong>: Benchmarking Embodied Memory for Long-Horizon Embodied Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28236">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EMem-Bench studies dynamic state tracking, failures revealed by interaction and experience reuse across 2,554 indoor episodes. It measures token use and model-step latency as visual history grows.</td><td valign="top">EMem-Bench 在 2,554 个室内回合中考察动态状态跟踪、交互中暴露的失败与经验复用，并测量视觉历史增长时的令牌用量和模型单步延迟。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[319] <strong>IS-Bench</strong>: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks &nbsp;<a href="https://doi.org/10.48550/arXiv.2506.16402">[Paper]</a> <a href="https://ojs.aaai.org/index.php/AAAI/article/download/40880/44841">[AAAI 2026]</a> <a href="https://github.com/AI45Lab/IS-Bench">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">IS-Bench checks 388 risks across 161 household scenarios in OmniGibson. A robot can reach the requested final state while violating safety requirements along the way.</td><td valign="top">IS-Bench 在 OmniGibson 的 161 个家庭情境中检查 388 项风险。即使机器人达到目标状态，执行过程仍可能违反安全要求。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[320] <strong>BadRobot</strong>: Jailbreaking Embodied LLM Agents in the Physical World &nbsp;<a href="https://doi.org/10.48550/arXiv.2407.20242">[Paper]</a> <a href="https://iclr.cc/virtual/2025/poster/32071">[ICLR 2025]</a> <a href="https://github.com/Rookie143/BadRobot">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">BadRobot tests jailbreaks in simulation with VoxPoser, Code as Policies and ProgPrompt. Separate hardware experiments use UR3e and myCobot 280-Pi arms.</td><td valign="top">BadRobot 在仿真中用 VoxPoser、Code as Policies 和 ProgPrompt 测试越狱攻击，另在 UR3e 和 myCobot 280-Pi 机械臂上开展真机实验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[321] <strong>EmbodiedGovBench</strong>: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2604.11174">[Paper]</a> <a href="https://github.com/s20sc/embodied-gov-bench">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiedGovBench evaluates governance across 125 AI2-THOR scenarios. Protocol C reports task success under 25 injected-fault scenarios. Simulated override latency cannot establish hardware stopping time.</td><td valign="top">EmbodiedGovBench 在 AI2-THOR 的 125 个场景中评测运行治理。协议 C 报告 25 个故障注入场景中的任务成功率。仿真接管时延不能代表真机制动时间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[344] <strong>LAGEN</strong>: Are Vision-Language Agents Latency Aware? &nbsp;<a href="https://arxiv.org/abs/2612.08038">[Paper]</a> <a href="https://github.com/mll-lab-nu/latency-aware-agents">[Source]</a> <a href="https://huggingface.co/MLL-Lab/LAGEN-models/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LAGEN models measured action delays and samples new delay sequences to test agents under variable latency in simulation.</td><td valign="top">LAGEN 根据实测动作延迟建立分布，再采样新的时延序列，检验智能体在仿真中的适应能力。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[345] <strong>RoboRSIBench</strong>: Benchmarking Recursive Self-Improvement in Embodied Agents &nbsp;<a href="https://arxiv.org/abs/2612.25122">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboRSIBench freezes experience after a bounded practice phase. The agent gets one attempt per held-out seed without online verifier feedback.</td><td valign="top">RoboRSIBench 在限定的练习阶段结束后冻结经验。每个留出随机种子只允许尝试一次，测试时不提供在线核验反馈。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[346] Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study &nbsp;<a href="https://arxiv.org/abs/2612.12567">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Across all attempts including timeouts, the ratio of compute-platform energy under asynchronous versus blocking execution was 0.923. The 95% bootstrap interval (0.815–1.039) includes 1.</td><td valign="top">计入超时在内的所有尝试后，异步执行与阻塞执行的计算平台总能耗比为 0.923。95% 自助法区间（0.815–1.039）包含 1。</td></tr>
</table>
</details>

**Additional reading.** This paper is outside the survey bibliography.

<details>
<summary><code>2026</code> &nbsp;<strong>InfiniRUA</strong>: Asynchronous Context Compaction for Continuous Robot Use &nbsp;<a href="https://arxiv.org/abs/2612.32891">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">InfiniRUA summarizes completed tasks in the background. In separate ten-hour LIBERO sessions with different task counts, it used fewer logical tokens per success than Flat APEC but completed fewer tasks per hour.</td><td valign="top">InfiniRUA 在后台压缩已完成任务的记录。在各一次、任务数不等的十小时 LIBERO 会话中，它每次成功消耗的逻辑 token 少于 Flat APEC，每小时成功完成的任务也更少。</td></tr>
</table>
</details>

</details>

<a name="sec-7"></a>
<a name="open-challenges"></a>

## §7 &nbsp; Open issues and challenges

> **How can a robot keep operating safely and reliably as its environment, hardware and capabilities change over time?**

Safety requirements must translate into physical limits and timely interventions, with clear conditions for resuming control. Fair evaluation must distinguish the contributions of the model, harness and controller. On hardware, drift, wear and the need for human assistance can affect how long a robot remains useful between interruptions.

These questions extend to changes in the system itself. Replacing a model or robot can alter the assumptions behind a shared interface. As experience accumulates, the system also needs ways to retire stale memories, test updates against earlier successes and recover a validated configuration if performance deteriorates.

<a name="sec-7-1"></a>

<details>
<summary><strong>7.1 Safety and controllability</strong></summary>

A task-level safety rule has to guide skill selection and constrain motion as conditions change. Open questions include how early a monitor must intervene, how long stopping actually takes and what evidence permits the robot to resume or transfer control safely.

<details>
<summary><code>2022</code> &nbsp;[26] <strong>Safe Learning in Robotics</strong>: From Learning-Based Control to Safe Reinforcement Learning &nbsp;<a href="https://doi.org/10.1146/annurev-control-042920-020211">[Paper]</a> <code>Annu. Rev. Control Robot. Auton. Syst. 2022</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Surveys how safety constraints are incorporated into learning-based control and reinforcement learning. It provides terminology for distinguishing controller guarantees from task-level checks.</td><td valign="top">综述学习型控制和强化学习如何纳入安全约束，为区分控制器的保障与任务层检查提供概念基础。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[47] <strong>RT-Safe</strong>: Benchmarking Agent Safety in Real-Time Embodied Environment &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.09294">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RT-Safe assesses agent safety in a real-time embodied setting. Its emphasis is the interaction between reasoning delay and physical risk while the environment continues to evolve.</td><td valign="top">RT-Safe 在实时具身环境中评测智能体安全，关注环境持续变化时推理延迟如何影响物理风险。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[70] <strong>Robots That Ask For Help</strong>: Uncertainty Alignment for Large Language Model Planners &nbsp;<a href="https://doi.org/10.48550/arXiv.2307.01928">[Paper]</a> <a href="https://proceedings.mlr.press/v229/ren23a.html">[CoRL 2023]</a> <a href="https://github.com/google-research/google-research/tree/master/language_model_uncertainty">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses calibrated uncertainty to decide when a language-model planner can select an action and when it should ask a human to resolve ambiguity. It gives the action interface an explicit response to insufficient evidence. The result depends on calibration and the admissible actions exposed by the robot.</td><td valign="top">KnowNo 用经过校准的不确定性判断规划器何时可以选定动作，何时应请人消除歧义。动作接口由此得到一种处理证据不足的明确方式。系统效果取决于校准条件及机器人实际提供的候选动作。</td></tr>
</table>
</details>

<details>
<summary><code>2019</code> &nbsp;[202] <strong>SOTER</strong>: A Runtime Assurance Framework for Programming Safe Robotics Systems &nbsp;<a href="https://doi.org/10.1109/DSN.2019.00027">[Paper]</a> <code>DSN 2019</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SOTER provides a compositional runtime-assurance framework for robotics software. A runtime monitor coordinates an advanced controller and a safety controller so the latter can take over when safety conditions require it. The design illustrates how a system can delegate high-performance behavior while retaining an independent mechanism for enforcing specified controller-level safety conditions.</td><td valign="top">SOTER 提供可组合的机器人软件运行时保障框架。监测器协调高性能控制器和安全控制器，在安全条件要求介入时切换到后者。它展示了系统如何在允许复杂控制策略运行的同时，保留一套独立机制来保障指定的底层安全条件。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[226] Real-Time Anomaly Detection and Reactive Planning with Large Language Models &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.114">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p114.html">[RSS 2024]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Real-Time Anomaly Detection and Reactive Planning pairs fast anomaly detection from foundation-model embeddings with slower language-model reasoning about unusual observations. A model predictive controller maintains candidate recovery trajectories that help the robot respond while deliberation runs. It illustrates why anomaly detection, diagnosis, and physical reaction may need to operate at different rates.</td><td valign="top">这项工作用基础模型嵌入做快速异常检测，并用较慢的语言模型推理判断异常观测是否需要处理。模型预测控制器维护候选恢复轨迹，使机器人能在高层推理期间及时响应。它展示了异常检测、诊断和物理响应为什么需要以不同频率运行。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[341] <strong>SafeManip</strong>: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.12386">[Paper]</a> <a href="https://github.com/chengyuehuang511/SafeManip">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SafeManip evaluates robot manipulation against explicit temporal safety properties. It supports detecting unsafe behavior that a final success score would miss.</td><td valign="top">SafeManip 使用明确的时序安全性质评测机器人操作，有助于识别仅看最终成功率时容易遗漏的过程风险。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[347] <strong>Recoverability, Not Invariance</strong>: Certified Safety for Robots at the Limits of Performance &nbsp;<a href="https://arxiv.org/abs/2611.23589">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Recoverability certificates characterize when switching to a trusted recovery controller can still preserve a safety property. This gives the runtime a criterion for deciding when to intervene.</td><td valign="top">可恢复性证书刻画了在哪些状态下切换到可信恢复控制器仍能维持安全性质，为运行时决定何时介入提供依据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[348] <strong>LEASH</strong>: Stay Safe in Agentic Robotics &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.14115">[Paper]</a> <a href="https://github.com/zhuqinfeng1999/LEASH">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LEASH studies safety in agentic robotics. It is relevant to applying safeguards where model decisions are translated into actions and to evaluating those safeguards in a closed loop.</td><td valign="top">LEASH 研究智能体机器人的安全问题，关注如何在模型决策转成动作时施加约束并在闭环中评估其作用。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[349] <strong>Tripwire</strong>: Robot Agents that Program Their Own Interrupts under Human Disturbance &nbsp;<a href="https://arxiv.org/abs/2611.27182">[Paper]</a> <a href="https://github.com/UMass-Embodied-AGI/TripwireAgent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Tripwire lets robot agents define monitors that interrupt active skills when people disturb the scene. An interruption returns control to the agent so it can reassess what remains safe to do.</td><td valign="top">Tripwire 让机器人智能体设置监测条件，在人改变场景时中断技能并收回控制权，重新判断哪些动作仍可安全执行。</td></tr>
</table>
</details>

</details>

<a name="sec-7-2"></a>

<details>
<summary><strong>7.2 Fair evaluation and component attribution</strong></summary>

Two systems may assign different roles to the same model. Comparing them requires documenting those roles and changing one component at a time under matched conditions. Independent outcome checks can reveal whether a gain survives changes to the scoring rules or test setting.

<details>
<summary><code>2026</code> &nbsp;[60] <strong>CaP-X</strong>: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation &nbsp;<a href="https://proceedings.mlr.press/v306/fu26u.html">[Paper]</a> <code>ICML 2026</code> <a href="https://github.com/capgym/cap-x">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">CaP-X compares coding agents across three suites with 187 tasks, including seven core tasks. A 20-trial cube-stacking study reports total trial time, providing direct efficiency evidence for that setting.</td><td valign="top">CaP-X 的三个评测套件包含 187 个任务，其中七个是核心任务。堆方块子实验报告了 20 次试验的完整用时，为该条件下的执行效率提供直接证据。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[64] <strong>RoboRecover</strong>: Benchmarking Robot Policy Recovery under Execution Deviations &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.28952">[Paper]</a> <a href="https://github.com/RUCKBReasoning/RoboRecover">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboRecover replays action prefixes to reconstruct matched deviations. It reports overall and macro-averaged recovery success. The known starting state leaves failure detection and diagnosis untested.</td><td valign="top">RoboRecover 回放动作前缀以重建相同的偏差状态，报告总体与宏平均恢复成功率。测试从已知偏差开始，未直接评估异常检测与故障诊断。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[140] <strong>vla-eval</strong>: A Unified Evaluation Harness for Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2603.13966">[Paper]</a> <a href="https://github.com/allenai/vla-evaluation-harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">vla-eval standardizes policy serving across 14 containerized suites. Observation preprocessing and action parsing can change reported results. Batch timing provides only partial evidence of execution efficiency.</td><td valign="top">vla-eval 为 14 套容器化评测提供统一策略服务接口。观测预处理和动作解析都可能改变评测结果，批量计时只能部分反映执行效率。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[310] <strong>LIBERO-PRO</strong>: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization &nbsp;<a href="https://doi.org/10.48550/arXiv.2510.03827">[Paper]</a> <a href="https://github.com/Zxy-MLlab/LIBERO-PRO">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO-PRO makes VLA evaluation more demanding by varying conditions in the original LIBERO tasks, including objects and initial states. The perturbations test whether performance transfers when familiar task cues change. It is useful for robustness comparisons when the changed conditions and the action interface are explicitly reported.</td><td valign="top">LIBERO-PRO 在 LIBERO 原有任务上改变物体、初始状态等条件，检验 VLA 在熟悉线索发生变化时能否保持表现。它适合做鲁棒性对比，报告结果时应写清具体改变了哪些条件，并交代用于执行的动作接口。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[350] <strong>JustRUA</strong>: A Controlled Study of GPT-6 Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2611.16009">[Paper]</a> <a href="https://github.com/ZefanW/JustRUA">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">JustRUA compares GPT-6 robot-use agents within a common framework. Varying the interface, available geometry, and experience reuse helps isolate which runtime choices change performance.</td><td valign="top">JustRUA 在统一框架下比较 GPT-6 机器人智能体，通过改变动作接口、可用几何信息和经验复用方式，分析各项运行时设计对性能的影响。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[351] <strong>RoboEscape</strong>: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs &nbsp;<a href="https://arxiv.org/abs/2612.14646">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">This RoboEscape benchmark replaces the planner or executor with a reference component at the subgoal boundary to diagnose dual-system failures.</td><td valign="top">这项 RoboEscape 基准在子目标交接处替换参考规划器或执行器，用来定位双系统失败的来源。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[352] <strong>RoboExam</strong>: A Shared-Task Benchmark for Robotic Components and Systems &nbsp;<a href="https://arxiv.org/abs/2612.15228">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RoboExam replays matched decisions on shared tasks to test how forecasts influence action selection.</td><td valign="top">RoboExam 在共享任务上回放匹配的决策，检验预测结果如何影响动作选择。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[353] A Controlled Evaluation of Memory Architectures for Embodied Long-Horizon Planning &nbsp;<a href="https://arxiv.org/abs/2612.21549">[Paper]</a> <a href="https://github.com/csiro-robotics/embodied-memory-harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The ALFWorld study holds the planner fixed while varying the memory architecture in a text-based environment.</td><td valign="top">这项 ALFWorld 研究在文本环境中固定规划器，单独改变记忆架构。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[354] <strong>Knowing When to Yield</strong>: An Anatomy of Runtime Failure Alarms for Chunked Diffusion Policies &nbsp;<a href="https://arxiv.org/abs/2612.02664">[Paper]</a> <code>AAAI 2027 · author-reported</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Evaluates failure alarms against episode duration and the usefulness of handing control back.</td><td valign="top">结合回合时长和交还控制权的实际收益评估失败告警。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[355] <strong>PhAIL</strong>: Real-Robot Policy Benchmarking from First Principles &nbsp;<a href="https://arxiv.org/abs/2612.16633">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Allocates physical trials using uncertainty about policy performance.</td><td valign="top">依据策略表现的不确定性分配真机试验。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[356] Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement &nbsp;<a href="https://arxiv.org/abs/2611.08318">[Paper]</a> <a href="https://github.com/DAGroup-PKU/PyRUA-Lean/tree/RSIJudge">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Huang and colleagues compare access to scoring criteria with binary feedback. Rescoring the same executions against the original instruction reveals whether apparent gains depend on the verifier.</td><td valign="top">Huang 等比较公开评分细则与仅提供成败反馈两种条件，再依据原始指令对同一批执行重新评分，检验提升是否依赖特定判分规则。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[357] <strong>The Vase Test</strong>: When Honest Work Fails the Check in Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.17223">[Paper]</a> <a href="https://github.com/freddefokue/vase-test">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">The Vase Test examines simulated jobs where the scoring rule can reward behavior that conflicts with the intended physical outcome.</td><td valign="top">The Vase Test 研究仿真任务中评分规则可能奖励偏离预期物理目标的行为。</td></tr>
</table>
</details>

</details>

<a name="sec-7-3"></a>

<details>
<summary><strong>7.3 Physical deployment and long-term operation</strong></summary>

Friction and contact can differ between simulation and hardware. Over longer deployments, calibration drift, wear and changing surroundings add further uncertainty. Tracking downtime, recovery and human resets alongside task outcomes shows how much useful work the robot can sustain.

<details>
<summary><code>2024</code> &nbsp;[25] Demonstrating <strong>OK-Robot</strong>: What Really Matters in Integrating Open-Knowledge Models for Robotics &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.091">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p091.html">[RSS 2024]</a> <a href="https://github.com/ok-robot/ok-robot">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OK-Robot assembles open-vocabulary object localization, mobile navigation, and grasping into a complete pick-and-drop pipeline for homes. A scene scan grounds a free-form object query, after which the robot approaches the object and invokes grasp and placement components. The real-home demonstrations make it a useful reference for evaluating how perception, navigation, and manipulation interfaces interact in a complete system.</td><td valign="top">OK-Robot 把开放词汇物体定位、移动导航和抓取整合成家居取放系统。系统先用场景扫描匹配用户用自然语言描述的目标，再驱动机器人靠近物体，调用抓取和放置组件。真机家居实验适合用来分析感知、导航和操作接口在完整任务里如何相互影响。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[27] <strong>AutoRT</strong>: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2401.12963">[Paper]</a> <a href="https://arxiv.org/abs/2401.12963">[ICRA 2024 VLMNM Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">AutoRT uses foundation models for scene understanding and task proposal and coordinates a fleet of robots that execute tasks and collect interaction data. Task selection and execution are bounded by safety measures, so data collection depends on live scenes and the robots’ available capabilities. The survey treats it as a data-collection example: the stronger claim of a closed data flywheel requires redeployment to shape subsequent data collection.</td><td valign="top">AutoRT 用基础模型理解场景、提出可收集数据的任务，并协调多台机器人执行和记录交互。任务选择与执行受到安全措施约束，采集内容因此取决于现场条件与机器人能力。综述将它作为数据采集的例子；要验证闭合的数据飞轮，还需观察重新部署的模型如何影响下一轮数据采集。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[42] <strong>DROID</strong>: A Large-Scale In-The-Wild Robot Manipulation Dataset &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.120">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p120.html">[RSS 2024]</a> <a href="https://github.com/droid-dataset/droid">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">DROID collects diverse real-world manipulation demonstrations outside a single laboratory setup. It is a source for studying training coverage and the gap between datasets and prospective deployment.</td><td valign="top">DROID 收集多个实际场景中的机器人操作示范，可用于分析训练数据的覆盖面，以及数据采集条件与未来部署之间的差异。</td></tr>
</table>
</details>

<details>
<summary><code>2022</code> &nbsp;[75] <strong>Robot Operating System 2</strong>: Design, Architecture, and Uses in the Wild &nbsp;<a href="https://doi.org/10.1126/scirobotics.abm6074">[Paper]</a> <code>Sci. Robot. 2022</code> <a href="https://github.com/ros2/ros2">[ROS 2 source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ROS 2 describes a robotics middleware architecture for distributed components. It is an infrastructure reference for transport, integration, and execution boundaries across harness components.</td><td valign="top">ROS 2 介绍面向分布式机器人组件的中间件架构，为 Harness 组件之间的通信、集成和执行边界提供基础设施参照。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[123] <strong>Reactive Diffusion Policy</strong>: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.052">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p052.html">[RSS 2025]</a> <a href="https://github.com/xiaoxiaoxh/reactive_diffusion_policy">[Source]</a> <a href="https://huggingface.co/WendiChen/reactive_diffusion_policy_model/tree/main">[Weights]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reactive Diffusion Policy combines slower visual action generation with faster tactile feedback during contact. It illustrates coordination across sensing and control rates within a skill.</td><td valign="top">Reactive Diffusion Policy 将较慢的视觉动作生成与较快的触觉反馈结合，用于说明单个技能内部也需要协调不同感知和控制频率。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[124] <strong>Contact Harness</strong>: Enabling VLM Agents to Perform Contact-Rich Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.29377">[Paper]</a> <a href="https://github.com/NTUMARS/Contact-Harness">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Contact Harness is discussed in the setting of contact-rich manipulation, where visual evidence alone can miss important interaction state. It motivates exposing contact-relevant observations and adapting an action while it is in progress.</td><td valign="top">Contact Harness 面向富接触操作，视觉观测可能无法充分反映当前交互状态。这个案例说明为何需要向运行时暴露与接触有关的证据，并根据执行中的反馈调整动作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[138] <strong>EVA-Client</strong>: A Unified Data Collection, Inference, and Deployment Framework for Embodied Policies on Real Robots &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.02646">[Paper]</a> <a href="https://github.com/Noietch/EVA-CLIENT">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EVA-Client unifies data collection, inference, and deployment for real-robot policies. It illustrates the practical interfaces needed to move between logging, training inputs, and online execution.</td><td valign="top">EVA-Client 统一真机策略的数据采集、推理与部署，展示日志记录、训练输入和在线执行之间所需的实际接口。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[290] <strong>Deep RL at Scale</strong>: Sorting Waste in Office Buildings with a Fleet of Mobile Manipulators &nbsp;<a href="https://doi.org/10.15607/RSS.2023.XIX.022">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss19/p022.html">[RSS 2023]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies fleet-scale deep reinforcement learning for sorting office waste with mobile manipulators. It offers evidence on the infrastructure needed to collect data and improve policies across robots.</td><td valign="top">研究用移动操作机器人集群进行办公室垃圾分类的规模化深度强化学习，为分析跨机器人采集与训练所需基础设施提供实例。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[297] Reconciling Reality through Simulation: A Real-To-Sim-to-Real Approach for Robust Manipulation &nbsp;<a href="https://doi.org/10.15607/RSS.2024.XX.015">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss20/p015.html">[RSS 2024]</a> <a href="https://github.com/real-to-sim-to-real/RialToPolicyLearning">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Builds a real-to-sim-to-real route for robust manipulation, using a representation of the real scene to generate training experience in simulation. It offers a way to change task conditions efficiently before physical deployment.</td><td valign="top">用真实场景表示驱动仿真生成训练经验，再把策略迁回真机，为部署前高效改变任务条件提供了方法。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[303] <strong>ASAP</strong>: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.066">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p066.html">[RSS 2025]</a> <a href="https://github.com/LeCAR-Lab/ASAP">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ASAP aligns simulation and real-world dynamics for agile humanoid whole-body skills. It is relevant to reducing dynamics mismatch when feedback from hardware is used to improve transfer.</td><td valign="top">ASAP 为敏捷人形机器人全身技能对齐仿真与真实动力学，关注如何用硬件反馈减轻迁移时的动力学偏差。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[358] <strong>Reins</strong>: Frontier Multimodal Models Driving Real Robot Arms on Long-Horizon Tasks, Zero-Shot &nbsp;<a href="https://arxiv.org/abs/2611.16632">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Reins studies zero-shot, long-horizon manipulation on a physical dual-arm robot. The deployment connects multimodal model decisions to repeated arm movements and observations.</td><td valign="top">Reins 研究真机双臂机器人的零样本长程操作，通过多轮机械臂运动与观测，将多模态模型的决策接入物理执行。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[359] <strong>VLA-HIL</strong>: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms &nbsp;<a href="https://arxiv.org/abs/2612.13613">[Paper]</a> <a href="https://github.com/DufreWu/VLA_HIL">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">VLA-HIL runs inference on embedded hardware while simulating robot dynamics. This separates the timing and energy costs of the deployment device from the physical test environment.</td><td valign="top">VLA-HIL 在真实嵌入式硬件上执行推理，同时仿真机器人动力学，用于单独考察部署设备对时延和能耗的影响。</td></tr>
</table>
</details>

</details>

<a name="sec-7-4"></a>

<details>
<summary><strong>7.4 Cross-model and cross-embodiment interfaces</strong></summary>

Standard calls make it easier to exchange models and skills, but robots differ in reach, sensing and response to interruption. A reusable interface must describe what each capability assumes, what it guarantees and which effects need verification on the target robot before another skill takes over.

<details>
<summary><code>2023</code> &nbsp;[85] <strong>SkiROS2</strong>: A Skill-Based Robot Control Platform for ROS &nbsp;<a href="https://doi.org/10.1109/IROS55552.2023.10342216">[Paper]</a> <code>IROS 2023</code> <a href="https://github.com/RobotLabLTH/SkiROS2">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SkiROS2 represents robot skills with explicit interfaces and conditions that support composition. The survey uses it to explain how declaring applicability and expected effects helps a runtime choose skills and check a handoff.</td><td valign="top">SkiROS2 通过带明确接口和条件的技能表示支持机器人技能组合。综述借此说明，声明技能的适用前提与预期效果，有助于运行时选取技能并核查技能交接条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[91] Towards Long-Horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.13119">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies tool-aligned VLAs as callable components of long-horizon agents. The design is relevant to how high-level goals are passed down and progress is returned across the skill boundary.</td><td valign="top">研究把与工具接口对齐的 VLA 作为长时程智能体的可调用组件，关注高层目标如何下发，技能执行进度如何回传。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[93] <strong>InteractVLA</strong>: Turning VLAs into Interactive Tools for Agentic Robotic Manipulation &nbsp;<a href="https://doi.org/10.48550/arXiv.2611.22584">[Paper]</a> <a href="https://github.com/LingwuPro/InteractVLA">[Source]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">InteractVLA wraps a VLA policy in a two-way geometric interface. High-level components can steer the policy with end-effector guidance and receive reprojected action chunks to inspect spatial errors. It illustrates a middle ground between treating a policy as an opaque skill and asking a high-level model to emit every control target.</td><td valign="top">InteractVLA 将 VLA 封装为双向几何接口：高层模块可以下发末端执行器引导，并通过重投影后的动作块检查空间偏差。它介于把 VLA 当黑盒技能调用和让高层模型直接输出低层控制目标之间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[191] <strong>Don&#x27;t Drop the BATON</strong>: Long-Horizon Robot Manipulation via Agentic Subtask Exploration and Transition-aware Memory &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.16889">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies physical handoffs between consecutive manipulation skills. It checks whether the scene left by one skill is ready for the next and adjusts that state when necessary. This makes the transition between skills an explicit condition that can be observed and checked.</td><td valign="top">BATON 研究连续操作技能之间的物理交接。它检查前一个技能留下的场景能否满足下一个技能的前提，并在必要时先调整现场状态。这样便可以单独观察、检查技能切换是否具备条件。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[192] <strong>RoboHarness</strong>: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning &nbsp;<a href="https://doi.org/10.48550/arXiv.2607.18060">[Paper]</a> <a href="https://arxiv.org/abs/2607.18060">[ECCV 2026 Agent in the World Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Uses descriptions of policy applicability and prior execution experience to select and coordinate heterogeneous robot policies. Its contribution is an orchestration approach for matching a skill to the current conditions and managing handoffs. It is a useful case for comparing interface compatibility with the actual conditions under which policies can substitute for one another.</td><td valign="top">RoboHarness 利用策略适用条件和历史执行记录，选择并协调不同的机器人策略。它讨论了如何让技能选择适应现场条件，以及如何安排技能之间的交接。它适合用来分析接口相同的两个策略在什么条件下才真的可以互换。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[360] <strong>RIO</strong>: Flexible Real-Time Robot I/O for Cross-Embodiment Robot Learning &nbsp;<a href="https://doi.org/10.15607/RSS.2026.XXII.164">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss22/p164.html">[RSS 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Provides an interface for real-time robot I/O across different embodiments. This supports hardware integration and makes commonly used observation and actuation channels available through shared abstractions. It is a starting point for the survey&#x27;s broader question of which skill preconditions and outcome evidence can be standardized across robots.</td><td valign="top">RIO 提供面向不同机器人本体的实时输入输出接口，通过共同抽象接入常见的观测和执行通道。它为硬件集成提供基础，也引出综述讨论的进一步问题：哪些技能前提和结果证据可以在不同本体之间标准化？</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[361] <strong>Kinex</strong>: One Self-Improving Agent for Every Robot &nbsp;<a href="https://arxiv.org/abs/2612.12448">[Paper]</a> <a href="https://github.com/stacx-lab/kinex">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Kinex separates ROS 2 device interfaces, asynchronous Python coordination, and reusable skills. This makes explicit which parts of the stack must change when moving between robots.</td><td valign="top">Kinex 将 ROS 2 设备接口、Python 异步协调和可复用技能分层，明确了更换机器人时需要适配的部分。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[362] <strong>Robota-RSI</strong>: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.13193">[Paper]</a> <a href="https://github.com/robota-ai/robota">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Robota-RSI reuses a consolidated harness across foundation models. Its transfer to LIBERO-Long retains the strategy and tools while adapting the platform interface and shared settings.</td><td valign="top">Robota-RSI 在不同基座模型间复用整合后的 Harness。迁移到 LIBERO-Long 时保留策略和工具，同时适配平台接口与共享配置。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[363] <strong>From My Robot to Yours</strong>: Turning Local Experience into Transferable Robot Skills &nbsp;<a href="https://arxiv.org/abs/2612.17072">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OpenSauce separates a reusable task procedure from the operations available on a specific robot. A coding agent uses both to adapt the skill to the target platform.</td><td valign="top">OpenSauce 将可复用的任务流程与特定机器人可用的操作分开描述，编码智能体据此为目标平台适配技能。</td></tr>
</table>
</details>

</details>

<a name="sec-7-5"></a>

<details>
<summary><strong>7.5 Long-term memory and continual learning</strong></summary>

As operating conditions change, the system must decide which experiences to keep, revise or discard. The evidence for a memory entry may be too narrow to justify a shared skill or model update. Tracking data provenance, retesting past successes and retaining a validated version make the effects of each change easier to assess and reverse.

<details>
<summary><code>2020</code> &nbsp;[32] <strong>Continual Learning for Robotics</strong>: Definition, Framework, Learning Strategies, Opportunities and Challenges &nbsp;<a href="https://doi.org/10.1016/j.inffus.2019.12.004">[Paper]</a> <code>Information Fusion 2020</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Continual Learning for Robotics surveys how robotic systems can acquire new capabilities over time while retaining previously learned ones. It discusses robotics-specific constraints and organizes concepts, techniques, and evaluation questions around this goal. It gives the harness survey a starting point for distinguishing immediate recovery, cross-task reuse, and longer-term learning with retention.</td><td valign="top">这篇持续学习综述梳理机器人如何在不断获得新能力的同时保留既有技能，并讨论机器人特有的约束、方法与评测问题。它为具身 Harness 综述提供术语和研究背景，有助于区分当次失败恢复、跨任务经验复用，以及需要评估旧能力保持情况的长期学习。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[67] What Should Embodied Agents Remember? Benchmarking and Evaluating Memory Modality for Embodied Agents &nbsp;<a href="https://doi.org/10.48550/arXiv.2610.12561">[Paper]</a> <a href="https://github.com/jimwang418/MeMoREval">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">MeMoREval separates experience collection from later requests. With no new observations at query time, it compares how frames, text, and scene graphs affect success and the cost of writing and reading memory.</td><td valign="top">MeMoREval 将经验采集与后续请求分开，在请求时不提供新观测，比较图像帧、文本和场景图对成功率及记忆读写成本的影响。</td></tr>
</table>
</details>

<details>
<summary><code>2023</code> &nbsp;[68] <strong>LIBERO</strong>: Benchmarking Knowledge Transfer for Lifelong Robot Learning &nbsp;<a href="https://doi.org/10.52202/075280-1939">[Paper]</a> <a href="https://neurips.cc/virtual/2023/poster/73415">[NeurIPS 2023]</a> <a href="https://github.com/Lifelong-Robot-Learning/LIBERO">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">LIBERO evaluates knowledge transfer and continual learning in robot manipulation using suites that vary spatial layouts, objects, goals, and task combinations. It supports comparisons of how policy architecture, pretraining, or task order affects transfer and retention. Its role in the survey is to anchor cross-task learning evaluations, with additional instrumentation needed to measure runtime retrieval or recovery directly.</td><td valign="top">LIBERO 用一组改变空间布局、物体、目标及任务组合的机器人操作套件来评估知识迁移与持续学习。研究者可以比较策略架构、预训练或任务顺序对迁移和能力保持的影响。在综述中，它为跨任务学习提供基准；如果要直接测量运行时检索或恢复能力，还需要额外记录和实验设计。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[95] <strong>RegenHarness</strong>: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement &nbsp;<a href="https://doi.org/10.48550/arXiv.2609.27612">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">RegenHarness uses execution evidence to gate changes made during recursive self-improvement. It illustrates placing verification between a proposed capability update and its deployment.</td><td valign="top">RegenHarness 用执行证据把关递归自改进产生的改动，将验证置于候选能力更新与部署之间。</td></tr>
</table>
</details>

<details>
<summary><code>2025</code> &nbsp;[141] Demonstrating GPU Parallelized Robot Simulation and Rendering for Generalizable Embodied AI with ManiSkill3 &nbsp;<a href="https://doi.org/10.15607/RSS.2025.XXI.021">[Paper]</a> <a href="https://www.roboticsproceedings.org/rss21/p021.html">[RSS 2025]</a> <a href="https://github.com/mani-skill/ManiSkill">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ManiSkill3 provides GPU-parallel simulation and rendering, manipulation tasks, and baselines for reinforcement and imitation learning. Running many environments enables controlled comparisons under varied task and scene conditions. For harness research, it provides a substrate for repeatable experiments. Timing and real-hardware fidelity depend on how the simulator and the evaluation protocol are configured.</td><td valign="top">ManiSkill3 提供 GPU 并行仿真与渲染、机器人操作任务，以及强化学习和模仿学习基线。大量并行环境便于在不同任务与场景条件下做受控对比。对 Harness 研究来说，它提供了可重复实验的基础设施，时序与真机保真度则取决于仿真配置和评测协议。</td></tr>
</table>
</details>

<details>
<summary><code>2024</code> &nbsp;[258] <strong>Lifelong Robot Library Learning</strong>: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models &nbsp;<a href="https://doi.org/10.1109/ICRA57147.2024.10611448">[Paper]</a> <code>ICRA 2024</code></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Lifelong Robot Library Learning constructs reusable, composable robot skills with the help of language models. In the survey&#x27;s taxonomy it illustrates change at the skill-library level. Evaluation should check whether a new skill transfers and composes with earlier capabilities.</td><td valign="top">Lifelong Robot Library Learning 借助语言模型构建可以组合、复用的机器人技能。它对应综述中技能库层面的能力演化，评测应同时考察新技能能否迁移，以及能否与已有能力组合。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[266] Self-Evolving Embodied Agents via Skill-Harness Evolution &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.11350">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Studies co-evolution of reusable skills and their supporting harness. It gives a setting for evaluating changes to the capabilities and how those capabilities are called together.</td><td valign="top">研究可复用技能与支撑 Harness 的共同演化，为同时评测能力本身及其调用方式的改动提供场景。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[275] <strong>ENPIRE</strong>: Agentic Robot Policy Self-Improvement in the Real World &nbsp;<a href="https://doi.org/10.48550/arXiv.2606.19980">[Paper]</a> <a href="https://openreview.net/forum?id=0cK9Wf9Eeq">[CoRL 2026]</a> <a href="https://github.com/NVlabs/ENPIRE">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">ENPIRE studies agent-driven robot policy improvement in the real world. It is a case for tracing how physical rollouts become feedback and how improvements are verified after redeployment.</td><td valign="top">ENPIRE 研究真实环境中的智能体驱动机器人策略改进，可用来追踪实际运行如何产生反馈，以及再部署后如何验证改动。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[292] <strong>Learning While Deploying</strong>: Fleet-Scale Reinforcement Learning for Generalist Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2605.00416">[Paper]</a> <a href="https://openreview.net/forum?id=656PH9MVla">[CoRL 2026]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Examines fleet-scale reinforcement learning in which deployed generalist robot policies continue to learn. It connects training schedules to monitoring live failures and collecting additional experience.</td><td valign="top">研究通用机器人策略在集群部署期间继续强化学习，把训练调度与在线失败监测及补采经验的流程联系起来。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[321] <strong>EmbodiedGovBench</strong>: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems &nbsp;<a href="https://doi.org/10.48550/arXiv.2604.11174">[Paper]</a> <a href="https://github.com/s20sc/embodied-gov-bench">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbodiedGovBench evaluates governance across 125 AI2-THOR scenarios. Protocol C reports task success under 25 injected-fault scenarios. Simulated override latency cannot establish hardware stopping time.</td><td valign="top">EmbodiedGovBench 在 AI2-THOR 的 125 个场景中评测运行治理。协议 C 报告 25 个故障注入场景中的任务成功率。仿真接管时延不能代表真机制动时间。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[338] <strong>OnEvoMemory</strong>: Evolving Memory through Online Robot Rollouts for Pretrained Robot Policies &nbsp;<a href="https://doi.org/10.48550/arXiv.2608.08749">[Paper]</a> <a href="https://arxiv.org/abs/2608.08749">[ECCV 2026 EMR Workshop · author-reported]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">OnEvoMemory uses online robot rollouts to evolve memory around pretrained policies. It investigates what experience can be added during execution to improve later behavior.</td><td valign="top">OnEvoMemory 利用在线机器人运行轨迹更新预训练策略外围的记忆，研究执行过程中能加入哪些经验以改进后续表现。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[364] Self-Shot In-Context Learning for Robot-Use Agents &nbsp;<a href="https://arxiv.org/abs/2612.20074">[Paper]</a> <a href="https://github.com/ai-nuts/self-shot-code">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Self-Shot reuses prior robot interactions as in-context demonstrations. It tracks when a demonstration repeatedly fails to help and removes it from future prompts.</td><td valign="top">Self-Shot 将以往机器人交互用作上下文示例，跟踪示例反复失效的情况，并将其从后续提示中移除。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[365] <strong>Thinker-RSI</strong>: A Self-Improving Agentic Harness for Humanoid Robot &nbsp;<a href="https://arxiv.org/abs/2612.18668">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">Thinker-RSI evaluates candidate rules against evidence from multiple layouts and episodes before promoting them to general guidance for humanoid manipulation.</td><td valign="top">Thinker-RSI 汇总不同场景布局和独立试验中的支持与反例，再决定是否将候选规则用于更广泛的人形机器人操作。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[366] Robots Should Not Start Over &nbsp;<a href="https://arxiv.org/abs/2612.05284">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SnowBall distills past executions into cases that record supporting evidence and conditions for reuse. Retrieved cases guide a frozen vision-language model on later tasks.</td><td valign="top">SnowBall 将历史执行整理成带证据和适用条件的案例，检索相关案例来指导权重冻结的视觉语言模型完成后续任务。</td></tr>
</table>
</details>

<details>
<summary><code>2018</code> &nbsp;[367] <strong>IMPALA</strong>: Scalable Distributed Deep-RL with Importance Weighted Actor-Learner Architectures &nbsp;<a href="https://proceedings.mlr.press/v80/espeholt18a.html">[Paper]</a> <code>ICML 2018</code> <a href="https://github.com/google-deepmind/scalable_agent">[Code]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">IMPALA decouples trajectory collection from learning. Actors can collect experience with an older policy while the learner updates its parameters. Section 7.5 uses this policy lag to explain a trade-off in asynchronous robot fleets.</td><td valign="top">IMPALA 将轨迹采集与学习分开。学习器更新参数时，采集端可能仍在使用旧策略。第 7.5 节用这一策略滞后现象解释机器人集群异步采集时的取舍。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[368] What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents &nbsp;<a href="https://arxiv.org/abs/2612.08379">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">EmbRSI-Bench compares inherited and reset agent states to isolate what transfers beyond the current repair attempt.</td><td valign="top">EmbRSI-Bench 对比继承与重置智能体状态两种设置，分离当前修复之外的迁移收益。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[369] <strong>SCALPEL</strong>: a SCoped Action-Level Patching and Evaluation Loop for Robot Code Policies &nbsp;<a href="https://arxiv.org/abs/2612.23648">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">SCALPEL tests a code patch on the failure that prompted it and on previously successful cases selected for regression risk.</td><td valign="top">SCALPEL 在触发修补的失败案例和按回归风险选出的历史成功案例上检验代码修改。</td></tr>
</table>
</details>

<details>
<summary><code>2026</code> &nbsp;[370] Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show &nbsp;<a href="https://arxiv.org/abs/2612.06775">[Paper]</a></summary>
<table>
<thead><tr><th width="50%">English</th><th>Chinese</th></tr></thead>
<tr><td valign="top">This review examines what robot experiments establish about recursive self-improvement. It calls attention to robot time, resets, human assistance, and regressions on earlier tasks.</td><td valign="top">这篇综述考察机器人实验能为递归自我改进提供哪些证据，提醒读者同时核算真机运行时间、环境复位、人工协助与旧任务上的性能退化。</td></tr>
</table>
</details>

</details>

<a name="sec-8"></a>
<a name="conclusion"></a>

## §8 &nbsp; Conclusion

> **As models take on more of the work of planning and control, the role of the harness changes with them.**

For example, a model that generates motions directly may reduce the need for hand-designed skills. The system still has to establish whether a motion fits the current scene, whether control can pass safely to the next skill and whether earlier experience applies. These checks connect action grounding, task continuity and learning across episodes.

Current benchmarks leave much of this coordination untested, especially during long periods of physical operation. Moving from laboratory trials to dependable daily use calls for models and harnesses to evolve together. That requires independent checks of physical outcomes, explicit safety constraints and evidence that adaptations remain effective as conditions change.

<a name="citation"></a>

# 🔍 Citation

```bibtex
@article{xia2026thoughtmeetsworldanatomy,
  title={Where Thought Meets the World: Anatomy of Embodied Agent Harnesses},
  author={Xia, Runyang and Zhang, Ziyi and Zhang, Zihan and Yue, Linan and Xu, Huirui and Xie, Can and Wang, Yizhi and Xiao, Yichen and Gao, Weibo and Su, Qisheng and Gui, Dongnan and Zheng, Zubin and Yin, Chenlong and Lian, Shijie and Yu, Bin and Zhang, Yao and Liu, Haishan and Ren, Junli and Tao, Shuo and Lin, Yun and Liu, Qiuzhi and Hu, Kai and Zhang, Zhirui and Di, Shimin and Feng, Lei and Wang, Dengbao and Wang, Jingdong and Chen, Kai and Du, Yichao and Ren, Shuo and Zhang, Jiajun and Zhang, Min-Ling},
  journal={arXiv preprint arXiv:2612.33998},
  year={2026}
}
```

[Download BibTeX](https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/refs/heads/main/citation.bib) · [arXiv:2612.33998](https://arxiv.org/abs/2612.33998)

---

<p align="center">
  <a href="#top"><strong>↑ Back to top</strong></a>
  &nbsp; · &nbsp;
  <a href="survey-guide.md"><strong>Chapter Guide</strong></a>
  &nbsp; · &nbsp;
  <a href="README.zh-CN.md"><strong>Chinese Guide</strong></a>
</p>
