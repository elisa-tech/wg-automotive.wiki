# Meeting Notes 2026-09-04

- Date: 2026-09-04, 15:00-16:00 Europe/Berlin (13:00-14:00 UTC)
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Location/Call: [Zoom](https://zoom-lfx.platform.linuxfoundation.org/meeting/93901180941?password=7c7347ef-0386-4e68-8121-829b4709ef54)
- Related links: [August 7 meeting](Meeting-Notes-2026-08-07), [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf), [Spatial-isolation presentation](files/2026-08-07/2026-08-07-spatial-isolation.pdf)

## Purpose

Define a use case for the **Linux Features for Safety-Critical Systems** working group; bring the FFI into the picture.

## Agenda

- Resolve the use-case with Alessandro.
- Review the proposal, its scope and detail questions.
- Map the Linux kernel components that can touch safety-critical data along those paths.
- Agree on follow-up work, owners, and due dates.

## Attendees

- Anton Ivanov (NVIDIA) - organizer/presenter
- Walt Miner
- Philipp Ahmann (ETAS GmbH)
- Alessandro Carminati (NVIDIA Corporation)
- Igor Stoppa (NVIDIA Corporation)
- Naoto Yamaguchi (Aisin Corporation)
- Rob Woolley (Wind River Systems, Inc.)
- Teemu Kärkkäinen

## Notes

### Main use-case: Linux supporting an ASIL-B safety application

What counts as the application's "safety-critical state"?

```text
Applications's userspace state
├── code / rodata where integrity matters
├── static memory / globals
├── stack (inc. kernel stack)
├── heap
├── shared buffers after they become trusted
└── input/output buffers

Kernel state controlling Process
├── task_struct / thread state
├── scheduler state
├── mm_struct
├── VMAs / page tables
├── signal state
├── timer state
├── file descriptor state
└── relevant IPC/socket state

I/O state carrying safety data
├── socket / skb / ring state
├── CAN frames
├── DMA descriptors
├── V4L2 / vb2 buffers
├── dma-buf objects
├── GPU command/result buffers
├── timestamps
└── MMIO / device configuration
```

- The analysis must distinguish:
  - the **nominal dependency path** - kernel code that legitimately handles the safety data;
  - the **interference set** - unrelated kernel code that could corrupt it simply because normal Linux kernel mappings permit it.

### Use-Case Direction

- Alessandro's memory-subsystem work needs a use case in which data travels from a device or sensor through kernel space to user space, exposing possible corruption of kernel allocations or allocation metadata. The exact allocator is not important.
- The **torque-request safety envelope monitor** remains the simplest starting point: a control process sends a request to a safety monitor, which checks it before it reaches an actuator. Adding CAN would substantially expand the scope to drivers, I/O, and interrupts.
  - The torque-request example represents a broader architecture in which an AI or autonomous-driving stack cannot be fully qualified and an independent Linux safety-envelope monitor validates its outputs.
- The **gateway ECU** use case is also promising. Its key safety question is whether a high-activity gateway process, performing allocation and copying across several networks and protocols, can interfere with co-located safety-critical processes.

### Community Feedback

- The group will use upcoming AGL and automotive events to test the use cases with OEMs, Tier 1 suppliers, and other automotive engineers.
- The immediate goal is to give non-specialists a short narrative and diagrams they can take back to internal safety experts, rather than obtain complete safety requirements at the first contact.

## Action Items

| ID | Action | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| 1 | Draft a short narrative and slides explaining the AI-output safety-envelope use case and the ECU-consolidation trend. | Anton Ivanov | Before Automotive World Japan / AGL Berlin | Open |
| 2 | Present the Automotive WG use cases and motivation at Automotive World Japan and the AGL All Member Meeting in Berlin. | Walt Miner | Upcoming events | Open |
| 3 | Prepare [Automotive WG slides](files/automotive-wg-new-direction.pdf) for Walt's presentation. | Anton Ivanov | Before presentation | Done |

## Links

- [Meeting Notes 2026-08-07](Meeting-Notes-2026-08-07)
- [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)
- [Spatial-isolation presentation](files/2026-08-07/2026-08-07-spatial-isolation.pdf)
- [Automotive WG new-direction slides](files/automotive-wg-new-direction.pdf)
- [ELISA meeting calendar](https://elisa.tech/community/meetings/)

## Next Meeting

- September 18, 2026, 15:00-16:00 Europe/Berlin (13:00-14:00 UTC).
