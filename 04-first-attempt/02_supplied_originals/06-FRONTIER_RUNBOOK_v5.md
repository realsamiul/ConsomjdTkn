# Frontier Runbook v5: Kimi K3 pass, then Sonnet pass, then everything after

Built from: the final Sonnet plan (EruditeWriter check, Stages 0–6, endpoint plan), the Compendium (Regime 1: qualitative corpora, atomic essays, no fixed chunking, emergent coding, independent judge, offline G corpus), and the Master Technical Reference v4.

Placeholders you fill once in `RUN_CONFIG.yaml`: `KIMI_K3`, `SONNET`, `LUNA` (workhorse), `HYDROGEN` (Gemini), `FAST_GEMINI`. I cannot verify any live slug. Agents must list live slugs in Step 0.4 and write them into the config.

---

## A. Conventions every agent inherits

**Fixed invariants (an agent may never weaken these; stop and ask instead)**
1. Class G text never leaves `private_work/` or `corpus/` except through a provider cleared in `COMPLIANCE_GATE.md`.
2. No scores, no corpus percentages or "N of M" shown to students. No ghostwriting.
3. Every shipped artifact passes the leak guard and a human approval.
4. Real holdout drafts stay outside the repo.
5. Judge family is never the family that produced the output being judged.

**Environment template (each step below states its own)**
- `cwd`, `read`, `write`, `network` (which hosts), `secrets` (env var names only), `tools`, `spend cap`.
- Every model call logs a manifest row to `runs/manifest.jsonl`: `step, model_slug, prompt_sha256, input_sha256s, seed, temperature, tokens_in, tokens_out, usd, output_sha256, ts`.
- Scripts are idempotent: rerun with the same inputs gives the same output hash or a logged reason.

**Nudges toward world-class (not rules)**
- Write the verifier and tests before the first model call.
- Deterministic check wherever possible; an LLM only where semantics demand it.
- Read 20 raw outputs by hand before changing a prompt. Keep `DECISIONS.md`.
- Prefer the simplest thing that clears the gate.

**Stop-and-ask triggers (all agents):** a gate would need weakening; provider terms unclear; spend over cap; verifier survival under 70%; any Class G path outside the sandbox.

---

## B. Stage 0: Harden (about half a day)

| Step | Actor | Environment | Action | Gate |
|---|---|---|---|---|
| 0.1 | Coding agent (LUNA or Claude Code) | cwd `EruditeWriter/`; read all; write `scripts/`, `corpus/batches/`, `source_map.json`; network none | Re-batch: shuffle essays within each batch, replace IDs with random opaque IDs (`e_7f3k2q`), keep the same 5 stratified batches. Extend `source_map.json`: `opaque_id -> {old_id, source, had_commentary, batch}`. This file is never shown to any model. | `grep` of batches finds no source name, no old ID; order not source-sorted |
| 0.2 | Coding agent | same | Fix leak-guard proper-noun list: capitalized tokens seen mid-sentence only; drop any whose lowercase is common English. Compact hashes to truncated 8-byte sorted file (about 2 MB). Unit tests: clean card passes; pasted essay sentence fails; paraphrase test documented as a known gap. | Tests green; false positives on 20 sample cards at most 1 |
| 0.3 | You | terminal | `git init`; confirm `git status` shows no private paths. Decide how hashes reach Vercel without git. | Clean status |
| 0.4 | You + agent | `COMPLIANCE_GATE.md` | For KIMI_K3, SONNET, LUNA, HYDROGEN: record training-on-data terms, retention, region, and whether Class G essays and books may be sent. Kimi via Alibaba trial needs special attention. Also record source of each EPUB (one is a `vdoc.pub` copy) and the edition of *Elements of Style*. List live model slugs. | Signed per provider. No signature, no calls to that provider |
| 0.5 | Coding agent | `scripts/ledger.py` | Cost ledger plus hard cap per provider; every call refuses when cap would be exceeded. | Cap test passes |
| 0.6 | Coding agent | `scripts/manifest.py` | Manifest writer from section A. | Rerun reproduces hashes |

