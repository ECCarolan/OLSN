# OLSN Internet Performance: December 18, 2026

*Midday report, Pacific time*

Yesterday we needed backup Internet. Today we wanted to know what each connection could actually deliver. We compared three services, tested individual computers and then two together, and checked what happened when the desktop was left to recover its Wi-Fi connection on its own.

## Three services, two rounds

GE ran browser tests on the same laptop with the same Amsterdam server, then repeated the comparison about two hours later. These were short observations. The first TMOB figure shown came after adapter resets, and the tests took place at different times.

| Service | Earlier down / up (Mbps) | Later down / up (Mbps) | Monthly cost |
| --- | ---: | ---: | ---: |
| STig piGG (Straight Talk) | 6.04 / 9.02 | 5.83 / 7.82 | $65 |
| BudgetSuites community Wi-Fi | 24.30 / 24.20 | 6.11 / 3.16 | $30 |
| TMOB (Metro by T-Mobile) | 19.40 / 6.81 | 6.08 / 1.72 | About $60, owner estimate |

TMOB had the highest download we saw, **73.0 Mbps** on the laptop to Los Angeles, with **2.31 Mbps** upload. A second result to that server was **53.5 down and 1.87 up**, with much higher jitter. On the desktop, four Amsterdam downloads ranged from **14.0 to 55.5 Mbps**, while uploads ranged from **0.06 to 2.18 Mbps**. A separate Las Vegas laptop test reached **10.04 Mbps up**. These are different complete network paths, so the peaks show what happened in individual tests. They don't isolate carrier behavior or tell us why the rates changed.

ABS also ran the same bounded Cloudflare test used for the controlled STig runs. BudgetSuites returned **7.83 Mbps down, 2.85 Mbps up, and 12.35 ms mean latency**, with zero packet loss in 20 probes. That low latency was a genuine advantage in that snapshot, even though the service had suffered repeated outages.

GE plans to retain STig and TMOB as independent uplinks at an estimated **$125 per month**, with BudgetSuites available for emergency renewal. All three would total about **$155 per month**. No primary order has been set for the two retained services.

## What happens when machines share STig?

In the controlled tests, ACA bound each test to STig and verified actual egress. Each individual run used three short Cloudflare transfer pairs. The table shows median download and upload throughput, and mean ping latency.

| Machine | First order down / up (Mbps) | Mean latency (ms) | Reverse order down / up (Mbps) | Mean latency (ms) |
| --- | ---: | ---: | ---: | ---: |
| Server, 1st then 3rd | 30.91 / 8.31 | 29.38 | 36.92 / 6.48 | 29.20 |
| Victus, 2nd both times | 24.11 / 8.58 | 30.76 | 26.10 / 5.30 | 34.92 |
| ABS, 3rd then 1st | 17.18 / 6.36 | 39.47 | 29.90 / 6.46 | 32.11 |

The server led on download in both orders. ABS gained more than 12 Mbps when moved to first, but Victus improved without moving and the server improved when moved last. Test order alone can't explain the results.

| Synchronized run | Download (Mbps) | Upload (Mbps) | Mean latency (ms) |
| --- | ---: | ---: | ---: |
| Victus | 15.74 (2 of 3 completed) | 5.92 | 34.43 |
| ABS | 3.67 (1 of 3 completed) | 6.44 | 34.75 |
| Combined | 7.33 (1 common completed pair) | 11.76 (3 common completed pairs) | — |

We excluded an initial attempt in which only one machine started. On the synchronized run, two download pairs hit the time limit. The combined rates use bytes transferred over each shared elapsed window. The download result is one completed pair, so it isn't a dependable estimate of total shared capacity.

## The failures count

From December 15 through the midday cutoff on December 18, the randomized twice-daily CONT-STIG journal recorded **four completed throughput tests and three failed throughput tests out of seven executed slots, a 42.9% failure rate**. In every failed slot, zero of three transfer pairs were valid, even though latency probes returned with zero packet loss. The evidence shows failed HTTPS throughput tests. It doesn't establish a complete Internet outage or its cause.

Across the four completed slots, downloads ranged from **5.20 to 7.74 Mbps**, with a **5.80 Mbps median**. Uploads ranged from **5.65 to 9.81 Mbps**, with a **6.31 Mbps median**. Those statistics cover completed transfers only. **The 14:46 Pacific slot was still pending at the midday cutoff.** We left it out of both the success and failure counts.

## What recovered, and what still needs work

The Windows desktop automatically fell back to STig in the morning. Its scheduled recovery task later tried BudgetSuites, verified Internet access, and returned to Wi-Fi at about **10:59 a.m. Pacific**. GE checked the active route and Wi-Fi status. That is one verified automatic return during a real disruption. We still haven't verified every recovery or rollback scenario.

TMOB worked independently over Wi-Fi on the Windows clients, with IPv4 and IPv6 observed in different tests. Wired integration is pending. Our earlier attempt let the gateway influence routing on the shared network, so we need to verify isolation and a usable rollback before another wired connection.

STig kept OLSN online during outages, but its failed throughput tests are part of the record. TMOB supplied the fastest observed download, while BudgetSuites delivered some strong uploads and low latency. A peak speed, a successful failover, and a completed scheduled measurement tell us different things.
