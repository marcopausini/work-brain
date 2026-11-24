---
id: decision--datapath-dataflow-control
doc_type: decision-note
project: fpga-arch-mentor
status: draft
topics: [dsp-datapath, enable-fsm, stream-states, frame, tready-scope, sat-switch]
supports: [glossary.md, streaming_bus.md, "FAD §3.1", "FAD §3.2", "FAD §4.4.1", "FAD §12", register_bus.md, rf_if.md]
version: 0.7
created: 2026-09-10
updated: 2026-09-10
---

> Non-normative decision note. Ratified interactively with the engineer.
> Not a source of truth; not citable in arch/; never handed to fpga-arch as a
> paste — carried as understanding, re-grounded via arch-hardening-kit.

# SFU DSP-Datapath Dataflow Control

## Summary / Scope

Specifies how data flows through the SFU DSP datapath in both directions (DL, UL) across three regimes: power-up to steady state, steady-state operation, and a satellite-switch transition. Settles the FRAME unit of granularity (§1.1), the DSP-datapath stream-state vocabulary (§1.2), `tready`/backpressure scope (§1.3), the shared per-module ENABLE lifecycle FSM (§1.4), `ENABLE`'s reset-defensive behavior (§1.5 — a correct R3 control-path classification, not an exception to R5), and the downstream-first sequencing that governs both power-up (§1.6) and sat-switch (§1.7) across the whole chain. Deliberately leaves per-module WAIT_FIRST-exit/FLUSH-exit specifics to the `band_gain`/`band_doppler`/`filter_bank`/`bins_sel` MSs (not yet authored — this note is what they ground against) and leaves the full sat-switch flow beyond `ENABLE` sequencing (clock/RFDC retune, timing, sys-arch coordination) to a follow-on note. Also leaves per-signal timing, register bit-widths, and RTL implementation to the MS/ICD layer.

## 1. Decisions

### 1.1 FRAME

**Decision.** FRAME is the SFU DSP-datapath's unit of processing granularity — the block size the Filter-Banks' DFT (Analysis) and IDFT (Synthesis) convert between frequency bins and time-domain samples. Every DSP-datapath AXI4-Stream marks a FRAME's last beat with `tlast`. The term names the same logical unit on both sides of the Filter-Bank conversion: a frequency-domain FRAME (payload bins) and a time-domain FRAME (samples). FRAME is distinct from OBG-Frame, the transport container (Header, Payload-Bins, Tracker-bins, CRC) that carries a frequency-domain FRAME — as its Payload-Bins — between DCU and SFU over the Aurora lanes.

**Why.** The Filter-Bank block size is the one quantity that fixes what "a unit of data" means across the chain; every downstream ENABLE/FSM concept (RUN, DRAIN, the WAIT-exit trigger) is defined against a FRAME boundary, not an arbitrary beat count. "Frame" is kept for both the payload content and the transport container rather than renamed — they're structurally distinct (data unit vs. container), Filter-Bank literature already overloads the word this way, and context disambiguates.

### 1.2 Stream states — ACTIVE / MUTE / VOID

**Decision.** The DSP-datapath AXI4-Stream carries three stream states. ACTIVE is default: both `tvalid` and `tdata` are driven by the module's own logic, unforced — a module naturally producing `tvalid=0` or `tdata=0` is still ACTIVE. MUTE and VOID are overrides, exclusive to `rf_if`, replacing what the natural logic would otherwise drive: MUTE forces `tvalid=1, tdata=0`, applied to the RF-DAC-facing stream; VOID forces `tvalid=0` (`tdata` don't-care), applied to the RF-ADC-facing stream on the PL side. No other module in the chain forces either state.

**Why.** The RFDC converts continuously once enabled, independent of what the DSP datapath is doing, so `rf_if` needs a way to hold each RFDC-facing stream at a defined value while the datapath isn't yet producing real data. Naming that override MUTE/VOID — distinct from ACTIVE's natural `tvalid=0`/`tdata=0` — keeps "the datapath produced this" from being confused with "`rf_if` forced this because the converter can't stop."

### 1.3 `tready` scope

**Decision.** Every DSP-datapath module, as sink on its own inputs, ties `tready` to `1` — a stall there is a fault, never a flow-control event. The one place a module's *output* meets real backpressure is `bins_sel_ul` → `obg_link`: `obg_link`, as consumer on that boundary, may deassert `tready` to throttle `bins_sel_ul`'s egress. This is a separate, output-side contract; it does not relax the input-side rule above, including for `bins_sel_ul` itself, whose own input (from `rf_if.UL`) is tready-tied-high like every other module input.

