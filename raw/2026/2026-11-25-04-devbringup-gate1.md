# device-bringup — gate 1 decision briefs

First-run step 2 of `/topic`: the open points that shape the plan. Non-normative. Ground: lessons [a](teach/a-power-on.md)–[e](teach/e-reset-tree.md), [findings.md](teach/findings.md). Scope test (handoff §Scope) applied: only points that PS software, DV or fpga-design need are asked here; the rest is parked at the end with its owner.

Answer per card: accept / change / park. Partial answers are fine.

Merged on the way (generalize first): a1 (S7/S8 order) and b1 (one device-step shape) are cases of G1; e5 (mode switch) is a case of G7.

---

## G1 — One contract for every sub-flow (d1: R-sub + R-inv)

**Decide:** do all bring-up sub-flows follow one contract and one invalidation rule?
**Recommendation:** accept; it makes every sub-flow CLI-callable and re-runnable with no per-flow rule.
**Impact if accepted:** swf-sfu-01 0.3 = a chain of `invoke` steps; each child SWF gets §2 "check of the sub-flows above", an entry step, and a §4 that is also callable as `check`. swf-rf-if-02-oq-16 closes (the flow checks its own §4).

**Context** — Milestone 1 starts each function by a manual CLI command [meeting M7]. A sub-flow run alone cannot trust that the one before it ran.

**Now** — swf-sfu-01 is one sequence S1–S11; preconditions are "out of band" or "by reference" ([swf-sfu-01 §2, §4](../../../sfu-wt/mp-device-bringup/arch/flows/swf-sfu-01-device-bringup.md)). Per-case order notes: S7 before S8 (primary only, [swf L105–110]); no Si5394 lock wait ([swf L113]).

**Proposal** ([lesson d Step 3](teach/d-m1-cut.md)):
- **R-sub.** Each sub-flow (1) takes every parameter as an argument; (2) at entry runs the `check` of each sub-flow above it; (3) sets its own block to its entry state; (4) checks its postconditions at the end, also callable as `<sf> check`.
- **R-inv.** A run of sub-flow k invalidates every sub-flow below k; the caller re-runs them in order.
- Device steps take one shape: `configure → wait lock (deadline) → typed failure` (b1).
- S7/S8 (a1): in secondary mode SF3 and SF4 are independent (both below SF1); the order is no longer a rule.

**What you sign** — the contract shape. Deadlines (oq-12), failure names (oq-8) and CLI syntax stay open.

---

## G2 — Split the clock setup: SF1 sysclk and SF2 rfclk (d2; handoff open point)

**Decide:** one sub-flow for all three clock devices, or Si5394 apart?
**Recommendation:** two sub-flows in one SWF (swf-sfu-03): SF1 `sysclk <mode>` (Si5394), SF2 `rfclk <sat type>` (LMK04821 + LMX2594).
**Impact if accepted:** swf-sfu-03 has two entry points; swf-sfu-01 S3 → `invoke sysclk`, S4–S6 → `invoke rfclk`. The sat-type switch re-runs SF2 only and keeps the link up.

**Context** — The clock mode changes only the Si5394 [lesson c d1]. The satellite type changes only the LMK/LMX parameter set (`rfx-clock-setup` args) [`_verify/d2` D2-1]. The two are separate inputs with separate consumers.

| Option | For | Against |
|---|---|---|
| A one sub-flow (S3–S6) | one CLI command | sat-type switch re-programs the Si5394 → moves `clk_aurora_user` → link drop (ruling: link stays up) |
| **B two sub-flows, one SWF** | each input has one owner; sat-type switch = SF2 → SF4 → SF5 | two CLI commands |
| C two SWFs | — | the bus differs (PS I²C vs `clk_intf`), but the call shape is the same: no reason for two files |

**What you sign** — the cut. Call names come from the phase-1 flow-intake.

---

## G3 — R-ref: wait for the Si5394 lock before the RF chain (c1)

