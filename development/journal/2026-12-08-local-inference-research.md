# Two Paths for Local Inference Optimization

December 8, 2026

Ollama remains our working local inference baseline. We began investigating two separate approaches to making better use of existing hardware without replacing that baseline prematurely.

## Research priorities

Magnitude became the primary research path. Its [upstream repository](https://github.com/magnitudedev/magnitude), checked December 8, describes distributing models among GPU memory, RAM and SSD storage. We want to investigate how that approach behaves on our hardware, including whether NVMe storage can be used effectively. This is a research objective, not a measured result.

[KTransformers](https://github.com/kvcache-ai/ktransformers) remains a separate secondary research path, concerned with heterogeneous CPU/GPU inference and specialized CPU computation. Neither candidate has been installed or run by OLSN.

## Acquisition and dependency review

We acquired the official Linux Arch package for Magnitude and checked its published digest. The initial hardware and model-family review indicated that existing resources were sufficient for this acquisition step; no new model checkpoint was needed. This did not establish runtime compatibility or performance.

The project advisory page had no published security advisories at the time of the acquisition review, but our recorded version-specific dependency review identified known issues in runtime components. The absence of project-level advisories did not establish that the dependencies were safe. Installation was deferred pending acceptable resolution of those findings.

## Status

Magnitude is acquired but uninstalled and untested. KTransformers remains an independent research candidate. Ollama remains the operational baseline. No performance claims, installation authorization or security clearance follow from this preliminary review.

See [architecture and research status](../../docs/architecture/overview.md) and the [development record](../../CHANGELOG.md). This entry was added following the independent editorial review to document the two previously recorded December 8 milestones.
