---
title: crm module status — done, to do, decisions (legacy snapshot)
project: sfu
updated: 2026-11-25
summary: "crm (clock monitor and reset manager): MS 0.1 and ADR-0033 state, phase 1 plan, device-bringup and clock-config neighbours, open rulings, from the legacy work-area files up to 2026-11-21"
keywords: crm, clock monitor and reset manager, MS 0.1, ADR-0033, crm-phase1, startup clock check, R1, gate 1, B1-B7, device-bringup, clock-config, swf-sfu-01, S3a, S5a, MMCM_RST, pm-inbox
---

## Done
crm MS 0.1 covers the bring-up increment F1–F5. as of 2026-11-07 [RAW-20261125-05: "`arch/modules/crm.md` 0.1 (`draft`) exists. It specifies the bring-up increment F1–F5"]
crm PR merged to main with ADR-0033 (proposed), MS 0.1 and FAD 0.9.33. as of 2026-11-07 [RAW-20261125-05: "crm PR merged to main as `5ec6fa8`"] [RAW-20261125-05: "ADR-0033 (crm module, proposed), crm MS 0.1, FAD 0.9.33"]
crm-phase1 teach session: lessons a and b0 done. as of 2026-11-05 [RAW-20261125-08: "in progress (a, b0 done)"]
device-bringup: teach session and gate 1 (G1–G10) done. as of 2026-11-05 [RAW-20261125-12: "teach session (phase 0) and gate 1 (G1–G10) done"]
device-bringup: commit 493bdce holds swf-sfu-01 0.3, a FAD L1177 pointer and FAD.pdf. as of 2026-11-05 [RAW-20261125-12: "493bdce (swf-sfu-01 0.3, FAD L1177 pointer, FAD.pdf)"]
device-bringup: phase 3 drafts and review done, gate 3 not run. as of 2026-11-05 [RAW-20261125-12: "phase 3 drafts + review done, gate 3 NOT run"]
clock-config: plan approved, phases 0, 1, 1B, 2. as of 2026-11-05 [RAW-20261125-13: "R1–R3 ruled, plan approved (phases 0, 1, 1B, 2)"]
clock-config: `uri-list.md` 0.1 and 0.2 drafted 2026-10-29. as of 2026-11-05 [RAW-20261125-13: "`uri-list.md` (0.1 + 0.2 drafted 2026-10-29)"]

## To do
crm-phase1 is on hold. as of 2026-11-05 [RAW-20261125-08: "State: hold"]
crm-phase1 order: item 1.3, then re-check gate1.md, then G1. as of 2026-11-05 [RAW-20261125-08: "Then item 1.3, then re-check gate1.md (rules after 2026-10-23, 1pps-sync R6), then G1 (brief + reset rule)."]
A `/write` of crm MS 0.1 → 0.2 with the ADR-0033 D6 split is planned. as of 2026-11-05 [RAW-20261125-08: "`/write`: crm MS 0.1 → 0.2 (new startup-check feature, registers, CDC rows, scenarios, self-check, OQs); ADR-0033 D6 split (D6a now, D6b phase 2)"]
The reset review waits for the device-bringup brief. as of 2026-11-07 [RAW-20261125-10: "The reset review (#3 content unchanged) starts only after the device-bringup brief"]
Gate 1 (startup check) waits for the same brief. as of 2026-11-07 [RAW-20261125-10: "Gate 1 (startup check) also waits for that brief"]
Queued input for crm: `s_axi_aresetn` must not follow later `pl_rst` pulses. as of 2026-11-07 [RAW-20261125-10: "`s_axi_aresetn` must not follow later `pl_rst` pulses"]
Queued input for crm: order of `mmcm_rst` and `dsp_rst` stays open. as of 2026-11-07 [RAW-20261125-10: "Q1 of #15 (`mmcm_rst` / `dsp_rst` order) stays open."]
Queued input for crm: crm owns the read epoch counter. as of 2026-11-07 [RAW-20261125-10: "Input from dsp-dataflow R21 F3: crm owns the read epoch counter"]
Queued input for crm: two source conflicts on `pl_rst`. as of 2026-11-07 [RAW-20261125-10: "Two source conflicts on `pl_rst`"]
crm startup-check slots move to S3a and S5a. as of 2026-11-07 [RAW-20261125-10: "crm startup-check slots S6a/S8a → **S3a** (`clk_aurora_user`, before obg init S4) and **S5a** (`clk_dsp`, after rf init S5)"]
Open after the merged crm PR: ADR-0033 acceptance, B2 and C on a new branch. as of 2026-11-07 [RAW-20261125-05: "ADR-0033 acceptance (todo §WP2 #13); B2 and C on a new branch"]
Open after the merged crm PR: whether the operator command must persist the lane. as of 2026-11-07 [RAW-20261125-05: "check whether the operator command must persist the lane"]
device-bringup has two blockers: C34-01 and CRO-1. as of 2026-11-05 [RAW-20261125-12: "blockers C34-01 (Si5394 re-run, DB-F19), CRO-1 (tile start-up to FULL, new S7b)"]
clock-config: gate 0 (item 0.3), Marco reviews `uri-list.md`. as of 2026-11-05 [RAW-20261125-13: "gate 0 (item 0.3): Marco reviews `uri-list.md`"]
clock-config waits on a Si5394 driver and profile path, and on the Bikas guide. as of 2026-11-05 [RAW-20261125-13: "Waiting on Marco: Si5394 driver + ClockBuilder profile path (1B.1); Bikas guide saved (1.2)."]

