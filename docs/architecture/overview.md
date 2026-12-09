# OLSN architecture concepts

OLSN is a small, evolving project about coordinating people, AI collaborators, computers, and shared reference material. These pages describe ideas developed through practical work. They are not a finished architecture or a claim that all proposed behavior has been implemented.

## Concepts

- [AARS-RAG](aars-rag/overview.md) — a proposed, agent- and model-independent reference structure.
- [WACO](waco.md) — a low-overhead method for choosing among already-authorized wireless access points.
- [Distributed Download Rule](distributed-download-rule.md) — a way to divide downloads across independent connections and preserve progress.
- [External agency and internal security](../../development/journal/2026-12-08-external-agency-without-internal-access.md) — coordination across independent AI platforms through deliberate document sharing, without access to the private local network.

## Inference Optimization Research

Our existing Ollama setup remains the operational baseline. We are exploring two separate ways to make larger local language models practical on hardware with much more system memory than GPU memory. These are research directions, not installed products or finished solutions.

1. **Magnitude — primary research priority:** [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude). The upstream README, checked December 8, 2026, describes distributing models across GPU memory, RAM and SSD storage. OLSN wants to investigate effective use of existing memory and NVMe storage; behavior and performance on our hardware have not been tested. Ahab's preliminary credibility and community review found the project suitable for continued research. That is an initial screen, not a security audit or installation approval. A release-specific dependency vulnerability check is required before implementation.
2. **KTransformers — secondary research priority:** [kvcache-ai/ktransformers](https://github.com/kvcache-ai/ktransformers). This is a distinct path to investigate: heterogeneous CPU/GPU inference and specialized CPU computation that can make effective use of system RAM.

### First Magnitude acquisition review — 2026-12-08

The official Linux release was available as a native Arch package. We acquired the package for research and checked its published digest; it remains uninstalled. The hardware requirements look compatible with the Linux NVIDIA system we are evaluating, and we found existing local models from families Magnitude lists as supported, so no model checkpoint download was needed for this first step.

The project repository has no published security advisories, but a version-matched dependency check found known issues in pinned runtime components, including Electron and an HTTP library. That distinction mattered: a clean project-level advisory page did not mean every dependency was clear. We recorded installation as deferred until those dependency findings receive an acceptable resolution. Ollama remains the working baseline, and the separate KTransformers research path remains open.

See the [December 8 inference research journal](../../development/journal/2026-12-08-local-inference-research.md) for the research decisions and acquisition review.

Both paths remain open and independently identifiable. We have not installed or run either one, and neither has been ruled out. The point of the work is to learn what can make use of existing memory capacity without replacing the working Ollama baseline prematurely.

## Current status

These concepts are documented and being explored. This repository does not contain the private production configuration, and it does not provide a ready-to-install implementation. We will update status as experiments provide evidence. A successful test on ABS or Victus is evidence about that setup, not proof that the same result will work everywhere.
