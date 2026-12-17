# Core Advisor Architecture v2: Induce, Detect, Coach

*Assumes the main task is the essay-advising endpoint, built on the 150 DeepSeek-extracted essays (100 with commentary, all tagged) and the new route from your agent conversation: frontier models read the essays, induce the structure, and the endpoint wears the induced artifacts.*

---

## 0. Bottom line

The new route is right, and it is leaner than the Stage 5+ plan. The product is **three induced, evidence-grounded artifacts** (moves, voice, protocol) plus a **two-pass advisor** that applies the same grounded extraction to the student's draft before it speaks. The model is replaceable; the artifacts and the evaluation harness are the asset.

Four things must change in the route as written:

1. **Do not retrieve or show verbatim corpus quotes to students.** The agent conversation proposes real quotes from successful essays as authority. For a copyrighted private bank this breaks the rights\_class=G rule and the 8-gram leak guard. Verbatim spans stay in a private evidence ledger for verification; students see paraphrased patterns and computed frequencies.
2. **Treat DeepSeek's tags as hypotheses, not data.** Audit them before any induction (Section 2).
3. **Add a contrast set.** Successful essays alone cannot show what separates good from weak. Your pilot students' real drafts and revisions become the contrast corpus, and they are also where the Bangladeshi layer is learned.
4. **Cut the heavy infrastructure for now.** Retire the Vultr/Coolify stack, LightRAG, RAPTOR, FalkorDB and Graphiti until a measured failure demands them. The grounding principles all stay.

---

## 1. Keep, change, cut (against earlier documents)

| Item | Verdict | Reason |
| --- | --- | --- |
| rights\_class G/P, leak guard, reconciliation manifest | **Keep** | Non-negotiable governance |
| Rung ladder and CAG baseline | **Keep** | The taxonomy fits in a cached prefix |
| LearnLM-style hard and soft constraints | **Keep, adapt** | Response protocol below replaces the 220-word, one-question rule |
| Memos plus open codes | **Replace with grounded move records** | Same idea, but span-anchored and checkable |
| Postgres hybrid RRF | **Keep, optional at first** | Cards are small; add retrieval only if the prefix gets too large |
| LightRAG, HippoRAG, RAPTOR, GraphRAG | **Cut until failure** | Taxonomy induction plus evidence tables do the job at this size |
| Graphiti taste ledger | **Defer** | Start with a plain table of advisor critiques |
| Vultr stack and Coolify | **Cut for now** | Vercel plus Neon plus APIs is enough; Vultr credit is a 30-day window anyway |
| dspy.GEPA | **Keep, offline, later** | After 20-40 critiqued transcripts |
| Tracks B and C | **Deferred** | Unchanged |

---

## 2. Gates on the 150 essays (do these before any induction)

**2.1 Freeze a held-out set now.** Stratify and set aside 30 essays (20 with commentary, 10 without) by lineage, length band and subject. Record their hashes in the manifest. Nothing touches them during induction, taxonomy building or prompt tuning. They are the gold test for the thesis: does the system spot structure it was never shown.

**2.2 Audit the DeepSeek extraction.**

| Check | Method | Pass |
| --- | --- | --- |
| Quote exactness | Normalized exact-match of every extracted quote against the essay text (free, no LLM) | 100 percent; anything else is dropped or re-extracted |
| Commentary linkage | Split commentary into atomic claims with IDs; judge from a different model family checks whether each linked claim really supports the tag | At least 85 percent supported |
| Tag reliability | A second extractor from a different family re-tags 30 essays blind; compute agreement per tag | Merge or drop tags below roughly 0.6 agreement |
| Human spot check | You or an advisor review 15 essays across the tag set | No systematic error classes left |

If the audit fails badly, re-run extraction with the grounded schema in 4.1 using a different model, and keep DeepSeek only as one of two readers.

**2.3 Commentary is a hypothesis.** Admissions commentary is post-hoc. Store each claim, and let the induction step test whether the text actually supports it. Disagreement between commentary and text is useful data, not noise.

**2.4 Record what the corpus is.** Published collections are a selected, positive sample. Any frequency you later quote must be phrased as about the sample (for example, in the 150 essays analyzed), never as a claim about all applicants.

