---
title: SFU reset tree — findings and rulings from the device-bringup teach session
project: sfu
updated: 2026-11-25
summary: "SFU reset tree: PS pl_resetn0 down to the modules, entry resets per sub-flow, findings on the FAD reset inventory, ruled reset names, register-field classes"
keywords: reset tree, pl_resetn0, proc_sys_reset, pl_rst, pl_aresetn, rst_mgmt, clk_intf_rst, MMCM_RST, RST_PMA, LANE_RESET, rst_dsp_cfg, dsp_rst, aurora_user_rst, entry reset, R-hold, sub-flow, device bring-up, crm, FAD 4.4, G9, G10, DB-F
---

## PS reset and the root
Software can pulse the PS pin. as of 2026-10-27 [RAW-20261125-04: "Software can pulse `pl_resetn0` (EMIO GPIO[95], PMU GPO3), and a PS-only reset pulses it anyway"]
The FAD claim is contradicted as a hardware fact. as of 2026-10-27 [RAW-20261125-02: "Boot-time reset only, no runtime `pl_resetn0` pulse"] [RAW-20261125-02: "contradicted as a hardware fact"]
Per PG164 the reset assertion is clocked. as of 2026-10-27 [RAW-20261125-02: "assertion is clocked on `slowest_sync_clk`"]
In the BD `dcm_locked` is not connected. as of 2026-10-27 [RAW-20261125-02: "In the BD `dcm_locked` is not connected"]
BD port name clashes with the PS pin name. as of 2026-10-27 [RAW-20261125-02: "BD exports `proc_sys_reset_0/peripheral_aresetn` as port `pl_resetn`"] [RAW-20261125-02: "the same name as the PS pin `pl_resetn0`"]

## Ruled reset names
**Decision (in gate1.md, 2026-10-27):** Domain reset of a clock is named `<d>_rst`. [RAW-20261125-04: "Domain reset of `clk_<d>` = `<d>_rst`, active-high"]
**Decision (in gate1.md, 2026-10-27):** One reset per clock domain. [RAW-20261125-04: "One reset per clock domain. No second reset in a domain."]
**Decision (in gate1.md, 2026-10-27):** Active-low form only at AMD AXI ports. [RAW-20261125-04: "Active-low form = `<d>_aresetn`, only at AMD AXI ports"]
**Decision (in gate1.md, 2026-10-27):** Root reset rename. [RAW-20261125-04: "`rst_mgmt` | `pl_rst` (root; `clk_mgmt` logic takes it directly)"]
**Decision (in gate1.md, 2026-10-27):** DSP domain reset rename. [RAW-20261125-04: "`rst_dsp_ctrl` | `dsp_rst`"]
**Decision (in gate1.md, 2026-10-27):** Aurora user reset rename. [RAW-20261125-04: "`rst_aurora` | `aurora_user_rst`"]
**Decision (in gate1.md, 2026-10-27):** The name `rst_dsp_cfg` is dropped. [RAW-20261125-04: "`rst_dsp_cfg` (notes only) | dropped"]

## FAD reset inventory
The FAD inventory is incomplete. as of 2026-10-27 [RAW-20261125-02: "Reset inventory lists 4 resets"] [RAW-20261125-03: "FAD inventory: add `clk_intf_rst`, `RST_PMA`, `LANE_RESET`, `MMCM_RST` as entry resets"]
Entry controls are IP or pin resets, not domain resets. as of 2026-10-27 [RAW-20261125-02: "They are IP or pin resets (R6), not domain resets"]
The rule R7 itself holds. as of 2026-10-27 [RAW-20261125-02: "incomplete (R7 itself holds: corrected 2026-10-27)"]

## Entry resets and sub-flows
Proposal (inference in the teach session): the tree follows the sub-flow graph. as of 2026-10-27 [RAW-20261125-03: "one entry reset per sub-flow, and a parent reset holds every child"]
Each sub-flow except SF1 and SF5 has one software-assertable entry reset. as of 2026-10-27 [RAW-20261125-03: "Each sub-flow except SF1 and SF5 has exactly one software-assertable entry reset."]
SF1 is off-chip, no PL reset follows its re-program. as of 2026-10-27 [RAW-20261125-03: "SF1 is off-chip. When software re-programs the Si5394, no PL reset follows."]
Proposed rule R-hold. as of 2026-10-27 [RAW-20261125-03: "Before software re-runs sub-flow k, it asserts the entry reset of every sub-flow below k."]
`clk_intf_rst` is reset to 1 and must be cleared before SPI access. as of 2026-10-27 [RAW-20261125-02: "`clk_intf_rst` resets to 1 at 0xA002_F000; software must write 0 before any SPI access"]
A re-run of rf init fails at P3 unless it sets `MMCM_RST`. as of 2026-10-27 [RAW-20261125-04: "P3 needs `MMCM_RST` = 1; the first run leaves it at 0"] [RAW-20261125-02: "S6 clears it, so a second run fails P3"]
The Aurora reset needs no lock gate only while the Si5394 is not re-programmed. as of 2026-10-27 [RAW-20261125-03: "true for power-on; false when SF1 re-runs"] [RAW-20261125-03: "That holds only while nobody re-programs the Si5394."]
Lesson e figure source is `e-reset-tree.dot`, status scratch. as of 2026-10-27 [RAW-20261125-03: "Figure source: `e-reset-tree.dot`. Status: scratch."]

## Register fields across a reset
**Decision (in findings.md, 2026-10-27):** Gate 1 G9 sets three field classes. [RAW-20261125-02: "Gate 1 G9 (Marco 2026-10-27): three classes (a) control: domain reset; (b) retained configuration: cold-only `rst_dsp_cfg`; (c) other configuration: software restores, RTL reset = fanout choice"]
Retention across a sat-type switch is open, owner Shlomi. as of 2026-10-27 [RAW-20261125-04: "owner Shlomi; not ruled"] [RAW-20261125-04: "retention across a sat-type switch"]
Marco's proposal is to decline retention. as of 2026-10-27 [RAW-20261125-04: "Marco's proposal: decline it"]