## Decisions
**Decision (in plan.md, 2026-11-05):** R1, ruled 2026-10-22: startup count uses a `clk_mgmt` window, not 1PPS. [RAW-20261125-08: "R1, 2026-10-22: the startup count uses a `clk_mgmt` window as reference, not 1PPS."]
**Decision (in plan.md, 2026-11-05):** R2: clock measurement stays a crm feature. [RAW-20261125-08: "clock measurement stays a `crm` feature (ADR-0033 D6)"]
**Decision (in plan.md, 2026-11-05):** R3: startup clock list is `clk_aurora_user` and `clk_dsp`; `rx_recclk` goes to phase 2. [RAW-20261125-08: "startup clock list = `clk_aurora_user` (GTY refclk copy, Aurora/transceiver refclk check) and `clk_dsp`"] [RAW-20261125-08: "`rx_recclk[0..3]` → phase 2"]
**Decision (in plan.md, 2026-11-05):** R4: a failed startup check stops and reports. [RAW-20261125-08: "Fail → stop and report."]
R5: the exact `clk_mgmt` rate is open. as of 2026-11-05 [RAW-20261125-08: "the exact `clk_mgmt` rate is an open question"]
Gate 1 questions are parked, not ruled. as of 2026-10-27 [RAW-20261125-09: "Asked 2026-10-23, not yet ruled."] [RAW-20261125-09: "Marco parked the gate on 2026-10-27 and will come back to it"]
**Decision (in pm-inbox.md, 2026-11-07):** `rf init` gets an entry step `MMCM_RST` = 1; crm keeps the bit. [RAW-20261125-10: "The `rf init` sub-flow gets an entry step `MMCM_RST` = 1. crm keeps the bit; the flow calls it."]
**Decision (in pm-inbox.md, 2026-11-07):** register field stays `MMCM_RST`, nets lowercase. [RAW-20261125-10: "field stays `MMCM_RST`, case rule option A: fields uppercase, nets lowercase"]
**Decision (in pm-inbox.md, 2026-11-07):** RFDC `s_axi_aresetn` gates the first start only. [RAW-20261125-10: "`s_axi_aresetn` gates the **first start only** (released once after power-on)"]
**Decision (in closeout.md, 2026-11-07):** `MMCM_LOCK_LOST` sets when `LOCKED` falls while `MMCM_RST` = 0. [RAW-20261125-05: "`MMCM_LOCK_LOST` sets when `LOCKED` falls while `MMCM_RST` = 0"]
**Decision (in closeout.md, 2026-11-07):** lane re-select on an operator command only. [RAW-20261125-05: "Q-L lane re-select on an operator command only"]
**Decision (in plan.md, 2026-11-05):** every flow re-runs to the same postconditions. [RAW-20261125-12: "A flow checks its preconditions and reaches the same postconditions when it runs over a system already in that state."]
**Decision (in plan.md, 2026-11-05):** one failure scheme `<FLOW>_<CLASS>` for every flow. [RAW-20261125-12: "one failure scheme for every flow: `<FLOW>_<CLASS>`"]
LMK04821 mode stays open. as of 2026-11-05 [RAW-20261125-12: "LMK04821 mode stays open"]
Retention across a sat-type switch is open, Marco proposes to decline it. as of 2026-11-05 [RAW-20261125-12: "retention across a sat-type switch. Marco proposes to decline it"]
**Decision (in plan.md, 2026-11-05):** clock-config tier A ports the clock path as it is, tier B adds flow-ready items. [RAW-20261125-13: "Tier A = port the clock path as it is now in the PetaLinux project. Tier B = flow-ready items"]

## Conflict
superseded, as of 2026-11-07: F6 (sat-switch) and F7 (clock measurement) are `[STUB]`. [RAW-20261125-05: "F6 (sat-switch) and F7 (clock measurement) are `[STUB]`."]
