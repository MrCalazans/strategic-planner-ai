# Workspace Architecture

## Overview

Strategic Planner AI combines a conversational assistant with a structured Notion workspace. The assistant guides the user through a planning lifecycle; Notion is intended to hold the durable records that support that lifecycle.

## Logical components

| Component | Role | Key information |
| --- | --- | --- |
| Objectives | Define the intended outcome | Motivation, scope, deadline, constraints, success criteria |
| Action Plan | Decompose the outcome | Activities, priority, dependencies, deliverables, status |
| Routine | Allocate work over time | Sessions, dates or windows, planned effort, actual effort |
| Obstacles | Manage uncertainty | Risk, impact, likelihood where evidence exists, prevention, contingency |
| Tracking | Review performance | Review period, progress, variance, evidence, corrective action |

These are logical responsibilities. Exact property names, relation directions, formulas, and rollups must be confirmed against the live Notion workspace during the integration audit.

## Planning lifecycle

1. Clarify the objective and identify missing information.
2. Obtain user validation before treating the objective as approved.
3. Build an action plan with dependencies and completion criteria.
4. Allocate work to the available routine, respecting capacity.
5. Identify risks and define decision gates.
6. Review reported progress against the plan.
7. Revisit earlier decisions only when needed and with user approval.

## Data integrity boundaries

- A plan is not evidence of execution.
- A proposed session is not a completed session.
- An unknown value must remain unknown until evidence is provided.
- Simulated values must remain labeled as simulated.
- Changes to goals, budgets, deadlines, or commitments require user approval.
- The assistant should not imply that a Notion update occurred unless the write operation succeeded.

## Integration audit checklist

- [ ] Confirm all five databases and their actual data-source identifiers.
- [ ] Inspect property names and property types.
- [ ] Verify relation targets and relation directions.
- [ ] Verify formulas, rollups, and status calculations.
- [ ] Check that linked records resolve to the intended project.
- [ ] Confirm that simulated test records are not mixed with real execution records.
- [ ] Run an end-to-end test and retain evidence of the results.
