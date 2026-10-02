# Meeting Notes 2026-10-02

- Date: 2026-10-02, 15:00-16:00 Europe/Berlin (13:00-14:00 UTC)
- Chair: [Anton Ivanov](https://github.com/antoni-nv)
- Presentation: "Torque-request safety envelope use case: Linux component mapping on arm64" (unpublished draft)

## Purpose and scope

Review a first attempt to list the nominal Linux dependencies and potential interference sources for the torque-request safety envelope use case, and discuss whether this level of subsystem detail is useful for the Automotive WG. The list is preliminary; coverage and analysis are not complete.

## Attendees

- Anton Ivanov (NVIDIA) – organizer/presenter
- Alessandro Carminati (NVIDIA Corporation)
- Mohammad (SEGULA Technologies)
- Oscar Slotosch (Validas AG)
- Jaume (Canonical)
- Rob Woolley (Wind River Systems, Inc.)
- Christopher Peskin (Qualcomm)

## Key discussion points

### Use case and preliminary component mapping

- A QM userspace process produces torque requests. A safety process checks them against a safety envelope and outputs allow, clamp, inhibit or a request for safe degradation.
- The draft assumes generic arm64 and a bounded SPSC queue in ordinary shared memory (memfd/shmem). It considers spatial freedom from interference (**S**) and data and communication integrity (**D**).

### Main interference concerns

- **Memory lifecycle and metadata:** loading, process creation, mappings, page tables, allocation and backing introduce dependencies and potential interference paths. Alessandro emphasized allocator and page metadata corruption as a major concern. Kernel changes also alter the metadata and state that would need analysis.
- **Protection strategies:** the group discussed qualifying and hardening kernel code, and containing Linux while checking its results. Oscar noted that both approaches require call-tree and path analysis, including the safety-relevant checking mechanism. Configuration can exclude some paths, but protecting one path does not establish protection across the whole chain.
- **Execution and concurrency:** task switching, synchronization, syscalls, asynchronous execution and interrupts also need consideration.
- **Kernel and DMA access:** ordinary EL1 kernel code can access RAM through the kernel linear mapping despite separate process page tables. DMA-capable devices require separate protection, such as IOMMU/SMMU mechanisms. Hardware was outside this example's scope but matters in real systems.

### Tooling and reference platform

- Alessandro described **ksnav** from the ELISA tools WG, which derives call trees from kernel binaries. Resolving indirect-call targets remains an open problem; he plans to combine binary and source analysis. Oscar mentioned Validas's Build Inspector.
- QEMU ARM64 is the ELISA common reference platform.

### Feedback and next steps

- Anton described the slides as a raw draft that may contain factual errors and is too broad to publish in its current form. This was an initial listing exercise, not a completed inventory, qualification or demonstration of freedom from interference.
- Alessandro supported examining safety-relevant subsystems and emphasized the Automotive WG's contribution of concrete use cases that other WGs can use to explain why interference matters.

## Links

- [Meeting Notes 2026-09-04](Meeting-Notes-2026-09-04)
- [Automotive use-case presentation](files/2026-07-24/2026-07-24-usecases.pdf)
- [ELISA meeting calendar](https://elisa.tech/community/meetings/)

## Next Meeting

- October 16, 2026, 15:00-16:00 Europe/Berlin (13:00-14:00 UTC) – date to be confirmed.
