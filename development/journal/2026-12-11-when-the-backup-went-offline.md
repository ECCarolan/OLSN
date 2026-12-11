# When the Backup Went Offline

December 11, 2026

We had already tested a cellular backup for the lab. Later that day, we tried to collect signal information so we could tell whether moving the phone made a difference. Enabling USB debugging interrupted the tether. When the phone reconnected, the gateway saw the network interface under a different identity. Settings that expected the earlier identity no longer recognized it.

The private network was still useful. We checked whether our normal Internet connection could carry traffic from another workstation and confirmed that it could. That helped narrow the problem to the gateway and tether. We restored temporary Internet access through the regular connection while repairing the cellular path.

The gateway now recognizes the tether consistently when it reconnects. We tested that it could reach the Internet over either path and switch to the regular connection when the tether disconnected. We also verified that we could return to the previous working setup. A cellular outage while the USB link stays up is a separate case. The test did not establish that the gateway would detect it.

We paused the signal experiment. A backup connection is part of the working system once people rely on it. Before the next experiment, we will verify a separate way back in, preserve the last working setup, and prepare a rollback we can actually use. That gives the agents room to diagnose and recover while the owner keeps control of privileged changes.
