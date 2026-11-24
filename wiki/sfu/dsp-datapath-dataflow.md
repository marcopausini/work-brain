---
title: DSP datapath dataflow — streaming_bus, stop behaviour, terms
project: sfu
updated: 2026-11-24
summary: Latest ruled position on the DSP datapath dataflow: no frame signal on the time-domain streaming_bus, stop does not flush, bin_bus keeps tlast; terms; superseded tlast and five-state FSM model
keywords: dsp-datapath, dsp-dataflow, streaming_bus, bin_bus, obg_bus, tlast, flush, FSM, FLUSH, WAIT_LAST, filter bank, filter_bank_synth, filter_bank_analysis, sub-band frame, module mode, module state, stream drive, ENABLE_DL, ENABLE_UL, restart guard, FAD
---

## Status of the position
Source: dsp-dataflow synthesis S.1 v2, as of 2026-11-07, document dated 2026-11-03, ruled at gates S and D.1 + X.1 (R24–R29). [RAW-20261124-01: "Topic dsp-dataflow, item S.1 v2, 2026-11-03. Ruled at gates S and D.1 + X.1 (R24–R29)."]

## Time-domain interface (streaming_bus)
**Decision (in synthesis.md, 2026-11-07):** `obg_bus` and `bin_bus` carry a frame signal; `streaming_bus` carries none. [RAW-20261124-01: "`obg_bus` and `bin_bus` carry a frame; `streaming_bus` carries none."]
Reason, as of 2026-11-07: the time side of the filter bank has overlapping windows. [RAW-20261124-01: "the filter bank time side has overlapping windows, so no sample belongs to one sub-band frame"]
Signals, as of 2026-11-07: `tdata` (the sub-band signal, 3 samples per beat), `tvalid`; no ready, no frame field. [RAW-20261124-01: "Signals: `tdata` (the sub-band signal, 3 samples per beat), `tvalid`. No ready, no frame field."]
During a run `tvalid` = 1 every clock, as of 2026-11-07. [RAW-20261124-01: "DF-SB-2 | During a run, `tvalid` = 1 every clock, with no gap."]
Sub-band signal, as of 2026-11-07: complex baseband on the time side with no frame. [RAW-20261124-01: "complex baseband, Fs = 3 × f(`clk_dsp`), 3 samples per beat, one per filter bank per direction, no frame"]
No interface between modules has a ready signal, as of 2026-11-07. [RAW-20261124-01: "No interface between modules has a ready signal."]

## Stop, start and restart
**Decision (in synthesis.md, 2026-11-07):** stop does not flush; the source ends the run at once and the frames in flight are cut. [RAW-20261124-01: "Stop shall not flush: the source ends the run at once; every sub-band frame and every filter bank output in flight is cut."]
Every module after the source follows its input `tvalid`, as of 2026-11-07. [RAW-20261124-01: "Every module after the source shall follow its input `tvalid`: 0 → 1 starts a run, 1 → 0 ends it."]
No interface carries module state, as of 2026-11-07. [RAW-20261124-01: "No interface shall carry module state."]
SW sets the mode only at the source, as of 2026-11-07. [RAW-20261124-01: "SW shall set it only at the source: `ENABLE_DL` in `channel_mapper_dl`, `ENABLE_UL` in `rf_if`."]
A filter bank needs a minimum stop time before a new start, as of 2026-11-07. [RAW-20261124-01: "A filter bank needs a minimum stop time T before a new start (table 1)."]
An early start takes effect late, as of 2026-11-07. [RAW-20261124-01: "A start that comes earlier shall take effect late, never with a defect"]
`filter_bank_synth` wrapper: restart guard, FB `enable` low ≥ 12 clocks after a fall, as of 2026-11-07. [RAW-20261124-01: "`filter_bank_synth` wrapper | Restart guard: FB `enable` low ≥ 12 clocks after a fall"]
`filter_bank_analysis` wrapper: restart guard, FB `enable` low ≥ 37 clocks after a fall, as of 2026-11-07. [RAW-20261124-01: "`filter_bank_analysis` wrapper | FB `enable` = input `tvalid`, with the restart guard: FB `enable` low ≥ 37 clocks after a fall"]
`filter_bank_synth`: 44 clocks, content of these beats not stated, as of 2026-11-07. [RAW-20261124-01: "`filter_bank_synth` | 4,201 clocks | 44 clocks; content of these beats not stated (G0-3)"]
`filter_bank_analysis`: 1 clock, the sub-band frame in flight has no closing `tlast`, as of 2026-11-07. [RAW-20261124-01: "`filter_bank_analysis` | 4,204 clocks (trace) | 1 clock; the sub-band frame in flight has no closing `tlast`"]
Start does not depend on 1PPS, as of 2026-11-07. [RAW-20261124-01: "Start shall not depend on 1PPS"]
After `dsp_rst` both datapaths are DISABLED, as of 2026-11-07. [RAW-20261124-01: "After `dsp_rst`, every control and configuration field is cleared, `ENABLE_DL` and `ENABLE_UL` included: both datapaths are DISABLED until SW writes them again."]

