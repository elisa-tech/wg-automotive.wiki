# Meeting Notes 2026-07-24

- Date: 2026-07-24
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Location/Call: [Zoom link to join](https://zoom-lfx.platform.linuxfoundation.org/meeting/93901180941?password=7c7347ef-0386-4e68-8121-829b4709ef54)
- Related links: [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)

## Purpose

Discuss and select a use case for the **Linux Features for Safety Critical Systems** horizontal working group, as requested by Alessandro ~1 month ago. Anton presented 8 candidate use cases for group review and feedback.

## Agenda

- Present the automotive use case proposal.
- Discuss its scope and fit for Alessandro's LFSCS working group.
- Identify open questions, required changes, and dependencies.
- Agree on next steps and owners.

## Attendees

- Anton Ivanov -- NVIDIA
- Alessandro Carminati -- NVIDIA Corporation
- Jaume -- Canonical
- Oscar Slotosch -- Validas AG
- Gabriele Paoloni -- Red Hat LLC
- Igor Stoppa -- NVIDIA Corporation
- Manjushree Sathyanathan
- Matthieu Sarrazin -- Canonical
- Mikel Azkarate
- Naoto YAMAGUCHI -- Aisin Corporation
- Teemu Kärkkäinen
- Rob Woolley -- Wind River Systems, Inc.

## Notes

### Role of the Automotive Working Group

- The Automotive Working Group defines **functional use cases** for the horizontal working groups.
- Flow: Automotive defines the function --> Safety identifies kernel requirements --> Architecture formalizes the code --> Tools links Basil/artifacts.
- Use cases start discussions; they are not finished specifications.

### Freedom from Interference (Spatial/Temporal)

- Significant discussion on whether spatial/temporal interference freedom should be **explicitly stated** in the use case or treated as **implicit**.
- **Consensus:** Everyone agrees spatial isolation is necessary and cannot be ignored. It lives at a different abstraction level than the functional use case. The group acknowledges it is an important open topic for a future dedicated session.

### Proposed Use Cases

| ID | Name | Description |
| --- | --- | --- |
| 1 | **Torque-request safety envelope monitor** | A Linux safety process receives a torque request from a QM function and checks it against vehicle speed, brake status, gear state, acceleration limits, driver override, and system mode. It allows, clamps, or inhibits the request, or requests safe degradation. |
| 2 | **Vehicle-speed plausibility and publication monitor** | A Linux safety process receives multiple speed-related signals, such as wheel speed, IMU and GNSS estimates, transmission output speed, or vehicle-bus speed. It publishes a validated vehicle-speed value and a valid/invalid status for other functions. |
| 3 | **Safety gateway / signal firewall** | A Linux process receives CAN, Ethernet, SOME/IP, or other vehicle-network messages and decides which safety-relevant messages may pass, be transformed, or be blocked. Only valid, fresh, authenticated, rate-correct, and range-correct signals may cross between network domains. |
| 4 | **Brake-light / hazard-warning output** | A Linux safety process receives brake-pedal state, deceleration, crash indication, or an emergency-braking request and controls a brake-light or hazard-warning output. It ensures that the external warning is asserted when braking or an emergency condition is detected. |
| 5 | **Actuator-command freshness supervisor** | A Linux safety process monitors whether a QM controller continues to produce fresh, bounded, and coherent actuator commands. It invalidates stale, inconsistent, or heartbeat-missing steering, torque, or brake requests and requests a safe state. |
| 6 | **Perception-output freshness and validity monitor** | A Linux safety process monitors camera or perception outputs for freshness, sequence continuity, timestamp correctness, and validity. It checks that the pipeline is alive, fresh, and internally coherent, but does not assess the semantic correctness of object detection. |
| 7 | **Thermal or power safety monitor** | A Linux safety process monitors SoC temperature, board temperature, power rails, or actuator-ECU thermal state and requests derating or shutdown when limits are exceeded. |
| 8 | **Safety-state publisher for vehicle mode** | A Linux safety process maintains and publishes a protected vehicle mode or state, such as parked, drive-ready, autonomous-enabled, degraded, faulted, or emergency-stop requested. |

### Feedback on Use Cases

- **Alessandro:** All 8 are valid, real automotive use cases. They can all serve as starting points. The automotive WG should own and refine them.

## Decisions

| ID | Decision | Rationale | Follow-up |
| --- | --- | --- | --- |
| 1 | The Automotive Working Group will own and refine the functional use cases. | Domain experts should define functions that drive work in the horizontal working groups. The use cases are starting points, not finished specifications. | Alessandro will prioritize 1–3 use cases. |
| 2 | Start with a small set of technically interesting use cases, favoring a minimal case where appropriate. | Vehicle speed and brake light monitoring offer simple entry points while still exposing deeper stack concerns. | Define timing, integrity, and availability requirements for the selected use case(s). |

## Action Items

| ID | Action | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| 1 | Review the eight use cases and prioritize 1–3 technically interesting starting points. | Alessandro | TBD | Open |

## Links

- [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)

## Next Meeting

- August 7, 2026