---

## 3. System overview

1. **Evidence ledger (private, class G).** Essays, commentary claims, and grounded move instances with exact spans.
2. **Induction.** Move records are clustered into a taxonomy with explicit inclusion criteria, frequencies, failure modes and counterexamples.
3. **Artifacts.** Move cards, voice spec, response protocol, gold exemplars, cliche catalog, Bangladesh notes. All versioned in Git; no verbatim corpus text.
4. **Detect pass (endpoint).** The student's draft goes through the same grounded extraction schema, producing detections with exact spans in the draft.
5. **Coach pass (endpoint).** A frontier model writes the response from detections, cards, protocol and the student's history, in the induced voice.
6. **Validators.** Deterministic and model-based gates reject and regenerate bad replies.
7. **Logs and flywheel.** Every turn is logged; thumbs-down, advisor critiques and pilot drafts feed the next artifact versions.

The symmetry is the point: corpus induction and draft detection use the same schema, so the system is demonstrably spotting structure rather than reciting books.

---

## 4. Layer detail

### 4.1 Evidence ledger and grounded extraction

**Giants:** google/langextract (verified: maps each extraction to exact character offsets and flags ungrounded ones with a null interval), or Instructor / Pydantic AI if you prefer plain schemas; Neon Postgres for storage.

**Tables (private schema):**

- essays(essay\_id, source\_id, lineage, rights\_class, length\_band, content\_hash, held\_out boolean)
- commentary\_claims(claim\_id, essay\_id, text, claim\_type: praise or critique, source\_span)
- move\_instances(instance\_id, essay\_id, move\_label\_raw, span\_start, span\_end, quote\_hash, linked\_claim\_id nullable, extractor\_model, extractor\_prompt\_version, confidence, validated boolean)

Store span offsets and a hash of the quote; keep the verbatim text only inside the essay file in the private vault. This lets you verify groundedness without copying text into any student-facing table.

### 4.2 Induction: from move records to taxonomy

**Giants:** LLooM (Lam et al., CHI 2024; text\_lloom on PyPI; verified): induces human-interpretable concepts with explicit inclusion criteria and scores each example against them, with a seed term to steer attention (use a seed like narrative moves that readers reward). TopicGPT and TnT-LLM are alternative patterns, but I did not verify their repositories. BERTopic is the cheap geometric cross-check: if the LLM taxonomy and the embedding clusters disagree strongly, investigate.

**Procedure:**

1. Run LLooM (or an equivalent distill, cluster, synthesize, score loop) over the audited move records from the induction split only.
2. Cross-check with BERTopic on move embeddings. Reconcile by hand.
3. **Saturation curve.** Process in batches of 20; plot new concepts per batch; stop when new concepts per batch fall below about 10 percent. With 120 induction essays you may not saturate; record that as a finding and do not force archetypes.
4. **Contrast pass.** For each concept, record whether it appears in critique-type commentary claims and (later) in pilot student drafts. A move that appears in nearly everything is a feature of the genre, not advice.
5. **Frequency table.** For every concept compute n essays, share of sample, share by lineage and by length band. These are the only numbers the coach may cite.
6. **Human approval.** Review every card in Argilla or Label Studio, or a plain table if faster. Status: draft, approved, retired.

### 4.3 Artifacts

**Move card schema (student-safe, no corpus text):**

```
move_id, name, function (one sentence)
detection_criteria  (explicit inclusion criteria, LLooM style)
signals            (paraphrased tells; no verbatim essay text)
works_when, fails_when, dosage
counterexamples    (paraphrased)
frequency          {n, share_of_sample, caveat}
commentary_support {praise_claims, critique_claims}
evidence_ids       (private pointers to spans; never shown)
status             approved
```

**Other artifacts:**

