---
title: SFU software flows — service types and device bring-up
project: sfu
updated: 2026-11-24
summary: "SFU software flows: service-type flow, scenario model, device bring-up, initialization and configuration"
keywords: SWF, CRM, filter bank, system parameters, Shlomi, software flow, service flow, service type, scenario, bring-up, initialization, static configuration, PL loading, clock source
---

## Service-type flow
Software flows are organised by service type. [RAW-20261117-05: "a service-type-based architecture for CPPF/CPBF operations"]
Each service type is a distinct operation in a satellite pass. [RAW-20261117-05: "each service type performs a distinct operation during a satellite pass"]
Flow starts with device bring-up, including OBG and RFX clocks. [RAW-20261117-05: "begins with device bring-up, including the clocks required for the OBG and RFX sides"]
Satellite selection follows and sets the clocks for ASIC or FPGA satellite. [RAW-20261117-05: "followed by satellite selection to generate clocks appropriate to the ASIC or FPGA satellite"]
CW playback needs no OBG bring-up. [RAW-20261117-05: "CW playback does not use OBG and therefore does not require OBG bring-up"]
Proposed CW variants are static gain with static Doppler, or AGC gain with TLE-based Doppler. [RAW-20261117-05: "proposed CW variants use either static gain with static Doppler or AGC gain with TLE-based Doppler"]
Beyond CW playback, Aurora is brought up. [RAW-20261117-05: "If the flow proceeds beyond CW playback, Aurora is brought up."]
Commissioning uses five PRBS sequences and skips OBG bring-up. [RAW-20261117-05: "commissioning, which uses five PRBS sequences without OBG bring-up"]
Normal OBG path covers LTE signaling, OBG PRBS deployment testing and DCU-beam validation. [RAW-20261117-05: "regular LTE signaling from TCU to CPBF, OBG PRBS deployment testing between DCU and SFU, or validation in which a DCU beam follows the path to the SFU DAC without ADC or download"]
Telemetry is in every service type. [RAW-20261117-05: "all service types include telemetry, implemented either locally for each SWF or globally across the system"]

## Scenario model
Marco proposes a UML view next to the service-flow diagram. [RAW-20261117-05: "Marco described a complementary modeling approach based on actors and use cases from the Unified Modeling Language"]
Actors are the software that interacts with the system. [RAW-20261117-05: "The actors would represent software interacting with the system"]
Scenarios are operational contexts. [RAW-20261117-05: "scenarios would capture operational contexts such as lab bring-up, commissioning, and later operation"]
Model aims at common terminology and use cases such as power-on and satellite-type switch. [RAW-20261117-05: "The model is intended to establish common terminology and represent power-on, satellite-pass, satellite-type-switch, and related use cases."]
Satellite switch may need RFX bring-up or recalibration. [RAW-20261117-05: "a satellite-switch event may require RFX bring-up or recalibration because the clock changes"]
Aurora may stay up if its clock is constant. [RAW-20261117-05: "Aurora may not need to be brought up again if its clock remains constant"]
Flow diagram is a first simplified version. [RAW-20261117-05: "this is an initial simplified representation and may gain additional branches during deeper analysis"]
**Action (Nilay):** Send the diagram to Marco and expand it with BPMS services. [RAW-20261117-05: "Send Marco the service-flow diagram and expand it after consulting the current BPMS team"]

## Device bring-up definition
Device bring-up is the first common software deliverable. [RAW-20261117-05: "device bring-up as the first common software deliverable"]
It is common to nearly all service paths. [RAW-20261117-05: "because it is common to nearly all service paths"]
Definition rests on the required clocks and the hardware initialisation sequence. [RAW-20261117-05: "The definition should be based on the required clocks and hardware initialization sequence."]
Yocto team gets a concise list of inputs and expected outputs. [RAW-20261117-05: "a concise description of the inputs required from the system-level software team and the outputs they should expect from device bring-up"]
Marco starts after the static specifications and RTL work. [RAW-20261117-05: "they would first finish the current static specifications and RTL work, then return to the software focus and begin the device bring-up work"]
**Action (Marco):** Define the bring-up flow with inputs and outputs for the Yocto team. [RAW-20261117-05: "Define and summarize the device bring-up flow, including the required inputs from and expected outputs for the system-level software team developing the Yocto environment"]