---

## C. Stage 1: Frontier induction

**Shape:** Python verifier first. Then **Pass K (Kimi K3)**. Then Python verify. Then **Pass S (Sonnet)**, blind to Pass K. Then Python verify and agreement. Then Sonnet reconcile and synthesize. Then a third-family audit. Then your approval.

Why a third-family audit: Sonnet reads and synthesizes, so Sonnet cannot also judge. LUNA or HYDROGEN audits.

### 1.0 Verifier and normalizer (eval-first, no LLM)

- Actor: coding agent. Env: cwd `scripts/`, write `scripts/verify.py`, `tests/`. Network none.
- `normalize(text)`: NFKC, straighten smart quotes and dashes, collapse whitespace, strip ZWJ/ZWNJ, lowercase, remove space-before-punctuation artifacts (e.g. `onsen ,`).
- `verify(output_json, batch_files)`: for every quote, require the normalized quote to be an exact substring of the normalized body of the stated `essay_id`. Emit per-mechanism `verified_quotes`, drop failures, compute survival rate.
- Property tests: smart quotes, ZWJ, Bangla conjunct variants, trailing whitespace.
- Gate: tests green; deliberately corrupted quote is rejected.

### 1.1 Pass K1: AO lens (Kimi K3, 1 call)

- Env: cwd `private_work/pass_k/`; read `corpus/research/ao_sources/` (the Clark file and other AO material); write `lens_ao.json`; network: Kimi endpoint only; cap: set in ledger.
- Prompt (task last, material first):

```
<role>You are reading admissions-officer sources to extract how readers actually judge essays.</role>
<sources>{{AO_SOURCES_WITH_IDS}}</sources>
<task>
Extract the reading behaviors, deal-breakers, and signals of quality that admissions readers describe.
Rules:
- Every item must carry 1 to 3 verbatim quotes (max 40 words each) with source_id.
- Mark each item as stated_by_reader (a reader said it) or inferred (you concluded it). Prefer stated_by_reader.
- No statistics about essays in general. No advice to students; this is a lens, not a coach.
- If a source is promotional or from students rather than readers, set source_type accordingly.
Return ONLY JSON: {"items":[{"id":"ao_01","claim":"...","kind":"signal|dealbreaker|reading_behavior","basis":"stated_by_reader|inferred","quotes":[{"source_id":"","quote":""}]}]}
</task>
```
- Gate: verifier survival at least 80%; keep only items with at least 1 verified quote.

### 1.2 Pass K2: Craft lens (Kimi K3, 1 to 2 calls)

- Same environment shape; reads `corpus/research/craft/`. Same prompt pattern with `kind: principle|pitfall|revision_move`, quotes from the craft text. Check the Williams file is complete before running (20.8k words looks short for five lessons).
- Gate: survival at least 80%.

### 1.3 Pass K3: Essay reading (Kimi K3, 5 parallel calls, one per batch)

- Env: cwd `private_work/pass_k/`; read `corpus/batches/batch_0N.md` only; write `pass_k_batchN.json`; network: Kimi only; no access to `source_map.json`, commentary, tags, or other readers' output.
- Settings: temperature 0 to 0.2, JSON-only output; if thinking mode exists, enable and keep only final JSON. Instruction text goes after the essays. Test one batch first and compare against 3 batches' worth of hand reading.
- Prompt:

