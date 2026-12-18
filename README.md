<div align="center">
  <img src="assets/banner.svg" alt="Isaac Balintay — Building small AI models that run locally" width="100%"/>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/building-small%20AI%20models-0A0C10?style=flat-square"/>
  <img src="https://img.shields.io/badge/Philippines-0EA5E9?style=flat-square"/>
  <img src="https://img.shields.io/badge/local--first-22D3EE?style=flat-square"/>
  <img src="https://img.shields.io/badge/measured-honestly-F2A93B?style=flat-square"/>
  <img src="https://img.shields.io/badge/open%20to-remote%20work-14B8A6?style=flat-square"/>
</div>

<p align="center">
  <i>I build AI systems that run on modest hardware — an 8 GB laptop, four CPU threads, no GPU, and a disk budget measured in gigabytes.</i>
</p>

<img src="assets/divider.svg" alt="" width="100%"/>

## What I do

Most local-LLM tooling assumes a 32 GB workstation with a discrete GPU. I work on the other case: small, local-first AI systems that still feel useful on the machine people actually own. If a claim can't be verified by running a command, it doesn't ship.

## Current work

| Project | What it is |
|---|---|
| **Syntara** | A local-first agentic coding system for an 8 GB CPU-only laptop. One resident model (`Spark-X2.6-4B` Q4_K_M base control), a fail-closed Bubblewrap sandbox with a minimal read-only allowlist, an external verifier that alone may certify a task done, and frozen evaluation suites whose numbers must come from validated result artifacts. **Pre-release:** harness and suites are built; no fine-tuned adapter or weights are published yet. |
| **RewindLLM** | Inspect per-token logprobs, logits and Shannon entropy of local LLMs, rewind the KV cache in ~0.07 ms, and fork any token into an independent branch. A llama.cpp logprobs viewer and KV-cache inspector. [Repo](https://github.com/balintayisaac/RewindLLM) |

### Measured, not claimed

| Suite | Result |
|---|---|
| Frozen strict tool-call suite, Syntara base control (n=64) | **63/64 = 98.4%** strict tool+value · Wilson 95% CI 91.7%–99.7% |
| Tool/argument-schema adherence | **64/64 = 100.0%** · Wilson 95% CI 94.3%–100.0% |

Measured with seed 13, greedy decoding, zero infrastructure errors, on the pinned base control. Full provenance lives in the result artifact.

<img src="assets/divider.svg" alt="" width="100%"/>

## How I work

- **Local-first.** Software that runs offline and keeps your data on your machine.
- **Small, testable components** over frameworks.
- **Honest measurement.** No frontier-parity claims, no unbacked numbers, no "improved" before an A/B gate says so.

## Stack

<div align="center">
  <img src="https://img.shields.io/badge/Linux-Lubuntu-0A0C10?style=flat-square&logo=linux&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-CLI%20%2F%20backend-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-llama.cpp-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/tree--sitter-parsing-6D5DF6?style=flat-square"/>
  <img src="https://img.shields.io/badge/git-version%20control-F05032?style=flat-square&logo=git&logoColor=white"/>
</div>

## Contact

<div align="center">
  <a href="mailto:isaacbalintay@tutamail.com"><img src="https://img.shields.io/badge/email-isaacbalintay%40tutamail.com-F2A93B?style=flat-square" alt="email"/></a>
  <a href="https://github.com/balintayisaac"><img src="https://img.shields.io/badge/GitHub-balintayisaac-0A0C10?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://huggingface.co/isaacbalintay"><img src="https://img.shields.io/badge/Hugging%20Face-isaacbalintay-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
</div>

<img src="assets/divider.svg" alt="" width="100%"/>

<p align="center"><sub>Building small AI models, one measured result at a time.</sub></p>
