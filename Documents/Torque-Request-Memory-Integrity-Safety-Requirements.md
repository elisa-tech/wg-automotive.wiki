# Torque-request use case – platform safety goals and requirements

**Automotive Working Group draft for review.** The existing ASIL torque-request monitor is the protected element. The execution platform owns its protection. [November 13 meeting notes](Meeting-Notes-2026-11-13)

## Safety objective

The execution platform shall protect the ASIL application’s memory and execution state against software-originated interference during operation.

## Scope and assumptions

### Protected element and reference use case

A quality-managed (QM) producer and the ASIL monitor run as user-space processes on Arm64 Linux and communicate through a bounded shared-memory queue. The monitor and its in-process dependencies, including its mapped libraries, are the supplied protected element. The queue’s interface contract defines the intended writers and the state each one may modify. The reference use case ends at the software decision interface.

### Sources of interference

- **Other user-space processes.** The QM producer, system services, and any co-resident applications that can affect the protected state.
- **Linux kernel code and drivers.** Both the services that legitimately operate on the application’s state and other privileged code that can interfere with it.
- **Software-controlled DMA.** Device accesses directed by software that can reach the application’s memory or the platform state it depends on.

### Runtime and hardware assumptions

Runtime protection is in effect when the application begins operation. The hardware assumption is that correctly written memory retains its contents. The system integrator is responsible for substantiating that assumption and addressing hardware faults. ECC and processor lockstep are candidate hardware measures. Hardware can also enforce protection against software-originated interference, such as an SMMU constraining DMA programmed by a faulty driver. Boot is a separate mode of operation.

## Safety goals and derived requirements

### AWG-SG-01 – Memory contents

**Goal.** The execution platform shall protect the ASIL application’s instructions and data from unintended modification.

**What can go wrong.** The application accesses the right memory, but the bytes have changed. A faulty driver can overwrite a heap variable while its mapping stays correct.

| Requirement | Platform obligation | What to verify |
| --- | --- | --- |
| **AWG-SR-01**<br>Private memory contents | The execution platform shall protect the application’s instructions and private data against unintended modification originating outside the application. This includes executable code, mapped library code and data, and private state such as the heap and stack. | Show that a driver write or software-controlled DMA transfer targeting a page backing the monitor’s heap is blocked or its effects are contained under AWG-SR-07. Apply the same check to other processes and the kernel services that can write application memory. |
| **AWG-SR-02**<br>Shared-memory write boundaries | The execution platform shall protect shared memory mapped by the application against writes that violate the interface contract, including writes by an unauthorized party and writes to state assigned to another participant. | Show that the QM producer can update its assigned queue state and that a write to consumer-owned state or adjoining protected data is blocked or handled under AWG-SR-07. Include any writable page containing fields with different writers. |

### AWG-SG-02 – Address-space integrity

**Goal.** The execution platform shall maintain the integrity of the ASIL application’s address space throughout runtime memory operations.

**What can go wrong.** The bytes may be intact while an address points to the wrong memory or has the wrong permissions. A stale mapping can expose a page that has been reassigned to another process.

| Requirement | Platform obligation | What to verify |
| --- | --- | --- |
| **AWG-SR-03**<br>Mapping and permission integrity | The execution platform shall preserve the intended binding between each protected virtual mapping and its backing memory, and the intended effective access permissions for that memory. This applies to all access paths that can affect the mapping or its backing memory. | Show that an unintended mapping to a different page, an unintended writable alias, or corrupted mapping or permission state is prevented or handled under AWG-SR-07. |
| **AWG-SR-04**<br>Ownership and reuse of backing memory | The execution platform shall preserve the intended ownership of backing memory through runtime allocation, remapping, and release. When memory is reused, the platform shall protect it against access that is no longer authorized. | Show that stale access from a previous owner cannot silently affect a reassigned page. Check failed and concurrent memory operations for inconsistent ownership or stale access. |

### AWG-SG-03 – Execution-state integrity

**Goal.** The execution platform shall protect the ASIL application’s thread execution state and preserve its association with the correct thread and address space when execution is suspended and resumed.

**What can go wrong.** The memory and mappings can both be correct while the thread resumes with the wrong state. A context switch can restore the wrong stack pointer or select another thread’s address space even when both address spaces are individually valid.

