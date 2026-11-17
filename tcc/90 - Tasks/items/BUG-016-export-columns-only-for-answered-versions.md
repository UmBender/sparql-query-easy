---
id: BUG-016
title: Questionnaire CSV export only has columns of versions that were answered
status: DONE
priority: P1
type: bug
depends_on: [STUDY-011, STUDY-020, STUDY-021]
human_gate: false
created: 2026-11-16
updated: 2026-11-16
---
# Questionnaire CSV export only has columns of versions that were answered

## Objective

User report (2026-11-16): `usability-responses.csv` seemed to have no
information in the answer columns. Skill: `tcc-backend`.

## Evidence

- Server database (read-only query): every stored `usability` response is
  form version 3 and holds its answers (`s01_use_often`, `n1_clear_symbols`,
  …); the exported CSV has them filled, with `sus_score` and `notation_score`.
- The header, though, also listed every question of v1 and v2
  (`q02_queries_done` … `q15_layout_helps`, `easy_to_use`, `faster_than_sparql`,
  `comments`, `usability_score`): `FormResponsesCsv` took the union over all
  shipped versions (STUDY-011), so those 25+ columns were empty for every row.

## Scope and acceptance

- [x] `QuestionnaireService.exportCsv` renders columns only for versions that
      have at least one response; with no responses, the newest version's.
- [x] Responses to an older version still export (its columns appear, and the
      score columns of that version) when someone answered it.
- [x] `FormResponsesCsv.render` and the union rule over the versions it is
      given are unchanged (`FormResponsesCsvTest`).
- [x] `AdminFormExportRoutesTest` updated: a profile export with only v3
      responses has only `a1_sparql_knowledge`; with v1 and v3 responses, both
      versions' columns and no v2-only column.

## Validation

Focused: `AdminFormExportRoutesTest`, `FormResponsesCsvTest`,
`StudyFormResponseRoutesTest`. Closing gate:
`./gradlew ktlintCheck detekt test --no-daemon`.

## Conclusion

`./gradlew ktlintCheck detekt test --no-daemon`: BUILD SUCCESSFUL. Change: `QuestionnaireService.exportCsv` picks the versions with responses (newest when none); `AdminFormExportRoutesTest` updated. Completion commit for this task.
