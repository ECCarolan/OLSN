# A Server Can Be Up While Its Desktop Is Locked

December 12, 2026

We had already shared our Debian server's desktop from two workstations. The next question was whether we could still reach it after rebooting with the monitor unplugged.

We split the check in two. First we checked whether the server was doing its job. The private connection came back, secure shell worked, the network services answered, and the cellular connection carried a short web request. Then we checked the desktop itself. Xfce started, both viewers could sign in, and the server received input from both workstations.

Earlier in the day, a desktop that looked frozen had sent us looking at the wrong things. The server still answered, and the browser was running. The idle screen lock had put the sign-in screen on a different display from the one the viewers shared. A local sign-in brought back the same desktop and the same open applications. We also learned that installing a new command-line tool and seeing the new version in an already-running session are separate checks.

The controlled reboot passed both tests. We still have to find a way to unlock remotely while keeping the physical console protected. We also haven't tested what happens when electrical power goes out and comes back. Next time we report that a headless machine is “up,” we know to say which part we checked.
