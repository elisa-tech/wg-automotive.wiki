# Meeting Notes 2026-06-26

- Date: 2026-06-26
- Status: Scheduled
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Location/Call: [Zoom link to join](https://zoom-lfx.platform.linuxfoundation.org/meeting/93901180941?password=7c7347ef-0386-4e68-8121-829b4709ef54)
- Related links: -

## Purpose

The WG is restarting. The working premise is that upstream Linux cannot be qualified wholesale for ASIL-B.
Instead, most Linux remains QM, while specific safety mechanisms, monitors, and protected resources become the target of the safety argument.

## Agenda

- WG Directions, ASIL-B Linux and ISO/PAS 8926
- Interference within the monolithic architecture of Linux
- Working exercise: minimal safety relevant function, safety state.
  - Possible mechanisms;
  - Evidence: how would we know it works.
- Follow up from the ELISA Workshop in London: Q&A Igor Stoppa (NVIDIA)

## Attendees

- Anton Ivanov
- Philipp Ahmann
- David Hamilton
- Alessandro Carminati
- Gabriele Paoloni
- Harunobu Kurokawa
- Igor Stoppa
- Michal Szczepankiewicz (left meeting early)
- Rob Woolley
- Sanif IN
- Teemu Canonical
- Sathishkumar Duraisamy
- Naoto Yamaguchi

## Notes

- Safe Linux at ASIL B -- general agreement it's achievable via ISO/PAS 8926 (treating Linux as a pre-existing software element), which relaxes traceability/coverage requirements (no longer expected to show that all of Linux was developed under ISO 26262-6 with full lifecycle traceability).
- Telltale monitor was selected for the working exercise -- a userspace watchdog-petting monitor was analyzed as a reference use case.
  - The group identified   the core problem: the monitor is vulnerable to the same kernel interference it's meant to detect -- a fundamental issue in monolithic kernels.
  - Safety Requirements Identified:
    - Kernel must **not interfere with watchdog hardware registers** after initialization.
    - **Integrity of the application's address space** must be guaranteed -- a kernel corruption could cause the monitor to miss a "not OK" message and continue petting the watchdog incorrectly.
    - **Timing** must be respected -- even a single extra pet cycle may exceed the allowed fault detection time.
- Q&A Igor Stoppa (NVIDIA) isolation approach (from London workshop)
  - Q: Gabriele asked to see protection zones within Linux. A: Code not yet public but interference models being shared; talks submitted to Linux Security/Plumbers conferences.
  - Upstream strategy -- long-term goal is upstream acceptance; current implementation can be reworked; gaining users first (Android model) may be faster than canonical upstream path.
- Expectations & Wishes for the Working Group
  - Alessandro: Vertical working groups are intended to produce use cases that feed into horizontal working groups. Request: provide at least one genuine automotive use case to validate horizontal WG work. Not urgent, but it would be very beneficial.
  - Pilipp: Ongoing safety monitoring work (Satish's work) should find a home in this WG, particularly as it fits automotive use cases.
  - Sathishkumar: Plans to continue the kernel monitor prototype using ring buffer / event-based approach. Acknowledged the kernel-interference problem Igor raised, agrees with the concern. Will review Igor's London workshop presentation.

## Decisions

| ID | Decision | Rationale | Follow-up |
| --- | --- | --- | --- |
| – | – | – | – |

## Action Items

| ID | Action | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| 1. | Review Igor's presentation and assess how isolation mechanisms could improve the kernel monitor | Sathishkumar | – | Open |
| 2. | Prepare safety requirements for next meeting | Anton | July 10 | Open |
| 3. | Propose a use case for Alessandro's LFSCS WG | Anton | July 10 | Open |

## Links

–none–

## Next Meeting

- July 10, 2026