```
<essays>
{{BATCH_ESSAYS: each as <essay id="e_xxxxxx">body</essay>}}
</essays>
<task>
You are reading 30 admitted college essays with no other information. Induce RHETORICAL AND CRAFT MECHANISMS: concrete moves a reader could detect in a draft (for example how a specific detail is used, where the reflection is placed, how a turn is earned).
Do NOT produce plot archetypes, topics, or themes (no "overcoming adversity", "family sacrifice").
Rules:
1. Propose 8 to 15 mechanisms for this batch. Stop earlier if you run out of real ones.
2. Each mechanism needs 3 or more evidence quotes from at least 3 DIFFERENT essays. Quotes are verbatim, copied exactly, max 40 words.
3. For each mechanism state: name (3 to 6 words), description (one sentence a student could act on), what presence looks like, what absence looks like, and one way it commonly goes wrong.
4. Do not state how common a mechanism is.
5. For each essay, say whether you recognize it as a published or famous essay (recognized: true/false). Do not use outside knowledge of any essay in your reasoning; if you do recognize one, say so and ignore what you remember.
6. Do not guess the source, school, or year of any essay.
Return ONLY JSON:
{"batch":"{{BATCH_ID}}","recognized_essay_ids":[],
"mechanisms":[{"id":"","name":"","description":"","presence":"","absence":"","failure_mode":"","evidence":[{"essay_id":"","quote":""}]}]}
</task>
```

### 1.4 Verify Pass K (no LLM)

- Run `verify.py` on `pass_k_batch*.json` and the two lenses.
- Gates per batch: survival at least 70%; a mechanism is kept only if at least 3 verified quotes from at least 3 distinct essays remain. Below 70% survival is a stop-and-ask, not a silent drop.
- Output: `pass_k_verified.json`. Record `recognized_essay_ids` rate; if over 25% of essays are recognized, flag memorization risk in `DECISIONS.md`.

### 1.5 Pass S1: Sonnet blind read (5 parallel calls)

- Env: cwd `private_work/pass_s/`; read `corpus/batches/` only. **No read access to `pass_k/`.** Enforce with a separate directory and a separate API key or process. Network: Anthropic endpoint only. Write `pass_s_batchN.json`.
- Settings: temperature 0 to 0.3. Use the same batches in the same order. Wrap in XML tags (Sonnet reads them well); give the same schema.
- Prompt: identical task and rules to 1.3 with two changes. Put the task before the essays inside `<instructions>` and repeat rules 1 to 3 after `</essays>` as a reminder. Do not mention Kimi or any prior reader. Keep the output schema identical so the two passes compare mechanically.
- Verify with `verify.py`, same gates. Output `pass_s_verified.json`.

### 1.6 Agreement and replication (mostly deterministic)

- Env: coding agent, `scripts/agree.py`, no network for the deterministic part.
- Step a (deterministic): compute, for every Kimi mechanism and every Sonnet mechanism, the overlap of their verified `essay_id` sets and of quote spans. Candidate match if essay-id Jaccard is at least 0.3 or any quote span overlaps.
- Step b (LLM, only for borderline pairs): ask LUNA or HYDROGEN "do these two mechanisms describe the same detectable move? yes/no/partial" with both descriptions and quotes, labeled X and Y in random order. A third family, so it is neutral to the readers.
- Step c (deterministic): merge matched mechanisms into candidate cards. A candidate is kept only if (1) both readers found it, and (2) its verified quotes come from at least 3 of the 5 batches. This replaces corpus percentages with a replication rule.
- Output `candidates_v0.json` with `readers: [kimi, sonnet]`, `batches_seen`, `verified_quote_count`, and a `disagreements.json` of single-reader mechanisms for your review.

### 1.7 Sonnet reconcile and synthesize (1 call, plus 1 retry)

- Env: cwd `private_work/synthesis/`; read `candidates_v0.json`, `lens_ao.json`, `lens_craft.json`. Network: Anthropic only. Write `diagnostics_v0_draft.json`. Never sees raw essays.
- Prompt:

