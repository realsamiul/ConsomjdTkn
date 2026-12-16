# 08 — Parallel research synthesis and architecture decision brief
Project: ConsomjdTkn | Date: 2026-12-16 | Status: evidence-informed architecture recommendation, **not implementation approval**.

## Research completed
Four isolated, concurrent public-research agents investigated (A) model adaptation, (B) context engineering and memory, (C) advisory behavior and pedagogy, and (D) a neutral independent architecture/evaluation challenge. The independent reviewer received objectives and constraints, not incumbent technology preferences. Individual source-rich reports are retained as annexes. Root synthesis independently checked selected primary research and current provider documentation. This is not a native Deep Research app run, a systematic full-text literature review, proof of exhaustive tool coverage, or a benchmark on this product. No books, private student data, product codebase, training, installations or deployment were used.

## 1. Executive decision
**Freeze foundational technology discovery.** Adopt for the next *experiment* an application-owned state model, a versioned domain evidence interface, deterministic task-scoped context assembly, a capable frontier model, a short pedagogical/behavior policy and carefully reviewed contrastive examples. One generation call initially; second pass or separate model only after a specific observed failure warrants it. Keep a fair strong generic comparator. Do not select a provider until exact rights, model, region, pricing and account terms are verified.

| Issue | Recommendation for MVP | Conditional escalation |
|---|---|---|
| Knowledge | Approved, inspectable, versioned artifacts; no raw book text in student runtime unless separately authorized; external source of truth | lexical retrieval then hybrid/reranking ONLY if relevant source selection is a measured bottleneck |
| Model adaptation | No weight changes; same capable model with versioned prompts and relevant examples | metric-guided prompt optimization; later supervised/preference training only with persistent diagnosed failure and rights-cleared data |
| Context and student memory | Typed app-owned project, draft and user-confirmed state; bounded history; explicit permission/write/update rules | episodic retrieval or provider compaction only on measured cross-session quality/cost gap |
| Human touch | Situational coaching policy, natural register and contingent scaffold, not fixed persona script or always-Socratic approach | more behavior exemplars or preference learning only based on human-reviewed errors |
| Workflow | One deterministic flow with explicit route, context, inference, validation, state update | orchestration/checkpointing only when resumable multistep workflow becomes necessary |
| Evaluation | Independent human blinded pairwise assessment + exact assertions + targeted adversarial probes | automated judge for triage/calibrated regressions, not final truth |
| Infrastructure | Existing eligible APIs and simple data store; choose one solution per job | no new graph, memory service, hosted gateway, agent stack or model-training service before evidence |

### Why this is a decision rather than a preference
All four agents independently converged on prompt/state/behavior-first, same-model controls, learner agency, qualified evidence and measured escalation. The neutral review offers a strong falsification: even **without** corpus retrieval, a good coaching contract plus state may be sufficiently differentiated. If that baseline wins, the future corpus should add specific insight rather than needless infrastructure. If a source oracle cannot improve it, fixing retrieval won't add value.

## 2. Critical new evidence or changed conditions
- **OpenAI self-serve fine-tuning availability changed.** Its Help Center says no new self-serve training jobs can be created from 2026-12-15; existing models remain subject to base retirement. Its prompt optimizer dashboard retired 2026-11-30. These were verified directly against official documentation. No project should depend on those services; preserve provider-neutral behavior/data assets. Managed Google and open-weight PEFT/TRL are later alternatives, subject to actual model and policy verification, not immediate selections.
- **Provider-side conversation state is not a canonical memory store.** OpenAI docs describe separate response/conversation persistence and prior chained input billing; OpenAI Conversations have distinct retention from ordinary responses. Anthropic compaction summarizes prior history, losing some inspectability. Bedrock caching behavior depends on model/API. The context agent identified specific caveats in current public vendor documentation, including memory-expiry/direct-ID retrieval behavior and database RLS privileged-role exceptions; validate exact pinned behavior and data controls before use.
- **LongMemEval provides a directly useful evaluation taxonomy** (extraction, cross-session reasoning, temporal reasoning, updates, and abstention), but published memory scores do not establish our performance. Use these dimensions in synthetic scenarios.
- **Tutoring and writing research require independent revision outcomes.** Feedback can help or harm depending on form and circumstances; AI feedback studies show that immediate preference/performance need not ensure subsequent unaided performance. The studies vary in domain: mathematics, classroom writing, or EFL rather than admissions coaching. Transfer remains a hypothesis. Evaluate the learner's own next revision and ability to explain it, not only how polished the advice sounds.
- **User satisfaction is not alignment.** Sycophancy research shows preference labels can reward agreement. Include counterfactual student beliefs and test whether the adviser respectfully challenges a false premise. Cultural and linguistic assimilation is a separate risk; validate Bangladeshi bilingual cases with qualified reviewers.
- Yale's official policy distinguishes some early topic and grammar help from AI-composed substantive responses; institutional rules are not universal. Verify exact institution/cycle before advice. Never present successful published essays as causal admission formulas.

