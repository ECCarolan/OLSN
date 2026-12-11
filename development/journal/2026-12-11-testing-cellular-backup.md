# Testing an Internet Backup

December 11, 2026

When our regular connection failed earlier in the project, a second computer helped us recover. That experience left us with a practical question. Could we give the lab a backup Internet path and prove it worked without interrupting the path we already relied on?

We repurposed an older desktop as a Debian gateway for a cellular backup connection. We verified the installer’s signed checksum and checked the USB after writing it. The gateway and the mobile connection remain separate projects. The mobile connection can also be tested on its own.

For the live trial, we sent a DNS query and an HTTPS request through the gateway using a temporary route for one test destination. HTTPS showed a different public Internet exit, DNS returned an answer, and private communication between workstations still worked during the test. We removed the route afterward and confirmed the normal Internet route was unchanged.

## What we measured

| Metric | Usual Internet connection | Cellular backup |
| --- | ---: | ---: |
| Download | 7.06 Mbps | 25.02 Mbps |
| Upload | 3.61 Mbps | 5.33 Mbps |
| Latency | 13.17 ms | 42.92 ms |
| Jitter | 15.05 ms | 12.02 ms |
| Packet loss | 5% | 0% |

Each connection was sampled with three 2 MB downloads, three 0.5 MB uploads and 20 pings. Cellular download samples ranged from 5.96 to 34.02 Mbps. The connections reached different test server locations. The sample shows that the cellular link could carry useful traffic, with more delay in this run. It gives us no sustained speed estimate.

We verified a recovery option in a live test. Permanent workstation failover and behavior after reboot still need separate verification.
