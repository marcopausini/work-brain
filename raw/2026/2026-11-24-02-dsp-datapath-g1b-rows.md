# G1b — ruled-terms rows for the PM

Topic dsp-datapath, G1b accepted by Marco 2026-10-31 ([options.md](options.md) N1–N8, revised round 2). The PM writes these into `notes/system/terminology/ruled-terms.md`. Phase 3 applies them to `arch/`.

| # | Row | Change |
|---|---|---|
| T1 | 17 (filter-bank block, FRAME, GL-80) | doc term **sub-band frame**: one per sub-band per frame period, 12,288 bins or samples; same frame in both domains, qualifier "(bins)" / "(samples)" only where the domain matters. Retired: FRAME, filter-bank frame, positional frame, time-domain frame, sub-band-frame, F.B native frame. Bare "frame" never in docs (always OBG frame, sub-band frame, frame period). Row 7 note: "sub-band" allowed in this compound (P9) |
| T2 | 16 + 18 (OBG frame, OBG packet, GL-135) | one term **OBG frame** on the lane and on `obg_bus`; `obg_bus` states once "no CRC on `obg_bus`". "OBG packet" and "transport frame" retired; GL-135 retired. Applied to `obg_bus`, `obg_frame` and the deck by `obg-contracts` (with its pm-inbox #44) |
| T3 | 9 (channel mapper) | `channel_mapper` sub-modules: `channel_mapper_dl`, `channel_mapper_ul`, `aurora_dsp_cdc` ("blocks" → **sub-modules**, P12). Verb **map**, both directions; the tracker beam is a copy, not a map; "pack" stays DCU-only (R2-2) (P11) |
| T4 | new | **module mode**: enabled / disabled (software writes `ENABLE`, a decision). **module state**: IDLE, WAIT_FIRST, RUN, WAIT_LAST, FLUSH (the FSM); a module is always in one of the 5 states (P15). Home: FAD §3.4 |
| T5 | new (GL-81 renamed) | **stream drive**: ACTIVE (own logic, any value; replaced content such as playback, in-band PRBS, stand-in pattern is ACTIVE), MUTE (forced `tdata` = 0, framing kept, any DSP datapath stream: G1a D4), VOID (forced `tvalid` = 0; also every output in IDLE / WAIT_FIRST: P13). Replaces "stream state". Home: `streaming_bus` |
| T6 | new | **roles**: transport (`obg_link`), map (channel mapper), domain change (filter banks), content change (`band_gain`, `band_doppler`), chain start / chain end (`rf_if`) |
| T7 | new | **debug rule**: a debug path keeps the frame of its point; a tap copies the content, a playback point replaces it |
| T8 | rule, not a term | "a module always sends a whole number of frames"; one named cut: reset (P14). Home: `streaming_bus` |
| T9 | note | "F.B synthesis frame" (9,600 bins) is SFU-001's term; no SFU term now; our text says "the 9,600-bin window of the sub-band frame" until BS-OQ-27 closes |

Not terms, recorded for phase 3: `streaming_bus` keeps its name, scope = DSP datapath modules on `clk_dsp` (N4); the ICD holds only what crosses the wire, `ENABLE` and the FSM stay in FAD §3.4 (N3).
