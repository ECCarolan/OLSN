# The systems take shape

**December 5, 2026**

This entry fills in more of the development story from the production records and the owner's account. Hardware and operating-system details are included only when they explain a lesson. Some commissioning facts were owner-reported and have not all been rechecked on the running machines.

## Buying the second computer, then learning to configure it

The experiment began on an HP Victus laptop with an NVIDIA GPU offering 4GB of VRAM. A Black Friday deal added the ABS desktop, with an RTX 5060 and 8GB of VRAM. The owner later upgraded ABS to 128GB of RAM. That upgrade did not simply run at the memory kits' advertised speed: using both kits at 3200 MT/s caused memory initialization to fail. Setting the BIOS to 2666 MT/s in Gear 2 allowed the system to start normally. This is a useful reminder that buying faster parts does not guarantee that a particular combination will run at its advertised setting.

The project has involved running Windows and Omarchy, an Arch-based Linux distribution, on both computers. Victus already had a dual-boot arrangement. ABS was commissioned with a Windows Boot Manager entry and Omarchy installed in reserved disk space. The ABS Linux installer initially showed a black screen with the RTX 5060. Booting with `nomodeset` and manually mounting the installer media got the installation moving. The production record still marks post-install Windows boot verification on ABS as pending, so this journal does not claim that every boot path was confirmed.

## Building two local AI environments

Victus provided a working reference with local Ollama, Open WebUI, OpenCode, and Forge. Its 4GB GPU is shared between chat and image generation, so keeping the environment lightweight and running heavy workloads sequentially makes sense there. ABS adapted the general arrangement to its RTX 5060: Ollama, a desktop Open WebUI, OpenCode, and Forge. The two computers deliberately do not have identical model libraries. ABS has room for broader coding-model experiments; Victus keeps its smaller Qwen 3 4B default and existing Skizzle setup.

Some setup took longer than it needed to. During the ABS Forge installation, dependencies were downloaded again instead of first reusing all suitable Victus package files and caches. The owner called out the wasted effort. Some hardware-specific components did need an ABS-compatible build, but the records do not identify every repeated download well enough to calculate exactly how much could have been avoided. The lesson was to inspect reusable material and hardware differences before starting a large install.

The owner also caught a Skizzle/Open WebUI problem that a backend-only check would have missed. A short request exceeded the model's 8,192-token context limit. Raising the ABS context setting to 16,384 and rebuilding from existing local model layers fixed the issue. After the owner approved a test message, an actual signed-in Open WebUI conversation returned a response. The test mattered because a healthy Ollama endpoint alone had not proved that the full chat path worked.

## Small model tests, with small claims

We first compared Skizzle with already-installed Mistral 7B, Granite 3.3 8B, and DeepSeek R1 8B using three short prompts: a capital, arithmetic, and exact JSON.

| Model | Prompt checks | Mean generation | Median latency | Sampled GPU memory |
|---|---:|---:|---:|---:|
| Skizzle | 3/3 | 151.09 tok/s | 106.8 ms | 4,046 MiB |
| Mistral 7B | 3/3 | 74.01 tok/s | 146.1 ms | 6,627 MiB |
| Granite 3.3 8B | 3/3 | 31.43 tok/s | 288.6 ms | 6,684 MiB |
| DeepSeek R1 8B | 0/3 | 28.88 tok/s* | 1.82 s* | 6,818 MiB |

The first three produced all expected answers. DeepSeek produced no visible final answer within the short output limit, so it scored zero on that test. Its speed and latency include internal reasoning that did not become a visible answer. These results say how the models behaved on those prompts; they do not rank their general intelligence. The models' stored sampling defaults were not fully normalized, and the measurements were short, single-host samples.

Later, ABS compared Skizzle with Granite 4 Hybrid 7B, Granite 4.2 3B, LFM2.5-8B-A1B, and Gemma 4 E2B on three small coding-agent tasks and a single harmless read-only OpenCode tool test. Measurements below are one short run per model. Tool results are one smoke-test result, not a reliability rate. GPU memory is a sampled host-wide high-water value, not precise per-model memory attribution.

| ABS model | Task checks | Read-only tool smoke | Generation | Latency | Sampled GPU memory |
|---|---:|---:|---:|---:|---:|
| Skizzle | 1/3 | 1/1 | 111.0 tok/s | 1.38 s | 3,558 MiB |
| Granite 4 Hybrid 7B | 1/3 | 1/1 | 225.9 tok/s | 1.04 s | 4,999 MiB |
| Granite 4.2 3B | 2/3 | 1/1 | 144.8 tok/s | 2.19 s | 4,999 MiB |
| LFM2.5 8B-A1B | 0/3 complete answers | 1/1* | 247.3 tok/s* | 1.67 s* | 5,831 MiB |
| Gemma 4 E2B | 2/3 | 1/1 | 258.3 tok/s | 0.81 s | 5,831 MiB |

The LFM speed and latency describe unfinished outputs: it spent the small response budget on internal reasoning instead of completing the requested answer. A separate Qwen2.5-Coder 7B check found that basic inference worked, but a requested tool call came back as JSON-like text instead of a structured call that OpenCode could execute. We documented that limitation and stopped trying to repair Qwen. The default OpenCode model was left unchanged. The short tests do not settle which model is best for real work; they show why answer quality, tool use, speed, and memory all need checking.

The asterisk on LFM's tool result means its single read succeeded after one incorrect path attempt. Like the other 1/1 entries, it is one smoke test, not evidence of consistent reliability.

## Two computers, one network plan

The machines were connected so that they could use a private wired link for file transfers while keeping their own wireless Internet access. During a model-download experiment, Victus was assigned a download but its Internet traffic initially went through ABS. That meant the work was not truly split across independent subscriptions. Later route checks found each computer using its own wireless connection; the production records do not establish exactly when or by whom Victus's route changed. Partial download data was kept and used when the job moved. Throughput samples were not comparable enough to prove a percentage gain or time saved.

A separate ABS access-point change produced a stronger observed signal. It did not produce a fair before-and-after throughput measurement. That became the first WACO lesson: measure the outcome that matters, and don't turn signal bars into a speed claim.

## Keeping the work simple

Operational Simplicity and Compute Efficiency became a recurring expectation. In practice, that means checking the working reference before inventing a setup, reusing caches and existing model data, preserving download progress, running only the small test that answers the question, and stopping once the cause is established. We did not always follow that discipline at first. The duplicated Forge downloads and repeated or overly broad checks were reminders that more commands and more compute do not automatically mean better work.

This principle now guides WACO, distributed downloads, model evaluation, and the public documentation workflow. The useful outcome is not a perfect-looking report; it is a record that says what actually happened and lets the next beginner avoid our avoidable detours.
