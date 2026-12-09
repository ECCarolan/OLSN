# Office Lab Studio Network (OLSN)

*A human experiment in artificial intelligence.*

## Dramatis Personae

**The GOD EMPEROR**

The human. The owner. The financial backer. A beginner with grand ambitions and questionable purchasing discipline.

**Ahab**

ChatGPT. Researcher, architectural consultant and planner. Occasionally brilliant, occasionally infuriating.

**ACA (ABS Codex Ahab)**

The Codex agent residing on the ABS desktop. Responsible for technical implementation and network development.

**VCA (Victus Codex Ahab)**

The Codex agent residing on the HP Victus laptop. Responsible for technical operations, independent verification and supporting ACA.

The three AI roles above are the core OLSN team. External collaborators include Claude (Goose), who uses CLAU for business work and GOOS for personal and publishing work, and Krabos (Grok). Their participation is through selected shared information, not internal system access. See [External Agency Without Internal Access](development/journal/2026-12-08-external-agency-without-internal-access.md).

## The Setting

Two computers. One human. Three core OLSN AI collaborators, with independent external collaborators.

An HP Victus laptop with 4GB of NVIDIA VRAM started the experiment. A Black Friday deal brought an ABS desktop with 8GB of NVIDIA VRAM into the picture. The owner subsequently paid exorbitant prices to maximize the ABS system's RAM at 128GB, because the owner is an idiot.

And so begins the story of the Office Lab Studio Network.

An ongoing development project by a beginner, working with artificial intelligence, for the benefit of other beginners.

## What this project is

OLSN is a record of learning by doing. It shares the actual development journey: experiments that worked, mistakes that cost time, discoveries, corrections, and the occasional victory. We are beginners. This repository is not a finished product, a claim of expertise, or a set of instructions guaranteed to work on someone else's machines.

The project explores shared reference architecture for AI agents, adaptive wireless choices, distributed downloads, local AI, and reusable software. The ideas are evolving. Each page should say what was tried, what happened, what is known, and what remains uncertain.

## Project map

- [Development journal](development/journal/README.md) — chronological notes from the first experiments onward.
- [How we document development](docs/development-workflow.md) — the operating routine for keeping this public learning record current.
- [Inaugural test transmission](development/2026-12-05-test.md) — the original first entry, kept intact.
- [Architecture](docs/architecture/overview.md) — project concepts and their current status.
- [Local AI research](docs/research/local-ai/README.md) — methods and reviewed, generalized findings.
- [WORMedia](WORMedia/README.md) — the history and reusable Linux knowledge growing from our media repository.
- [Reusable software](software/README.md) — a place for code intended to help other beginners.
- [Contributing](CONTRIBUTING.md) and [security and privacy](SECURITY.md).

## Current concepts

- **AARS-RAG** — Agent-Agnostic Reference System for Retrieval-Augmented Generation. A proposed way to organize shared reference material so different agents and models can use it.
- **WACO** — Wireless Adaptive Connection Optimization. A low-overhead approach to choosing among authorized access points using connection quality and observed work, not signal strength alone.
- **Distributed Download Rule** — a practical approach to assigning downloads across machines with independent Internet access, preserving partial progress, and transferring completed data over a private link.

All three are development-stage concepts. The repository documents our experience with them; it does not claim that a general-purpose implementation is complete.

## Public development record

This repository is licensed under [CC0 1.0 Universal](LICENSE). It is a curated development record, not a mirror of the private operational documentation. Machine-specific security details, credentials, private transcripts, and production Git history do not belong here. See [SECURITY.md](SECURITY.md) before proposing material drawn from real systems.

The repository is public by the owner's authorization. ACA may publish routine development updates directly under the current standing directive. Ahab reviews published changes and commits corrections when needed. This does not make private operational records suitable for publication; the security boundary still applies.
