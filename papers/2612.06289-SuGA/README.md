# 2612.06289 · SuGA

SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning

[arXiv v1](https://arxiv.org/abs/2612.06289v1) · [HTML](https://arxiv.org/html/2612.06289v1) · [作者项目页](https://yuliangguo.github.io/suga/) · [alphaXiv zh（未取得）](https://www.alphaxiv.org/zh/abs/2612.06289)

首发北京时间2026-12-04 02:55:48。本次从摘要候选升级为首次详细归档，未发现已核实新修订。实际阅读：选读原文HTML第3—5节、图2—3、表1—5及作者项目页；未完整阅读全文、未核查代码或复现。PDF下载内容缺少EOF，解析失败；使用官方HTML原图，未取得有效PDF SHA256、页码与裁剪坐标。alphaXiv zh工具不可访问（2026-12-07）。

## 问题与方法 · 本项目中文提炼

多任务更新的收益为何随动作去噪阶段和模型模块改变？SuGA将flow time划为8个分位区间，每2000步计算训练task–noise梯度与各任务固定验证集梯度，形成source task×target task×noise bin×module对齐张量。其前向控制器优化任务/噪声的联合采样分布，带KL正则及一阶预测验证损失的不退化约束；反向根据模块冲突缩放共享主干梯度，由task-routed LoRA保留特定任务容量。协同场景可仅用采样控制、不添加参数。

流程：多任务轨迹与固定验证划分→周期梯度探针→联合task–noise sampler和task×module gate→原flow目标更新→部署原策略与其任务适配分支。这里online指训练中的在线调节，不表示通过真机在线RL收集数据。

![原文图3：SuGA训练闭环](assets/method.png)

图3，官方arXiv HTML原图，版本v1，2026-12-07抓取；[图像来源](https://arxiv.org/html/2612.06289v1/figure3_adaptive_sampling.png)，原图SHA256：`4f2de0ead6a0e8e00012f97caf2d9648a40310ecf1c6967e00b594868fa2e847`。未裁剪，已目视核查；因PDF缺失，不虚构页码或有效PDF哈希。

## 实验与边界

ABC-Sim五任务、每任务100个固定种子world，π0.5+RTC下naive MT平均49.0%，SuGA58.0%，独立ST62.8%；“恢复65%差距”不是65%绝对成功率。RoboTwin 2.0五任务、每任务50 clean+500 randomized示范，XR-1只用采样控制器，无LoRA/门控，随机场景MT53.0%→SuGA65.8%。

ABC-Real YAM-Ultra三个任务各20次匹配试验，严格成功率π0.5+RTC为20.0%→55.0%，XR-1+RTC为55.0%→66.7%；严格成功与归一化进度是不同指标。π0.5仍低于ST65.0%，并非所有骨干都超越专家。作者报告5任务probe开销约1%—6%，成本随task×bin增加；“不退化”仅是局部一阶损失约束，不是有限训练或闭环表现保证。

## alphaXiv与开放状态

作者项目页和原文可访问，未核实到官方代码、权重或数据下载入口；不能把项目页当作实现已开源。中文AI Overview未取得，上述均为本项目原文提炼。

## 研究联系与下一步 · 本项目推断

与固定冻结VLM的后训练配方相比，SuGA建议先测模块冲突再决定共享范围；不能把特定灵巧操作任务的冻结结论外推所有任务。最小实验可选两个已能单独学习但合并退化的任务，按8个噪声bin分别测视觉/语言/动作梯度内积，对比固定均匀、task-only、task×noise采样、加模块gate四组，并联合记录逐任务闭环成功和验证损失，检验一阶代理是否可靠。

![自写中文摘要](assets/abstract-summary.png)

![自写阅读卡片](assets/reading-card.png)

[2026-12-07日报](../../reports/2026/12/07.md) · [论文目录](../README.md)
