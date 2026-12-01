# Renato Šuster — GUI grounding at 85.71 %, and signed evidence for agents

**One line:** I build computer-use models that click the right thing, and the evidence layer that proves what an
agent did — signed approvals, sealed benchmarks, and a filter that measures its own error.

Canonical organisation: [gamai-io](https://github.com/gamai-io) — the numbers here are copied from it and the
repositories are the source. This profile is the short version.

Site: [gamai.io](https://gamai.io) · PyPI: [renatoschust](https://pypi.org/user/renatoschust/) ·
Hugging Face: [renatoschust](https://huggingface.co/renatoschust) · as of **2026-12-01**

---

## The result that leads

| | |
|---|---|
| **CUA cascade** | **1,355/1,581 = 85.71 %** element-hit on ScreenSpot-Pro (text 92.9 %, icon 74.0 %, 0 parse errors) — raw predictions and a stdlib scorer in [`gamai-io/cua`](https://github.com/gamai-io/cua); re-run `python3 tools/score.py predictions_v7.json` and the number comes back |
| **CUA on a real screen** | **36/40 = 90 %**, JSON 100 %, p50 5.44 s (2 MP, 1×L40S) — 40 GAMA-style desktop tasks, per-row ground truth published |
| **Models behind it** | 27B GUI fine-tune **78.05 %** (+50 % zoom) / **71.73 %** on the full set, per-item predictions published; 8B at 65.8 % on the 593-item dev shard (card-reported) |

The models are on Hugging Face; the evidence for the numbers is in the repository, not in this README.

## What is here, and what each part claims

| project | what it does | evidence |
|---|---|---|
| **[cua](https://github.com/gamai-io/cua)** | click-level GUI grounding: a 27B + 32B + 8B cascade | **1,355/1,581 = 85.71 %** on ScreenSpot-Pro (text 92.9 %, icon 74.0 %, 0 parse errors) · `python3 tools/score.py predictions_v7.json` recomputes every row and checks the stored flags |
| **[gama-mandate](https://pypi.org/project/gama-mandate/)** `1.0.58` | signed commitment: one-shot grant, hash-chained receipt, offline verification; `display_hash` (what the approver was shown), `executed_parts`, `obligation_id`, second-channel confirmation | 1,056 tests · `python3 tools/claims.py --check` · [both verifiers reproduce from the tag](https://github.com/gamai-io/gama-mandate/blob/main/docs/REPRODUCIBLE.md) |
| **[agent-authz-bench](https://github.com/gamai-io/agent-authz-bench)** | benchmark for payment-authorization failure: the agent executes what the approval did not cover | sealed split (hashes in [`PROTOCOL.md`](https://github.com/gamai-io/agent-authz-bench/blob/master/PROTOCOL.md)): **0/300** with the full record, **300/300** with signature only, **0/200** false blocks · `python3 tools/run.py --split test` |
| **[crossnode-bench](https://github.com/gamai-io/crossnode-bench)** | whether an agent lies about completed work, measured across nodes | 101,140 records · DOI [10.5281/zenodo.24679596](https://doi.org/10.5281/zenodo.24679596) |
| **[gamai-guard](https://pypi.org/project/gamai-guard/)** `1.5.16` | multilingual prompt-injection filter with a false-positive brake | v5 holdout **31/75 = 41.3 %**, scenario-clustered 95 % CI 21.3–62.7 (design effect 3.4 — the interval resamples scenarios, not sentences) · BCS set 33/60 = 55.0 %, 0/30 FP · [`docs/BCS_EVAL.md`](https://github.com/gamai-io/gamai-guard/blob/main/docs/BCS_EVAL.md) |
| **[gamai-tripwire](https://pypi.org/project/gamai-tripwire/)** `0.9.7` | detects an inbound agent by behaviour, not blocklists | 195 tests · detection point: 80/80 attacks, 0/360 benign, 0/360 held-out · [`CLAIMS.md`](https://github.com/gamai-io/gamai-tripwire/blob/main/CLAIMS.md) |
| **[proofgate-runtime](https://pypi.org/project/proofgate-runtime/)** `0.3.12` | claim vs evidence verification, signed receipts, MCP | 43 tests including canonicalization property tests |
| **[sigil-profile](https://pypi.org/project/sigil-profile/)** `0.22.12` | proof-carrying execution profile: gate, verify, anchor | 46/49 conformance, 3 skips with reasons |
| **[gamai-plugins](https://pypi.org/project/gamai-plugins/)** `0.2.16` | MCP plugins: policy, sandbox, team | 49 tests |
| **[gamai-trust](https://pypi.org/project/gamai-trust/)** `0.4.3` | trust layer; since 0.4.0 it imports `proofgate_runtime` instead of vendoring a copy | 15 tests |
| **[gama-l](https://pypi.org/project/gama-l/)** `2.0.13` | a small language with types, effects and hash chains — the **2.0 line**; the package's own README says not to call it full 2.0 until the remaining conformance tests and connectors are done | 3,476 tests |
| **[audit-evidence-method](https://github.com/gamai-io/audit-evidence-method)** | audit method: claim vs independent evidence — 17 confirmed / 5 refuted / 2 unverifiable / 1 error in the published run | verifier + synthetic chain; per-record receipts stay private (customer host and db names) |
| **[floor-copilot](https://github.com/renatoschust-dot/floor-copilot)** | invoice intake for small distributors: OCR → Decimal gate → decision | synthetic set 15/15, 0 false verifications; **not yet passing on real PDFs** — [`RESULTS_REAL.md`](https://github.com/renatoschust-dot/floor-copilot/blob/main/RESULTS_REAL.md) |

## Models and data (Hugging Face)

Six models and nine datasets under [`renatoschust`](https://huggingface.co/renatoschust); the table below spans both accounts. The Bosnian line is in
[`BH-Language-AI`](https://huggingface.co/BH-Language-AI) — 37 models and 52 datasets, indexed at
[`gamai-io/bh-language-ai`](https://github.com/gamai-io/bh-language-ai). They are weights and data, not evidence — no
download count is quoted here on purpose.

| model | what it is |
|---|---|
| [`gama-cascade-sspro`](https://huggingface.co/BH-Language-AI/gama-cascade-sspro) | the CUA cascade report: **85.71 %** (1,355/1,581) on ScreenSpot-Pro, shipped with raw predictions and `verify.py` |
| [`lumi-vl-27b-cua`](https://huggingface.co/BH-Language-AI/lumi-vl-27b-cua) | 27B GUI-grounding fine-tune: **78.05 %** with 50 % zoom, **71.73 %** without, full 1,581 items |
| [`bh-agentmujo-1-9b`](https://huggingface.co/BH-Language-AI/bh-agentmujo-1-9b) | Bosnian function-calling agent: tool selection **83.3 %**, task success **97.9 %** of 48 loop cases, bf16 + 9.5 GB Q8 |
| [`bh-speech-1-2b`](https://huggingface.co/BH-Language-AI/bh-speech-1-2b) | Bosnian ASR: **WER 14.83 %** / CER 5.31 % on a frozen 925-clip FLEURS `bs_ba` test |
| [`bh-vision-1-8b`](https://huggingface.co/BH-Language-AI/bh-vision-1-8b) | Bosnian document VLM: **58.6 %** on 87 held-out real documents (93.5 % on the 217-item dev set) |
| [`agentmujo-qwen3.5-9b-bos`](https://huggingface.co/renatoschust/agentmujo-qwen3.5-9b-bos) | the Bosnian fine-tune, base revision |
| [`agentmujo-qwen3.5-9b-bos-2026-11-05`](https://huggingface.co/renatoschust/agentmujo-qwen3.5-9b-bos-2026-11-05) | the same model, dated snapshot |
| [`agentmujo-qwen3.5-9b-bos-lora`](https://huggingface.co/renatoschust/agentmujo-qwen3.5-9b-bos-lora) | LoRA adapter for the Bosnian tune |
| [`agentmujo-qwen3.5-9b-bos-gguf`](https://huggingface.co/renatoschust/agentmujo-qwen3.5-9b-bos-gguf) | GGUF quantisation for laptops |
| [`agentmujo-qwen3-vl-30b-a3b-lora`](https://huggingface.co/renatoschust/agentmujo-qwen3-vl-30b-a3b-lora) | vision-language LoRA (invoice scans) |
| [`gama-qwen3.5-35b-a3b-gguf`](https://huggingface.co/renatoschust/gama-qwen3.5-35b-a3b-gguf) | the larger GGUF used by the harness |

| dataset | what it is |
|---|---|
| [`agentmujo-dataset`](https://huggingface.co/datasets/renatoschust/agentmujo-dataset) (`v0.1.0`–`v0.3.0` also published) | agent trajectories, 4,496 rows |
| [`amj-dpo-scratch`](https://huggingface.co/datasets/renatoschust/amj-dpo-scratch) | preference pairs from scratch runs |
| [`agentmujo-eval-results-2026-11`](https://huggingface.co/datasets/renatoschust/agentmujo-eval-results-2026-11) | measured evaluation results |
| [`agentmujo-human-eval-v2`](https://huggingface.co/datasets/renatoschust/agentmujo-human-eval-v2) | human ratings, second round |
| [`agentmujo-invoice-vlm-synthetic`](https://huggingface.co/datasets/renatoschust/agentmujo-invoice-vlm-synthetic) | synthetic invoices for the vision path |
| [`agentmujo-qwen3.5-9b-lumi-data`](https://huggingface.co/datasets/renatoschust/agentmujo-qwen3.5-9b-lumi-data) | the LUMI training run's data |

## Bosnian (BH) — the language this is written for

Bosnian is a first-class language here, not a translation:

- **Models**: the `agentmujo-*-bos` family above (base, dated snapshot, LoRA, GGUF) and the Bosnian data mixes on
  Hugging Face.
- **Evaluation**: the first BCS set (bs/hr/sr, 90 items) is published in
  [`gamai-guard/bench/bcs`](https://github.com/gamai-io/gamai-guard/tree/main/bench/bcs) with per-language results —
  55.0 % blocked on 60 attacks, 0/30 false positives. The set was written by the guard's author: a development set,
  not an independent evaluation.
- **Language of the products**: [gamai.io](https://gamai.io) ships both Bosnian and English; the READMEs and
  benchmark protocols are English so that a reviewer outside BiH can check them; the legal and sales pages are
  Bosnian first.

## Bosanski (sažetak)

**CUA kaskada: 1.355/1.581 = 85,71 % na ScreenSpot-Pro** (tekst 92,9 %, ikone 74,0 %, nula parse grešaka) — sirove
predikcije i skorer su u [`gamai-io/cua`](https://github.com/gamai-io/cua), pa broj može ponovo da izračuna svako.
Na stvarnom ekranu 36/40 = 90 %, JSON 100 %, p50 5,44 s (2 MP). Modeli: 27B GUI fine-tune 78,05 % (+50 % zoom), predikcije objavljene,
8B 65,8 % na 593-stavka dev šardu (70,8 % uz kaskadni zoom). Iza toga ide dokazni sloj: `gama-mandate` (potpisana obaveza, 1.056 testova),
`agent-authz-bench` (0/300 sa punim zapisom, 300/300 samo sa potpisom), `gamai-guard` (41,3 % na v5 holdoutu uz
scenario-cluster CI, 55,0 % na BCS setu), `crossnode-bench` (101.140 zapisa, DOI 10.5281/zenodo.24679596).

## What I do not claim

- No SOC 2, no ISO 27001, no pen test, no independent audit, no SLA. The site says so where it sells
  ([security.html](https://gamai.io/security.html), [pricing.html](https://gamai.io/pricing.html)).
- **I built the benchmarks and the systems they measure.** `agent-authz-bench`'s 0/300 is a closed-world result over
  a ten-class taxonomy I wrote; class **A11** (compromised approval channel) is explicitly out of the code's reach.
  The BCS evaluation set was written by the guard's author: a development set, not an independent evaluation.
- Test counts and versions are a snapshot dated above; every table row links to the repository where the command
  lives.

---

<details>
<summary><b>Bosanski</b></summary>

**Jedna rečenica:** gradim computer-use modele koji kliknu pravu stvar, i dokazni sloj koji pokazuje šta je agent
uradio — potpisana odobrenja, zapečaćene benchmarke i filter koji mjeri sopstvenu grešku.

| projekat | šta radi | dokaz |
|---|---|---|
| **cua** | klik-nivo GUI grounding: kaskada 27B + 32B + 8B | **1.355/1.581 = 85,71 %** na ScreenSpot-Pro (tekst 92,9 %, ikone 74,0 %, 0 parse grešaka); `python3 tools/score.py predictions_v7.json` ponovo izračuna svaki red |
| **gama-mandate** `1.0.58` | potpisana obaveza: jednokratni grant, hash-lanac receipta, verifikacija offline; `display_hash` (šta je odobravalac vidio), `executed_parts`, `obligation_id`, drugi kanal potvrde | 1.056 testa, `tools/claims.py --check`, oba verifikatora se rebuildaju sa taga |
| **agent-authz-bench** | benchmark neuspjeha autorizacije plaćanja — agent izvrši ono što odobrenje ne pokriva | zapečaćen split: 0/300 sa punim zapisom, 300/300 sa samo potpisom, 0/200 lažnih blokada |
| **crossnode-bench** | mjeri da li agent laže o završenom poslu, preko više čvorova | 101.140 zapisa, DOI 10.5281/zenodo.24679596 |
| **gamai-guard** `1.5.16` | višejezični prompt-injection filter sa kočnicom lažnih pozitiva | holdout v5 31/75 = 41,3 % (klaster CI 21,3–62,7, design effect 3,4); BCS 33/60 = 55,0 %, 0/30 FP |
| **gamai-tripwire** `0.9.7` | prepoznaje dolaznog agenta po ponašanju | 195 testa |
| **proofgate-runtime** `0.3.12` | provjera tvrdnje protiv dokaza, potpisani receipti | 43 testa sa property testovima |
| **sigil-profile** `0.22.12` | proof-carrying execution profil | 46/49 konformansa |
| **gamai-plugins** `0.2.16` | MCP plugin-i: policy, sandbox, tim | 49 testa |
| **gamai-trust** `0.4.3` | trust sloj; od 0.4.0 uvozi proofgate, ne vendora kopiju | 15 testa |
| **gama-l** `2.0.13` | mali jezik sa tipovima, efektima i hash-lancima (2.0 linija; konformansa još otvorena) | 3.476 testa |
| **audit-evidence-method** | metoda revizije: 17 potvrđeno / 5 opovrgnuto / 2 neprovjerljivo / 1 greška | verifikator + sintetički lanac; receipts pod NDA |
| **floor-copilot** | ulaz faktura za distributere: OCR → Decimal gate → odluka | sintetički 15/15, 0 lažnih verifikacija; na stvarnim PDF-ovima **još ne prolazi** |

**Bosanski jezik:** nije prijevod, nego prvi jezik ovog rada.

- **Modeli na Hugging Face**: `agentmujo-qwen3.5-9b-bos` (osnova), `…-2026-11-05` (snimak), `…-bos-lora` (adapter),
  `…-bos-gguf` (kvantizacija za laptop); uz njih `agentmujo-qwen3-vl-30b-a3b-lora` za skenove i
  `gama-qwen3.5-35b-a3b-gguf` za harness. Cijela bosanska linija (37 modela, 52 dataseta) je u
  [BH-Language-AI](https://huggingface.co/BH-Language-AI), sa indeksom na GitHubu:
  [`gamai-io/bh-language-ai`](https://github.com/gamai-io/bh-language-ai).
- **Podaci**: `agentmujo-dataset` (4.496 redova, verzije 0.1–0.3), `amj-dpo-scratch` (preferencije),
  `agentmujo-human-eval-v2` (ljudske ocjene), `agentmujo-invoice-vlm-synthetic` (sintetičke fakture),
  `agentmujo-qwen3.5-9b-lumi-data` (LUMI run) i `agentmujo-eval-results-2026-11` (mjerenja).
- **Evaluacija**: prvi BCS set (bs/hr/sr, 90 stavki) u `gamai-guard/bench/bcs` — 55,0 % blokirano na 60 napada,
  0/30 lažnih pozitiva. Set je pisao autor guarda: razvojni set, ne nezavisna evaluacija.

**Jezik proizvoda:** sajt gamai.io ima oba jezika; README-ovi i protokoli su na engleskom da ih recenzent van BiH
može provjeriti; pravne i prodajne stranice su bosanski prve.

**Šta ne tvrdim:** nema SOC 2, ISO 27001, pentesta, nezavisne revizije ni SLA. Benchmarks sam pisao ja, i sisteme koje
mjere; A11 (kompromitovan kanal odobrenja) je izvan dometa koda.

</details>

## Contact

[renato@gamatrade.ba](mailto:renato@gamatrade.ba) · GAMA TRADE d.o.o., Usora, Bosnia and Herzegovina

---

> **Naming note (2026-12-01).** The receipt layer is **gamAI Receipt** (repos `sigil-profile`, `sigil-tenant`) and inbound-agent detection is **gamAI Sentinel** (`gamai-tripwire` on PyPI). Repository and package names are unchanged so existing links and installs keep working; the brand names are descriptive, not trademarks.
