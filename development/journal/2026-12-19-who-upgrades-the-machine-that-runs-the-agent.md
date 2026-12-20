# Who Upgrades the Machine That Runs the Agent?

*OLSN development journal | December 19, 2026*

## A case study in distributed agentic administration and human governance

On December 19, 2026, the Office Lab Studio Network (OLSN) completed an in-place Omarchy upgrade across three Linux workstations. The last machine to be upgraded was ABS, our primary workstation and the home of ACA, its resident Codex agent.

The most important part of the operation was not the upgrade itself. It was the decision about who should perform it.

The wrong answer came first. The right answer was already written in our governing documents.

## 1. The problem

Yarblockos, our newly commissioned mobile workstation, was upgraded first. Victus followed. GE, the owner and architect of OLSN, reported that both had booted and rebooted successfully and appeared to be working.

ABS was still running Omarchy 4.5.0-3. It was the most consequential remaining upgrade: it hosted the primary implementation agent, local AI services, an alternative network resolver and gateway, and the private documentation Git hub.

AHAB, the controller and consulting agent, initially entertained having ACA perform the update on its own host. The recommendation was premature. It treated the task principally as a routine operating-system upgrade rather than as maintenance of an important part of an interconnected system.

GE challenged AHAB on the risk. AHAB recognized the need for rollback and surviving recovery resources, but GE pressed further: review the governing documents and find the answer appropriate to OLSN itself.

This was not a request for more generic Linux advice. It was a request to apply the architecture we had already designed.

## 2. The correction was in the documents

AHAB reviewed the five current Working Ledger masters and the separate AHAB Governing Instructions. The private operational record preserves the exact revisions reviewed.

The December 11 NIGHT SHIFT operating procedure had already established sequential maintenance, independent machine operation and recovery from surviving peers. The current Operating Instructions assigned VCA, the resident agent on Victus, reference, independent verification and recovery responsibilities. They also required an independent recovery path and usable rollback before changes.

The Operational Simplicity and Compute Efficiency Doctrine called for using existing capabilities rather than inventing unnecessary infrastructure.

Taken together, these instructions changed the answer:

**VCA should supervise the upgrade of ABS from Victus. ACA should prepare ABS and hand off operational control to VCA.**

GE accepted this as the correct answer under the logic of OLSN.

This correction matters. AHAB was not retrained, replaced, or given a new tool. Human intervention directed the same agent to consult and apply an existing body of operational knowledge. Its earlier recommendation gave way to one grounded in the actual network architecture.

The documents had not magically prevented the first mistake. They provided a means of recognizing and correcting it before implementation.

## 3. The operational handoff

GE directed the communication sequence:

**ACA → AHAB → VCA → ABS**

The assignment was distributed among existing roles, rather than concentrated on ABS.

| Participant | Responsibility |
| --- | --- |
| GE | Human direction and authorization |
| AHAB | Review the governing records, evaluate the handoff, and consolidate instructions |
| ACA / ABS | Prepare the target, preserve its working baseline, and support VCA |
| VCA / Victus | Supervise implementation and maintain a surviving administration and recovery workstation |
| CYarb / Yarblockos | Remain available on another commissioned workstation |
| Ludovico | Remain operational as network infrastructure |

ACA prepared a maintenance handoff. Victus verified pinned SSH access to ABS and Internet connectivity through Ludovico. The ABS documentation backup passed verification, and matching staged package files were available for all 398 packages in the original upgrade plan. ACA identified startup regressions seen during the earlier upgrades and included the recovery requirements and post-upgrade checks.

AHAB reviewed the handoff and relayed the consolidated instructions to VCA. There was no need to download another complete installation image, reinstall ABS, establish a new remote-control system, or widen network access.

There was also no assumption that success on the two laptops guaranteed success on ABS. Different NVIDIA hardware and system configurations remained relevant. A reported Omarchy 4.6 failure building NVIDIA modules for a recovery kernel was an additional reason to verify the actual boot preparations rather than blindly reboot after package installation.

## 4. The upgrade

VCA reported that the native Omarchy updater completed successfully with normal package authentication intact. All 398 staged packages passed cache verification. The main package transaction required only **58.47 MiB of additional downloads**.

That figure describes the additional downloads during the main transaction, not the total Internet traffic or the total cost of acquiring the packages previously. Nevertheless, it demonstrates the practical value of staging and reusing available package files.

Before rebooting ABS, VCA verified the fresh read-only rollback snapshot and its Limine boot entry, configuration and boot backup checksums, the empty migration queue, new kernel, NVIDIA modules and EFI boot image.

A particularly useful moment came when an initial NVIDIA verification expected DKMS. The update had instead installed a prebuilt NVIDIA module package. VCA examined the actual system and verified the replacement package before proceeding. It did not mistake a changed implementation for an automatic failure.

ABS was then booted into the upgraded system. Victus remained operational as an independently usable administration workstation with Internet access through Ludovico. Yarblockos remained reachable.

## 5. The observed result

VCA reported the following on ABS:

