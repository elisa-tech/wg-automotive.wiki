# Meeting Notes 2026-11-13

- Status: Completed
- Location: Online working session
- Previous meeting: [2026-10-30](Meeting-Notes-2026-10-30)

## Purpose

Begin component requirements for the torque-request safety envelope, focusing on the direct dependency path and memory management, alongside the Linux Features for Safety exploration.

## Discussion and Decisions

- **Starting requirement:** Application process memory shall be isolated and protected from modification. Refine protected assets and interference sources before deriving concrete requirements. Integrity means preventing or detecting violations; it does not imply availability.
- **Existing safety goals:** Reuse old ELISA goals, including SG02 (runtime address-space integrity and associated structures) and SG06 (integrity during allocation and release).
- **Scope:** Assume hardware preserves correctly written memory; exclude radiation-induced bit flips. Software corruption through drivers, DMA and kernel code remains relevant. Record the hardware assumption or requirement in the safety manual. Hardware fault responses and redundancy are integration decisions. Boot is a separate mode outside the current scope; revisit initialization requirements later.
- **Process:** Draft offline, share topics across participants and use meetings for review.

## Actions

- Complete the requirements draft for the next meeting.
- Delegate work to interested individual members.
- Propose topics and roles in the group chat; review existing safety goals.

## Next Meeting

November 27, 2026, despite the US Thanksgiving holiday period. Minutes will be available for those unable to attend.

## Links

- [Meeting Notes 2026-10-02](Meeting-Notes-2026-10-02)
- [ELISA meeting calendar](https://elisa.tech/community/meetings/)
