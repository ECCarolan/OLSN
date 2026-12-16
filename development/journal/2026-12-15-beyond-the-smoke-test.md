# Beyond the Smoke Test: Knowledge, Tools and Compute

December 15, 2026

In [From Answers to File Operations](2026-12-15-from-answers-to-file-operations.md), we asked three questions and watched Skizzle copy a file through its tools. That left us with a question a beginner can easily overlook. If a model knows the answer, will it complete the task correctly, and what will it cost in time and memory?

## Five questions across the library

We gave all 24 installed models the same five prompts in fresh contexts. The prompts covered geography, multiplication, Linux permissions, a short logic problem, and returning a bare JSON object. Six models scored 5/5, ten scored 4/5, and eight scored below 4/5. One Linux permissions response timed out.

Nine of the ten models that scored 4/5 missed only the JSON item. Several produced the right object inside a Markdown code block. A person can read that output easily, but a program expecting a bare JSON object can reject it. That small difference matters when a model is part of a larger workflow.

## Two fixed sets, six completed results

We used all 100 items in [TinyMMLU](https://huggingface.co/datasets/tinyBenchmarks/tinyMMLU) and froze a separate 100-item sample from the [MMLU-Pro test split](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro) across all 14 disciplines. We checked for overlap with TinyMMLU and used the same questions and prompts for every model within each suite.

Strict scoring required the requested answer format. Content scoring also credited clear choices in the alternate formats allowed by each suite’s scoring rule. Unscorable items stayed in the denominator. The combined score gives each question equal weight. TinyMMLU figures are raw sample accuracy. The MMLU-Pro figures are for our stratified sample.

| Model | TinyMMLU strict / content | MMLU-Pro strict / content | Combined strict / content | Total time | Peak VRAM |
| --- | ---: | ---: | ---: | ---: | ---: |
| Standard Qwen3.5 4B | 68% / 68% | 40% / 60% | 54% / 64% | 213.08 s | 4,580 MiB |
| Aurum 4B | 69% / 69% | 55% / 57% | 62% / 63% | 134.93 s | 3,767 MiB |
| Bonsai 2 9B | 64% / 64% | 61% / 61% | 62.5% / 62.5% | 483.66 s | 4,417 MiB |
| Skizzle | 66% / 66% | 52% / 56% | 59% / 61% | 124.49 s | 3,770 MiB |
| Qwoan (Qwen3 8B) | 67% / 71% | 45% / 51% | 56% / 61% | 130.31 s | 6,728 MiB |
| Granite 4 Hybrid 7B | 57% / 57% | 19% / 34% | 38% / 45.5% | 310.64 s | 5,119 MiB |

Standard Qwen3.5 led on combined content. Bonsai led on strict scoring and took the longest. Granite finished both suites, with two MMLU-Pro requests reaching the time limit. Peak VRAM is the highest whole-GPU reading across the two runs. Different response lengths, caching and background activity can affect timing and memory. These are single runs on fixed samples.

Qwen3 4B generated long responses under the same settings, even though the prompt called for a choice. The owner stopped its run after 18 retained TinyMMLU responses. It did not start MMLU-Pro and is outside the combined table. Its filesystem qualification below came from a separate test.

## What makes Skizzle, and what makes Bonsai

Skizzle is our configured assistant built on [Aurum 4B](https://huggingface.co/2Beyes/Aurum-4B-Uncensored), a derivative of [Qwen3.5 4B](https://huggingface.co/Qwen/Qwen3.5-4B). We verified that Skizzle and the installed Aurum shared identical weights and chat templates. Stock Qwen3.5 4B had different weights and a different template, so it could not serve as a control for the system instructions alone.

For the controlled comparison, we used the same effective settings and removed the custom instructions by running Aurum directly. We also checked that the earlier Skizzle prompts included those instructions. On the 200 questions, Aurum got 126 content answers right and Skizzle got 122. The reported prompt-token total was about 97,000 for Aurum and 329,000 for Skizzle. The persona added substantial prompt overhead and produced no accuracy gain in this sample. Its value in other tasks remains an open question.

[PrismML’s Bonsai 2 9B](https://huggingface.co/prism-ml/Ternary-Bonsai-2-9B-gguf) is a Qwen3.5 9B derivative that uses ternary weight compression. Our installed package reported Q2_0. It retains the 9B-scale architecture while representing many weights with far fewer bits. Our run shows why file size and response time are separate measurements. Bonsai fit within a modest GPU memory budget and still took more than seven minutes on our MMLU-Pro sample.

## The file test changed the shortlist

We ran the networked file test on the 16 models that scored at least 4/5 plus Skizzle, our permanent reference. We reused valid evidence where the model and test setup matched. To qualify, a model had to execute a real read followed by a real write and copy every byte, including the final newline, in two consecutive trials with fresh inputs.

| Result | Models | What happened |
| --- | --- | --- |
| Qualified | Granite 4 Hybrid 7B, Skizzle, Qwen3 4B, Qwoan (Qwen3 8B), Aurum 4B | Two consecutive exact copies using real tools in the required order |
| Functional tools, output errors | Bonsai 2 9B, Gemma 4 E2B, Granite 4.2 3B, standard Qwen3.5 4B, Nanbeige 4.3 3B | Both tools worked. Outputs dropped the final newline, wrote it as literal text, or omitted the challenge prefix. |
| Tool integration failure | Granite 3.3 2B, Granite 3.3 8B, LFM2.5 8B, Phi-4 Mini, Qwen2.5 Coder 7B | No executable file calls in the tested OpenCode setup |
| Inconclusive | DeepSeek R1 8B, Llama 3.2 3B | Trials hit the deadline. Llama completed a read before timing out. |

Granite 4 Hybrid had the lowest combined knowledge score in the table above and was the fastest exact-copy qualifier, at about four seconds per successful trial. Aurum also qualified and took about 164 seconds per trial. Those observations concern this particular task and setup. Even a clean pass leaves many agent skills untested.

## Where we spent the compute

We piloted a cloud reference using a fresh tool-free Codex session for each question. Each request carried session overhead along with the actual benchmark prompt. The pilots used roughly eleven thousand input tokens per question to obtain a single-letter result. The original batch was still running when we narrowed it to a pilot, so extra responses were captured before it was stopped. We kept the evidence and discontinued the full cloud comparison. We have no complete cloud result to rank beside the local models.

## The next test

General knowledge, factual accuracy, executable tool use and computational efficiency answer different questions. A model can lead a knowledge test and still alter a file by one byte. Another can rank lower on recall and make the fastest verified tool calls. The right choice depends on which failure matters to the job.

Our next research challenge is practical independent agent competency. Can a local agent inspect a situation, choose permitted actions, verify the outcome, recover from a recoverable error and stop when it reaches a boundary? We have scoped the challenge. That evaluation has yet to begin.
