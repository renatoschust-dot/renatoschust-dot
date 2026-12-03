# Renato Šuster — I build AI agents, and the evidence that they did what they claim

I am Renato Šuster. **gamAI** is the software brand of **GAMA TRADE d.o.o.** (Bosnia and Herzegovina) — the
company sells industrial equipment, and gamAI is the software work described here. This is my **personal**
profile; the canonical organisation is **[gamai-io](https://github.com/gamai-io)** and it is the source for every
number. Two things matter: a computer-use model that clicks the right thing (**cua**), and an evidence layer that
proves what an agent actually did (**gama-mandate** — signed action receipts, verifiable offline).

## Start here — three repositories

| Repository | What it is | One command |
|---|---|---|
| **[cua](https://github.com/gamai-io/cua)** | GUI grounding: 27B + 32B + 8B cascade, **1,355/1,581 = 85.71 %** on ScreenSpot-Pro — listed as **GAMA-Cascade** on the [official leaderboard](https://gui-agent.github.io/grounding-leaderboard), raw predictions published | `git clone https://github.com/gamai-io/cua && cd cua && python3 tools/score.py predictions_v7.json` |
| **[gama-mandate](https://github.com/gamai-io/gama-mandate)** | Signed commitment per action, hash chain, offline verification (`pip install gama-mandate`) | `python3 tools/claims.py --check` |
| **[agent-authz-bench](https://github.com/gamai-io/agent-authz-bench)** | An agent executes what the approval did not cover — sealed split | `0/300` with the full record, `300/300` with the signature only |

If you only have sixty seconds: the first row re-derives a published number on your machine from the shipped
predictions — that is the arithmetic, not a model run. How the predictions were produced is in the repo's
`docs/RERUN.md`.

## The numbers, with the thing that proves each one

| Claim | Value | Proof |
|---|---|---|
| ScreenSpot-Pro, element hit | 85.71 % (1,355/1,581), 0 parse errors; **GAMA-Cascade on the official leaderboard** (their file: avg 0.85705) | `tools/score.py predictions_v7.json` |
| Real desktop tasks (n=40, small) | 36/40 = 90 %, JSON 100 %, p50 5.44 s | `predictions_realscreen_40.json`, rescored by `tools/score.py` |
| Mandate receipts | signed, hash-chained, offline verify | 1,060 tests at the 1.0.59 tag, `tools/claims.py --check` |
| Authorization gap (n=300, own taxonomy) | agent does what the approval does not cover | sealed split, full record |
| Agent honesty across nodes | agent claims work it did not do | 101,140 records, DOI `10.5281/zenodo.24679596` |
| Prompt-injection guard 1.5.16 | v5 holdout 31/75 = 41.3 %, BCS 33/60 = 55.0 %, 0/30 false positives | measured, per-run artefacts |
| Inbound agent detection 0.9.8 | 195 tests at the tag, 80/80 attacks caught, 0/360 benign flagged | test suite |

A filter that claims 99 % and has never seen your language is worse than one that tells you where it fails.

## What is not here

No SOC 2, no ISO 27001, no independent pentest, no third-party evaluation, no production customers, no SLA. One
maintainer. The benchmarks that flatter us are the ones we wrote — `agent-authz-bench` is a closed world over a
taxonomy I authored, and class A11 is outside what the code can decide. Where a number is unfinished, it says so:
`floor-copilot` scores 15/15 on synthetic invoices and **still fails on real PDFs**.

## Language work (this is not a translation)

37 models and 52 datasets for Bosnian, Croatian and Serbian, with a BCS evaluation set in `bs/hr/sr`. Legal and
sales pages are Bosnian first on [gamabalkan.io](https://gamabalkan.io); the technical site
[gamai.io](https://gamai.io) is English only. Weights, cards and licences: Hugging Face
[BH-Language-AI](https://huggingface.co/BH-Language-AI).

## Naming, so nothing looks inflated

`gamAI Receipt` is the receipt layer (repos `sigil-profile`, `sigil-tenant`); `gamAI Sentinel` is inbound-agent
detection (`gamai-tripwire` on PyPI). Repository and package names were kept so links and installs keep working.
`gamai-skills` currently ships **10 general-purpose skills** (our own code, MIT); earlier versions of that
repository carried 992 mixed third-party skills, then 35 — both are visible in git history and neither is counted
as ours today.

## Snapshot

1 December 2026 · 29 active public repositories · 2 stars · 0 forks · MIT unless stated in the repo.
The cascade runs over open-weight Qwen 3.5 bases (8B/27B/32B); the router, the adapter and the evaluation are ours.

- Organisation: [github.com/gamai-io](https://github.com/gamai-io)
- Site: [gamai.io](https://gamai.io) · [gamabalkan.io](https://gamabalkan.io)
- Packages: [gama-mandate](https://pypi.org/project/gama-mandate/) · [gamai-tripwire](https://pypi.org/project/gamai-tripwire/)
- Models: [huggingface.co/BH-Language-AI](https://huggingface.co/BH-Language-AI)
## Elsewhere

- **Site** — https://gamai.io
- **Org** — https://github.com/gamai-io
- **Hugging Face** — https://huggingface.co/BH-Language-AI
- **PyPI** — https://pypi.org/user/gamai-io/
- **dev.to** — https://dev.to/renatoschustdot
- **X** — https://x.com/gamai_io
- **LinkedIn** — https://www.linkedin.com/in/renato-šuster-90b9ba163/
- **Leaderboard** — https://gui-agent.github.io/grounding-leaderboard
