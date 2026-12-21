<a name="top"></a>

# <img src="https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/cf2482eca1a880896c5ea2d2ae73f821598f1b2c/figure/mark.svg" width="34" align="absmiddle" alt=""> &nbsp; 具身智能体运行时综述 · 中文导读

<p align="center">
  <a href="README.md"><strong>仓库首页</strong></a>
  &nbsp; · &nbsp;
  <a href="paper-list.md"><strong>文献列表</strong></a>
  &nbsp; · &nbsp;
  <a href="evaluation.md"><strong>评测对照</strong></a>
  &nbsp; · &nbsp;
  <a href="survey-guide.md"><strong>Chapter Guide</strong></a>
</p>

## 论文概览

**为什么机器人在可重置的实验中表现良好，到了真实环境却很难长期可靠地执行任务？**

通用模型已经能够理解指令、感知场景、生成计划，甚至直接输出机器人动作。物理世界在模型推理期间仍会变化，感知到的状态可能过时，已经施加的动作也可能无法撤销。论文将 **Embodied Agent Harness（具身智能体运行时）**作为研究对象，考察它如何把模型决策接到物理执行，再用已核实的结果驱动下一步决策和后续学习。

### 三层架构与运行闭环

[![图 1　具身智能体运行时如何连接模型决策、物理执行与经验复用](https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/f366f98be0ae6b179d7312d4de649e56b9aebab4/figure/fig01-overview.png)](https://raw.githubusercontent.com/xiarunyang/awesome-Rua-Harness/f366f98be0ae6b179d7312d4de649e56b9aebab4/figure/fig01-overview.png)

| 层级 | 职责 |
| --- | --- |
| **System 2 · 任务推理** | 理解目标、选择能力、核实执行结果，并决定何时重新观察、重试或重规划。 |
| **System 1 · 技能执行** | 执行委派的感知、运动规划、操作技能或学习型策略，并返回进度与结果。 |
| **System 0 · 连续控制** | 以更高频率驱动机器人，处理底层反馈、运动约束和安全响应。 |

Harness 协调三层之间的能力调用、执行状态与反馈。论文把闭环形式化为三个运行时操作：**构建上下文 → 派发能力 → 更新状态**。它从任务目标、观测和运行历史构建上下文，将模型输出转换为可调用的能力，再用新观测和执行反馈更新状态。关键是区分**指令执行进度**与**经过物理证据验证的任务状态**。例如，抓取技能返回成功后，编排器仍可能需要确认物体已被抬离桌面，才能决定是否继续搬运。

### 三类缺口与对应机制

#### 动作落地 &nbsp; · &nbsp; Action Grounding

把语言、程序、空间目标或动作序列转成符合当前机器人能力和场景约束的执行。论文比较了从高层技能委派到低层控制目标的接口，及其在可移植性、控制细粒度和实时性上的取舍。动作契约应表达启动前提、执行期间须保持的条件、预期结果和取消方式。跨本体或在仿真与真机间切换时，还需要核对坐标系、旋转表示、状态来源和时钟约定。观测契约则规定需要何种表示与证据、何时刷新观测，以及精度和时延如何影响决策。

#### 连续交互 &nbsp; · &nbsp; Continuous Interaction

当视觉、推理、技能和底层控制以不同频率运行时，Harness 需要更新任务状态、组织上下文、安排动作切换与控制交接，并在前提失效时调整执行。论文区分执行前检查、执行中监测和执行后验证。发生失败后，系统根据哪些物理前提已失效来选择局部重试、回退、重规划或人工接管。

#### 经验转化 &nbsp; · &nbsp; Experience Transformation

把轨迹、失败、人工干预与结果变成后续任务可使用的经验。论文区分三条路径：保存带适用条件的经验并在跨任务时检索，冻结模型权重而更新技能库或编排机制，以及用交互数据更新模型权重。只有更新后的模型重新部署，并改变下一轮的数据分布或采样方式时，数据飞轮才真正闭合。

### 评测与开放问题

[图 7](README.md#evaluation-benchmarks-and-protocols) 对照了五个评测维度。[表 3](evaluation.md#coverage-by-scenario) 中有 23 项直接衡量任务完成，4 项直接衡量持续执行或恢复能力。vla-eval 统计首次失败前连续完成的子任务数，其余 3 项衡量扰动后能否完成任务。RoboRecover 从回放重建的偏差状态开始，MemTransfer 只统计尝试进入新封闭网格的回合，EmbodiedGovBench 的协议 C 使用故障注入场景。三者的起点和分母不同，恢复率不能直接排名。

[表 2](evaluation.md#evaluation-dimensions-and-metrics) 将**任务完成、持续执行与恢复、经验利用**分别对应三个缺口。评测每项能力时还要报告**执行效率、安全与可控性**。比较时应匹配基座模型、本体、可用观测、计算预算、动作接口层级和时钟模式，并用独立证据核实完成声明。

表 3 逐维度采用正文、附录和子实验中最强的已报告证据，子集结果仅适用于测试条件。直接覆盖通常需要主指标。以执行效率为例，实测完整试验时间、观测到动作的延迟或折算到单任务的推理费用可以直接计入。模拟时间、令牌数和批量吞吐量只算部分覆盖。详见[完整评测与判定依据](evaluation.md)。

[第 6 节](survey-guide.md#6-评测与比较) 还讨论了表外的补充工作。例如，[Robot Daily Exam](https://arxiv.org/abs/2612.15352) 通过跨工作日保留脚本和笔记来考察经验复用，[RoboRSIBench](https://arxiv.org/abs/2612.25122) 在练习后冻结经验，检验智能体能否迁移到留出的任务。两种设计的关键差异在于哪些信息能保留、测试阶段还能得到哪些反馈。

Embodied First Exam 的 456 个标准任务中，54 个还在推理期间持续仿真的设置下评测。ManiGuard 子集同时要求达成目标和全程无违规。现有评测仍难以在保留三层真实执行细节的同时，分清基座模型、运行时与物理控制器各自的贡献。

[第 7 节](survey-guide.md#7-开放问题) 讨论安全与可控性、公平评测与组件归因、真机长期运行、跨模型与跨本体接口、长期记忆与持续学习。模型和运行时共同演化时，每次更新都需要可追溯的证据、留出任务上的回归检查和安全回滚机制。

以抓取核验器为例，重试变少可能是误拒绝减少，也可能是系统接受了更多不稳的抓取。比较新旧版本时，需要用独立标注的相同记录核验两类错误，再检查真机搬运结果。异步训练时还要记录采集策略的版本，评估策略滞后对经验复用的影响。

---

<p align="center">
  <a href="#top"><strong>↑ 回到顶部</strong></a>
  &nbsp; · &nbsp;
  <a href="survey-guide.md"><strong>按章节阅读 →</strong></a>
  &nbsp; · &nbsp;
  <a href="paper-list.md"><strong>查看文献 →</strong></a>
</p>
