# SUNRISE AI Future Hub

### Bridging academia and industry with artificial intelligence

Research documentation for an AI-supported approach to academia–industry collaboration, developed through Design Thinking. The project explores how to connect research, practical needs, talent, and shared resources.

**Status:** research documentation · conceptual framework · prototypes described in the manuscript

[Research paper](#research-paper) · [Research overview](docs/research-overview.md) · [Publication context](docs/publication-context.md) · [Roadmap](ROADMAP.md)

## Research paper

[![Manuscript available](https://img.shields.io/badge/Manuscript-Available-2563eb)](SUNRISE_ARTICLE.docx)
[![Citation metadata provisional](https://img.shields.io/badge/Citation-Provisional-64748b)](CITATION.md)

> **Bridging the Gap in Academia-Industry Collaborations with Artificial Intelligence**
>
> A study of AI-supported academia–industry collaboration through Design Thinking, the Pantheon Model, and two application prototypes.
>
> [**Read the manuscript (DOCX)**](SUNRISE_ARTICLE.docx) · [**How to cite**](CITATION.md) · [**BibTeX**](references.bib)

| Publication information | Current record |
| --- | --- |
| Manuscript | Project report; cover submission date: 20 June 2025 |
| Related proceedings | [Information Systems and Design — ICID 2025](https://link.springer.com/book/9783032354655), Springer CCIS 2993 |
| Proceedings schedule | eBook: 29 September 2026; softcover: 28 October 2026, as listed by the publisher on 28 September 2026 |
| Paper publication record | Chapter link, DOI, and complete author list awaiting verification |

The proceedings dates refer to the book. The manuscript's inclusion in that volume remains to be confirmed. [Publication sources and status](docs/publication-context.md).

## Research at a glance

The manuscript, *Bridging the Gap in Academia-Industry Collaborations with Artificial Intelligence*, describes the first phase of the SUNRISE AI Future Hub joint research initiative. It identifies the University of Münster, Inha University in Tashkent, and AI Future Hub as participants and gives the project period as October 2024–October 2025. These details describe the manuscript's historical context.

The guiding question is how AI can support structured collaboration while addressing research alignment, access to data, and talent development.

```mermaid
flowchart LR
    A["Academia: research and learning"] --> C["Shared collaboration needs"]
    B["Industry: problems and practical expertise"] --> C
    C --> D["Design Thinking"]
    D --> P["Pantheon Model"]
    D --> I["Research Paper Insight App"]
    D --> R["Reverse Recruitment App"]
    P --> E["Proposed evaluation and AI Innovation Jam"]
    I --> E
    R --> E
    E -. "Feedback and refinement" .-> C
```

This diagram is a repository summary of the manuscript, not an original study figure.

## Explore the research

| Component | Purpose | Available here |
| --- | --- | --- |
| [Pantheon Model](docs/pantheon-model.md) | Structure collaboration through Network, Resources, Dual-T, Value, and Positive Impact | Concept explanation, diagram, open questions |
| [Research Paper Insight App](docs/prototypes.md#research-paper-insight-app) | Translate papers into useful, contextualized insights | Manuscript summary and proposed workflow |
| [Reverse Recruitment App](docs/prototypes.md#reverse-recruitment-app) | Help companies discover relevant AI talent | Concept, user flow, reported feedback |
| [AI Innovation Jam](docs/innovation-jam.md) | Explore AI's role in a mixed academic and industry team | Proposed two-day facilitation plan |
| [Evaluation](evaluation/README.md) | Make future assessments traceable and repeatable | Draft rubric and blank review template |

## What can be verified today?

- The [original DOCX manuscript](SUNRISE_ARTICLE.docx) is available.
- The manuscript describes surveys, four expert interviews, and early feedback on the two applications.
- Public prototype source code, participant-level data, testing logs, and reproducible performance results are **not included**.
- The Pantheon Model needs further empirical evaluation; the Innovation Jam is a proposal.
- The evaluation rubric and facilitation details added here are **proposed repository materials**, not results of the original study.

See the [evidence register](docs/evidence-register.md) for source sections and limits.

## Reading paths

- **Researchers:** [overview and methodology](docs/research-overview.md) → [model](docs/pantheon-model.md) → [evidence](docs/evidence-register.md) → [evaluation](evaluation/README.md).
- **Industry collaborators:** [application concepts](docs/prototypes.md) → [Innovation Jam plan](docs/innovation-jam.md).
- **Contributors:** [roadmap](ROADMAP.md) → [contribution guide](CONTRIBUTING.md).

## Repository layout

```text
.
├── README.md
├── SUNRISE_ARTICLE.docx       Original research manuscript
├── CITATION.md               Citation guidance and metadata gaps
├── references.bib            Provisional manuscript reference
├── ROADMAP.md                Deliverables and completion criteria
├── CONTRIBUTING.md           Contribution guide
├── docs/                     Research, model, prototypes, publication context
└── evaluation/               Proposed rubric and blank review template
```

No installation is needed. Read Markdown on GitHub; download the DOCX to view its original figures and formatting.

## Citation, reuse, and contact

Use the [citation guide](CITATION.md) when referring to the manuscript or repository. A complete manuscript author list has not yet been verified.

The repository has no finalized license. This update does not assign a new license to the manuscript or other research materials; reuse terms remain to be clarified by the rights holders.

For questions or collaboration proposals, [open an issue](https://github.com/AbrorMusulmonov/sunrise-ai-academia-industry-collaboration/issues).
