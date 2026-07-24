# Meeting Notes 2026-07-10

- Date: 2026-07-10
- Status: Completed
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Location/Call: [Zoom link to join](https://zoom-lfx.platform.linuxfoundation.org/meeting/93901180941?password=7c7347ef-0386-4e68-8121-829b4709ef54)
- Related links: [Linux Behind the Wheel presentation](files/2026-07-10/Linux_Behind_the_Wheel.pdf)

## Purpose

The Automotive Working Group recently restarted. Its previous focus was **instrument cluster**; it is now shifting to **autonomous driving**, which imposes stricter and different requirements. This is a foundational discussion – no fixed agreements or proposals exist yet.

## Agenda

- Review proposed safety requirements.
- Discuss automotive use case proposal for Alessandro's LFSCS working group.
- Confirm next steps and owners.

## Attendees

- Anton Ivanov (NVIDIA) – host/presenter
- Oscar Slotosch (Validas AG) – ISO 26262 co-author
- David Hamilton (General Motors)
- Jaume (Canonical)
- Rob Woolley (Wind River Systems, Inc.)
- Walt Miner

## Notes

The meeting was the 2nd session of the restarted ELISA Automotive Working Group.

Anton presented "Linux Behind the Wheel" – a personal (non-official NVIDIA) framework of safety requirements for Linux in autonomous vehicle contexts.

### Key threads from the discussion:

- Non-determinism (Oscar): Linux is inherently non-deterministic; the group agreed on a "deterministic islands / safe havens" approach – partition off critical subsystems rather than trying to make all of Linux deterministic
- Driver qualification responsibility (Jaume): no resolution – who owns qualifying third-party drivers is an open question between the OS vendor, silicon provider, and integrator
- Secure boot (Jaume, Anton) serves both safety and security goals; for safety, proving "what boots is what was intended" is sufficient
- ISO 26262 3rd edition (Oscar, as a co-author): Linux will be Class 2 pre-existing software, requiring a full risk/code analysis on top of standard qualification
- Safety monitor independence: a monitor running on a potentially faulty kernel can't be trusted – must be an explicit isolation requirement

## Decisions

| ID | Decision | Rationale | Follow-up |
| --- | --- | --- | --- |
| – | – | – | – |

## Action Items

| ID | Action | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| 1. | Propose a use case for Alessandro's LFSCS WG | Anton | 2026-07-10 | Done |
| 2. | Driver integration responsibility — revisit in a future meeting | All | – | Open |
| 3. | Present NVIDIA Linux safety requirements | Anton | – | Done |

## Links

- [Linux Behind the Wheel presentation](files/2026-07-10/Linux_Behind_the_Wheel.pdf)

## Next Meeting

- July 24, 2026
