---
title: OBG to mapper interface — 72-bit plus sideband vs 64-bit stream
project: sfu
updated: 2026-11-24
summary: "OBG to mapper interface: 72-bit plus sideband vs 64-bit stream, CMT transport, OBG frame and ICD, DCU Lite thin path and mapper reuse"
keywords: OBG, mapper, interface, 72-bit, 64-bit, sideband, CMT, ICD, bitstream, frame, thin path, AXI payload, DCU Lite, beam mapper, bin mapper, channel mapper
---

## Responsibilities
Producer generates channel and mapping information; consumer-side mapper applies it. [RAW-20261117-03: "the producer generates channel and mapping information, while the consumer-side mapper applies it"]
Open issue is how the OBG link transports and exposes the fields. [RAW-20261117-03: "the remaining issue is how the OBG link should transport and expose those fields"]
Adi: OBG wraps, transports and unwraps the data. [RAW-20261117-03: "responsible for wrapping the required data into an OBG frame, transporting it, and unwrapping it on the receiving side"]
Marco: OBG transports mapper content without interpreting it. [RAW-20261117-03: "the OBG link should transport mapper-related content without interpreting its meaning"]
Producer and consumer blocks are not in dispute. [RAW-20261117-03: "there was no remaining disagreement about which block produces the data or which block consumes it"]

## Interface proposals (open)
Raúl: keep the 72-bit data path for antenna-carrier samples and tracker bins. [RAW-20261117-03: "Raúl proposed keeping the existing 72-bit streaming data path for antenna-carrier samples and tracker bins"]
Reason for 72 bits: integral number of I/Q samples. [RAW-20261117-03: "72 bits provides an integral number of 18-bit I/Q samples"]
Raúl: slow header and control fields leave through sideband ports. [RAW-20261117-03: "would be extracted by the OBG deframer and exposed through separate sideband ports"]
Sideband fields still travel in the OBG frame over Aurora. [RAW-20261117-03: "the sideband approach would not bypass Aurora between devices"]
Marco: one 64-bit stream per lane. [RAW-20261117-03: "Marco proposed using a single 64-bit stream for each lane"]
Under Marco's proposal OBG does minimal framing. [RAW-20261117-03: "the OBG link would perform minimal framing functions, such as adding or checking the frame number and CRC"]
Marco: one interface makes OBG identical at DCU and SFU. [RAW-20261117-03: "a single 64-bit interface would make the OBG link reusable and structurally identical at the DCU and SFU programmable-logic boundaries"]
Raúl: asymmetry of the current frame is intentional. [RAW-20261117-03: "the existing OBG frame is intentionally asymmetric because different fields are used in different directions"]
Raúl: 64 bits moves framing and data-path work into the mapper or demapper. [RAW-20261117-03: "this would effectively shift framing and data-path responsibilities into the mapper or demapper"]
**Action (Raúl, Marco, Shlomi):** Schedule a follow-up meeting on the interface choice. [RAW-20261117-03: "Schedule a follow-up meeting to resolve whether the OBG-to-mapper interface should retain the existing 72-bit payload plus sideband ports"]
**Action (Raúl, Marco, Shlomi):** Document the OBG and mapper ownership boundary. [RAW-20261117-03: "Document the selected ownership boundary between the OBG link and mapper"]
**Action (Raúl, Marco):** Assess the 72-bit to 64-bit change. [RAW-20261117-03: "Assess the architectural implications of changing the established 72-bit data path to 64 bits"]

## CMT transport and timing
**Decision (meeting, 2026-11-09):** The large CMT block travels in the payload path. [RAW-20261117-03: "it can travel through the same path as the payload as a continuation of the payload stream"]
Raúl: CMT ID and status as header fields on a sideband. [RAW-20261117-03: "treating them as header fields and exposing them through a sideband interface rather than sending them through the main payload stream"]
Channel-map information updates at the PPS boundary. [RAW-20261117-03: "channel-map information is updated at the PPS boundary and transmitted during defined timing windows"]
SFU applies the map in logic, no software involved. [RAW-20261117-03: "The SFU applies the map through logic, without software involvement in the mapping operation"]
Adi: the PPS boundary does not prove pure logic is required. [RAW-20261117-03: "the one-second PPS boundary establishes system alignment but does not by itself prove that all processing must be pure logic"]

