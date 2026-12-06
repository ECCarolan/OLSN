# A practical local-model evaluation method

Our goal is to learn whether a model is useful for ordinary work on the hardware we have, not to produce a laboratory benchmark.

For a small comparison, use the same short prompts and request limits for each model. Include a practical system-administration question, a configuration troubleshooting task, and a bounded code-writing or correction task. If tool use matters, test an actual harmless tool call rather than inferring capability from a backend connection. Run one model at a time under comparable conditions.

Record the model and quantization when known, answer quality against a simple expected outcome, whether tool execution worked, generation speed, response latency, and GPU memory use if available. Say when a value is unavailable or not comparable. Keep the prompts and conditions stable if the result is meant to be repeated.

This is an evolving beginner's method. It does not yet define a validated scoring system, statistical confidence, or a universal measure of answer quality.
