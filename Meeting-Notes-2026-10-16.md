# Meeting Notes 2026-10-16

- Date: 2026-10-16
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Invited speaker: Vito Magnanimo (NVIDIA), Safety Software Architect
- Presentation: [PAS8926 and Linux - From pre-existing code to a safety argument](files/2026-10-16/PAS8926_and_Linux_%E2%80%93_From_pre-existing_code_to_a_safety_argument.pdf)

## Purpose

Special Automotive WG session with invited speaker Vito Magnanimo, providing an overview of ISO/PAS 8926:2024 and how it can support the safe integration of Linux into automotive systems, particularly those enabling autonomous driving.

## Agenda

- Existing routes for reusing software under IEC 61508 and ISO 26262.
- ISO/PAS 8926 assessment, classification and verification framework.
- Application to Linux and its relationship to the draft third edition of ISO 26262.

## Attendees

- Anton Ivanov (NVIDIA) - chair
- Vito Magnanimo (NVIDIA) - invited speaker
- Alessandro Carminati (NVIDIA Corporation)
- Gabriele Paoloni (Red Hat LLC)
- Jaume (Canonical)
- Naoto YAMAGUCHI (Aisin Corporation)
- Rob Woolley (Wind River Systems, Inc.)
- Ronak

## Notes

The following summarizes the invited presentation.

### Reusing pre-existing software

- Pre-existing software can bring architectural weaknesses, gaps in requirements, design and test evidence, and a changing version, configuration and hardware baseline.
- Vito reviewed the existing IEC 61508 routes for proven-in-use software and assessment of existing software, and the ISO 26262 routes for development in an item's context, qualification, reuse as a Safety Element out of Context (SEooC), and proven in use.
- ISO/PAS 8926 adds a framework that connects assessment of existing software to planned safety activities and verified integration. The assessment is tied to a selected version, configuration and target architecture.

### Provenance, complexity and classification

- Provenance categories describe development-process evidence: P1 has evidence of a process based on an appropriate standard; P2 has process gaps that are acceptable or mitigated; P3 covers other cases.
- Complexity categories describe uncertainty in the intended context: C1 has no determined measures indicating high complexity; C2 permits high complexity when systematic-fault risk is sufficiently low or manageable in the target architecture; C3 covers other cases.
- The combination determines the evaluation path. Class I follows software-component qualification under ISO 26262-8:2018 Clause 12. Class II requires suitability analysis and verification. The PAS matrix does not recommend P3/C3 software for functional safety use.
- Complexity assessment can consider control and data flow, interfaces and call depth, shared objects and concurrency, and scheduling and deadlines. Measures and limits need project-specific justification.
- For Class II, the process includes impact analysis and planning, refinement of architecture and safety requirements, safety analysis, measures or changes where needed, and verification of the element and its integration. Class II elements can contain Class I sub-elements; interactions and the integrated whole still need analysis and verification.

### Application to Linux

- The presentation identifies an open-source OS such as Linux as a Class II candidate, with challenges including interference protection, hardware-fault reactions and unused-code coverage.
- Example weaknesses include unexpected kernel writes corrupting safety-related kernel data, kernel writes corrupting safety-process memory, and double allocation returning memory that is already in use.
- Vito illustrated a possible argument toward C2/P2: add and verify safety measures to make complexity-related risk manageable in the target architecture; collect existing quality evidence and assess and mitigate development-process gaps.
- Monitoring, isolation and recovery were shown as architectural measures. A justified C2/P2 assessment would lead to Class II for the selected version, configuration and use; this example does not establish a general Linux safety qualification.

### Relationship to ISO 26262 third-edition work

- The presentation describes ISO/PAS 8926 as a basis for existing-software evaluation in Part 8, Clause 11 of the draft third edition of ISO 26262.
- It highlights proposed changes to classification and verification requirements and to the applicability of reuse routes. These comparisons refer to the supplied DIS dated August 19, 2026, and are draft material, distinct from the published ISO/PAS 8926:2024.

## Decisions

No formal decisions were recorded in the supplied material.

## Action Items

No new assigned action items were recorded in the supplied material.

## Links

- [Presentation PDF](files/2026-10-16/PAS8926_and_Linux_%E2%80%93_From_pre-existing_code_to_a_safety_argument.pdf)
- [Meeting Notes 2026-10-02](Meeting-Notes-2026-10-02)
- [Linux in Autonomous Vehicles session, September 18](Meeting-Notes-2026-09-18)
- [ELISA meeting calendar](https://elisa.tech/community/meetings/)

## Next Meeting

- To be confirmed.
