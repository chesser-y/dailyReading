# 2612.01411 · DexUnity

DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation

[arXiv v1](https://arxiv.org/abs/2612.01411v1) · [HTML](https://arxiv.org/html/2612.01411v1) · [作者项目页](https://griseo-cyber.github.io/DexUnity/) · [alphaXiv zh（中文版未取得）](https://www.alphaxiv.org/zh/abs/2612.01411)

v1首发北京时间2026-12-01 17:44:25。本次从12-07摘要候选升级为首次详细归档，未核实到重要修订。实际阅读：HTML第3—5节、结论与附录B.3；PDF第4页方法图、第7—8页主结果和消融回查；未完整阅读全文、未核查实现或复现。2026-12-08核查作者项目页，Code和Weights均显示Coming soon；数据发布入口未核实。alphaXiv zh工具不可访问，未取得中文AI Overview，下文为本项目基于原文的中文提炼。

## 问题与方法

人手和机械手的关节数、坐标、外形不同，直接把数值动作送入视频模型不易对齐局部接触。UniDexWorld先将人手MANO轨迹、机器人URDF正运动学轨迹转成网格，再按给定相机轨迹渲染左右手不同颜色的动作视频。动作视频与目标视频使用同一冻结VAE，形成空间对齐的latent。其条件是初始观测、候选动作、相机轨迹和文本，输出未来视频；动作序列在输入端给定，并非模型直接预测机器人控制指令。

动作latent与带噪目标latent沿宽度并排拼接，Transformer对两组token做联合自注意力。对齐位置使用相同局部时空RoPE坐标，即使在拼接图中的横向偏移不同，仍可建立直接对应。Plücker相机射线经时间卷积编码后，复制加到两块token。训练以masked flow matching排除初帧和padding；先在人类视频预训练，再按每epoch人/机器人1:1混合后训练，保留人类交互先验。

![原文图2：几何动作接口与空间对齐](assets/method.png)

图2，PDF第4页，v1，[原始PDF](https://arxiv.org/pdf/2612.01411v1)。裁剪坐标从左上角计、单位point：`[54,70,558,365]`；2026-12-08抓取，已目视核查。PDF SHA256：`3c9faa1ee1eb50d87d062b9f1ca3090f065ac9a01eb9d664766dc72361388c96`。

## 实验与证据

主实验初始化Cosmos3-Edge，人类预训练20,000步，后训练10,000步，帧大小512×384、15 FPS、最多61帧。EgoDex官方测试集随机100段视频上，表2中手部MPJPE从InterDyn的35.59 mm降至17.37 mm，MR从46.50%降至12.56%。两项均来自HaMeR重建：MPJPE在腕部对齐并成功匹配的手实例上计算；MR还将检测失败和MPJPE不低于30 mm视为未成功，不能当作纯粹“手消失率”。

更有解释价值的是表3：同一Wan2.2-5B、EgoDex 16任务子集、8,000步、相同60段评估，数值cross-attention为37.19 mm，视觉channel concat为23.05 mm，空间拼接为20.55 mm。VACE的部分几何和DINO指标更好，因此不能概括成所有指标最优。“0.00M新增参数”仅指该条件注入机制，不等于模型不训练、相机模块免费或attention不增加计算。

对未见机器人/场景的VITRA-TeleData，60段测试视频上，零样本PSNR19.08 dB；以约33分钟视频、10%训练数据适配300步后21.67 dB。该结果是视频预测适配，不是机器人执行成功率。Human-to-Dex还依赖动作重定向、IK、允许局部移动的臂基座，以及去人/补图和深度遮挡合成；生成可视化不能直接证明接触力学可执行。

## 局限、开放状态与研究联系

作者明确保留闭环策略评估为未来工作，固定预测时域、物体变形与身份漂移仍存在。代码和权重页面按钮尚为Coming soon；本次仅核查页面状态，未检查实现。中文版alphaXiv未取得，未保存第三方概述正文。

本项目推断：适合借鉴的是动作与图像共享几何坐标、跨模态位置对齐，以及后训练保留人类replay；还需测试几何预测改善是否真的改变候选动作排序。可先固定模型、相机和候选轨迹，比较数值条件与渲染条件对接触成败排序的准确度，再尝试闭环规划，避免只凭PSNR选择世界模型。

![本项目自写摘要卡片](assets/abstract-summary.png)

![本项目自写阅读卡片](assets/reading-card.png)

[2026-12-08日报](../../reports/2026/12/08.md) · [论文目录](../README.md)
