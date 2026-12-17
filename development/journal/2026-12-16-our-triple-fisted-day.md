# Our Triple-Fisted Day... A Win-Win at the End

December 16, 2026

One stubborn download turned into three projects. We worked on keeping a workstation online, getting a large model home and giving an old Android phone secure access to our shared files. By the end of the evening, two of those projects had crossed the finish line.

## Network resilience and the STig piGG

Overnight, ABS lost its Wi-Fi connection. Wi-Fi came back within minutes, but the big download did not. Its worker had been tied to Wi-Fi, the transfer stalled, and the retry window expired. The partial file survived. There was no supervisor to start the worker again, so ACA resumed it from the saved offset in the morning. The records cannot establish whether other ABS traffic switched to cellular during that first outage.

GE calls the cellular side of the story the **STig piGG**. STig, the Straight Talk Internet Gateway, gave the project a second way out to the Internet. Victus used it for its share of the model download, and later ACA observed the ABS transfer making progress through the same gateway. The cellular path was slower than the recovered Wi-Fi in the owner's spot checks, but it kept useful work moving when the preferred connection was unavailable. A quick speed test and a long transfer from a model host measure different things.

We taught ABS to check whether a real HTTPS request could get through, even if Wi-Fi still looked connected. The monitor can select the verified cellular path, wait for Wi-Fi to demonstrate stable recovery and avoid bouncing between weak connections. It records outages and can notify the desktop when the primary path fails, cellular takes over, both paths are down or the primary returns. A separate download supervisor checks for an exited worker and restarts the existing transfer from saved data.

Controlled testing covered route selection and return in an isolated environment, and a deliberately interrupted local transfer resumed at its saved byte offset and passed its checksum. The desktop notification service accepted a test notification. During the actual acquisition, general HTTPS over cellular worked while the downloader still reported DNS failures. ACA verified that the live model transfer eventually made sustained progress over cellular. That proves the download recovered over the backup path. A live end-to-end acceptance test still needs to show that failover, downloader resumption, all desktop notices and stable return to Wi-Fi happen automatically as one sequence.

## The Great Qwen4 Acquisition

ABS and Victus split the work across two Internet connections. ABS took the larger model shard and the vision projector. Victus took the smaller shard and the DFlash2 draft. When a transfer stalled, the downloader kept the partial file so it could continue without downloading the same bytes again. Victus's completed files traveled to ABS over local Ethernet, and ACA checked the final copies there.

At **10:58 p.m. Pacific**, ACA confirmed that **all four files, totaling 63.98 GB**, had arrived and passed SHA-256 verification against the published values. From the beginning of acquisition through delivery, the effort took about 22 hours and 37 minutes. Splitting the workload let both connections contribute. It also exposed how much time a stopped worker can cost when nobody notices that it has exited.

Qwen4-35B-A3B Q8 is now acquired and verified. Installing Magnitude, loading the model and getting it to answer a prompt are separate objectives.

## A Little Phone on a Big Network

GE wanted a Samsung Galaxy A10e to browse and write to our centralized storage. We initially chose Material Files, but found an open issue involving servers that require SMB3 encryption. AHAB suggested Total Commander, which added a detour. ACA identified SambaLite as the compatible option and GE approved the switch. [Material Files encryption issue](https://github.com/zhanghai/MaterialFiles/issues/486)

ACA guided GE through the phone form before the server account was ready. Then a server-side verification command ran from a directory the new account couldn't access. It triggered a rollback, and the enrollment script printed a success message anyway. GE supplied the actual terminal output. ACA corrected the working directory and failure handling, had GE create the password again at the native prompt, and independently verified the account and permissions before asking for another phone test.

GE confirmed that SambaLite worked completely. The Galaxy gained full read/write access to its authorized share, with encryption still required and existing users' permissions preserved. We also considered whether the Galaxy could use that access to play music from our Apple Lossless collection. File access and audio playback are separate tests. Playback on the phone remains unverified.

## A Win-Win at the End

We finished with a verified 63.98 GB model acquisition and secure, working Android access to our shared storage. The resilience work contributed to the first win and still has a live acceptance test ahead of it. The phone test also gave us a concrete correction to our own procedure: check the server account before sending the owner through a phone form, and make the success message depend on the verification that actually matters.