| Check | Observed result |
| --- | --- |
| Omarchy | 4.6.1-1 |
| Running kernel | 7.3.8-4-omarchy |
| NVIDIA driver | 620.85.02 |
| Pinned SSH | Passed in both directions |
| Internet access | Public HTTPS passed |
| Desktop | Existing Codex session launcher and required workspace layouts restored |
| Remote desktop | Private WayVNC listener active after a targeted startup correction |
| Storage | AI-SHARED and both tested Ludovico shares accessible |
| Local AI services | Ollama, Open WebUI and Forge returned HTTP 200 |
| Model inventory | All 24 Ollama tags visible |
| OpenCode | Version 2.3.2 reported |
| Records | Maintenance records synchronized; ABS and Victus backup bundles checksum-verified |

ACA then provided a separate acceptance report from ABS. All three workstations reported Omarchy 4.6.1-1. ACA confirmed its standing session and ChatGPT on workspace 1, Forge and Open WebUI on workspace 5, and the existing workspace 2 launchers. From Victus, pinned SSH and WayVNC TLS access to ABS passed.

There was a temporary Ethernet interruption and an additional reboot. ACA's subsequent log review established that a systemctl client in a user session requested the later reboot, the Ethernet interface deactivated during shutdown, and the link returned at 1 Gbps full duplex. The initiating actor was not established, and the logs did not explain any earlier connectivity loss.

Some acceptance items remain open: actual interactive remote-desktop input following the upgrade, persistence of the latest WayVNC startup correction on a future login, actual Windows boot and actual boot into the rollback snapshot. A working snapshot entry is not proof of a successful restoration. An HTTP response from an AI service is not a comprehensive inference or model-quality test.

The network did not eliminate every interruption or guarantee recovery from a failed boot. The evidence establishes a successful upgrade with surviving administration capability, not unlimited fault tolerance.

## 6. What the controller's mistake teaches us

The success of this case is inseparable from AHAB's initial mistake.

Had OLSN been treated as a collection of individual computers, having the resident agent update its own machine might have appeared perfectly reasonable. Under our actual architecture, however, the better control arrangement was to place responsibility for the operation on a separate, already-working machine.

The governing documents established the roles, independent operation doctrine, security boundaries and recovery expectations needed to make that distinction. GE's intervention brought those instructions to bear on the live decision.

The important finding is not that the AI agent always gives the correct first answer. It is that a human-governed agentic system can have a documented basis for correcting an answer, checking it against local evidence, and carrying out the revised assignment using its existing resources.

The subsequent implementation reinforces the same principle. VCA tested the actual package and boot state, and ACA independently examined the result. The standing documentation and the live system were used together. Neither an agent's confidence nor a document alone was treated as proof.

## 7. Looking toward 2027

At present, OLSN has the unusual advantage that its principal user is also its architect and author of the governing instruction sets. GE understands not only what the agents are doing, but also how the machines and their responsibilities fit together.

A future user of such infrastructure might not possess that knowledge. They need not necessarily be the person who designs the network, writes the operating doctrine, or configures the machines.

Imagine a professionally commissioned system with a coherent, maintained instruction set; clearly assigned agent roles; authorized, secure administration and recovery mechanisms; and a human-led support hotline staffed by people familiar with the infrastructure who helped establish it. The user could direct ordinary operations and obtain human assistance when an agent encounters an unfamiliar problem, an authorization boundary, or a physical recovery requirement.

This is a concept for making governed agentic infrastructure accessible to a wider population, not a service we have established or a claim that nontechnical operation has already been validated. Such an arrangement would still require qualified human support, appropriately scoped access, current documentation, and genuine recovery mechanisms.

The possibility worth exploring is that the knowledge of how to operate an infrastructure can be encoded in a shared operational record and applied by agents on multiple machines, with humans retaining final authority.

## Conclusion

On December 19, Victus, a secondary OLSN workstation, successfully supervised the upgrade of ABS, our primary workstation. The rest of the network remained available to support the operation. ACA then independently accepted the result and verified the restoration of its working environment.

The outcome was not a demonstration of an infallible AI. It was a demonstration of a fallible AI working within an architecture that gave its human operator the means to correct it.

The machines share a common operating environment and governing instruction set. They do not share identical hardware, and their roles and recovery paths must be verified. The value of OLSN is that the authority, knowledge and practical means of administration do not have to remain concentrated in the machine undergoing maintenance.

No machine should be indispensable to the administration of the network. No resident agent should be solely responsible for its own recovery.

That is the lesson of this upgrade.

## References and evidence

- OLSN's December 11 NIGHT SHIFT maintenance procedure and December 19 governing master revisions, retained in the private operational records.
- ACA's ABS maintenance handoff, VCA's upgrade report and ACA's independent acceptance report, December 19, 2026. Supporting evidence and detailed logs are retained privately; this article is a sanitized account based on those reports.
- [Omarchy 4.6.1 release](https://github.com/omacom/omarchy/releases/tag/v4.6.1)
- [Omarchy update documentation](https://omarchy.org/manual/updates/)
- [Omarchy system snapshot and rollback documentation](https://omarchy.org/manual/system-snapshots/)
- [Omarchy issue #22593: NVIDIA module build failure on a recovery kernel](https://github.com/omacom/omarchy/issues/22593)
