# 2612.01719 · DyWAM

DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation

[arXiv v1](https://arxiv.org/abs/2612.01719v1) · [HTML](https://arxiv.org/html/2612.01719v1) · [alphaXiv zh（中文版未取得）](https://www.alphaxiv.org/zh/abs/2612.01719)

v1首发北京时间2026-12-01 20:56:39，本次补漏首次归档，未核实到重要修订。实际阅读：HTML方法第3节、实验第4节、局限与真机附录；PDF第3页方法图、第7、10、16页主表、消融和真机条件回查。未完整阅读47页全文，未核查代码或复现。2026-12-08未找到已确认的作者代码/权重/数据发布入口，不能据此断言未开源。alphaXiv zh工具不可访问，中文AI Overview未取得。

## 核心问题与方法

WAM联合预测世界和动作，但每一步、每个世界token的精确更新未必影响控制。DyWAM学习三层计算分配：先决定是否整步复用旧flow；若仍计算，则决定是否跳世界分支、让动作查询缓存的世界K/V；若计算世界，则稀疏选择attention块并让部分token绕过FFN。输入是相机观测、本体状态与指令，输出动作块及按需更新的世界预测。

四个router按层级条件决策，避免对已经跳过的分支继续分配token计算。前三个router以执行动作对专家动作的偏差加归一化FLOPs代价训练，离散选择使用score-function梯度；大量FFN掩码以flow matching代理损失和straight-through估计训练。主干冻结，训练rank-16 LoRA适应缓存和稀疏输入，部署前合并。它需要额外适配训练，不能描述为拿来即用的免训练缓存。

![原文图2：层级计算路由](assets/method.png)

图2，PDF第3页，v1，[原始PDF](https://arxiv.org/pdf/2612.01719v1)，左上角point坐标`[66,64,548,274]`；2026-12-08抓取，已目视核查。PDF SHA256：`3eb4c5a816a543dfe1df64fc9f513245abdd5102bb48fc328136b7e627edb91d`。HTML转换的图号与PDF存在偏移，本页以PDF图号为准。

## 实验、消融与口径

表1在同骨干/评估协议比较。OpenWAM×LIBERO：dense成功率99.25%、512.4 Transformer TFLOPs/episode；DyWAM98.85%、46.1，计算约11.1倍减少，成功率降低0.40个百分点。该FLOPs计世界/动作分支和router，排除VAE及text encoder，不能写成整套系统11.1倍加速。单A100、batch1的action chunk延迟报告约4.9倍改善；其他场景例如OpenWAM×RoboCasa365，成功35.0%→31.6%，成本1690.6→171.1 TF/episode，存在质量代价。

表3在OpenWAM×LIBERO做消融：取消world-branch skipping时成本46.1→89.1 TF/episode，成功98.85%→98.90%。保留64% FFN token的受控比较中，learned router成功97.45%、random90.65%；两者每chunk成本接近，但每episode分别46.0与57.8 TF。该消融配置不同于完整系统的98.85%，不能跨行当成同一条件。成本系数过大可能增加执行chunk次数：每chunk省算不保证整任务省算。

PDF附录A的真实ALOHA只做红块入盒任务：150条示范，60条另留，两个布局每模型各10次、总20次；同步执行完整48动作块后才重新观测。dense、official cache、DyWAM成功分别9/20、11/20、13/20。RTX PRO 6000 Blackwell BF16上、排除首块warm-up，观测至返回动作的中位延迟353→175 ms。小样本单任务证据不能外推复杂接触、灵巧手或广泛真机泛化。

## 研究联系与下一步 · 本项目推断

与Next-WAM通过attention结构让动作不读取未来latent的路线相比，DyWAM保留世界到动作的条件路径，动态降低其更新频率。两者不同骨干和训练协议，不能直接比较谁更优。可以在同一WAM固定数据、采样步数和硬件，先比较dense、固定世界刷新、学习刷新三组，再按自由运动/接触/纠错阶段报告成功、整任务成本和延迟，检验路由是否在关键阶段保留必要世界信息。

作者局限是底座为密集计算预训练，router和LoRA只能后训练适配；动作误差代理也不保证所有闭环收益。代码/权重/数据入口本次未核实，未读取任何实现。下列卡片为本项目自写排版图，非alphaXiv截图。

![本项目自写摘要卡片](assets/abstract-summary.png)

![本项目自写阅读卡片](assets/reading-card.png)

[2026-12-08日报](../../reports/2026/12/08.md) · [论文目录](../README.md)
