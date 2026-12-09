# Strategic Planner AI

An AI-assisted planning workspace built around Notion and ChatGPT. It guides a user through defining an objective, translating it into an actionable plan, adapting that plan to a routine, anticipating obstacles, and reviewing progress.

> **Project status:** documentation and integration audit in progress. The five HAB skills have completed functional scenario tests. Those tests included explicitly hypothetical educational scenarios; they do not by themselves establish that every Notion database relation, automation, or production workflow has been verified.

## Purpose

Strategic Planner AI is designed to help users move through a structured planning cycle while preserving user-defined goals, constraints, and approval decisions.

The workflow is organized into five skills:

1. **HAB-01 — Clarify and record the objective:** establish the objective, motivation, deadline, success criteria, assumptions, and open questions.
2. **HAB-02 — Turn the objective into an action plan:** decompose the objective into activities, dependencies, priorities, deliverables, and completion criteria.
3. **HAB-03 — Adapt the plan to a routine:** distribute work across available time while distinguishing effort, capacity, and calendar duration.
4. **HAB-04 — Anticipate obstacles and define alternatives:** identify risks, impacts, warning signs, preventive measures, contingencies, and decision gates.
5. **HAB-05 — Review progress:** compare planned and reported work, calculate progress indicators, identify variances, and propose corrective actions.

## Workspace architecture

The Notion workspace is organized around five complementary data areas:

| Area | Responsibility |
| --- | --- |
| Objectives | Goals, motivations, deadlines, constraints, and success criteria |
| Action Plan | Tasks, priorities, dependencies, deliverables, and status |
| Routine | Work sessions, time allocation, and capacity |
| Obstacles | Risks, impacts, prevention, alternatives, and ownership |
| Tracking | Periodic reviews, planned versus actual effort, progress, and corrective actions |

The intended operating cycle is:

`Objective → Action Plan → Routine → Risk Review → Progress Review`

A review may reveal that an earlier decision needs reconsideration. Changes to goals, deadlines, budgets, or commitments remain subject to the user's approval.

## Operating principles

- Do not invent missing facts, execution results, or confirmations.
- Distinguish planned work from work reported as completed.
- Distinguish effort (work hours), capacity (available hours), and calendar duration.
- Do not treat registrations or expressions of interest as attendance.
- Keep hypothetical exercises clearly labeled as simulations.
- Preserve constraints such as budget and weekly capacity.
- Present material changes and decision gates for user approval.
- Do not modify Notion records without the required authorization.

## Functional validation

The five HAB skills completed functional scenario tests in the project workflow. The tests covered objective definition, action-plan construction, routine allocation, risk analysis, and progress review.

Some validation scenarios were explicitly hypothetical and educational. For example, the community book-exchange fair and the introductory Excel workshop were simulated cases, not real events. Their figures must not be interpreted as actual execution data.

**Integration status:** a final audit of live Notion records, database properties, relations, formulas, and end-to-end behavior is still required. Skill-level scenario approval is not equivalent to a complete production integration test.

## Technology

- **Notion** — structured workspace and databases.
- **ChatGPT** — conversational reasoning and the five planning skills.
- **GitHub** — project documentation and version history.
- **Markdown** — portable project documentation.

## Repository structure

```text
strategic-planner-ai/
├── README.md
└── docs/
    ├── architecture.md
    ├── skills.md
    └── validation.md
```

## Documentation

- [Architecture](docs/architecture.md)
- [Five planning skills](docs/skills.md)
- [Validation and current limitations](docs/validation.md)
- [Read-only Notion integration audit](docs/notion-audit.md)

## Current limitations and next steps

- Complete the read-only audit of live Notion database properties and relations.
- Verify formulas, rollups, and status behavior against the actual workspace.
- Run an end-to-end integration test using clearly labeled test data.
- Capture and organize evidence required for the educational submission.
- Update this README when the integration audit confirms the implemented behavior.

## License

No open-source license has been applied yet. Unless a license is added, standard copyright restrictions apply.
