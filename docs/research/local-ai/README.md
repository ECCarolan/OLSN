# Local AI research

This section collects beginner-friendly notes about running and evaluating AI models on local computers. ABS has an Ollama-based local setup with Open WebUI, OpenCode, and Forge. Victus has a smaller Ollama/Open WebUI/OpenCode environment with Forge sharing its limited GPU. The two model libraries intentionally differ to match their hardware and goals.

The systems in this project have different hardware, so results need context. A result from one model, configuration, or machine should not be treated as a general ranking. We will prefer small repeatable tests, state what was actually measured, and reuse verified results rather than rerun work without reason.

The first comparisons covered Skizzle, Mistral, Granite, DeepSeek, and several newer coding candidates. The small tests found meaningful differences between short-answer correctness, tool calls, speed, and memory use. They also exposed limitations: a model can start and answer ordinary prompts while failing to call tools, and a fast stream of internal reasoning is not a useful completed answer.

Only reviewed, generalized reports belong here. See the [development journal](../../../development/journal/2026-12-05-development-progress.md) for the first summarized results. Do not copy private paths, credentials, service configuration, raw operational logs, or machine security details into public reports.

- [December 15 local model baseline and file-tool validation](../../../development/journal/2026-12-15-from-answers-to-file-operations.md) covers the 24-model benchmark, the independent scoring review, and the next networked LAB test.

- [Beyond the Smoke Test: Knowledge, Tools and Compute](../../../development/journal/2026-12-15-beyond-the-smoke-test.md) compares the completed 200-question runs, the matched Skizzle and Aurum control, and the networked filesystem qualifications.
