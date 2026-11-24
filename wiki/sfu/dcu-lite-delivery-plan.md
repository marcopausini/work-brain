---
title: DCU Lite delivery plan — drops, dependencies, resources
project: sfu
updated: 2026-11-24
summary: "DCU phased plan: December POC, DCU Lite (Drop 1), Drops 2 and 3, board, filter-bank, software and verification dependencies, resources, sprint planning"
keywords: DCU, DCU Lite, DCU Light, Drop 1, Drop 2, Drop 3, POC, CPRI, SRC, framer, filter-bank wrapper, reorder block, PA120, DDR, MNC, RFO, Doppler, Purnachandra, Anudeep, sprint, verification, BPMS 0.5
---

## Phased plan (meeting, 2026-11-23)
**Decision (meeting, 2026-11-23):** Shlomi accepted the phased DCU plan as the basis for initial SFU integration. [RAW-20261124-06: "a phased DCU plan accepted by Shlomi as the basis for initial SFU integration"]
The plan has three drops: DCU Lite after the POC, a fuller data path mid-May, MNC/RFO and dynamic mode by end of Q2. [RAW-20261124-06: "a DCU Lite drop after the December POC, a fuller data-path drop around mid-May, and a final MNC/RFO and dynamic-mode integration drop by the end of Q2"]
Shlomi: DCU Lite is acceptable as an enabler for later delay and Doppler work. [RAW-20261124-06: "Shlomi indicated that DCU Lite is acceptable as an enabler for later delay and Doppler compensation work"]
Purnachandra proposed confirming Drop 1 first and refining the Drop 2 and Drop 3 dates as practical information arrives. [RAW-20261124-06: "Purnachandra proposed confirming the Drop 1 result first and refining the Drop 2 and Drop 3 dates as the team gains practical information about implementation challenges and resource availability"]

## December POC
POC completion is targeted for December 31. [RAW-20261124-06: "The POC is targeted for completion by December 31"]
Objective 1: CPRI and MBF loopback through the physical interface. [RAW-20261124-06: "validating CPRI and MBF loopback through the physical interface"]
Objective 2: clocking path with 245.76 MHz generation and CPRI recovered clock for the jitter cleaner. [RAW-20261124-06: "configuring the clocking path including 245.76 MHz generation and CPRI recovered-clock operation for the jitter cleaner"]
Objective 3: PA120 DDR resources for 256 uplink and downlink beams. [RAW-20261124-06: "verifying that the PA120 DDR resources can support 256 uplink and downlink beams"]

## Drop 1 — DCU Lite
DCU Lite starts in January and is delivered by mid-February. [RAW-20261124-06: "planned to start in January and reach delivery by mid-February"]
It carries one CPRI beam through a static sample-rate conversion from 7.68 to 5.12 Msps. [RAW-20261124-06: "carry one CPRI beam through a static sample-rate conversion from 7.68 Msps to 5.12 Msps"]
It uses a temporary framer with clock-domain-crossing FIFO and framing logic. [RAW-20261124-06: "use a temporary framer containing clock-domain-crossing FIFO and framing logic"]
It connects the CPRI path to the SFU through the OBG Aurora/GT interface. [RAW-20261124-06: "connect the CPRI path to the SFU through the OBG Aurora/GT interface"]
Out of scope: delay compensation, Doppler compensation, MNC, RFO correction. [RAW-20261124-06: "It excludes delay compensation, Doppler compensation, MNC, and RFO correction"]

## Drops 2 and 3
Drop 2 (around mid-May) replaces the temporary framer with the full delayed-Doppler-compensation path. [RAW-20261124-06: "Drop 2, targeted around mid-May, will replace the temporary framer with the full delayed-Doppler-compensation path"]
Drop 2 content: SRC, DDR FIFO processing, Doppler compensation, gain/DC-GC, beam mapping for a static single beam. [RAW-20261124-06: "including SRC, DDR FIFO-related processing, Doppler compensation, gain/DC-GC functions, and beam mapping for a static single-beam path"]
Drop 3 (end of Q2) adds MNC, RFO correction, dynamic mode and end-to-end test with SFU and a UE. [RAW-20261124-06: "Drop 3, targeted for the end of Q2, will add MNC and RFO correction, dynamic or online mode, and end-to-end testing with the SFU and a UE"]

## Boards and server access
Two DCU boards are requested so SFU and DCU teams work in parallel. [RAW-20261124-06: "Two DCU boards are requested so the SFU and DCU teams can work in parallel"]
Both boards can sit on the same server. [RAW-20261124-06: "The boards can be mounted on the same server"]
Multiple JTAG connections and programming procedures needed, since PCIe software access is not yet available. [RAW-20261124-06: "multiple JTAG connections and board-programming procedures must be handled because PCIe software access is not yet available"]