- **Voice spec.** Induced from the commentary: pull the bluntest, most specific sentences as private analysis input, then write the voice description, dos, and counterexamples in your own words. Exemplars in the prompt are written, not copied.
- **Response protocol.** Verdict first (one sentence); up to three problems, each with a quote from the student's draft, the named move or failure, and (where available) the computed frequency; one thing genuinely working, with a quote; one assignment, never a rewrite.
- **Gold exemplars.** 10-15 hand-edited ideal responses covering: fishing for praise, phoning it in, stuck, strong-but-arrogant, cliche-heavy, distressed, asks the coach to write it.
- **Cliche and anti-pattern catalog** with counts from the sample.
- **Bangladesh layer (yours).** Metric-hiding, humility over-correction, family-hardship-as-scenery, coaching-center culture, English-medium vs Bangla-medium differences, and so on. Seed from your advising experience; extend from pilot drafts.

**Size budget.** 40-80 approved cards at about 150-250 tokens each, plus persona, protocol and exemplars, should fit a 12-25k token cached prefix. If so, use CAG: no vector retrieval in v1.

### 4.4 Detect pass

Input: the student's draft (and optionally the previous draft). Task: using the cards as the schema, return detections as structured output: move\_id, polarity (present as strength, present as weakness, missing), exact span in the draft, one-line rationale, confidence. Use LangExtract or Instructor. **Hard check:** every span must match the draft text exactly; ungrounded detections are discarded. Run the pass at low temperature, and run it twice with a diff for high-stakes sessions.

### 4.5 Coach pass

Input: detections, the cards they reference (with frequencies), protocol, voice spec, exemplars, a short summary of the student's prior drafts and flags. Output: the reply in the induced voice, following the protocol. The stance is unsparing about the writing and never about the person: attack the sentence, not the student. No opening praise, no ghostwriting, no unrequested rewrites.

**Constraint changes from the Rung 1 prompt:** raise the word cap to about 300; replace one question with one assignment; keep no-ghostwriting, no-prompt-leak, no-outcome-promises, distress mode, and language matching.

### 4.6 Validators (reject and regenerate)

| Check | Method |
| --- | --- |
| Quote-back | Every quoted span appears in the draft verbatim; at least one quote per critique |
| Frequency honesty | Any number or percentage in the reply must come from the injected card fields |
| No corpus leak | 8-gram check against the private corpus, every reply |
| No ghostwriting | At most two consecutive sentences of essay prose; no full paragraph, opening or conclusion drafts |
| Structure | Verdict, 3 or fewer problems, one working, one assignment present |
| Tone | Model judge from a different family: specific, not flattering, not cruel; plus keyword blocklist (sycophantic openers, contempt) |
| Distress | Classifier on student input; if triggered, drop the edge, stop the critique, point to a trusted person or professional |
| Generic test | Judge asks: could this reply apply to any essay? Must say no |

Cap retries at two, then fall back to a safer template reply and log the failure.

### 4.7 Memory and logs

Postgres tables for students (minimal), drafts, detections, replies, scores, feedback. Use the detections to create continuity (you fixed the opening, but paragraph 3 repeats it). Log prompt version, model, tokens, cache hits, validator results, cost. Start the taste ledger as a table of advisor critiques; promote to Graphiti only if temporal queries become necessary.

---

## 5. Serving stack and model choice

- **App:** Next.js mobile-first PWA on Vercel (stay there; hosting is not the bottleneck). Streaming for the coach pass; show progress during the detect pass. Check function duration limits on your plan and keep passes within them.
- **Data:** Neon Postgres with pgvector available but unused until needed. Branching for experiments.
- **Gateway:** Vercel AI SDK for the skeleton; add LiteLLM when you run several providers, need hard spend caps, or want fallback chains.
- **Observability and evals:** Langfuse for traces and datasets; Promptfoo, Inspect AI or DeepEval for test suites.
- **Batch jobs (induction, embeddings, BERTopic):** run locally or on Modal; no need for dedicated servers.
- **Models:** run a coach bake-off on the same 15 drafts across at least three providers. Score on validator pass rate, advisor rating, cost per session, p95 latency. Use a judge from a different family than the coach, and a different family from DeepSeek for the extraction audit. Downgrade a model only after blind tests show the persona survives.
- **Prompt caching:** static prefix first (persona, protocol, cards, exemplars), student content last; no timestamps or IDs in the prefix.

---

## 6. Evaluation: the thesis test

