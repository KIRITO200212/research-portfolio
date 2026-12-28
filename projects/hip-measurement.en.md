[← Overview](../README.en.md)　 /　 02　 /　 [中文](hip-measurement.md)

# Hip measurements on pelvic radiographs

**Project lead** · Medical image segmentation · Landmark detection · Geometry

I led the development of a system that automates landmark placement, line drawing and measurement on adult anteroposterior pelvic radiographs. It reports bilateral center-edge (CE) angles, acetabular inclination and femoral head shape descriptors. Reviewers can inspect the contours, points and lines behind the measurements.

## Two readings of 30.96°. Which point moved?

I ran the project’s measurement functions on three sets of synthetic coordinates. The middle panel moves only the acetabular rim A ten pixels left. The last panel moves only the femoral head center C ten pixels right. Dashed lines mark the reference directions and small open circles mark the original positions.

![The reference CE angle is 26.57 degrees. Moving either A or C produces 30.96 degrees. Only the shift in A changes inclination from 20.92 to 19.86 degrees.](../assets/landmarks.svg)

Both changes increase the horizontal distance between A and C from 50 to 60 pixels while keeping the vertical distance at 100 pixels. This gives the same CE angle. Inclination depends on A and the teardrop reference T. **Moving A changes both readings. Moving C changes only the CE angle.** The overlay shows which landmark produced the difference.

<details>
<summary><strong>Check the coordinates and reproduce the calculation</strong></summary>

The image origin is at the upper left. The horizontal axis points right and the vertical axis points down. The teardrop landmarks are fixed at (290, 195) and (490, 195), giving a horizontal reference. Coordinates are in pixels. Only one side is shown.

| Change | Center C | Rim A | CE angle | Inclination |
| --- | --- | --- | ---: | ---: |
| Reference | (170, 230) | (120, 130) | 26.57° | 20.92° |
| Rim left | (170, 230) | (110, 130) | 30.96° | 19.86° |
| Center right | (180, 230) | (120, 130) | 30.96° | 20.92° |

For this geometry, the CE angles follow from `atan(50 / 100)` and `atan(60 / 100)`. Moving the rim increases the horizontal distance from T to A from 170 to 180 pixels. Inclination therefore changes from `atan(65 / 170)` to `atan(65 / 180)`. Convert to degrees and round to two decimal places.

</details>

## From image to report

| Area I led | Implementation | What a reviewer can check |
| --- | --- | --- |
| Image preparation | DICOM de-identification and cropping of the hip region | Does the crop contain the full region of interest? |
| Segmentation | U-Net masks for both femoral heads, with center estimation, circularity and ellipse fitting | Does the center follow the contour? |
| Landmark detection | ResNet-34 heatmaps for two teardrop points and two acetabular rims, with anatomical checks on left–right assignment | Are the points paired with the correct side? |
| Measurement and reporting | FastAPI pipeline, annotated overlays and downloadable HTML reports | Which points and lines produced each reading? |

## Evaluation scope

The Dice coefficient measures mask overlap. Evaluating landmark error and angle error requires separate reference annotations. The synthetic example tests geometry alone and contains no patient images. It provides no estimate of diagnostic performance.

---

[← ConcordFlow](concordflow.en.md)　 ·　 [Overview](../README.en.md)　 ·　 [Next · Knowledge assistant →](knowledge-assistant.en.md)
