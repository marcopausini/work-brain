---
title: SFU status — Yocto clock, register access, RTL strategy
project: sfu
updated: 2026-11-18
---

## Yocto clock quality
PetaLinux gives a stable 10.24 MHz clock. [RAW-20261117-04: "PetaLinux consistently produces a stable 10.24 MHz clock without visible harmonics"]
Yocto shows harmonics and an uneven noise floor at 20 MHz span. [RAW-20261117-04: "multiple harmonics and an uneven noise floor"]
Measurement infrastructure is the same in both labs. [RAW-20261117-04: "The measurement infrastructure was otherwise the same between S's and Viswanadh's labs."]
Yocto result may be saturated. [RAW-20261117-04: "the Yocto result appeared potentially saturated"]
Harmonic pattern is not treated as expected. [RAW-20261117-04: "the pattern should be investigated further rather than treated as an expected result"]
SI and LMK/LMX control values look similar in both images. [RAW-20261117-04: "the SI and LMK/LMX control values read from PetaLinux and Yocto appeared similar"]
Marco's hypothesis: a wrongly applied configuration. [RAW-20261117-04: "an incorrectly applied configuration could explain why the output clock differs between PetaLinux and Yocto"]
Nilay proposed the 2026.1 XSA instead of 2025.2. [RAW-20261117-04: "rebuilding the project with the 2026.1 XSA"]
**Action (S):** Connect the team with BPMS (Ashok, Karthik) to compare driver configurations. [RAW-20261117-04: "Connect S with Ashok and Karthik from the BPMS Point Five team to compare PetaLinux and Yocto driver/device configurations"]
**Action (Viswanadh, S):** Provide a Yocto project upgraded to 2026.1. [RAW-20261117-04: "Provide a Yocto-compatible project/XSA upgraded to 2026.1"]
**Action (Viswanadh, Marco):** Share reference clock-generator logs and name the log fields to check. [RAW-20261117-04: "identify the log fields needed to verify the system and RFx clock-generator frequencies and settings"]
**Action (S):** Add participants to the discussion group. [RAW-20261117-04: "Add the relevant participants to the discussion group for continued Yocto clock-debugging coordination"]

## PetaLinux register-access infrastructure
Phase Two provides reusable C and Lua register-access infrastructure. [RAW-20261117-04: "a phased PetaLinux Phase Two effort to provide reusable C and Lua register-access infrastructure"]
Lua support is complete through milestone step five. [RAW-20261117-04: "S reported completion through milestone step five"]
YAML files exist for the OBG links. [RAW-20261117-04: "created YAML files for the OBG links needed to test the infrastructure"]
C support and a compact SDK follow if the Lua flow works. [RAW-20261117-04: "If the register-access flow works, S will extend the work to C support and produce a compact software development kit"]
Scripts are published in the repository for Yocto reuse. [RAW-20261117-04: "publish the scripts in the repository so Yuri can reuse the same scripts when building Yocto"]
Earlier status (2026-11-03): Lua libraries are in the sprint goal so Raúl can script Aurora and 5-PRBS flows. [RAW-20261117-06: "enabling Raúl to create Lua scripts for the Aurora initialization and five-PR-BPMS flows"]
Lua driver compatibility is unchecked; infrastructure uses older mapping-driver files. [RAW-20261117-06: "driver compatibility remains to be checked because the current Lua infrastructure uses older CPBF block-to-SO and mapping-driver files"]
New Linux image planned with the features completed so far. [RAW-20261117-06: "release a new Linux image containing the features completed so far"]
Image is reused if the new XSA has the same register file. [RAW-20261117-06: "reuse the image if the new XSA has the same register file, otherwise they will build a new image"]
Generic register-memory-map work gets its own story for C and Lua. [RAW-20261117-06: "generic work should be represented by a separate story applicable to both environments"]
**Action (S):** Deliver a tested Linux image. [RAW-20261117-06: "Deliver a tested Linux image for RFTC and FPGA work, including a bitstream-swapping test and a rebuilt image if compatibility issues arise"]
**Action (S):** Add Lua libraries and verify driver compatibility. [RAW-20261117-06: "Add the Lua libraries and verify driver compatibility so Raul can run Lua scripts for the Aurora initialization and BPMS flows"]
**Action (S):** Create the generic register-memory-map story. [RAW-20261117-06: "Create or move a generic story for the register memory-map file so it applies to both C and Lua rather than remaining under Lua-only support"]

