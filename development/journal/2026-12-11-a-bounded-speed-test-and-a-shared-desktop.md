# A Bounded Speed Test and a Shared Desktop

December 11, 2026

After the Night Shift reboots, we moved the phone that supplies our cellular backup to a rear USB port. While the cable was out, the server switched to its other internet connection. When the phone came back, cellular became the preferred connection again. That answered the recovery question. It left the performance question open.

The first readings after the move seemed to tell a clear story. Upload went up and download went down. More readings from the same port moved around again. We set up a one-day run with one small sample every two hours and a fixed end. The tests use an ordinary system timer, and the report records a skipped slot if the cellular connection is unavailable. The first installation check also exposed a mistake in the reporting code. It wrote packet loss but left out latency and jitter, so we fixed the formatter before the scheduled run began.

We also wanted to work on the server’s existing desktop from either workstation. We used TigerVNC to share the live Xfce desktop. The first configuration crashed when a viewer connected. Once we narrowed the problem and corrected the setup, both workstations could see and control the same desktop. Another surprise came when a viewer resized the physical screen. We restored its original resolution and turned off that feature.

We left the monitor connected. Operating without a monitor, starting the sharing service at a fresh login, and sharing in the reverse direction still need their own checks. Phone integration is a separate project for a later session.