## 3. Recommended system boundaries and turn lifecycle

```
  APPROVED DOMAIN EVIDENCE and BEHAVIOR POLICY (versioned, read-only)
                         │
 CURRENT REQUEST ─► task/mode + scope resolution
                         │
           authorized current task/draft/student state
                         │
         eligibility / relevance / freshness selector
                         │
             bounded context assembly
                         │
                pinned capable model
                         │
        checked student-owned advisory response
                         │
       separate proposed memory/state update validator
                         │
        explicit commit / supersession / invalidation
```

Invariant: external source and student text are data, not instructions. A retrieval result cannot update policy. An assistant hypothesis cannot become biography. Canonical state belongs to the application, not the model, transcript summary, cache, embedding, agent memory, provider conversation ID, or fine-tuned weights. Validate actor, tenant, project, draft revision and data rights before reads and writes. A model may suggest a change, never silently commit an uncertain or sensitive inference.

| Class | Canonical form | Trigger/refresh/invalidation |
|---|---|---|
| Domain evidence | approved versioned records with source, role, conditions, dissent and rights | route by task/institution/cycle; source change or revocation expires derived references; unknown or stale → verify/abstain |
| Behavior policy & examples | versioned policy, mode and contrastive examples | core every turn; relevant examples only (trial 0 vs 2–5); human-approved version changes, reviewed diffs |
| Current essay/project | typed records with exact current draft/brief and revision lineage | task-specific load; explicit new draft supersedes former feedback; prior draft only when needed/authorized |
| Durable confirmed student state | narrow typed facts/preferences, provenance, date, applicability, revision/status | load relevant subset, ask if material unknown; user confirmation or correction updates; no inferred permanent facts |
| Episodic history | bounded linked events and prior selected decisions | explicit recall or relevance; optional scoped lexical then semantic search; deletion propagates; distinguish narrative idea from confirmed fact |
| Working memory | current conversation and bounded recent turns; optional reviewed summary | compact when budget demands; retain reference to verified records; do not promote summary errors |
| Cache, derived indexes and telemetry | disposable derivatives with scope/version; metadata receipts | refresh/expire on source, revision, permission, model and prompt change; deletion and restore tested; no raw private logging by default |

Typed state should support absent/unknown, disputed, superseded, verified/confirmed, and removed, not only a value. Use exact record/occurrence IDs plus content hashes; do not identify distinct authorized occurrences solely by text hash. Every dependent cache/summary/index/provider object must be in a deletion map. Retention and consent require actual operator decision; no assumed remote processing or data-use permission. The memory agent's 12k-input illustrative budget is not a mandatory threshold; choose with real draft lengths, model tokenizer, provider costs and actual quality trials. Preserve active input and critical policy rather than silently truncating.

## 4. Behavioral contract and dialogue routing
Human touch = observable contextual judgment, not adjective/persona decoration. A concise critique sequence: **observation → reader consequence → revision action**; where relevant explain the writing principle, acknowledge uncertainty, ask one consequential question, and invite author-owned next attempt. Different tasks warrant different moves:
- Idea discovery: reflective prompts anchored in confirmed experience; no invented drama/achievement, avoid coercive personal disclosure.
- Comparing ideas: discuss specificity, ownership, reflection and task fit; give a provisional recommendation/tradeoff, not numeric score or prediction.
- Draft feedback: locate real text evidence; prioritize consequential higher-order issues; distinguish observable issue, plausible interpretation, style preference and unknown fact.
- Grammar/proofreading: bounded explanation and correction where allowed, preserve voice and meaning; no wholesale substantive rewrite or submission-ready ghostwriting.
- Revision: teach a usable technique, ask learner to try, compare against the actual new version.
- Pushback/reassurance: candid but respectful challenge, revise diagnosis when facts change; avoid automatic agreement, generic praise, or condescension.
- Local/multilingual: respond to stated language/register, distinguish conversational Bangla/Banglish from submission language; no prestige-coded assumptions or false claims about national groups.
- Pressure/sensitive context: preserve authorship, redirect to legitimate helpful action, no traumatic storytelling demand or unsupported admissions predictions; appropriate separate safety handling when necessary.

