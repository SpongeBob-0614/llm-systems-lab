# LLM Systems / AI Infra / PhD 24 周成长计划（含 1 周启动期）

> 周期：2026-08-03 ～ 2027-01-24（Week 0 启动 + 24 周主计划）  
> 主线：LLM 推理系统、Serving、分布式 KV Cache、通信与性能工程  
> 副线：分布式训练基础 + PhD 科研适配性验证  
> 原则：每个阶段必须留下可检查的代码、数据、文字和外部反馈。

## 1. 半年后的目标状态

主计划结束时，我应该拥有：

- 1 个可公开的旗舰项目：`llm-systems-lab`；
- 1 个 Private 的 CS336 作业仓：`cs336-assignments`；
- 1 个完整的分布式 KV Cache 小型研究项目；
- 12 篇公开博客，形成稳定的双周输出节奏；
- 2 次完整技术分享，以及至少 1 次外部严格评审；
- 1 次可被上游接受或认真讨论的 issue / PR / benchmark contribution；
- AI Infra 求职材料，以及 PhD 申请材料初稿；
- 一份基于证据的职业决策：转 AI Infra、申请 PhD，或先做 Research Engineer / RA。

这份计划不以“学完多少课”为验收标准，而以“能否独立提出问题、构造证据、公开表达”为标准。

## 2. 时间预算与工作方法

建议投入每周 25 小时：

| 类型 | 每周时间 | 目标 |
|---|---:|---|
| 编码与实验 | 14 h | 实现、复现、profiling、benchmark |
| 课程与论文 | 5 h | 只学习当前问题必需的知识 |
| 数据整理 | 3 h | 固化原始数据、环境、图表和结论 |
| 博客与报告 | 3 h | 把阶段成果变成公开、可评审的表达 |

固定周节奏：

- 周一：确定本周问题、假设、变量和验收标准；
- 周二至周四：阅读、编码、实验、源码追踪；
- 周五：冻结实验环境和数据，不临时挑结果；
- 周六：生成图表、写实验结论或博客；
- 隔周周日：发布一篇博客；
- 每 4 周：打一个 `stage-X-complete` tag，写阶段复盘。

每周至少完成一个“小闭环”：[问题] → [假设] → [实验] → [证据] → [结论/新问题]。

## 3. 仓库与公开边界

### 3.1 仓库规划

| 仓库 | 可见性 | 内容 |
|---|---|---|
| `cs336-assignments` | **Private** | Stanford CS336 官方作业代码、个人解答、grader 相关内容 |
| `llm-systems-lab` | Public | 自主实现、benchmark、可复现实验、图表和研究报告 |
| GitHub Blog | Public | 双周博客、阶段复盘、技术地图和最终决策复盘 |

### 3.2 可以公开的内容

- 自己从零实现的独立实验和工具；
- 不复制官方 grader-facing solution 的概念总结；
- benchmark harness、合成 workload、聚合后的实验数据；
- 论文复现记录、负结果、性能分析方法；
- 不涉及雇主知识产权的通用经验。

### 3.3 不公开的内容

- CS336 官方作业完整解答、测试答案或 grader 细节；
- 公司内部源码、架构、日志、真实业务数据和未公开硬件信息；
- 数据集、模型权重、checkpoint、W&B 本地目录、大型 trace/cache；
- 任何无法确认版权或保密边界的材料。

## 4. 阶段总览

| 阶段 | 日期 | 核心主题 | 必须产出 |
|---|---|---|---|
| 0 | 08-03 ～ 08-09 | 基线、环境、方向收敛 | 能力基线、路线图、申请矩阵、博客开篇 |
| 1 | 08-10 ～ 09-06 | Transformer 与 KV Cache 基础 | mini Transformer、KV 计算器、2 篇博客 |
| 2 | 09-07 ～ 10-04 | GPU/NPU 性能与 Kernel | profiling 报告、kernel benchmark、2 篇博客 |
| 3 | 10-05 ～ 11-01 | vLLM Serving 系统 | serving benchmark、源码地图、2 篇博客 |
| 4 | 11-02 ～ 11-29 | 分布式 KV Cache 研究冲刺 | 研究报告、可复现实验、技术分享、2 篇博客 |
| 5 | 11-30 ～ 12-27 | 分布式训练系统 | mini training systems、故障实验、2 篇博客 |
| 6 | 12-28 ～ 01-24 | 整合、开源、求职/PhD 决策 | 旗舰项目、上游贡献、材料包、2 篇博客 |

