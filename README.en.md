# Generative models and intelligent systems

[中文](README.md) · **English**　 /　 [Generation](projects/concordflow.en.md) · [Medical imaging](projects/hip-measurement.en.md) · [Document QA](projects/knowledge-assistant.en.md)

I study how text can continue to guide image generation when the model reads the prompt only through an evolving state. In two applied projects, I also designed ways to trace a model’s output back to the image landmarks or document pages that support it.

[![01 · ConcordFlow, AAAI 2027, first author](assets/cover-01.svg)](projects/concordflow.en.md)

**[ConcordFlow · Text-to-image flow matching](projects/concordflow.en.md)**

I used text features to shift both endpoints of the generation path and aligned the two branches before guidance. With the same FlowTok-B backbone and training budget, guidance-free FID-30K on COCO fell from **22.39 to 18.68**.

**[Full paper · PDF](papers/ConcordFlow.pdf)**　 ·　 [Method and controlled comparisons →](projects/concordflow.en.md)

[![02 · Hip measurement, project lead](assets/cover-02.svg)](projects/hip-measurement.en.md)

**[Hip measurements on pelvic radiographs](projects/hip-measurement.en.md)**

A change in the measured angle can come from either the femoral head center or the acetabular rim. I led the integration of segmentation, landmark detection and geometry into a report that lets reviewers inspect both points.

[Compare two localization errors using synthetic coordinates →](projects/hip-measurement.en.md)

[![03 · Enterprise document QA, project lead](assets/cover-03.svg)](projects/knowledge-assistant.en.md)

**[Knowledge assistant for engineering documents](projects/knowledge-assistant.en.md)**

One table lists 0.80 mA and another lists 600 µA. Do the figures describe the same test? I led the design of a retrieval system that connects each value to its model number, test conditions and source page.

[Follow a comparison back to two source pages →](projects/knowledge-assistant.en.md)

---

<sub>One first-author study and two applied projects I led. The applied examples use synthetic coordinates and fictional specifications. All three project notes are readable directly on GitHub.</sub>
