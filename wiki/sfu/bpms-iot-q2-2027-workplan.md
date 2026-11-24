---
title: BPMS 1.0 workplan alignment — Q2 2027 IoT target
project: sfu
updated: 2026-11-24
summary: "BPMS 1.0 workplan for the Q2 2027 IoT target: OBG and SFU milestones, drivers, MNC scope, sprint governance"
keywords: BPMS, IoT, Q2 2027, workplan, OBG, SFU milestones, MNC, tracker, capture, playback, loopback, sprint, ASIC validation
---

## Q2 2027 IoT target
**Decision (meeting, 2026-11-16):** Target is Q2 2027, not end of 2027. [RAW-20261117-01: "the target is Q2 2027, not the end of 2027"]
Demonstration path is eNodeB to UE through DCU, SFU and an active satellite. [RAW-20261117-01: "from the eNodeB through CPRI, DCU, SFU, and an active satellite to the UE"]
Initial scope is one beam, one satellite, static beam location, Doppler active. [RAW-20261117-01: "one beam, one satellite, and static beam-location configuration, while Doppler remains active"]
Integration starts before components are complete. [RAW-20261117-01: "integration must begin before every component is fully complete"]
Plans are estimates. [RAW-20261117-01: "The plans are estimates rather than fixed commitments."]
**Action (DCU and SFU teams):** Produce aligned high-level plans and input lists. [RAW-20261117-01: "produce aligned high-level plans, estimated timing for IoT testing, and lists of required system and software inputs"]

## OBG architecture
OBG sits between fiber interfaces and remaining logic in SFU and DCU. [RAW-20261117-01: "The OBG sits between the fiber interfaces and the remaining logic in both SFU and DCU."]
Device-specific PHY holds GTY (SFU) or GTM (DCU), Aurora IP and clocking. [RAW-20261117-01: "the device-specific PHY contains the SFU GTY or DCU GTM, Aurora IP, and associated clocking"]
**Action (DCU team):** Provide the DCU GTM, Aurora and clocking module. [RAW-20261117-01: "The DCU team is expected to provide a module containing the DCU-specific GTM instantiation, Aurora IP, and clocking."]
Integration phases run from bring-up to auxiliary signals. [RAW-20261117-01: "device bring-up, PHY and Aurora link-up, single-lane OBG framing, single-lane data-path connectivity, four-lane operation, and auxiliary signals"]
Light OBG content is header, destination check, CRC and payload. [RAW-20261117-01: "The initial light OBG carries the header, destination check, CRC, and payload"]
Inbound PRBS replaces the payload and keeps the OBG frame. [RAW-20261117-01: "an inbound PRBS generator and checker will replace the normal payload while preserving the OBG frame"]
A loopback or interoperability check follows each phase. [RAW-20261117-01: "a loopback or interoperability check after each phase"]

## OBG timeline and hardware dependencies
Sprints are three weeks. [RAW-20261117-01: "three-week sprints rather than four-week sprints"]
DCU PHY module and loopback are needed around early December for interoperability. [RAW-20261117-01: "the DCU needs its GTM-plus-Aurora PHY module and loopback capability available around the beginning or second week of December"]
Dates are tentative. [RAW-20261117-01: "these dates are tentative and depend on DCU readiness"]
OBG timeline excludes the software flow. [RAW-20261117-01: "did not include the software flow"]
DCU board may need software to program the GTM clock. [RAW-20261117-01: "the new DCU board may require software support to program the required GTM clock"]
Initial clock configuration expected early December. [RAW-20261117-01: "The software team expected an initial clock-configuration capability in the early part of December"]
Cable rates and availability are a risk. [RAW-20261117-01: "Shlomi identified supported data rates and cable availability as a current risk"]
No reduced-clock mitigation chosen. [RAW-20261117-01: "no alternate reduced-clock mitigation was selected at this stage"]
**Action (Shlomi, Moshik, system team, Bonela):** Resolve cabling and rate compatibility. [RAW-20261117-01: "Resolve the QSFP-DD/QSFP/SFP+ cabling and rate-compatibility requirements"]

