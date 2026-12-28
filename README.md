# 生成模型与智能系统

**中文** · [English](README.en.md)　 /　 [文生图](projects/concordflow.md) · [医学影像](projects/hip-measurement.md) · [知识助手](projects/knowledge-assistant.md)

我研究如何让文本在图像生成过程中持续发挥作用。在两项合作项目中，我负责把模型的输出与原始影像、文档关联起来，方便使用者核对每一次测量和每一项结论。

[![01　ConcordFlow，AAAI 2027 录用，第一作者](assets/cover-01.svg)](projects/concordflow.md)

**[ConcordFlow · 条件感知的流匹配](projects/concordflow.md)**　·　AAAI 2027 已录用，第一作者

我用文本特征调整生成路径两端的坐标，并在推理时将两条分支的速度对齐。在 COCO 上，使用相同的 FlowTok-B 主干和训练预算，无额外引导时的 FID-30K 从 **22.39 降至 18.68**。

**[论文原文 · PDF](papers/ConcordFlow.pdf)**　 ·　 [查看方法与对照实验 →](projects/concordflow.md)

[![02　髋关节影像辅助测量，项目负责人](assets/cover-02.svg)](projects/hip-measurement.md)

**[髋关节影像辅助测量](projects/hip-measurement.md)**　·　项目负责人

同一个角度变化，可能来自股骨头中心偏移，也可能来自髋臼外缘偏移。我负责将分割、关键点定位和几何测量整合进一份可视化报告，让复核者能沿测量线找到影响结果的点。

[用三组合成坐标比较两种定位误差 →](projects/hip-measurement.md)

[![03　企业知识库检索与智能助手，项目负责人](assets/cover-03.svg)](projects/knowledge-assistant.md)

**[企业知识库检索与智能助手](projects/knowledge-assistant.md)**　·　项目负责人

两张规格表分别写着 0.80 mA 和 600 µA，比较前还要核对什么？我负责的知识助手将型号、测试条件、数值和原页关联起来，让工程师能逐项核对比较依据。

[查看跨页参数比对与原页引用 →](projects/knowledge-assistant.md)

---

<sub>本仓库展示一项第一作者研究和两项由我负责的合作项目。合作案例使用合成坐标与虚构规格，项目页可在 GitHub 内直接阅读。</sub>
