[← Overview](../README.en.md)　 /　 01　 /　 [中文](concordflow.md)

# ConcordFlow

**Condition-Aware Coordinate Preconditioning for Structured-Source Flow Matching**  
AAAI 2027 · Accepted · First author · Text-to-image generation

**[Read the full paper · PDF, 8 pages](../papers/ConcordFlow.pdf)**　 ·　 [Download PDF](https://github.com/KIRITO200212/research-portfolio/raw/main/papers/ConcordFlow.pdf)

FlowTok starts from a representation of the caption. As generation moves toward the image, the contribution of that starting point shrinks. Can the model make better use of the caption while keeping the velocity backbone intact?

## Changing coordinates

We use a lightweight network to predict endpoint shifts from text features. The shifts define a moving coordinate system. One physical state now has two coordinate representations, and the motion of the coordinates affects the measured velocity.

![Both branches query the same state in their respective coordinates. Their velocities are aligned before guidance.](../assets/alignment.svg)

The conditional branch reads the shifted state while the other reads the native state. We subtract the coordinate velocity from the conditional output before combining the branches. The number of backbone calls per step stays the same.

<details>
<summary><strong>Work through a one-dimensional example</strong></summary>

Imagine an object traveling at 3 units per second. Add a position offset that increases by 2 units per second. The shifted coordinate now changes at 5 units per second. Subtracting the offset velocity recovers the original 3.

Suppose the other branch predicts 1 and the guidance weight is 2. The corrected combination is `1 + 2 × (3 − 1) = 5`. Using the uncorrected value gives `1 + 2 × (5 − 1) = 9`. The guidance rule has amplified the coordinate motion too.

The numbers are illustrative.

</details>

## Two controlled comparisons

**What changes at a fixed training budget?** On COCO, both methods use the FlowTok-B backbone, 400K training updates and 50 sampling steps without extra guidance.

| Method | FID-30K ↓ | CLIPScore ↑ |
| --- | ---: | ---: |
| FlowTok-B | 22.39 | 0.4520 |
| **ConcordFlow** | **18.68** | **0.4892** |

FID-30K fell by **16.6%** relative to the baseline, alongside a higher image–text similarity score.

**What changes if we alter only the inference rule?** In a separate test, we held the model weights and guidance strength fixed. Aligning the two branches reduced FID-30K from **16.25 to 13.82**. This comparison isolates alignment at inference under a different setup from the table above.

## Paper

Yihe Chi, Quanquan Li, Hongzhen Zhang, Yuxiang Huang, Xidong Xi, Zhaowei Song, Guitao Cao. [ConcordFlow: Condition-Aware Coordinate Preconditioning for Structured-Source Flow Matching](../papers/ConcordFlow.pdf). AAAI 2027.

---

[← Overview](../README.en.md)　 ·　 [Next · Hip measurement →](hip-measurement.en.md)
