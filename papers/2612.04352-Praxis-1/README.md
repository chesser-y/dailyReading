# 2612.04352 · Praxis-1

Praxis-1: From Video Pretraining to Robot Control

[原文v1](https://arxiv.org/abs/2612.04352v1) · [HTML](https://arxiv.org/html/2612.04352v1) · [官方代码](https://github.com/runwayml/praxis-1-oss) · [alphaXiv zh（未取得）](https://www.alphaxiv.org/zh/abs/2612.04352)

首发北京时间2026-12-03 02:59:18，本次为此前候选的首次详细归档。阅读程度：选读PDF第3—5、7、21、35页（引言、模型、action expert、对比协议及局限）；已读官方README并核对仓库许可证，未核查实现、下载权重或复现。alphaXiv zh入口工具不可访问（2026-12-05核查）。

## 问题、方法与关键设计 · 本项目中文摘要

如何将视频模型的预测能力转化为机器人动作，同时定位闭环误差来源？Praxis-1以27B稀疏视频模型为底座（每token约2.8B激活），添加314M action expert。图像历史与语言→chunk-causal视频编码器→八个深度的特征tap→动作专家结合边界位姿和带噪动作，共同去噪下一块视频latent与动作。动作和本体状态不输入视频底座，但动作损失仍通过tap回传；这不等于视频底座被冻结。视频latent须推理，像素解码可省略。

![原文图1：编码器与动作专家](assets/method.png)

图1，PDF第5页，左上角point裁剪[67.5,65,542.5,265]。来源[v1 PDF](https://arxiv.org/pdf/2612.04352v1)，2026-12-05抓取。PDF SHA256：`a2adf2013439f423fd099c1da66cf6c66cf0c9f314fd67c131dd0e875798bb52`。已目视核查。

## 实验证据与局限

最有启发的证据是oracle/deployment分解：32个held-out DROID窗口，统计第2—4个1.6秒chunk的末端位置误差，读真实未来为1.14cm，读想象未来为5.71cm。该离线指标相对遥操作示范，不能替代任务成功率。在RoboLab-120采样消融中，底座运行一次、动作独自去噪2步为28.5%，视频动作联合2步为39.3%；属于该表设置，不能与最终发布checkpoint的榜单结果混算。作者报告H100端到端调用约0.14—0.18秒返回1.6秒动作。

相似物体选错常已出现在预测视频中；模型仍受视频预测和相机布局影响。YAM对LLM agent的速度比较存在不同关节速度上限，不能将全部差距归因模型。八tap选择未做消融。训练总成本本次未核查。

## 开放状态与alphaXiv

官方GitHub仓库与Apache-2.0许可证已确认，README列有DROID、YAM、SO-101、base及量化权重/运行说明；本次未核查权重文件和训练实现。论文对四checkpoint的发布声明与README中不同型号/量化变体应分别理解。未取得alphaXiv中文AI Overview，以上为本项目原文提炼。

## 研究联系与下一步 · 本项目推断

与WAM-SSIL都支持“未来读出路径”值得保留，但不能由单个实验推断所有WAM都应在线生成视频。建议固定checkpoint，对联合去噪、缓存一次特征、屏蔽未来token三种路径测闭环成功/延迟，并用真实未来读出误差区分预测瓶颈与动作解码瓶颈。

![自写摘要卡片](assets/abstract-summary.png)

![自写阅读卡片](assets/reading-card.png)

[2026-12-05日报](../../reports/2026/12/05.md) · [论文目录](../README.md)
