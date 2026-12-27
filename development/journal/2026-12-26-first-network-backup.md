# The first four-machine recovery set

December 26, 2026

Our first complete local backup finished with four Linux snapshots, 233.93 GB newly stored and 1.634 TB still free. The [earlier journal](2026-12-26-from-storage-consolidation-to-network-recovery.md) ended with an open question: could the scheduled machinery protect the full selection of live data and recover a file from each machine? This run supplied that evidence.

## What the first run established

One coordinator sent the four sources through a single encrypted Restic repository in sequence. The recovery set includes system configuration, boot recovery information, repositories and unique working files. The server also contributes the central copies of selected office folders. When an office mirror propagates a deletion, a completed snapshot can still hold the previous version. Bulk model libraries and Windows installations have separate recovery requirements.

The three workstation snapshots added about 40.05 GB, 2.02 GB and 0.53 GB respectively. The server added 191.33 GB. These figures measure newly stored data. They cannot tell us the size of a workstation's recoverable file tree: compression and chunks already present in the shared repository both affect the result.

For each snapshot, the coordinator restored a representative file and compared its contents with the commissioning reference. All four comparisons passed. Repository checks also passed before and after the first monthly prune. No snapshots expired. These checks establish a readable repository and a working restore path for the sampled files. A complete rebuild onto replacement hardware remains untested.

## How daily recovery works

Each daily run produces a recovery point for every successful source while transferring and storing new data incrementally. An unavailable workstation is logged and the coordinator moves on. One lock covers backup and maintenance so pruning cannot compete with a writer. After acceptance, retention became active at 30 daily, eight weekly and twelve monthly recovery points per machine. The monthly prune reclaims storage released by retention. No agent needs to supervise routine runs.

## The next recovery boundary

A local disk can recover a workstation after a disk failure. Losing the site could take the original and its local backup together. GE plans a second, independently encrypted Restic repository on Google Drive, accessed through rclone. The proposal is to seed it during a faster Internet window, then copy subsequent snapshots incrementally and resume interrupted transfers. Available quota, sustainable upload throughput and a restore from the cloud copy still need verification.

In roughly three to four weeks, GE intends to qualify an incoming Dell OptiPlex 3040 as the independent local and cloud backup server and as a continuously operating Tezos baker. The design keeps local backups on Ethernet and gives the machine direct Internet selection for baking and replication. Moving the existing repository and transferring scheduler ownership would preserve snapshot history and leave one coordinator in charge. Cloud transfers would need to respect the baker's operating requirements. Hardware qualification and separate implementation approval are still ahead. Today's accepted recovery set resides on local storage.
