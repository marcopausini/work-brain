# DSP dataflow: system rules and interface contracts

The DSP datapath moves bins from `obg_bus` to the RF-DAC (DL) and samples from the RF-ADC to `obg_bus` (UL). Software sets one mode per datapath at its source; every other module follows the data.

Figures are informative; the text and tables are normative.

Topic dsp-dataflow, item S.1 v2, 2026-11-03. Ruled at gates S and D.1 + X.1 (R24–R29). DF-* IDs are frozen: no renumbering, no reuse. Content = rulings R13–R29 ([plan.md §Rulings](../../../done/dsp-dataflow/plan.md)) and the facts they accepted; no proposal beyond them (R19). Contract = WHAT a test bench or SW observes at a boundary; HOW goes to §5 (R25). IDs are local to this topic. Basis tags: R-n = ruling. C-* = fact row in `inputs/`. [FB] / [AMD] / [ICD] / [RUL] / [DECK] / [TEACH] = owner or kind of the fact.

## 1. Purpose and scope

This file states the system rules of the DSP dataflow and one contract per interface. It is the input for the deck, the explorer and the home map (`home-map.md`). It covers DL and UL on `clk_dsp`, from `obg_bus` to the RFDC.

![Figure 1](figs/topology.png)

Figure 1 — DSP datapath topology: modules, interfaces and inputs, DL top, UL bottom.

Modules: `channel_mapper_dl`, `channel_mapper_ul`, `filter_bank_synth`, `filter_bank_analysis`, DL band chain (`cw_inject` first, R1), UL band chain, `rf_if` with the RFDC inside it (R7). Inputs from outside the DSP datapath: `ENABLE_DL` / `ENABLE_UL` from SW, the read epoch tick, `dsp_rst`.

## 2. Terms