**Why.** The RFDC and the interior DSP chain run at a fixed rate with nothing for `tready` to throttle, so every module's input ties it high and `ENABLE` — not `tready` — is what marks that module committing its input. `bins_sel_ul`'s egress to `obg_link` is the one real rate mismatch in the datapath (Aurora/OBG cadence vs. DSP chain pace), so it's the one output port where backpressure does work — a fact already established independently (FAD §3, dataflow) of the input-side rule (FAD §3.1). This decision only makes explicit that the two coexist without conflict, so RUN's "continuous `tvalid`" invariant (pending, §1.4) is read correctly as input-side only.

### 1.4 Shared ENABLE FSM — IDLE / WAIT_FIRST / RUN / WAIT_LAST / FLUSH

**Decision.** One `ENABLE` field drives one five-state FSM. Every DSP-datapath module (`bins_sel`, `filter_bank`, `band_gain`, `band_doppler`, `rf_if`) instantiates it once per `ENABLE` field it carries — `rf_if` carries two (`ENABLE.DL`, `ENABLE.UL`), every other module carries one. `obg_link` has no instance; it gates on `channel_up`, untouched by this decision.

```
IDLE       --ENABLE 0->1-->     WAIT_FIRST
WAIT_FIRST --RUN trigger-->     RUN
WAIT_FIRST --ENABLE 1->0-->     IDLE
RUN        --ENABLE 1->0-->     WAIT_LAST
WAIT_LAST  --own input tlast--> FLUSH
FLUSH      --own output tlast--> IDLE
```

`ENABLE 0->1` is accepted only from IDLE. `ENABLE 1->0` is accepted from WAIT_FIRST (direct return to IDLE) and from RUN (via WAIT_LAST/FLUSH) — nowhere else.

| State | `ENABLE` | Input | Interior-module output | `rf_if` RFDC-seam output |
| --- | --- | --- | --- | --- |
| IDLE | 0 | discarded | gap | MUTE (DAC) / VOID (ADC)¹ |
| WAIT_FIRST | 1 | discarded until RUN trigger | gap | MUTE / VOID¹ |
| RUN | 1 | committed | ACTIVE | ACTIVE |
| WAIT_LAST | 0 | still committed, until this module's own input `tlast` | ACTIVE, unchanged from RUN | ACTIVE |
| FLUSH | 0 | refused — no new frame starts | ACTIVE until this module's own output `tlast`, then gap | ACTIVE, then MUTE/VOID¹ |

¹ LB-5 loopback chain: ACTIVE throughout every state — ADC feeds DAC directly, so this port sits outside the FSM's MUTE/VOID rule entirely.

WAIT_FIRST's exit (the "RUN trigger") and FLUSH's own-output-`tlast` timing are both chain-position/pipeline-latency-dependent — pending decisions (§1.6/§1.7 territory), not fixed here.

**Why.** WAIT_FIRST and WAIT_LAST are control-plane bookkeeping, not new wire behavior: WAIT_FIRST's wires read exactly like IDLE's (nothing committed yet), WAIT_LAST's read exactly like RUN's (still committed) until that module's own input ends. Splitting them out is what lets `ENABLE 0->1` and `1->0` each pin to exactly one state — every module in a direction can receive its disable write before its own upstream neighbor actually goes quiet, so the eventual stop reads as an expected `tlast`, not an unexpected stall (which RUN's continuity invariant, §1.3, would otherwise flag as a fault).

FLUSH is where the wire behavior genuinely changes: output keeps running, finishing whatever's already committed, while input is refused. This is real everywhere, not a formality — every module carries some pipeline latency, so every module spends real cycles here, even if that's as few as one for a near-combinational stage and many for `bins_sel_dl`'s multi-step internal sequence. The FSM only fixes the shared shape; how long FLUSH lasts, and what specifically ends it, is per-module.

WAIT_FIRST's own `ENABLE 1->0` returns straight to IDLE rather than detouring through WAIT_LAST/FLUSH: nothing has been committed yet, so there is nothing to protect or finish. Routing it through RUN first, only to leave again immediately, would cost a full frame's transit for no reason.

### 1.5 `ENABLE` reset-defensive behavior

