# 2612.10297 · WorldBind

WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies

[arXiv v1](https://arxiv.org/abs/2612.10297v1) · [HTML](https://arxiv.org/html/2612.10297v1) · [alphaXiv zh（未取得）](https://www.alphaxiv.org/zh/abs/2612.10297)

v1首发北京时间2026-12-07 12:07:37，本轮首次发现与归档。实际选读HTML第3—4节，PDF第4—8页方法、主表、消融与局限回查；未读完12页全文、未核查实现或复现。alphaXiv zh不可访问，中文Overview未取得，下文为本项目原文提炼。未核实官方代码/权重/数据入口。检索中同名4D视频合成WorldBind属于另一工作，不能据其网站认定本论文已开源；本项目用arXiv ID区分。

## 核心问题与输入输出

WorldBind希望让动作同时解释任务语义和对应世界变化。图像、指令、状态经SmolVLM-500M-Instruct产生Semantic Plan；历史图像由冻结V-JEPA2.1 ViT-B/16编码，初始化Consequence stream；动作历史经RAMP滤波，与高斯噪声按逐位置可靠度混合，初始化Action stream。BindFlow用共享masked joint attention交换信息，各流保留独立FFN，同时生成动作块和未来latent；不是先渲染RGB目标再用策略追踪。

![原文图2：三流BindFlow及RAMP](assets/method.png)

图2，PDF第4页，v1，[原始PDF](https://arxiv.org/pdf/2612.10297v1)，左上角point坐标`[55,65,563,334]`；2026-12-10裁剪，精确时间与图像哈希见metadata。PDF SHA256：`5bbb48e8769467798a8d686d482d854ace67260fe9fb6bd330e1f49b264d3f15`。

## 关键设计与信息可见性

Semantic Plan只读自身；第i个Action/Consequence token可读语义与不晚于i的两流token，屏蔽更晚的horizon索引。Action与Consequence各有flow方向损失和积分端点损失，另约束动作范围；靠前horizon权重更大。推理从历史latent与RAMP动作source积分，不需要真实未来标签。

这里的horizon-causal不等于完全隔离两条流：式12允许Action读取对齐Consequence latent；式13训练flow状态又由source与目标插值得到。准确说法是联合flow训练配合时间索引掩码、推理不用真实未来，不能将作者“避免未来目标捷径”的表述扩大为Action从不接触未来相关latent。其训练/推理差异及掩码实现仍需代码核验；本项目不据正文直接判定存在数据泄漏。

## 主要实验证据

LIBERO四套件、每任务50次、每套件500次，单训练seed，平均96.3%。表1是公开文献数字汇总，不能当作相同数据和计算下的统一重跑。更有解释力的是10 epochs、同任务/训练配方的内部消融：去Consequence为91.1%，动作头扩至187.6M为91.5%，111M完整头为96.3%；去三流mask为90.5%；相同6步生成下纯噪声source75.6%、动作记忆86.3%、RAMP96.3%。这些支持作者配方，尚未分析可靠度图真正编码了什么。

UR5e仅平面circle/square/heart，30条示范，每任务每方法10次；H=10、执行5步再规划。完整模型N-DTW0.037、Mean Drift0.85 cm；SmolVLA-0.5B为0.055、1.15 cm，但两者生成步数不同。内部去Consequence为0.115、2.27 cm，去RAMP为0.049、1.09 cm。N-DTW按参考包围盒归一，Drift按对齐任务进度算几何距离；二者不是成功率。未报告墙钟延迟，所以6步不能直接改写成更快实时控制。

## 研究联系与下一步 · 本项目推断

与Next-WAM完全阻断动作读取未来图像latent的设计不同，这里保留对齐两流交互；与DyWAM缓存世界分支也不同，尚无统一对照。建议在同一底座测试“允许对齐latent/完全阻断”与“有/无Consequence损失”的交叉消融，同时检查训练目标混合的可见性、闭环成功和实际延迟。开放代码未取得前，不把掩码语义直接等同实现正确性。

![本项目自写摘要卡片](assets/abstract-summary.png)

![本项目自写阅读卡片](assets/reading-card.png)

[2026-12-10日报](../../reports/2026/12/10.md) · [论文目录](../README.md)