| Term | Meaning | Basis |
|---|---|---|
| dsp-datapath mode | ENABLED or DISABLED; one per datapath (DL, UL) | R21, R23 |
| source | the module where SW sets the mode: DL `channel_mapper_dl`, UL `rf_if` | R21 |
| `ENABLE_DL`, `ENABLE_UL` | the SW controls of the two modes. Names from L6 §1; the module MS owner confirms them | R21 |
| module state | the internal state of a module (for example IDLE / RUN); not on any interface | R21 |
| `bin_bus` | interface on the bin side, channel mapper ↔ filter bank; carries sub-band frames | R13, R26 |
| sub-band frame | 4,096 beats × 3 lanes = 12,288 bins, 9,600 used | C-FB-46, C-ED-35 |
| `streaming_bus` | interface on the time side, filter bank ↔ band chain ↔ `rf_if`; working name until the streaming_bus ICD pilot | R13, T-1 |
| sub-band signal | the time-domain signal on `streaming_bus`: complex baseband, Fs = 3 × f(`clk_dsp`), 3 samples per beat, one per filter bank per direction, no frame | T-1 (ruled-terms #68) |
| run | the time a module's input `tvalid` = 1 | R21 |
| read epoch tick | one pulse every 4,096 `clk_dsp`, free running; input to the DSP datapath | R24, C-ED-70 [RUL] |
| MUTE | `rf_if` drives zero to the DAC | R15, GL-82 |
| VOID | `rf_if` UL output `tvalid` = 0 | R15, R21, GL-83 |
| ACTIVE | `rf_if` UL output = the ADC natural drive, `tvalid` = 1 | R26 Q6, GL-81 |

## 3. System rules

![Figure 2](figs/L6-mode.png)

Figure 2 — Mode at the source and `tvalid` down the chain, DL and UL. The figure shows the filter bank ports inside the wrappers (HOW); the deck uses a boundary variant (R29). Not to scale.

| ID | Rule | Basis |
|---|---|---|
| DF-R-1 | A frame signal shall exist on an interface only where the beat position gives the beat its meaning: `obg_bus` and `bin_bus` carry a frame; `streaming_bus` carries none. Reason: the filter bank time side has overlapping windows, so no sample belongs to one sub-band frame (L1 §3). | R13 |
| DF-R-2 | Each datapath shall have one dsp-datapath mode. SW shall set it only at the source: `ENABLE_DL` in `channel_mapper_dl`, `ENABLE_UL` in `rf_if`. | R21, R23 |
| DF-R-3 | No interface shall carry module state. | R21 |
| DF-R-4 | Every module after the source shall follow its input `tvalid`: 0 → 1 starts a run, 1 → 0 ends it. A module passes the run to its output after its own latency. | R21, R27 |
| DF-R-5 | While ENABLED, the source shall send one beat every clock with `tvalid` = 1. No interface between modules has a ready signal. | R21; C-FB-03, C-RF-45 |
| DF-R-6 | `cw_inject` shall have the interface of every band-chain module; only its function differs. | R1 |
| DF-R-7 | Start shall not depend on 1PPS: DL starts at the first read epoch tick after `ENABLE_DL` 0 → 1; UL starts at `ENABLE_UL` 0 → 1. | R21, R26 Q4 (closes X0-1) |
| DF-R-8 | Stop shall not flush: the source ends the run at once; every sub-band frame and every filter bank output in flight is cut. Values per block: table 1. | R21 F4; C-FB-33 |
| DF-R-9 | A filter bank needs a minimum stop time T before a new start (table 1). A start that comes earlier shall take effect late, never with a defect: DL at the next sub-band frame start after T, UL T clocks after the stop. | R21 F1, R25 Q3; C-FB-47; gate S (R27) |
| DF-R-10 | On `bin_bus` one side shall set the sub-band frame grid and the other side follows it: DL, the read epoch tick sets it; UL, the start of the `filter_bank_analysis` run sets it. | R20 (L5 idea); gate S (R27) |
| DF-R-11 | After `dsp_rst`, every control and configuration field is cleared, `ENABLE_DL` and `ENABLE_UL` included: both datapaths are DISABLED until SW writes them again. | R26 Q4; C-RS-10 [TEACH]; gate S (R27) |
| DF-R-12 | RFDC: `s_axi_aresetn` shall gate the first start only. The RFDC AXIS reset is `dsp_rst`; it is held until `clk_dsp` is stable and never restarts the power-on FSM. Every RFDC lifecycle change after power-on is a driver call. | R14 |
| DF-R-13 | ADC `tvalid` = 0 while the RFDC runs shall be an error reported to the PS. The datapath does not stop on it. | R21 F2 |

Table 1 — Start and stop values per filter bank, seen at the wrapper boundary.

| Block | Start: input run → first output beat | Stop: input run ends → output `tvalid` = 0 | Minimum stop time T | First output | Basis |
|---|---|---|---|---|---|
| `filter_bank_synth` | 4,201 clocks | 44 clocks; content of these beats not stated (G0-3) | 12 clocks | start transient, not marked; length not stated (G0-2) | C-FB-42, C-FB-37, C-FB-47, C-FB-30 |
| `filter_bank_analysis` | 4,204 clocks (trace) | 1 clock; the sub-band frame in flight has no closing `tlast` | 37 clocks (trace, FB-IN-10) | start transient, not marked; after `dsp_rst` it goes out as zeros (no map) | C-FB-43, C-FB-38, C-FB-47, C-FB-31; R20 |

Note: crm is a stub today (`dsp_rst` = `rst_mgmt`, no lock gate, C-RS-19). DF-R-11 and DF-R-12 state the target.

## 4. Interface contracts

One contract per interface. Each row is a promise of the producer or a duty of the consumer, observable at the boundary.

### 4.1 `obg_bus` (given edge)

The contract is `arch/icd/obg_bus.md` 0.4 and `arch/icd/obg_frame.md` 0.12. One dataflow row:

| ID | Rule | Basis |
|---|---|---|
| DF-OB-1 | UL: `channel_mapper_ul` shall send an OBG frame only when it holds it whole; a frame cut by a stop does not go out. | R21; C-ED-110 [DECK] |

### 4.2 `bin_bus`: `channel_mapper_dl` → `filter_bank_synth`, `filter_bank_analysis` → `channel_mapper_ul`

One contract for both directions (R26 Q7, option B). One instance per filter bank (sub-band A, B).

| ID | Rule | Basis |
|---|---|---|
| DF-BB-1 | Signals: `tdata` (3 lanes of bins per beat), `tvalid`, `tlast`. No ready. | R26 Q7 |
| DF-BB-2 | A sub-band frame is 4,096 beats; `tlast` = 1 on beat 4,095 of every frame. | R26 Q7; C-FB-46, C-FB-18 |
| DF-BB-3 | The first beat of a run is beat 0 of a sub-band frame. | R26 Q7; C-FB-20, C-FB-23 |
| DF-BB-4 | During a run, `tvalid` = 1 every clock, with no gap. An empty or discarded lane sends zero bins. | R20; C-ED-63 [RUL], C-FB-50 |
| DF-BB-5 | Bins 9,600 … 12,287 of the sub-band frame are zero. | C-ED-35 [RUL]; gate S (R27) |
| DF-BB-6 | DL: sub-band frames start at read epoch ticks (DF-R-10). | R20; gate S (R27) |
| DF-BB-7 | UL: the sub-band frame grid starts at the `filter_bank_analysis` run start + 4,204 clocks. | R20; C-FB-52; gate S (R27) |
| DF-BB-8 | `tvalid` is the run level of the receiver. No separate `enable` crosses `bin_bus`: DL, `channel_mapper_dl` drives `tvalid` = 1 for the whole run, also on zero bins (DF-R-5). | R27 |

### 4.3 `streaming_bus`: `filter_bank_synth` → DL band chain → `rf_if`; `rf_if` → UL band chain → `filter_bank_analysis`

| ID | Rule | Basis |
|---|---|---|
| DF-SB-1 | Signals: `tdata` (the sub-band signal, 3 samples per beat), `tvalid`. No ready, no frame field. | R13, R21, T-1 |
| DF-SB-2 | During a run, `tvalid` = 1 every clock, with no gap. | R21; C-FB-49 |
| DF-SB-3 | A consumer uses `tdata` only with `tvalid` = 1. | R21 |
| DF-SB-4 | DL: `tvalid` at the `filter_bank_synth` output follows table 1. | R21; C-FB-42, C-FB-37 |
| DF-SB-5 | UL: `rf_if` drives VOID when UL is DISABLED and ACTIVE when UL is ENABLED. | R21, R26 Q6 |
| DF-SB-6 | UL: the first beat with `tvalid` = 1 at `filter_bank_analysis` is beat 0 of its sub-band frame 0 of the run (subject to T, DF-R-9). | R21; C-FB-23 |

### 4.4 `rf_if` ↔ RFDC (inside `rf_if`; home: `rf_if` MS)

| ID | Rule | Basis |
|---|---|---|
| DF-RF-1 | DL: `rf_if` shall drive MUTE when its input `tvalid` = 0 or DAC `tready` = 0; otherwise it routes its input to the DAC. | R21, R15 |
| DF-RF-2 | DAC `tready` = 1 means the DAC FIFOs accept data. The DAC does not use `tvalid`. | R15; C-RF-31, C-RF-34 [AMD] |
| DF-RF-3 | ADC `tvalid` = 1 means valid data. Once the RFDC runs it stays 1 (a 0 is DF-R-13). ADC `tready` is not used. | R15, R21 F2 (AMD silent, C-RF-44); C-RF-45 |

### 4.5 Inputs from outside the DSP datapath

| ID | Rule | Basis |
|---|---|---|
| DF-IN-1 | Read epoch tick → `channel_mapper_dl`: one pulse every 4,096 `clk_dsp`, free running. Its source and start are out of scope. | R24; C-ED-70 [RUL] |
| DF-IN-2 | `dsp_rst` → every DSP module and the RFDC AXIS reset (`m/s_axis_aresetn`). | R14; C-RS-02, C-RS-16 [TEACH] |
| DF-IN-3 | `ENABLE_DL` → `channel_mapper_dl`, `ENABLE_UL` → `rf_if`, from SW over `register_bus`. | R21 |

## 5. uArch list (HOW, per module)

Ruled content that is implementation. It moves to the uArch of the named module (R25); `home-map.md` gives each row its home.

| Module | Implementation | Basis |
|---|---|---|
| `filter_bank_synth` wrapper | FB `enable` = input `tvalid`; FB `in_eof` from the `tvalid` rise, one clock before beat 0, so the data goes through one register | R27; C-FB-20 |
| `filter_bank_synth` wrapper | Restart guard: FB `enable` low ≥ 12 clocks after a fall; `in_eof` ignored during the guard | R25 Q3; C-FB-47 |
| `filter_bank_synth` wrapper | FB `out_valid` → `tvalid` | R21 |
| `filter_bank_analysis` wrapper | FB `enable` = input `tvalid`, with the restart guard: FB `enable` low ≥ 37 clocks after a fall (safety only: SW never toggles `ENABLE_UL` that fast) | R21 F1 |
| `filter_bank_analysis` wrapper | FB `out_valid` → `tvalid`; FB `out_eof` → `tlast`, only with `out_valid` = 1 (stale `out_eof` d+1 … d+18 masked) | R26 Q7; C-FB-18 |
| `channel_mapper_dl` | Stops at once on `ENABLE_DL` 1 → 0; `tlast` on every sub-band frame (the restart after T needs a frame start at every tick) | R21 F4, R25 Q3 |
| `channel_mapper_ul` | Detects a cut OBG frame (`tvalid` 0 before `tlast`) and drops it | R21 |
| `rf_if` | MUTE and VOID as overrides on the internal RFDC-facing AXIS (GL-82, GL-83). ACTIVE passes the ADC drive. Detection of ADC `tvalid` = 0 and report to the PS | R15, R21 F2, R26 Q6 |
| every DSP module | `dsp_rst` resets the control path only, not data (rtl-conventions). The filter bank follows this; its exceptions clear with a long `enable` low | R17; C-RS-09 |

## 6. Open

| # | Item | Context | Route |
|---|---|---|---|
| carry | R9 (FB sources), R11 (sat-type switch out), O-1 (common grid across analysis banks, system question) | — | as ruled |

## 7. Does not cover (owner)

| Item | Owner |
|---|---|
| Read epoch tick source and start (G0-15) | outside the DSP datapath (R24); crm owner |
| OBG frame → sub-band frame mapping (G0-14); bin order inside a lane (bit-reversed at the filter bank) | channel mapper owner |
| Start transient length (G0-2), output content with `out_valid` = 0 (G0-3), 37-clock value (G0-4, FB-IN-10), minimum `rst` length | FB owner |
| Reset tree, `s_axi_aresetn` not following later `pl_rst`, `MMCM_RST` release | crm owner |
| Driver call order, re-init and configuration restore after `dsp_rst` | SW (Bikas) |
| RFDC Fs change at the sat-type switch (G0-20) | sat-type-switch flow topic |
| CDC FIFO across `dsp_rst` | topic `mp-cdc-fifo-reset` |
| Fault in RUN, channel map table change, map apply at 1PPS | frame-align rulings (channel mapper owner) |
| RFDC note fix (R6); terms (R13 GL-80 / GL-184, R23 row 61, GL-82 note) | PM backlog |