## Frequency side (bin_bus)
Signals, as of 2026-11-07: `tdata` (3 lanes of bins per beat), `tvalid`, `tlast`; no ready. [RAW-20261124-01: "Signals: `tdata` (3 lanes of bins per beat), `tvalid`, `tlast`. No ready."]
A sub-band frame is 4,096 beats with `tlast` on beat 4,095, as of 2026-11-07. [RAW-20261124-01: "A sub-band frame is 4,096 beats; `tlast` = 1 on beat 4,095 of every frame."]
The first beat of a run is beat 0 of a sub-band frame, as of 2026-11-07. [RAW-20261124-01: "The first beat of a run is beat 0 of a sub-band frame."]
One side sets the frame grid, as of 2026-11-07: DL by the read epoch tick, UL by the start of the `filter_bank_analysis` run. [RAW-20261124-01: "DL, the read epoch tick sets it; UL, the start of the `filter_bank_analysis` run sets it."]
`filter_bank_analysis` wrapper: FB `out_eof` → `tlast`, only with `out_valid` = 1, as of 2026-11-07. [RAW-20261124-01: "`filter_bank_analysis` wrapper | FB `out_valid` → `tvalid`; FB `out_eof` → `tlast`, only with `out_valid` = 1"]

## Terms (g1b rows)
**Decision (in g1b-rows.md, 2026-11-01):** the rows were accepted by Marco on 2026-10-31. [RAW-20261124-02: "G1b accepted by Marco 2026-10-31"]
Doc term is sub-band frame, as of 2026-11-01. [RAW-20261124-02: "doc term **sub-band frame**: one per sub-band per frame period, 12,288 bins or samples"]
Module mode is enabled or disabled, as of 2026-11-01. [RAW-20261124-02: "**module mode**: enabled / disabled (software writes `ENABLE`, a decision)."]
Stream drive is ACTIVE, MUTE or VOID, as of 2026-11-01. [RAW-20261124-02: "**stream drive**: ACTIVE (own logic, any value; replaced content such as playback, in-band PRBS, stand-in pattern is ACTIVE), MUTE (forced `tdata` = 0, framing kept, any DSP datapath stream: G1a D4), VOID (forced `tvalid` = 0; also every output in IDLE / WAIT_FIRST: P13)"]
The ICD holds only what crosses the wire, as of 2026-11-01. [RAW-20261124-02: "the ICD holds only what crosses the wire"]

## Superseded
superseded, as of 2026-11-01: module state is the five-state FSM IDLE, WAIT_FIRST, RUN, WAIT_LAST, FLUSH; the WAIT_LAST and FLUSH states conflict with "Stop shall not flush" (2026-11-07). [RAW-20261124-02: "**module state**: IDLE, WAIT_FIRST, RUN, WAIT_LAST, FLUSH (the FSM)"]
superseded, as of 2026-11-01: a module always sends a whole number of frames. [RAW-20261124-02: "a module always sends a whole number of frames"]
superseded, as of 2026-10-16: every DSP-datapath stream marks the last beat of a FRAME with `tlast`; on `streaming_bus` there is no frame (2026-11-07). [RAW-20261124-03: "Every DSP-datapath AXI4-Stream marks a FRAME's last beat with `tlast`."]
superseded, as of 2026-10-16: one five-state ENABLE FSM in every module with FLUSH; stop now does not flush (2026-11-07). [RAW-20261124-03: "One `ENABLE` field drives one five-state FSM."]
superseded, as of 2026-10-16: WAIT_LAST ends on the module's own input `tlast`; no frame on `streaming_bus` (2026-11-07). [RAW-20261124-03: "--own input tlast-->"]
superseded, as of 2026-10-16: FLUSH ends on the module's own output `tlast`; stop does not flush (2026-11-07). [RAW-20261124-03: "--own output tlast-->"]
superseded, as of 2026-10-16: disable runs downstream-first across the modules; the mode is now set at the source only (2026-11-07). [RAW-20261124-03: "disables a direction's modules in the same downstream-first order used at power-up"]
The 2026-09-10 note is non-normative. [RAW-20261124-03: "Non-normative decision note."]
