# One Gateway, Two Paths: What Concurrent Traffic Reveals

*December 20, 2026*

We finished the first phase of centralizing OLSN's IPv4 Internet access. Our Linux infrastructure server now prefers the Metro by T-Mobile gateway (TMOB), with the Straight Talk tether (STig) retained as its secondary uplink. We verified Internet access on all four Linux machines. One workstation kept its own Wi-Fi path for administering the server even if the shared route stopped working.

We verified each uplink separately before making it available through the server. During the change, a timed rollback gave us a way to restore the previous settings if the checks failed. Once the new routes and existing services passed, we canceled the rollback and verified that it was inactive. We also checked the recovery documentation from a separate workstation, where it would remain available if the gateway went offline.

## One machine at a time

We tested four systems individually and then together. Each ran the same short downloads and uploads against the same provider endpoint with the same timeout. The tests verified which carrier actually carried the traffic. The provider served the two carriers from different regional edges, so the results include that real-world path difference.

| Individual test | TMOB down / up | STig down / up |
|---|---:|---:|
| Gateway server | 10.89 / 1.79 Mbps | 16.17 / 7.88 Mbps |
| Victus | 12.33 / 2.56 Mbps | 40.14 / 9.63 Mbps |
| ABS | 7.51 / 2.63 Mbps | 31.74 / 5.54 Mbps |
| Mobile Linux workstation | 8.00 / 3.09 Mbps | 16.99 / 8.56 Mbps |

STig was faster in both directions in all four individual comparisons. These are short samples, and the direct Wi-Fi path used by ABS in the TMOB round differed from its wired path through the server in the STig round.

## Four machines at once

Then we gave all four machines a common download start time and a common upload start time. TMOB completed all four downloads. All four STig downloads timed out before receiving the full payload, even though each received an HTTP success header. Together they received about 5.52 MB of the requested 8 MB. A response header tells us a transfer started. The byte count tells us whether it finished.

The upload result went the other way. All four uploads completed on both carriers. The sum of the individual concurrent upload readings was **18.57 Mbps on STig** and **4.06 Mbps on TMOB**. These are sums of short transfer readings with different completion times. They do not measure sustained link capacity.

The results show complementary strengths. STig handled these individual transfers and concurrent uploads better. TMOB completed the concurrent downloads under the same time limit. One round cannot establish what either carrier will do at a different hour or across longer transfers.

## Measuring before deciding

We extended our existing monitoring to test both carriers independently during the same two randomly scheduled windows each day, at least four hours apart. Each carrier has its own result, including missed or incomplete transfers, throughput, latency, jitter and loss. The comparative journal keeps the earlier STig-only history available, and the monitor makes no gateway changes. The manual acceptance run passed. The first automatic paired run was still pending at closeout.

Hardware continuity also became an immediate priority. We inspected the running server, checked its memory configuration, and researched a supported upgrade. The next question is how we would keep essential services available if the server failed. A second machine is a candidate and still needs qualification. We left the running system in service.

The decision about which carrier should be primary now has a better basis for review. The next step is to accumulate paired measurements and compare completion rates alongside speeds, including periods when several machines need the connection at once.
