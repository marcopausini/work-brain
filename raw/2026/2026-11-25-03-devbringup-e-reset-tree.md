# device-bringup lesson e — the reset tree, read from the sub-flows

Teach session for pm-inbox #1 / #3 (reset view). Non-normative. Tags as in lessons a–d: [FAD], [ADR], [MS] = repo claim, checked here, not trusted; [G1…G4], [D1…D3] = `_verify/` verdict files; [AMD doc §], [Si539x §] = primary source; [RTL file:line], [BD file:line] = as built on main 31f7315; [crm-b0] = `work/crm-phase1/teach/b-reset-inventory.md`; [I] = my inference. Findings: [findings.md](findings.md).

![reset tree from the sub-flows](e-reset-tree.png)

Figure source: `e-reset-tree.dot`. Status: scratch. Solid edge: hardware asserts the child. Red dashed edge: no hardware path; software must hold the child.

## The idea

**A reset is how a sub-flow sets its own block to its entry state** (lesson d, R-sub (3)). So the reset tree can follow the sub-flow graph: one entry reset per sub-flow, and a parent reset holds every child. [I]

FAD today builds the tree per clock domain: R7 "one reset per clock domain". [FAD §4.4.1 R7] This lesson tests the sub-flow view against the as-built resets and the FAD tree.

## Step 1 — the entry reset of each sub-flow

| SF | Entry reset (software asserts it) | Asserted by its parent? | Verdict | Ground |
|---|---|---|---|---|
| SF0 platform | `pl_resetn0` → `proc_sys_reset` → `rst_mgmt` | — (root) | built. Software can pulse it at runtime (EMIO GPIO[95], PMU GPO3); a PS-only reset pulses it too | [G1; DB-F1; UG1085 Ch 27, Ch 38; UG1137 Ch 12] |
| SF1 sysclk | none in the PL: Si5394 re-program over PS I²C | no | off-chip device; call level only (ruling 2026-10-27) | [D3 facts; plan Rulings] |
| SF2 rfclk | `clk_intf_rst` (register at 0xA002_F000, resets to 1) | yes: resets to 1 on `rst_mgmt` | built; **missing from the FAD inventory** | [BD ps_subsys.tcl:884; D3-6] |
| SF3 obg init | `RST_PMA` → `pma_init`; `LANE_RESET[i]` → `reset_pb` and the lane fabric | yes: `rst_aurora` ORs into all three | RTL exists, not wired into a top | [RTL obg_link.sv:245–247; D3-4] |
| SF4 rf init | `MMCM_RST` → no lock → `rst_dsp_ctrl`, `rst_rfdc_n`; tiles restart by driver | yes: `MMCM_RST` = 1 on `rst_mgmt` | not built (no crm) | [FAD §4.4.2 claim; ADR-0033 D3–D4 claim; D3-2] |
| SF5 config | none of its own: control bits reset on `rst_dsp_ctrl`; data fields open | yes: `rst_dsp_ctrl` | rule open (F3) | [FAD R3, R5 claim; DB-F8; G4] |

**Result:** where the parent is a PL reset, the hardware already holds the child (solid edges). Each sub-flow except SF1 and SF5 has exactly one software-assertable entry reset. [I]

## Step 2 — where hardware cannot hold the child (red edges)

SF1 is off-chip. When software re-programs the Si5394, no PL reset follows. [I]

- **SF1 → SF2, SF4.** Si5394 OUT3 is the LMK reference (lesson b). FAD already orders it for the sat-type switch: software sets `MMCM_RST` = 1 **before** the retune. [FAD §4.4.5 claim]
- **SF1 → SF3.** `clk_aurora_user` is the ODIV2 copy of the GTY refclk from Si5394 OUT0. [crm brief] FAD says this domain needs no lock gate because the refclk "runs whenever `ref_clk` is present". [FAD §4.4.2 claim] That holds only while nobody re-programs the Si5394. [I]
- A Si5394 input switch can be glitchless (inputs ≤ ±500 ppm apart). A profile change is a re-program. [Si539x §4.7.5 p.15; c1] So flag c4 decides this edge: a mode switch by input select can keep SF3; a mode switch by a new profile cannot. [I]

This gives one rule for the red edges (proposed):

> **R-hold.** Before software re-runs sub-flow k, it asserts the entry reset of every sub-flow below k. Then it re-runs k and the sub-flows below, in order. Where the parent is a PL reset, hardware already does the hold.

R-hold is the reset half of R-inv (lesson d). FAD §4.4.5 (sat-type switch) is one case of it. [I]

## Step 3 — the reset use cases (pm-inbox #3)

