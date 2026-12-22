<a name="top"></a>

# <img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/mark.svg" width="34" align="absmiddle" alt=""> &nbsp; 具身智能体运行时综述 · Chapter Guide

<p align="center">
  <a href="README.md"><strong>仓库首页</strong></a>
  &nbsp; · &nbsp;
  <a href="paper-list.md"><strong>文献列表</strong></a>
  &nbsp; · &nbsp;
  <a href="evaluation.md"><strong>评测对照</strong></a>
  &nbsp; · &nbsp;
  <a href="README.zh-CN.md"><strong>中文导读</strong></a>
</p>

按章节阅读，或从表格跳到对应插图。正文中的方括号编号可直接打开参考文献。

<a name="contents"></a>

| 章节 | 从论文中读什么 | 首页配图 |
| --- | --- | :---: |
| [1. 引言](#1-引言) | 模型能力如何转化为可靠的真机结果 | [图 1](README.md#overview) |
| [2. 定义与分析框架](#2-定义与分析框架) | 三层架构、运行闭环与三个缺口 | [图 2](README.md#foundations-and-analytical-framework) |
| [3. 交互接口与动作落地](#3-交互接口与动作落地) | L1–L6、执行与观测契约、跨本体和仿真接口 | [图 3](README.md#interaction-interfaces-and-action-grounding) |
| [4. 运行编排与任务连续性](#4-运行编排与任务连续性) | 状态、调度、监测和恢复 | [图 4](README.md#runtime-orchestration-and-task-continuity) |
| [5. 经验复用与持续学习](#5-经验复用与持续学习) | 记忆检索、运行时更新和训练飞轮 | [图 6](README.md#experience-reuse-and-continual-learning) |
| [6. 评测与比较](#6-评测与比较) | 评测指标、场景与归因 | [图 7](README.md#evaluation-benchmarks-and-protocols) |
| [7. 开放问题](#7-开放问题) | 安全、长期运行、互操作和持续适应 | — |
| [8. 结论](#8-结论) | 将物理证据接入执行与学习闭环 | — |

## 1. 引言

> **同一个模型，接入不同的运行时，可能得到不同的执行结果。**<br>
> 机器人拿着杯子靠近置物架时，发现原定位置被占用。它能否重新观察、改选空位并确认杯子放稳，取决于运行时提供的观测、动作和核验手段。

论文从通用机器人所面对的部署条件出发。LLM、VLM、VLA 与世界动作模型（WAM）分别提供推理、感知、动作和预测能力，而真机执行还要面对观测过时、动作不可撤销、控制频率差异、计算预算以及人工维护成本。端到端策略可能在接触偏差后失去进展，高层模型则可能在推理结束时已经错过执行窗口。论文因此把运行时架构作为与模型并列的研究对象。

部署阶段还有一类独立的设计选择。即使模型权重不变，系统仍可调整推理与动作解码、核验结果、复用已有状态。有关 VLA 部署的综述 <a href="https://arxiv.org/abs/2612.03897">[51]</a> 按执行阶段梳理了这些机制。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a></sub>
</p>

## 2. 定义与分析框架

> **技能执行到了哪一步，和物理目标是否达成，要分开记录。**<br>
> 夹爪完成闭合时，方块可能已经滑落。把抓取状态保留为“待确认”，机器人就能先补充观测，再决定能否搬运。

System 2 承担任务推理、决策和结果核验，System 1 执行委派的感知、规划和技能，System 0 持续驱动机器人。Huang 等 <a href="https://doi.org/10.31224/8297">[57]</a> 从能力调度与干预出发，Zeng 等 <a href="https://liyang.page/paper/ly26p1/">[58]</a> 强调跨调用的状态维护。论文据此把 Harness 定义为跨三层协调能力调用、执行状态与反馈的运行时系统。

1. **构建上下文。** 从目标、环境与本体观测、历史和正在执行的能力中选择本次推理所需的信息。
2. **派发能力。** 把模型输出转换为可以执行、符合当前物理条件的技能、规划请求或控制目标。
3. **更新状态。** 从反馈和新观测更新任务进度，记录已验证的结果，并为下一次调用重新审查前提。

论文用 e2RUA <a href="https://doi.org/10.48550/arXiv.2612.10501">[62]</a> 说明二维指向与三维抓取之间的动作落地缺口，用 SCOPER <a href="https://doi.org/10.48550/arXiv.2610.17657">[66]</a> 的提前终止说明连续交互中的判断问题，再以 123 轮技能发现实验 <a href="https://doi.org/10.48550/arXiv.2609.31760">[69]</a> 说明经验转化的难点。单个技能通过测试后，组合起来仍可能失败。

以 HarnessNav-0 <a href="https://arxiv.org/abs/2612.01281">[59]</a> 为例，智能体维护语义拓扑图，把导航目标拆成技能，再由机器人控制器执行。环境变化后，新的观测会更新任务进度，必要时触发重规划。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a> &nbsp; · &nbsp; <a href="paper-list.md#foundations-and-analytical-framework">本章文献</a></sub>
</p>

## 3. 交互接口与动作落地

> **动作接口决定了谁来解决几何问题。**<br>
> 调用抓取技能时，技能可以负责规划接近路径。直接下发目标位姿时，模型和控制器必须对坐标系、单位以及绝对或相对位移有一致的约定。

论文表 1 把接口按输出的物理抽象层级组织。层级越高，命令往往越接近用户意图。层级越低，接口暴露的控制细节越多，也更依赖机器人和时序。

| 层级 | 接口 | 运行时负责什么 | 论文举例 |
| --- | --- | --- | --- |
| L6 | 任务目标 | 消除歧义、绑定目标对象、形成子目标 | KnowNo <a href="https://doi.org/10.48550/arXiv.2307.01928">[70]</a>、Lang2LTL <a href="https://proceedings.mlr.press/v229/liu23d.html">[72]</a>、TidyBot <a href="https://doi.org/10.1007/s10514-023-10139-z">[71]</a> |
| L5 | 任务计划或程序 | 维护计划进度、处理分支、检查中间状态 | Inner Monologue <a href="https://doi.org/10.48550/arXiv.2207.05608">[28]</a>、LLM+P <a href="https://doi.org/10.48550/arXiv.2304.11477">[86]</a>、Code as Policies <a href="https://doi.org/10.1109/ICRA48891.2023.10160591">[35]</a>、ProgPrompt <a href="https://doi.org/10.1109/ICRA48891.2023.10161317">[87]</a>、HexaShell <a href="https://doi.org/10.48550/arXiv.2610.23479">[90]</a> |
| L4 | 技能调用 | 检查可执行性、参数、启动与维持条件、预期结果、超时和取消 | SayCan <a href="https://proceedings.mlr.press/v205/ichter23a.html">[33]</a>、SkiROS2 <a href="https://doi.org/10.1109/IROS55552.2023.10342216">[85]</a>、Harness VLA <a href="https://doi.org/10.48550/arXiv.2607.08448">[52]</a>、VLAs-as-Tools <a href="https://doi.org/10.48550/arXiv.2605.13119">[91]</a>、AR-WAM <a href="https://doi.org/10.48550/arXiv.2609.23578">[92]</a>、InteractVLA <a href="https://doi.org/10.48550/arXiv.2611.22584">[93]</a>、uni-robot-agent <a href="https://doi.org/10.48550/arXiv.2611.01560">[94]</a>、RegenHarness <a href="https://doi.org/10.48550/arXiv.2609.27612">[95]</a>、DynaHarness <a href="https://doi.org/10.48550/arXiv.2609.40306">[96]</a> |
| L3 | 运动与几何 | 将关键位姿、空间代价或约束交给求解器生成轨迹 | PerAct <a href="https://doi.org/10.48550/arXiv.2209.05451">[81]</a>、DMP <a href="https://doi.org/10.1162/NECO_a_00393">[82]</a>、cuRobo <a href="https://doi.org/10.1109/ICRA48891.2023.10160765">[97]</a>、VoxPoser <a href="https://doi.org/10.48550/arXiv.2307.05973">[34]</a>、ReKep <a href="https://doi.org/10.48550/arXiv.2409.01652">[83]</a> |
| L2 | 控制目标 | 解码动作，对齐单位与坐标系，应用控制边界并衔接动作块 | ACT <a href="https://doi.org/10.15607/RSS.2023.XIX.016">[36]</a>、CompACT <a href="https://doi.org/10.48550/arXiv.2406.14990">[79]</a>、Diffusion Policy <a href="https://doi.org/10.1177/02783649241273668">[5]</a>、OpenVLA <a href="https://doi.org/10.48550/arXiv.2406.09246">[17]</a>、π₀ <a href="https://doi.org/10.15607/RSS.2025.XXI.010">[18]</a>、RTC <a href="https://doi.org/10.52202/085713-1122">[98]</a>、EASG <a href="https://doi.org/10.48550/arXiv.2610.12832">[99]</a>、Know Your Body <a href="https://doi.org/10.48550/arXiv.2609.28530">[100]</a> |
| L1 | 底层执行 | 执行局部伺服并落实执行器限制、温度保护和急停 | Operational Space Control <a href="https://doi.org/10.1109/JRA.1987.1087068">[73]</a>、Impedance Control <a href="https://doi.org/10.1115/1.3140702">[74]</a>、ROS 2 <a href="https://doi.org/10.1126/scirobotics.abm6074">[75]</a>、XBot2 <a href="https://doi.org/10.1016/j.robot.2023.104379">[76]</a> |

**动作接口与执行契约。** 表 1 按控制流表达能力将代码列在 L5。实际开放的 API 可覆盖 L5 到 L2。PyRUA-Lean <a href="https://doi.org/10.48550/arXiv.2610.01939">[49]</a> 在持久 Python 环境中调用运动原语、分割工具和策略，按需返回图像与状态。PICA <a href="https://doi.org/10.48550/arXiv.2610.14117">[105]</a> 展示了反向调用，快速策略在需要恢复时请求较慢的视觉推理。

**感知与观测契约。** Harness 要确定返回语义地图、关键点、深度、位姿还是接触状态，并说明观测何时刷新。可对照 ConceptFusion <a href="https://doi.org/10.15607/RSS.2023.XIX.066">[153]</a>、ConceptGraphs <a href="https://doi.org/10.1109/ICRA57147.2024.10610243">[154]</a> 与 Contact Harness <a href="https://doi.org/10.48550/arXiv.2611.29377">[123]</a>。

**本体抽象与仿真接口。** MagicSim <a href="https://doi.org/10.48550/arXiv.2606.17511">[136]</a>、EVA-Client <a href="https://doi.org/10.48550/arXiv.2607.02646">[137]</a> 和 MujocoROS2Control <a href="https://doi.org/10.21105/joss.09140">[138]</a> 在不同层面复用接口。即使调用签名一致，本体状态来源、旋转表示或绝对与相对坐标约定的差异仍可能破坏执行 <a href="https://doi.org/10.48550/arXiv.2603.13966">[140]</a>。仿真中的特权观测、复位能力与暂停时钟也会改变任务难度。

**动作粒度与控制反馈。** EASG 将动作轴投影到腕部图像，通过深度估计沿接近轴到最近可见表面的实际距离。 Unified-RUA <a href="https://arxiv.org/abs/2612.16356">[89]</a> 既能调用工具，也能直接生成连续轨迹。System 0.5 <a href="https://arxiv.org/abs/2612.08624">[101]</a> 逐条校正冻结 VLA 的指令，Sys0.5 <a href="https://arxiv.org/abs/2612.19876">[102]</a> 则在仿真手部任务中用本体反馈修正延迟的关节目标。ToaSt <a href="https://arxiv.org/abs/2612.10533">[124]</a> 把触觉图像转为可供程序判断的接触状态。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a> &nbsp; · &nbsp; <a href="paper-list.md#interaction-interfaces-and-action-grounding">本章文献</a></sub>
</p>

## 4. 运行编排与任务连续性

> **恢复时，先找出哪些前提已经失效。**<br>
> 模型推理期间，目标物体可能移动。此时需要更新位姿、重算接近路径，已经核实且不依赖旧位姿的进度仍可保留。

- **状态与上下文。** 记录子目标、依赖关系、观测时效和活动技能。若目标物体已移动，系统应更新相关空间估计，同时保留无关子任务的进度。见 ContextFlow <a href="https://doi.org/10.48550/arXiv.2605.19314">[147]</a>、Uni-MapX <a href="https://arxiv.org/abs/2612.22483">[157]</a>、HELM <a href="https://doi.org/10.48550/arXiv.2604.18791">[163]</a>。
- **调度与交接。** RTC <a href="https://doi.org/10.52202/085713-1122">[98]</a>、VLASH <a href="https://doi.org/10.48550/arXiv.2512.01031">[174]</a> 将下一动作块的生成与当前动作重叠。RA-RT <a href="https://doi.org/10.48550/arXiv.2611.40946">[184]</a> 决定何时调度后续技能，AtomHarness <a href="https://arxiv.org/abs/2612.22959">[187]</a> 与 BATON <a href="https://doi.org/10.48550/arXiv.2608.16889">[191]</a> 检查交接条件。LinkAgent <a href="https://arxiv.org/abs/2612.22771">[199]</a> 和 FlashRUA <a href="https://doi.org/10.48550/arXiv.2612.13580">[203]</a> 分别涉及人的修正与动作停止。
- **监测与核验。** 执行前可用 SimWorld as Policy <a href="https://doi.org/10.48550/arXiv.2612.04911">[207]</a> 预演候选动作，执行中由 Code-as-Monitor <a href="https://doi.org/10.1109/CVPR52734.2025.00649">[212]</a> 监测约束，执行后再用独立物理证据核实子目标 <a href="https://doi.org/10.48550/arXiv.2303.07280">[29]</a>。技能的返回码只说明调用进度。
- **诊断与恢复。** REFLECT <a href="https://doi.org/10.48550/arXiv.2306.15724">[166]</a> 从执行记录解释失败，DoReMi <a href="https://doi.org/10.48550/arXiv.2307.00329">[227]</a> 识别计划与执行的偏差。系统根据当前物理状态选择纠正动作 <a href="https://doi.org/10.48550/arXiv.2612.06597">[228]</a>，必要时暂停程序并请求模型帮助 <a href="https://arxiv.org/abs/2612.17848">[237]</a>。恢复后要重新检查后续技能的前提。

**怎样判断能否交接？** SCAR <a href="https://arxiv.org/abs/2612.01225">[188]</a> 在阶段切换前核验上一步的完成凭证和当前物理条件。搬运物体前，系统可以先从视觉上确认物体已离开支撑面 <a href="https://arxiv.org/abs/2612.12633">[189]</a>。若执行偏离预期，Glancer <a href="https://arxiv.org/abs/2612.24607">[223]</a> 用近期视频判断子任务是否完成、是否出现异常，SAVER <a href="https://arxiv.org/abs/2612.16278">[230]</a> 则从成功示范中查找纠正目标。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a> &nbsp; · &nbsp; <a href="paper-list.md#runtime-orchestration-and-task-continuity">本章文献</a></sub>
</p>

## 5. 经验复用与持续学习

> **经验能用到多大范围，取决于验证覆盖了哪些场景。**<br>
> 一次纠正可以作为相似情境下的检索案例。若把它写进所有任务共用的抓取技能，还要回测原先能成功的抓取，检查改动是否引入新错误。

| 路径 | 更新对象 | 应检查的证据 |
| --- | --- | --- |
| 跨任务检索 | 带场景、动作、结果与适用条件的记忆 | 新任务是否有收益，旧经验是否因环境变化而失效 |
| Harness 演化 | 技能库、工具调用、调度逻辑与执行契约 | 新技能能否组合、在留出任务上迁移、回归后可否回滚 |
| 参数更新 | 控制策略、VLA 或高层模型权重 | 是否记录干预成本，更新后再部署是否改变下一轮采集 |

DROC <a href="https://doi.org/10.1109/ICRA57147.2024.10610455">[239]</a> 从人的语言修正中提取经验，MessyMem <a href="https://doi.org/10.48550/arXiv.2609.15976">[146]</a> 研究跨任务记忆。技能库学习 <a href="https://doi.org/10.1109/ICRA57147.2024.10611448">[258]</a> 和 SHAPER <a href="https://doi.org/10.48550/arXiv.2608.11350">[266]</a> 改变可调用能力。Fleet-DAgger <a href="https://proceedings.mlr.press/v205/hoque23a.html">[287]</a>、HIL-SERL <a href="https://doi.org/10.1126/scirobotics.ads5033">[288]</a>、π*₀.₆ <a href="https://doi.org/10.48550/arXiv.2511.14759">[291]</a> 和 96 台机器人之间的集体经验学习 <a href="https://doi.org/10.48550/arXiv.2610.25736">[293]</a> 讨论监督与策略更新。采集数据只是第一步，更新后的策略重新部署并影响下一轮采集，才形成数据飞轮。

**经验何时可以复用？** RTGR <a href="https://arxiv.org/abs/2612.20904">[262]</a> 要求示范技能经过回放与操作者确认才入库。R²SI <a href="https://arxiv.org/abs/2612.11024">[273]</a> 在模型权重固定时修改共享指令、工具和执行设置。RePract <a href="https://arxiv.org/abs/2612.18043">[277]</a> 根据部署中的失败复发频率和恢复结果安排下一轮仿真练习。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a> &nbsp; · &nbsp; <a href="paper-list.md#experience-reuse-and-continual-learning">本章文献</a></sub>
</p>

## 6. 评测与比较

> **持续执行和失败恢复需要两种不同的测试。**<br>
> 在第一次失败时结束试验，可以测出连续完成了多少个子任务。要衡量恢复能力，还要让机器人在受扰后继续尝试，并说明哪些回合计入恢复率的分母。

### 6.1 评测维度与指标

图 7 将表 2 的指标和表 3 的覆盖情况对应起来。任务完成（TC）、持续执行与恢复（ER）、经验利用（EU）分别对应动作落地、连续交互和经验转化。评测每项能力时都要同时报告执行效率（EE）与安全及可控性（SC）。

比较运行时时，应匹配基座模型、本体、可用观测、计算预算、接口层级与时钟模式，只改变要研究的因素。Embodied First Exam 的三组数字来自不同对照。

| 对照条件 | 结果 |
| --- | --- |
| 456 个标准任务，固定 GPT-6 Astra，改变代码运行框架 | Codex 为 34%，Claude Code 为 22% |
| 391 个共有任务，固定 GPT-6 Astra 与 Codex | 标准设置为 30%，特权设置为 77% |
| 同一组 391 个任务的独立消融实验 | 加入物体状态查询和可恢复状态的无限次重置，成功率由 28% 提高至 68% |

### 6.2 评测场景与基准覆盖

每项工作在每个维度只计一次，依据论文正文、附录和子实验中最强的已报告证据。平台与接口列描述主实验。子集结果只适用于实际测试的条件。

| 维度 | 直接覆盖 | 部分覆盖 | 判定要点 |
| --- | ---: | ---: | --- |
| TC 任务完成 | 23 | 2 | RoboArena 的成对偏好和 RoboColiseum 含完成奖励的综合分都无法单独给出整项成功率。 |
| ER 持续执行与恢复 | 4 | 6 | vla-eval 统计首次失败前连续完成的子任务数，另三项衡量扰动后的成功率。PARTNR 提供技能失败反馈，未报告失败后的成功率，因此属于部分覆盖。 |
| EU 经验利用 | 7 | 4 | 在留出回合、未见任务或新请求上检验既有经验，包括权重更新带来的迁移。只调整示范数量或在任务内调优属于部分覆盖，单独改变初始状态只检验稳健性。 |
| EE 执行效率 | 5 | 13 | 端到端实测时间、观测到动作的延迟和按价格折算的单任务推理成本属于主指标。仅给出预算上限、仿真器速度或可导出字段不算覆盖。 |
| SC 安全与可控性 | 4 | 0 | Embodied First Exam 的 ManiGuard 子集要求全程无违规且达成任务目标，因此提供安全完成的直接证据。 |

以下按场景列出[平台、时钟、接口及三层实现](evaluation.md#coverage-by-scenario)。

| 场景 | 表 3 收录范围 | 阅读重点 |
| --- | --- | --- |
| 动作落地与泛化 | 智能体原生接口、策略泛化、仿真校准与评测基础设施 | 动作粒度、反馈及推理时环境是否暂停如何影响成绩？ |
| 长程执行与恢复 | BEHAVIOR-1K <a href="https://proceedings.mlr.press/v205/li23a.html">[305]</a>、PARTNR <a href="https://doi.org/10.48550/arXiv.2411.00081">[195]</a>、RoboRecover <a href="https://doi.org/10.48550/arXiv.2609.28952">[64]</a> | 成绩衡量任务进度、协作还是偏离轨迹后的恢复？ |
| 跨任务经验利用 | LIBERO <a href="https://doi.org/10.52202/075280-1939">[68]</a>、MemTransfer <a href="https://doi.org/10.48550/arXiv.2609.32313">[317]</a>、EMem-Bench <a href="https://doi.org/10.48550/arXiv.2609.28236">[318]</a>、MeMoREval <a href="https://doi.org/10.48550/arXiv.2610.12561">[67]</a> | 历史经验不匹配时是否产生负迁移？读写代价有多大？ |
| 执行安全与运行治理 | IS-Bench <a href="https://doi.org/10.48550/arXiv.2506.16402">[319]</a>、BadRobot <a href="https://doi.org/10.48550/arXiv.2407.20242">[320]</a>、EmbodiedGovBench <a href="https://doi.org/10.48550/arXiv.2604.11174">[321]</a> | 物理风险、实际拒绝行为和权限治理分别由谁核验？ |

除了评测基准，表 3 还收录了 DINO-WM <a href="https://doi.org/10.48550/arXiv.2411.04983">[23]</a> 的预测与规划解耦协议和 vla-eval <a href="https://doi.org/10.48550/arXiv.2603.13966">[140]</a> 评测基础设施。正文还讨论了表外工作，例如 CurrentDojo <a href="https://arxiv.org/abs/2612.19531">[306]</a> 用于解释为何需要独立核实完成声明。

**恢复率的分母是什么？** RoboRecover 回放动作前缀，从相同的偏差状态开始，报告总体和宏平均恢复成功率。MemTransfer 只统计智能体尝试进入新封闭网格的回合。EmbodiedGovBench 的协议 C 统计 25 个故障注入场景。这三种恢复率不能直接排名，也不能据此判定系统具备完整的异常检测和诊断能力。

**经验迁移如何核验？** RoboCasa365 在未见组合任务上测试零样本迁移，并在四个学习阶段回测旧任务。RoboDojo 的 Memory 划分考察回合内记忆，Open 划分检验八个留出任务规格上的迁移。PARTNR 为新指令检索训练任务中的成功规划轨迹。MemTransfer 在冻结模型下比较工作记忆基线与五种历史经验编码。用无关轨迹替换一半相关示范会同时减少有效信息并引入干扰。

**哪些工作直接测量效率？** CaP-X 在 20 次堆方块子实验中报告完整试验时间。LIBERO-Agent 与 PARTNR 报告平均回合时长。Embodied First Exam 与 MeMoREval 根据令牌用量和模型价格计算推理成本。RoboLab 报告两个任务的时长，但未说明是否包含推理，因此只计部分覆盖。

**表外评测如何补充证据？** PhaseDiag <a href="https://arxiv.org/abs/2612.08042">[304]</a> 从专家轨迹的不同阶段启动试验，定位策略从哪一步开始失败。Robot Daily Exam <a href="https://arxiv.org/abs/2612.15352">[339]</a> 每天重置仿真场景和对话，但保留脚本与笔记。RoboRSIBench <a href="https://arxiv.org/abs/2612.25122">[345]</a> 则在练习结束后冻结经验，在没有在线核验反馈的留出试验中测试迁移。这些研究补充正文讨论，表 3 的覆盖判定仍只针对原表中的评测。

### 6.3 评测空白

- **实时执行**　Embodied First Exam 的 54 个实时任务在推理时继续仿真。真机实验仍缺少对推理延迟、观测过时和控制频率差异的受控比较。
- **上下文与恢复**　EMem-Bench 已测量视觉历史增长带来的令牌开销和单步模型延迟。长时间真机部署中，这些开销如何影响过时状态清理与故障恢复仍待检验。
- **指标覆盖**　需要独立核验虚假完成声明，量化错误经验在真机上的影响，并联合记录物理违规、急停延迟、误拒绝和权限管理。仿真接管时延不能代表真机制动时间。
- **组件归因**　保留接触等物理细节时，很难独立控制上层推理。抽象底层控制又会丢失这些细节。跨平台比较需要明确三层实现、接口和执行时钟。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a> &nbsp; · &nbsp; <a href="paper-list.md#evaluation-benchmarks-and-protocols">本章文献</a> &nbsp; · &nbsp; <a href="evaluation.md#evaluation-dimensions-and-metrics">评测指标</a> &nbsp; · &nbsp; <a href="evaluation.md#coverage-by-scenario">基准对照</a></sub>
</p>

## 7. 开放问题

> **重试次数下降，也可能是核验器放过了更多不稳的抓取。**<br>
> 用同一批独立标注的记录分别比较误接受率和误拒绝率，再固定其他模块，只替换核验器，检查机器人能否把更多方块安全送到托盘。

| 问题 | 需要回答的部署问题 | 代表工作 |
| --- | --- | --- |
| 安全与可控性 | 在什么状态下仍能切到安全恢复模式？干预后何时真正停止？ | 可恢复性证书 <a href="https://doi.org/10.48550/arXiv.2611.23589">[347]</a>、Tripwire <a href="https://doi.org/10.48550/arXiv.2611.27182">[349]</a> |
| 公平评测与组件归因 | 固定模型后如何比较运行时？智能体学会了任务，还是适应了评分细则？ | JustRUA <a href="https://doi.org/10.48550/arXiv.2611.16009">[350]</a>、评分标准暴露实验 <a href="https://doi.org/10.48550/arXiv.2611.08318">[356]</a> |
| 真机长期运行 | 如何记录停机、人工复位、设备能耗和推理时延？ | Reins <a href="https://doi.org/10.48550/arXiv.2611.16632">[358]</a>、VLA-HIL <a href="https://doi.org/10.48550/arXiv.2612.13613">[359]</a> |
| 跨模型与跨本体接口 | 哪些过程可以复用？哪些前提、坐标约定和中断后的残余状态需要重新核验？ | Kinex <a href="https://doi.org/10.48550/arXiv.2612.12448">[361]</a>、Robota-RSI <a href="https://doi.org/10.48550/arXiv.2612.13193">[362]</a>、OpenSauce <a href="https://arxiv.org/abs/2612.17072">[363]</a> |
| 长期记忆与持续学习 | 哪些经验应保留或淘汰？如何检测旧任务上的退化并支持回滚？ | Self-Shot <a href="https://arxiv.org/abs/2612.20074">[364]</a>、Thinker-RSI <a href="https://arxiv.org/abs/2612.18668">[365]</a>、SnowBall <a href="https://doi.org/10.48550/arXiv.2612.05284">[366]</a>、递归自我改进综述 <a href="https://doi.org/10.48550/arXiv.2612.06775">[370]</a> |

**区分失败原因与更新收益。** 同名的两项 RoboEscape 工作解决不同问题。任务生成研究 <a href="https://arxiv.org/abs/2612.02012">[330]</a> 先求解候选关卡，再执行参考计划核实其可行性。双系统评测 <a href="https://arxiv.org/abs/2612.14646">[351]</a> 则在子目标交接处替换规划器或执行器，判断失败来自哪一层。SCALPEL <a href="https://arxiv.org/abs/2612.23648">[369]</a> 检查代码修改时，既复现原有失败，也复测可能受影响的历史成功案例。

**怎样处理策略滞后？** IMPALA <a href="https://proceedings.mlr.press/v80/espeholt18a.html">[367]</a> 讨论采集者与学习器使用不同版本策略的问题。LWD <a href="https://doi.org/10.48550/arXiv.2605.00416">[292]</a> 将这一问题带到真实机器人集群。异步采集可以缩短等待，但也需要跟踪每条轨迹对应的策略版本，判断旧数据对当前策略是否仍然有效。

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a></sub>
</p>

## 8. 结论

> **当模型接手更多决策时，核验责任也要随之调整。**<br>
> 放置技能原本会在靠近置物架前检查空位。如果新模型绕过这项技能，直接输出控制指令，系统就要明确由谁检查空位、确认松爪后杯子放稳，并判断这条经验何时还能复用。

论文将这一过程称为**模型与运行时共同演化**。每当模型接手一项决策，系统设计者都要重新检查它能获得哪些观测、由谁核实结果，以及证据不足时如何安全地暂停或恢复。

---

<p align="right">
  <sub><a href="#contents">↑ 章节目录</a> &nbsp; · &nbsp; <a href="README.md">返回首页</a></sub>
</p>
