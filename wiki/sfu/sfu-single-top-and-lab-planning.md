---
title: SFU single-top, specs, stub and lab planning (status 2026-11-03)
project: sfu
updated: 2026-11-17
summary: "SFU single-top design, specs, stub and filter bank, Vivado upgrade and DCU lab planning"
keywords: SFU, single-top, RFA-lab, OBG-lab, stub, filter bank, Vivado, DCU, lab
---

## Single-top FPGA design
Viswanadh built one configurable top with RFA-lab and OBG-lab profiles. [RAW-20261117-06: "an SFU single-top implementation with RFA-lab and OBG-lab profiles"]
Each profile switches real modules, contracts, bypasses and CW components. [RAW-20261117-06: "Each profile can enable or disable real modules, register-access contracts, bypasses, and CW-stop or injection components"]
RFA-lab build moves CRM and CW inject from contracts to real implementations. [RAW-20261117-06: "moving the CRM and CW inject paths from contracts to real implementations for the proof of concept"]
Build has implementation failures under investigation. [RAW-20261117-06: "The current build has implementation failures under investigation"]
A synthesis hook removes the 20 OBG GTY ports when unconnected. [RAW-20261117-06: "added a synthesis-level hook that removes the 20 OBG GTY-related ports when they are not connected"]
Next: share RTL structure, bring in original CRM and CW inject, build, then add static modes. [RAW-20261117-06: "Viswanadh will share the RTL structure, bring in the original CRM and CW-inject implementations, generate a bitstream, and then add static modes for BINSEL band gain and band Doppler"]
Instance path stays the same for real core, bypass or stub. [RAW-20261117-06: "should preserve the same instance path whether a function is implemented as a real core, bypass, or stub"]
**Action (Viswanadh):** Fix build failures, share the design, build with real CRM and CW inject. [RAW-20261117-06: "Resolve the current implementation failures, share the single-top RTL design, and generate a bitstream with the CRM and CW inject connected as real components for RF testing"]
**Action (Viswanadh):** Add static band-gain and band-Doppler modes afterwards. [RAW-20261117-06: "Add static modes for band gain and band Doppler to the single-top design after the initial real-component build is working"]
**Action (Viswanadh, Marcelo):** Check instance paths and core/stub structure against verification needs. [RAW-20261117-06: "Review the single-top design and confirm that its stable instance paths and core/stub structure meet design-verification needs"]

## Specifications, stub definition and filter bank
Band-gain and CW-inject specifications are complete. [RAW-20261117-06: "Marco has completed the band-gain and CW-inject specifications"]
CW-inject RTL is being finalised with an interface regression check. [RAW-20261117-06: "finalizing the CW-inject RTL, including a regression check to confirm that the interface has not changed"]
CRM top-level specifications are complete. [RAW-20261117-06: "The CRM top-level specifications are also complete."]
Stub: IP on external FPGA pins must be instantiated in hardware to compile. [RAW-20261117-06: "IP connected to external FPGA power pins, such as OBG Link and converted hardware, must be instantiated in hardware to compile"]
Stub: simulation can bypass or omit those cores. [RAW-20261117-06: "simulation can bypass or omit those cores to reduce simulation time"]
Filter-bank time-domain interface has no frame-start signal. [RAW-20261117-06: "the time-domain interface does not use a frame-start signal previously assumed to be present"]
Enable timing and clocks per complete processing are being checked. [RAW-20261117-06: "checking enable timing and the number of clocks required for complete processing before finalizing simulation files"]
RFIP verification bugs are fixed. [RAW-20261117-06: "previously identified RFIP verification bugs have been fixed and are operating correctly"]
Roberto starts CW-inject verification. [RAW-20261117-06: "Roberto is expected to begin CW-inject verification."]
**Action (Marco):** Finalise and re-test CW-inject RTL against the updated specification. [RAW-20261117-06: "Finalize and re-test the CW inject RTL against the updated specification and confirm that its interface remains compatible"]
**Action (Marco):** Finalise filter-bank interface details and simulation files. [RAW-20261117-06: "Finalize the filter-bank interface details and identify the required files and environment configuration for simulation"]
**Action (Marcelo, Roberto, Marco):** Align CW-inject verification with the latest design. [RAW-20261117-06: "Align the CW inject verification work with the latest design updates and begin verification of the updated implementation"]

## Vivado upgrade and DCU lab planning
Vivado 2026.1 upgrade of DCU is deferred to the next sprint. [RAW-20261117-06: "The work is deferred to the next sprint and is not a goal for the current sprint."]
Interim OBG tests use two SFU units already in India. [RAW-20261117-06: "using the two SFU units already available in India, connecting them through OBG"]
Final validation needs a real DCU with an SFU. [RAW-20261117-06: "eventual validation must use an actual DCU integrated with an SFU"]
Reason: FPGA and RFIP-SoC differ between DCU and SFU. [RAW-20261117-06: "the two environments differ in FPGA and RFIP-SoC implementations"]
Dedicated DCU/SFU setup needed in about 1.5 to 2 months. [RAW-20261117-06: "the dedicated setup may be needed in approximately one and a half to two months"]
Shlomi plans procurement from that timing. [RAW-20261117-06: "Shlomi will use this timing to plan procurement of Alpha Data cards and servers."]
