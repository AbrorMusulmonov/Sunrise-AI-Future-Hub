# Application prototypes

[← Project home](../README.md)

**Availability:** the [manuscript](../SUNRISE_ARTICLE.docx) describes prototypes and early feedback. Executable implementations and testing logs are not included in this repository.

## Research Paper Insight App

**Need:** help industry users decide whether research findings apply to their own problems.

The manuscript's “Research Paper Insight App” section describes paper intake, relevance assessment, insight extraction, validation, personalized recommendations, and practical application. “Findings from User Testing” reports concerns about missing context and transparency, followed by revisions to summaries and context clarification.

### Proposed workflow for a future implementation

```mermaid
flowchart LR
    P["Paper and source metadata"] --> X["Extract findings with source locations"]
    X --> C["Assess relevance to the user's problem"]
    C --> H{"Human review"}
    H -->|"Supported and relevant"| I["Insight with limits and next steps"]
    H -->|"Insufficient evidence"| U["Revise or mark unsupported"]
    U --> X
    I --> R["Recommend to a matching user need"]
```

Explicit human review and source-location requirements are repository proposals. This diagram does not describe released software.

An insight record should contain:

- Paper identifier, title, and source location.
- The finding and its supporting evidence.
- The industry question and why the finding may apply.
- Assumptions, limitations, and reasons it may not transfer.
- A proposed next step, review status, and reviewer identifier.

Before building a demo, agree on a shareable paper set and a manual review baseline. Evaluate factual support, context, usefulness, and transparency with the [draft rubric](../evaluation/README.md).

## Reverse Recruitment App

**Need:** help companies discover students and researchers with relevant AI skills and project experience.

The manuscript's “Reverse Recruitment App” section describes recruiter-led discovery and a dashboard with screening criteria. “Findings from User Testing” reports first-use navigation problems and requests for more filters. It supplies no reproducible measurements of hiring speed or matching quality.

### Proposed user flow

```mermaid
flowchart LR
    C["Candidate chooses what to share"] --> P["Skills and project profile"]
    N["Recruiter defines project needs"] --> M["Search and explain suggested matches"]
    P --> M
    M --> R["Recruiter reviews evidence"]
    R --> I["Invitation"]
    I --> D["Candidate decides whether to respond"]
```

Candidate sharing controls and explanations are proposed requirements.

Initial evaluation tasks should ask users to create a profile, find a candidate for a stated need, explain the match, and respond to an invitation. Record completion, navigation failures, missing filters, and unsupported recommendations. Use synthetic profiles until a participant study is ready.

## Release criteria

Before either application is marked runnable, add setup steps, versioned source, sample inputs and outputs, known limitations, and repeatable evaluation instructions. Track this in the [roadmap](../ROADMAP.md).
