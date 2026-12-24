# A Stronger Foundation

*OLSN Development Journal | December 23, 2026*

## Keeping an older server useful

We doubled the memory of a Dell OptiPlex 3020 running Debian from 8 GB to 16 GB. Linux reported 15.57 GiB usable after boot, and both new memory modules were running at their rated speed. We verified an independent Internet connection before shutting down so a workstation would remain available for recovery.

After boot, there was a brief Internet interruption while the two cellular uplinks returned. The gateway controller initially failed its scheduled check. Once both links were available, its next check passed, and the affected workstations resumed Internet access without changes on the clients. We checked both carriers separately, then verified address assignment, name resolution, forwarding, wireless access, and shared storage. The owner confirmed storage access.

At light load, the CPU package was 43°C and the kernel showed no thermal throttling since boot. The internal SSD passed its SMART health check with no reported reallocations or uncorrectable errors. An older external drive had recurring read errors. The available evidence could not distinguish the drive media from its enclosure or USB connection. We ran no memory stress test or SMART self-test.

The owner retained the existing BIOS. We checked the processor's active microcode against the Linux boot image and verified that the kernel had enabled its MDS buffer-clearing mitigation. This is one specific protection. The inspection did not establish coverage for later platform firmware fixes.

## Bringing a Mac into the network

A MacBook Pro joined as a regular client and authenticated to the existing encrypted file share. The server-side checks showed that the account had the intended read/write permissions in all three shared directories. On the Mac, the resident Codex agent verified an encrypted SMB 3.1.1 session, then created a temporary file in one directory, read it back byte for byte, and deleted it. Actual Mac-side file I/O in the other two directories and automatic remount after reboot remain untested.

The Mac agent also verified local shell and file operations, control of the native System Settings app, and window capture. The owner reviews and relays its reports manually. This gave us practical evidence of what the agent could do on macOS while keeping the existing authorization boundaries in place.

The owner sees the M2 Pro's ARM architecture and unified memory as useful research assets. Published processor results make it a worthwhile comparison candidate. We have yet to measure its performance on our own AI workloads.

The two changes tested different parts of the same system. The server upgrade tested recovery after planned downtime. The Mac tested whether a new platform could use an existing service within the permissions already established for it.
