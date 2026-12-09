# From two computers to a public development project

**December 5, 2026**

This is a beginner's account of how the project grew. The owner remembers the early hardware decisions and day-to-day experiences; the later milestones are drawn from the development conversations and records. Where we do not have a reliable date or measurement, we say so.

## The experiment starts

The HP Victus was the first AI computer in the story, with 4GB of NVIDIA VRAM. A Black Friday purchase added the ABS desktop, with 8GB of NVIDIA VRAM. The owner later expanded ABS memory to 128GB at a price they now describe as exorbitant. The machines were meant to help explore local AI and learn how two computers could work together.

The first surviving note was wonderfully modest: “The microphone is on.” That test transmission is preserved as it was written. At the time, nobody had a polished product plan. We were trying things and learning what the machines could do.

## Two machines mean more than one installation

As ABS was developed alongside Victus, copying a working setup turned out to be less straightforward than expected. A startup experiment on ABS failed to bring up the browser. The useful discovery was to inspect how Victus actually restored its desktop and adapt that established approach, rather than keep layering on new startup mechanisms. The lesson was simple: look for a working example before inventing a solution.

The same lesson appeared in the AI setup. Some downloads were started again on ABS even though files and package caches on Victus might have been reusable. That wasted time and bandwidth. Later, a model download assigned to Victus was found to be using ABS's Internet route, so the machines were not yet downloading independently as intended. Later route checks found each computer using its own Internet connection; the records do not establish when or by whom the routing changed. We learned that having two Wi-Fi connections does not by itself prove that each computer is using its own Internet subscription. Partial download progress and private-network transfers mattered too. We did not have comparable measurements that could prove a precise overall speed improvement.

## Small problems, real troubleshooting

Not every useful discovery came from AI software. The owner connected external speakers to ABS and initially heard nothing. We tried sounds and settings, but some early checks were misleading: a software playback indicator did not prove that sound was reaching the speakers. The owner eventually heard the test beep, then moved the connection away from the front headphone jack as intended. The episode was a reminder to verify the whole path to the real device and to listen to the person using it.

## Making room for media

The owner introduced WORMedia as a general media area, separate from AI storage, and designed a folder structure that would work for both Windows and Omarchy. A music collection on an older external drive was inventoried before copying. The catalog needed album-level organization and a way to review uncertain artist groupings. Frank Zappa material required particular care: include at least one copy of each desired work without creating duplicates. That work reinforced a useful rule for us: understand the collection and preserve originals before moving files.

## Ideas become named concepts

As the two-machine setup grew, the owner proposed AARS-RAG as a shared reference architecture for different AI agents and models. We first used the wrong expansion for “AARS.” The owner corrected it to **Agent-Agnostic Reference System for Retrieval-Augmented Generation**. The name correction was small, but it mattered: the documentation should preserve the owner's intended meaning. AARS-RAG remains a development-stage architecture, not installed retrieval software.

Two operational ideas also came from actual work. **WACO**, or Wireless Adaptive Connection Optimization, grew from comparing access points and moving ABS to one with a stronger observed signal. The signal improved, but our throughput samples were not comparable enough to claim that the change caused a measured speed gain. **The Distributed Download Rule** grew from the download-routing experience: use independent connections when available, preserve resumable data, and transfer completed files over the private connection. These are operating ideas under development, not automated services.

## Bringing the project to GitHub

The owner wanted a separate, private development repository that could eventually become the public record of OLSN. The original GitHub token had been exposed and was revoked. A replacement was generated and stored securely on ABS.

The setup was more confusing than it should have been. GitHub's permission screens were difficult to navigate, and Ahab's instructions did not consistently distinguish Ahab's GitHub integration from ACA's local Git setup. The owner had to correct the direction and ask for the secure credential prompt to be opened again after it was reset. Those were instructional mistakes, not user mistakes, and they slowed the process down.

Ahab's GitHub integration and ACA's local Git implementation are separate paths. Ahab used the integration to access the repository. ACA used Git in the local development checkout on ABS and the securely stored replacement credential. ACA successfully read Ahab's first test transmission and confirmed that GitHub accepted a push dry-run. The dry-run changed no remote refs; only the existing `main` branch was present afterward.

The owner then authorized the initial public release. This repository now holds the learning story and generalized project concepts, while private operational records and production Git history remain separate. The next part of the story should be just as honest as the first: write down what happened, including the awkward bits, and let other beginners learn with us.
