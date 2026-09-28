# Proposed evaluation protocol

[← Project home](../README.md)

**Status:** draft materials for future studies. These are new repository proposals, not validated instruments or results from the manuscript.

## Before collecting scores

1. Choose one research question and one artifact version.
2. Define the task, participant roles, inputs, and successful completion.
3. Agree on applicable criteria and examples of each score before evaluation.
4. Record AI model/version, settings, prompts, and human corrections when AI is used.
5. For comparative claims, define a baseline and comparable tasks before collecting observations.

Use the [blank CSV template](review-template.csv) for one row per artifact, task, evaluator, and criterion. Keep evidence with each score.

## Shared rating scale

| Score | Meaning |
| --- | --- |
| 0 | Assessed; requirement not met |
| 1 | Partly met; major gaps prevent reliable use |
| 2 | Mostly met; specific corrections needed |
| 3 | Met for the stated task, with supporting evidence |
| NA | Not assessed or not applicable; explain why |

Missing evidence is not automatically zero. Use `NA` when the criterion cannot be assessed. Explain why each score applies to this task.

## Criteria

| ID | Artifact | Criterion | Evidence to inspect |
| --- | --- | --- | --- |
| P1 | Pantheon | Role clarity | Human owner and decision responsibility for each activity |
| P2 | Pantheon | Component boundaries | How participants distinguish the five components |
| P3 | Pantheon | Coverage | Stakeholder requirements mapped to components; explicit gaps |
| P4 | Pantheon | Actionability | Concrete next steps, resources, and review points |
| I1 | Paper insights | Factual support | Claims traceable to the paper; unsupported claims identified |
| I2 | Paper insights | Contextual depth | Methods, assumptions, and limits needed to judge applicability |
| I3 | Paper insights | Usefulness | Justified next step for the specified industry problem |
| I4 | Paper insights | Transparency | Source findings, generated interpretation, and review distinguished |
| R1 | Recruitment | Task usability | Observed completion of profile, search, and invitation tasks |
| R2 | Recruitment | Match relevance | Skills/project evidence linked to recruiter need |
| R3 | Recruitment | Explanation and control | Users understand recommendations and can adjust filters or sharing |
| J1 | Innovation Jam | Problem framing | Shared problem statement with evidence and assumptions |
| J2 | Innovation Jam | Feasibility | Demonstrable solution within constraints |
| J3 | Innovation Jam | AI role clarity | Logged AI contributions, human review, corrections, and decisions |

## Recording and interpretation

The CSV records run ID, UTC observation time, artifact/version, task, evaluator, criterion, score, evidence reference, rationale, and follow-up. Use pseudonymous evaluator IDs in shared records. Quote CSV fields containing commas or line breaks.

Where possible, use at least two evaluators who first score independently. Preserve original scores, discuss disagreements, and record any agreed interpretation separately. Report participant counts, completed tasks, missing ratings, and score distributions by criterion.

Do not merge different artifact types into a single project score. Do not treat `NA` as zero or include it in numerical summaries. These ordinal ratings do not establish effectiveness by themselves; retain task observations and limitations.

## Minimum evaluation report

- Research question, artifact revision, procedure, and baseline if used.
- Participant/evaluator counts, roles, recruitment, and missing observations.
- Inputs, outputs, criterion-level results, disagreements, and failure cases.
- Access limits, interpretation, and changes proposed after review.

No completed review records or study results are included in this release.
