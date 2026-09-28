# Pantheon Model

[← Project home](../README.md)

**Status:** conceptual framework described in the manuscript; further empirical testing required.

Source: [manuscript](../SUNRISE_ARTICLE.docx), “Pantheon Model,” “MECE Evaluation of the Pantheon Model,” and “Limitations of Pantheon Model.”

## Structure

The manuscript brings together five components. Dual-T describes broad collaboration capabilities and specialist depth. Value and Positive Impact form the Direction Model. Network and Resources support the collaboration.

```mermaid
flowchart TB
    AI["AI support across the collaboration"]
    subgraph P["Pantheon Model"]
        subgraph S["Collaboration support"]
            N["Network"]
            R["Resources"]
        end
        T["Dual-T: breadth, depth, and AI-supported teamwork"]
        subgraph D["Direction Model"]
            V["Value"]
            I["Positive Impact"]
        end
        N --> T
        R --> T
        T --> V
        T --> I
    end
    AI -.-> N
    AI -.-> R
    AI -.-> T
    AI -.-> V
    AI -.-> I
```

This is an explanatory redraw. Arrows indicate conceptual relationships, not measured causal effects or a software architecture. See the DOCX for original Figures 3.3–3.5.

| Component | Interpretation from the manuscript | Proposed practical record |
| --- | --- | --- |
| Network | Connections among academic and industrial participants | Stakeholder map, relationship owner, communication plan |
| Resources | Support such as funding and access to practical challenges | Resource inventory, access conditions, responsible people |
| Dual-T | Complementary breadth and depth, supported by AI | Team capability map and human/AI responsibilities |
| Value | Economic and applied usefulness | Intended beneficiary, decision, measurable outcome |
| Positive Impact | Social significance and longer-term consequences | Expected benefits, possible harms, follow-up observations |

The practical records are proposed additions for testing the framework, not established instruments from the original study.

## A proposed workshop exercise

For one collaboration challenge, participants independently fill in the five records, then compare interpretations. Record disagreements, missing responsibilities, and decisions that cannot be assigned to a component. Revise the definitions and repeat with a different challenge.

## Limits that need testing

- **Abstraction:** the manuscript acknowledges that the model needs clearer guidance for real collaborations.
- **Roles:** responsibilities of academia and industry are clearer in Dual-T than in the model as a whole.
- **Overlap:** a network can also be a resource. The deliberate separation creates a boundary to examine.
- **Coverage:** mapping to one persona's requirements cannot establish coverage of all stakeholder needs.

The manuscript discusses MECE, conventionally “mutually exclusive and collectively exhaustive.” Treat this as a conceptual review of boundaries and coverage, not an empirical demonstration of improved collaboration. See the [evaluation rubric](../evaluation/README.md).
