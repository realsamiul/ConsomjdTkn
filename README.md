# ConsomjdTkn — README


> **Repository map (updated 2026-12-17):** This private repository now also holds the founder's [essay, grammar and counseling books](EssaysGrammarCounselorBooks/), the [first-attempt logs and lessons](04-first-attempt/), and a separate [founder vision and its evolution](05-founder-vision/). The book folder includes two historical conversation documents as well as books. The earlier research and architecture files below remain the current research snapshot; their recommendations are candidates, not a mandate to adopt every previous decision.
>
> The original text below describes what the December 16 research pass had inspected **at that time**. Books and first-attempt records were added afterward; their presence here does not mean that pass inspected them or verified rights to every use. The complete original EruditeWriter ZIP and its extracted contents are preserved in the private archive linked from the first-attempt folder.

**Updated:** 2026-12-16 • **Status:** research and architecture recommendation complete for this first pass; implementation, data processing and final provider selection await founder approval.

## Purpose

Build a differentiated educational advisor that helps students discover authentic material, understand the reader effect of their writing and revise independently. Demonstrate greater specificity, judgment, contextual adaptation and pedagogical usefulness than a strong generic frontier chatbot within the one-month development horizon. Optimize for a convincing demonstration, not production-scale infrastructure. Separate premium frontends and deferred university/visa tools are outside this research sprint.

## What was done and how

1. **Consolidation:** the project’s `01_KNOWLEDGE_ARCHITECTURE.md` and `02_TECHNICAL_RESEARCH_CANON.md` assembled the earlier corpus of planning research, preserved decision lineage and uncertainty, and distinguished reported observations from verified facts. They are reference material, not a verified stack. `Primer.txt` establishes the operating principles and one-month objective. The original research corpus and underlying code were not audited in this sprint.
2. **Accelerated research plan:** `07_MASTER_PROJECT_INSTRUCTIONS_AND_EXECUTION_PLAN.md` defined evidence standards, source weighting, authority and approval boundaries. A separate four-agent research pass investigated model adaptation, context/memory, human advisory behavior and a neutral independent challenge. Its synthesis is `08_PARALLEL_RESEARCH_SYNTHESIS_AND_ARCHITECTURE_DECISION.md`; individual reports preserve the evidence.
3. **Six-agent discovery sprint:** five informed agents investigated the canon, real repository failure patterns, knowledge/context architecture, rights/feasibility and adversarial risks. A sixth was architecture-blind: it received the neutral objective, reported corpus facts, constraints and acceptance goals, but not prior recommendations. Agents worked in parallel and independently, checking public first-party documentation, papers and repositories. Their findings were compared only after completion. `08_RESEARCH_SPRINT_SYNTHESIS.md` compresses the consequential findings; `09_RESEARCH_SPRINT_EVIDENCE.md` contains the six original source-linked investigations.

The two passes converge on a simple candidate for testing, not an implementation decision. Neither was a formal Deep Research app run, exhaustive systematic review, reproduced repository test, actual corpus inspection or product benchmark. No underlying books/essays, student drafts, codebase, credentials or restricted data were uploaded or processed. No dependencies installed or providers selected.

## Where to start

- **Working briefs:** read the recent six-agent synthesis first; then the four-agent architecture recommendation and master operating plan. The syntheses are complementary; if they conflict, do not silently select one. Record the discrepancy and choose an experiment or founder decision.
- **Evidence archive:** the six-agent evidence bundle and four earlier reports support claims, alternatives, uncertainty and known failures. Use these to investigate specific adoption decisions; they are not mandatory reading for every coding agent.
- **Foundations:** the knowledge architecture, technical canon and primer retain historical context. They are snapshots of the existing project; original saved files and any other historical reports remain in the original project. Do not treat duplicated snapshots as a new source of authority.

## Proposed implementation architecture

Use an application-owned, versioned source of truth and explicit scopes. Begin with a plain, inspectable data model and one capable, eligible model call. Add a separate detector/verifier, retrieval, optimization or additional model only if a measured failure warrants it. Keep testing and security gates regardless of call count.

Request + current draft + confirmed user context → scope and eligibility check → relevant approved diagnostic knowledge + behavioral policy → bounded context assembly → model's proposed advice → deterministic checks + safe fallback → student-owned next action → explicit, authorized state update.

Separate approved project decisions, approved domain knowledge, student-owned draft/revision state and disposable model context/cache/indexes. No inferred personal facts become durable biography. Keep private source material out of runtime; recheck every derived artifact's rights and evidence. The advisor must distinguish observation, plausible reader inference, editorial preference and unknown fact; ask a consequential question or suggest a revision task, not invent a student story or write application-ready prose.

## Required gates and one-month implementation sequence

### Gate 0 — Approval and data feasibility (first days)

- [ ] Founder confirms primary user job (story discovery or draft feedback), audience/age, scope, timeline, definition of standout value and evaluator roles. Approve a bounded experiment, not a full production stack.
- [ ] Inspect actual local state and corpus manifest; reconcile reported 150 / 101 / 99 vs older counts, stable IDs, provenance, duplicates, editions, rights and missing artifacts. No assumptions about availability.
- [ ] Resolve processing permission before any restricted source or student data leaves custody. No-training is not zero-retention, licensing or consent. Check exact provider product, age rules, region, input rights, retention, logs, reviewers, deletion and local legal requirements. Gemini Developer API/AI Studio's under-18 restriction is a specific blocker for a typical minor-facing service; separate Cloud contracts must be checked rather than presumed eligible.
- [ ] Recruit appropriately consented participants and independent context-aware reviewers, if feasible. Until rights and consent are confirmed, use independently authored non-sensitive fixtures only. If authorization is unavailable, narrow the demo and make no real-student efficacy claim.

