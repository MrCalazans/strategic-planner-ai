# Notion Integration Audit

**Audit snapshot:** 2026-12-09  
**Scope:** Strategic Planner AI parent page, separate DEMO-OBJ-01 dataset, linked tasks, routine sessions, obstacles, reviews, and evaluator-facing page.  
**Changes during this continuation:** created a dedicated evaluator page with five filtered linked database views; clarified the simulated status of DEMO-T01. Existing audiovisual records were not modified.

## Executive finding

The Strategic Planner AI workspace has five databases: Objetivos, Plano de ação, Rotina, Obstáculos, and Acompanhamento.

The active data sources contain two distinct workstreams:
1. The user's audiovisual automation project.
2. The separate DIO educational demonstration dataset, **DEMO-OBJ-01**.

The DIO dataset is now presented through a dedicated evaluator-facing page. Five linked database views were created and individually queried to verify that each returns only the demonstration records.

## Demonstration objective

| Field | Current recorded value |
| --- | --- |
| Logical ID | DEMO-OBJ-01 |
| Case | Hypothetical introductory Excel workshop for beginners |
| Planning start | 8 December 2026 |
| Recorded deadline | 8 March 2027 |
| Weekly capacity assumption | 4 hours |
| Budget assumption | Zero |
| Linked tasks | 8 |
| Estimated total effort | 16.5 hours |
| Actual hours recorded | 0 |
| Estimated remaining effort | 16.5 hours |
| Progress by task count | 12.5% |
| Completed task count | 1 |
| Pending task count | 7 |

The workshop's actual date remains undefined. The deadline is a planning boundary, not a confirmed event date. All resources, activities, hours, results, and commitments in this case are hypothetical.

## Demonstration action-plan snapshot

| Logical ID | Task | Estimated hours | Status |
| --- | --- | ---: | --- |
| DEMO-T01 | Define workshop content and structure | 1.50 | Concluded in the simulated scenario |
| DEMO-T02 | Define exercises and assessment criteria | 2.50 | Not started |
| DEMO-T03 | Verify free tools and access | 2.25 | In progress |
| DEMO-T04 | Prepare teaching materials | 3.00 | Not started |
| DEMO-T05 | Invite participants and verify access | 3.00 | Not started |
| DEMO-T06 | Test the operation | 1.50 | Not started |
| DEMO-T07 | Deliver the workshop | 2.00 | Not started |
| DEMO-T08 | Assess and document results | 0.75 | Not started |
| **Total** | | **16.50** | |

The objective view displays 1 completed task, 7 pending tasks, and 12.5% progress. DEMO-T01's status is explicitly described as a simulated completion for the educational workflow. Its related session DEMO-S01 remains Planned and not executed; actual hours have not been recorded. This clarifies the distinction between a simulated task state and real-world execution.

## Evaluator-facing page and filtered views

A dedicated page was created:

[DIO | Área de avaliação — Strategic Planner AI](https://app.notion.com/p/43162ee4140c81288584eb9b8b4fd291)

It contains five linked database views. Each view was queried after creation; the verified active-row counts are:

| View | Filter scope | Verified rows |
| --- | --- | ---: |
| 01 — Objetivo DEMO-OBJ-01 | Objective title contains DEMO-OBJ-01 | 1 |
| 02 — Plano de ação DEMO | Tasks related to DEMO-OBJ-01 | 8 |
| 03 — Rotina DEMO | Sessions related to the eight DEMO tasks | 11 |
| 04 — Obstáculos DEMO | Risks affecting the eight DEMO tasks | 8 |
| 05 — Acompanhamento DEMO | Review title contains DEMO-REV | 2 |

The filtered linked database blocks are separate instances on the evaluator page; each was fetched and confirmed to contain only its corresponding filtered view. This avoids placing the unfiltered parent database views on the evaluator page.

**Publication is not yet complete.** The Notion connector used for this audit does not expose a publish/share permission action. The user must publish the evaluator-facing page through Notion's Share → Publish interface and verify the resulting public URL. Do not publish the main Strategic Planner AI parent page: its five original databases also contain audiovisual automation records.

## Other data areas

- **Routine:** 11 sessions are linked to the eight demonstration tasks. Their statuses and hours remain hypothetical/planned unless individually evidenced.
- **Obstacles:** eight demonstration risks are linked to the relevant tasks. DEMO-R01 through DEMO-R07 are the original approved set; DEMO-R08 is a complementary preventive risk concerning accidental exposure of personal data.
- **Tracking:** DEMO-REV-01 is a completed simulated review; DEMO-REV-02 is a planned review. Neither is evidence of actual workshop execution.

The risk DEMO-R03 is aligned with the objective's target of eight participants. Likelihood remains undetermined where supporting evidence is absent.

## Relations, formulas, and limits

- The objective-to-task and task-to-objective relations were inspected for the eight demonstration tasks.
- Task records include relations to the 11 routine sessions and relevant obstacle records.
- The objective view displays 1 completed action, 7 pending actions, 16.5 estimated hours, 0 actual hours, 16.5 remaining hours, and 12.5% progress.
- The five evaluator-facing views were queried after creation and returned 1, 8, 11, 8, and 2 rows respectively.
- A complete formula-by-formula validation, exhaustive relation-direction test, and end-to-end automated integration test have not been established by this snapshot.

## Privacy and separation

- The demonstration records use the DEMO- prefix.
- The evaluator-facing page uses filtered linked views rather than embedding the unfiltered database views.
- The audiovisual automation project remains separate and its records were not modified.
- The evaluator-facing page is not yet published; no public accessibility is claimed.
- No credentials or real participant personal data should be published.

## Audit conclusion

**Separate demonstration dataset:** confirmed.  
**Eight objective-linked tasks:** confirmed.  
**Eleven linked routine sessions:** confirmed.  
**Eight linked risks:** confirmed.  
**Two demonstration review records:** confirmed.  
**Filtered evaluator views:** created and queried successfully.  
**Public Notion access:** pending manual publication and URL verification.  
**Full formula and end-to-end integration validation:** not yet claimed.  
**Audiovisual project separation:** preserved.