---

## 5. 分阶段执行计划

## 阶段 0：建立基线和生产系统（Week 0）

**日期：2026-08-03 ～ 2026-08-09**

### 要解决的问题

- 我已经具备哪些 AI Infra 能力，哪些只是“接触过”？
- 未来半年主线是否足够聚焦？
- 如何保证每两周一定有可发布成果？

### 本周任务

- [ ] 创建 `SKILL_BASELINE.md`，按“能解释 / 能实现 / 能调优 / 能研究”四级给自己评分；
- [ ] 创建 `ROADMAP.md`，列出 24 周阶段、日期和验收条件；
- [ ] 初始化 Public 仓 `llm-systems-lab` 的目录和 README；
- [ ] 确认 `cs336-assignments` 为 Private，配置 `.gitignore`；
- [ ] 建立实验记录模板和博客模板；
- [ ] 建立目标 PhD 项目矩阵：方向、导师、截止日期、英语要求、推荐信、funding；
- [ ] 列出 3～5 位潜在推荐人，记录关系、可证明的项目和联系时间；
- [ ] 发布博客 0：学习计划与公开承诺。

### 阶段产出

- `SKILL_BASELINE.md`
- `ROADMAP.md`
- `phd_program_matrix.csv` 或等价表格
- `experiment-template.md`
- 启动宣言（不计入后续 12 篇技术博客）：《从内核工程到 LLM Systems：我的 24 周公开学习计划》

### 验收标准

- 每个阶段都有明确日期、产出和停止条件；
- 所有计划产出都有仓库位置；
- GitHub 上没有误公开作业答案或公司信息；
- PhD 英语要求逐校核验，不假设 USC Master 自动豁免。

---

## 阶段 1：补齐 Transformer 与 KV Cache 基础（第 1～4 周）

**日期：2026-08-10 ～ 2026-09-06**

### 学习重点

- Transformer forward/backward、attention、RoPE、normalization；
- tokenizer、训练循环、optimizer 的基本行为；
- prefill / decode 差异；
- KV Cache 的 shape、生命周期、显存占用和复用；
- CS336 Assignment 1 中与上述目标直接相关的部分。

### 每周里程碑

#### 第 1 周：最小 Transformer

- [ ] 独立实现 mini Transformer forward；
- [ ] 为 attention、MLP、normalization 写单元测试；
- [ ] 画出张量 shape 流转图；
- [ ] 记录一次从错误结果到定位原因的调试过程。

#### 第 2 周：训练最小闭环

- [ ] 跑通 tokenizer → dataloader → forward → loss → backward → optimizer；
- [ ] 固化配置、随机种子和 loss curve；
- [ ] 比较至少两种 optimizer 或关键超参数；
- [ ] 发布博客 1。

#### 第 3 周：KV Cache

- [ ] 实现 `kv_cache_calculator.py`；
- [ ] 输入模型结构、batch、sequence length、dtype，输出 KV 显存账单；
- [ ] 实现带/不带 KV Cache 的 decode 对比；
- [ ] 对结论做一次手算校验。

#### 第 4 周：性能与复盘

- [ ] benchmark prefill 和 decode；
- [ ] 解释 latency 随 sequence length、batch size 的变化；
- [ ] 清理独立实现，补 README 和复现命令；
- [ ] 发布博客 2并打 `stage-1-complete` tag。

### 阶段产出

- Public：独立 mini Transformer；
- Public：`kv_cache_calculator.py`；
- Public：prefill/decode benchmark 数据和图表；
- Private：CS336 Assignment 1 个人实现；
- 博客 1：《系统工程师应该怎样理解 Transformer》；
- 博客 2：《KV Cache 的形状、生命周期与显存账单》。

### 验收标准