**Decision.** `ENABLE` resets to 0 on `rst_dsp_ctrl`, same as the shared FSM's own state — both live in `clk_dsp`, the same domain as the reset itself, so this is an ordinary same-domain reset, no crossing involved. This is a control-path register under FAD R3 (which permits resetting "FSM state, free-running counter, sticky flag, CDC FIFO pointer, config valid/pending bit, or safety/observability"), not a configuration field under R5 — `ENABLE` is the direct commit-gate input to §1.4's FSM, functionally inseparable from the state it drives. It applies identically to `ENABLE` on all five DSP-datapath modules.

**Why.** `rst_dsp_ctrl` can assert autonomously on MMCM lock loss, independent of software — a stale `ENABLE=1` surviving next to a freshly-IDLE FSM (the FSM always resets, unconditionally) would misread as a fresh enable and jump straight to WAIT_FIRST with no software action at all. `ENABLE` has to reset with the FSM it drives, not separately from it.

Classifying it as R3 control-path rather than R5 configuration is what makes this a correct classification, not an exception to be granted: R5's "configuration fields are INIT-only" (reaffirmed by ADR-0024 C3) targets fields meant to survive a restart — `PORT_SEL`/`DAC_SRC`, R5's actual examples, are explicitly NV-restored via `nv_cfg` for exactly that reason. `ENABLE` is explicitly meant *not* to survive a restart. Once correctly classified, no rule is being overturned; R5 never governed it in the first place.

*Correction from the prior pass:* the CDC-cost driver and the `register_bus` row 8 citation were both wrong. ADR-0024 places every mixed-domain block's registers — `rf_if`'s included — in the block's own core clock behind the AXI4-Lite bridge (`rf_if.md`: "Registers live in `clk_dsp` behind the bridge"), so `ENABLE` and `rst_dsp_ctrl` share a domain; no crossing exists to build. `register_bus` row 8 is scoped to `clk_mgmt`-only blocks (e.g. `crm`), not mixed-domain ones — row 9 is the relevant row, and it already states core-clock registers take the core-clock reset. This is no longer a fork needing a new ADR; it's a plain application of R3, and the only remaining edit is fixing `rf_if.md`'s own "exception to R5" framing to cite R3 instead.

### 1.6 Power-up enable order

**Decision.** At power-up, and after any full re-enable cycle, a direction's DSP-datapath modules are enabled downstream-first, one at a time: nearest the RFDC first, working upstream to that direction's true source — `bins_sel_dl` last on DL, `rf_if.UL` last on UL. Only once every module in the direction holds `ENABLE=1` (all sitting in WAIT_FIRST) does enabling the source start real data moving; the first real frame then cascades downstream, each module flipping WAIT_FIRST→RUN in turn as it arrives. DL and UL are independent — neither direction's order or timing constrains the other.

**Why.** A module enabled ahead of its own upstream neighbor sits harmlessly in WAIT_FIRST: anything not yet enabled upstream is still in IDLE, producing only a natural gap (§1.4), never real data — so there's no window where a module could receive or misread a frame before it's ready for one. This is the existing downstream-first `ENABLE` order (FAD §3.1); §1.4's FSM is what makes explicit *why* that order is safe rather than merely conventional.

### 1.7 Sat-switch disable and re-enable sequencing

