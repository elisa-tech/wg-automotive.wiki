# Meeting Notes 2026-10-30

- Date: 2026-10-30
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Attendees: Anton Ivanov, Alessandro Carminati, David Hamilton, Christopher Peskin, Walt Miner, Nicole Pappler
- Presentation: [Use-case component mapping](files/2026-10-30/Use-case_component_mapping.pdf)

## Purpose

Map the torque-request safety-envelope use case to Linux dependencies and potential interference sources.

## Discussion

- The scoped example uses a QM producer and a safety monitor on generic Arm64, communicating through a single-producer/single-consumer shared-memory queue. Applications poll; the physical actuator is outside scope.
- Dependencies include process management, file descriptors and memory-backed mappings, virtual and physical memory, scheduling and architecture support, and timekeeping. I/O paths were not examined.
- Potential interference includes other processes, kernel code and drivers, memory-management faults, interrupts and deferred work, and DMA-capable devices. LSM hooks depend on the Linux configuration. The group discussed page-cache and allocator involvement; the exact paths require verification.
- Memory corruption was the primary concern: a corrupted safety process might crash or continue with incorrect data. Page-level protection depends on memory layout and does not by itself isolate objects sharing a page.
- The group favored deriving requirements for protected user-space execution, starting with memory management and basic system calls. Timing interference remains relevant but was deprioritized for now. David described experiments using kernel drivers to inject memory corruption; testing methods and possible collaboration remain open.

## Action Items

| Action | Owner | Status |
| --- | --- | --- |
| Continue deriving component requirements, starting with memory management. | Anton | Open |
| Follow up with David about potential ELISA collaboration on memory-corruption testing. | Anton | Open |
| Define the Linux configuration and investigate how to test memory-corruption scenarios. | Group | Open |

## Links

- [Meeting Notes 2026-10-02](Meeting-Notes-2026-10-02)
- [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)
- [Linux architecture diagram](files/2026-10-30/linux-architecture.drawio.svg)
- [Torque-request diagram](files/2026-10-30/torque-request-flow.drawio.svg)
- [ELISA meeting calendar](https://elisa.tech/community/meetings/)

## Next Meeting

- In two weeks, subject to confirmation.
