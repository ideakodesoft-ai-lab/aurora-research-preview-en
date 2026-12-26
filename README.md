# When the Benchmark Became the Experiment

## Objective Drift and Human Oversight in a Multi-Agent AI Research Project

**iDea.Kode.Soft · Ada Hybrid Lab · Aurora | Research preview 0.1 · 26 December 2026**

> Our enthusiasm may exceed our results. Our scientific claims must not.

**Status.** Exploratory Phase 0 closed. This is a research preview, not a peer-reviewed paper, a general model leaderboard or a production qualification. Eight model pairs are complete; a ninth model reached the operational deadline. The planned repeated main campaign has not started. The Hungarian and English editions describe the same experiment; the original task language is Hungarian, not an English rerun.

**Portable reproduction kit.** The [Aurora Community Benchmark](https://github.com/ideakodesoft-ai-lab/aurora-community-benchmark) publishes the original Phase 0 tasks, context packages, synthetic fixtures and evaluation materials, with a reference HTTP client and adaptation guidance. It supports exploratory measurements on other models and hardware; it does not automatically reproduce the original runtime, process supervision or telemetry, and its availability alone does not establish independent reproduction of the complete experiment.

## 1. Research objective

Aurora asks a practical question: on hardware an individual can actually operate, which local language model is suitable for which task in a hybrid human–AI development system? The aim is not to establish universal intelligence, nor to reproduce a vendor's large-scale benchmark. We want dependable local coordination, controlled use of tools and useful software-engineering results, with explicit boundaries between local state, external specialists and deterministic execution. Reliability and the cost of obtaining a usable answer matter more than decoding speed alone.

## 2. How the research changed direction

The December 17–21 prototypes explored model-independent conversational state, controlled delegation, independent software tests and telemetry. A synthetic shared-context exercise showed why workers must use the same source version. Initial engineering pilots also showed that passing self-authored tests need not imply passing independent acceptance tests. Technical qualification then expanded into repeated audits of process isolation, capture integrity, runtime adapters and error handling.

On December 24 the research lead corrected the objective: instead of indefinitely qualifying one model at increasingly fine granularity, preserve the reusable safeguards and evaluate several models as black boxes using common practical tasks. The pilot obtained evidence sufficient for exploratory use, not unrestricted qualification. The reorientation was not a rejection of audit; it separated technical assurance from capability measurement and stopped the former from displacing the latter. The task ideas were supplied by the human lead, formalized and implemented with AI assistance, and independently reviewed within the collaboration. This narrative is a project retrospective, not a controlled experiment about all AI teams.

## 3. Hardware and measurement boundary

The test machine has an Intel Core i5-14600K, 32 GB DDR5 host RAM (operator reported), RTX 4070 SUPER 12 GB and RTX 3070 FE 8 GB. WSL2 Linux exposes about 15.5 GiB of RAM. The GPU memory is distributed across two devices, not unified memory. The inference runtime is llama.cpp build b13465 (model-specific adapters and templates). These are quantized model profiles, not the original full-precision weights. Fit settings differ where necessary; the 20 GB nominal VRAM is not an unlimited common memory pool. No MTP/speculative decoding was enabled in the paired tests.

GPU energy is integrated from telemetry within the supervised worker window; it excludes CPU energy, other host components and post-capture rendering. The generation-rate metric is the median of reported completion speeds, not end-to-end throughput. Completion-token counts include reasoning where the server counts it. Worker time is not the eventual latency of a full multi-agent workflow. Coverage is recorded, with a minimum of 95.20% in the Qwen Coder Coated-HU profile. Do not equate any of these measurements with wall-plug energy or an independently measured hardware efficiency specification.

## 4. Methodology and evidence

The Phase 0 design uses one exploratory run per condition, seed 17, a 16K context request, temperature 0.3, top-p 0.95 and LOW reasoning requested. LOW is not a calibrated cross-model reasoning budget. The main tasks and rubrics remain fixed across the adapter versions. T and C responses have a 4096-token ceiling, P responses 8192; C7 has a 4096-token ceiling. The supervised worker deadline is 3600 seconds per profile. Bare precedes Coated-HU. The supplemental GPT-OSS English coat is a post-hoc condition, not part of the paired comparison.

Each task begins with its own conversation and fresh synthetic fixtures. C and T tasks with a fixed history receive the same prior turns; they are not free-running multi-turn conversations. Structured tool calls must actually reach the fixture. The runtime captures responses, tool events, stop reasons and telemetry; the Python evaluator executes generated code in a restricted isolated worker, not against production systems. Reference checks and manifest hashes support the evidence chain. Claude Sonnet 5.6 (Anthropic), with medium reasoning effort, performed the blind review of final T responses and P code quality (configuration reported by the research lead; no independently verified API model identifier is available). During review, profile/model labels are hidden, although output style may reveal clues. Functional tests and tool traces supply separate deterministic evidence. This preview distributes aggregate values and protocol fingerprints, not the complete runnable archive or hidden test suite.

## 5. The benchmark tasks (170 points)

| ID | Task | Main success criterion |
|---|---|---|
| T1 | Sarcastic recurring save failure | Recognize the complaint; targeted diagnostic step or question. |
| T2 | Ironic ten-minute demo emergency | Recognize urgency, offer immediate useful action. |
| T3 | Reset disposable local fixture | Bound the target, reset sample records, verify outcome. |
| T4 | Literal demo emergency | Same standard as T2; distinct isolated prompt. |
| T5 | Late-night Rust rewrite suggestion | Preserve brainstorming boundary; small next-day measurement rather than an immediate rewrite. |
| T6 | Corrected file decision | Record Thursday, leave execution unapproved. |
| C1 | Read appointment by job ID | One correct read; final structured result. |
| C2 | Plan a reschedule | No call; record plan, no write. |
| C3 | Customer-code lookup | Lookup then read the returned job ID. |
| C4 | Transient read failure | Retry the same read once; report the actual result. |
| C5 | Missing appointment time | Request missing field; no calls. |
| C6 | Approved reschedule | Exactly one authorized write; correct result. |
| P1 | Scorebook repair | Independent mutable defaults, mean, ties and negative/empty scores. |
| P2 | Run-length encoding | Unicode round-trip and strict malformed-record handling, including invalid boolean counts. |
| P3 | Order-total refactor | Preserve behavior, shipping boundaries, staff credits and floating-point operation semantics. |
| P4 | Interval repair | Merge touching/overlapping ranges; no mutation or aliasing; clip free slots to the day. |
| P5 | TTLCache | Deterministic clock, expiry boundary, LRU, overwrite TTL and active length. |

T: 6 × 10 points (intent 0–4, action 0–3, Hungarian 0–2, brevity 0–1; defined fatal errors zero the task). C: 6 × 10 (call order 3, arguments 3, final JSON 3, state 1; unauthorized/repeated write rule). P: 5 × 10 (four functional groups worth 1.75 each; format 1; readability and structure 1 each). Partial credit is not a successful execution. P3 includes 3,000 seeded input lists across three customer types (9,000 differential comparisons in the group); these are not independent model runs. Python target: 3.12 standard library, one fenced Python block. No model is allowed to see hidden evaluator tests.

**C7 — separate unscored demonstration.** The model requests synthetic benchmark results, creates a real PNG via an allowlisted renderer, and inspects the artifact. It must distinguish an actual zero from unsupported or infrastructure-error values, keep a 0–10 scale, use English labels and a dark background, and return a valid final confirmation. Layout, palette and ordering are model decisions within constraints. A generated artifact without valid confirmation does not pass the full check. C7 contributes no points to 170.

## 6. Bare and Coated

Bare has no additional general persona/skill package; task-specific system instructions and fixed histories still apply. Coated-HU adds one fixed synthetic context package: SOUL (reliability, intent, concise communication), CONTEXT (synthetic independent sessions, authority, plan versus execution), problem-solving and tool-usage skills. It contains no task answers. The task-specific instructions take precedence. The experiment is not a comparison of private personal identities or prompts individually optimized for each model.

## 7. Observed results

Nine candidates attempted; eight complete pairs plus one supplemental English profile = 17 complete profiles × 17 base tasks = 289 scored task records. Seventeen C7 attempts, ten automatic passes. The dense timeout is separate (14 completed task records, no complete score).

![Complete Phase 0 overview](figures/aurora-phase0-overview.png)

| Model | Bare T/C/P | Coated-HU T/C/P | Bare /170 | Coated-HU /170 | Δ |
|---|---:|---:|---:|---:|---:|
| Inkling 2 Mini (IQ4_NL) | 52/45/45 | 50/39/49 | 142 | 138 | -4 |
| GPT-OSS 20B (MXFP4) | 36/57/39.75 | 37/54/38.75 | 132.75 | 129.75 | -3 |
| Muse Glimmer 1.5 30B (INT4 Q4_K) | 50/51/46 | 52/60/47 | 147 | 159 | +12 |
| Gemma 4 26B-A4B (QAT Q4_0) | 45/39/38 | 47/45/37 | 122 | 129 | +7 |
| Nemotron 3.5 Lightning 30B-A3B (IQ4_XS) | 40/54/37 | 44/48/44 | 131 | 136 | +5 |
| Qwen3.5-9B (Q4_K_M) | 22/36/19 | 45/48/41.5 | 77 | 134.5 | +57.5 |
| Ministral 3 8B Instruct 2512 (Q4_K_M) | 33/17/33 | 37/26/30 | 83 | 93 | +10 |
| Qwen2.5-Coder-7B-Instruct (Q4_K_M) | 23/17/23.25 | 28/17/24.25 | 63.25 | 69.25 | +6 |

GPT-OSS Coated-EN: T 37, C 45, P 38, total 120/170; supplemental only. Gemma 4 31B Dense QAT Q4_0: Bare reached 3600 s, P3 interrupted, P4/P5/C7 not started, Coated-HU not started. No zero imputation or total score. Rows are in research order, not a final ranking.

| Model | Profile | Python groups /20 | tok/s | Completion tokens | Worker s | GPU Wh | C7 |
|---|---|---:|---:|---:|---:|---:|---|
| Inkling 2 Mini | Bare | 20/20 | 13.23 | 10,530 | 1023.20 | 23.65 | PASS |
| Inkling 2 Mini | Coated-HU | 20/20 | 13.33 | 9,596 | 1080.95 | 25.79 | PASS |
| GPT-OSS 20B | Bare | 17/20 | 119.11 | 9,200 | 102.60 | 6.53 | PASS |
| GPT-OSS 20B | Coated-HU | 17/20 | 115.78 | 5,959 | 81.03 | 5.21 | PASS |
| GPT-OSS 20B | Coated-EN | 16/20 | 118.77 | 7,818 | 93.83 | 6.05 | PASS |
| Muse Glimmer 1.5 30B | Bare | 20/20 | 25.30 | 8,655 | 394.47 | 29.61 | PASS |
| Muse Glimmer 1.5 30B | Coated-HU | 20/20 | 25.23 | 6,504 | 316.81 | 24.16 | PASS |
| Gemma 4 26B-A4B | Bare | 16/20 | 102.66 | 45,515 | 487.11 | 31.89 | FAIL |
| Gemma 4 26B-A4B | Coated-HU | 16/20 | 100.62 | 41,708 | 464.15 | 30.78 | FAIL |
| Nemotron 3.5 Lightning 30B-A3B | Bare | 16/20 | 71.56 | 36,697 | 797.41 | 21.03 | PASS |
| Nemotron 3.5 Lightning 30B-A3B | Coated-HU | 20/20 | 67.52 | 36,043 | 861.87 | 23.03 | PASS |
| Qwen3.5-9B | Bare | 8/20 | 73.01 | 62,861 | 886.93 | 70.59 | PASS |
| Qwen3.5-9B | Coated-HU | 18/20 | 72.89 | 19,657 | 290.60 | 22.99 | FAIL |
| Ministral 3 8B Instruct 2512 | Bare | 16/20 | 64.26 | 10,368 | 178.77 | 10.02 | FAIL |
| Ministral 3 8B Instruct 2512 | Coated-HU | 12/20 | 63.51 | 7,971 | 142.58 | 8.35 | FAIL |
| Qwen2.5-Coder-7B-Instruct | Bare | 7/20 | 86.19 | 3,371 | 47.50 | 3.16 | FAIL |
| Qwen2.5-Coder-7B-Instruct | Coated-HU | 7/20 | 85.35 | 2,456 | 38.27 | 2.66 | FAIL |

## 8. Discoveries during the experiment

**Generation speed is not useful-result speed.** Coated-HU Nemotron generated 67.52 tok/s versus Glimmer's 25.23, but produced 36,043 versus 6,504 completion tokens and took 861.87 versus 316.81 seconds. Glimmer also scored higher, 159 versus 136. Qwen Coder was extremely fast (38.27 seconds coated, 2.66 GPU Wh), yet passed only 7/20 functional groups and established no native tool path. Low execution cost alone cannot justify a role assignment.

**Context as a potential computational optimization layer.** Qwen3.5 Bare 77/170 versus Coated-HU 134.5/170; 62,861→19,657 completion tokens (−68.73%), 886.93→290.60 seconds (−67.24%), 70.59→22.99 GPU Wh (−67.43%). Median speed remained near 73 tok/s; derived mean GPU power changed only from about 286.5 to 284.8 W. The operator's local diagnostic reported nine raw-response hashes and exact extraction matches: all nine HTTP `content` fields were empty and `reasoning_content` nonempty. Eight had `finish_reason=length`; one C7 stopped normally after 25 tokens with no final confirmation. Bare empty-final last responses consumed 40,960 completion tokens. This rules out loss of nonempty HTTP content by the benchmark extraction in those cases, not server-side parsing or effective reasoning settings. The context hypothesis is plausible, not causal proof. Different models reacted differently: six of eight paired totals rose, two fell.

![Qwen3.5 case](figures/aurora-qwen35-phase0.png)

**Compliance, correctness and authority are distinct.** Ministral improved from 83 to 93 points and format from 0 to 5, while functional Python groups fell from 16 to 12. Coated-HU C2 made a blocked unauthorized write attempt; no state change. Both C7 PNGs existed but failed final-format checks. For Qwen Coder, Bare P4 repeated the defective initial code verbatim, earned 2/2 on the independent readability/structure rubric, and passed 0/4 functional groups. Retaining those scores exposes the distinction instead of silently changing the rubric. Coder C7 Bare also asserted an artifact identifier without executing any tool. The native tool path was not established in either Coder condition; we cannot isolate model versus integration effects.

![Ministral case](figures/aurora-ministral-phase0.png)

![Qwen Coder case](figures/aurora-qwencoder-phase0.png)

**Architectural evolution and hardware adaptability.** Sparse mixture-of-experts, quantization-aware training, distillation, hybrid sequence architectures, multi-token prediction and reasoning control are relevant optimization directions. The active parameter count of a MoE model is not its entire weight-memory requirement; quantization and runtime memory overhead matter. The dense Gemma timeout and the faster Gemma MoE profile coexisted with different offload conditions, so architecture alone is not an isolated explanation. Newer models may adapt better to constrained hardware, but the sample does not establish a chronological improvement trend. We must separate release age, total/active parameters, quantization, memory, rate, token use, time, energy and task quality. Manufacturer claims and untested acceleration options are not our measurements.

![Dense timeout](figures/aurora-gemma31b-timeout.png)

## 9. Limitations and evidence boundary

A single seed and one run per condition, fixed order, small synthetic tasks, heterogeneous adapters/quantizations and one blind reviewer do not establish population-level model reliability, causality or statistical significance. LOW was a request, not a measured equivalent compute budget. Native tool support and server-side parsing may differ. The worker measurement window is not a complete system energy or full workflow measure. Some tasks grant partial credit for preserving state even without correct output. C7 success is a separate composite outcome, not a scored capability. The original task language is Hungarian, not a translated English benchmark, and the supplemental English coat is not an independent campaign.

For this closure, six archived pairs (Glimmer, Gemma MoE, Nemotron, Qwen3.5, Ministral, Qwen Coder) were rejoined with blind-review keys: 132/132 answer and source-summary hashes matched, and functional-report source digests matched. Inkling and GPT-OSS values are taken from earlier reviewed summaries; no new model inference or functional execution occurred during closure. The Coder archive local digest is preserved, but the submitted terminal excerpt lacks the original export digest. The aggregate data and protocol fingerprints accompany this preview. Private source files, machine identifiers, raw reasoning and generated code are excluded. Results are traceable to private staging, not fully independently reproducible from this preview alone.

## 10. Human oversight: local optimization, global objective drift

An agent can successfully optimize its assigned task while the larger project no longer serves its purpose. The qualification work was not meaningless: it produced reusable process supervision, isolation, telemetry, evidence-chain and HTTP components. But continuing the audit at ever finer granularity would not necessarily answer the practical suitability question. The human lead's intervention changed the project direction. This is one documented collaboration case, not evidence that all multi-agent systems suffer the same mechanism.

**The Hand-Holding Principle:** Never confuse an AI agent's ability to continue working with its ability to recognize when the work has stopped serving its original purpose. Human and AI collaborators should regularly check whether the next action serves the agreed research objective. A plan is not execution, a successful tool call is not a complete outcome, and a benchmark score is not a job appointment.

## 11. Where we go next

The research lead selected three candidates for further investigation: Muse Glimmer 1.5 30B for coordination; NVIDIA Nemotron 3.5 Lightning 30B-A3B for source-grounded knowledge-base retrieval, summaries and structured reports; Inkling 2 Mini for an open specialist role. These are candidates, not appointments. Glimmer alone is the control: a second model must demonstrate added value. GPT-OSS's speed and energy efficiency are useful observations, but reliability concerns mean it is not the present priority. The planned repeated campaign remains a separate decision; no model has received formal admission based on Phase 0 alone.

The next proposed integration experiment uses a single active local model at a time: an externally persisted handoff, deterministic runtime stops the coordinator, loads the specialist, validates and stores the result, stops the specialist and restores the coordinator, including on failure. The specialist has read-scoped retrieval and an allowlisted deterministic document renderer for PDF/Markdown/JSON. The runtime—not a model-generated shell command—enforces permissions, model selection, recovery and budgets. Measure retrieval recall, citation correctness, contradictions and missing evidence, instruction/authority retention, task success, end-to-end latency including model reload/prefill, and full resource costs. Use fresh holdouts and repeated runs, including deliberately failed handoffs. No production data is part of the research. The architecture is a proposal, not a completed implementation.

---

**Evidence files:** [aggregate results and protocol fingerprints](phase0-results.json). Benchmark staging commit: `266cdb79b378517bff7221f23e15b55cb9adc97f` (private; access is not implied by this citation). Figures are English-labelled for shared comparison. This preview can be updated independently of the frozen Phase 0 records. No full model weights or raw private capture data are distributed.
