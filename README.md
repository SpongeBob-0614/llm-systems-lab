# LLM Systems Lab

这是一个面向 LLM Systems、AI Infra 与 PhD 研究能力验证的公开实验仓库。

项目围绕 LLM 推理系统、Serving、KV Cache、通信与性能工程展开，通过可运行代码、可复现实验、原始数据和技术写作积累能够被检查和讨论的成果。分布式训练作为副线，用于补齐系统基础并验证长期研究方向。

## 当前进度

- 当前阶段：Stage 0——基线、环境与方向收敛
- 阶段日期：2026-08-03 ～ 2026-08-09
- 当前任务：建立能力基线、仓库结构、实验模板和博客模板
- 下一阶段：实现最小 Transformer，并建立 KV Cache 的计算与实验基础

详细安排见 [24 周路线图](./LLM_Systems_PhD_AI_Infra_24_Week_Roadmap.md)。

## 计划产出

- 独立实现的 mini Transformer 与 KV Cache 计算工具；
- GPU/NPU kernel benchmark 与 profiling case study；
- vLLM Serving benchmark 和 workload generator；
- 分布式 KV Cache 成本模型、消融实验与研究报告；
- 分布式训练、checkpoint 和故障恢复实验；
- 双周技术博客、阶段复盘和外部评审记录。

每项实验尽量保留问题、假设、环境、变量、原始数据、分析脚本、结论和适用边界，避免只展示一次运行结果或最好成绩。

## 仓库结构

```text
benchmarks/   # 性能测试与 workload
blogs/        # 可公开的博客草稿
docs/         # 设计说明与技术笔记
experiments/  # 实验配置、记录和数据索引
reports/      # 阶段报告与研究总结
src/          # 独立实现
tests/        # 正确性与回归测试
```

具体运行方式将在各阶段实现落地后补充，尚未验证的功能不会在此标记为已完成。

## 公开边界

本仓库只包含可以公开、且不依赖雇主内部环境的自主实现与实验材料。以下内容不会进入本仓库：

- Stanford CS336 官方作业答案、grader 细节及受限制材料；
- 公司内部源码、架构、日志、真实业务数据和未公开硬件信息；
- 密钥、访问令牌、个人凭据及包含敏感路径的配置；
- 模型权重、checkpoint、完整数据集、大型 profiler trace 和 W&B 本地目录；
- 无法确认版权或再分发权限的第三方材料。

CS336 作业仅保存在独立的 Private 仓库中。公开实验将使用自主实现、合成 workload 或允许公开使用的数据。