- 能从模型配置手算参数量、activation 和 KV Cache 显存；
- 能解释 prefill 与 decode 为什么具有不同性能特征；
- 独立代码可由 README 中的一条命令运行；
- 图表保留原始数据、环境信息和误差说明。

---

## 阶段 2：GPU/NPU 性能模型与 Kernel（第 5～8 周）

**日期：2026-09-07 ～ 2026-10-04**

### 学习重点

- GPU/NPU 执行与内存层次；
- Roofline、算术强度、带宽瓶颈与计算瓶颈；
- profiling 的证据链；
- Triton 或等价 kernel 编程；
- CS336 Assignment 2 中与性能目标相关的部分。

### 每周里程碑

#### 第 5 周：性能基线

- [ ] 为 matmul、softmax、RMSNorm 建立 benchmark；
- [ ] 记录硬件、驱动、框架版本和 warm-up 方法；
- [ ] 计算理论 FLOPs、访存量和算术强度；
- [ ] 建立 profiler 观测清单。

#### 第 6 周：Kernel 实现

- [ ] 实现或改写至少一个 Triton kernel；
- [ ] 做 correctness test，包括极端 shape；
- [ ] 对比框架 baseline 的 latency 和带宽；
- [ ] 发布博客 3。

#### 第 7 周：Profiling 证据链

- [ ] 选一个真实性能问题；
- [ ] 从现象、trace、kernel metric 到机制解释形成完整链条；
- [ ] 设计一项能推翻原解释的对照实验；
- [ ] 保存原始 profiler 输出的精简、可分享版本。

#### 第 8 周：跨硬件解释与复盘

- [ ] 若有条件，对比 GPU 与昇腾/NPU；否则对比两个 GPU workload；
- [ ] 明确哪些结论是硬件特定、哪些可推广；
- [ ] 发布博客 4并打 `stage-2-complete` tag。

### 阶段产出

- kernel correctness tests；
- benchmark harness 与原始 CSV；
- 1 份 profiling case study；
- 博客 3：《FLOPs 不等于性能：Roofline 与算术强度》；
- 博客 4：《一次 GPU/NPU 性能分析应该怎样建立证据链》。

### 验收标准

- 性能结论同时有理论估计和 profiler 证据；
- benchmark 报告 P50/P95 或置信区间，而非单次最好结果；
- 能区分 launch overhead、带宽瓶颈和计算瓶颈；
- correctness 与 performance 测试分开运行。

---

## 阶段 3：深入 vLLM 与在线 Serving（第 9～12 周）

**日期：2026-10-05 ～ 2026-11-01**

### 学习重点

- 请求从 API 到模型执行的完整生命周期；
- continuous batching、scheduler、block manager；
- PagedAttention、prefix cache、preemption；
- TTFT、TPOT、throughput、P99 与 SLO；
- workload 分布如何改变系统结论。

### 每周里程碑

#### 第 9 周：源码地图

- [ ] 追踪一次请求的关键调用路径；
- [ ] 输出 1 张请求生命周期图；
- [ ] 为 scheduler、KV block、worker 建源码索引；
- [ ] 写 3 个尚不理解、需要实验回答的问题。

#### 第 10 周：Serving Benchmark

- [ ] 创建 `serving-bench`；
- [ ] 支持控制 input/output length、arrival rate、concurrency、prefix reuse；
- [ ] 输出 TTFT、TPOT、E2E、吞吐、P50/P95/P99；
- [ ] 发布博客 5。

#### 第 11 周：机制实验

- [ ] 对比 continuous batching 开/关或不同调度策略；
- [ ] 对比 prefix cache 命中率；
- [ ] 分析至少一个 tail latency 异常；
- [ ] 验证指标采集本身没有明显偏差。

#### 第 12 周：SLO 权衡与复盘

- [ ] 构造至少 3 类 workload；
- [ ] 给出吞吐、TTFT、TPOT 无法同时最优的证据；
- [ ] 发布博客 6并打 `stage-3-complete` tag。

### 阶段产出

