---
title: OBG line rate 24.576 Gb/s — CDR, optics and clocking
project: sfu
updated: 2026-11-24
summary: "OBG line-rate change from 19.66 to 24.576 Gb/s: why (CDR, optics), DCU and SFU clocking at 384 MHz, timing-closure fallback options"
keywords: OBG, line rate, 24.576 Gb/s, 19.6 Gb/s, CDR, optics, QSFP, SFP, Aurora, clk_aurora_user, recovered clock, ref-clock, Si5344, Si5394, jitter cleaner, QPLL, LPCLL, 384 MHz, 307.2 MHz, 192 MHz, MMCM, BUFG_GT, timing closure, DCU, IBERT
---

## Why change the line rate (email, 2026-11-24)
Modules with CDR disabled bring uncertainty on jitter tolerance, BER, optical distance, qualification and vendor dependency. [RAW-20261124-05: "Vendors can provide modules with CDR disabled, but this introduces uncertainty around jitter tolerance, BER, optical distance, qualification, and vendor dependency."]
A custom CDR for 19.6 Gb/s is possible but has cost, lead-time and volume concerns. [RAW-20261124-05: "A custom CDR solution for 19.6 Gb/s is possible but has cost, lead-time, and volume concerns."]
The preferred alternative is an OBG line rate of 24.576 Gb/s with standard off-the-shelf optical modules. [RAW-20261124-05: "Preferred alternative is to change the OBG line rate to 24.576 Gb/s, enabling the use of standard/off-the-shelf optical modules."]
24.576 Gb/s is 245.76 MHz x100, 307.2 MHz x80 and 384 MHz x64. [RAW-20261124-05: "24.576 Gb/s provides clean clock relationships: 245.76 MHz x100, 307.2 MHz x80, and 384 MHz x64."]
Tests at about 24.5 Gb/s passed with GTY-based testing and IBERT. [RAW-20261124-05: "Testing at approximately 24.5 Gb/s has already passed using both GTY-based testing and IBERT."]
The main design considerations are timing at 384 MHz and verification of the SFU jitter-cleaner/clocking scheme. [RAW-20261124-05: "Main design consideration is timing at 384 MHz and verification of the SFU jitter-cleaner/clocking scheme."]
**Decision (email, 2026-11-24):** Evaluating 24.576 Gb/s with off-the-shelf optics is the preferred direction, subject to clocking/timing verification and alignment from Adi and Shlomi. [RAW-20261124-05: "Proceed with evaluating 24.576 Gb/s using off-the-shelf optics as the preferred direction, subject to clocking/timing verification and alignment from @Adi & @Shlomi."]
Stakeholder alignment on changing the OBG line-rate definition is an open action. [RAW-20261124-05: "Get stakeholder alignment on changing the OBG line-rate definition."]
Adi asks to evaluate the architectural implication of revising the clocking structure, internal and external. [RAW-20261124-05: "I think we need to evaluate the architectural implication of revising the clocking structure, internal and external, in order to conclude this topic."]

## DCU clocking at 24.576 Gb/s (email, 2026-11-24)
The DCU Si5344 reference clock stays at 245.76 MHz. [RAW-20261124-05: "The Si5344 reference clock remains unchanged at 245.76 Mhz."]
The DCU LPCLL multiplier changes from x80 to x100, so the user and recovered clocks go from 307.2 MHz to 384 MHz. [RAW-20261124-05: "With the LPCLL multiplier changing from x80 to x100, the user and recovered clocks increase from 307.2 MHz to 384 Mhz."]
The DCU recovered clocks are 245.76 MHz for CPRI and 384 MHz for Aurora. [RAW-20261124-05: "In the new scheme, the recovered clocks are 245.76 MHz for CPRI and 384 MHz for Aurora."]
The recovered clock to the Si5344 changes from 30.72 MHz to 7.68 MHz to keep a common divider. [RAW-20261124-05: "The recovered clock supplied to the Si5344 also changes from 30.72 MHz to 7.68 MHz to maintain a common divider."]
Anudeep finds the DCU change feasible, with the jitter cleaner supporting the primary and secondary clock modes. [RAW-20261124-05: "This appears feasible, and the jitter cleaner should support it for both the primary and secondary clock modes we discussed in DCU."]
OBG internal timing still needs evaluation, common to DCU and SFU. [RAW-20261124-05: "The internal architecture of obg still needs further evaluation for the aspects of timing, which is common to both DCU and SFU."]

## SFU clocking at 24.576 Gb/s (email, 2026-11-24)
clk_aurora_user = lane-rate / 64 goes from 307.2 MHz to 384 MHz. [RAW-20261124-05: "clk_aurora_user = lane-rate / 64              : 307.2 MHz -> 384 Mhz."]
The SFU recovered clock goes from 307.2 MHz to 384 MHz. [RAW-20261124-05: "recovered clock                                               : 307.2 MHz -> 384 Mhz."]
The GTY ref-clock (jitter-cleaner output) goes from 307.2 MHz to 384 MHz. [RAW-20261124-05: "GTY ref-clock (jitter-cleaner output)      : 307.2 MHz -> 384 Mhz."]
The loop stays 1:1 with QPLL N=32 unchanged, and all clocks are locked to the recovered clock. [RAW-20261124-05: "(1:1 loop as today; QPLL N=32 unchanged; all clocks locked to the recovered clock)"]
The SFU implication is timing closure at 384 MHz. [RAW-20261124-05: "So, the implication is timing-closure at 384 MHz"]
The Aurora core stays at 384 MHz. [RAW-20261124-05: "the Aurora core stays at 384 MHz"]
The framer/deframer then runs at a lower clock. [RAW-20261124-05: "the framer/deframer runs at a lower clock:"]
Option 1 is 307.2 MHz x 64 bits from an MMCM 384 x 4/5 with an async FIFO. [RAW-20261124-05: "307.2 MHz x 64 bits                   :  MMCM 384 x 4/5, async FIFO"]
Option 2 is 192 MHz x 128 bits from 384 / 2 on a BUFG_GT, synchronous. [RAW-20261124-05: "192    MHz x 128 bits                :   384 / 2 BUFG_GT, synchronous"]
