# Plan: clock-config

State: hold | Gate: - | Spend: -/- | Owner: - | Delegation: relaxed

Input: [handoff.md](handoff.md). Branch `mp/clock-config`, worktree `sfu-wt/mp-clock-config`. Orchestrator: opus high. Commit on this branch only.
Owner: the topic orchestrator (skill `/topic`). The PM reads §Status and §Resume, never edits this file.

<!-- Writing (see skill `explain`): STE-lite - answer first, at most 25 words per sentence, active voice, one term one meaning, no filler. Add a diagram (Mermaid; WaveDrom for timing) where flow, state or timing is the subject. Each open point or decision gives context, current decision, proposed change and impact. Check: python3 -I ~/.claude/plugins/cache/simple-english/simple-english/2.0.0/evals/ste_lint.py --type descriptive <file> -->
<!-- Design principle (Marco 2026-10-23): generalize first. List all use cases, errors and alarms, then state one rule or framework that covers them all, not one rule per case; show the sub-cases elsewhere. Every gate and decision brief checks it: where two or more rules or rows handle cases of one kind, propose the general rule. -->

## Resume

- **Last done:** first run 2026-10-29: handoff read, R1–R3 ruled, plan approved (phases 0, 1, 1B, 2).
- **Next step:** gate 0 (item 0.3): Marco reviews `uri-list.md` (0.1 + 0.2 drafted 2026-10-29).
- **Open rulings:** none. Waiting on Marco: Si5394 driver + ClockBuilder profile path (1B.1); Bikas guide saved (1.2). `clk_intf` source → ask Bikas 10-30 (1B.3).
- **Live agents / sessions:** none
- **Uncommitted:** none

## Items

| # | Phase | Item | Who (model / effort) | Deps | Group | Output | Status |
|---|---|---|---|---|---|---|---|
| 0.1 | 0 | Clock-path item list for the Yocto image: what, why (flow step), owner (Uri / Bikas / PL), tier A/B, order, source; "confirm with Bikas" rows | orchestrator (opus high) | R1, R2 | A | `uri-list.md` | gate |
| 0.2 | 0 | Short Teams version of 0.1 | orchestrator | 0.1 | — | `uri-list.md` §Teams | gate |
| 0.3 | 0 | Gate 0: Marco reviews 0.1 + 0.2 | Marco | 0.2 | — | rulings | todo |
| 1.1 | 1 | Copy `swf-sfu-03-sysclk.md`, `swf-sfu-04-rfclk.md` (abf348c) and `docs/flow-intake/clock-setup.md` (a7a77de) from `mp/device-bringup`; file copy, no cherry-pick | orchestrator | — | A | 3 files on branch | todo |
| 1.2 | 1 | Bikas "RFX-8440A Clock Chain Guide": claims table, each claim checked vs vendor docs, tag [VENDOR]/[BIKAS]/[G] | subagent (opus high) | Marco saves the guide in the private area | A | `work/clock-config/guide-check.md` | blocked: guide not saved |
| 1B.1 | 1B | Si5394 study: reference sequence from DS + FRM (config load, input select, LOL thresholds, output state during load); then compare with the si5394 driver and the EXT_V1 / CPRI_V3 profiles; findings | subagent (opus high) | 1.2; driver + profile path from Marco | C | `work/clock-config/study-si5394.md` | blocked: path not given |
| 1B.2 | 1B | LMK04821 + LMX2594 study: reference sequence from the data sheets (reset, PLL1/PLL2 lock, lock-detect mux, holdover, SYNC/SYSREF, FCAL vs OSCin); then compare with `rfx-clock-setup` @ 98f14c8; findings | subagent (opus high) | 1.2 | C | `work/clock-config/study-lmk-lmx.md` | todo |
| 1B.3 | 1B | `clk_intf` integration note: `ip-intake --rtl` (or `--pg` if Bittware has a guide) | subagent (opus high) | source located (Bikas 10-30) | C | `docs/ip/clk_intf/` | blocked: source unknown |
| 1B.4 | 1B | ADR-0010 clock-tree review vs 1B.1/1B.2 findings (low priority) | subagent (opus medium) | 1B.1, 1B.2 | D | `work/clock-config/review-adr-0010.md` | todo |
| 1B.5 | 1B | Teach Marco from the study notes, one idea per reply; "keep" → `notes/system/clocks/` | orchestrator | 1B.1, 1B.2 | D | lessons | todo |
| 1.3 | 1 | Apply the -03/-04 rows of `work/device-bringup/proposals/g3-gate.md` (A1, D-1..D-8, D-18 own rows, §3 -03/-04 lines) as a proposal, with 1B bindings and findings; caller text per handoff (platform-ready flow, name open); re-map glossary IDs to GL-174..178 | orchestrator | 1.1, 1.2, 1B.1–1B.3 | — | `proposals/g3-clock.md` | todo |
| 1.4 | 1 | `/reground` -03 ∥ -04, `/critique` -03 ∥ -04 on the 1.3 result | 4 subagents (fpga-arch reviewers) | 1.3 | B | 4 report files | todo |
| 1.5 | 1 | Gate 3: one batch, Marco rules | Marco | 1.4 | — | rulings | todo |
| 1.6 | 1 | Apply rulings, `arch-operator` audit, commit | orchestrator | 1.5 | — | commit | todo |
| 2.1 | 2 | Review with Bikas: send the open bindings and the guide deltas; apply answers | orchestrator (opus medium) | 1.6 | — | commit | todo |
| 2.2 | 2 | Audit, squash, PR text; ask before push | orchestrator (opus medium) | 2.1 | — | PR text in plan | todo |

## Rulings

- R1 2026-10-29: phase 0 list holds every row the Yocto image needs for the clock flows, with an owner column (Uri / Bikas / PL). Applied in 0.1.
- R2 2026-10-29: two tiers. Tier A = port the clock path as it is now in the PetaLinux project. Tier B = flow-ready items (Si5394 lock read, pass/fail per call, sat type as argument, hard boot order), before the RFDC drivers. Applied in 0.1. Open fact for Bikas: which branch is "as it is now" (`main` vs `debug-2025.2`).
- R3 2026-10-29: add phase 1B "Clock devices" between 1.2 and 1.3. Derive the device sequence from the data sheets first, then check the vendor code against it; do not trust a working configuration without analysis. `ip-intake` only for `clk_intf` (PL IP); Si5394, LMK04821, LMX2594 are off-chip devices → device study. ADR-0010 review low priority. Plan approved with 1B.

## Notes

- IDs: g3-gate.md D-18 uses GL-147..151 and FAD-OQ-48 from device-bringup's reservation. This topic uses only GL-174..178, CF-150..152, FAD-OQ-59..61 (handoff §Reserved IDs).

## Status

| Phase | Date | Result | Cost |
|---|---|---|---|

## Messages to PM

- 2026-10-29: "clock-config: session mp-clock-config-95 started (first run). Plan: arch/_local/work/clock-config/plan.md (not yet written)."
- 2026-10-29: "clock-config: plan approved, 4 phases (0 list for 10-30, 1 import + gate 3, 1B clock-device study + clk_intf ip-intake, 2 Bikas review + PR). arch/_local/work/clock-config/plan.md"
