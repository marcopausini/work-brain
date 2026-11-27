# SFU datapath by subsystem

![SFU datapath by subsystem](fad3-subsystems.png)

The SFU programmable logic is split into four subsystems: OBG link, DSP datapath, Time sync and Platform.
Each subsystem has its own clock domain. Buses between subsystems cross domains through marked CDCs.

## OBG link (`clk_aurora_user`)
- `obg_link` is the only instance of the subsystem. It terminates the Aurora lanes to the DCU.
- It exchanges `obg_bus` with `channel_mapper`, the entry and exit of the DSP datapath.
- DL: one packet per received frame, plus a commit/discard disposition per frame. The disposition crosses into `clk_dsp`.
- UL: `channel_mapper` presents a complete frame to `obg_link`.
- `obg_link` carries mapper content without interpreting it.
- Line rate 24.576 Gb/s is under evaluation, with `clk_aurora_user` at 384 MHz.

## DSP datapath (`clk_dsp`)
- `channel_mapper` is one module with a DL side and a UL side.
- DL: `channel_mapper` → `filter_bank_synth` → `band_gain_dl` → `band_doppler_dl` → `rf_if` → DAC.
- UL: ADC → `rf_if` → `band_doppler_ul` → `band_gain_ul` → `filter_bank_analysis` → `channel_mapper`.
- Between `channel_mapper` and the filter banks the stream carries bins: 3 lanes per beat, 4,096-beat sub-band frame, `tlast` on beat 4,095.
- After the filter banks the stream carries time samples: 3 per beat, `tvalid` high every clock in a run, no frame signal.
- No interface has `ready`. No interface carries module state.
- DL frame grid: set by the read epoch tick. UL frame grid: set by the start of the `filter_bank_analysis` run.
- `capture` receives `capture_bus` from `channel_mapper` (DL and UL), `filter_bank_analysis` and both `band_doppler`.
- `playback` feeds `channel_mapper`, `filter_bank_synth` and `filter_bank_analysis` over `playback_bus`.
- `cw_inject`, `band_rms_meas`, `spur_detector` and `spectrum_meas` sit in the subsystem. No bus pair to them is drawn.

## Run control
- SW sets the mode at the source only: `ENABLE_DL` in `channel_mapper_dl`, `ENABLE_UL` in `rf_if`.
- Every later module follows its input `tvalid`: 0 → 1 starts a run, 1 → 0 ends it.
- Stop does not flush. Frames in flight are cut.
- Restart guard, FB `enable` low after a fall: `filter_bank_synth` ≥ 12 clocks, `filter_bank_analysis` ≥ 37 clocks.
- Start does not depend on 1PPS. After `dsp_rst` both directions are disabled until SW writes them again.

## Time sync (`clk_aurora_user`)
- `pps_timebase` exchanges the 1PPS-sync interface of `obg_bus` with `obg_link`, in both directions, same domain.
- `tick` goes to `channel_mapper`, `band_doppler_dl` and `band_doppler_ul`. CDC into `clk_dsp`.
- `pps_counter` goes to the DSP datapath. CDC into `clk_dsp`.

## Platform (`clk_mgmt`)
- The PS reaches every register-bearing instance through AXI SmartConnect and `register_bus` (AXI4-Lite, one interface per instance).
- One CDC from `clk_mgmt` into each instance's own domain.
- `crm`, `nv_cfg`, `proc_sys_reset` and `clk_intf` are Platform blocks. No bus to the datapath is drawn.

## Second figure: PL overview v5 (2026-10-31)

![SFU PL overview v5](pl-overview-v5-2026-10-31.png)

- Same four subsystems, with DL on top and UL below.
- Adds stream IDs and widths: bins 108 b, samples 96 b, OBG streams 72 b.
- Adds the `Debug` group (`cw_inject`, `playback`, `capture`) and the `Monitoring` group.
- Adds the debug taps `S-DL-6` and `S-UL-6` to the `rf_if` test-point mux.
- Dated before the 11-07 dataflow rulings. Where it differs, the first figure and the text above hold:
  - line rate 19.66 Gb/s and `clk_aurora_user` 307.2 MHz, against 24.576 Gb/s and 384 MHz under evaluation
  - `tready` on the OBG tx stream, against no `ready` on any interface
