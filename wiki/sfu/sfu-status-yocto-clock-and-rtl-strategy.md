---
title: SFU status — Yocto clock, register access, RTL strategy
project: sfu
updated: 2026-11-24
summary: "SFU status: Yocto clock, register access, RTL integration and test strategy, RFDC, SFP and fiber link"
keywords: SFU status, Yocto, band Doppler, band gain, bitstream, verification, Ori, PetaLinux, 10.24 MHz, clock, register access, RTL integration, RFX DPC, SFP, fiber, RF front-end, RFDC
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

## SFP rate compatibility (meeting, 2026-11-19)
Link errors appear below the SFP's apparent 25 Gbit/s rating. [RAW-20261120-01: "Raúl reported link errors below the SFP’s apparent 25-Gbit/s rating"]
Current SFP is not reliable at lower rates, perhaps around 22–23 Gbit/s. [RAW-20261120-01: "the current SFP appears to be rated for 25 Gbit/s but not reliably for lower rates, potentially around 22–23 Gbit/s"]
At lower rates the CDR may fail to lock and cause errors in the five-PR BPMS setup. [RAW-20261120-01: "At lower rates, the CDR may fail to lock, producing errors in the five-PR BPMS setup."]
Working and failing images share the one-lane GTY and Aurora design. [RAW-20261120-01: "both use the same one-lane GTY instantiation and Aurora"]
Aurora output clock is set very high on purpose and not expected to operate. [RAW-20261120-01: "the Aurora output clock is intentionally set very high and is not expected to operate"]
Commits are not yet fully reviewed. [RAW-20261120-01: "Raúl had not yet fully reviewed the commits"]
Optics for arbitrary rates between 10 and 25 Gbit/s are uncommon. [RAW-20261120-01: "optics supporting arbitrary rates between 10 and 25 Gbit/s are uncommon"]
Adi proposed 25 Gbit/s if the design is rate-agnostic. [RAW-20261120-01: "Adi proposed operating at 25 Gbit/s if the design is otherwise rate-agnostic"]
That needs a check of Aurora clocking and of the 307.2 MHz clock. [RAW-20261120-01: "this would require checking Aurora clocking and whether the internal 307.2-MHz clock could remain unchanged"]
**Action (Viswanadh):** Send Adi the SFP/CDR details for the expert. [RAW-20261120-01: "Send Adi the detailed SFP/CDR issue information so he can involve an Israel-based transceiver expert"]
**Action (Raúl):** Compare working and failing designs. [RAW-20261120-01: "Review the commits and compare the working and failing designs, focusing on GTY/transceiver configuration changes before selecting specialized SFP hardware."]
**Action (Raúl, Adi):** Assess 25 Gbps as an alternative. [RAW-20261120-01: "Assess whether operating at 25 Gbps, including the resulting Aurora and 307.2 MHz clocking implications, is a viable alternative to sourcing a tunable SFP."]

## RF front-end integration readiness (meeting, 2026-11-19)
Initial RFIP lab test uses CW inject, band gain, band Doppler and RFIP. [RAW-20261120-01: "the initial RFIP laboratory test is planned around the chain of CW inject, band gain, band Doppler, and RFIP"]
Band Doppler is in spec and RTL work, due Monday or Tuesday, then handed to Marcelo. [RAW-20261120-01: "band Doppler was still in the module-specification and RTL-development phase, with completion targeted for Monday or Tuesday before handoff to Marcelo"]
Band gain is already with Marcelo for testing. [RAW-20261120-01: "Band gain had already been sent to Marcelo for testing"]
Roberto tested CW inject at block level and is verifying band gain. [RAW-20261120-01: "CW inject had been tested at block level by Roberto and that Roberto was verifying band gain"]
Target: CW, gain and Doppler integrated at top level by end of the following week. [RAW-20261120-01: "have CW, gain, and Doppler integrated at the top level by the end of the following week"]
Vivado/RTL project already supports incremental integration. [RAW-20261120-01: "the Vivado/RTL project is already structured for incremental integration"]
CW inject can feed RFIP directly; bypass is a compile-time parameter. [RAW-20261120-01: "CW inject can feed RFIP directly, with bypass controlled by a compilation-time parameter rather than a runtime setting"]
**Action (Viswanadh, Marcelo):** Finish band Doppler RTL, verify it, integrate the three blocks at top level. [RAW-20261120-01: "Complete the band Doppler RTL, hand it to Marcelo for block-level verification, and integrate the verified Doppler, gain, and CW blocks at the top level for initial RFIP testing."]

