# Isaac Balintay

I build AI systems that run on modest hardware. Most local-LLM tooling assumes a 32 GB workstation with a discrete GPU; my focus is the other case: an 8 GB laptop, four CPU cores, no graphics card, and a disk budget measured in gigabytes. The tools should still work.

## Current work

**Syntara** — a local-first agentic coding system for an 8 GB CPU-only laptop. One resident model (currently the `Spark-X2.6-4B` Q4_K_M base control), a fail-closed Bubblewrap sandbox with a minimal read-only allowlist, an external verifier that alone may certify a task done, and frozen evaluation suites whose numbers can only come from validated result artifacts.

- Pre-release: harness and frozen suites are built; no fine-tuned adapter or model weights are published yet.
- Measured base control on the frozen strict tool-call suite (n=64): **strict tool+value 63/64 = 98.4%** (Wilson 95% CI 91.7%–99.7%), **schema adherence 64/64 = 100.0%**.
- Design rule: no claim without a command output, commit hash, or pinned artifact behind it.

**RewindLLM** — inspect per-token logprobs, logits and Shannon entropy of local LLMs, rewind the KV cache in ~0.07 ms, and fork any token into an independent branch. A llama.cpp logprobs viewer and KV-cache inspector.

## How I work

- **Local-first.** Software that runs offline and keeps your data on your machine.
- **Small, testable components** over frameworks.
- **Honest measurement.** If a claim can't be verified by running a command, it doesn't ship.

## Stack

Linux (Lubuntu) · Python (CLI/backend) · C/C++ (llama.cpp) · TypeScript (tooling/plugins) · SQL/SQLite · tree-sitter · git

## Contact

isaacbalintay@tutamail.com