## RTL integration and test strategy
**Decision (meeting, 2026-11-12):** Continue RTL integration; defer broader testing until Yocto is stable and the environment is upgraded. [RAW-20261117-04: "continue RTL integration and defer broader testing until Yocto is stable and the environment is upgraded"]
Aim is no full test on PetaLinux and again on Yocto. [RAW-20261117-04: "avoiding a full test first on PetaLinux and then again on Yocto"]
CW-inject is integrated with RFIF; full bitstream built. [RAW-20261117-04: "completed a full bitstream build"]
Timing is not yet checked. [RAW-20261117-04: "timing had not yet been checked"]
Remaining blocks are CW-inject, band-gain and band-Doppler. [RAW-20261117-04: "completing the CW-inject, band-gain, and band-Doppler blocks"]
Band-gain microarchitecture is in preparation. [RAW-20261117-04: "Viswanadh is preparing the band-gain microarchitecture"]
Marco offered a specification meeting for clarification. [RAW-20261117-04: "Marco offered a specification meeting if clarification is needed"]
**Action (Viswanadh, Marco, Marcelo):** Continue integrating the pending RFx blocks. [RAW-20261117-04: "Continue integrating the pending RFx RTL blocks, including band gain and Doppler"]
Two CW-injection specifications exist. [RAW-20261117-04: "the presence of two CW-injection specifications"]
**Action (Marco):** Clean up the CW-injection branch and release it for top-level integration. [RAW-20261117-04: "Review and clean up the CW-injection RTL branch, resolve the duplicate specifications, and release the branch for top-level integration"]
Top-level environment is being built with current blocks and models. [RAW-20261117-04: "a top-level environment is being built with the current blocks and models"]
**Action (Marcelo):** Run top-level sanity tests. [RAW-20261117-04: "run sanity tests, extending coverage as the band-gain, Doppler, and CRM blocks become available"]
RFX analyzer results already cover RFX performance. [RAW-20261117-04: "RFX analyzer results already provide performance verification for the RFX side"]
OBG Certus and Aurora initialization are untested. [RAW-20261117-04: "OBG Certus and Aurora initialization have not yet been tested"]
Broader RFX test follows the pending blocks and the 2026.1 upgrade. [RAW-20261117-04: "The broader RFX test is expected after the pending blocks are complete and the environment is upgraded to 2026.1."]

## OBG image test and DCU presentation
**Action (Raúl, Viswanadh):** Test the supplied image in Viswanadh's lab. [RAW-20261117-04: "Raúl and Viswanadh agreed to attempt the OBG or Aurora test the following morning"]
Framer and deframer are not tested. [RAW-20261117-04: "without testing the framer and deframer"]
Monday DCU presentation covers general timing, not technical detail. [RAW-20261117-04: "the meeting is intended to address general timing rather than detailed technical content"]
Viswanadh may join the presentation. [RAW-20261117-04: "Viswanadh could be added to the presentation"]

## RFX DPC library support (meeting, 2026-11-18)
RFX DPC is an AMD FPGA IP block with software drivers. [RAW-20261118-01: "RFX DPC is an AMD-provided FPGA IP block with software drivers"]
Nilay counts it a required Linux/environment task. [RAW-20261118-01: "Nilay identified RFX DPC library support as a required Linux/environment task"]
Software uses the ADC/DAC libraries to configure the block. [RAW-20261118-01: "the related ADC/DAC libraries are used by software to configure the block"]
Existing SFU/BPMS code holds an earlier library version. [RAW-20261118-01: "The existing SFU/BPMS implementation contains an earlier library version."]
Petalinux 2025.2 already uses an upgraded version. [RAW-20261118-01: "Petalinux 2025.2 already uses an upgraded version"]
Yocto 2026.1 needs the 2026.2 library. [RAW-20261118-01: "the Yocto 2026.1 environment requires an upgrade to the 2026.2 library"]
Latest AMD drivers may be needed after the Vivado upgrade. [RAW-20261118-01: "the team may need to obtain the latest AMD drivers after the Vivado upgrade"]
**Action (Ashok, Nilay):** Upgrade and integrate the RFX DPC libraries. [RAW-20261118-01: "Upgrade and integrate the AMD RFX DPC libraries required for the Yocto 2026.1 environment, using the appropriate 2026.2 library version"]
