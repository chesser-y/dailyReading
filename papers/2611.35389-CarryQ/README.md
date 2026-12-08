# 2611.35389 · CarryQ

CarryQ: Temporal Error Compensation for Robot Action Tokenization

[arXiv v1](https://arxiv.org/abs/2611.35389v1) · [HTML](https://arxiv.org/html/2611.35389v1) · [作者项目页](https://nebulis-lab.com/CarryQ/) · [官方仓库](https://github.com/NEBULIS-Lab/CarryQ) · [alphaXiv zh（未取得）](https://www.alphaxiv.org/zh/abs/2611.35389)

首发北京时间2026-11-26 09:20:06。本次从12-08摘要候选升级为首次详细归档，属于成功检索边界后的补漏，不是本日首发或新修订。实际阅读：HTML第4—5节；PDF第3—4、7—8、11、14页方法、真机、协议与代码声明回查；官方README、MIT许可证及固定提交的标量编码核心函数局部静态核查。未完整阅读20页全文、未运行代码或复现实验。alphaXiv zh不可访问，中文AI Overview未取得，下文为本项目原文提炼。

## 研究问题与方法

逐动作最近邻量化最小化单步误差，却可能将连续微小动作反复向同一方向舍入，积累命令偏差。CarryQ在原码本上选token：当前连续命令加前一步残差→量化并解码→将调整后命令与解码值之差裁剪到半格→送给下一动作；chunk/query开始清零，类别通道可旁路。只需维度大小的残差状态，不额外调用网络或传输残差。

误差累计的平方包括单步误差能量及跨时间内积。允许后一动作的误差抵消前一动作，可以在单步MSE更大时降低前缀/终点误差。但标量前缀界要求没有激活残差裁剪和范围饱和，并且针对编码坐标；不是接触轨迹、物理jerk或闭环稳定性保证。向量码本没有相同的标量半格残差界。

![原文图4：跨动作残差反馈](assets/method.png)

图4，PDF第3页，v1，[原始PDF](https://arxiv.org/pdf/2611.35389v1)。左上角point坐标`[315,68,562,285]`，2026-12-09裁剪。PDF SHA256：`ad27fad2aca076f338a979dff8d839e2cd3c6e2683bb4508e0f62faa4f40531e`。精确生成时间、图像哈希与视觉核查见metadata。

## 实验证据与限制

OpenVLA-OFT插接仿真使用Franka Panda、H=8、每次执行K=4、10 Hz；两任务每方法/比特各120次，8 bits/运动坐标的完整插入S2从37/240增至104/240，即15.42%→43.33%。策略、动作头、前处理、解码器与控制器匹配。这是固定低精度接口内的补偿，不是训练一个更强VLA。

真机为π0.5+PiPER充电器插接，外部和腕部RealSense D455，10 Hz、K=4，每配置50次。双方共享绝对关节目标差分和积分重建，夹爪旁路；4 bits的电气连接完成S2为3/50→18/50，6 bits为8/50→21/50，不能将S1对准与S2完成混用。连续源策略为9/50，仅是本任务对照，不能外推所有低精度接口优于连续控制。

广泛闭环收益不均匀：LIBERO Spatial为98.75%→100%，Pro/Plus的配对区间包含零；RoboTwin六设置×20次为25/120→40/120。六任务回放只纳入连续参考成功轨迹，12任务扩展则无该条件，分母不可混用。回放单步MSE上升40%、命令一阶差分MSE增大，不应将累计偏差改善描述为物理运动更平滑。缩短残差寿命也可能降低成功率。

## 开放资源与局部实现核查

2026-12-09确认公开[MIT仓库](https://github.com/NEBULIS-Lab/CarryQ)，固定提交`e91d7b45a3f4acf467638a465c91a9e4ba035956`。静态阅读[quantization.py](https://github.com/NEBULIS-Lab/CarryQ/blob/e91d7b45a3f4acf467638a465c91a9e4ba035956/src/carryq/quantization.py)中的midpoint/endpoint标量残差函数，确认动作加残差、按reset_interval清零、half-step裁剪、夹爪等passthrough通道清残差。API返回解码命令，不是token ID。仅核对该局部实现和README；未运行测试、未核查向量实现或完整评测。项目页工具返回无正文，仓库可读；权重、完整实验数据包的发布状态未核实。仓库创建/push时间不能替代首次代码公开日期，本期不声称新增代码发布。

## 研究联系 · 本项目推断

适合先在已有策略输出与控制器之间做固定精度、固定执行窗的补偿实验，同时记录每步MSE、最大前缀偏差和闭环成功。对自回归token策略，论文把CarryQ用于训练标签；推理时没有连续参考动作可以重新计算残差，不能直接把后处理规则套到任意生成token。

![本项目自写摘要卡片](assets/abstract-summary.png)

![本项目自写阅读卡片](assets/reading-card.png)

[2026-12-09日报](../../reports/2026/12/09.md) · [论文目录](../README.md)
