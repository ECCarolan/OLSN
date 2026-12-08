# WACO: Wireless Adaptive Connection Optimization

WACO is an operating idea for choosing among access points that are already authorized. It asks us to consider the whole connection: signal, band, negotiated link rates, errors, and useful throughput observed during normal work. A stronger signal can be a helpful clue, but it does not prove that the connection will perform better.

The idea grew from an ABS access-point change. The selected connection showed a stronger signal afterward, while the available throughput observations were not comparable enough to establish that the change caused a speed improvement. That distinction is part of the lesson: report what improved and leave unproven effects unclaimed. The experience became the first recorded WACO precedent, not a benchmark proving that stronger signal always means faster downloads.

WACO favors occasional checks at useful moments over constant scanning. Compare link quality and workload throughput when a useful checkpoint arises; preserve saved credentials and other active network paths; avoid unnecessary switching; and restore the earlier connection if a change fails. This repository omits the actual network names, identifiers, addresses, and machine settings. WACO is a documented operating concept, not installed roaming software or a background scanner.

## A recovery that exposed a gap

On December 7, 2026, ABS repeatedly connected to a weaker access point sharing the same network name. Restarting the computer did not resolve the packet loss. VCA used Victus's separate Internet connection and the private computer-to-computer link to help the owner recover ABS. A temporary access-point lock brought packet loss from 75% to 0% and restored HTTPS access. The exact cause of the weak access-point selection remains unknown.

This experience showed that WACO's periodic comparisons do not ensure that the operating system will select the best access point automatically or recover from repeated selection of a weaker one. The owner applied the recovery manually; no automatic roaming repair has been implemented. See [The Night Victus Rescued ABS](../../development/journal/2026-12-07-the-night-victus-rescued-abs.md) for the full beginner's account.