## SFU milestones
CW playback over RFX is complete. [RAW-20261117-01: "CW playback over the RFX was already complete"]
Band-gain and band-Doppler expected this week. [RAW-20261117-01: "Viswanadh expected the band-gain and band-Doppler work to be completed during the current week"]
Initial testing uses individual CLI commands. [RAW-20261117-01: "individual CLI commands for Aurora initialization, OBG initialization, static channel mapping, band gain, and band Doppler"]
**Action (Raúl, Nilay):** Finish SFU 5-PRBS and Aurora initialization. [RAW-20261117-01: "Complete the remaining SFU 5-PRBS and Aurora initialization work"]

## Software drivers and flow
**Decision (meeting, 2026-11-16):** Low-level C drivers and APIs are developed early. [RAW-20261117-01: "aligned on developing low-level C drivers and APIs early"]
Drivers are reusable C code, not translated scripts. [RAW-20261117-01: "low-level functionality should be implemented as reusable C drivers and flows from the beginning"]
Same drivers and APIs for common SFU and DCU functions. [RAW-20261117-01: "Adi requested matching drivers and APIs for common SFU and DCU functionality"]
Immediate software needs are clock configuration and register access. [RAW-20261117-01: "The immediate software needs are clock configuration in the new environment and low-level register-access support."]
Planned process has an agent generate flow specifications and C code. [RAW-20261117-01: "an agent generates software-flow specifications and eventually C code, with human review and requirement traceability"]
Internal device-to-device flows are separate from system-level behavior. [RAW-20261117-01: "Shlomi distinguished internal device-to-device flows, which the team can define directly, from system-level behavior"]
**Action (Nilay, Adi, Raúl):** Prioritized software prerequisites by sprint. [RAW-20261117-01: "Compile a prioritized list of software prerequisites by sprint"]
**Action (design teams, software team):** Common low-level C drivers. [RAW-20261117-01: "Implement the common low-level C drivers and register-access interfaces"]

## Capture, playback and loopback
**Decision (meeting, 2026-11-16):** Capture and playback are kept next to the hardware loopbacks. [RAW-20261117-01: "The group retained capture and playback alongside the hardware loopbacks"]
Loopback points are ADC, post-band-gain, filter-bank and OBG. [RAW-20261117-01: "ADC loopback, post-band-gain loopback, filter-bank or uplink-to-downlink loopback, and OBG loopback points"]
Playback software support requested within about three weeks. [RAW-20261117-01: "requested software support by approximately three weeks from the meeting"]
DCU needs capture from the start. [RAW-20261117-01: "capture is needed from the beginning on the DCU side"]
Channel selector is added last. [RAW-20261117-01: "the larger channel selector is intended to be added last"]
First data path has two channels. [RAW-20261117-01: "the first data path still involves two channels: one MNC and one actual data path"]

## MNC, tracker and light OBG scope
**Decision (meeting, 2026-11-16):** MNC is mandatory for IoT testing. [RAW-20261117-01: "MNC is mandatory for IoT testing"]
MNC is part of the payload region. [RAW-20261117-01: "MNC is part of the payload region"]
First implementation is one beam with one MNC control component. [RAW-20261117-01: "The first implementation will use one beam with one MNC control component"]
CW may be removed if it saves time. [RAW-20261117-01: "Shlomi agreed that CW could be removed if doing so saves time"]
Tracker treatment stays open. [RAW-20261117-01: "Shlomi asked that the issue be kept in the open design discussion"]
**Action (Shlomi, Raúl, Marco):** Confirm minimum OBG content for the Q2 2027 test. [RAW-20261117-01: "Confirm the minimum OBG content required for the Q2 2027 IoT test"]