## Top-down and bottom-up planning (status 2026-11-03)
Nilay and Marco meet to define the top-down architecture and phased flows. [RAW-20261117-06: "Nilay will meet with Marco the following day to define the top-down software architecture"]
Marco has started mapping the primary use case top-down. [RAW-20261117-06: "Marco had already begun mapping the primary use case from the top down"]
Raúl builds the Aurora initialisation flow bottom-up. [RAW-20261117-06: "Raúl is implementing the Aurora initialization flow from the bottom up"]
**Action (Nilay, Marco):** Define top-down flows and phase sequencing. [RAW-20261117-06: "Meet to define the top-down software flows and phase sequencing for the initial and subsequent development phases"]

## Clock source and PL loading (meeting, 2026-11-18)
PL load method (U-Boot or Linux) is undecided. [RAW-20261118-01: "The team has not decided whether the FPGA bitstream will be loaded from U-Boot or Linux in the new environment."]
Linux loading can cut boot time and allow updates without reboot. [RAW-20261118-01: "Linux loading can reduce boot time and permit updates without rebooting"]
U-Boot loading is current and acceptable. [RAW-20261118-01: "U-Boot loading is currently used and is acceptable because production bitstream changes are not expected frequently"]
Selected method and its consequences must be documented. [RAW-20261118-01: "The final implementation must document the selected method and its consequences."]
**Action (Ashok, Nilay):** Decide the PL load method and document dependencies and checks. [RAW-20261118-01: "Decide whether the PL bitstream should be loaded from U-Boot or Linux and document the resulting initialization dependencies and checks"]
SFU test environment has no OBG/DCU path; external 10 MHz feeds the SI5394. [RAW-20261118-01: "an external 10 MHz reference is connected to the SI5394 to generate the required clocks"]
Primary mode derives the clock via CPRI, DCU and SFU once the full setup exists. [RAW-20261118-01: "The operational primary mode will derive the clock through the CPRI-to-DCU-to-SFU path once the full setup exists"]
Until then SFU runs in secondary or external-clock mode. [RAW-20261118-01: "until then, the SFU operates in the secondary or external-clock mode"]
Adi's proposed order: start on free-running, holdover or external 10 MHz; validate the OBG link; then lock the Jupiter cleaner to OBG. [RAW-20261118-01: "bringing up and validating the OBG link, and only then commanding the Jupiter cleaner to lock to the OBG source"]
Dotan agreed software needs a defined priority and state sequence. [RAW-20261118-01: "Dotan agreed that the software should implement a defined priority and state sequence"]
Petalinux selects ASIC or FPGA clock rates by a static file before boot. [RAW-20261118-01: "the current Petalinux implementation uses a static configuration file selected before boot"]
Mode change today needs file edit and reboot. [RAW-20261118-01: "changing the mode currently requires editing the file and rebooting"]
On-the-fly switching without reboot is a future software requirement. [RAW-20261118-01: "operational flows should support on-the-fly switching rather than requiring a reboot"]
**Action (Adi, Nilay, Ashok):** Define and document the clock-source state machine. [RAW-20261118-01: "Define and document the clock-source state machine"]
**Action (Adi):** Prepare a high-level clock flow diagram for both teams. [RAW-20261118-01: "Adi confirmed that a high-level flow diagram will be prepared for both teams"]

## Initialization dependencies (meeting, 2026-11-18)
Software verifies FPGA configuration before dependent clock and device programming. [RAW-20261118-01: "software must verify FPGA configuration before starting dependent clock and device programming"]
Generated clock header files are built into software, which programs the clock devices by source selection. [RAW-20261118-01: "generated clock header files are incorporated into software, which programs the clock devices according to source selection"]
I2C controller is on the PS side but needs PL-connected I/O. [RAW-20261118-01: "The I2C controller is on the processor side, but its access depends on PL-connected I/O and related PL configuration"]
That dependency is shown explicitly in the init flow. [RAW-20261118-01: "the dependency must be represented explicitly in the initialization flow"]
Current system loads PL from U-Boot, checks it, then starts PS clock programming. [RAW-20261118-01: "the current system loads the PL from U-Boot, checks that it was loaded correctly, and only then starts software configuration"]
The PL-loaded check stays explicit if the load method changes. [RAW-20261118-01: "This check should remain explicit if the loading mechanism changes."]
ADC/DAC configuration follows clock setup. [RAW-20261118-01: "After clock setup, the next software-controlled initialization is ADC/DAC configuration."]
PL DDR is handled by PL logic, not by software in early startup. [RAW-20261118-01: "PL DDR is handled entirely by the PL logic and is not initialized or generally accessed by software during early startup"]
SFU uses PL DDR for both capture and playback. [RAW-20261118-01: "with the SFU using PL DDR for both operations"]
Adi's early sanity check: register-block access, peripheral and DDR response, external-clock measurement. [RAW-20261118-01: "access each relevant register block, verify peripheral responses and DDR access where applicable, and measure external clocks"]
Dotan links the check to health monitor and built-in tests. [RAW-20261118-01: "Dotan associated this activity with the health monitor and built-in tests"]
Placement relative to other startup tasks is open. [RAW-20261118-01: "with the exact placement relative to other startup tasks still to be incorporated into the flow"]
**Action (Adi, Dotan):** Specify the early sanity-check sequence and place it in the init flow. [RAW-20261118-01: "Specify the early FPGA sanity-check sequence, including register and peripheral access, DDR access where applicable, and external-clock measurements, and place it in the initialization flow"]