## Filter-bank wrapper
The DCU filter-bank wrapper is expected around mid-January. [RAW-20261124-06: "The DCU filter-bank wrapper is expected by approximately mid-January to support the mid-February DCU Lite target"]
The CPBF reorder block is not expected to be required. [RAW-20261124-06: "The reorder block used for guard-band handling in the existing CPBF flow is not expected to be required"]
Reason: the DCU handles a packed channel and maps it to bins. [RAW-20261124-06: "the DCU handles a packed channel and maps it to bins rather than processing the full spectrum"]
**Action (Shlomi, Purnachandra, Anudeep):** Close the reorder-block question with Fred and Wessel and get the updated wrapper. [RAW-20261124-06: "Finalize with Fred and Wessel whether the reorder block can be omitted and obtain the updated filter-bank wrapper for DCU integration. (Shlomi, Purnachandra, Anudeep)"]

## Software dependencies
Drop 1 software need: CPRI and interface bring-up, configuring and reading status of static framer and mapper settings. [RAW-20261124-06: "software support is mainly needed to bring up CPRI and the related interfaces and to configure or read status from the mostly static framer and mapper settings"]
No DMA mechanism is planned for changing the framer registers. [RAW-20261124-06: "with no planned direct-memory-access mechanism for changing those registers"]
**Action (Purnachandra):** Share the approved DCU Lite plan with the software team. [RAW-20261124-06: "Share the approved DCU Light plan with the software team so they can realign support for module configuration and status readback. (Purnachandra)"]

## Verification
The temporary framer is expected to be removed in Drop 2. [RAW-20261124-06: "The temporary framer is expected to be removed in Drop 2"]
Shlomi: no heavy investment in formal verification. [RAW-20261124-06: "Shlomi stated that the team should not invest heavily in formal verification"]
Instead: design simulation and laboratory testing. [RAW-20261124-06: "it will perform design simulation and laboratory testing"]
Dana: the verification team discusses its support level internally and coordinates with Purnachandra and Shlomi. [RAW-20261124-06: "Dana said the verification team would discuss the support level internally and coordinate with Purnachandra and Shlomi"]
Verification involvement begins before Drop 2. [RAW-20261124-06: "with involvement beginning before Drop 2"]
**Action (Dana):** Confirm with Sreevani whether verification supports the temporary framer beyond simulation and lab test. [RAW-20261124-06: "Confirm with Sreevani whether verification will support the temporary framer beyond design simulation and lab testing, and communicate the decision to Purnachandra and Shlomi. (Dana)"]

## Resources
Purnachandra and Anudeep work on DCU Lite. [RAW-20261124-06: "Purnachandra and Anudeep are assigned to DCU Lite"]
Venkat and Rakesh stay on BPMS 0.5, possibly through end of January. [RAW-20261124-06: "Venkat and Rakesh remain focused on BPMS 0.5, potentially through the end of January"]
When free, they may start the modules left out of DCU Lite to speed up Drop 2. [RAW-20261124-06: "they may begin work on the modules omitted from DCU Lite to accelerate Drop 2"]
Gabriel and Raúl bring up the Aurora and OBG interfaces. [RAW-20261124-06: "Gabriel and Raúl are responsible for bringing up the Aurora and OBG interfaces"]
Purnachandra asked that a DCU engineer join that work to understand the IP configuration, connectivity and parameters and own later integration debugging. [RAW-20261124-06: "Purnachandra requested that a DCU engineer participate in this work so the DCU team understands the IP configuration, connectivity, and parameters and can own subsequent integration debugging"]
Raúl agreed to share the information. [RAW-20261124-06: "Raúl agreed to share the information"]

## Sprint planning and dependencies
Shlomi: next step is to work with the project manager to break the timeline into sprints, including software activities per phase. [RAW-20261124-06: "Shlomi said the next step is to work with the project manager to break the strategic timeline into sprints, including the software activities required for each phase"]
Shlomi: identify hardware, system, software and other dependencies as soon as possible. [RAW-20261124-06: "Shlomi asked participants to identify hardware, system, software, and other dependencies as soon as possible"]
**Action (Shlomi, Purnachandra):** Break DCU Lite, later drops and software dependencies into sprint tasks with the PM. [RAW-20261124-06: "Break the DCU Light, subsequent drops, and software dependencies into sprint-level tasks with the PM and identify any additional hardware, system, or software dependencies early. (Shlomi, Purnachandra)"]
**Action (Purnachandra):** Post the DCU Lite presentation in the meeting channel. [RAW-20261124-06: "Post the DCU Light presentation in the meeting channel. (Purnachandra)"]
