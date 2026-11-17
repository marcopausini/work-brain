---
title: SFU software flows — service types and device bring-up
project: sfu
updated: 2026-11-17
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