## Service execution and configuration (meeting, 2026-11-18)
BPMS uses a REST API and SQL database for pass-specific settings, including clock source. [RAW-20261118-01: "the existing REST API and SQL configuration database are used in BPMS for pass-specific settings, including clock source selection"]
**Decision (meeting, 2026-11-18):** Early SFU bring-up uses static configuration files. [RAW-20261118-01: "For early SFU bring-up, Ashok and Dotan agreed that static configuration files are sufficient"]
Writable filesystem and config files set runtime settings before any REST server. [RAW-20261118-01: "a writable filesystem and configuration files will establish runtime settings before a web or REST server is required"]
ADC/DAC configuration is part of per-pass init. [RAW-20261118-01: "ADC/DAC configuration is part of the initialization performed for each contact or satellite pass"]
PL team provides the init sequence; Ashok aligns software. [RAW-20261118-01: "the PL team must provide the required initialization sequence and Ashok will align the software implementation with it"]
First phase loads one known service-configuration file with fixed frequencies and beams. [RAW-20261118-01: "Adi proposed loading one known service-configuration file containing fixed frequencies, beams, and other use-case parameters"]
Implement through drivers and ordered actions, not DevMem register writes. [RAW-20261118-01: "rather than writing registers individually with DevMem"]
Later operation expands to multiple contacts at different times. [RAW-20261118-01: "later operation can expand to multiple contacts executed at different times"]
Service sets up the OBG-to-QV data path in both directions. [RAW-20261118-01: "establishing the data path between OBG and QV in both directions"]
Steps include ADC/DAC, gain and Doppler compensation. [RAW-20261118-01: "including ADC/DAC setup, gain and Doppler-compensation settings, and other ordered block operations"]
Beam mapping starts with a simple predefined case. [RAW-20261118-01: "Beam mapping should initially use a simple predefined case"]
Detailed mapping and driver sequence follow the BPMS 0.5 review. [RAW-20261118-01: "the detailed mapping and driver sequence will be refined after reviewing BPMS 0.5"]
**Action (Ashok):** Share the BPMS 0.5 contact/service execution document. [RAW-20261118-01: "Ashok will share the BPMS 0.5 document describing the current contact and service execution steps"]
**Action (Ashok, Adi):** Review it and produce the SFU flow. [RAW-20261118-01: "then review it and produce the corresponding SFU flow with the required PL-driver order, OBG configuration, clock switching, ADC/DAC setup, and datapath initialization steps"]
**Action (Adi):** Document the high-level OBG bring-up flow. [RAW-20261118-01: "Document the high-level OBG bring-up flow, including optics initialization, internal block sequencing, and protocol-related steps"]
External optical portion is identified explicitly; internal blocks have a defined sequence. [RAW-20261118-01: "the external optical portion must be explicitly identified, while the internal blocks have a defined sequence"]
**Action (Adi, Ashok, Nilay):** Present the init and service flow at the next review. [RAW-20261118-01: "Present the proposed operational initialization and service flow at the next review meeting"]
**Action (Dotan):** Send the invitation for the follow-up meeting. [RAW-20261118-01: "Dotan will send an invitation to all participants"]
Adi asked for Tuesday. [RAW-20261118-01: "Adi requesting Tuesday to allow the teams several days to prepare the flow"]