**Decision.** A sat-switch disables a direction's modules in the same downstream-first order used at power-up (§1.6) — not reversed. Software writes `ENABLE=0` to every module in a direction before that direction's true source produces its own last frame. Each module thus already holds `ENABLE=0` (WAIT_LAST) before its input could otherwise go quiet on it unexpectedly. The source is disabled last; its own last frame — ending at its own input `tlast` — cascades downstream exactly like an ordinary frame, and each module reaches IDLE via WAIT_LAST→FLUSH in turn. Only once every module in both directions is IDLE does software proceed with the clock/RFDC restart (`rf_if.md`'s existing 5-step sequence, `crm`→PLL/MMCM relock→resets release); re-enabling afterward is the ordinary power-up procedure (§1.6), unchanged.

`obg_link` is not part of this sequencing — it keeps running on `channel_up` throughout, unaware of the DSP-side shutdown. On DL, it keeps delivering OBG frames to a `bins_sel_dl` that has already reached FLUSH/IDLE; those are discarded — the already-established mechanism (ADR-0023 D5: sat-switch discard at the `bins_sel_dl` ingress is by enable/flush, never backpressure), not new behavior. On UL, `obg_link` simply stops receiving new frames once `bins_sel_ul` reaches IDLE — a legal gap on that boundary (§1.3), not a fault.

**Why.** Mirror of §1.6's reasoning, run in the shutdown direction: RUN's continuity invariant (§1.3) means a module that stops receiving input without first being told to expect it reads that as an unexpected stall — a fault, not a graceful stop. Downstream-first disable guarantees every module already holds `ENABLE=0` (expecting quiet) before its upstream neighbor could plausibly produce that quiet. Disabling the source first instead would leave every downstream module still in ordinary RUN when its input unexpectedly stops — exactly the fault this ordering avoids.

*Scope.* This is the `ENABLE`-sequencing slice of sat-switch only — the FAD §12 SWF-001 flow (clock/RFDC retune, timing budget, sys-arch coordination) carries no real content yet and is the next topic in this note series. §1.7 is what that future work grounds against for the DSP-datapath portion; it doesn't pre-empt it.

## 2. Arch mapping

| Decision | Destination | What lands there | Action |
| --- | --- | --- | --- |
| 1.1 | `glossary.md` | FRAME entry — definition, distinguished from OBG-Frame | new |
| 1.2 | `glossary.md` | ACTIVE / MUTE / VOID entries — stream-state vocabulary | new |
| 1.2 | `streaming_bus.md` | stream-state definitions (ACTIVE/MUTE/VOID), MUTE/VOID scoped to `rf_if` | new |
| 1.3 | FAD §3.1 | clarifying cross-reference next to the "`tready` tied high" sentence, pointing to §3's existing `bins_sel_ul`/`obg_link` exception | edit |
| 1.4 | FAD §3.1 | WAIT/RUN/DRAIN state model and transition table, added to the existing per-stage `ENABLE=0` table | edit |
| 1.4 | FAD §3.2 | forward-reference: IDLE and WAIT both resolve to this section's existing boundary-class table, unmodified | edit (pointer only) |
| 1.6 | FAD §3.1 | mechanism rationale added to the existing "Enable order" paragraph — the rule itself is unchanged | edit |
| 1.6 | FAD §12 (Power-on bring-up flow) | datapath-enable step content for the currently placeholder "planned" flow row | new |
| 1.7 | FAD §12 (Sat-switch / SWF-001) | `ENABLE`-sequencing slice of the sat-switch flow (downstream-first disable + discard cross-reference) — SWF-001's existing placeholder carries no real content to edit | new |
| 1.5 | FAD §4.4.1 | clarifying note: `ENABLE` is R3 control-path, not R5 configuration — no change to either rule's text, just `ENABLE`'s classification under them | edit |
| 1.5 | `rf_if.md` §Register map | close the existing `[ASSUMPTION]` marker, citing R3 directly; drop the "exception to R5" framing | edit |

## 3. Clash / reconciliation

| Decision | Existing content (doc §) | The clash | Disposition |
| --- | --- | --- | --- |
| 1.3 | FAD §3.1: "With `tready` tied high a stall is a fault ... `ENABLE` — not `tready` — marks a stage committing its valid input." | Read alone, without cross-referencing §3's dataflow prose, this could be misread as unconditional on every port. No actual contradiction: `bins_sel_ul`'s own *input* is tready-tied-high as stated; the exception is on its *output* role, a different port entirely. | accept — add the cross-reference; no existing content superseded |
| 1.4 | FAD §3.1 per-stage table: Memoryless row says `ENABLE=0` output is "per §3.2" (i.e. idle, immediately); Memory row says nothing about output at all. | Neither describes a finishing period after `ENABLE` 1→0. Read literally, the Memoryless row conflicts with DRAIN's "still ACTIVE, finishing committed data" — it implies an instant snap to idle instead. | accept — add the DRAIN row/state to the table, superseding the "output per §3.2" phrasing for the transition moment only; §3.2 itself is unaffected and remains correct for IDLE/WAIT and for DRAIN's own endpoint |
| 1.6 | FAD §3.1: "At go-live `ENABLE` is written most-downstream first, per direction..." | None — this decision adds mechanism rationale under the existing rule; the rule itself doesn't change | accept — additive only |
| 1.5 | `rf_if.md` §Register map: "a stated exception to the blanket R5 INIT-only rule" (current `[ASSUMPTION]` framing) | Not a real clash against R5/R3 as such — `rf_if.md`'s own wording mischaracterizes a correct R3 classification as an "exception," which reads as superseding R5 when it isn't | accept — correct the framing when the `[ASSUMPTION]` closes; no FAD/ICD content actually superseded |

## 4. Open questions

| ID | Question | Owner | Closes when |
| --- | --- | --- | --- |
| OQ-1 | `obg_link` → `bins_sel_dl` (DL ingress): ICD text says "no `tready`" (port absent), not "tied to 1" (port present, hardwired). This note treats them as equivalent; does the distinction matter for the actual port list at MS-authoring time? | fpga-arch | resolved when `bins_sel_dl`/`obg_link` MS interfaces are authored against `streaming_bus` |

Out of scope, not open questions: per-module WAIT_FIRST-exit/FLUSH-exit specifics for `band_gain`, `band_doppler`, `filter_bank`, `bins_sel` (MSs not yet authored — §1.6/§1.7 stand as the shared model those MSs ground against when written); the full SWF-001 sat-switch flow beyond `ENABLE` sequencing (next topic in this note series, per §1.7's scope note).

## References

Internal artefacts targeted: `glossary.md`, `streaming_bus.md`, FAD §3.1 / §3.2 / §4.4.1 / §12, `register_bus.md` ICD §2 row 9 (mixed-domain register reset — row 8 does not apply, it's `clk_mgmt`-only scope), `rf_if.md` §Register map (existing `[ASSUMPTION]`, existing 5-step sat-switch clock/reset sequence — §1.7 precedes it), ADR-0023 D5 (existing discard mechanism — §1.7 cites, doesn't change), ADR-0024 (control-plane CDC — grounds §1.5's clock-domain correction), ADR-0017 (CDC/reset primitive baseline — `sync_reset`, cited for `rst_dsp_ctrl` generation).

External (reference only): SFU-001 (Filter-Bank block-size grounding for §1.1 — exact section not yet cited), OBG-IP.

## Revision history

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-09-10 | Initial note. §1.1 FRAME, §1.2 stream states, §1.3 `tready` scope ratified and appended. |
| 0.2 | 2026-09-10 | §1.4 shared ENABLE FSM (IDLE/WAIT/RUN/DRAIN) ratified and appended, with §2/§3 rows. |
| 0.3 | 2026-09-10 | §1.4 corrected: split WAIT and DRAIN each into two (WAIT_FIRST/WAIT_LAST, FLUSH), fixed ADC seam to VOID with LB-5 exception, fixed FLUSH input/output behavior, added `ENABLE 1->0` only-from-RUN rule. §2/§3 rows unchanged — same FAD §3.1/§3.2 destinations, no new clash introduced by the split. |
| 0.4 | 2026-09-10 | §1.4 added `WAIT_FIRST -> IDLE` direct edge on `ENABLE 1->0`. §1.5 opened as a placeholder (held per architect's request). §1.6 (power-up enable order) and §1.7 (sat-switch disable/re-enable sequencing) ratified and appended, with §2/§3/§4 rows. |
| 0.5 | 2026-09-10 | §1.5 `ENABLE` reset-defensive ratified as a fork (chosen: reset-defensive) — supersedes FAD §4.4.1 R5 and `register_bus` ICD §2 row 8, flagged for a new ADR. §2/§3 rows added. |
| 0.6 | 2026-09-10 | Scope closed for this pass: per-module specifics for the four not-yet-authored MSs, and the full SWF-001 flow beyond `ENABLE` sequencing, moved from open questions to explicit out-of-scope (Summary/Scope, §1.7 scope note, §4). §1.7's FAD §12 mapping changed `edit`→`new`; its §3 clash row removed — SWF-001 carries no real content to clash with. |
| 0.7 | 2026-09-10 | §1.5 corrected on ADR-0012/0017/0024 (supplied by architect): `ENABLE` and `rst_dsp_ctrl` are same-domain (`clk_dsp`, ADR-0024) — the prior CDC-crossing driver was wrong, no synchronizer needed. `register_bus` row 8 doesn't apply (scoped to `clk_mgmt`-only blocks); row 9 governs, and already fits. Reclassified `ENABLE` as FAD R3 control-path, not an R5 exception — rewritten from a fork (needing a new ADR) to a settled model. §2/§3 rows and References corrected accordingly. |
