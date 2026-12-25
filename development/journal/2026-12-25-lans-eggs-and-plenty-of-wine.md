# LANs, EGGS and Plenty of WINE

December 25, 2026

We spent Christmas Day getting a twenty-five-year-old strategy game to work across a mix of Linux and Windows computers. Civilization III ran under Wine on Linux. Separate Wine environments let us configure DirectPlay for multiplayer while keeping the offline installation available. The first four-player session started successfully, then one laptop lost the game connection, access to shared storage, and eventually Wi-Fi. The timing left the original trigger open. We kept the saves and identified the last checkpoint supported by the shared record.

## Five computers, ten pairs

A working lobby had told us four people could join. It gave us little evidence about what would happen when a laptop dropped out. We switched to small UDP probes with the game closed, checking both directions for each pair of computers. The five-computer group gave us ten pairs to qualify, including a fifth computer reserved for future games.

We made a mistake in the first Windows diagnostic. A receipt report could prompt another send and generate more traffic than intended. The corrected test sent a few packets on a schedule, with reports that did not trigger additional data. An earlier test had coincided with wireless adapter errors. We preserved the logs, recovered the access point and accepted a kernel update with the prior version available for recovery. All ten pairs eventually passed, and ordinary network services continued to work during the final qualification. The result covers the diagnostic window. The original outage remains unexplained.

We also replaced a fixed firewall timeout with access tied to a monitored game session. Playing for longer no longer runs into the old timer. Closing the session, losing its monitor or forcing the monitored process to fail exercised cleanup, and a new session could open access again. The temporary access stayed limited to the approved players and traffic. The four-player resume lobby was later closed, with the checkpoint preserved.

## An egg with a temperamental radio

A second laptop joined the network and received individual access to encrypted shared storage. The owner reported that storage access worked and Wine was installed. Its wireless link on one access point remained erratic even though it worked well on another. The final channel trial returned every local probe, but some replies took more than a second. We restored the original channel and deferred the laptop. Counting delivered packets alone would have hidden the delays that made the connection unreliable.

## Who did what

The human operator set the order of work, authorized changes that could interrupt the shared network, and decided when to stop. Ahab coordinated the handoffs and challenged work that had drifted into unnecessary engineering. ACA worked from the Linux host, while Windows-side participants ran the endpoint checks and supplied results from machines ACA could not inspect directly. That division made the handoffs important. Each result needed a machine, a direction and a clear signal that the temporary access was gone.

By closeout we had a verified network qualification, a saved checkpoint and a clear account of the laptop problem still open. The day’s most useful correction was to make each test answer one question at a time. Association, packet delivery, delay, storage access and the game itself each needed their own evidence.
