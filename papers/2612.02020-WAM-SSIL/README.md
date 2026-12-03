# 2612.02020 · WAM-SSIL

World Action Models Are Strong Semi-Supervised Imitation Learners

[arXiv v1](https://arxiv.org/abs/2612.02020v1) · [HTML](https://arxiv.org/html/2612.02020v1) · [alphaXiv zh入口](https://www.alphaxiv.org/zh/abs/2612.02020)

首次提交：2026-12-01 23:22:02 Asia/Shanghai。本次选读HTML第3—4节、引言与图2及表1；未读完全文，未核查代码或复现实验。alphaXiv zh工具访问失败，未取得中文AI Overview正文（2026-12-04核查）。

## 问题与方法 · 本项目中文提炼

目标任务的大量视频能否减少动作标签需求？本工作将训练示范拆成少量视频—动作对和大量视频片段，在OpenWAM-α上联合后训练：有标签样本计算视频与动作flow损失，无标签样本仅计算视频损失。推理流程是当前图像、语言和状态→视频专家运行一次，形成想象未来的特征→动作专家读取特征，10步去噪输出动作块。关键在于动作token可注意未来；仅在训练时预测未来、推理时只看当前帧的策略不具备相同效果。

## 证据与边界

VLABench五个track平均和RoboTwin 2.0两种场景平均中，分别保留10%和4%动作标签的混合模型与全标签模型差距不超过2个百分点。这是对同一批专家示范移除标签的仿真实验，不能直接解释为任意人类视频都能替代遥操作。在VLABench Track 1、20%视频—动作示范条件下，few-action / mixed / all-action成功率为60.4% / 81.8% / 83.8%；LAPA与CLAM在同一WAM的复现分别为70.8%和72.0%。不应据此宣称latent action路线普遍无效。

![原文图2：标签比例与成功率](assets/method.png)

图2，PDF第3页，左上角point裁剪坐标[50,65,565,255]，v1，来源[原文PDF](https://arxiv.org/pdf/2612.02020v1)，2026-12-04抓取。PDF SHA256：`7a15037cf4976d9c3400fb1866f8060930ba454bb02bef0563bc88d377f67b88`。裁剪已目视检查。

## 研究联系与实验建议 · 本项目推断

与LAPIS比较时，应先固定数据分布与执行decoder：前者研究latent空间的策略改进，此处研究已预训练WAM的标签效率。可用同一批轨迹设置100%、20%、10%标签，并对比推理时读取/屏蔽未来token两种attention mask，同时记录闭环成功、真实未来条件下的动作误差、想象未来误差与延迟，检验收益来自表示共享还是未来读出路径。

## 开放状态与alphaXiv

原文可访问；官方代码、权重和数据发布未核实。中文版AI Overview未取得，以上为本项目中文摘要，无第三方中文原文转载。

![自写摘要卡片](assets/abstract-summary.png)

![自写阅读卡片](assets/reading-card.png)

[2026-12-04日报](../../reports/2026/12/04.md) · [论文目录](../README.md)