## Sprint governance and verification
Common sprint numbers and dates requested. [RAW-20261117-01: "Shlomi requested common sprint numbers and dates"]
New project manager expected the following week. [RAW-20261117-01: "a new project manager is expected the following week"]
Design-ready milestones to include verification status. [RAW-20261117-01: "Dana requested that design-ready milestones include verification status"]
Verification process to be defined jointly. [RAW-20261117-01: "Shlomi agreed and proposed defining the verification process jointly for SFU and DCU."]
**Action (Nilay, DCU team):** Common three-week sprint dates, recorded in Jira. [RAW-20261117-01: "Align the DCU and SFU teams to common three-week sprint dates beginning with the current sprint"]
**Action (Purnachandra):** Align DCU work plan with Nilay's Jira structure. [RAW-20261117-01: "Purnachandra agreed to align the DCU work plan with Nilay"]

## ASIC validation priority
**Decision (meeting, 2026-11-16):** FPGA data-path integration comes first. [RAW-20261117-01: "the immediate priority is FPGA data-path integration for the IoT demonstration"]
ASIC activity may be postponed. [RAW-20261117-01: "the activity can be postponed"]

## SFU milestones planning (meeting, 2026-11-18)
Earlier plan: first DCU-to-SFU LTE-mode tests early Q1 2027. [RAW-20261118-01: "the earlier plan targeted initial DCU-to-SFU LTE-mode tests in early Q1 2027"]
DCU team: common modules and OBG components only toward end of Q1. [RAW-20261118-01: "common modules and OBG-related components would be available only toward the end of Q1"]
DCU-to-SFU connection may slip to end of Q2. [RAW-20261118-01: "with DCU-to-SFU connection potentially delayed until the end of Q2"]
Dotan asked whether earlier OBG work can speed up the roadmap. [RAW-20261118-01: "Dotan asked whether the roadmap could be accelerated, particularly through earlier OBG work"]
OBG physical work has started with low-level scripts. [RAW-20261118-01: "OBG physical work has already begun using low-level scripts"]
Components are tested and integrated progressively, not after all software. [RAW-20261118-01: "implement and test individual components, and progressively integrate them rather than waiting for all software to be complete"]
Dotan compiles deliverables for Q4 2026, Q1 2027 and possibly Q2 2027. [RAW-20261118-01: "Dotan is compiling deliverables for Q4 2026, Q1 2027, and potentially Q2 2027"]
Roadmap carries parallel PS and PL tasks and milestone groups. [RAW-20261118-01: "parallel tasks and milestone groupings for PS and PL deliverables"]
**Action (Dotan):** Compile the parallel PS/PL roadmap. [RAW-20261118-01: "Compile the parallel PS/PL delivery roadmap and high-level milestones for Q4 2026 through Q2 2027"]

## Sprint goal realignment (meeting, 2026-11-24)
**Decision (meeting, 2026-11-24):** The sprint refocuses on 5G PRBS/BPMS and the line-rate, Aurora and framer/deframer updates; OBG initialization and related PRBS items are removed. [RAW-20261124-07: "Nilay and Raúl agreed to refocus the current sprint on completing 5G PRBS/BPMS work and the line-rate, Aurora, and framer/deframer updates, while removing OBG initialization and related PRBS items that would distract from the revised priorities."]
Reason: line-rate and clocking work takes the time left in the sprint. [RAW-20261124-07: "the expected line-rate and clocking work would consume the available time before the sprint ends"]
**Action (Nilay):** Edit the sprint goals and remove the displaced epics. [RAW-20261124-07: "Nilay agreed to edit the sprint goals and remove the epics associated with OBG initialization and the other displaced work."]
Viswanadh: final goals account for decisions from Adi and Shlomi. [RAW-20261124-07: "the final goals should account for decisions from Adi and Shlomi"]
Goals are aligned after the line-rate discussion is settled. [RAW-20261124-07: "Nilay indicated that the goals would be aligned after the line-rate discussion is settled"]
