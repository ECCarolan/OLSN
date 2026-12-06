# Distributed Download Rule

When more than one computer has an independent Internet connection, downloads can be assigned across them to reduce the time spent waiting. Before relying on that independence, check which connection actually carries the traffic. Preserve partial downloads when moving work, avoid duplicate pulls, and use a private local link to transfer completed files when available.

This idea came from a real model-download effort. Work was split between ABS and Victus, but an early route check showed that Victus traffic was still using ABS's Internet connection. The assignment looked distributed, but the network path was not. Later route checks showed each computer using its own wireless connection while keeping the private Ethernet link for transfers. Existing partial data was retained during reassignment. The records do not establish exactly when or by whom the route changed.

The experience established the routing condition, but our samples did not provide a fair before-and-after measurement of total throughput or time saved. We should not claim a quantified speedup. This rule is a developing operating practice; no new scheduler or automation is included here.
