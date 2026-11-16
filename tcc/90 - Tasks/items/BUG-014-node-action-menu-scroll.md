---
id: BUG-014
title: Keep the node action list inside the canvas and scrollable when predicate choices overflow
status: DONE
priority: P1
type: bug
depends_on: [FE-044]
human_gate: false
created: 2026-11-16
updated: 2026-11-16
---
# Keep the node action list inside the canvas and scrollable when predicate choices overflow

## Objective

User report with screenshots (2026-11-16): when clicking **Connect with
defined predicate** (or **Add value filter**) on a node in a dataset with many
predicates (such as `PokemonGen1`), `#node-action-menu` grows taller than
`#cy-wrapper` (`overflow-hidden`) and has no `max-height` or `overflow-y: auto`.
Predicates near the bottom of the list are clipped off-screen and cannot be
scrolled to or clicked. Fix this without breaking any existing behavior.
Skill: `tcc-frontend` (`tcc-style` for token/utility rules).

## Evidence

- The retired legacy stylesheet (`sparql/index2.css` at `legacy-final`) gave
  `#node-action-menu, #edge-action-menu` `max-height: calc(100% - 16px);
  overflow-y: auto;`.
- `frontend/src/lib/features/editor/action-menu.svelte` omitted both
  `max-h-[calc(100%-1rem)]` and `overflow-y-auto`, so when
  `controller.predicateChoices.items` has many entries, `element.offsetHeight`
  exceeds `anchor.height`, `menuPosition` clamps `top` to `8px`, and
  `#cy-wrapper` clips everything past the bottom edge.

## Scope and acceptance

- [x] `#node-action-menu` and `#edge-action-menu` in `action-menu.svelte` are
      bounded to the canvas height (`max-h-[calc(100%-1rem)]`, matching the 8 px
      top/bottom clamp of `menuPosition`) and scroll vertically
      (`overflow-y-auto`) when their items exceed the canvas height.
- [x] All predicate choices in **Connect with defined predicate** and **Add
      value filter** remain reachable by scrolling and clickable to complete a
      connection or filter.
- [x] Existing node/edge menu positioning, dismissal and connection flows remain
      unchanged.
- [x] Regression test in `frontend/tests/editor.e2e.ts` with a long predicate
      list verifying that `#node-action-menu` stays within `#cy` bounds, is
      vertically scrollable (`scrollHeight > clientHeight`), and can scroll to
      and pick the last predicate to connect two nodes.

## Validation

Focused: `npm --prefix frontend run test:e2e -- editor -g "G-07"`.
Closing gate: `npm --prefix frontend run check && npm --prefix frontend run lint`, `npm --prefix frontend run test:coverage` and Playwright E2E (`editor`, `filters`, `a11y`, `visual`), plus `node scripts/check-project-docs.mjs` and `git diff --check`.

## Conclusion

- `frontend/src/lib/features/editor/action-menu.svelte`: added
  `max-h-[calc(100%-1rem)] max-w-[calc(100%-1rem)] overflow-y-auto` on the menu
  `<aside>`, `shrink-0` on the title `<p>` and action `<ul>`, `break-words` on
  menu action buttons so long predicate IRIs wrap cleanly, and tracked
  `anchor?.width`/`anchor?.height` in the size measurement `$effect`.
- `frontend/tests/editor.e2e.ts`: added `G-07 a long defined-predicate list
  stays inside the canvas and scrolls to the last choice (BUG-014)` with 30
  mocked predicates, verifying the menu stays within `#cy`, overflows into a
  scrollable container (`scrollHeight > clientHeight`), scrolls to `predicate
  30`, and completes the connection.
- Validation:
  - `npm --prefix frontend run check && npm --prefix frontend run lint`: 0
    errors, 0 warnings, no raw colors outside `src/lib/design/`.
  - `npm --prefix frontend run test:coverage`: 35 files, 273 tests passed
    (97.83% statements, 91.5% branches).
  - `npm --prefix frontend run test:e2e -- editor filters a11y visual`: 65
    passed (including all 3 `G-07` cases).
  - `node scripts/check-project-docs.mjs` and `git diff --check`: passed.
  - Completion commit for this task.
