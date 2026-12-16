# 具身智能体运行时综述 · 全文章节导读

<p align="center">
  <a href="README.md"><strong>仓库首页</strong></a>
  &nbsp; · &nbsp;
  <a href="README.zh-CN.md"><strong>中文概览</strong></a>
  &nbsp; · &nbsp;
  <a href="paper-list.md"><strong>252 条文献</strong></a>
  &nbsp; · &nbsp;
  <a href="evaluation.md"><strong>评测对照</strong></a>
</p>

本页按原稿顺序整理八个正文部分。方括号内为论文参考文献编号，点击编号可打开对应文献。

| 章节 | 从论文中读什么 |
| --- | --- |
| [1. 引言](#1-引言) | 模型能力如何转化为可靠的真机结果 |
| [2. 定义与分析框架](#2-定义与分析框架) | 三层架构、运行闭环与三个缺口 |
| [3. 交互接口与动作落地](#3-交互接口与动作落地) | L1–L6、执行与观测契约、跨本体和仿真接口 |
| [4. 运行编排与任务连续性](#4-运行编排与任务连续性) | 状态、调度、监测和恢复 |
| [5. 经验复用与持续学习](#5-经验复用与持续学习) | 记忆检索、运行时更新和训练飞轮 |
| [6. 评测与比较](#6-评测与比较) | 五维指标、26 项评测、归因 |
| [7. 开放问题](#7-开放问题) | 安全、长期运行、互操作和持续适应 |
| [8. 结论](#8-结论) | 将物理证据接入执行与学习闭环 |

## 1. 引言

论文从通用机器人所面对的部署条件出发。LLM、VLM、VLA 与世界动作模型（WAM）分别提供推理、感知、动作和预测能力，而真机执行还要面对观测过时、动作不可撤销、控制频率差异、计算预算以及人工维护成本。端到端策略可能在接触偏差后失去进展，高层模型则可能在推理结束时已经错过执行窗口。论文因此把运行时架构作为与模型并列的研究对象。

## 2. 定义与分析框架

System 2 承担任务推理、决策和结果核验，System 1 执行委派的感知、规划和技能，System 0 持续驱动机器人。Huang 等 <a href="https://doi.org/10.31224/8297">[55]</a> 从能力调度与干预出发，Zeng 等 <a href="https://liyang.page/paper/ly26p1/">[56]</a> 强调跨调用的状态维护。论文据此把 Harness 定义为跨三层协调能力调用、执行状态与反馈的运行时系统。

1. **构建上下文。** 从目标、环境与本体观测、历史和正在执行的能力中选择本次推理所需的信息。
2. **派发能力。** 把模型输出转换为可以执行、符合当前物理条件的技能、规划请求或控制目标。
3. **更新状态。** 从反馈和新观测更新任务进度，记录已验证的结果，并为下一次调用重新审查前提。

控制器返回成功，只能证明它报告了成功。若下一步需要物体已经被抓稳，Harness 需要决定何时取得与抓稳有关的物理证据。论文用 e2RUA <a href="https://arxiv.org/abs/2612.10501">[59]</a> 说明二维指向与三维抓取之间的动作落地缺口，用 SCOPER <a href="https://arxiv.org/abs/2610.17657">[63]</a> 的提前终止说明连续交互中的判断问题，再以 123 轮技能发现实验 <a href="https://arxiv.org/abs/2609.31760">[66]</a> 说明经验转化的难点。单个技能通过测试后，组合起来仍可能失败。

## 3. 交互接口与动作落地

论文表 1 把接口按输出的物理抽象层级组织。层级越高，命令往往越接近用户意图。层级越低，接口暴露的控制细节越多，也更依赖机器人和时序。

| 层级 | 接口 | 运行时负责什么 | 论文举例 |
| --- | --- | --- | --- |
| L6 | 任务目标 | 消除歧义、绑定目标对象、形成子目标 | KnowNo <a href="https://doi.org/10.48550/arXiv.2307.01928">[67]</a>、Lang2LTL <a href="https://doi.org/10.48550/arXiv.2302.11649">[69]</a>、TidyBot <a href="https://doi.org/10.1007/s10514-023-10139-z">[68]</a> |
| L5 | 任务计划或程序 | 维护计划进度、处理分支、检查中间状态 | Inner Monologue <a href="https://doi.org/10.48550/arXiv.2207.05608">[28]</a>、LLM+P <a href="https://doi.org/10.48550/arXiv.2304.11477">[83]</a>、Code as Policies <a href="https://doi.org/10.1109/ICRA48891.2023.10160591">[34]</a>、ProgPrompt <a href="https://doi.org/10.1109/ICRA48891.2023.10161317">[84]</a>、HexaShell <a href="https://doi.org/10.48550/arXiv.2610.23479">[86]</a> |
| L4 | 技能调用 | 检查可执行性、参数、启动与维持条件、预期结果、超时和取消 | SayCan <a href="https://doi.org/10.48550/arXiv.2204.01691">[32]</a>、SkiROS2 <a href="https://doi.org/10.1109/IROS55552.2023.10342216">[82]</a>、Harness VLA <a href="https://doi.org/10.48550/arXiv.2607.08448">[50]</a>、VLAs-as-Tools <a href="https://doi.org/10.48550/arXiv.2605.13119">[87]</a>、AR-WAM <a href="https://doi.org/10.48550/arXiv.2609.23578">[88]</a>、InteractVLA <a href="https://doi.org/10.48550/arXiv.2611.22584">[89]</a>、uni-robot-agent <a href="https://doi.org/10.48550/arXiv.2611.01560">[90]</a>、RegenHarness <a href="https://doi.org/10.48550/arXiv.2609.27612">[91]</a>、DynaHarness <a href="https://doi.org/10.48550/arXiv.2609.40306">[92]</a> |
| L3 | 运动与几何 | 将关键位姿、空间代价或约束交给求解器生成轨迹 | PerAct <a href="https://doi.org/10.48550/arXiv.2209.05451">[78]</a>、DMP <a href="https://doi.org/10.1162/NECO_a_00393">[79]</a>、cuRobo <a href="https://doi.org/10.1109/ICRA48891.2023.10160765">[93]</a>、VoxPoser <a href="https://doi.org/10.48550/arXiv.2307.05973">[33]</a>、ReKep <a href="https://doi.org/10.48550/arXiv.2409.01652">[80]</a> |
| L2 | 控制目标 | 解码动作、对齐坐标系、映射目标、衔接动作块 | ACT <a href="https://doi.org/10.15607/RSS.2023.XIX.016">[35]</a>、CompACT <a href="https://doi.org/10.48550/arXiv.2406.14990">[76]</a>、Diffusion Policy <a href="https://doi.org/10.1177/02783649241273668">[5]</a>、OpenVLA <a href="https://doi.org/10.48550/arXiv.2406.09246">[17]</a>、π₀ <a href="https://doi.org/10.15607/RSS.2025.XXI.010">[18]</a>、RTC <a href="https://doi.org/10.52202/085713-1122">[94]</a>、EASG <a href="https://doi.org/10.48550/arXiv.2610.12832">[95]</a>、Know Your Body <a href="https://doi.org/10.48550/arXiv.2609.28530">[96]</a> |
| L1 | 底层执行 | 执行局部伺服、扭矩与电流限制、温度保护和急停 | Operational Space Control <a href="https://doi.org/10.1109/JRA.1987.1087068">[70]</a>、Impedance Control <a href="https://doi.org/10.1115/1.3140702">[71]</a>、ROS 2 <a href="https://doi.org/10.1126/scirobotics.abm6074">[72]</a>、XBot2 <a href="https://doi.org/10.1016/j.robot.2023.104379">[73]</a> |

**动作接口与执行契约。** 表 1 按控制流表达能力将代码列在 L5。实际开放的 API 可覆盖 L5 到 L2。PyRUA-Lean <a href="https://doi.org/10.48550/arXiv.2610.01939">[48]</a> 在持久 Python 环境中调用运动原语、分割工具和策略，按需返回图像与状态。PICA <a href="https://doi.org/10.48550/arXiv.2610.14117">[97]</a> 展示了反向调用，快速策略在需要恢复时请求较慢的视觉推理。

**感知与观测契约。** Harness 要确定返回语义地图、关键点、深度、位姿还是接触状态，并说明观测何时刷新。可对照 ConceptFusion <a href="https://doi.org/10.15607/RSS.2023.XIX.066">[132]</a>、ConceptGraphs <a href="https://doi.org/10.1109/ICRA57147.2024.10610243">[133]</a> 与 Contact Harness <a href="https://doi.org/10.48550/arXiv.2611.29377">[109]</a>。

**本体抽象与仿真接口。** MagicSim <a href="https://doi.org/10.48550/arXiv.2606.17511">[117]</a>、EVA-Client <a href="https://doi.org/10.48550/arXiv.2607.02646">[118]</a> 和 MujocoROS2Control <a href="https://doi.org/10.21105/joss.09140">[119]</a> 在不同层面复用接口。即使调用签名一致，本体状态来源、旋转表示或绝对与相对坐标约定的差异仍可能破坏执行 <a href="https://doi.org/10.48550/arXiv.2603.13966">[121]</a>。仿真中的特权观测、复位能力与暂停时钟也会改变任务难度。

## 4. 运行编排与任务连续性

- **状态与上下文。** 记录子目标、依赖关系、观测时效和活动技能。若目标物体已移动，系统应更新相关空间估计，同时保留无关子任务的进度。见 ContextFlow <a href="https://doi.org/10.48550/arXiv.2605.19314">[127]</a>、Uni-StereoX <a href="https://arxiv.org/abs/2612.22483">[135]</a>、HELM <a href="https://doi.org/10.48550/arXiv.2604.18791">[136]</a>。
- **调度与交接。** RTC <a href="https://doi.org/10.52202/085713-1122">[94]</a>、VLASH <a href="https://doi.org/10.48550/arXiv.2512.01031">[143]</a> 将下一动作块的生成与当前动作重叠。RA-RT <a href="https://arxiv.org/abs/2611.40946">[147]</a> 决定何时调度后续技能，AtomHarness <a href="https://arxiv.org/abs/2612.22959">[148]</a> 与 BATON <a href="https://doi.org/10.48550/arXiv.2608.16889">[149]</a> 检查交接条件。LinkAgent <a href="https://arxiv.org/abs/2612.22771">[154]</a> 和 FlashRUA <a href="https://arxiv.org/abs/2612.13580">[157]</a> 分别涉及人的修正与动作停止。
- **监测与核验。** 执行前可用 SimWorld as Policy <a href="https://arxiv.org/abs/2612.04911">[160]</a> 预演候选动作，执行中由 Code-as-Monitor <a href="https://doi.org/10.1109/CVPR52734.2025.00649">[162]</a> 监测约束，执行后再用独立物理证据核实子目标 <a href="https://doi.org/10.48550/arXiv.2303.07280">[29]</a>。技能的返回码只说明调用进度。
- **诊断与恢复。** REFLECT <a href="https://doi.org/10.48550/arXiv.2306.15724">[139]</a> 从执行记录解释失败，DoReMi <a href="https://arxiv.org/abs/2307.00329">[169]</a> 识别计划与执行的偏差。系统根据当前物理状态选择纠正动作 <a href="https://arxiv.org/abs/2612.06597">[170]</a>，必要时暂停程序并请求模型帮助 <a href="https://arxiv.org/abs/2612.17848">[175]</a>。恢复后要重新检查后续技能的前提。

## 5. 经验复用与持续学习

| 路径 | 更新对象 | 应检查的证据 |
| --- | --- | --- |
| 跨任务检索 | 带场景、动作、结果与适用条件的记忆 | 新任务是否有收益，旧经验是否因环境变化而失效 |
| Harness 演化 | 技能库、工具调用、调度逻辑与执行契约 | 新技能能否组合、在留出任务上迁移、回归后可否回滚 |
| 参数更新 | 控制策略、VLA 或高层模型权重 | 是否记录干预成本，更新后再部署是否改变下一轮采集 |

DROC <a href="https://doi.org/10.1109/ICRA57147.2024.10610455">[177]</a> 从人的语言修正中提取经验，MessyMem <a href="https://doi.org/10.48550/arXiv.2609.15976">[126]</a> 研究跨任务记忆。技能库学习 <a href="https://doi.org/10.1109/ICRA57147.2024.10611448">[191]</a> 和 SHAPER <a href="https://doi.org/10.48550/arXiv.2608.11350">[194]</a> 改变可调用能力。Fleet-DAgger <a href="https://proceedings.mlr.press/v205/hoque23a.html">[200]</a>、HIL-SERL <a href="https://doi.org/10.1126/scirobotics.ads5033">[201]</a>、π*₀.₆ <a href="https://doi.org/10.48550/arXiv.2511.14759">[204]</a> 和 96 台机器人之间的集体经验学习 <a href="https://doi.org/10.48550/arXiv.2610.25736">[206]</a> 讨论监督与策略更新。采集数据只是第一步，更新后的策略重新部署并影响下一轮采集，才形成数据飞轮。

## 6. 评测与比较

[表 2 与表 3](evaluation.md) 分别给出五维指标和 26 项评测对照。任务完成、持续执行与恢复、经验利用反映三个缺口。每项能力都应同时报告效率、安全与可控性。比较前应匹配模型、本体、动作接口层级和时钟模式，声明推理及重试预算，并使用独立核验器检查任务结果。

| 场景 | 表 3 收录范围 | 阅读重点 |
| --- | --- | --- |
| 动作落地与泛化 | 5 项智能体原生接口评测，另有 11 项策略、仿真校准与基础设施评测 | 动作粒度、反馈及推理时环境是否暂停如何影响成绩？ |
| 长程执行与恢复 | BEHAVIOR-1K <a href="https://proceedings.mlr.press/v205/li23a.html">[216]</a>、PARTNR <a href="https://doi.org/10.48550/arXiv.2411.00081">[151]</a>、RoboRecover <a href="https://doi.org/10.48550/arXiv.2609.28952">[61]</a> | 成绩衡量任务进度、协作还是偏离轨迹后的恢复？ |
| 跨任务经验利用 | LIBERO <a href="https://doi.org/10.52202/075280-1939">[65]</a>、MemTransfer <a href="https://doi.org/10.48550/arXiv.2609.32313">[228]</a>、EMem-Bench <a href="https://doi.org/10.48550/arXiv.2609.28236">[229]</a>、MeMoREval <a href="https://doi.org/10.48550/arXiv.2610.12561">[64]</a> | 历史经验不匹配时是否产生负迁移？读写代价有多大？ |
| 执行安全与运行治理 | IS-Bench <a href="https://doi.org/10.48550/arXiv.2506.16402">[230]</a>、BadRobot <a href="https://doi.org/10.48550/arXiv.2407.20242">[231]</a>、EmbodiedGovBench <a href="https://doi.org/10.48550/arXiv.2604.11174">[232]</a> | 物理风险、实际拒绝行为和权限治理分别由谁核验？ |

26 项中有 24 个基准，另两项是 DINO-WM <a href="https://doi.org/10.48550/arXiv.2411.04983">[23]</a> 的预测与规划解耦协议和 vla-eval <a href="https://doi.org/10.48550/arXiv.2603.13966">[121]</a> 评测基础设施。正文还讨论了表外工作，例如 CurrentDojo <a href="https://arxiv.org/abs/2612.19531">[218]</a> 用于解释为何需要独立核实完成声明。

第 6.3 节指出四类空白。实时执行中不同频率的协调缺少系统测试，上下文维护和端到端恢复缺少完整记录，虚假完成与错误经验带来的退化等指标覆盖有限，保留三层真实执行细节时又难以区分各组件的贡献。

## 7. 开放问题

| 问题 | 需要回答的部署问题 | 代表工作 |
| --- | --- | --- |
| 安全与可控性 | 在什么状态下仍能切到安全恢复模式？干预后何时真正停止？ | 可恢复性证书 <a href="https://arxiv.org/abs/2611.23589">[238]</a>、Tripwire <a href="https://arxiv.org/abs/2611.27182">[240]</a> |
| 公平评测与组件归因 | 固定模型后如何比较运行时？智能体学会了任务，还是适应了评分细则？ | JustRUA <a href="https://arxiv.org/abs/2611.16009">[241]</a>、评分标准暴露实验 <a href="https://arxiv.org/abs/2611.08318">[242]</a> |
| 真机长期运行 | 如何记录停机、人工复位、设备能耗和推理时延？ | Reins <a href="https://arxiv.org/abs/2611.16632">[243]</a>、VLA-HIL <a href="https://arxiv.org/abs/2612.13613">[244]</a> |
| 跨模型与跨本体接口 | 哪些过程可以复用？哪些前提、坐标约定和中断后的残余状态需要重新核验？ | Kinex <a href="https://arxiv.org/abs/2612.12448">[246]</a>、Robota-RSI <a href="https://arxiv.org/abs/2612.13193">[247]</a>、OpenSauce <a href="https://arxiv.org/abs/2612.17072">[248]</a> |
| 长期记忆与持续学习 | 哪些经验应保留或淘汰？如何检测旧任务上的退化并支持回滚？ | Self-Shot <a href="https://arxiv.org/abs/2612.20074">[249]</a>、Thinker-RSI <a href="https://arxiv.org/abs/2612.18668">[250]</a>、SnowBall <a href="https://arxiv.org/abs/2612.05284">[251]</a>、递归自我改进综述 <a href="https://arxiv.org/abs/2612.06775">[252]</a> |

## 8. 结论

模型能力增强后，Harness 仍需依据变化中的物理状态检查模型输出、技能前提和历史经验的适用范围。论文提出三项研究重点：明确可检查的执行与观测契约，用闭环评测区分模型和运行时的贡献，让持续更新有证据可查、经过留出任务回归测试并可安全回滚。
