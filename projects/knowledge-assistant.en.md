[← Overview](../README.en.md)　 /　 03　 /　 [中文](knowledge-assistant.md)

# Knowledge assistant for engineering documents

**Project lead** · Scanned documents · Retrieval-augmented generation · Source attribution

An engineer comparing components may need values from several pages. Two part numbers may differ by a single letter, and a typical value may sit next to a maximum. I led the integration of parsing, retrieval, dialogue and PDF preview so that engineers can check each claim against its source.

## Which model draws less standby current?

> Compare the typical standby current of MX-12 and MX-12L at 25 °C. Can you also compare their maximum values?

The diagram uses fictional components, values and pages to illustrate how the answer links to supporting rows.

![A fictional example shows 0.80 mA for MX-12 and 600 µA for MX-12L. The latter is 25% lower. No maximum is given on the second page.](../assets/evidence.svg)

**Typical current can be compared.** Page 7 gives 0.80 mA. The 600 µA on page 8 converts to 0.60 mA. Both rows refer to standby operation at 25 °C, so MX-12L has 25% lower typical standby current.

**The maximum is unresolved.** Page 7 lists a maximum of 1.2 mA for MX-12. Page 8 gives no maximum for MX-12L. These pages cannot establish which model has the lower upper bound.

<details>
<summary><strong>Check the part numbers, units and column headings</strong></summary>

| Illustrative source | Model | Condition | Typical | Maximum |
| --- | --- | --- | ---: | ---: |
| Demo.pdf · p. 7 | MX-12 | Standby, 25 °C | 0.80 mA | 1.2 mA |
| Demo.pdf · p. 8 | MX-12L | Standby, 25 °C | 600 µA | Unspecified |

The cited rows retain the original units. The comparison converts them to a common unit and computes `(0.80 − 0.60) / 0.80 = 25%`. The missing value calls for another source. A neighboring part number cannot supply it.

</details>

## How I connected answers to source pages

1. **Preserve page and table context.** I built the knowledge base on WeKnora and used Docling and RapidOCR for technical documents and scanned pages. Evidence retains the page and table region it came from.
2. **Distinguish similar components.** Exact part-number matching complements vector retrieval and reranking. One answer can draw on several pages while preserving the origin of each citation.
3. **Let the reader inspect the evidence.** The chat interface supports follow-up questions. A task assistant organizes longer comparisons. Source links open a PDF preview at the physical page when that information is available. Unverified page numbers are marked as such.

## What did the citation check establish?

We checked each citation against its source, looking for references that merged multiple pages or pointed to generated summaries.

This check covers citation structure. Assessing the answers also requires checking OCR characters, column assignments and whether the source supports each claim. A citation can open the right page and still point the reader to an answer that confuses a typical value with a maximum.

---

[← Hip measurement](hip-measurement.en.md)　 ·　 [Overview](../README.en.md)　 ·　 [ConcordFlow →](concordflow.en.md)
