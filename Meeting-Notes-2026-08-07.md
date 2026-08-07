# Meeting Notes 2026-08-07

- Date: 2026-08-07
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Location/Call: Zoom call
- Related links: [July 24 meeting](Meeting-Notes-2026-07-24), [Spatial-isolation presentation](files/2026-08-07/2026-08-07-spatial-isolation.pdf), [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)

## Purpose

Refine the **torque-request safety envelope** use case selected for the **Linux Features for Safety-Critical Systems** working group and identify a tractable starting point for analyzing spatial interference and freedom from interference.

## Agenda

- Review the shortlisted automotive use cases and feedback from the Linux Features for Safety-Critical Systems working group.
- Add enough detail to the torque-request safety envelope use case to derive concrete requirements.
- Discuss spatial isolation, kernel-originated interference, and the boundary between software and hardware concerns.
- Agree on follow-up work and owners.

## Attendees

- Anton Ivanov -- NVIDIA
- Alessandro Carminati -- NVIDIA Corporation
- Igor Stoppa -- NVIDIA Corporation
- Gabriele Paoloni -- Red Hat LLC
- Sathishkumar Duraisamy -- SDurai Engineer
- Rob Woolley -- Wind River Systems, Inc.
- Chris Peskin
- Walt Miner

## Notes

### Use-Case Context

- The **Linux Features for Safety-Critical Systems** working group selected the **torque-request safety envelope** from the use cases reviewed at the [July 24 meeting](Meeting-Notes-2026-07-24).
- Its feedback was that the use case does not yet contain enough detail to derive concrete requirements.
- The group also returned to an unresolved question from the prior meeting: whether spatial isolation can be considered under control in a monolithic Linux kernel.

### Kernel-Originated Interference

- The kernel remains a potential source of interference in both the minimal and more complex use cases.
- An IOMMU or System MMU can constrain device-originated DMA, but it does not protect safety-relevant state from CPU writes made by a fully privileged kernel driver.
- Smart devices add further asynchronous paths through interrupts, work queues, kernel threads, firmware interactions, and device lifecycle operations.
- The group favored beginning with the minimal torque-request scenario: it still exposes kernel-originated interference without adding a vehicle-bus and driver stack.

### Use Cases Reviewed

| Name | Description |
| --- | --- |
| **Torque-request safety envelope monitor** | A Linux safety process receives a torque request from a QM function and checks it against vehicle speed, brake status, gear state, acceleration limits, driver override, and system mode. It allows, clamps, or inhibits the request, or requests safe degradation. |
| **Vehicle-speed plausibility and publication monitor** | A Linux safety process receives multiple speed-related signals, such as wheel speed, IMU and GNSS estimates, transmission output speed, or vehicle-bus speed. It publishes a validated vehicle-speed value and a valid/invalid status for other functions. |
| **Safety gateway / signal firewall** | A Linux process receives CAN, Ethernet, SOME/IP, or other vehicle-network messages and decides which safety-relevant messages may pass, be transformed, or be blocked. Only valid, fresh, authenticated, rate-correct, and range-correct signals may cross between network domains. |

![Torque-request safety envelope and Linux communication paths](files/2026-08-07/2026-08-07-1525.svg)

_Editable source: [Excalidraw](https://excalidraw.com/#json=802DBsIYr_BBsMguSO_8l,oDn7b7sE9v4mb8AGjeYgWw)_

### Detail Needed to Derive Requirements

Alessandro and Gabriele identified information that must be added before the Linux Features working group can determine which kernel components carry safety requirements:

- The IPC mechanism between the QM control process and the safety process.
- The source and transport for each input, such as hardware registers, a vehicle bus, or a socket.
- The kernel components that touch safety-critical data along the path.

### Placement of the Safety Monitor

- Igor asked why the safety envelope monitor should run in user space. A check made at application level leaves a potentially noisy path between the monitor and the actuator; checking immediately before transmission, for example in a driver, would cover more of the path.
- Anton explained that user-space placement is a deliberate scope choice. The use case validates a value produced by a QM software component; it does not claim end-to-end integrity through to a physical actuator.
- Production systems may validate at several layers, including the application, gateway, actuator microcontroller, and voltage regulator. This use case addresses only the software application layer.
- The analysis will focus on the Linux software stack and rely on documented hardware safety assumptions rather than qualify the physical communication medium.

### Proposed Decomposition

Igor proposed separating the problem into two work streams:

1. **Address-space integrity:** establish and maintain the safety process's address space correctly throughout its lifecycle.
2. **Input/output communication:** protect data transferred to and from the safety process against corruption in transit.

This would allow the Linux Features working group to begin investigating address-space integrity while the Automotive working group defines the communication path in more detail.

### Safe Instrument Concept

- Sathishkumar described the Automotive working group's **safe instrument** concept: an application-specific component monitors signals and reports whether the system is safe to a safety guard. Unlike the safety envelope, it does not pass data downstream or perform clamp/inhibit actions.
- The proposed communication mechanism is shared memory with a safe memory-based single-producer queue mapped by each application.
- Sathishkumar asked whether the torque-request safety envelope could be incorporated into this framework. Anton saw conceptual similarities but did not have enough context from the earlier safe-instrument presentations to answer definitively.

## Action Items

| ID | Action | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| 1 | Resolve the use-case detail and scope gaps offline before the next meeting. | Anton and Alessandro | Next meeting | Open |
| 2 | Request a dedicated presentation slot for the safe-instrument work through the mailing list. | Sathishkumar | In two or four weeks | Open |

## Links

- [Meeting Notes 2026-07-24](Meeting-Notes-2026-07-24)
- [Spatial-isolation presentation](files/2026-08-07/2026-08-07-spatial-isolation.pdf)
- [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)
- [Meeting Notes 2026-06-26](Meeting-Notes-2026-06-26)

## Next Meeting

- August 21, 2026. Anton will try to resolve the use-case scope and detail questions with Alessandro beforehand. Sathishkumar may present the safe-instrument work at a future meeting.
