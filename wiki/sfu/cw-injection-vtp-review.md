---
title: CW injection block — VTP review and spec strategy
project: sfu
updated: 2026-11-18
summary: "CW injection block: VTP review, verification environment and assertions, machine-readable spec, telemetry branch"
keywords: CW injection, continuous wave, NCO, VTP, verification, assertions, machine-readable spec, requirements, cw-inject-telemetry
---

## CW injection block
One NCO generates the tone shared by sub-bands A and B. [RAW-20261117-02: "one NCO generates the complex tone shared by sub-bands A and B"]
Each band has an independent enable. [RAW-20261117-02: "Each band has an independent enable; when disabled, that band operates as a pass-through."]
Original requirement was one sub-band; duplication into the second is optional. [RAW-20261117-02: "the original requirement targeted injection into one sub-band"]
NCO produces three complex samples per clock at 350 MHz. [RAW-20261117-02: "the NCO produces three complex samples per clock at 350 MHz"]
Clip counter and event are cleared by a register write. [RAW-20261117-02: "Writing one to the clip-clear control resets the counter and event"]
Clipping is visible only through registers. [RAW-20261117-02: "clipping has no external interruption interface and is exposed only through the register/status mechanism"]

## Verification environment
Inputs, registers and reset are collected and passed to the Python model. [RAW-20261117-02: "Configuration accesses, input samples, and reset information are collected and passed to the Python model"]
Predictor does not reproduce the RTL. [RAW-20261117-02: "The predictor will not reproduce the RTL internally."]
Python model is the reference for the C driver and comparator. [RAW-20261117-02: "The model is therefore the reference for the C driver and comparator rather than an RTL-like predictor."]
Design has more than one clock. [RAW-20261117-02: "the design has more than one clock, including ASIC and FPGA variants"]
Window mode synchronizes expected stream to actual output. [RAW-20261117-02: "a window mode that observes the actual output and synchronizes the expected stream to it"]
Each block has its own isolated Python reference model. [RAW-20261117-02: "each block has its own isolated Python reference model"]
**Action (Roberto):** Confirm ASIC and FPGA clock representation in the VTP environment. [RAW-20261117-02: "Confirm how the multiple ASIC and FPGA clocks should be represented and assigned in the VTP/verification environment"]
**Action (Roberto, Dana, Marco):** Decide clock verification scope. [RAW-20261117-02: "Resolve whether verification needs to model both ASIC and FPGA clock frequencies or only validate phase-increment behavior"]

## Verification features and assertions
Re-enabled band resynchronizes to the ongoing tone. [RAW-20261117-02: "it must resynchronize to the ongoing tone rather than restart from the beginning"]
**Action (Roberto):** Implement the enable/disable resynchronization behavior. [RAW-20261117-02: "Clarify and implement the enable/disable re-synchronization behavior"]
Latency is 11 cycles input to output. [RAW-20261117-02: "the input-to-output latency is expected to be 11 cycles"]
Latency value comes from the RTL specification. [RAW-20261117-02: "Marco confirmed that this value comes from the RTL specification"]
Latency is an assertion, not only a directed test. [RAW-20261117-02: "the requirement is implemented as an assertion rather than only as a directed test"]
**Action (Roberto):** Keep latency as an assertion/checker. [RAW-20261117-02: "retain it as an assertion/checker in the verification environment"]
**Decision (meeting, 2026-11-12):** Driver validates legal ranges; RTL receives valid values. [RAW-20261117-02: "the driver should validate legal parameter ranges and that the RTL is expected to receive valid values"]
Illegal inputs are not targeted unless the specification defines a response. [RAW-20261117-02: "Illegal or unspecified input values are not currently targeted unless the specification defines an observable response"]
**Action (Roberto, Marcelo):** Add scenarios for specified error conditions. [RAW-20261117-02: "Review the specification for defined error conditions and add verification scenarios and checkers"]

## Machine-readable specification
Human-readable document stays; structured layer is added. [RAW-20261117-02: "the existing format will not be removed"]
Marco proposed a structured YAML/JSON layer next to the diagram-rich document. [RAW-20261117-02: "retaining the current diagram-rich document for human readers while adding a structured lower-level representation"]
**Decision (meeting, 2026-11-12):** Requirements get a defined structure per item. [RAW-20261117-02: "The team agreed that requirements should be organized so each item has a defined structure"]
Marco is researching schemas for AI-agent RTL design and verification. [RAW-20261117-02: "Marco is researching possible schemas for AI-agent-based RTL design and verification"]
**Action (Marco, Marcelo):** Develop the schema and get Marcelo's feedback before standardizing. [RAW-20261117-02: "Develop a structured machine-readable specification schema, such as YAML"]

## Claude agent optimization
Documentation is split into indexed work units. [RAW-20261117-02: "Marco is splitting large, unstructured documentation into work units that group related requirements and indexing them in a table"]
Knowledge is loaded per task, not the whole FPGA database. [RAW-20261117-02: "Relevant knowledge should be loaded selectively for each task"]
RTL plugin is used by the RTL group; architecture plugin mainly by Marco. [RAW-20261117-02: "the RTL plugin is used by the wider RTL engineering group, whereas the architecture plugin is primarily used by Marco"]
Recent changes reduced daily usage cost. [RAW-20261117-02: "recent changes had already reduced daily usage costs"]
**Action (Marco):** Deliver a team session on Claude/agent usage once the workflow is mature. [RAW-20261117-02: "Prepare and deliver a team session on effective Claude/agent configuration and usage"]

## cw-inject-telemetry branch (chat, 2026-11-18)
Roberto pushed rm/cw-inject-telemetry in the design repo. [RAW-20261118-02: "I pushed the rm/cw-inject-telemetry branch in the design repo"]
Purpose: fix connectivity issues and reach ADR-0031 compliance. [RAW-20261118-02: "to address some connectivity issues and achieve ADR-0031 compliance"]
RTL is stable. [RAW-20261118-02: "The RTL is stable"]
Implemented tests pass; not all tests are implemented. [RAW-20261118-02: "Not all tests have been implemented yet."]
Roberto says the changes should be ready to merge. [RAW-20261118-02: "the changes should be ready to merge"]
Changes touch shared files. [RAW-20261118-02: "they affect some shared files"]
**Action (Marco):** Review the branch before merge. [RAW-20261118-02: "it would be great if you could review them first since they affect some shared files"]
PR description is in Roberto's verification tmp area, file pr_cw_inject_refmodel.md. [RAW-20261118-02: "PR description: /workarea/apaweuc1svm02/roberto.millon-tello/bpms/bpms-sfu-fpga-verif/tmp/pr_cw_inject_refmodel.md"]
Modality supports Python 3.14.2. [RAW-20261118-02: "modality supports /tools/gnu/rocky/python/3.14.2/bin/python3"]
It needs pytest and scipy. [RAW-20261118-02: "so it needs pytest and scipy"]
**Action (Martin Falco):** Add the missing Python libraries. [RAW-20261118-02: "I asked Martin Falco to add some python libraries that are missing"]