```
<inputs>
<candidates>{{candidates_v0}}</candidates>
<ao_lens>{{lens_ao}}</ao_lens>
<craft_lens>{{lens_craft}}</craft_lens>
</inputs>
<task>
Turn each candidate into a diagnostic card a coach can use on a student draft. 12 to 18 cards maximum; merge near-duplicates, never invent a mechanism that is not in candidates.
Each card: id, name, detect_prompt (one sentence: what to look for in a draft, written so a model can find an exact span), polarity_notes (strength / weakness / missing: what each looks like), student_facing_question (one question, not advice), common_failure, ao_support (ao item ids that support it, or []), craft_support (ids, or []), and empty fields locale_notes, contrast_evidence, anti_pattern_source.
Hard rules:
- No essay anecdote, character, place, or object from any specific essay may appear. Describe the move abstractly.
- No frequencies, no percentages, no "most essays".
- No scores or grades.
- Keep each card under 120 words.
Return ONLY JSON: {"cards":[...],"dropped":[{"candidate_id":"","reason":""}]}
</task>
```
- Gate: each card references only candidate IDs that exist; leak guard passes; mark file `known_limit: anti_patterns come from craft sources and Bauld, not from weak real drafts`.

### 1.8 Third-family audit (LUNA or HYDROGEN, 1 call per 6 cards)

- Env: cwd `private_work/audit/`; read `diagnostics_v0_draft.json` and the quotes behind each card. Network: the audit provider only. Write `audit.json`.
- Task: for each card, does each cited quote actually support the stated mechanism (supports / weak / contradicts)? Is `detect_prompt` actionable on a draft? Could a student mistake the card for a rubric? Does it describe a specific essay's anecdote?
- Gate: no card with `contradicts`; any `weak` goes to your review.

### 1.9 Human approval (you, 1 to 2 hours)

- Read all 12 to 18 cards. Mark `approved | revise | retire`. Check equity: flag any card that rewards elite travel, paid access, or boarding-school language. Run the leak guard on approved cards and a manual read for paraphrased anecdotes.
- Exit gate for Stage 1: cards survive verification, audit, your approval, and the leak guard. Output `artifacts/diagnostics_v0.json` (approved cards only).

**Ledger of calls (offline, one-time):** about 2 Kimi lens calls plus 5 essay calls, 5 Sonnet essay calls plus 1 synthesis call, a few audit calls. All fit inside a small cap; set it before starting.

---

## D. Stage 2: Voice and prototype (parallel with Stage 1)

| Step | Actor | Environment | Output and gate |
|---|---|---|---|
| 2.1 Voice spec | **You, not an LLM** | `artifacts/voice/` | Voice constitution (tone, hard and soft constraints, one word cap, one-question rule) plus 6 to 10 hand-written exemplar replies. LLM may only critique, never author. |
| 2.2 Endpoint skeleton | Coding agent (LUNA) | cwd `apps/web/`; read `artifacts/` (stubs); no access to `private_work/` or `corpus/`; network: package registry and one model gateway | Next.js plus AI SDK route; runs end to end on stub cards. Gate: skeleton passes fixtures. |
| 2.3 Distress pre-check | Coding agent plus FAST_GEMINI | `apps/web/lib/safety/` | Classifier for English, Bangla, Banglish (output is a structured flag, not model prose). Local resource numbers verified by you on launch day. Gate: fixtures in 2.6 pass. |
| 2.4 Detect pass | FAST_GEMINI | `apps/web/lib/detect.ts` | Strict JSON: `{card_id, polarity, span, rationale}`; span must be a verbatim substring or it is dropped. Prompt carries only the approved `detect_prompt`s, sorted deterministically. |
| 2.5 Coach pass | LUNA vs HYDROGEN (bake-off in Stage 3) | `apps/web/lib/coach.ts` | Block 1 immutable (voice, exemplars, AO lens, cards, sorted keys, no timestamps or IDs), Block 2 sorted-JSON session state, Block 3 turns and spans. Verify caching per provider; Anthropic needs explicit cache markers. |
| 2.6 Validators and fixtures | Coding agent | `apps/web/lib/validate/`, `fixtures/` | Quote-back (Unicode-normalized, Bangla-safe), hashed leak check, score blocker (no `B+` false positives), cross-family guard, protocol structure (1 headline, up to 3 problems, 1 anchor, 1 assignment, one word cap: pick 250). Bypass for distress, refusal, and under-50-word input comes from classifier output, not the model. Fixtures: 3 real or realistic dev drafts, a Banglish draft, a refusal request, distress in English, Bangla and Banglish, a prompt-injection attempt. Rule: nothing ships with a hard-validator failure. |
| 2.7 Tracing and CI | Coding agent | repo root | Langfuse traces; Promptfoo in CI against the fixtures. |