| Use case | Sub-flow re-run (R-inv) | Resets, in order | Who commands | FAD today |
|---|---|---|---|---|
| Power-on | SF0 → SF5 | all asserted from configuration; release `rst_mgmt` (FSBL) → `clk_intf_rst` = 0 → `RST_PMA`/`LANE_RESET` = 0 → `MMCM_RST` = 0 → lock → `rst_dsp_ctrl` | PS boot, then flow | matches, minus `clk_intf_rst` (DB-F15) |
| Sat-type switch | SF2 → SF4 → SF5 | `MMCM_RST` = 1, retune, tile restart, `MMCM_RST` = 0 | flow | matches [FAD §4.4.5] |
| Mode switch | SF1 → all below (profile change) or none (input select) | R-hold: `MMCM_RST` = 1, `RST_PMA` = 1 before SF1 | flow | "crm takes no action" [FAD §4.4.5]: holds only for input select |
| MMCM unlock (unplanned) | SF4 → SF5 | lock gate asserts `rst_dsp_ctrl`, `rst_rfdc_n` | hardware, then flow (oq-18) | matches; recovery flow later |
| Lane fault | SF3, one lane | `LANE_RESET[i]` (core + lane fabric) | flow | matches [RTL obg_link.sv:246–247] |
| Recovery of one block | that SF → below | its entry reset | flow | no gap: SF2, SF3, SF4 each have one |
| Global recovery / PS-only reset | SF0 → SF5 | `pl_resetn0` pulse | flow or PS reset | "no runtime pulse" is a choice, not a fact [DB-F1] |

**Result:** one rule pair (R-inv + R-hold) covers every use case. No use case needs a separate DSP soft reset: `MMCM_RST` is the SF4 entry reset. This answers crm-b0 open point 1. [I; crm-b0]

## Step 4 — the FAD rules against this view

| FAD rule / claim | Test | Verdict |
|---|---|---|
| R7 "one reset per clock domain" | `clk_intf_rst` is the `clk_intf` IP's own reset register (IP-internal, R6), `RST_PMA`/`LANE_RESET` drive Aurora IP pins (R6), `MMCM_RST` drives the MMCM pin: these are **entry controls**, not domain resets. `rst_rfdc_n` is the active-low copy of the `clk_dsp` reset (AXI exception) | **holds** (correction 2026-10-27: R7 = plugin `rtl-conventions` "each clock has exactly one reset"). Only real exception: the cold-only `rst_dsp_cfg` (Shlomi ruling, Backlog). Entry control → domain reset is the link to the flows |
| Inventory table (4 rows) | misses `clk_intf_rst`, `MMCM_RST` as a reset source, `LANE_RESET`, `RST_PMA` | incomplete [FAD §4.4.2 claim; crm-b0 lists them] |
| `rst_mgmt` = "`clk_mgmt` control logic" | it is the parent of every PL reset | misleading name (pm-inbox #3 F1, DB-F10) |
| "No runtime `pl_resetn0` pulse" | possible by software; happens on a PS-only reset | design choice (DB-F1). With R-inv it is the SF0 re-run |
| `rst_aurora` = `rst_mgmt` only, no lock gate | true for power-on; false when SF1 re-runs | holds under a condition FAD does not state (Step 2) |
| PG074: user logic reset from `sys_reset_out` (DB-F2) | obg_link sends `sys_reset_out` to a status bit only; it gates data by `channel_up` and resets lane fabric by `LANE_RESET[i]` | Raul's design choice; consistent with R6 if stated [RTL obg_link.sv:327, 387] |

## Step 5 — what stays open

- **Root name (F1).** Proposal shape: one name for the global PL reset, one name per sub-flow entry reset. The names themselves are a gate-1 ruling; check `notes/system/terminology/ruled-terms.md` first. [I]
- **Field-class rule (F3).** With R-inv, SF5 always rewrites the configuration after SF4. So a data field that resets is not wrong, only costly in fanout; a control bit (`ENABLE`, valid) must reset so the block stays quiet until SF5. [FAD R3, R5 claim; I] The generator resets every field today [G4; DB-F8].
- **Bridge start-up (DB-F4, peer).** The register bridge needs `rst_mgmt` asserted once before the first access. SF0 gives that at boot and on every `pl_resetn0` pulse. [peer verdict; I]
- **SF1 → SF3 hold for Raul.** `RST_PMA` = 1 holds the GT, but the obg_link register file and the mgmt ↔ aurora bridge reset only on `rst_aurora`. If `clk_aurora_user` glitches, only a global reset recovers them. [RTL obg_link.sv:895–897; D3-4; I]

## Flags for later (not ruled)

| # | Flag | Where it goes |
|---|---|---|
| e1 | Reset tree = sub-flow graph: one entry control per flow, one domain reset per clock (R7 kept) | gate 1 (reset view); crm-phase1 derives its rule from it |
| e2 | R-hold: software holds the children before it re-runs a sub-flow | gate 1, with R-inv (d1) |
| e3 | FAD inventory: add `clk_intf_rst`, `RST_PMA`, `LANE_RESET`, `MMCM_RST` as entry resets | finding DB-F18 |
| e4 | `rst_aurora` "no lock gate" holds only while the Si5394 is not re-programmed | finding DB-F19; links c4 (input select vs profile) |
| e5 | Mode switch: FAD "crm takes no action" holds only for an input-select switch | gate 1 with c4 |
| e6 | Global PL reset as the SF0 re-run (recovery of last resort); after a PS-only reset the flow runs SF0 → SF5 | gate 1 (pm-inbox #3 F2) |
| e7 | obg_link register file and bridge on a `clk_aurora_user` glitch | Raul |

## Check question

During a sat-type switch, why must software set `MMCM_RST` = 1 before it re-programs the LMK and LMX, and not after?

Answer: no hardware path goes from `clk_intf` to the DSP MMCM (red edge). If the retune comes first, the MMCM input moves while `rst_dsp_ctrl` is released, so the DSP logic runs on a bad clock until the lock drops. Holding SF4 first is R-hold. [FAD §4.4.5; I]
