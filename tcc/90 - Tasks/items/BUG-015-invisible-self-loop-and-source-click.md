---
id: BUG-015
title: Prevent accidental self-loops when connecting nodes and render loop edges outside 120px nodes
status: DONE
priority: P1
type: bug
depends_on: [FE-044, BUG-007]
human_gate: false
created: 2026-11-16
updated: 2026-11-16
---
# Prevent accidental self-loops when connecting nodes and render loop edges outside 120px nodes

## Objective

User report with screenshot from a Firefox tester (2026-11-16): the stage-order
bar and popover showed `1 Item A > 2 Relation A (between Item A and Item A)`,
while the canvas showed only `Eevee` and `Item A` with no visible relation at
all. Skill: `tcc-frontend` (`tcc-style` for `tokens.ts` / `cytoscape.ts`).

## Evidence

Two root causes combined to produce this state:

1. **Accidental self-connection on source click / short Alt+drag:**
   - In `editor-controller.svelte.ts` (`completeConnection`) and
     `graph-canvas.svelte` (`tapend`), clicking the source node after choosing
     **Connect with variable predicate** or **Connect with defined predicate**
     (e.g. when a user clicks `Item A` intending to drag from `Item A` to
     `Eevee`) called `completeConnection(sourceId)` and connected `Item A` to
     `Item A`.
   - In `graph-canvas.svelte` (`Alt+drag` `mouseup`), `nearby` did not exclude
     `current.source.id()`, so an `Alt+click` or a move under 30 px on a node
     called `store.dragConnect(sourceId, sourceId)`.
2. **Cytoscape `edge:loop` control points inside the 120×120 node radius:**
   - In Cytoscape (`findLoopPoints`), a self-loop (`source === target`) places
     its bezier control points at distance `1.4 * control-point-step-size` from
     the node center. With Cytoscape's default `control-point-step-size` of
     `40`, `1.4 * 40 = 56 px`, which is strictly inside the `60 px` radius of
     the `120 × 120` editor nodes (`tokens.graph.nodes`).
   - `srcShape.intersectLine` then finds no intersection with the node boundary
     (`startX = undefined, endX = undefined`), `tryToCorrectInvalidPoints`
     only handles `edgeType === 'bezier'` (not `'self'`), `edge.midpoint()`
     becomes `{ x: NaN, y: NaN }`, and Cytoscape renders nothing on the canvas
     — making the self-loop both invisible and impossible to click to remove.

## Scope and acceptance

- [x] `completeConnection(targetId)` ignores `targetId === connection.sourceId`,
      keeping the pending connection active until a different destination node
      is clicked (or Escape/background cancels it); pressing on the source node
      and releasing on a destination node also completes the connection.
- [x] `Alt+drag` ignores a release within 30 px of `current.origin` and excludes
      `current.source.id()` from `nearby` target nodes.
- [x] `tokens.ts` and `cytoscape.ts` set `'control-point-step-size':
      graph.edge.loopStepSize` (`100`) on `edge:loop` so any self-loop in a
      graph (e.g. from `bindVariable` in `BUG-003` or a loaded query) extends
      outside the 60 px node radius, renders visibly on the canvas with a finite
      midpoint, and opens `#edge-action-menu` (`Remove relation`) when clicked.
- [x] Regression tests in `tokens.spec.ts` and `editor.e2e.ts`.

## Validation

Focused: `npm --prefix frontend run test:e2e -- editor -g "BUG-015"`.
Closing gate: `npm --prefix frontend run check && npm --prefix frontend run lint`, `npm --prefix frontend run test:coverage` and Playwright E2E (`editor`, `visual`).

## Conclusion

- `frontend/src/lib/design/tokens.ts` and `cytoscape.ts`: added
  `graph.edge.loopStepSize: 100` and the `edge:loop` stylesheet rule
  (`'control-point-step-size': graph.edge.loopStepSize`), placing self-loop
  control points at `140 px` from the node center (outside the `60 px` radius of
  `120 × 120` nodes) so self-loops render visibly on the canvas and can be
  clicked to open `#edge-action-menu`.
- `frontend/src/lib/features/editor/editor-controller.svelte.ts` and
  `graph-canvas.svelte`: `completeConnection(targetId)` ignores
  `targetId === connection.sourceId` (keeping the connection pending without
  reopening the source node's menu), `tapend` also completes a connection when
  pressing on `sourceId` and releasing on a distinct target node, and `Alt+drag`
  ignores releases within `30 px` of `current.origin` and filters
  `current.source.id()` out of `nearby`.
- `frontend/src/lib/design/tokens.spec.ts` and `frontend/tests/editor.e2e.ts`:
  added unit assertion on `edge:loop` and E2E test `G-07 G-08 clicking or
  Alt+clicking the source node does not create a self-loop, and an existing
  self-loop is drawn and removable (BUG-015)`.
- Validation:
  - `npm --prefix frontend run check && npm --prefix frontend run lint`: 0
    errors, 0 warnings, no raw colors outside `src/lib/design/`.
  - `npm --prefix frontend run test:coverage`: 35 files, 273 tests passed.
  - `npm --prefix frontend run test:e2e -- editor visual`: 30 passed (including
    `BUG-015` and canvas screenshot baselines).
  - `node scripts/check-project-docs.mjs` and `git diff --check`: passed.
  - Completion commit for this task.
