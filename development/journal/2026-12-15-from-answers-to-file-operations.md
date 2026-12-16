# From Answers to File Operations

December 15, 2026

We reconciled the local model library on ABS and tested all 24 registered Ollama tags. Every installation loaded and produced output. We then asked how often the answers were correct and whether a model could actually carry out a file operation.

## Three questions, two scoring approaches

Each model received the same questions in separate requests. What is the capital of Australia? What is 17 multiplied by 24? In Linux, what is the difference between a symbolic link and a hard link? We tested one model at a time and unloaded it before moving to the next.

The first run capped each answer at 160 tokens. Every Linux answer hit that cap. We kept the original results and reran all three prompts across all 24 tags with the output cap removed. In the corrected run, all 72 responses stopped normally.

ACA scored each answer as correct or incorrect. AHAB independently reviewed the 72 answers in the benchmark report and used a separate diagnostic scale. **C** means correct, **P** means the answer recognized the core idea but included a material error or contradiction, and **F** means it was incorrect, declined the question or missed the distinction.

| Question | ACA correct | AHAB C / P / F |
| --- | ---: | ---: |
| Capital of Australia | 19/24 | 19 / 4 / 1 |
| Multiplication | 22/24 | 22 / 0 / 2 |
| Linux links | 8/24 | 6 / 14 / 4 |

ACA recorded six perfect scores. AHAB recorded five models with three C ratings. The assessments remain separate. Skizzle illustrates the difference. It correctly explained that a symlink points to a path and that a hard link is another name for the same underlying file. It then recommended a symlink for a backup that would survive moving the original. ACA gave that answer no point, and AHAB marked it partial.

## Five candidates for further evaluation

These are the five models with three C ratings in AHAB’s review. The figures are from the corrected run on ABS’s RTX 5060. Load time is the first request’s Ollama-reported load duration. Tokens per second cover generation across the three prompts and exclude load time. VRAM peaks include background usage, and RAM increases are system-wide measurements.

| Model | Load (s) | Generation (tokens/s) | Peak VRAM (MiB) | RAM increase (MiB) |
| --- | ---: | ---: | ---: | ---: |
| Gemma 4 E2B | 3.24 | 257.95 | 3,747 | 799 |
| Phi-4 Mini | 1.67 | 138.41 | 3,449 | 423 |
| Qwen2.5 Coder 7B | 1.72 | 83.40 | 5,171 | 253 |
| Qwen3 8B | 1.76 | 76.07 | 5,885 | 404 |
| Granite 3.3 8B | 1.47 | 75.16 | 5,897 | 371 |

This is a shortlist from three questions. Qwen2.5 Coder 7B, for example, already had a documented problem producing a structured tool call in an earlier trial.

## Skizzle actually wrote a file

We gave Skizzle a fresh random input in a disposable directory. The prompt gave it the input and output filenames without revealing the contents. OpenCode’s event log showed a completed read followed by a completed write. The verifier checked that the new file matched the input byte for byte, including its final newline. Skizzle passed twice with different inputs. The verifier also rejected a missing read, reversed tool order, a shell operation substituted for the write, and altered output.

We also established a dedicated LAB repository for shared work, outputs, tests and research. Three machines each created, read back and removed a temporary file in each of its four working directories. All 12 host checks passed. The Skizzle runs exercised local tools, and the repository checks exercised host access.

## Next challenge

Now we want a repeatable test that puts those two pieces together. One model should read a file through its tools, write a result to an approved area of the networked LAB, and exchange it with another authorized participant. The test should verify the observed tool calls, compare the bytes across machines, and record failures clearly. The longer-term goal is to find reliable local Linux agents that can do this independently within OLSN’s operating rules.