**Decide:** does SF1 gate on the Si5394 lock (secondary mode)?
**Recommendation:** yes: SF1 ends only when the Si5394 is locked to the 10 MHz; on deadline, typed failure.
**Impact if accepted:** swf-sfu-01 "No lock wait on the System Clock Generator" ([swf L113](../../../sfu-wt/mp-device-bringup/arch/flows/swf-sfu-01-device-bringup.md#L113)) is reversed for secondary mode. SF1 needs a Si5394 lock read: none exists today (`rfx-clock-setup` reads LMK/LMX only [`_verify/d2` facts]) → a request to PS software; swf-sfu-01-oq-9 stays open until then.

**Context** — If SF2 starts while the Si5394 still acquires the 10 MHz, OUT3 (the LMK reference) moves under the LMK, LMX and tiles [Si539x §4.4 p.9–11; lesson c].

**Now** — Si5394 state is "reported, not gated" ([swf L113]).

**Proposal** — R-ref: the RF chain starts only after the Si5394 reaches its final reference state. Primary mode keeps a marked stub (milestone 1 = secondary, ruling c5).

**What you sign** — the gate in secondary mode. Primary-mode policy (abort vs continue in free-run) stays open.

---

## G4 — Boot image vs flow: who programs the clocks? (d3)

**Decide:** does the flow program the clocks (`run`), or only check what the boot image did (`check`)?
**Recommendation:** B — the flow owns `run` and `check`; the boot steps are an optional head start that no precondition relies on.
**Impact if accepted:** SF1/SF2 `run` call the image's tools at call level with explicit arguments (ruling 2026-10-27: register sequences stay in the image). The sat type stops coming from the kernel cmdline `rfx_sat_mode=` (PetaLinux/U-Boot specific) → OS-neutral (handoff open point Yocto). Requests to PS software: lock exit codes checked; `EXT_V1` on main.

**Context** — The image already runs `rfx-clock-setup` and configures the Si5394 at boot, and ignores the lock results [`_verify/d2` D2-1, D2-2]. A sat-type switch needs a `run` anyway.

| Option | For | Against |
|---|---|---|
| A flow checks only | no double programming | sat-type switch impossible from the flow; parameters hidden in the image config |
| **B flow runs + checks; boot optional** | one place for the parameters; works on Yocto; re-runnable | clocks programmed twice at power-on (harmless if SF4 holds `MMCM_RST` = 1) |

**What you sign** — the ownership. The milestone-1 image content (autostart on/off) is PS software's call.

---

## G5 — `rf init` starts by setting `MMCM_RST` = 1 (d4)

**Decide:** does SF4 set its own entry reset, so it can run again?
**Recommendation:** accept: entry step `crm.set_mmcm_rst(1)`, then the existing swf-rf-if-02 sequence.
**Impact if accepted:** swf-rf-if-02 P3 becomes a step (DB-F16). Each re-run clears the DSP configuration → SF5 runs again (R-inv). crm keeps the bit; the flow calls it. Open point to crm-phase1.

**Context** — P3 needs `MMCM_RST` = 1; the first run leaves it at 0 ([swf-rf-if-02 L40](../../../sfu-wt/mp-device-bringup/arch/flows/swf-rf-if-02-rfdc-init.md#L40), S6). PG269 allows a tile restart at any time (p.174) [`_verify/d1` D1-2]; a new process can attach to running tiles [D1-5].

**What you sign** — the entry step. Note: SF4 is not runnable on today's bitstream (no crm, rf_if, RFdc RTL on main [`_verify/d3`]).

---

## G6 — The reset view: one entry reset per sub-flow + R-hold (e1, e2; pm-inbox #3)

**Decide:** does the brief state the reset tree per sub-flow, with one hold rule?
**Recommendation:** accept as the reset view of this flow; the FAD inventory changes through findings DB-F18/F19 (fpga-arch), and crm-phase1 derives its reset rule from it. R7 stays (correction 2026-10-27: see Now).
**Impact if accepted:** swf-sfu-01 0.3 lists per sub-flow: entry reset, who commands it, what it holds below. FAD changes go to fpga-arch (not this topic's rows). Answers crm-b0 open point 1: no separate DSP soft reset.

**Context** — A reset is how a sub-flow sets its entry state. Where the parent is a PL reset, hardware already holds the child; under the Si5394 it does not [lesson e Steps 1–2].

**Now** — FAD R7 "one reset per clock domain" ([FAD L1071](../../../sfu-wt/mp-device-bringup/arch/fad/FAD.md#L1071)); R7 = plugin `rtl-conventions` "each clock has exactly one reset", and it holds: the flow entry resets (`clk_intf_rst`, `RST_PMA`, `LANE_RESET[i]`, `MMCM_RST`) are IP or pin controls (R6), not domain resets. Correction of lesson e Step 4 (first version said R7 was contradicted).

**Proposal:**
- One entry reset per sub-flow: SF0 `pl_resetn0`→`rst_mgmt`; SF2 `clk_intf_rst`; SF3 `RST_PMA`, `LANE_RESET[i]`; SF4 `MMCM_RST`; SF1 none (off-chip); SF5 none (restored by software).
- **R-hold.** Before software re-runs sub-flow k, it asserts the entry reset of every sub-flow below k.
- Use cases (power-on, sat-type switch, mode switch, MMCM unlock, lane fault, one-block recovery, global recovery): [lesson e Step 3](teach/e-reset-tree.md) table.
- Names (F1): one name for the global PL reset, one per entry reset. Proposed in phase 2 `/write`, checked against ruled-terms.

**What you sign** — the view and R-hold. Names, and the FAD text, come later.

---

## G7 — Si5394 call boundary and the mode switch (c4, e5)

**Decide:** fix now how SF1 selects the mode (one profile + input select, or two profiles)?
**Recommendation:** park to the primary-mode phase; swf-sfu-03 states only "SF1 configures the Si5394 for mode m".
**Impact if accepted:** milestone 1 (secondary only) is not blocked. The choice later decides whether a mode switch keeps the link (input select is glitchless ≤ ±500 ppm; a profile change is not) [Si539x §4.7.5; DB-F19].

**Context** — The image uses two profiles (`EXT_V1`, `CPRI_V3`) [`_verify/d2` D2-2]. FAD says "crm takes no action" at a mode switch [FAD §4.4.5]; that holds only for an input select.

**What you sign** — the park, and the open point in swf-sfu-03.

---

## G8 — Global PL reset and PS-only reset (e6; pm-inbox #3 F2)

**Decide:** what does the flow do with `pl_resetn0` at runtime?
**Recommendation:** no milestone-1 sub-flow pulses `pl_resetn0`; one rule: after any `pl_resetn0` assertion (boot, PS-only reset, subsystem restart), the caller runs SF0 → SF5.
**Impact if accepted:** DB-F1 resolves as "design choice: not used by the flow"; the PS-only-reset `[TBD]` in FAD §4.4.2 gets its answer from the flow side. A global recovery CLI can come later as an SF0 re-run.

**Context** — Software can pulse `pl_resetn0` (EMIO GPIO[95], PMU GPO3), and a PS-only reset pulses it anyway unless PMUFW `REMOVE_GPIO_FROM_NODE_RESET_INFO` [DB-F1; UG1085 Ch 27, 38; UG1137 Ch 12].

| Option | For | Against |
|---|---|---|
| **A not used; full chain after any assertion** | simple; covers the PS-only case | no PL-wide recovery without a reboot |
| B a `platform reset` CLI now | recovery without a reboot | needs PS-side ownership of EMIO GPIO; not in the milestone-1 scope |

---

## G9 — Register fields across a reset (pm-inbox #3 F3) — v2 after the PM pointer

**Decide:** confirm the existing Shlomi ruling as the behaviour rule, in three field classes tied to the reset tree?
**Recommendation:** accept: (a) control bits reset with their flow's entry reset; (b) retained configuration resets only on a cold reset (`rst_dsp_cfg`); (c) all other configuration is restored by software after its flow's entry reset, whether the RTL resets it or not.
**Impact if accepted:** the flow relies on survival only for class (b). A sat-type switch or an `rf init` re-run keeps class (b) and loses (a) and (c). The flow works whatever CW-9 decides. FAD R5 wording, `rst_dsp_cfg` in the FAD tree, and CW-9 go to fpga-arch (findings DB-F20).

**Context** — Three sources exist; the PM found them (2026-10-27):
1. In arch/: FAD R5 "Register fields get an INIT value at FPGA configuration, not a reset" ([FAD L1069](../../../sfu-wt/mp-device-bringup/arch/fad/FAD.md#L1069), L1081, L1315; [ADR-0024 L84](../../../sfu-wt/mp-device-bringup/arch/adr/0024-control-plane-cdc.md#L84)). Applied: cw_inject `FREQ`, `GAIN` keep their values across `rst_dsp_ctrl` ([cw_inject.md L296](../../../sfu-wt/mp-device-bringup/arch/modules/cw_inject.md#L296)).
2. Not in arch/: Shlomi ruling 2026-10-06 ([sat-switch-retention.md L22–31](../../notes/system/sat-switch-retention.md)). Keep across a sat-type switch: RF port selection and debug configuration. Everything else in the DSP domain resets; PS reconfigures. Mechanism: a cold-only reset `rst_dsp_cfg` (`pl_resetn0` only) on the retained blocks (L33–45). Arch changes still open: todo.md L81, L145.
3. Open: CW-9 (todo.md L82): what must survive `rst_dsp_ctrl`; the generator resets every field (DB-F8), R5 says no field resets.

**How it fits the reset tree (lesson e)** — class (b) hangs from SF0 (cold reset), not from SF4. So `MMCM_RST` = 1 (G5) does not touch it. Class (a) and (c) hang from SF4.

| Class | Examples | Reset | After an `rf init` re-run / sat-type switch |
|---|---|---|---|
| (a) control | `ENABLE`, valid, armed, FSM-facing triggers | `rst_dsp_ctrl` (R3) | reset → block quiet until software enables |
| (b) retained configuration | `rf_if` `PORT_MODE`, `PORT_DEBUG_CFG`, debug routing | `rst_dsp_cfg` (cold only) | kept |
| (c) other configuration | gain, Doppler, NCO words, cw_inject `FREQ`/`GAIN` | INIT-only or reset: fanout choice | restored by software (R-inv) |

**Conflicts (to fpga-arch, not ruled here)** — FAD R5 "never reset" vs the generator; cw_inject.md L296 (`FREQ`/`GAIN` survive) vs the Shlomi list (cw_inject resets). Class (c) makes the flow safe under both answers.

**What you sign** — the three classes and that the flow restores class (c). The class (b) list stays the Shlomi list; its arch/ entry stays a Backlog row.

---

## G10 — Reset names (pm-inbox #3 F1; DB-F10)

**Decide:** one naming rule for the PL resets, and the names it gives.
**Recommendation:** rule N (below), with option R2 for the root: `rst_pl`.
**Impact if accepted:** names go to the PM for `ruled-terms.md`; the sweep of FAD (about 90 uses), crm MS, top RTL and BD is the later `apply-terms` topic, not this one. New text in this topic (swf-sfu-01 0.3, swf-sfu-03/-04) uses the new names.

**Context** — Two kinds of reset meet in the flow (G6):
- **Domain reset:** one net per clock, from one `sync_reset` (FAD R7; plugin `rtl-conventions` "each clock has exactly one reset"; name form `rst_<domain>`, AMD AXI ports `*_aresetn`).
- **Entry control:** the bit or pin a flow uses to set its entry state (`MMCM_RST`, `clk_intf_rst`, `RST_PMA`, `LANE_RESET[i]`). These are register fields or IP pins; their owners name them. Not renamed here.

**Now — the problems:**
1. `rst_mgmt` sounds like "the `clk_mgmt` logic reset", but it is the parent of every PL reset; its assertion resets the whole PL (pm-inbox #3 F1).
2. The BD port `pl_resetn` (`proc_sys_reset` `peripheral_aresetn`) takes the PS pin name `pl_resetn0`: two nets, one name (DB-F10; `prj/bd/ps_subsys.tcl:762–767`).
3. Names mix three schemes: by clock (`rst_mgmt`), by clock + class (`rst_dsp_ctrl`, `rst_dsp_cfg`), by consumer (`rst_rfdc_n`), by IP (`rst_aurora`, clock is `clk_aurora_user`).

**Rule N (proposed, generalize first):**
- N1. Domain reset of `clk_<d>` = `rst_<d>` (active-high, R1).
- N2. A second reset in one domain exists only by ruling and takes a suffix for **what asserts it**: `_cold` = asserts on the global PL reset only (the retained class (b), G9).
- N3. Active-low copy at an AMD AXI port = `<d>_aresetn` (rtl-conventions AXI exception). No other `_n` reset names.
- N4. The root (global PL reset) has its own name. Vendor pins keep vendor names (`pl_resetn0`, `pma_init`, `reset_pb`, `s_axi_aresetn`).

**Root options:**

| Option | Root | `clk_mgmt` logic | For | Against |
|---|---|---|---|---|
| R1 keep | `rst_mgmt` + a glossary line "also the PL root" | `rst_mgmt` | no rename | F1 stays: the name hides the scope |
| **R2 rename** | `rst_pl` (`proc_sys_reset` output, in `clk_mgmt`) | takes `rst_pl` directly | the name says what it does; one net, one name | N1 has one exception: `clk_mgmt` has no `rst_mgmt` |
| R3 two nets | `rst_pl` | own `sync_reset` → `rst_mgmt` | N1 without exception | one more bridge stage for no function; `proc_sys_reset` already releases in `clk_mgmt` |

**Names under rule N + R2:**

| Today | Proposed | Why |
|---|---|---|
| `pl_resetn0` (PS pin) | `pl_resetn0` | vendor (N4) |
| BD port `pl_resetn` | `mgmt_aresetn` | N3; ends the clash with the PS pin (DB-F10) |
| `rst_mgmt` | `rst_pl` | R2: global PL reset |
| `rst_mgmt_n` | `mgmt_aresetn` | N3 |
| `rst_dsp_ctrl` | `rst_dsp` | N1: the one warm reset of `clk_dsp` |
| `rst_dsp_cfg` (notes only) | `rst_dsp_cold` | N2: named by trigger, not by field class |
| `rst_rfdc_n`, `rst_dsp_ctrl_n` | `dsp_aresetn` | N3: the AXI4-Stream ports of the RFdc take it |
| `rst_aurora` | `rst_aurora_user` | N1: clock is `clk_aurora_user` |

**What you sign** — rule N, the root option, and the table as the proposal to the PM. The rename work is not in this topic.
**Open** — `rst_dsp_data` stays "does not exist" (R4). If a domain later needs a lock-independent second reset, N2 gives it a trigger suffix.

**Ruled 2026-10-27 (iteration 2; supersedes rule N and the table above):**

| Rule | Text |
|---|---|
| N1 | Domain reset of `clk_<d>` = `<d>_rst`, active-high (AMD port order: scope first, as `peripheral_reset`). |
| N2 | One reset per clock domain. No second reset in a domain. A field that must survive a domain reset lives in the parent domain (same rule as `MMCM_RST` in `clk_mgmt`). |
| N3 | Active-low form = `<d>_aresetn`, only at AMD AXI ports, inverted at the port (plugin `rtl-conventions` AXI exception). Prose and figures use `<d>_rst`. |
| N4 | Vendor pins keep vendor names (`pl_resetn0`, `pma_init`, `reset_pb`, `s_axi_aresetn`). |

| Today | Ruled |
|---|---|
| `rst_mgmt` | `pl_rst` (root; `clk_mgmt` logic takes it directly) |
| BD port `pl_resetn`, `rst_mgmt_n` | `pl_aresetn` |
| `rst_dsp_ctrl` | `dsp_rst` |
| `rst_rfdc_n`, `rst_dsp_ctrl_n` | `dsp_aresetn` (AMD ports only) |
| `rst_aurora` | `aurora_user_rst` |
| `rst_dsp_cfg` (notes only) | dropped |

Names in `notes/system/terminology/ruled-terms.md` §8a rows 44–51 (sfu-local 01da0cc). Clock names `clk_<d>` unchanged; rename question for `apply-terms`.

**Open point (owner Shlomi; not ruled):** retention across a sat-type switch. Marco's proposal: decline it (every field resets on its domain reset; PS restores `PORT_MODE` from NV, re-issues debug config). Until Shlomi answers, option C stands as the fallback (retained fields on `clk_mgmt`, `sync_quasi_static` into `clk_dsp`). Either outcome keeps N2 (one reset per clock domain). Condition if declined: an unplanned MMCM unlock also clears config; PS detects it and restores (oq-18). Ask: Marco (PM START HERE).

---

## Parked (not asked; owner)

| Item | Owner |
|---|---|
| c2 `CLK_MASTER_SEL` step (primary mode) | primary-mode phase; Raul for swf-obg-link-01 |
| d8 image: `EXT_V1` on main, `bpms-rfdc` vs SF4, lock exit codes, 3932 MHz constant | PS software (Bikas) |
| d9 sat type from kernel cmdline | PS software (Bikas); resolved for the flow by G4 |
| d10 "5 PRBS" vs 4 lanes; `RST_PMA` and the CSR clock; DB-F17; e7 | Raul |
| DB-F1…F19 FAD/ADR/MS text | fpga-arch, via findings.md |
| OQ triage oq-1…19 (close / keep / park) | phase 1, after the clock-setup flow-intake |
