# Renato Šuster — I build AI agents, and the evidence that they did what they claim

I am Renato Šuster. **gamAI** is the software brand of **GAMA TRADE d.o.o.** (Bosnia and Herzegovina) — the
company sells industrial equipment, and gamAI is the software work described here. This is my **personal**
profile; the canonical organisation is **[gamai-io](https://github.com/gamai-io)** and it is the source for every
number.

The main product is **GAMACODE** — a free, self-hosted AI coding agent for your own machine: **61 tools**, BYOK
with **8 providers**, a local web UI/PWA, MCP gateway and ACP stdio, Apache-2.0, no account, no bundled keys and
no telemetry by default. Around it sit the trust layer (**Decision OS**, **Mandate**, **SIGIL** evidence),
computer-use grounding (**CUA** and the in-development **CUA+**) and Bosnian models (**BH-Language-AI**).

## Start here — GAMACODE first

| Repository | What it is | Get it |
|---|---|---|
| **[GAMACODE — gama-harness](https://github.com/gamai-io/gama-harness)** | Free, self-hosted AI agent for coding and general work: **61 tools**, BYOK **8 providers**, local UI/PWA, streaming, sessions, MCP + ACP, approvals and secret redaction. Apache-2.0; **active development (beta)**, v1.63.1 | `pip install gama-harness` · [site](https://gamai.io/gamacode-en.html) · [PyPI](https://pypi.org/project/gama-harness/) · [HF Space](https://huggingface.co/spaces/BH-Language-AI/gamacode) |
| **[CUA](https://github.com/gamai-io/cua)** | Click-level GUI grounding: 27B + 32B + 8B cascade, **1,355/1,581 = 85.71 %** on ScreenSpot-Pro — listed as **GAMA-Cascade** on the [official leaderboard](https://gui-agent.github.io/grounding-leaderboard), raw predictions + scorer published | `git clone https://github.com/gamai-io/cua && cd cua && python3 tools/score.py predictions_v7.json` |
| **[gama-mandate](https://github.com/gamai-io/gama-mandate)** | Signed commitment per action, one-shot grants, hash-chained receipts, offline verification (`pip install gama-mandate`) | `python3 tools/claims.py --check` |
| **[gamacua](https://github.com/gamai-io/gamacua)** | **CUA+ (in development):** gated desktop actions over MCP — 9 tools, hash-chained receipt per action, offline verify (PyPI `gamacua` 0.1.8) | `pip install gamacua` |

If you only have sixty seconds: `pip install gama-harness`, open `http://127.0.0.1:7125/ui`, add your API key in
Settings → AI provider & API key. GAMACODE is **the harness that does not lie about being done**: Decision OS
decides before a tool call, Mandate binds one approval to the exact effect, and SIGIL records a receipt you can
verify offline. Scope and limits are in the repository; it is single-tenant and not independently audited.

## The numbers, with the thing that proves each one

| Claim | Value | Proof |
|---|---|---|
| GAMACODE public desktop build | **61 tools (incl. subagents)**, BYOK **8 providers**, local UI/PWA, MCP + ACP, Apache-2.0 | `pip install gama-harness` · `GET /mcp/tools` · [docs/TOOLS.md](https://github.com/gamai-io/gama-harness/blob/main/docs/TOOLS.md) |
| GAMACODE development harness benchmarks | SWE-bench Verified mini20 **12/16 = 75.0%** (pinned-env; official Docker run 6/16 = 37.5%); SWE-bench-Lite sample **8/17 = 47%** best; SWE-lite internal 10/10; Aider polyglot Python 32/34 | [docs/BENCHMARKS.md](https://github.com/gamai-io/gama-harness/blob/main/docs/BENCHMARKS.md) — small samples, not the 51-tool public build, no independent audit |
| ScreenSpot-Pro, element hit | 85.71 % (1,355/1,581), 0 parse errors; **GAMA-Cascade on the official leaderboard** (their file: avg 0.85705) | `tools/score.py predictions_v7.json` |
| Mandate receipts | signed grants, hash-chained receipts, offline verify (`gama-mandate` 1.2.2) | `pip install gama-mandate && python3 tools/claims.py --check` |
| Agent honesty across nodes | 101,140 records, **0 / 30,798** false "done" under the evidence gate vs 5,696 / 70,342 ungated | DOI `10.5281/zenodo.24679596` · [benchmarks](https://gamai.io/benchmarks-en.html) |
| BH language models | **67 model repositories and 75 datasets** on Hugging Face (23 Dec 2026); from-scratch 1.2B best **62.06** BosnianBench v3.0; fine-tuned 9B tool bench **98.6%** (internal) | [BH-Language-AI](https://huggingface.co/BH-Language-AI) |

A filter that claims 99 % and has never seen your language is worse than one that tells you where it fails.

## What is not here

No SOC 2, no ISO 27001, no independent pentest, no third-party evaluation, no production customers, no SLA. One
maintainer. The benchmarks that flatter us are the ones we wrote — `agent-authz-bench` is a closed world over a
taxonomy I authored, and class A11 is outside what the code can decide. GAMACODE benchmarks were measured on the
full development harness, not the 51-tool public desktop build; where a number is unfinished or withdrawn the
document says so (`docs/BENCHMARKS.md`, `cua-repo/CLAIMS.md`).

## Language work (this is not a translation)

**67 model repositories and 75 datasets** for Bosnian, Croatian and Serbian (23 Dec 2026), including models trained
from scratch and fine-tuned agents, with a BCS evaluation set in `bs/hr/sr`. Legal and sales pages are Bosnian
first on [gamabalkan.io](https://gamabalkan.io); the technical site [gamai.io](https://gamai.io) is English only.
Weights, cards and licences: Hugging Face [BH-Language-AI](https://huggingface.co/BH-Language-AI).

## Naming, so nothing looks inflated

`GAMACODE` is the harness (`gama-harness`); `gamAI Receipt` is the receipt layer (repos `sigil-profile`,
`sigil-tenant`); `gamAI Sentinel` is inbound-agent detection (`gamai-tripwire` on PyPI); `CUA+` is the
in-development gated/receipted CUA stack (`gamacua`). Repository and package names were kept so links and installs
keep working. `gamai-skills` currently ships **10 general-purpose skills** (our own code, MIT); earlier versions of
that repository carried 992 mixed third-party skills, then 35 — both are visible in git history and neither is
counted as ours today.

## Snapshot

23 December 2026 · 42 public repositories in the gamai-io organisation · 14 public repositories on this profile.
The CUA cascade runs over open-weight Qwen 3.5 bases (8B/27B/32B); the router, adapter and evaluation are ours.

- Organisation: [github.com/gamai-io](https://github.com/gamai-io)
- Site: [gamai.io](https://gamai.io) · [gamabalkan.io](https://gamabalkan.io)
- Packages: [gama-harness](https://pypi.org/project/gama-harness/) · [gama-mandate](https://pypi.org/project/gama-mandate/) · [gamai-tripwire](https://pypi.org/project/gamai-tripwire/)
- Models: [huggingface.co/BH-Language-AI](https://huggingface.co/BH-Language-AI)

## Elsewhere

- **Site** — https://gamai.io
- **Org** — https://github.com/gamai-io
- **Hugging Face** — https://huggingface.co/BH-Language-AI
- **PyPI** — https://pypi.org/user/gamai/
- **dev.to** — https://dev.to/renatoschustdot
- **X** — https://x.com/gamai_io
- **LinkedIn** — https://www.linkedin.com/in/renato-šuster-90b9ba163/
- **Leaderboard** — https://gui-agent.github.io/grounding-leaderboard
