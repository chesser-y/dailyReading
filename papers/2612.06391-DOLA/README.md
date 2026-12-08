# 2612.06391 · DOLA

DOLA: Latent Action Representation Learning from Delta Observations

[arXiv v1](https://arxiv.org/abs/2612.06391v1) · [HTML](https://arxiv.org/html/2612.06391v1) · [作者项目页](https://dola-ssl.github.io/) · [alphaXiv zh（未取得）](https://www.alphaxiv.org/zh/abs/2612.06391)

首发北京时间2026-12-04 02:59:00，本次从12-08摘要候选升级为首次详细归档，未核实到新修订。实际阅读：HTML第2—3节；PDF第3页方法图、第7—9、23页跨本体、真机、消融与计划筛选统计回查；项目页状态核对。未完整阅读28页全文、未核查实现或复现实验。alphaXiv zh不可访问，中文版AI Overview未取得，下文为本项目中文提炼。

## 核心问题与方法

传统LAM希望从重建瓶颈自然获得动作语义，但观测变化也可能来自相机或物体自身。DOLA把“动作对应状态变化”显式写入输入：图像经共同学习的ResNet-34得到状态embedding→相邻embedding相减→双向Transformer IDM生成latent action。因果Transformer FDM用初始embedding和latent自回归预测未来embedding，对stop-gradient目标做MSE；有标签部分用线性动作头grounding，并加协方差正则。默认8步上下文，重叠窗口预测取均值。

下游latent策略学习时冻结LAM，从演示视频提取latent作为策略标签，再用相同已标注预算拟合线性动作解码头。IDM可读取未来观测是提取训练标签/生成计划的机制，不能将其直接当成只读当前画面的在线策略。

![原文图2：差分IDM与自回归FDM](assets/method.png)

图2，PDF第3页，v1，[原始PDF](https://arxiv.org/pdf/2612.06391v1)。左上角point坐标`[106,76,508,345]`，2026-12-09裁剪。PDF SHA256：`12bd24eec154eb6accca33d9e74e5e32d090db96121672931cb579666574927a`。精确生成时间、图像哈希与视觉核查见metadata。

## 证据、标签预算与实际迁移

主评估同时报告冻结latent线性probe与下游策略表现。Push-T无动作grounding时DOLA probe MSE为0.84±0.05，5%标签时0.01±0.01，不能称为完全无监督动作发现。Push-T/MimicGen/VizDoom有90%无标签、5%有标签、5%验证episode；LIBERO 90/10则在90任务的全部动作标签上训练LAM，在10个新任务的视频上训练latent策略，这两种预算不能混为5%标签设置。表3固定DynaMo策略视觉特征、相同环境内超参，三seed最佳checkpoint：LIBERO DOLA0.84±0.01、DreamDojo0.71±0.01、oracle0.90±0.01；Push-T用最终目标覆盖率，其余用成功率，不应跨列平均成“总成功率”。

跨本体实验区分动作回放与闭环co-training。闭环UR5e Stack中，目标机器人有Square动作标签、Stack仅视频，Panda有两任务动作标签；解码头只拟合UR5e Square。100次rollout，UR5e-only为50%，加Panda后72%，同co-training的DreamDojo为64%。这是已见目标机器人、新任务无动作标签迁移，并非从未见过该本体的零样本适配。

真机Franka校准使用任务无关随机运动，随后从生成视频推断动作并开环执行。推物五对象共25个已接受计划成功21次。附录表10明确：为取得这25个计划共调用视频生成327次，由外部模型反复检查运动、跨视角一致性和接触。84%是筛选后执行率，不能改成原始生成计划或全流程的一次尝试成功率；另一些多样任务由人工筛选。故障既有视频运动不物理，也有IDM深度/末端位置误差。

## 开放状态与思考 · 本项目推断

2026-12-09项目页HTTP可读，但PDF/arXiv/Code按钮仍为Coming soon；论文arXiv可访问，说明页面链接状态可能滞后，不能据此推断论文不存在。代码、权重、数据下载入口本次未取得；不声称已核查实现。论文承诺公开数据和训练/评估代码，公开完成时间未核实。

值得借鉴的是受监督预算控制的双重评测，以及将delta先验和时间上下文分开消融。最小实验可固定编码器/参数量和标签比例，只切换原embedding与差分输入，分别测线性动作误差、latent策略成功和对相机扰动的敏感度；生成视频执行还需同时记录筛选成本、接受率与接受后的执行率。

![本项目自写摘要卡片](assets/abstract-summary.png)

![本项目自写阅读卡片](assets/reading-card.png)

[2026-12-09日报](../../reports/2026/12/09.md) · [论文目录](../README.md)