## OBG frame redesign (open)
Marco: OBG-owned and mapper-owned fields are interleaved in the current frame. [RAW-20261117-03: "blue OBG-owned fields and orange CMT or mapper-owned fields are interleaved in the current frame"]
Raúl: redesign needed only if CMT status moves into the payload stream. [RAW-20261117-03: "a redesign is only necessary if CMT status is moved into the main payload stream"]
No final selection was documented. [RAW-20261117-03: "the meeting ended without documenting a final selection"]

## OBG bitstream and ICD update (status 2026-11-03)
Raúl has an OBG bitstream, lab validation not complete. [RAW-20261117-06: "Raúl generated an OBG bitstream but has not yet completed laboratory validation"]
Updated OBG Frame and Link ICD changes where some frame fields are processed. [RAW-20261117-06: "analyzing the updated OBG Frame and OBG Link ICD, which changes where certain OBG Frame fields are processed"]
OBG clock sources were updated. [RAW-20261117-06: "Vikas updated the clock sources needed for the OBG side"]
**Action (Raúl):** Review bitstream and ICD changes, validate the clock sources. [RAW-20261117-06: "Review the generated OBG bitstream and ICD changes, complete the OBG-side work, and validate the updated clock sources once the bitstream is ready"]

## Mapper processing structure
Adi: mapper holds separate sample and control logic. [RAW-20261117-03: "one path processes IQ or channel samples, while other logic handles mapping tables, addresses, control fields, and FIFO management"]
Marco: mapper buffers channels and reads them by channel-map address. [RAW-20261117-03: "the channel mapper must buffer the received channels and read them using addresses supplied by the channel map"]
Marco: a shared 64-bit CDC FIFO is simpler. [RAW-20261117-03: "a shared 64-bit clock-domain-crossing FIFO and common stream a simpler implementation"]
Adi: slow control needs no timing-sensitive transport. [RAW-20261117-03: "slow control data does not necessarily need the same timing-sensitive transport as the sample path"]
Marco: the protocol carries the value every frame. [RAW-20261117-03: "the protocol requires the relevant value to be written or carried every frame"]

## DCU Lite thin OBG path and mapper reuse (meeting, 2026-11-23)
Marco: the OBG framework normally expects a complete frame. [RAW-20261124-06: "Marco noted that the OBG framework normally expects a complete frame with a defined number of data and control bits"]
Raúl: the initial thin path transfers only the AXI payload; the rest of the frame is defined later. [RAW-20261124-06: "Raúl clarified that, for the initial thin data path, only the AXI payload will be transferred and the remaining frame definition will be completed later"]
**Decision (meeting, 2026-11-23):** Marco accepts the thin path if the OBG framework adapter can skip the control region in the first version. [RAW-20261124-06: "Marco accepted this approach provided the OBG framework adapter can skip the control region in the first version"]
**Action (Purnachandra, Marco, Raúl, Anudeep):** Confirm the thin adapter and control-region behavior for the DCU Lite OBG path. [RAW-20261124-06: "Confirm the required thin adapter and frame/control-region behavior for the initial DCU Light OBG data path, and incorporate the agreed interface into the implementation plan. (Purnachandra, Marco, Raúl, Anudeep)"]
The DCU beam mapper selects the destination container and the FPGA or ASIC filter-bank clock domain. [RAW-20261124-06: "The beam mapper will select the destination container and the appropriate FPGA or ASIC filter-bank clock domain"]
The DCU bin mapper keeps SFU channel-mapper capabilities, including mapping a channel to an OBG lane. [RAW-20261124-06: "The bin mapper is expected to retain capabilities similar to the SFU channel mapper, including mapping a channel to an OBG lane"]
Marco: SFU and DCU producer-consumer interfaces are meant to be as symmetric as possible. [RAW-20261124-06: "Marco said the SFU and DCU producer-consumer interfaces were intended to be as symmetric as possible"]
The DCU can reuse the SFU channel-mapper interface template. [RAW-20261124-06: "allowing the DCU to reuse the SFU channel-mapper interface template"]
Main difference: the DCU mapping table comes from management software. [RAW-20261124-06: "the DCU mapping table is supplied by management software rather than by the SFU inline mapping table"]
**Action (Anudeep, Marco):** Align DCU beam/bin-mapper definitions with the SFU channel mapper and report reuse or mismatches. [RAW-20261124-06: "Align the DCU beam/bin-mapper definitions with the SFU channel-mapper implementation and report any reuse opportunities or mismatches. (Anudeep, Marco)"]