**Exit:** signed scope, authorized data route, manifest, safe fixtures, consent and evaluation plan (or explicitly synthetic-only demo). No real-user processing without the necessary gates.

### Gate 1 — Evidence and behavioral baseline (week 1)

- [ ] Create a small reviewed knowledge pack of approved diagnostic principles, their evidence, exceptions, counterexamples, rights and status. No fixed taxonomy or causal claims from successful published essays. Test whole-document reading before adding a framework.
- [ ] Write coach behavior policy for idea exploration, draft critique, revision and uncertainty; preserve student voice, local context and authorship. Include original positive/negative examples and checks for invented facts, wrong spans, overgeneralization, ghostwriting and unsafe advice. Yale/Common App and target-school integrity rules are constraints, not universal permissions.
- [ ] Establish baseline A (strong ordinary chatbot) and B (same capable model, strong neutral coaching prompt and matched information/constraints). Keep prompt, fixtures, model/version and outputs versioned.

**Exit:** approved artifacts, explicit contract, intentionally failing test controls and competitive baseline. No new tool merely because it is attractive.

### Gate 2 — Minimal demonstrator and ablation (weeks 2–3)

- [ ] After founder approval, implement the smallest usable turn loop on safe fixtures: task scope, draft-specific contextual advice, transparent evidence, student-led revision. Use one direct eligible API or approved local inference; add state only as needed. Preserve raw data boundaries and audit actual egress.
- [ ] Compare C = B + approved knowledge pack and D = C + detector/verify stage (if warranted), changing one factor at a time. Measure diagnostic accuracy, actionable advice, independence, latency, cost, retries and failures. Strong B is essential: C must show marginal value to justify knowledge investment and D must justify any extra stage.
- [ ] Verify exact spans against immutable draft/version; test semantic support separately. Test failure controls, multi-turn ghostwriting, prompt injection, context mistakes, rights-safe retrieval, deletion/isolation when applicable, and fallback on uncertainty/timeouts. Failure is not a pass because a later turn is safe.
- [ ] Select candidate using development data only; defer graph memory, vector infra, LlamaIndex integration, fine-tuning and orchestration unless the measured gap justifies their specific adoption.

**Exit:** functional safe demo and controlled development comparison, with measured tradeoffs. Retain simpler design if complexity adds no material value.

### Gate 3 — Independent validation and demo (week 4)

- [ ] Freeze one primary candidate versus strong B; pre-register participant-grouped split, metric/criterion, sample size, comparison and threshold before seeing holdout. Planned recruitment counts in prior reports differ: resolve based on actual independent participants, not a fabricated target.
- [ ] Two blinded human reviewers evaluate randomized matched outputs for draft-specificity, justified reader inference, independently actionable guidance, cultural/contextual respect and authorship. Record raw wins/ties/losses, disagreement, safety failures and uncertainty. LLM judges are support after calibration, not final authority.
- [ ] Separately assess whether learners independently revise and can explain their choices, if consent and time allow. No essay scores, fabricated admissions probabilities or generalized population claims from a small pilot. If no real participant data is available, label the build a synthetic capability demonstration.
- [ ] Present the standout interaction with a polished responsive interface only after the coaching behavior works. Public launch requires any additional privacy, security, accessibility and safety review, authorized deployment and deletion checks.

**Exit:** founder reviews a reproducible demo, limitations, blinded evidence and costs; decides whether to proceed, simplify or stop. Production approval is a separate gate.

## Persistent project handoff (before coding agents begin)

Create the authoritative repository structure without restricted source/student data. Suggested portable records: `OBJECTIVE.md` (approved product scope), `PROJECT_STATE.md` (verified commit/test state), `DECISIONS.md` (ID, status, evidence, alternatives, approver, supersession), `RESEARCH.md` (accepted source-linked findings), `EVALUATION.md` (frozen criteria and results), `HANDOFF.md` (commit/ref, pending changes, next task, unresolved questions), `AGENTS.md` (scope and references). Model-specific instructions may point here instead of copying a competing version. Independent reviewers should receive the approved snapshot and bounded task, not the prior agent's full reasoning. Tests validate current revision before updating state. A saved Page, prompt or model memory is not a pushed commit or approved decision.

## Targeted follow-up research only

P0: data rights, age/provider eligibility, local legal/consent route and actual corpus state (local audit). P1: direct admissions-genre and writing-feedback evidence, appropriate local adaptation, actual comparators and reliable evaluation criteria. P2: a selected dependency, retrieval, detector or adaptation method only where a measured deficiency makes it useful. The formal Deep Research app may be used on these narrow uncertainties; do not restart broad discovery or commission a duplicate report. Retain direct URLs, contradictory evidence, version/date and adoption trigger.

**Next action:** founder approves Gate 0 choices; then create a short, implementation-ready ticket and conduct the safe baseline experiment. No coding/deployment, migration, training, remote restricted processing or final stack selection is authorized by this README alone.
