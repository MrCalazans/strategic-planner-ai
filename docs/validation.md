# Functional Validation and Current Status

## Skill-level test record

The project workflow recorded approval of five skill-level functional tests:

| Skill | Scope tested | Recorded outcome |
| --- | --- | --- |
| HAB-01 | Objective clarification and validation | Approved |
| HAB-02 | Action-plan structure and dependencies | Approved |
| HAB-03 | Routine allocation and capacity reasoning | Approved |
| HAB-04 | Risk analysis and alternatives | Approved |
| HAB-05 | Progress review and corrective-action proposal | Approved |

## Demonstration dataset

A separate Notion case study has been created for the DIO educational submission:

- Logical objective ID: **DEMO-OBJ-01**.
- Case: hypothetical, free, online introductory Excel workshop.
- Planning start: **8 December 2026**.
- Recorded deadline: **8 March 2027**.
- Weekly capacity assumption: **4 hours**.
- Budget assumption: **zero**.
- Eight demonstration tasks with **16.5 estimated hours** in total.
- Eleven linked routine sessions, using textual logical IDs.
- Eight demonstration obstacles, using textual logical IDs.
- Two demonstration review records.
- Objective view: **1 of 8 tasks complete (12.5%)**, 1 in progress, and 6 not started.
- Objective record: the actual-hours field appeared blank in the screenshot reviewed. No real-world hours have been reported. DEMO-REV-01 separately contains 1.5 simulated hours.

All of these are demonstration data. They do not establish that a workshop occurred or that any participant attended.

## Evaluator-facing page

A dedicated page was created in Notion: [DIO | Área de avaliação — Strategic Planner AI](https://app.notion.com/p/43162ee4140c81288584eb9b8b4fd291).

It contains five historical LEGADO views, explicitly labeled not for evaluation, and five independent DEMO databases. The five independent views were queried and returned 1 objective, 8 tasks, 11 routine sessions, 8 obstacles, and 2 reviews. The filters isolate DEMO-OBJ-01 from the audiovisual automation records that remain in the original databases.

The user supplied custom-domain URLs for the evaluator-facing page ([DIO | Área de avaliação — Strategic Planner AI](https://scented-beauty-6ec.notion.site/DIO-rea-de-avalia-o-Strategic-Planner-AI-43162ee4140c81288584eb9b8b4fd291)) and the [Habilidades de IA library](https://scented-beauty-6ec.notion.site/Habilidades-de-IA-43062ee4140c80fe9220c4993996e516). The user confirmed that both parent pages open in a logged-out/private browser window. Anonymous access to the two parent pages is **user-verified**. The user also supplied screenshots confirming that HAB-01, HAB-02, and DEMO-02 open without login, and confirmed that HAB-02 through HAB-05 and the five independent DEMO database views opened in the anonymous session. The main Strategic Planner AI parent page must not be published because its original databases contain audiovisual automation records.

## Data and calculation qualification

The five independent DEMO data-source schemas were inspected. They currently contain standard text, number, select, date, and title properties; they do not contain native formula or rollup properties.

Consequently:
- Progress percentages, task counts, and effort totals shown in DEMO records are stored demonstration values, not live formulas.
- Cross-base references use textual logical IDs rather than native Notion relations.
- The independent DEMO databases should not be described as automatically synchronizing or aggregating information across bases.
- The legacy databases retain their original relation, rollup, and formula architecture, but their views are clearly labeled as historical and not for evaluation.

## Important qualification

The functional tests establish that the five skill workflows were reviewed and approved in hypothetical scenarios. They do **not** establish that:
- every live Notion record is internally consistent beyond the checks documented in the audit;
- every formula, rollup, or relation in the legacy architecture has been exhaustively tested;
- the independent DEMO databases automatically calculate or synchronize cross-base indicators;
- all plugin operations have been tested end to end;
- the project is production-ready.

DEMO-T01 is marked Concluído only as a simulated state in the educational scenario. Its related session DEMO-S01 remains Planejada and not executed; actual hours have not been recorded. This distinction is stated in the task record and the evaluator-facing page.

## Remaining verification

- [x] Create a separate demonstration objective and eight demonstration tasks.
- [x] Record the five HAB skill-level scenario approvals.
- [x] Reconcile the DEMO-R03 description with the objective's target of eight participants.
- [x] Confirm the objective view displays 12.5% progress, one completed action, and seven pending actions.
- [x] Clarify the simulated completion state of DEMO-T01 and the planned status of DEMO-S01.
- [x] Create an evaluator-facing page with historical LEGADO references and five independent DEMO databases.
- [x] Query and verify the five independent DEMO views.
- [x] Inspect the five independent DEMO schemas and document the absence of native formulas/rollups.
- [x] Confirm that the independent DEMO schemas use stored values rather than native formulas/rollups; document this limitation instead of implying automatic calculations.
- [x] Publish the evaluator-facing parent page and verify its URL in a logged-out/private browser.
- [x] Publish the AI Skills library parent page and verify its URL in a logged-out/private browser.
- [x] Verify HAB-01 opens in the logged-out/private browser (user screenshot supplied).
- [x] Verify HAB-02 through HAB-05 and the five independent DEMO database views in the logged-out/private browser (user-confirmed; DEMO-02 screenshot supplied on 9 December 2026).
- [x] Publish the 41 CT-01 to CT-06 screenshots in their six folders and the original consolidated PDF in the public repository.
- [x] Update the README repository tree and direct links to the CT folders and PDF.
- [x] Complete the final repository consistency review. The DIO submission itself remains a user action.

## Evidence policy

Screenshots and records should show the actual application state. Do not fabricate screenshots, present hypothetical results as real execution, or claim a database was updated unless the update is confirmed. Redact personal information and private workspace details before publishing screenshots.


## Additional database-behavior test evidence (CT-01 to CT-06)

A separate consolidated report records six test groups: CT-01 hour propagation, CT-02 status and completion indicators, CT-03 positive performance, CT-04 effort overrun, CT-05 seven deadline conditions, and CT-06 restored-state verification. The source archive contains 41 screenshots distributed across those groups. This series is distinct from the five HAB skill scenario tests and must not be conflated with them.

The report records restoration of the tested task statuses, actual hours, indicators, and objective deadline after the scenarios. This is a statement from the historical report, not a fresh verification of the live Notion state. See [the CT-01 to CT-06 evidence report](functional-test-evidence.md).


## Final anonymous-access confirmation — 9 December 2026

The user confirmed that the five HAB skill pages and the five independent DEMO database views opened in a logged-out/private browser. Screenshots additionally show the evaluator-facing page, the Habilidades de IA library page, HAB-01, HAB-02, and DEMO-02. The evaluator-facing page and skills library were visibly accessible without an authenticated Notion session. This confirms page-level public access; it does not independently verify every internal Notion relation, formula, rollup, or permission edge case.
