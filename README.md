<div align="center">
  <a href="https://balintayisaac.github.io/balintayisaac/"><img src="assets/banner.svg" width="100%" alt="Isaac Balintay — local-first AI on an 8 GB CPU-only laptop. Syntara, RewindLLM, Musang."></a>
</div>

I build local-first AI systems for hardware people already own. The test machine is a 7.6 GB, four-thread laptop with no GPU; the rule for every project is that it has to run there, offline where it matters, with its numbers traceable to a result artifact. I'm based in the Philippines (UTC+8) and open to remote work and collaborations.

**Good fits:** local inference and llama.cpp tooling · agent runtimes, sandboxes and verifiers · reproducible evals and benchmark harnesses · small-model data and training pipelines.

**[Portfolio](https://balintayisaac.github.io/balintayisaac/)** · **[Hugging Face](https://huggingface.co/isaacbalintay)** · **[Email](mailto:isaacbalintay@tutamail.com)**

---

## Systems

| | Project | What it is |
|---|---|---|
| <img src="assets/syntara-mark.svg" width="72" height="72" alt=""> | **Syntara**<br><sub>Pre-release · agentic coding</sub> | A local-first coding agent for a 7.6 GB CPU-only laptop. One resident model (Spark-X2.6-4B Q4_K_M base control, 3.54 GB) runs inside a fail-closed Bubblewrap sandbox with a minimal read-only allowlist; state stays outside the workspace and only an external verifier can mark a task done. The harness, sandbox and frozen suites are built. **No fine-tuned adapter or weights are published yet.** |
| <img src="assets/rewindllm-mark.svg" width="72" height="72" alt=""> | **RewindLLM**<br><sub>Open source · local inference</sub> | A time-travel debugger for local LLMs. Pause a generation mid-sentence, inspect the logits and Shannon entropy behind every token, rewind the KV cache instead of re-prompting (0.07 ms), and fork any token into a separate branch (0.026 ms), driving llama.cpp directly with no hidden sampler. [Repository](https://github.com/balintayisaac/RewindLLM) |
| <img src="assets/musang-mark.svg" width="72" height="72" alt=""> | **Musang**<br><sub>Private · open-model research</sub> | A private workbench for experiments with free-tier model access, agent workflows and what small models can do without a cloud budget. Kept private while it is still in motion. |

## Measured

| Suite | Run | Result |
|---|---|---|
| Frozen strict tool-call suite (`tool_calls_strict_v1`) | Spark-X2.6-4B base control · n = 64 | **63 / 64 = 98.4%** strict tool + argument value · Wilson 95% CI [91.7%, 99.7%] |
| Tool + argument schema adherence | same frozen run · n = 64 | **64 / 64 = 100.0%** · Wilson 95% CI [94.3%, 100.0%] |
| Legacy Trinity (pre-schema harness) | n = 60 · labelled history | 76.7% schema adherence · 25.0% strict tool + value |

Schema adherence means a valid tool name and argument schema; it is not the same thing as task accuracy.

Seed 13 · greedy decoding · zero infrastructure errors · pinned base control `sha256 91cb2811…`. Full provenance is in `eval/results/tool_eval_spark-x2.6-4b-q4_k_m_20261216T121039670629Z.json`.

Not measured under the current protocol: long-horizon agentic suite (pass@1), generation speed (tg128), prompt processing (pp512), speculative decoding. No fine-tuned adapter exists yet; these are the base control's numbers.

## How I work

Every published number traces to a frozen suite, a seed and a saved result artifact. Unmeasured rows say so, and older numbers keep their pre-schema label instead of being quietly mixed in. The sandbox stays small enough to audit: one resident model, one tool registry the model cannot extend, state outside the workspace, and an external verifier that alone may say done.

**Tools** Lubuntu · Python · C/C++ (llama.cpp) · SQLite · tree-sitter · Bubblewrap · git

**Right now** The Spark base control has a frozen tool-call result. Corpus repair and the first Spark QLoRA run are next; no adapter is published yet.

## Portfolio

[balintayisaac.github.io/balintayisaac](https://balintayisaac.github.io/balintayisaac/) is a single static HTML file with self-hosted fonts, no trackers and no CDNs. It carries the system diagrams, the measured record, the provenance, and a print / save-as-PDF layout.

---

<sub>© 2026 Isaac Balintay · [GitHub](https://github.com/balintayisaac) · [Hugging Face](https://huggingface.co/isaacbalintay) · [Email](mailto:isaacbalintay@tutamail.com)</sub>