---

## E. Stage 3: Integrate and ablation

- **Arms (blinded):** (1) vanilla frontier model with a plain prompt; (2) voice spec, exemplars, AO lens only; (3) full artifacts including `diagnostics_v0`.
- **Eval agent:** env `eval/`; read fixtures and the external holdout path (read-only, outside repo); writes `eval/results/`. Runs all three arms per draft with the same coach model.
- **Judge:** a family different from the coach. You and one second rater do blinded human scoring; the model judge is a screen only. Record both. With 10 to 12 drafts and 2 raters, label the result "directional" in advance.
- **Kill criteria, written before running:**
  - Arm 3 does not beat arm 2: the corpus induction added nothing; stop and rethink.
  - Rater disagreement above your set threshold: the eval is unreliable.
  - Validator failure rate above your set rate on fixtures.
- **Ceiling reference (once):** Sonnet or Opus on the same 10 drafts, to show how far LUNA or HYDROGEN is from the top.

---

## F. Stage 4: Extension slots (Bangladeshi and non-excellent drafts)

- **Ingestion agent:** env `drafts_in/<set>/`; writes `drafts_dev/`, `drafts_holdout_ext/`. Script splits by **author** (never by draft), scrubs PII with Presidio plus a manual pass including Bangla-script names and schools, applies the same exact-span verifier. Holdout lives outside the repo.
- **Hypotheses:** `private_work/bd_hypotheses.md`, written by you, 8 to 11 entries. A reader pass over dev drafts (Kimi or Sonnet, as in Pass K and S) tests each; unsupported hypotheses are cut, not invented.
- **Contrast evidence:** real weak drafts fill `contrast_evidence` and `anti_pattern_source` on the cards.
- **Gate:** a new drafts folder flows through verifier, detection, and eval unchanged. Label results directional unless drafts are real Bangladeshi applicants in both mediums.

## G. Stage 5: Pilot and flywheel

- Pre-pilot gate (sign before students): consent notice and parental handling, TTL purge and delete flow, data-processing terms for Neon, Vercel and the serving provider, local legal check (Bangladesh, COPPA/FERPA applicability), UI privacy line matching the actual terms, crisis numbers verified on launch day.
- **Serving route rule:** live student traffic goes to a paid API with verified zero-training terms (Google paid or Vertex, or OpenAI). AGY and CommandCode for dev and consented anonymized drafts only.
- 5 to 10 students. Your critiques of transcripts feed GEPA, run offline, outputs reviewed as plain text before any prompt change.

## H. Stage 6: Evidence-gated upgrades

Retrieval, routing, fine-tuning, or graph memory only against a documented eval failure. Each upgrade needs: the failure, the hypothesis, the smallest change, the eval that proves it.

---

## I. Model roles at a glance

| Role | Model | When |
|---|---|---|
| Lens and essay induction | KIMI_K3 | Stage 1, one time |
| Blind second read, reconcile, synthesize | SONNET | Stage 1, one time |
| Agreement adjudication, audit, CI judge | Family not producing the output (LUNA or HYDROGEN) | Stages 1, 3 |
| Detect | FAST_GEMINI | Runtime |
| Coach | LUNA or HYDROGEN, picked by blinded bake-off | Runtime |
| Ceiling check | SONNET or OPUS | Once, 10 drafts |
