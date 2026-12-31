# OLSN: State of the Network | Year-End 2026

At the end of December, OLSN had two reasons to believe it could recover a file. Its daily backup job had restored a representative file from each of five new machine snapshots. Separately, two removable drives had been disconnected, remounted and read back against an inventory of the local language-model collection. The first result supports a claim about the latest backup cycle. The second let the owner make a concrete decision about which model files could come off the workstations.

## From selected files to recoverable machines

Recovery work began with a narrower question. Which files on a retiring drive had the owner selected, and could we account for them at the destination? Checksums answered the byte-comparison question. Migration records and explicit exclusions answered the scope question. A successful copy could settle the first while leaving the second open. That distinction mattered again when office work folders began mirroring to central storage. A mirror makes recent work available elsewhere, but it can also propagate a mistaken edit. Historical snapshots give the operator a way back.

The first accepted network backup covered four machines. By year-end, a dedicated backup host ran the sequence and also backed up its own recovery files. Encryption, incremental storage and a native scheduler made daily operation practical. We found a gap after successful backups had already been reported: a restore check had run for selected dates without a dependable place in the daily workflow. The repair attached the check to the backup job itself and made it compare a file from each exact new snapshot. On December 31 all five comparisons passed unattended. A representative restore proves that particular path worked. A complete bare-machine recovery is a larger exercise. [The first four-machine recovery set](2026-12-26-first-network-backup.md)

## Internet access under imperfect conditions

The gateway gained a third upstream connection. Workloads could prefer different connections, and workstations retained independent ways to reach the Internet. One practical failure mode shaped the design: a workstation can still see a healthy Ethernet link to a gateway that has lost upstream service. Link state alone cannot make the recovery decision.

A day of bounded hourly measurements showed why a single speed test was a poor basis for policy. Only six of 24 windows completed all three download/upload pairs; all six fell after midnight. A partly completed transfer counted as incomplete, even if one direction looked fast. The measurements document a time-of-day pattern. They do not identify whether radio conditions, contention or carrier policy caused it. Client-by-client recovery and behavior through a natural interruption remain acceptance work. [One gateway, two paths](2026-12-20-one-gateway-two-paths.md)

## What the models actually did

We compared two local models with Skizzle, the continuing reference, on the same 200 frozen questions. We also gave each model a filesystem task whose output could be compared byte for byte. Skizzle earned 123 strict answers, NVIDIA Nemotron 3.5 Bolt E4B earned 112, and Liquid AI LFM3 1.7B earned 49. The content grader credited Skizzle with five additional answers. LFM3 generated tokens quickly but often explained its reasoning when the benchmark required a single letter. Those responses consumed more time and scored poorly under the established rules.

The tool results changed the ranking. LFM3 reproduced the challenge exactly in two local and two network-file trials. The other two models each failed the first exact write in both locations. Skizzle had passed an earlier tool qualification; that success did not reproduce in this run. We kept both results. Someone choosing a model to edit files needs evidence about what it writes, even when another model answers more questions correctly.

The four-player Civilization III experiment gave us a different kind of evidence. Barnacle, playing Greece with Claude Opus 5.6 Medium in the resumed game, won decisively at Round 200. Recovery from an interrupted session, uneven player attention, bounded automation and human strategic intervention all shaped the game. We can credit the winner and describe persistence failures without treating the score as a controlled measure of intelligence. [Four Empires](2026-12-26-four-empires.md)

## Why two copies came before deletion

Registrations, downloaded files and historical libraries described the same weights under different names. Removing every apparent duplicate by filename would have risked breaking retained models. We recorded each original identity and path, grouped identical bytes by SHA-256, and kept manifests and acquisition records with the weights. Each removable archive contained 258 distinct source objects and four supporting files. Each underwent its own readback before either workstation was pruned.

The owner retired eight model registrations from each workstation. That recovered 42.343 GB. A second, separately approved pass removed historical duplicates, completed-download leftovers and selected redundant standalone files. It recovered another 72.089 GB by filesystem free-space measurement. The combined gain was **114.432 GB**. One workstation kept three standalone models for local use, even though another machine held the same weights. The operator's need for a local copy was part of the inventory decision.

## Work carried into 2027

The next recovery milestone is an encrypted off-site copy with a demonstrated restore. Gateway work still needs evidence from ordinary renewals, reconnects and outages. A bounded blockchain test-network experiment also crosses the calendar boundary. Running a synchronized node, receiving a duty, submitting work and seeing it included are separate observations. The final assessment must use the recorded duties and outcomes over the qualification period.

There is a documentation obligation alongside those technical goals. A backup job can succeed while a verifier never runs. An agent can prepare an unsuitable implementation before anyone installs it. A model can request the right tool and still write the wrong bytes. In each case the year-end ledger records what the evidence establishes, who authorized the next step, and which question remains open.
