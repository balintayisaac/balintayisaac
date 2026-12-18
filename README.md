<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Isaac Balintay — 3D glass banner">
  <br><br>
  <a href="https://github.com/balintayisaac"><img src="https://img.shields.io/badge/GitHub-balintayisaac-0A0C10?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/building-small%20AI%20models-0A0C10?style=flat-square" alt="Building small AI models">
  <img src="https://img.shields.io/badge/Philippines-0A0C10?style=flat-square" alt="Philippines">
  <img src="https://img.shields.io/badge/local--first-38E1FF?style=flat-square&labelColor=0A0C10" alt="Local-first">
  <img src="https://img.shields.io/badge/measured-honestly-F5A623?style=flat-square&labelColor=0A0C10" alt="Measured honestly">
  <img src="https://img.shields.io/badge/open%20to-remote%20work-34D399?style=flat-square&labelColor=0A0C10" alt="Open to remote work">
  <a href="https://balintayisaac.github.io/balintayisaac/"><img src="https://img.shields.io/badge/portfolio-WebGL%203D%20%2F%204D-818CF8?style=flat-square&labelColor=0A0C10" alt="Portfolio"></a>
</div>

<p align="center"><em>Local-first AI systems for the machine people actually own — one resident model, hard containment boundaries, and numbers that only count when a frozen suite and a result artifact can back them.</em></p>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## What I build

Small, inspectable AI systems that run offline on an **8 GB CPU-only laptop** — not thin shells around someone else's endpoint. The rule across every project: **boring components, explicit contracts, and a test for every guarantee.**

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## Systems / 03

| | System | What it is |
|---|--------|------------|
| <img src="assets/syntara-mark.svg" width="64" alt="Syntara 3D logo"> | **Syntara**<br>`Pre-release · agentic coding` | A local-first agentic coding system for an 8 GB CPU-only laptop. One 4B model stays resident behind a **fail-closed Bubblewrap sandbox** with a minimal read-only allowlist, state kept **outside the workspace**, and an **external verifier** that alone may certify a task done. Every number comes from a frozen, hash-pinned suite and a validated result artifact. Harness and suites are built; no fine-tuned adapter is published yet. |
| <img src="assets/rewindllm-mark.svg" width="64" alt="RewindLLM 3D logo"> | **RewindLLM**<br>`Open source · local inference` | A time-travel debugger for local LLMs. Pause a generation mid-sentence, read every token logit and its Shannon entropy, rewind the KV cache instead of re-prompting, and fork any token into an independent branch — driving llama.cpp directly with no hidden sampler. <br><br>**0.07 ms** KV rewind · **0.026 ms** live fork · **151,936** logits per token → [repo](https://github.com/balintayisaac/RewindLLM) |
| <img src="assets/musang-mark.svg" width="64" alt="Musang 3D logo"> | **Musang**<br>`Private · research` | Open-model and agent research — experiments in free-tier model access, agent workflows, and what small models can genuinely do without a cloud budget. A quiet workbench for testing ideas before they become products; kept private while it is still in motion. |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## Measured, not claimed

Every published figure carries a suite hash, a seed, and a Wilson confidence interval.

| Suite | Model / run | Result | Wilson 95% CI |
|-------|-------------|--------|----------------|
| **Frozen strict tool-call suite** — 63 of 64 tasks solved | Spark-X2.6-4B base control · n=64 | **63/64 = 98.4%** | [91.7%, 99.7%] |
| **Tool + argument schema adherence** — same frozen run | Spark-X2.6-4B base control · n=64 | **64/64 = 100.0%** | [94.3%, 100.0%] |
| **Legacy audited history** — Trinity n=60, pre-schema harness | schema adherence vs strict tool+value | **76.7% vs 25.0%** | historical, labelled |

<sub>Seed 13 · greedy decoding · zero infrastructure errors · pinned base control sha256 `91cb2811…` · full provenance in the result artifact and Hugging Face dataset card.</sub>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## How I work

- **Local-first.** Software that runs offline and keeps your data on your own machine.
- **Small, testable parts.** Prefer a sandbox you can read over a framework you cannot.
- **Honest measurement.** No frontier-parity claims, no unbacked numbers, no “improved” before an A/B gate says so. Legacy results are always labelled.

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## Portfolio — WebGL 3D / 4D stage

<a href="https://balintayisaac.github.io/balintayisaac/">
  <img src="assets/og-card.svg" width="100%" alt="Isaac Balintay — Small models. Real work. Open the WebGL 3D portfolio">
</a>

<p align="center"><a href="https://balintayisaac.github.io/balintayisaac/"><strong>balintayisaac.github.io/balintayisaac</strong></a> — live interactive Three.js hero, scroll-driven 3D project rail, isometric architecture stack, and the measured record.</p>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## Stack

<p align="center">
  <img src="https://img.shields.io/badge/Linux-Lubuntu-0A0C10?style=flat-square&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white" alt="C/C++">
  <img src="https://img.shields.io/badge/llama.cpp-0A0C10?style=flat-square" alt="llama.cpp">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/tree--sitter-0A0C10?style=flat-square" alt="tree-sitter">
  <img src="https://img.shields.io/badge/git-F05032?style=flat-square&logo=git&logoColor=white" alt="git">
</p>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## Contact

<p align="center">
  <a href="mailto:isaacbalintay@tutamail.com"><img src="https://img.shields.io/badge/email-isaacbalintay%40tutamail.com-F5A623?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>
  <a href="https://github.com/balintayisaac"><img src="https://img.shields.io/badge/GitHub-balintayisaac-0A0C10?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://huggingface.co/isaacbalintay"><img src="https://img.shields.io/badge/Hugging%20Face-isaacbalintay-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
</p>

<p align="center"><em>Open to remote work, collaborations, and agentic-system builds. If it has to run on hardware people actually own, I am interested.</em></p>

<div align="center">
  <img src="assets/divider.svg" width="100%" alt="">
  <sub>small models, one measured result at a time</sub>
</div>
