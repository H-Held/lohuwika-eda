# 007 - Live results panel in the PCB editor (layout checks and Monte Carlo while placing)

- Status: blocked
- Difficulty: hard (thin wxWidgets panel inside the fork; reads a local stream; licence boundary to Studio and LoHuWiKa)
- Task: none
- Requested by: Henry
- Locked by: none
- Base: mspice-eda/10.0-dev
- Branch: ticket/007-live-results-panel
- Merge into: mspice-eda/10.0-dev
- Needs: eda#004 (event channel on `mspice-eda/10.0-dev`), LoHuWiKa#113 (`lohuwika live` stream on LoHuWiKa `dev`)
- Related: studio#022 (same data in Studio), LoHuWiKa#112
- Decision: none
- Version impact: Y

## Goal

While placing parts in KiCad, Henry shall see the live results of LoHuWiKa
(decoupling, crossings, Kelvin, Monte Carlo yield) next to the board,
without switching to Studio.

## Requirements

- R1: Dockable panel "LoHuWiKa live" in pcbnew, off by default; menu entry
  starts `lohuwika live <board> --live tcp:127.0.0.1:<port>` as a separate
  process (no LoHuWiKa or Studio code linked, licence boundary) and reads the
  stream.
- R2: Shows per check a one-line summary and the worst items; Monte Carlo
  yield and the histogram of one chosen measurement (simple bar drawing).
- R3: Click on an item selects and zooms to the footprint on the board.
- R4: Panel never blocks the editor: stream reading on a worker thread;
  stuck stream does not freeze pcbnew.
- R5: Every changed KiCad file has a row in `lohuwika-eda/PATCHES.md`.

## Edge cases and errors

- `lohuwika` not found: panel text `LoHuWiKa not found; set the path in Preferences > LoHuWiKa`.
- Stream ends: panel text `live stream ended: <reason>`, last state visible.

## Affected areas

- pcbnew panel code (new files), preferences page, `lohuwika-eda/PATCHES.md`, `lohuwika-eda/CHANGELOG.md`.

## Out of scope

- Studio view (studio#022). Running checks inside KiCad.

## Decisions and assumptions

- 2026-12-11: Separate process plus local stream keeps GPL (fork) and Commons Clause (LoHuWiKa) apart, as in the product plan.