## Yocto RFDC enablement (meeting, 2026-11-19)
Two items requested from Ori: bitstream-swap utilities and RFDC support in Yocto. [RAW-20261120-01: "two requested items from Ori: FPGA utilities for swapping bitstreams without restarting Linux, and RFDC libraries, drivers, and scripts integrated into Yocto"]
Bitstream-swapping utility is available. [RAW-20261120-01: "The bitstream-swapping utility was already available"]
Yocto image with RFDC integration expected around Monday. [RAW-20261120-01: "S expected a Yocto image containing the RFDC integration within a couple of days, approximately by Monday"]
Init and configuration scripts are developed and tested in PetaLinux. [RAW-20261120-01: "the initialization and configuration scripts had already been developed and tested in PetaLinux"]
Sequence: clock configuration, bitstream swapping and RFDC, then Lua and C. [RAW-20261120-01: "clock configuration, FPGA bitstream swapping and RFDC support, followed by Lua and C infrastructure"]
RFIP support and FPGA utilities are the basic prerequisites. [RAW-20261120-01: "RFIP support and FPGA utilities are the basic prerequisites for moving forward"]
**Action (S):** Finish the Yocto RFDC integration and deliver a lab image. [RAW-20261120-01: "Complete the Yocto integration of the RFDC libraries, drivers, scripts, and provided bitstream/XSA, then deliver an image for lab testing."]
**Action (S):** Validate the RFDC scripts on Yocto against PetaLinux. [RAW-20261120-01: "Test the RFDC scripts and initialization functionality on the delivered Yocto image and confirm whether it works as it did in PetaLinux."]
**Action (Adi):** Confirm priority and timeline with Ori and Dotan. [RAW-20261120-01: "Confirm with Ori and Dotan that the Yocto RFDC integration has the required priority and timeline."]

## SFP and fiber link in the lab (chat, 2026-11-20)
The converter and SFP28 in the lab are suspected as the cause. [RAW-20261120-02: "have currently in lab which we assume could be a problem"]
The converter may be a customized version with a re-timer. [RAW-20261120-02: "There is a customized version(BOX technology it seems, but not sure how to bypass the re-timer)"]
Raúl's team suspects the SFP, not the converter. [RAW-20261120-02: "We think that the issue might be with this one (your second link)"]
The fiber is single-mode. [RAW-20261120-02: "Yes its a single mode fiber."]
Adi asks whether 19G fails for Raúl. [RAW-20261120-02: "it is not working for you with 19G ?"]
Adi asks to check the GT lane and polarity. [RAW-20261120-02: "Have you verified you're using the correct link GT out of the four"]
Raúl uses GTY 128, which maps to cage 1. [RAW-20261120-02: "yes, I verified we are using GTY 128 which corresponds to cage 1"]
Cage numbering was mixed up in the chat; the clarification is QSFP cage A now, B before. [RAW-20261120-02: "Now we are using QSPF cage A, we were using B originally"]
Phy PRBS passes with PMA loopback. [RAW-20261120-02: "Phy prbs is working with pma loopback, so registers, clocks and rtl work!"]
Raúl locates the remaining problem at the fiber and SFP. [RAW-20261120-02: "Now we have issues with the fiber and sfp, we believe"]
Raúl has separate scripts for Aurora and PHY PRBS. [RAW-20261120-02: "I have my own script with a sequence for aurora and another one for phy prbs"]
A Petalinux image with Lua support was shared. [RAW-20261120-02: "I'm attaching an image version with full LUA support"]
Its Lua scripts read the OBG block ID, then bring up lane 0 step by step. [RAW-20261120-02: "LUA scripts they read the OBG block ID, then bring up lane 0 of the fiber link step by step"]
Image name: rfx-beta-0.1.22. [RAW-20261120-02: "rfx-beta-0.1.22 1.7z"]

## RFIF integration and verification (meeting, 2026-11-24)
The top-level design includes band gain, band Doppler, CW inject, RFIF and the other band-processing blocks. [RAW-20261124-07: "The top-level design includes band gain, band Doppler, CW inject, RFIF, and the other RFIF/band-processing blocks."]
Band Doppler is still in block-level verification. [RAW-20261124-07: "Band Doppler remains under block-level verification"]
Top-level verification follows sign-off of the individual modules. [RAW-20261124-07: "Once the verification team signs off the individual modules, the team can move to the top-level verification environment."]
Testing and bitstream generation depend on whether verification finds bugs. [RAW-20261124-07: "Testing and bitstream generation depend on whether verification identifies bugs"]
**Action (Verification team):** Finish block-level verification of Band Doppler, then test and verify at top level. [RAW-20261124-07: "Complete block-level verification of the Band Doppler module and, after sign-off, proceed with testing and top-level verification."]
Viswa built a bitstream for Bikas to integrate into Yocto. [RAW-20261124-07: "Viswa had already built a bitstream for Bikas to integrate into the Yocto environment."]
The RFDC-library integration issue in the Yocto build is resolved. [RAW-20261124-07: "the RFDC-library integration issue affecting the Yocto build had been resolved"]
**Action (Ori):** Issue the official Yocto release with documentation. [RAW-20261124-07: "Issue the official Yocto release with supporting documentation for the existing flow after the RFDC-library integration fix is incorporated."]
**Action (Nilay):** Update RFIF ticket statuses. [RAW-20261124-07: "Update the RFIF-related ticket statuses and move completed tickets to Done."]
