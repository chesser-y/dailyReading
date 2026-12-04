# 2612.01901 · CueBridge-WAM

CueBridge-WAM: Learning to Follow Human Demonstrations from Robot-Derived Task Contexts

[原文v1](https://arxiv.org/abs/2612.01901v1) · [HTML](https://arxiv.org/html/2612.01901v1) · [alphaXiv zh（未取得）](https://www.alphaxiv.org/zh/abs/2612.01901)

首发北京时间2026-12-01 22:25:12。选读原文HTML第3—4节、表1—4，并核对PDF第4页图2；未读完全文，未核查代码或复现。alphaXiv zh工具不可访问（2026-12-05）。

## 问题与方法 · 本项目中文摘要

能否只用机器人轨迹派生的多种任务表达，学会读取训练配对中未见的人类视频？系统从机器人数据构造bbox、mask、目标图、轨迹、教程和机器人示范六类上下文，经共享task-context memory条件化OpenWAM-Alpha的视频/动作分支。RACT在一种上下文上虚拟更新LoRA参数，再用另一种上下文的动作损失评价更新；同时约束遮蔽任务上下文时的动作响应变化，使更新更依赖任务内容，而非仅改进通用执行。推理时上下文固定，不做参数更新。

![原文图2：上下文构造和RACT](assets/method.png)

图2，PDF第4页，左上角point裁剪[52.5,65,555,337.5]，来源[v1 PDF](https://arxiv.org/pdf/2612.01901v1)，2026-12-05抓取。PDF SHA256：`6788c21e3bf9e5fc417e2e44da16528f3104cbf01575df4ffc46de49eb99c4d7`。已目视核查。

## 实验与边界

RoboTwin clean、43个任务后训练，选5个held-out与3个seen任务评估；每任务60回合，图像上下文各8、示范各10。人类视频条件下seen/unseen成功率为90%/56%；仿真人类演示由HumanGen生成，并非真实人类录像。七种上下文聚合unseen成功率为58.3%，语言OpenWAM-Alpha为42.3%，输入条件有别，不能归因RACT单项。RACT对照的overall为58.5%→65.2%。Cobot Magic每模型126次真机rollout中，有/无anchoring成功率为44.4%/41.3%，配对目标不一致率34.9%/41.3%。规模小，不能外推任意人类视频或零样本新本体。

## alphaXiv与开放状态

未取得中文AI Overview，本篇为项目原文提炼。论文可访问，代码、权重、RoboCue实际下载状态本次未核实。

## 研究联系与下一步 · 本项目推断

它解决任务上下文迁移，WAM-SSIL解决标签效率，二者不是同一问题。可固定轨迹数据和上下文类型，比较直接混合训练、跨上下文虚拟更新及加anchoring三组，在同一初始状态切换目标，分别测成功率、目标配对一致性和动作误差；这比只测平均成功更能区分读懂上下文与通用控制改善。

![自写摘要卡片](assets/abstract-summary.png)

![自写阅读卡片](assets/reading-card.png)

[2026-12-05日报](../../reports/2026/12/05.md) · [论文目录](../README.md)
