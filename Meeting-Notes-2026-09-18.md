# Meeting Notes 2026-09-18

- Date: 2026-09-18, 15:00-16:00 Europe/Berlin (13:00-14:00 UTC)
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Location/Call: [Zoom](https://zoom-lfx.platform.linuxfoundation.org/meeting/93901180941?password=7c7347ef-0386-4e68-8121-829b4709ef54)
- Related links: [Linux in Autonomous Vehicles presentation](files/2026-09-18-Linux-in-autonomous-vehicles.pdf), [September 4 meeting](Meeting-Notes-2026-09-04)

## Purpose

Establish a shared view of Linux in autonomous-vehicle architectures and identify a practical path toward using Linux as a trusted safety participant.

## Agenda

- Review current and proposed potential autonomous-vehicle architectures.
- Discuss Linux's safety role, boundaries, and required safeguards.
- Identify an incremental starting point and approach to upstream engagement.

## Attendees

- Anton Ivanov (NVIDIA) -- host and presenter
- Philipp Ahmann (ETAS GmbH)
- Alessandro Carminati (NVIDIA Corporation)
- Chris Peskin
- Gabriele Paoloni (Red Hat LLC)
- Igor Stoppa (NVIDIA Corporation)
- Rob Woolley (Wind River Systems, Inc.)
- Teemu Kärkkäinen (Canonical)
- Walt Miner (Linux Foundation)

## Notes

### Architecture and Safety Boundaries

- Linux commonly hosts autonomy workloads but is usually outside the safety claim; an independent safety channel validates or gates its outputs.
- Higher autonomy levels require greater availability and redundancy. Central compute sends bounded motion requests, while local ECUs retain physical control loops, plausibility checks, timeouts, and safe reactions.
- The proposed target makes Linux responsible for safety-related validation, vehicle state, trajectory envelopes, and vehicle-level control intent. AI-based perception and planning remain QM or lower ASIL.
- Trusted Linux still requires a hardware safety anchor and an independent degraded-driving fallback for total platform failure.

### Open Questions and Path Forward

- First formalize the target architecture and required trust properties, then start with two processes communicating through a defined IPC mechanism.
- Trace the resulting safety requirements to the Linux features involved, including memory, scheduling, signaling, shared memory, process lifecycle, etc.
- Use this concrete automotive case to explain to upstream kernel developers where normal quality practices help and where additional safety evidence is required.

## Decisions

No formal decisions were recorded.

## Action Items

No new assigned action items were recorded.

## Links

- [Linux in Autonomous Vehicles presentation](files/2026-09-18-Linux-in-autonomous-vehicles.pdf)
- [Meeting Notes 2026-09-04](Meeting-Notes-2026-09-04)
- [ELISA meeting calendar](https://elisa.tech/community/meetings/)

## Next Meeting

- October 2, 2026, 15:00-16:00 Europe/Berlin (13:00-14:00 UTC).
