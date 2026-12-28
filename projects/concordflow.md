[← 项目总览](../README.md)　 /　 01　 /　 [English](concordflow.en.md)

# ConcordFlow

**Condition-Aware Coordinate Preconditioning for Structured-Source Flow Matching**  
AAAI 2027 已录用 · 第一作者 · 文本生成图像

**[阅读论文原文 · PDF，8 页](../papers/ConcordFlow.pdf)**　 ·　 [下载 PDF](https://github.com/KIRITO200212/research-portfolio/raw/main/papers/ConcordFlow.pdf)

FlowTok 从文本表征出发生成图像。生成越接近终点，文本起点在中间状态中的权重就越小。如何让模型更充分地利用文本条件，同时保留原有的速度网络？

## 从坐标入手

我们让轻量网络根据文本特征预测生成路径两端的偏移。由此得到随时间变化的坐标系。这样做保留了原有主干，但也带来一个推理问题。同一个状态在两条引导分支里有不同的坐标，坐标本身的移动也会影响速度读数。

![两条分支在各自的坐标中查询同一个状态，将输出速度对齐后再组合。](../assets/alignment.svg)

条件分支读取偏移后的状态，另一条分支使用原始状态。我们先从条件分支的输出中扣除坐标移动速度，再把两条速度放在同一个坐标系中组合。每步的主干调用次数保持不变。

<details>
<summary><strong>用一个一维例子看懂速度校正</strong></summary>

假设物体沿直线每秒前进 3 个单位。给它的位置加上一个每秒增加 2 个单位的偏移后，新坐标里的读数每秒增加 5 个单位。减去偏移速度，才得到原来的 3。

假设另一条分支给出的速度为 1，引导权重为 2。按图中的公式，使用校正后的读数得到 `1 + 2 × (3 − 1) = 5`。直接使用 5 会得到 `1 + 2 × (5 − 1) = 9`，把坐标移动的影响也放大了。

这些数字仅用于说明换算过程。

</details>

## 两组对照分别回答什么问题？

**相同训练预算下，生成质量如何变化？** 在 COCO 文生图任务上，两种方法使用相同的 FlowTok-B 主干，均训练 40 万步、采样 50 步，不使用额外引导。

| 方法 | FID-30K ↓ | CLIPScore ↑ |
| --- | ---: | ---: |
| FlowTok-B | 22.39 | 0.4520 |
| **ConcordFlow** | **18.68** | **0.4892** |

FID-30K 相对下降 **16.6%**，图文匹配得分也有所提升。

**只改变推理规则，结果还会变化吗？** 在另一组对照中，固定同一份模型权重和引导强度，只改变两条分支的对齐方式。FID-30K 从 **16.25 降至 13.82**。这组实验单独检验推理时的坐标对齐，和上表的训练对照采用不同设置。

## 论文信息

Yihe Chi, Quanquan Li, Hongzhen Zhang, Yuxiang Huang, Xidong Xi, Zhaowei Song, Guitao Cao. [ConcordFlow: Condition-Aware Coordinate Preconditioning for Structured-Source Flow Matching](../papers/ConcordFlow.pdf). AAAI 2027.

---

[← 项目总览](../README.md)　 ·　 [下一项 · 髋关节影像辅助测量 →](hip-measurement.md)