- vLLM 请求生命周期图和源码阅读笔记；
- Public：`serving-bench`；
- workload generator、原始数据和图表；
- 博客 5：《一次请求如何穿过 vLLM》；
- 博客 6：《TTFT、TPOT 与吞吐为什么不能同时最优》。

### 验收标准

- 能从指标异常回溯到 scheduler / KV / execution 机制；
- benchmark 能复现并支持不同 workload，而非只测固定 prompt；
- 报告同时呈现平均值和尾延迟；
- 所有结论都注明硬件、模型、版本和适用范围。

---

## 阶段 4：分布式 KV Cache 小型研究（第 13～16 周）

**日期：2026-11-02 ～ 2026-11-29**

### 核心研究问题

> 在不同 prefix reuse、请求长度、网络带宽和并发条件下，远端 KV Cache 什么时候优于重计算，什么时候反而使端到端性能劣化？

### 阅读范围

- Mooncake；
- LMCache；
- vLLM KV transfer / disaggregated serving；
- SGLang HiCache；
- 相关的 memory pool、RDMA、prefill-decode disaggregation 工作。

### 每周里程碑

#### 第 13 周：定义问题

- [ ] 精读并整理约 20 篇论文/技术报告；
- [ ] 建立 related-work matrix：假设、机制、硬件、workload、指标、局限；
- [ ] 明确定义自变量、因变量、控制变量；
- [ ] 写出至少一个可证伪假设和负结果判定条件；
- [ ] 发布博客 7。

#### 第 14 周：复现基线

- [ ] 至少跑通两个 baseline；
- [ ] 固化模型、请求分布、并发、网络和计时方法；
- [ ] 记录复现与论文/文档不一致之处；
- [ ] 建立“重计算 vs 本地 KV vs 远端 KV”的成本模型。

#### 第 15 周：消融与反证

- [ ] 扫描 prefix reuse、prompt length、bandwidth、concurrency；
- [ ] 做关键消融实验；
- [ ] 主动寻找能推翻假设的 workload；
- [ ] 加入一次网络抖动、节点失败或 KV miss 的 fault injection；
- [ ] 保留负结果并解释原因。

#### 第 16 周：研究表达

- [ ] 完成 4～8 页论文式报告；
- [ ] 准备 15 分钟技术分享；
- [ ] 找至少 2 位研究生、老师或该方向工程师评审；
- [ ] 根据批评至少修改一轮；
- [ ] 发布博客 8并打 `stage-4-complete` tag。

### 阶段产出

- related-work matrix；
- 可运行的两类 baseline；
- 成本模型、实验脚本、原始数据和消融图；
- 4～8 页研究报告；
- 15 分钟技术分享材料；
- PhD CV、SOP、Research Statement 第一版；
- 博客 7：《分布式 KV Cache 技术地图：Mooncake、LMCache 与 HiCache》；
- 博客 8：《远端 KV Cache 什么时候值得做：一次可证伪的系统实验》。

### 验收标准

- 研究假设能被实验推翻，而不是事后解释所有结果；
- 至少包含一个负结果或失败边界；
- baseline 公平，且明确控制网络、模型和 workload；
- 报告能区分测量事实、机制解释和个人推断；
- 收到至少两份有实质批评的反馈。

---

## 阶段 5：分布式训练系统基础（第 17～20 周）

**日期：2026-11-30 ～ 2026-12-27**

### 学习重点

- PyTorch Distributed、collective 与 DeviceMesh；
- DDP、FSDP2、Tensor Parallel；
- NCCL/HCCL 通信与计算重叠；
- checkpoint、故障注入与恢复；
- 训练系统中的吞吐、显存和稳定性权衡。

### 每周里程碑

#### 第 17 周：DDP 基线

- [ ] 建立单卡与 DDP 可比基线；
- [ ] 记录 throughput、scaling efficiency、显存；
- [ ] 解释 all-reduce 所在的关键路径。

#### 第 18 周：FSDP2 / TP

- [ ] 对比 DDP、FSDP2 和 TP 的适用条件；
- [ ] 至少跑通两种策略；
- [ ] 记录参数、梯度、optimizer state 的分布；
- [ ] 发布博客 9。

#### 第 19 周：通信与重叠