## Service-flow format and pre-meeting (chat, 2026-11-18)
**Decision (chat, 2026-11-18):** The presented flow structure is agreed and applies to all service flows. [RAW-20261118-03: "This structure is OK & agreed. It should be applied for all service flows"]
Structure item: flow diagram. [RAW-20261118-03: "Flow diagram"]
Structure item: post conditions. [RAW-20261118-03: "Post conditions"]
Structure item: error handling. [RAW-20261118-03: "Error handling"]
A pre-meeting on Monday morning was proposed to present the proposal. [RAW-20261118-03: "Shall we have a pre-meeting on Monday morning and I can present the proposal?"]
Goal: same concept in mind before a full spec. [RAW-20261118-03: "I'd like to ensure that before you come up with a full blown spec that we have the same concept in mind"]
A sketch of the flow content comes first, kept not over-detailed. [RAW-20261118-03: "I meant sketch the content of the flow. Just to ensure it is not over detailed."]
Diagrams are requested in PlantUML so the CPBF team can reuse them. [RAW-20261118-03: "Could you have Claude to detail it with puml format? this could be later handy as used with CPBF team"]
All diagrams are made in PlantUML. [RAW-20261118-03: "Yes I am using for all diagram plantUML"]
Sketch is due tomorrow afternoon, accepted. [RAW-20261118-03: "Is it tomorrow afternoon OK for the sketch?"]

## Service-flow diagram scope (meeting, 2026-11-19)
Marco prepares the bring-up and cloud configuration flows. [RAW-20261120-01: "Marco is preparing the bring-up and cloud configuration flows"]
Adi asked for an early diagram of major flows and required parameters. [RAW-20261120-01: "Adi asked for an early diagram focused on major service flows and required parameters"]
Immediate scope is major flows and top-level behaviour, not every implementation detail. [RAW-20261120-01: "the immediate focus should be the major flows and their top-level behavior, rather than defining every underlying implementation detail"]
Top-level flow names stages such as OBG initialization and the parameters each needs. [RAW-20261120-01: "a top-level flow should identify stages such as OBG initialization or OBG-link setup and define the parameters required at those stages"]
Detailed implementation of the underlying flow comes in a later phase. [RAW-20261120-01: "Detailed implementation of the underlying flow could be addressed in a later phase"]
Raúl may contribute to the OBG initialization flow. [RAW-20261120-01: "with Raúl potentially contributing to the OBG initialization flow"]
**Action (Marco, due later that day):** Send Adi a draft diagram, even if incomplete. [RAW-20261120-01: "send a draft diagram later that day, even if incomplete"]

## Software flow and module specifications (meeting, 2026-11-24)
Two software flows are proposed, including a tester for device and clock bring-up. [RAW-20261124-07: "Marco said two software flows had been proposed following an internal discussion, including a tester intended to check device and clock bring-up."]
The team still needs an internal follow-up and coordination with the software team. [RAW-20261124-07: "The team still needs an internal follow-up and coordination with the software team to establish status, dependencies, and next steps."]
The software team must be included in discussions of required flows and dependencies. [RAW-20261124-07: "the software team must be included in discussions of required flows and dependencies"]
The filter-bank material is a draft of how the existing implementation works, not a final specification. [RAW-20261124-07: "The filter-bank material is currently a draft describing how the existing implementation works rather than a finalized specification."]
The needed filter-bank content is understood but not yet formally documented. [RAW-20261124-07: "Marco said the required content is understood in principle but has not yet been documented formally."]
CRM module specification work has advanced. [RAW-20261124-07: "Marco reported that work had advanced on the CRM module specification and the software-flow effort"]
Clock-crossing and Aurora discussions slowed formalizing the remaining module documents. [RAW-20261124-07: "the clock-crossing and Aurora discussions had affected progress on formalizing the remaining module documents"]
Shlomi circulated a proposed system-level parameter list. [RAW-20261124-07: "Nilay noted that Shlomi had circulated a proposed system-level parameter list."]
The system-level team meeting is not yet scheduled. [RAW-20261124-07: "The team can review and amend the list before a future meeting with the system-level team, which had not yet been scheduled."]
**Action (Nilay, Marco):** Review and amend the parameter list before the system-level meeting. [RAW-20261124-07: "Review Shlomi’s proposed system-level parameter list and update or add parameters before the system-level team meeting is scheduled."]
