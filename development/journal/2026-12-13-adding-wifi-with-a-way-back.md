# Adding Wi-Fi With a Way Back

December 12–13, 2026

We wanted an authorized wireless computer to use two things the lab already had: cellular Internet and shared storage. We used a USB Wi-Fi adapter already on hand. A native Linux driver let it act as an access point, meaning it could accept Wi-Fi connections from other devices. That gave us a way to extend the lab with the equipment we already had.

We kept a recovery path available before changing how the lab connected. A timed rollback gave us a way back to the previous working setup if we lost access or couldn't finish the checks. During the rollout, we learned that getting Wi-Fi to connect was only the first step. Opening a website and signing in to shared storage were separate checks, and both mattered before we could call the change ready.

The owner confirmed that an authorized wireless computer could use the lab's cellular Internet connection and authenticate to shared storage. We saved the working configuration promptly after acceptance and explicitly verified that the rollback timer had been canceled. Saving the settings and confirming the timer had stopped were both part of finishing the job.

Two checks remain open. We did not complete a test with the Ethernet switch disconnected, so we have no result for that failure scenario. We also did not configure Windows to prefer Wi-Fi for Internet access and use Ethernet second.