| Requirement | Platform obligation | What to verify |
| --- | --- | --- |
| **AWG-SR-05**<br>Integrity of saved thread state | The execution platform shall protect saved thread execution state against unintended modification while the application thread is suspended and preserve its association with the thread to which it belongs. | Show that a saved instruction pointer, stack pointer, or address-space selection corrupted during suspension is prevented from affecting execution or that its effects are contained under AWG-SR-07. |
| **AWG-SR-06**<br>Correct state at resumption | The execution platform shall resume each application thread with its own intended execution state and corresponding address space. | Show that a context switch or other supported resumption cannot silently use stale state or restore another thread’s registers or address space, even when both address spaces are individually valid. |

## Requirements common to all three goals

The platform can meet the integrity goals by preventing a violation or by detecting it and containing its effects in time. Where the safety argument relies on detection, the system safety analysis establishes the required response and permitted time.

| Requirement | Platform obligation | What to verify |
| --- | --- | --- |
| **AWG-SR-07**<br>Timely detection and containment | Where the execution platform relies on detection, it shall detect the integrity violation and complete its allocated containment actions within the time budget derived from the system safety analysis. | Use the timing start point established by the system safety analysis. Show that the specified response contains the effects within the allowed time, including when the application cannot execute or signal a fault. |
| **AWG-SR-08**<br>Effectiveness under the covered faults | The execution platform shall ensure that each protection mechanism, including any detector and containment path, remains effective in the presence of the faults for which the safety argument relies on it. | Trace who can change the protected state and who controls its protection. For example, if privileged writes are constrained by a mechanism, demonstrate that a kernel fault within the claimed coverage cannot defeat that mechanism through its configuration or supporting state. Check device access and its configuration wherever DMA can reach the protected state. |

## Architecture and allocation

### Authority over application state

For application memory contents, mappings, and saved thread state, identify who can change each and what constrains that authority when a fault occurs.

| Architecture option | What the safety case must show | Where the work falls |
| --- | --- | --- |
| **Keep selected authority in Linux** | Show that the Linux paths retaining authority meet the allocated safety requirements and that interference from other kernel code and drivers is prevented or detected and contained. | Assess and verify the relevant Linux paths for the selected kernel and configuration. The scope grows with the dependencies and interference paths that can affect protected state. |
| **Move authority to an independently enforced boundary** | Show which Linux interference paths the boundary removes or contains, and that enforcement remains effective under the Linux faults it covers. Justify the enforcement mechanism and its dependencies. | Design, integrate, verify, and maintain the boundary. This may require Linux changes. The Linux assessment can narrow to the extent that the boundary removes or contains Linux’s ability to interfere. |

The two approaches can be combined. For example, a hypervisor can isolate guests from one another. If the ASIL application runs as a process inside a Linux guest, the guest kernel still controls the process’s mappings and execution state. That retained authority needs its own safety argument.

### Inputs for component allocation and verification

- **Reference configuration.** Select the kernel version and configuration, platform, enabled devices, and supported memory operations. Identify the elements that can change application contents, mappings, or thread state and the elements that enforce those boundaries.
- **Shared-memory contract.** Specify the queue’s writers and their permitted writable regions, including queue metadata. This gives AWG-SR-02 concrete access rules to verify.
- **Fault response.** Derive the permitted time budget and containment action for faults addressed through detection. Assign responsibilities between the execution platform and the rest of the system, then define the faults and conditions used to verify the response.

## Traceability to earlier ELISA goals

- **SG02** informs AWG-SG-01 and AWG-SG-02 through its treatment of runtime application address-space integrity, supporting structures, and the memory lifecycle. [ELISA address-space integrity goals](https://github.com/elisa-tech/wg-lfscs/blob/ac6abc922d7972ebbc316cb3ce336aa1a912f438/address_space_integrity/address_space_integrity.md#safety-goals)
- **SG03** informs AWG-SG-03 through its treatment of process and address-space integrity across context switches. [ELISA address-space integrity goals](https://github.com/elisa-tech/wg-lfscs/blob/ac6abc922d7972ebbc316cb3ce336aa1a912f438/address_space_integrity/address_space_integrity.md#safety-goals)
- **SG06** addresses the kernel’s own runtime address-space integrity. It is relevant wherever a platform requirement depends on preserving that kernel state. [ELISA address-space integrity goals](https://github.com/elisa-tech/wg-lfscs/blob/ac6abc922d7972ebbc316cb3ce336aa1a912f438/address_space_integrity/address_space_integrity.md#safety-goals)
