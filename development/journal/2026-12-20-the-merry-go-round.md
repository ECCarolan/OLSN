# The Merry-Go-Round: When Automation Creates More Work

*OLSN Development Journal | December 20, 2026*

We wanted one gateway to choose between two Internet services. The computers using it should inherit that choice, and the owner should spend less time tending the network. By the end of the evening that was how it worked. Getting there involved a rollback, too many password prompts, and a Windows task that flashed a PowerShell window every minute.

## A permission to test is a permission to test

An access audit showed that ACA could manage both Linux machines with administrator authentication. Neither audited account had general passwordless administrator access. The owner approved a narrower change. A dedicated diagnostic could exercise either Internet path without prompting, and its temporary test setup would be removed afterward. We verified that an unrelated privileged action still required authentication.

That let us compare the two connections from more than one computer without sending the owner back to a terminal. It did not cover the next job, which needed to install and validate a system service. The mistake would have been to treat that boundary as a reason to grant broad access. The actual problem was how we organized the authorized installation.

## The installation that kept coming back

ACA's first installer made a backup and set a timed rollback. Both were useful. It also required the owner to type a final token after testing, although the owner had already authorized the operation. Manual switching worked, but the terminal closed before the confirmation and the rollback restored the original setup.

A recovery attempt was meant to finalize automatically. Its verification compared human-readable route output and rejected a valid line because it ended in a space. We switched the check to structured route data and verified the policy. By then the owner had already been through several interactions. ACA compounded that by directing the owner to authenticate at a window that had already closed after successful validation. Checking the live terminal first would have saved that request.

The rollback did its job. The avoidable work came from requiring a second approval signal, using a brittle acceptance check, and reporting the last known state as if it were current.

## The Windows layer we didn't need

AHAB asked ACA to configure the Windows Desktop. ACA built a scheduled health and recovery loop where the first question should have been whether Windows needed another decision loop at all.

A PowerShell execution restriction blocked the first procedure. A subsequent run failed its scheduled-task check. The rollback code then mishandled a saved JSON array. When Windows showed equal effective route metrics, we had to account for both the interface and route metrics. AHAB introduced another parameter error while repairing the procedure. Even after installation worked, a PowerShell window flashed every minute. Our automation had created a new interruption on the machine the owner was trying to use.

We disabled both Windows monitoring tasks and kept the wired preference. AHAB verified the effective Ethernet route in the owner's PowerShell output. After the central gateway changed carriers, the owner confirmed that the Desktop still had wired Internet. ACA independently verified the new carrier through a separate wired client. Those observations established the result without another round of workstation carrier tests.

## Make the prompt earn the interruption

The owner established a standing rule. Check the live operation before asking him to touch anything, treat his explicit authorization as sufficient within scope, and keep required administrator authentication intact. Where possible, one authenticated operation should install, validate and finalize the change. The agent should remain with the job and report the actual rollback state.

We added a short audible reminder every 60 seconds while a supported native administrator prompt is genuinely waiting. The helper leaves password entry with the operating system and stops after authentication, cancellation, timeout or exit. Simulated timing and stopping behavior passed, and the desktop played a test tone. We have yet to independently confirm the full audible cadence against a real waiting prompt.

## Let either carrier keep the job

The first gateway policy favored one carrier and returned to it on recovery. The owner wanted either carrier to stay in use as long as it performed well. Availability alone misses cases where a link responds to a small request yet struggles to move a useful amount of data. Conversely, a single slow request can be a transient fluctuation.

The revised controller checks the in-use carrier over HTTPS every **60 seconds**. **Three consecutive checks of at least 750 ms** trigger a comparison. That time measures the health request. Bandwidth comes from separate, equal-size downloads.

A performance switch requires **three consecutive complete comparisons** in which the active carrier is below **10 Mbps** and the alternate is at least **50% and 3 Mbps faster**. A **30-minute hold** follows a change. Three failed health checks can bypass the hold if the alternate is working. Recovery of the former carrier alone never causes a return. Manual selection and twice-daily comparative measurements remain available.

One authenticated installation ran acceptance and canceled rollback automatically. Controlled tests exercised retention in both directions, temporary degradation, sustained advantage, the hold, failure override, and recovery without a return switch. Live checks verified both Internet paths, manual selection and release, and delivery through the existing notification consumer when invoked. We did not force a live automatic outage or reboot. Unattended notification delivery also remains unverified.

A final bounded comparison measured **5.97 Mbps** down on the active service, with its upload timing out. The alternate measured **35.18 Mbps** down and **5.70 Mbps** up. The owner chose the alternate, and ACA confirmed that clients could use it before leaving the controller in automatic mode. That single comparison informed a human decision. It did not meet the three-observation rule for an automatic switch.

## One gateway. One controller. One policy.

The Desktop chooses its local path, and its wired connection inherits the gateway's carrier decision. The gateway owns the comparison, hold, and failover. The owner can still intervene directly when the evidence warrants it.

We spent part of the evening adding decisions to places where they did not belong. The useful work was deciding where those decisions belonged, then taking the extra ones out.