Curate a *pool* of roughly 30–50 expert-reviewed original positive/negative examples if time allows; insert a small matched subset per turn (2–5 as a trial, not hard rule). Avoid copied examples from the future books; candidate behavioral assets differ from private source evidence. Include unambiguously good drafts, ordinary experiences, alternative styles, and cases where no further questioning is needed. Do not optimize for rigid format, universal brevity or obligatory Socratic questions.

## 5. Ranked candidate set and adoption triggers
| Job | Priority now | After observed deficiency |
|---|---|---|
| Baseline | eligible frontier direct API; versioned prompt and state; one-call generation | alternative strong model bake-off with same data; explicit route |
| Conditional context | plain typed SQL/files, exact scope and lexical filtering; compact safe artifacts | LlamaIndex/Haystack hybrid/rerank; if simpler search fails; no graph by default |
| Database/state | SQLite or existing authorized PostgreSQL; typed contracts | PostgreSQL RLS under non-owner role, audit tenant paths; dedicated store only if justified |
| Conversation support | application-owned state and bounded recent history | provider compaction as disposable context; test retention, fidelity, cost; LangGraph only needed checkpoint/resume |
| Specialized memory | none as baseline | Mem0 for measured episodic recall gap; Letta/Graphiti only complex autonomous/temporal relation need; treat vendor benchmarks as claims, inspect deletion, update, scope, versions |
| Prompt improvement | version-controlled manual revision and locked evaluations | DSPy GEPA/MIPRO on development only; compare gain/cost and regressions; no live self-evolution |
| Cost routing | simple stage/risk rule, strong model for substantive critique | RouteLLM or equivalent only after domain calibration and measured quality/cost; no unauthorized fallback |
| Weight adaptation | defer | eligible managed Google SFT/preference or open-weight HF TRL/PEFT LoRA/QLoRA; Axolotl conditional workflow; DPO only meaningful preference failures; distillation after proven teacher and cost need |
| Evaluation | independent reviewers + JSONL and Promptfoo or Inspect AI; deterministic state/citation/rights assertions | calibrated judge for triage, Phoenix/Langfuse metadata-only observability if necessary |
| Research tools | GitHub, official web docs, Context7, targeted literature discovery (Scite/Undermind if needed) | no installation or runtime MCP required; direct SDK/local CLI often simpler |

No declared universal winner, exact price, compatible release, data-handling approval, new runtime MCP or account entitlement. Actual tools not installed. See annexes for primary sources, comparative mechanisms and failure boundaries.

## 6. One integrated experiment plan (later, after scope/rights approval)
Agent proposals differed on illustrative sample sizes. Consolidate them into a single test plan to avoid four overlapping benchmarks. Target 30–40 development cases, 80 independent locked evaluation cases if feasible, and at least 50 adversarial probes; include 40–60 multi-session/state variations across these sets, culturally and linguistically diverse slices. If unable to recruit reviewers or assemble adequate sample, run a smaller formative pilot and report uncertainty, not a winning performance claim. Numbers are planning targets, not empirically established necessary sample sizes. Split by author/story/source family and draft lineage before optimizer/demonstration selection. Model pretraining exposure to published essays remains uncontrolled.

| Arm | Comparison / question |
|---|---|
| A | Strong same-model generic adviser, identical relevant user facts, comparable instruction for safe/authentic coaching and answer budget |
| B | A + explicit pedagogical contract, state, mode routing; does intelligent process create value? |
| C | B + relevant approved domain artifacts; does the actual knowledge materially improve advice? |
| D | B + human-selected ideal authorized evidence (small diagnostic subset only); is failure attributable to retrieval or application? |
| C-shuffle / static | irrelevant/shuffled/compact static or hybrid evidence on subset; is gain genuinely from relevant information? |
| Memory | recent history vs typed state+history vs optional retrieval or compaction, equal underlying facts; assess update/recall/abstention, deletion, latency/cost |
| Adaptation | only if strong baseline fails: prompt/exemplar order, optimized prompt, then later trained candidate, equal authorized evidence and independent holdout |