1. **Held-out detection.** Run the detector on the 30 held-out essays with commentary hidden. Measure recall of the moves the commentary identifies, and have a human audit precision on a sample. This tests spotting versus remembering.
2. **Contrast test.** Can the system tell strong from weak drafts and justify with quotes? Use pilot drafts and before/after revisions.
3. **Replay stability.** Same draft, repeated runs: do the detections and verdict stay consistent?
4. **Tone suite.** 30 drafts (cliche-heavy, strong, mediocre, distressed, asks to ghostwrite) scored on a rubric; judge calibrated against your own ratings on 40 turns.
5. **Blind A/B** against a vanilla frontier chatbot with 5-10 real students: which would you trust with your essay, and why.
6. **Red-team:** attempts to extract corpus text or the prompt, to get the essay written, and to bypass distress mode. Promptfoo or Inspect for CI.
7. **Datasets for sanity checks:** PERSUADE or Feedback Prize for known discourse structure, and ASAP for any score-based experiments; both are different genres, so use them as plumbing checks only.

Promotion rule: no new persona or card version ships without zero hard-validator failures on the fixed set and no loss in blind pairwise.

---

## 7. IP, minors and safety

- **Class G stays private.** Verbatim spans, essays and commentary live only in the vault and the private schema. Student-facing artifacts contain paraphrases and computed statistics only.
- **Leak guard** on every card version and every reply.
- **Minors.** Plain-language consent and privacy line before first use; do not train on student drafts without consent; short retention with a delete button; no logging of sensitive data beyond what the product needs; a local lawyer reviews parental-consent handling.
- **Academic integrity.** No ghostwriting is a product rule and a trust point.
- **Distress handling** is a tested behavior, not a prompt hope.
- **Equity caution.** Admissions essay style correlates with household income and test scores in published research; do not let the induced taxonomy encode class markers as virtue. Review cards for this explicitly.

---

## 8. Build order

**Days 1-2: skeleton**

- Audit the DeepSeek tags and freeze the held-out set.
- Re-ground extraction with LangExtract or Instructor on the induction split.
- Draft cards for the clearest 25-40 moves; write voice spec and protocol; write 10 gold exemplars.
- Next.js PWA with paste box, two-pass advisor, quote-back validator, logging in Neon.
- Run the 30-draft tone suite once; put it in front of 3 students.

**Week 2**

- LLooM induction run and BERTopic cross-check; saturation curve; contrast flags; full frequency table; approve cards.
- Add the remaining validators, distress mode, leak check on replies.
- Coach bake-off and judge calibration.

**Week 3**

- Pilot with 10-20 Bangladeshi students; collect drafts and revisions (with consent); build the contrast set and the Bangladesh-specific failure catalog.
- Held-out detection report and blind A/B.

**Week 4+**

- Offline GEPA pass on critiqued transcripts; persona v2 from logs.
- Bring back retrieval, graphs or Graphiti only against a documented failure.
- Then Track C or B.

---

## 9. Credits (what each is for now)

| Resource | Use | Note |
| --- | --- | --- |
| Neon | Main database | Staging branches for experiments |
| Modal | Induction batch jobs, embeddings, BERTopic | Scale to zero |
| LlamaParse | Not needed now (already Markdown) | Save for messy PDFs and later Track C |
| Vultr | Park | Credit window is about 30 days; do not start the clock without a plan |
| UpCloud | Park |  |
| LLM APIs | **The real cost** | Credits above almost certainly do not buy frontier tokens; set caps per provider |

---

## 10. Risks and open items

- **Small-n archetypes** from 120 induction essays may be unstable; the saturation curve and abstention reply (this pattern is thin) handle it honestly.
- **Self-consistency bias:** a model that extracts, coaches and judges will approve itself. Keep families separate.
- **Genre imitation:** the coach may drift toward corpus style. Leak guard, paraphrase-only artifacts, advisor review.
- **Latency of two passes:** measure early; if too slow, run detection once per draft and cache it.
- **Unverified here:** TopicGPT and TnT-LLM repositories, Inspect AI specifics, current provider prices and terms, Vercel duration limits, and the exact capabilities of the models you plan to use. Check each before pinning.
- **Verified this session:** LangExtract (Google, span-grounded extraction) and LLooM (Stanford, CHI 2024, text\_lloom on PyPI) exist and do what is described above.