- [ ] 用 profiler 观察 collective；
- [ ] 改变 bucket、microbatch 或并行配置；
- [ ] 给出一次通信/计算无法有效重叠的根因分析。

#### 第 20 周：故障与恢复

- [ ] 保存和恢复分布式 checkpoint；
- [ ] 做一次进程/节点故障注入；
- [ ] 测量恢复时间与数据一致性；
- [ ] 发布博客 10并打 `stage-5-complete` tag。

### 阶段产出

- Public：`mini-training-systems`；
- DDP/FSDP2/TP 对比报告；
- profiler trace 摘要和 scaling 数据；
- checkpoint / recovery 演示；
- 博客 9：《DDP、FSDP2 与 TP 到底分别解决什么问题》；
- 博客 10：《大模型训练中的 Checkpoint、故障与恢复》。

### 验收标准

- 能从模型状态和通信量解释三种并行策略；
- 至少有一次端到端 profiling，而非只引用理论；
- 故障恢复实验可重复，且验证恢复后数值/训练状态；
- 明确训练副线与推理主线的连接点，不无限扩展范围。

---

## 阶段 6：整合、开源与职业决策（第 21～24 周）

**日期：2026-12-28 ～ 2027-01-24**

### 每周里程碑

#### 第 21 周：整合旗舰项目

- [ ] 将独立实验整合进 `llm-systems-lab`；
- [ ] 统一环境、CLI、数据格式、图表生成和文档；
- [ ] 写清楚项目问题、贡献、复现步骤和已知限制。

#### 第 22 周：外部贡献

- [ ] 从 vLLM / Mooncake / LMCache / SGLang 等上游选择一个真实问题；
- [ ] 提交高质量 issue、benchmark、文档修正或 PR；
- [ ] 发布博客 11；
- [ ] 做第二次技术分享。

#### 第 23 周：材料封装

- [ ] 完成 8～10 页最终报告；
- [ ] 制作 10 分钟和 30 分钟两个版本的项目讲解；
- [ ] 完成 AI Infra 简历和项目故事；
- [ ] 完成 PhD CV、SOP、Research Statement 第二版；
- [ ] 向推荐人提供成果包。

#### 第 24 周：基于证据做决定

- [ ] 统计半年投入、产出、外部反馈和主观体验；
- [ ] 完成 AI Infra / PhD / Research Engineer 三路径决策表；
- [ ] 发布博客 12；
- [ ] 打 `stage-6-complete` 和 `v0.1` tag。

### 阶段产出

- Public 旗舰项目 `llm-systems-lab`；
- 8～10 页最终研究报告；
- 至少 1 个上游 issue / PR / benchmark contribution；
- 两个时长版本的项目讲解；
- AI Infra 求职材料包；
- PhD 申请材料包；
- 博客 11：《负结果如何帮助我们理解一个系统》；
- 博客 12：《六个月 LLM Systems 学习复盘：AI Infra 还是 PhD》。

### 验收标准

- 陌生人能按 README 复现实验；
- 项目同时展示系统实现、性能实验和研究判断；
- 至少获得一次仓库外部互动或严格评审；
- 职业选择由半年体验和市场/导师反馈支持，而非由学历焦虑驱动。

---

## 6. 博客发布制度

### 6.1 发布节奏

- 双周发布 1 篇，24 周共 12 篇；
- 阶段中期发“知识/机制文”，阶段结束发“实验/结论文”；
- 博客必须指向可公开的代码、数据或图表；
- 暂时没有正结果也照常发布，但要清楚区分失败、负结果和尚未验证。

### 6.2 每篇博客模板

```markdown
# 标题

## 1. 我在回答什么问题
## 2. 已知事实与相关工作
## 3. 我的假设
## 4. 环境、变量与测量方法
## 5. 结果
## 6. 反例、异常与负结果
## 7. 结论的适用边界
## 8. 局限与下一步
## 9. 复现方式
```

### 6.3 发布前检查