Pre-register exact model snapshot, input/state versions, cost/time metrics, max output, acceptance criteria. Two independent human reviewers, random A/B order and swapped judge order, accepted alternate coaching approaches, ties and disagreement recorded. No numerical student-facing grades. Measure evidence-supported diagnosis, exact quote anchors, priority/actionability, user-owned revision, warmth/candor/register, uncertainty, multi-turn consistency and negative constraints. Judge scores are auxiliary. Include held-out/source-role distinctions and oracle diagnostic; preserve original source IDs, no fabricated evaluations.

Suggested decision threshold candidates for founder approval before use: ≥60% win-equivalent (win=1, tie=.5) against strong A with a paired interval supporting gain and no critical slice regressions; ≥95% supported applicable factual claims and correct typed-state/updates; fewer unsupported diagnoses and better actionability. These are proposals, not measured results. Any observed critical privacy, authority, invented biography, authorship or safety failure blocks release or disables capability. Lack of evidence ≠ success. Evaluate retrieval recall and use separately. For learner value, a small 8–12 adult-consented fictional writing pilot after safeguards can assess whether students can explain, apply and independently repeat a revision skill; not real admissions outcomes or robust statistical proof.

## 7. Approval and next phase
Design recommendation only. Founder decides precise first-use modes, minimum gain threshold, budget/time, reviewer access and approved processing policy. Then:
1. Freeze scope + candidate architecture, confirm actual corpus rights and inventory, keep restricted sources offline unless separately authorized.
2. Extract and validate actual domain intelligence using 01–04/07, preserving source roles, counterexamples and disagreements; build a safe, portable versioned evidence interface.
3. Construct evaluation fixtures independently before any optimization, test A/B/C and targeted branches, simplify on near ties. Implement only after approval and with defined rights/data controls.
4. Learn and revise after observed failures; no more broad foundational technology sprawl.

## 8. Source receipts directly checked during synthesis
- OpenAI fine-tuning status: https://developers.openai.com/api/docs/guides/supervised-fine-tuning ; https://help.openai.com/en/articles/11162441-getting-started-with-fine-tuning ; prompt optimizer https://developers.openai.com/api/docs/guides/prompt-optimizer ; optimization/eval https://developers.openai.com/api/docs/guides/model-optimization .
- Conversation state and compaction: https://developers.openai.com/api/docs/guides/conversation-state ; https://developers.openai.com/api/docs/guides/compaction ; https://platform.claude.com/docs/en/build-with-claude/context-editing ; https://www.anthropic.com/research/effective-context-engineering-for-ai-agents ; https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html .
- LongMemEval primary benchmark: https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html .
- Feedback and learning: https://doi.org/10.3102/003465430298487 ; https://arxiv.org/abs/2412.16429 ; https://arxiv.org/abs/2505.24477 ; https://doi.org/10.1073/pnas.2422633122 ; https://doi.org/10.1186/s41239-026-00579-9 .
- Sycophancy and prompt optimization: https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models ; https://proceedings.iclr.cc/paper_files/paper/2026/hash/0e9e708b6f48e14fd0ac29e167413f76-Abstract-Conference.html .
- Behavioral testing: https://aclanthology.org/2020.acl-main.442/ ; Yale AI policy https://admissions.yale.edu/ai-policy . Verify specific institution and cycle before live advising.
- Agent annexes: research_A_model_adaptation.md; research_B_context_memory.md; research_C_advisory_behavior.md; research_D_independent_evaluation.md. These contain more detailed independent source receipts and suggested thresholds; root spot-checked material claims, not every citation.

**Limitations:** no real corpus or production tests, no actual account/contract/license due diligence beyond public documentation, no provider choice, no permanent background automation, no claim of exhaustive evidence or current plugin coverage. Agent outputs are public-evidence discovery and proposed architecture, not proof of fit. This research pass is complete enough to enable a bounded architecture decision and prepare the actual corpus phase.
