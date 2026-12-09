# Strategic Planner AI

An AI-assisted planning workspace built around Notion and ChatGPT. It guides a user through defining an objective, translating it into an actionable plan, adapting that plan to a routine, anticipating obstacles, and reviewing progress.

> **Project status:** the five HAB skills have completed functional scenario tests. A separate, clearly labeled Notion demonstration dataset has been created for the DIO educational project. The current dataset is hypothetical; its records do not represent a real workshop or real-world execution.

## Purpose

Strategic Planner AI is designed to help users move from an initial intention to a structured, reviewable plan while preserving user-defined goals, constraints, and approval decisions.

## The five planning skills

1. **HAB-01 — Clarify and record the objective:** establish the objective, motivation, deadline, success criteria, assumptions, and open questions.
2. **HAB-02 — Turn the objective into an action plan:** decompose the objective into activities, dependencies, priorities, deliverables, and completion criteria.
3. **HAB-03 — Adapt the plan to a routine:** distribute work across available time while distinguishing effort, capacity, and calendar duration.
4. **HAB-04 — Anticipate obstacles and define alternatives:** identify risks, impacts, warning signs, preventive measures, contingencies, and decision gates.
5. **HAB-05 — Review progress:** compare planned and reported work, calculate progress indicators, identify variances, and propose corrective actions.

## Notion workspace architecture

The workspace uses five complementary data areas:

| Area | Responsibility |
| --- | --- |
| Objectives | Goals, motivations, deadlines, constraints, and success criteria |
| Action Plan | Tasks, priorities, dependencies, deliverables, and status |
| Routine | Work sessions, time allocation, and capacity |
| Obstacles | Risks, impacts, prevention, alternatives, and ownership |
| Tracking | Periodic reviews, planned versus actual effort, progress, and corrective actions |

The intended operating cycle is:

`Objective → Action Plan → Routine → Risk Review → Progress Review`

## Demonstration case

The DIO demonstration dataset is separate from the audiovisual automation project and uses the logical identifier **DEMO-OBJ-01**.

- **Case:** organize a hypothetical, free, online introductory Excel workshop.
- **Planning start:** 8 December 2026.
- **Recorded deadline:** 8 March 2027.
- **Capacity assumption:** up to 4 hours per week.
- **Budget assumption:** zero; no subscriptions, purchases, or paid services are authorized.
- **Action plan:** 8 linked tasks with a total estimated effort of 16.5 hours.
- **Progress snapshot:** 1 of 8 tasks marked complete (12.5%), 1 in progress, and 6 not started in the demonstration record.
- **Real execution:** no real-world hours have been reported. The objective record's actual-hours field is blank; the completed review contains 1.5 simulated hours, explicitly labeled as demonstration data.

All case data is hypothetical and educational. The workshop has not been represented as a real event. The date is a planning deadline, not evidence that the workshop is scheduled or will occur. See [the demonstration case study](docs/demo-case-study.md).

## Evaluator access

The DIO demonstration is organized on two dedicated Notion pages:

- [DIO | Área de avaliação — Strategic Planner AI](https://scented-beauty-6ec.notion.site/DIO-rea-de-avalia-o-Strategic-Planner-AI-43162ee4140c81288584eb9b8b4fd291)
- [Habilidades de IA — skills library](https://scented-beauty-6ec.notion.site/Habilidades-de-IA-43062ee4140c80fe9220c4993996e516)

The user confirmed that both custom-domain Notion parent-page URLs open in a private/incognito browser window while logged out. Anonymous access to both parent pages is user-verified. HAB-01 has additionally been opened successfully in the logged-out browser, as shown in the user's screenshot. HAB-02 through HAB-05 and the five independent DEMO database views still require individual anonymous-session verification. Do not publish the main Strategic Planner AI parent page; its original databases also hold audiovisual automation records. See [the Notion integration audit](docs/notion-audit.md).

## Functional validation

The five HAB skills completed functional scenario tests. The tests covered objective definition, action-plan construction, routine allocation, risk analysis, and progress review.

The approvals establish that the skill workflows were reviewed in hypothetical scenarios. They do **not** establish that every formula, rollup, relation, or end-to-end integration behavior has been exhaustively validated. See [validation and current limitations](docs/validation.md) and the [Notion integration audit](docs/notion-audit.md).

## Operating principles

- Do not invent missing facts, execution results, or confirmations.
- Distinguish planned work from work reported as completed.
- Distinguish effort (work hours), capacity (available hours), and calendar duration.
- Do not treat registrations or expressions of interest as attendance.
- Keep hypothetical exercises clearly labeled as simulations.
- Preserve constraints such as budget and weekly capacity.
- Present material changes and decision gates for user approval.
- Do not modify Notion records without the required authorization.

## Technology

- **Notion** — structured workspace and databases.
- **ChatGPT** — conversational reasoning and the five planning skills.
- **GitHub** — project documentation and version history.
- **Markdown** — portable project documentation.

## Repository structure

```text
strategic-planner-ai/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── demo-case-study.md
│   ├── functional-test-evidence.md
│   ├── notion-audit.md
│   ├── skills.md
│   └── validation.md
└── evidence/
    └── functional-tests/
        ├── CT-01/  (4 screenshots)
        ├── CT-02/  (4 screenshots)
        ├── CT-03/  (3 screenshots)
        ├── CT-04/  (9 screenshots)
        ├── CT-05/  (15 screenshots)
        ├── CT-06/  (6 screenshots)
        ├── README.md
        └── Strategic_Planner_AI_Relatorio_Consolidado_Testes_Funcionais_v1.0.pdf
```

The repository contains 41 original screenshots across the six CT folders and the consolidated source PDF. See the [evidence directory](evidence/functional-tests/README.md), [CT report](docs/functional-test-evidence.md), and [original PDF report](evidence/functional-tests/Strategic_Planner_AI_Relatorio_Consolidado_Testes_Funcionais_v1.0.pdf).

## Documentation and test evidence

- [Consolidated functional test report — CT-01 to CT-06](docs/functional-test-evidence.md)
- [Original consolidated PDF report](evidence/functional-tests/Strategic_Planner_AI_Relatorio_Consolidado_Testes_Funcionais_v1.0.pdf)
- [CT-01 — Hour propagation (4 screenshots)](evidence/functional-tests/CT-01/)
- [CT-02 — Status updates (4 screenshots)](evidence/functional-tests/CT-02/)
- [CT-03 — Positive performance (3 screenshots)](evidence/functional-tests/CT-03/)
- [CT-04 — Hour overrun (9 screenshots)](evidence/functional-tests/CT-04/)
- [CT-05 — Deadline conditions (15 screenshots)](evidence/functional-tests/CT-05/)
- [CT-06 — Restored-state verification (6 screenshots)](evidence/functional-tests/CT-06/)

- [Architecture](docs/architecture.md)
- [Demonstration case study](docs/demo-case-study.md)
- [Five planning skills](docs/skills.md)
- [Notion integration audit](docs/notion-audit.md)
- [Validation and current limitations](docs/validation.md)

## Privacy and scope

This repository documents only the Strategic Planner AI demonstration. It does not provide access to the private Notion workspace. No private workspace credentials, personal records, or audiovisual automation project files belong here. Screenshots should be reviewed and redacted before publication.

## License

No open-source license has been applied yet. Unless a license is added, standard copyright restrictions apply.
