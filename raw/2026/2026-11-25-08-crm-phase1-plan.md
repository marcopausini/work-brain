# Plan: crm-phase1

State: hold | Gate: - | Spend: -/- | Owner: - | Delegation: relaxed

Input: [handoff.md](handoff.md). Branch `mp/crm-phase1`, worktree `sfu-wt/mp-crm-phase1`. Orchestrator: opus medium. Commit on this branch only.
Owner: the topic orchestrator (skill `/topic`). The PM reads §Status and §Resume, never edits this file.

<!-- Writing (see skill `explain`): STE-lite - answer first, at most 25 words per sentence, active voice, one term one meaning, no filler. Add a diagram (Mermaid; WaveDrom for timing) where flow, state or timing is the subject. Each open point or decision gives context, current decision, proposed change and impact. Check: python3 -I ~/.claude/plugins/cache/simple-english/simple-english/2.0.0/evals/ste_lint.py --type descriptive <file> -->

## Resume

<!-- Rewritten (not appended) at every phase end and before a session ends. A fresh session reads only this section and §Items. -->

- **Last done:** 2026-10-27 (session -73): pm-inbox #2 teach session started. Lesson a `teach/a-boundary.md` + `a-boundary.png` (crm is / is not, check question answered, Q&A on reset bridges, `mmcm_rst`, `rst_mgmt`). Lesson b0 `teach/b-reset-inventory.md` (what can be reset and by whom, lock gate, general practice, §Open points 1–4 = input for item 1.3). Ruled terms applied (pm-inbox #4 done). pm-inbox #3 (reset review before G1) entered as item 1.3, status "accepted" by the PM relay; **Marco's own confirmation of item 1.3 and its order still pending** (asked at session end).
- **Next step:** ask Marco to confirm item 1.3 and the order (teach → 1.3 → G1). Then lesson b: reset tree PNG + power-on T0–T6 (FAD §4.4.4, L1144–1182; swf-sfu-01), who releases what. Then lessons c (startup check, R1–R5, brief.md, swf-sfu-01 S6a/S8a) and d (phases 2–3). Then item 1.3, then re-check gate1.md (rules after 2026-10-23, 1pps-sync R6), then G1 (brief + reset rule).
- **Teach rules (Marco 2026-10-27):** one idea per step; source tag per claim; diagrams = Graphviz → **PNG** (`dot -Tpng -Gdpi=110`), check the PNG visually before showing; lessons in `teach/`; keepers move to `notes/system/crm/` + index line in `notes/README.md` at close. Use ruled terms (`notes/system/terminology/ruled-terms.md`): sat-type switch, sat-pass, sat-gap; GL-40 on main is stale, never edit it here. Marco wants each answer to include: is the current decision sound, or is it a gap.
- **Open rulings:** confirm item 1.3; gate 1, B1–B7 ([gate1.md](gate1.md)) + reset rule. CDC-26/27 reserved (handoff); use or release them at gate 1.
- **Live agents / sessions:** none (mp-crm-phase1-73 ended 2026-10-27). PM = `bpms-sfu-fpga-design-dd` (pm-session.md line 1).
- **Peers:** device-bringup teach session runs in parallel, links `teach/`, can ask this topic for crm facts; device-bringup (base `mp/crm-phase1`) waits for G1. reset-review Backlog row replaced by item 1.3 (pm-inbox #3).
- **Uncommitted:** none in the design repo. sfu-local: `work/crm-phase1/` (plan.md, pm-inbox.md, teach/) — PM commits sfu-local.

## Scope test

Other side: fpga-design (crm uArch + RTL), DV (`bpms-sfu-fpga-verif`), PS software (swf-sfu-01 implementer). A finding stays at a gate only if one of them needs it to build or check its side. Out-of-scope owners: PM / `prj` (build, constraints), sys-arch (OI-S22, OI-S23), crm phase 2 and 3.

Parked for PM / `prj`: DDR4 reference oscillator named 200 MHz (`constraints/03_io.xdc:130`, HWG Fig. 21) vs 250 MHz in top, BD, FAD (`_tmp/board-clocks.md` §Side findings).

## Items

| # | Phase | Item | Who (model / effort) | Deps | Group | Output | Status |
|---|---|---|---|---|---|---|---|
| 1.1 | 1 Brief | Brief: clock list with a source per clock (R3); `clk_mgmt` window reference and its accuracy budget (R1); pass/fail rule, tolerance as marker (FAD-OQ-44); `clk_mgmt` true-rate open point (FAD-OQ-45); stop-and-report semantics (who reads, typed failure, no retry); register sketch; new CDC rows; ADR-0033 D6 split text | orchestrator (opus medium) | — | A | `brief.md` | done |
| 1.2 | 1 Brief | Board-clock candidates: GTY refclks Quad 128/129, `PL_CLK_ADC/DAC`, `PL_SYSREF_*`, DDR4 sys clk, `ext_trig`: source, routed into top or not | Explore (sonnet medium) | — | A | `_tmp/board-clocks.md` | done |
| T | 1 Brief | Teach session lessons a–d (pm-inbox #2) | orchestrator (opus medium) | — | — | `teach/` | in progress (a, b0 done) |
| 1.3 | 1 Brief | Reset review (pm-inbox #3): reset use cases → one rule for every crm reset; input `teach/b-reset-inventory.md` §Open points, Backlog `rst_dsp_cfg`, CW-9; one contract question to Raul (runtime `rst_aurora`) | orchestrator (opus medium) | T | — | `reset-brief.md` | todo |
| G1 | 1 Brief | **Gate 1**: Marco rules brief.md + reset-brief.md | Marco | 1.1, 1.2, 1.3 | — | rulings in §Rulings | gate |
| 2.1 | 2 Arch | `/write`: crm MS 0.1 → 0.2 (new startup-check feature, registers, CDC rows, scenarios, self-check, OQs); ADR-0033 D6 split (D6a now, D6b phase 2); swf-sfu-01 S6a, S8a, E-row, method rows; FAD §10.4 / §4.5.3 / §14.2 own rows; `state.md`, glossary own rows | fpga-arch write (opus high) | G1 | — | write proposal file | todo |
| 2.2 | 2 Arch | `/reground` on the proposal | grounding-checker (opus high) | 2.1 | B | findings file | todo |
| 2.3 | 2 Arch | `/critique` on the proposal | critique-reviewer (opus high) | 2.1 | B | findings file | todo |
| G2 | 2 Arch | **Gate 2**: Marco rules findings | Marco | 2.2, 2.3 | — | rulings | todo |
| 2.4 | 2 Arch | Apply → `arch-operator` audit → commit | orchestrator + arch-operator (opus medium) | G2 | — | commit on `mp/crm-phase1` | todo |
| 3.1 | 3 PR | `pr.md`; Backlog rows for phase 2 and 3 (to PM via closeout); closeout | sonnet medium | 2.4 | — | `pr.md`, `closeout.md` | todo |

## Rulings

- R1, 2026-10-22: the startup count uses a `clk_mgmt` window as reference, not 1PPS. 1PPS stays the phase 2 (continuous monitor) reference. Purpose: catch a wrong or missing clock (smallest real fault: ×1.024 sat-type error, 2.4 %), not drift. Tolerance: marker + OQ (sources silent). → brief, crm MS, FAD §10.4.
- R2, 2026-10-22: clock measurement stays a `crm` feature (ADR-0033 D6). The MS states no placement; per-clock counter placement is uArch / floorplan scope. `crm` already takes `clk_dsp` and `clk_aurora_user` (reset generators), so no new clock routing. Closes pm-inbox #1. → ADR-0033 D6, crm MS.
- R3, 2026-10-22: startup clock list = `clk_aurora_user` (GTY refclk copy, Aurora/transceiver refclk check) and `clk_dsp` (RFdc ADC tile clock ×4/3, RFDC refclk check). Other board clocks are listed as candidates with a marker, not measured in v1. `rx_recclk[0..3]` → phase 2. → crm MS, FAD §10.4.
- R4, 2026-10-22: swf-sfu-01 gets two checks: S6a (`clk_aurora_user`, before link init S7) and S8a (`clk_dsp`, after tile start and MMCM lock, before datapath enable). Fail → stop and report. → swf-sfu-01.
- R5, 2026-10-22: the exact `clk_mgmt` rate is an open question (`prj/bd/ps_subsys.tcl` L523 95.454544 MHz vs L697 96.968727 MHz); PS limits use the true rate. → FAD-OQ-45 (proposed).
- R6, 2026-10-27: pm-inbox #2 accepted: crm teach session (lessons a–d) before G1. Lessons in `work/crm-phase1/teach/`, diagrams PNG (Graphviz → PNG), keepers move to `notes/system/crm/` at close. PM session is now `bpms-sfu-fpga-design-dd`.

## Status

| Phase | Date | Result | Cost |
|---|---|---|---|

<!-- One row per phase end. Cost from `python3 arch/_local/bin/session_cost.py --md` (orchestrator + subagents), never typed by hand. `wt.py status` prints the last row. -->

## Messages to PM

- 2026-10-22: "crm-phase1: session mp-crm-phase1-43 started (first run). pm-inbox #1 (clock-meas placement) taken into the phase 1 brief." (sent)
- 2026-10-22: "crm-phase1: plan approved, 3 phases … reserve 2 CDC row IDs" (sent); reply on CDC-21..25 reuse (sent).
- 2026-10-27: "crm-phase1: gate 1 parked by Marco; questions in gate1.md, §Resume updated (sfu-local e00edfd). Branch rebased, no commits. Session ends." (sent to -b3)
- 2026-10-27: "crm-phase1: session mp-crm-phase1-73 started (resume). Taking pm-inbox #2 (crm teach session) before G1." (not sent: -b3 ended, PM not reachable)
- 2026-10-27: to -dd: "session -73 started (resume); pm-inbox #2 accepted, teach/ PNG, keepers at close" (sent; PM ack, pm-session.md updated sfu-local 5a721e1)
- 2026-10-27: to -dd: "(1) find origin of sat-pass / sat-type switch / sat-gap, why GL-40 not updated; (2) reset review outside crm-phase1 scope, propose separate topic reset-review" (sent)

- 2026-10-27: to -dd: "session -73 ends; teach lesson a + b0 done; inbox #3 → item 1.3, #4 done; §Resume rewritten" (sent)