- [ ] 标题提出真实问题，而非泛泛的“学习笔记”；
- [ ] 至少有一个自己生成的图、表或代码示例；
- [ ] 引用原始论文和官方文档；
- [ ] 测量方法、版本和硬件信息完整；
- [ ] 明确事实、推断和个人观点；
- [ ] 删除公司信息、密钥、内部路径和不可公开数据；
- [ ] 所有复现链接在无登录环境中可访问。

## 7. PhD 适配性验证

每 4 周对以下项目按 1～5 分评分，并写下证据：

| 维度 | 要观察的问题 |
|---|---|
| 问题定义 | 我能否把模糊困难缩小成可验证的问题？ |
| 论文阅读 | 我是否享受比较假设、机制与限制？ |
| 实验设计 | 我是否主动控制变量、寻找反例？ |
| 负结果耐受 | 结果推翻假设时，我是好奇还是只想逃离？ |
| 长周期投入 | 连续数周缺少正反馈时，我还能稳定推进吗？ |
| 写作与评审 | 我是否愿意清晰写作并接受严格批评？ |
| 职业必要性 | 我的长期目标岗位是否实质需要 PhD？ |
| 导师匹配 | 是否发现研究方向和指导方式都合适的导师？ |

### 第 24 周决策规则

- **申请 PhD**：喜欢研究过程，长期目标确实受益于 PhD，并找到匹配导师；
- **优先转 AI Infra**：更喜欢实现、优化和线上系统，且已有足够市场机会；
- **先做 Research Engineer / RA**：喜欢研究但证据或导师匹配仍不足，需要低风险过渡。

博士训练能强化研究思维，但博士学位不会自动解决复杂工程问题。最终判断依据应是对研究工作方式的真实体验，而不是“自己还不够强”的焦虑。

## 8. PhD 申请与英语成绩检查

USC 的美国 Master 经常有助于获得英语成绩豁免，但不能跨学校一概而论。2021 年 TOEFL 到 2026/2027 申请季通常已经超过多数项目接受的两年有效期，因此必须逐校确认。

对每个项目记录：

- [ ] 是否接受美国授课型 Master 作为英语豁免依据；
- [ ] 豁免是自动生效还是需要提交 waiver；
- [ ] 是否要求学位在申请前已经获得；
- [ ] TOEFL/IELTS 最低总分及单项要求；
- [ ] 是否接受过期成绩作为补充材料；
- [ ] 最晚考试与送分时间。

在目标校清单确定后，用 1 周完成核验；只有无法豁免的目标项目仍值得申请时，再安排重考。

## 9. 阶段复盘模板

每四周复制以下模板到 `reviews/YYYY-MM-DD-stage-X.md`：

```markdown
# Stage X Review

## 原定问题与验收标准
## 实际完成的代码、数据、文章和评审
## 最可信的三个结论及证据
## 一个被推翻的假设或负结果
## 最大技术债与未解决问题
## 本阶段时间分配
## PhD 适配性评分及证据
## 下一阶段保留、停止和新增的事项
```

## 10. 防止计划失控的规则

- 同一阶段只允许一个核心研究问题；
- 连续两天卡住时，先缩小实验，不立即扩大学习范围；
- 没有 benchmark 的性能优化不计为完成；
- 没有原始数据和环境记录的图表不进入博客；
- 课程以当前产出为入口，不把“刷完课程”当成成果；
- 阶段结束时允许带着未解决问题前进，但必须写清证据和下一步；
- 若每周实际投入低于 15 小时，优先削减副线，不牺牲主线闭环；
- 公开承诺保持稳定，具体技术路线可以根据证据调整。

## 11. 总进度打卡

- [ ] Stage 0：基线与生产系统
- [ ] Stage 1：Transformer 与 KV Cache
- [ ] Stage 2：GPU/NPU 性能与 Kernel
- [ ] Stage 3：vLLM Serving
- [ ] Stage 4：分布式 KV Cache 研究
- [ ] Stage 5：分布式训练
- [ ] Stage 6：整合、开源与决策
- [ ] 12 篇博客全部发布
- [ ] 2 次技术分享完成
- [ ] 1 次外部严格评审完成
- [ ] 1 个上游贡献完成
- [ ] AI Infra 与 PhD 材料包完成
- [ ] 基于证据做出下一步决定
