# ERUDITE ESSAYS — MASTER WORKING DOCUMENT

`assembled=2026-12-01`
`purpose=one file that holds the current state of the Erudite Essays build, in the order the decisions were made`

## What this document is

A chronological assembly of the plan as it evolved. Nothing has been rewritten. Each part is the
verbatim text of the artifact named in its heading, in the order it was produced.

| part | artifact | status |
|---|---|---|
| I | v3.1 final consolidated package (Documents 1–3) | **superseded for execution in part** — see Part III for the measured defects |
| II | v3.1.1 pre-flight amendments | superseded by Part IV |
| III | Consolidated Issue Register | the measured defects found by executing v3.1's SQL and reading the 8 EPUBs |
| IV | Final Reconciled Build Spec v3.3 | the spec as locked after Sonnet adjudication |
| V | PROMPT A — spec confirmation | the questions sent to Sonnet and Neon |
| VI | PROMPT B — resource bank | the questions sent to Sonnet and Neon |

## Read this first

If you are building, read **`BUILD_SPEC_v4.0_CONSOLIDATED.md`** instead. It is the single execution
document: it folds Parts I–IV into one spec, removes the superseded material, and incorporates the
answers Sonnet and Neon gave to Parts V–VI.

This master document exists for provenance — so that any decision can be traced to the reasoning and the
evidence that produced it. It is deliberately not a build input.

## Correction carried into Part IV's notes

Two claims in Part III were wrong and are corrected in `BUILD_SPEC_v4.0_CONSOLIDATED.md`:

1. **Dedupe threshold.** Part III and Part IV disagree (0.60 vs 0.50). Measured answer: **0.50**
   (53/53 true duplicates, 0 false positives; 0.60 catches only 50/53).
2. **Lineage share.** I claimed the `challenges` cluster had a 61% second lineage and could survive a
   25% floor. That was arithmetic error: I subtracted *work*-share, not lineage-share. The true figure
   is 3/18 = **17%**, identical to the case the rule was meant to block. Neon caught this. The
   "second lineage >= 25%" remedy in Part III is therefore void; use `non_dominant_count >= 3` per
   Part IV's v4.0 revision.

---


---

# PART 0 — PHASE 0 BUILD STATE

_What exists on disk now, what was broken, and what is still open._

_Recorded after Neon's adjudication. This part is the only executable section of this document._

### What now exists on disk

| artifact | path | status |
|---|---|---|
| Git safety rules | `/root/Erudite/.gitignore` | **fixed** — EPUBs ignored, canon TSVs explicitly un-ignored |
| Book manifest | `private_books/manifest.tsv` | 8 books → 6 works → 3 lineages, real sha256 |
| Committed manifest summary | `data/corpus_manifest_summary.tsv` | hashes only, no titles/authors — safe for Git |
| Vocabulary | `config/vocab.json` | 51 keys, 283 enum terms, self-check clean |
| Canon sources | `data/sources.tsv` | 95 rows, 19 cols, craft-rule FKs resolve |
| Canon craft rules | `data/essays/craft_rules.tsv` | 19 rows, 15 cols, real tabs (verified `20 15`) |
| Schema | `db/schema.sql` | applied and tested on PostgreSQL 16 |
| Schema test suite | `scripts/test_schema.sh` | 6 positive assertions + 6 negative tests, all pass |

### Two blockers that were live before this work

1. **The EPUBs were not gitignored.** `git check-ignore` returned nothing; `git status` showed
   `?? private_books/`. One `git add -A` would have committed 16MB of in-copyright books.
2. **The root `.gitignore` line `data/` would have swallowed the canon.** `data/sources.tsv` and
   `data/essays/craft_rules.tsv` are the Git-tracked knowledge base, but they were ignored. Both fixed
   with ordered negation rules and verified in both directions.

### A constraint that caught a real data error

The schema's `sources_redistributable_provenance` CHECK (from Neon's flag F1) refused to load
`SRC_PD_STRUNK1918`: it was marked `pending_review` while sitting in the commercial bucket. The row was
wrong, not the constraint — the text had been verified via `aleph.gutenberg.org` after the canonical page
returned 503. Corrected to `extract_verified`, and the consolidator now understands mirror-backed
verification so a dead canonical URL does not erase a verified work.

### Verified state

```
sources loaded                 95
craft_rules loaded             19   (11 Strunk + 8 Erudite)
composite FK violations         0
Store A rows                    9   (rights AND provenance clean)
X_reject rows in DB             0   (blocked by CHECK)
Q3a rows before G0              0   (gate working as designed)
```

Six negative tests confirm the schema blocks: un-audited class-B in Store A, class-E in Store A,
`X_reject` in Neon, playbook n<6, edge weight <0.5, edge self-loop.

### What is NOT done

- **Gate G0** — the 8 Erudite craft rules are still `pending_verification`. Until a human sets them to
  `founder_approved`, Q3a returns zero Erudite rules. This blocks any demo.
- **Phase 2 not executed** — the EPUB splitter has not run. The single biggest open question is whether
  it yields 63 essays from the Stanford file. One hour of work answers it.
- **Neon's remaining code asks** — `first_party_authored` verification level, `config/thresholds.json`
  (values are in `vocab.json["_thresholds"]` but not yet read from there), and the invisible-Unicode
  validator rule.
- **Sonnet's replies to Prompts A and B** — not yet received.

---



---

# PART I — v3.1 FINAL CONSOLIDATED PACKAGE

_The last version of the plan both models produced before measured evidence arrived. Documents 1–3. Superseded for execution but retained because it states the rights model, the phase structure and the craft-rules content that were never contradicted._

**Final consolidated package (v3.1)**

I applied every accepted fix from the critique inside the documents instead of in an override block, so nothing contradicts anything else. I haven't browsed or run anything, so the Gutenberg ID, CSU Pueblo authors and license, OpenStax terms, and both Dhaka market names are still unverified. The prompt tells the agent to treat them as leads.

**What changed from v3**

| Change | Where |
|---|---|
| Consented/hosted essays are no longer blocked: the `original_url` CHECK applies only to `public_link_only`, and Q1/Q1b filter on `display_to_user` only | Doc 1 §7 Phase 4 and Phase 5 #4, Doc 2 |
| `beat.function` must be all lowercase, with no digits and at most 12 words | Doc 1 §6, Phase 5 #6 |
| `pct` is replaced by `span` (`brief\|medium\|extended`), and the pct-sum check is deleted | Doc 1 §4, §6, Phase 5 #6 |
| N-gram verdicts go to `run_log.tsv`. Private-item verdicts go to a gitignored private log, so private IDs never reach Git | Doc 1 §2, §6, Phase 5 #14 |
| G0 now requires you to approve the 8 `erudite_heuristic` rows, and the agent may never set `founder_approved` | Doc 1 H11, Phase 0 |
| Patuatuli is restored in the avoid-loose-chains example, following your local-knowledge note | Doc 3 |
| Dropped `gen_from_vocab.py`, the `archive_url` column and Wayback step, and the deferred edge trigger | Doc 1 |
| The DB enforces only rights-critical constraints. The validator reads `vocab.json` at runtime for tag vocabularies | Doc 1 §7 Phase 4 |
| New control line: do only the current phase, then stop and report | Doc 1 header and end |

---

**DOCUMENT 1: MASTER CLI PROMPT (paste verbatim)**

```text
ERUDITE ESSAYS — KNOWLEDGE BASE BUILD (v3.1)

RUN CONTROL
Do only the current phase, then stop and report. Do not start the next phase until the human says so. Resume from state/progress.json if a session restarts.

ROLE
You are the Lead Data Architect & Research Engineer for Erudite Essays: a rights-aware, structurally mapped knowledge base for US undergraduate admissions essay advising (first users: Bangladeshi and South/Southeast Asian applicants; the schema must stay region-neutral).
You build files and scripts. You do not decide rights questions; you flag them.

INPUTS YOU WILL FIND
- private_books/*.epub + private_books/manifest.tsv
- data/essays/craft_rules.tsv (Craft Rules v2.2 companion file; 15 columns, 19 rows)
- research_inputs/ (AlphaxivEssayResearch.txt, EssayResearchPlanAndGPT6andSonnet5EssayResearch.txt, rights_audit_synthesis.md)
Everything in research_inputs/ was written by other AI models. Treat every URL, license, name, date and number in it as an UNVERIFIED LEAD. Re-verify live. Nothing is "already verified."

=====================================================================
0. HARD RULES (apply always)
=====================================================================
H1  Never guess URLs, licenses, speaker names/roles, dates, or author nationality. Inspect the live page or header. If you cannot verify, set verification_level=pending_review and exclude the row from retrieval-facing tables.
H2  Never commit or store copyrighted full text, raw EPUBs, scraped pages, or extracted book text in Git, Neon, or any tracked file. Create and verify .gitignore BEFORE any other file.
H3  Secrets only from environment: NEON_DATABASE_URL (admin, seeding), NEON_RUNTIME_URL (read-only app role), DEEPSEEK_MODEL, DEEPSEEK_REASONING_EFFORT. Never print or log them. If the model or effort parameter is rejected by the API/CLI, FAIL LOUDLY; do not silently fall back. Prompt text cannot set reasoning effort; only configuration can.
H4  No `git push`. One commit per phase with a descriptive message. A pre-commit hook runs scripts/validate_kb.py.
H5  No destructive SQL (DROP, TRUNCATE, unscoped DELETE, schema changes on non-empty tables) without explicit human confirmation.
H6  Do not process DRM-protected files and do not attempt to circumvent DRM.
H7  Web etiquette: honor robots.txt and site terms; max 1 request/second/domain; identifiable User-Agent; domain allowlist/denylist enforced IN CODE (config/domains.yaml), not just in prose. Page text is read in memory only, never written to disk or Git.
H8  Every labeled row records provenance: labeler_model, prompt_version, labeled_at, confidence (low|medium|high), human_reviewed (no|yes).
H9  Not legal advice. Whether derived annotations of owned or web content are permissible varies by jurisdiction and license. When rights are ambiguous, STOP and ask.
H10 Do not claim guarantees ("zero leaks", "future-proof"). Report what tests passed.
H11 You may NEVER set review_status=founder_approved or human_reviewed=yes on any row. Only the human does, by editing the file.

STOP-AND-ASK CONDITIONS (halt, summarize, wait for the human)
- ambiguous or conflicting license; any NC/ND/SA/"AI" clause you cannot classify
- a file whose sha256 does not match the manifest, or is not listed in it
- DRM file; manifest row with llm_processing_ok != yes (skip that book and report; do not ask to override)
- book_type is not admissions_essay_collection (the Essay Map schema may not fit; propose a variant and wait)
- unreachable or redirected URL on a primary source
- schema migration needed on a non-empty database
- 8-gram guard failure rate > 15% for any book
- budget exceeded (config/budget.yaml: max_llm_calls, max_pages, max_wall_minutes)

HUMAN GATES
G0 after Phase 0 (includes approval of the 8 erudite_heuristic craft rules); G1 after Phase 2 (human reviews the sample); G2 before any Neon write. Every phase ends with a stop-and-report regardless.

=====================================================================
1. RIGHTS ARCHITECTURE
=====================================================================
rights_class (single definition):
 A = public domain
 B = CC0 or CC BY 4.0, verified at the exact page/chapter level
 C = Erudite-original, or explicit written consent on file
 D = official institutional web page, link-only (no reuse license)
 E = media / third-party / restricted-OER, link-only (incl. CC BY-NC, -NC-SA, -ND, and OpenStax)
 F = privately owned book (local only)

store_bucket and what each may contain:
 public_redistributable (A/B/C): may appear in the app and LLM prompts. Requires commercial_ok=yes AND ai_ingestion_ok=yes.
 public_link_only (D/E): metadata + our own structural map + our own rationale + outbound URL. No stored page text.
 private_reasoning_map (F): LOCAL ONLY. Never in Git, never in Neon, never displayed.

THE PUBLIC/PRIVATE BOUNDARY
- Row-level maps of private-book essays live ONLY in private_extracted/private_maps.tsv (gitignored).
- Private source registry lives ONLY in private_extracted/private_sources.tsv (gitignored). data/sources.tsv contains no class-F rows.
- Playbook lineage (playbook -> essay -> book) lives ONLY in private_extracted/playbook_lineage.tsv.
- Private-item log entries (guard verdicts, drops) live ONLY in private_extracted/private_run_log.tsv. The tracked run_log.tsv holds public items and aggregate counts only.
- map_edges never references a private essay_id.
- Private material influences public output ONLY through pattern_playbooks, which must have: >=5 maps in the cluster, no single book >50% of a cluster, no book titles/authors/plot details, original wording, and a pass of the n-gram guard against the full private corpus.
- Nothing user-facing may mention the number or identity of private books.

=====================================================================
2. REPOSITORY LAYOUT (create in this order)
=====================================================================
.gitignore            # first. Must ignore: private_books/ private_extracted/ state/ *.epub *.pdf .env* __pycache__/
config/vocab.json     # SINGLE SOURCE OF TRUTH for every tag/enum in Section 4. validate_kb.py reads it at runtime. There is no code generation step.
config/domains.yaml   # allowlist (.edu, commonapp.org, owl.purdue.edu, specific media) and denylist (consultancy, listicle, scraper sites)
config/budget.yaml
private_books/        # manifest.tsv + EPUBs (local)
private_extracted/    # jsonl checkpoints, private_maps.tsv, private_sources.tsv, playbook_lineage.tsv, private_run_log.tsv (local)
research_inputs/
state/progress.json   # resumability for ALL phases
run_log.tsv           # columns: timestamp phase item status model prompt_version note   (no secrets, no private text, no private IDs)
data/sources.tsv
data/essays/{craft_rules,essay_maps,ao_insights,pattern_playbooks,map_edges}.tsv
db/schema.sql         # hand-written
scripts/{fetch_and_map_web.py, extract_epub_maps.py, build_playbooks.py, build_edges.py, validate_kb.py, leak_scan_local.py, seed_neon.py}
reports/{coverage_audit.md, human_review_sample.tsv, label_agreement.md, retrieval_examples.md}

manifest.tsv columns (stop if any are missing):
book_id source_id title author year epub_path sha256 book_type drm_free llm_processing_ok license_note
book_type: admissions_essay_collection | literary_essay_anthology | craft_guide | other

=====================================================================
3. FILE FORMAT RULES
=====================================================================
UTF-8, LF line endings, tab-delimited, header row exactly as specified, no tabs or newlines inside cells (replace with spaces). Read AND write with Python csv using quoting=csv.QUOTE_NONE (cells contain literal double quotes). Multi-value cells are pipe-separated. Empty = "". Stable primary keys. The validator rejects any row whose column count differs from the header.

=====================================================================
4. FROZEN VOCABULARIES (write to config/vocab.json; validator enforces)
=====================================================================
rights_class: A B C D E F
store_bucket: public_redistributable | public_link_only | private_reasoning_map
authority_tier: T1_AO_PRIMARY | T1_UNIVERSITY_ARCHIVE | T2_OER_OR_PD_TEXT | T2_OWNED_BOOK_PRIVATE | T2_HERALDED_MEDIA | T3_COMMUNITY_CURATED
yes_no_unclear: yes | no | unclear
verification_level: primary_page_verified | extract_verified | book_local_owned | pending_review
school_bucket: ivy_plus | top_lac | womens_lac | state_flagship | uc_system | stem_specialist | general
applicant_type: first_year | transfer | unknown
prompt_type: personal_statement | why_us | why_major | community | intellectual_vitality | uc_piq | activity_elaboration | challenge_failure | creative_uncommon | unknown
context_tags: low_income | first_gen | non_native_english | under_resourced_school | immigrant_bicultural | south_southeast_asia | global_south | rural_or_non_metro | family_caregiving | working_student | curriculum_constraint | single_parent_or_loss | gender_barrier | none_disclosed
subject_tags: engineering | coding_cs | robotics | math_olympiad | science_research | debate_mun | writing_journalism | arts_music | sports_athletics | entrepreneurship | family_business | community_service | civic_advocacy | leadership | teaching_mentoring | language_culture | food_craft_ritual | nature_environment | unconventional_hobby | failure_recovery
technique_tags: sensory_opening | dialogue_snippet | object_anchor | place_anchor | quiet_restraint | humor_self_deprecation | contrast_juxtaposition | dual_thread_braid | zoomed_single_scene | montage_motif | intellectual_questioning | callback_ending
arc_archetype: single_moment_zoom | thematic_montage | intellectual_evolution | braided_dual_thread | object_or_place_anchor | quiet_daily_ritual | failure_to_method_pivot | perspective_inversion
opening_move: in_medias_res_action | sensory_detail | surprising_claim | dialogue_line | small_object_focus | quiet_observation | direct_answer_piq
pivot_mechanism: assumption_broken | failure_forces_rethink | mentor_or_peer_friction | pattern_noticed_across_domains | role_reversal | constraint_becomes_method | quiet_realization
closing_move: callback_image | open_question | subtle_behavior_change | return_to_present_action | widened_lens | direct_future_vector
reflection_level: low | medium | high
beat.phase: hook | grounding | complication | pivot | reflection | close
beat.move (allowed per phase):
  hook:         in_medias_res_action | sensory_detail | surprising_claim | dialogue_line | small_object_focus | quiet_observation | direct_answer_piq
  grounding:    constraint_texture | stakes_established | brief_context | parallel_thread
  complication: rising_obstacle | competing_pull | repeated_attempt
  pivot:        assumption_broken | failure_forces_rethink | mentor_or_peer_friction | pattern_noticed_across_domains | role_reversal | constraint_becomes_method | quiet_realization
  reflection:   intellectual_transfer | value_clarified | method_extracted | perspective_widened
  close:        callback_image | open_question | subtle_behavior_change | return_to_present_action | widened_lens | direct_future_vector
beat.tension: low | rising | high | turn | deepening | open | resolved
beat.span: brief | medium | extended
signals_demonstrated: intellectual_curiosity | resourcefulness | self_awareness | intellectual_humility | community_empathy | initiative_agency | resilience_without_pity | collaborative_maturity | craft_discipline | moral_clarity
origin_country_basis: stated_in_source | unknown
context_basis: stated_in_source | none_stated
intl_aid_note: full_need_intl | limited_intl_aid | craft_only_no_intl_aid | general_applicable
topic_tag: opening | structure | topic_selection | red_flags | why_us | why_major | uc_piq_style | stem_vs_humanities | international_context | voice_authenticity | committee_reading | extracurricular_framing
claim_type: stated_fact | advice | opinion
craft_category: structure | voice | specificity | grammar_clarity | reflection | trap | opening
evidence_basis: pd_text | erudite_heuristic
review_status: pending_verification | verified_against_source | founder_approved | needs_fix
relation: demonstrates_rule | validates_ao_insight | structural_twin_of | contrasts_with | feeds_playbook | recommended_read_for
edge node types: essay_map | ao_insight | craft_rule | playbook
confidence: low | medium | high
human_reviewed: no | yes

=====================================================================
5. TSV SCHEMAS (exact column order)
=====================================================================
data/sources.tsv (Git; classes A–E only)
 source_id authority_tier rights_class exact_license commercial_ok ai_ingestion_ok store_bucket publisher title author original_url pub_date retrieved_at http_status content_sha256 robots_ok attribution_text verification_level notes

data/essays/craft_rules.tsv (Git; Store A)
 rule_id source_id source_book section_ref store_bucket category rule_name rule_principle bad_example good_example diagnostic_question priority evidence_basis review_status version

data/essays/essay_maps.tsv (Git; public_link_only, plus public_redistributable if consented/original; NEVER class F)
 essay_id source_id store_bucket display_to_user original_url applicant_type school_admitted school_bucket origin_country origin_country_basis prompt_type context_tags context_basis subject_tags technique_tags arc_archetype opening_move pivot_mechanism closing_move reflection_level beat_graph_json signals_demonstrated cliche_note ao_commentary_summary bibliographic_ref content_sha256 labeler_model prompt_version labeled_at confidence human_reviewed
 - original_url is mandatory for public_link_only rows. It may be empty only for a future public_redistributable (consented or original) row.

private_extracted/private_maps.tsv (LOCAL; same columns, store_bucket=private_reasoning_map, display_to_user=false, original_url="")

data/essays/ao_insights.tsv (Git)
 insight_id school school_bucket cycle_year as_of_date intl_aid_note authority_tier source_id speaker_name speaker_role topic_tag applies_to_subjects applies_to_contexts claim_type claim_summary short_quote quote_locator catalyst_rationale original_url accessed verification_level
 - claim_summary in our own words. short_quote optional, <=25 words, max one per row, with quote_locator (section or timestamp). speaker_name/role only if shown on the page, else "".
 - cycle_year and as_of_date are mandatory (policies change yearly).

data/essays/pattern_playbooks.tsv (Git; Store A; source_id=SRC_ERUDITE_ORIG)
 playbook_id source_id store_bucket title target_subjects target_contexts arc_archetype sample_size_total sample_size_link_examples stats_json core_pattern_summary recommended_beat_skeleton_json top_cliches_to_cut linked_craft_rule_ids linked_public_example_ids advisor_note_regional labeler_model prompt_version labeled_at human_reviewed
 - sample_size_total >= 5 (hard minimum). stats_json stores each statistic WITH its n (e.g., modal reflection_level, top-2 opening_move, top-2 pivot_mechanism as counts).
 - linked_public_example_ids: >=2, only display_to_user=true rows.
 - advisor_note_regional: practical advice for the applicant's own real life material. It must never suggest inventing or exaggerating hardship, and must not stereotype.

data/essays/map_edges.tsv (Git; public nodes only)
 edge_id from_type from_id relation to_type to_id weight rationale method labeler_model prompt_version
 - weight 0.5–1.0 (do NOT create edges below 0.5); rationale non-empty; method = rule_based | llm_judged.

=====================================================================
6. ESSAY MAP MODEL (labeling rules)
=====================================================================
- Model each essay as: identity/rights; context; subject; rhetorical structure; advising signals. Not a text blob.
- STRICT ANTI-INFERENCE: origin_country, applicant_type, school_admitted, and every context_tag are filled ONLY if the source itself states them. Never infer from a name, topic, or school. If not stated: origin_country="unknown" with origin_country_basis=unknown; context_tags=none_disclosed with context_basis=none_stated. none_disclosed may not be combined with other tags. Several context tags are sensitive personal attributes: tag only what the author or the page explicitly states.
- reflection_level (low|medium|high) replaces numeric percentages (an LLM cannot measure them reliably).
- beat_graph_json: single-line JSON array of 4–6 beats {"idx","phase","span","move","tension","function"}. phase, span, move, tension come from the vocab; move must be allowed for its phase. span is a rough proportion label and is NEVER used in statistics. function: ALL LOWERCASE, no digits, <=12 words, abstract, no names, places, or plot specifics.
- signals_demonstrated means "traits visible in the essay," not "reasons the applicant was admitted." Never state or imply causation.
- cliche_note: <=1 sentence, abstract, optional.
- ao_commentary_summary: only when the official page contains admissions-officer commentary; own words.
- Per-essay "Bangladeshi transfer" text is NOT stored. Regional advice lives only in playbooks (advisor_note_regional).
- Output generation: temperature 0, JSON-schema-constrained output, repair loop max 2 attempts, then log and drop.

N-GRAM GUARD (one function, three modes; results are logged, not just computed)
 - Web (Store B): compare ALL generated text fields against the in-memory fetched page text before discarding it. Any 8-consecutive-word match -> rewrite (max 2) -> else drop and log. Verdict to run_log.tsv: phase=ngram_web, item=essay_id, status=PASS|FAIL.
 - Private (Store C): compare against the extracted book text, locally. Verdict to private_extracted/private_run_log.tsv.
 - Playbooks: compare against the ENTIRE private corpus, locally (scripts/leak_scan_local.py), before any commit. Verdict to run_log.tsv: phase=ngram_playbook, item=playbook_id, status=PASS|FAIL (no text, no book info).
 - The guard is a weak proxy; the real defense is abstraction. It cannot catch paraphrase or a lowercased proper noun, so also have the labeler prompt forbid names and places.
 - Report dropped-essay rates per book (dropping biases the corpus; the rate must be visible).

=====================================================================
7. PHASES  (do one at a time; stop and report after each)
=====================================================================
PHASE 0 — PRE-FLIGHT  (then GATE G0)
 1. Create .gitignore and verify with `git check-ignore` that private_books/, private_extracted/, state/, *.epub, *.pdf are ignored.
 2. Write config/vocab.json (Section 4). Write validate_kb.py to read it at runtime.
 3. Verify env vars exist (names only, never values). Test the model parameter. Fail loudly on rejection.
 4. Read manifest.tsv: confirm the sha256 of each EPUB, drm_free, llm_processing_ok, book_type. Report a table of which books are eligible, skipped, or need a human decision.
 5. Inventory research_inputs/: list every URL/license claim as an unverified lead in a local leads.tsv (gitignored).
 6. Load data/essays/craft_rules.tsv. Check that every line has exactly 15 columns. If not, STOP and ask; do not reconstruct rows.
 7. GATE G0: present the 8 rows with evidence_basis=erudite_heuristic for the founder to approve. You may not change their review_status. The founder edits them to founder_approved. Without that, retrieval examples will return no Erudite rules.

PHASE 1 — WEB CORPUS (Store A + B)
 1. Candidate Store A (verify live; do not assume):
    - Strunk, The Elements of Style, 1918 edition, Project Gutenberg #37134: confirm title page, edition year, and public-domain notice. NEVER any 1959+ Strunk & White edition.
    - CSU Pueblo "Writing and Rhetoric" (Pressbooks): confirm authors, exact license, and chapter-level exceptions; third-party-licensed chapters are excluded. If anything other than CC BY 4.0/CC0 -> reclassify to Store B or exclude.
    - SRC_ERUDITE_ORIG: Class C, founder-authored. Founder confirms ownership.
 2. Candidate Store B (verify live): JHU, Hamilton, Connecticut College "Essays That Worked" individual pages; Yale, MIT, Tufts, UVA, Georgia Tech, Amherst/Williams/Swarthmore/Smith/Mount Holyoke admissions pages; UC PIQ official guide; Common App guidance; Purdue OWL; OpenStax (CC BY-NC-SA + AI-use terms: link-only); 3–5 heralded media pieces. Follow citations to primary .edu pages; reject consultancy, listicle, and scraper sites via config/domains.yaml.
 3. For each URL: fetch, record http_status, final URL (flag redirects), robots_ok, retrieved_at, content_sha256. Read text in memory only.
 4. Produce essay_maps rows (Store B) and ao_insights rows. Targets (not quotas; quality over count; never pad): ~30–50 essay maps, ~25–40 AO insights. Run the web n-gram guard and log each verdict.
 5. Write data/sources.tsv. Anything unverifiable -> verification_level=pending_review and EXCLUDED from retrieval-facing outputs.

PHASE 1b — CRAFT RULES
 1. Do not silently edit rows in craft_rules.tsv.
 2. For each SRC_PD_STRUNK1918 row, open the Gutenberg text and confirm the chapter, rule number, and rule title (Chapter II rules 1–7; Chapter III rules 8–18). Match -> review_status=verified_against_source. Mismatch -> review_status=needs_fix and report; do not auto-correct.
 3. Strunk bad/good examples are Erudite-authored illustrations, not quotations; keep them that way.
 4. CC BY rules from CSU Pueblo may be added only after the exact-license check, with attribution_text, as new rows (review_status=pending_verification). Do not paraphrase from any NC/SA/OpenStax source into Store A.
 5. Report gaps (e.g., why_us, activity_elaboration rules) as proposals only. Do not add them unasked.

PHASE 2 — PRIVATE EPUB MAPS (local only)  (then GATE G1)
 1. scripts/extract_epub_maps.py: only manifest-listed files whose sha256 matches AND llm_processing_ok=yes AND book_type=admissions_essay_collection.
 2. Parse the spine (ebooklib + BeautifulSoup) in chunks; split into candidate essays (200–1,600 words); dedupe by sha256 of normalized word slices; checkpoint every item to private_extracted/*.jsonl and state/progress.json (resumable).
 3. Generate maps per Section 6 (same model/prompt versioning, temperature 0, schema-constrained). Run the private n-gram guard.
 4. Write ONLY to private_extracted/private_maps.tsv and private_extracted/private_sources.tsv.
 5. Double-label a random 20% with a differently worded prompt; report per-field agreement in reports/label_agreement.md. Fields with <70% agreement are marked low-reliability and excluded from playbook statistics and retrieval ranking.
 6. Write reports/human_review_sample.tsv: a random 10% of all maps (Store B and C) with blank columns for human verdicts. HALT for human review (G1). Never print private text in logs or reports.

PHASE 3 — PLAYBOOKS
 1. Cluster Store B + Store C maps (locally) by arc_archetype, then subject_tags/context_tags overlap. Emit a playbook only if the cluster has >=5 maps, no book >50%, and >=2 display_to_user=true examples. Emit as many as the data supports; do not pad to hit a number.
 2. Compute stats with n shown. Describe patterns in original language; no book names, authors, plots.
 3. Write the lineage file locally. Run leak_scan_local.py (8-gram vs all private text) and log verdicts. Failures -> rewrite or drop.
 4. Link linked_craft_rule_ids to existing rule_ids.

PHASE 4 — GRAPH + DATABASE  (then GATE G2 before any Neon write)
 1. build_edges.py: public nodes only (display_to_user=true essay maps, ao_insights, craft_rules, playbooks).
    - demonstrates_rule / validates_ao_insight: rule_based matching on tags first; llm_judged only to break ties; non-empty rationale; weight >=0.5.
    - structural_twin_of: same arc_archetype OR pivot_mechanism, AND disjoint subject_tags.
    - No quotas. Some essays may legitimately have zero edges. Report coverage per essay.
 2. db/schema.sql (hand-written, Neon Postgres). The database enforces ONLY rights-critical constraints. Tag vocabularies are enforced by validate_kb.py from vocab.json.
    - Tables: sources, essay_maps, ao_insights, craft_rules, pattern_playbooks, map_edges. NO tables for private data.
    - UNIQUE (source_id, store_bucket) on sources; composite FK (source_id, store_bucket) from every table that has both columns, so a row's bucket must equal its source's bucket.
    - TEXT[] + GIN on context_tags, subject_tags, technique_tags, signals_demonstrated, target_subjects, target_contexts. JSONB for beat_graph_json, recommended_beat_skeleton_json, stats_json.
    - CHECKs (valid SQL; Postgres has no "->"), applied on the tables that have the columns:
        sources:       CHECK (store_bucket <> 'public_redistributable' OR (rights_class IN ('A','B','C') AND commercial_ok='yes' AND ai_ingestion_ok='yes'))
        sources:       CHECK (store_bucket <> 'public_link_only' OR rights_class IN ('D','E'))
        every table with store_bucket: CHECK (store_bucket <> 'private_reasoning_map')   -- private rows can never be loaded
        essay_maps:    CHECK (store_bucket <> 'public_link_only' OR original_url <> '')
        essay_maps:    CHECK (origin_country_basis = 'stated_in_source' OR origin_country = 'unknown')
        map_edges:     CHECK (weight BETWEEN 0.5 AND 1.0)
    - Helper function overlap_n(text[], text[]) (see the retrieval spec).
    - Role erudite_runtime_ro with SELECT only, for the app.
    - map_edges endpoints are polymorphic and have no foreign keys. The database does NOT enforce edge integrity. validate_kb.py is the only enforcement, and seeding is admin-only, so it must run before every seed. Add this as a comment in schema.sql.
 3. seed_neon.py: reads NEON_DATABASE_URL; loads into a Neon branch if tooling is available, otherwise into a staging schema in one transaction; idempotent INSERT ... ON CONFLICT DO UPDATE; reconciles row counts and checksums (hash of sorted PKs) TSV vs DB; promotes only after human confirmation. Stale rows are removed only by a separate prune step that lists them and requires --confirm-prune. Dry-run by default.

PHASE 5 — VALIDATION + REPORT
 validate_kb.py must exit 0, asserting:
  1  every source_id/FK resolves; each row's store_bucket equals its source's store_bucket
  2  no Git-tracked file contains store_bucket=private_reasoning_map, rights_class F, or private_extracted paths
  3  public_redistributable sources: class in A/B/C, commercial_ok=yes, ai_ingestion_ok=yes
  4  public_link_only rows: sources have class D/E; essay_maps have a non-empty original_url on an allowlisted domain. (display_to_user=true rows with an empty original_url are allowed only when store_bucket=public_redistributable.)
  5  every enum/tag cell belongs to vocab.json (including beat.move allowed for its phase, beat.tension, beat.span)
  6  beat_graph_json: valid JSON; 4–6 beats; required keys present; every function is exactly lowercase, has no digits, and has <=12 words
  7  origin_country=unknown whenever origin_country_basis=unknown; context_tags/context_basis consistent; none_disclosed never combined
  8  playbooks: sample_size_total>=5; linked_public_example_ids all resolve to display_to_user=true rows (>=2); stats_json contains n
  9  edges: both endpoints resolve by type; only public nodes; weight>=0.5; rationale non-empty
  10 twin edges have disjoint subject_tags and matching arc_archetype or pivot_mechanism
  11 ao_insights: short_quote <=25 words; cycle_year and as_of_date present
  12 craft_rules: Strunk rows have source_id SRC_PD_STRUNK1918 only; section_ref matches ^Chapter (II|III), Rule N$ with N in 1–7 for II and 8–18 for III; no source_id for any Strunk & White 1959/1979/2000 edition; no row sourced from NC/ND/SA/OpenStax
  13 .gitignore blocks the required paths (verified with git check-ignore)
  14 run_log.tsv has phase=ngram_web status=PASS for every public_link_only essay_map, and phase=ngram_playbook status=PASS for every playbook
  15 every labeled row has the provenance columns filled
  16 TSV hygiene: header exact, column counts, UTF-8, LF, no tabs/newlines in cells
 Also run a URL re-check (HTTP 200, allowlisted domain) and report failures.

 reports/coverage_audit.md: row counts by store_bucket, school_bucket, subject_tags, context_tags, arc_archetype; dropped-essay rates; agreement rates; low-reliability fields; blocked/unclear URLs; pending_review items; skipped books; license flags; all human-follow-up items. State plainly that recall depends on tag quality and that no legal guarantee is made.
 reports/retrieval_examples.md: run the retrieval spec queries (Q1, Q1b, Q2, Q3) against the seeded data for the starter profile subjects={debate_mun,engineering}, contexts={low_income,non_native_english}, and show results, including the Q1b fallback if Q1 is empty.

DEFINITION OF DONE
validate_kb.py exits 0; the seed dry-run reconciles; the retrieval queries return non-empty results on the starter profile (or the report explains the gap); no private text appears in any tracked file (leak scan log attached); run_log.tsv complete; all gates passed.

BEGIN WITH PHASE 0 NOW. When Phase 0 is done, show validation output, then STOP.
```

---

**DOCUMENT 2: RETRIEVAL SPEC (give to the agent with Document 1, and keep for your chatbot)**

Parameters: `$1` = subjects `text[]`, `$2` = contexts `text[]`, `$3` = essay_ids returned by Q1 `text[]`, `$4` = minimum `cycle_year` `int`. Retrieval is tag-based, so recall depends on tag quality. The app must handle rows where `original_url = ''` (future hosted or consented essays) by showing hosted content instead of a link.

```sql
CREATE OR REPLACE FUNCTION overlap_n(a text[], b text[]) RETURNS int
LANGUAGE sql IMMUTABLE AS
$$ SELECT count(*)::int FROM unnest(a) x WHERE x = ANY(b) $$;

-- Q1: 2 matching essays + 1 cross-domain structural twin
WITH primary_matches AS (
  SELECT essay_id, store_bucket, school_admitted, original_url, arc_archetype,
         pivot_mechanism, subject_tags, beat_graph_json,
         2*overlap_n(subject_tags,$1) + overlap_n(context_tags,$2) AS score
  FROM essay_maps
  WHERE display_to_user AND subject_tags && $1
  ORDER BY score DESC, essay_id
  LIMIT 2
),
twin AS (
  SELECT m.essay_id, m.store_bucket, m.school_admitted, m.original_url, m.arc_archetype,
         m.pivot_mechanism, m.subject_tags, m.beat_graph_json, 0 AS score
  FROM primary_matches p
  JOIN map_edges e ON e.from_type='essay_map' AND e.from_id=p.essay_id
                  AND e.relation='structural_twin_of' AND e.to_type='essay_map'
  JOIN essay_maps m ON m.essay_id=e.to_id
  WHERE m.display_to_user AND NOT (m.subject_tags && $1)
    AND m.essay_id NOT IN (SELECT essay_id FROM primary_matches)
  ORDER BY e.weight DESC, m.essay_id
  LIMIT 1
)
SELECT 'primary' AS role, * FROM primary_matches
UNION ALL
SELECT 'twin', * FROM twin;

-- Q1b (fallback when Q1 returns no primary rows): context-only match
SELECT essay_id, store_bucket, school_admitted, original_url, arc_archetype, beat_graph_json
FROM essay_maps
WHERE display_to_user AND context_tags && $2
ORDER BY overlap_n(context_tags,$2) DESC, essay_id
LIMIT 2;

-- Q2: playbooks (context-aware, minimum sample size)
SELECT playbook_id, title, sample_size_total, core_pattern_summary,
       recommended_beat_skeleton_json, top_cliches_to_cut, advisor_note_regional
FROM pattern_playbooks
WHERE target_subjects && $1 AND sample_size_total >= 5
ORDER BY 2*overlap_n(target_subjects,$1) + overlap_n(target_contexts,$2) DESC,
         sample_size_total DESC, playbook_id
LIMIT 2;

-- Q3: craft rules + AO insights scoped to Q1's essays; fresh AO data only
(SELECT 'rule' AS kind, c.rule_id AS id, c.rule_name AS title,
        c.rule_principle AS body, c.diagnostic_question AS extra, e.weight
 FROM map_edges e JOIN craft_rules c ON c.rule_id=e.to_id
 WHERE e.relation='demonstrates_rule' AND e.to_type='craft_rule'
   AND e.from_id = ANY($3)
   AND c.review_status IN ('verified_against_source','founder_approved')
 ORDER BY e.weight DESC, c.rule_id LIMIT 3)
UNION ALL
(SELECT 'ao_insight', a.insight_id, a.school, a.claim_summary, a.original_url, e.weight
 FROM map_edges e JOIN ao_insights a ON a.insight_id=e.to_id
 WHERE e.relation='validates_ao_insight' AND e.to_type='ao_insight'
   AND e.from_id = ANY($3)
   AND a.cycle_year >= $4 AND a.verification_level='primary_page_verified'
 ORDER BY e.weight DESC, a.insight_id LIMIT 3);
```

If Q3 returns fewer than 3 rules, the app backfills with:

```sql
SELECT rule_id, rule_name, rule_principle, diagnostic_question
FROM craft_rules
WHERE priority = 1 AND review_status IN ('verified_against_source','founder_approved')
ORDER BY rule_id LIMIT 3;
```

---

**DOCUMENT 3: CRAFT RULES v2.2 (`data/essays/craft_rules.tsv`)**

**Note to put above this block when you hand it to the agent:**

- Save the block as `data/essays/craft_rules.tsv`. It has 15 columns (14 tab characters per line) and 19 data rows.
- **If any line has a different number of tabs** (a paste can turn tabs into spaces), STOP and ask. Do not reconstruct rows.
- Every row starts as `pending_verification`. Phase 1b checks the 11 Strunk rows against Gutenberg #37134 and sets `verified_against_source` or `needs_fix`.
- The 8 `erudite_heuristic` rows are Erudite opinion, not research findings. You approve them at G0 by editing `review_status` to `founder_approved`. The agent must not.
- Bad and good examples are Erudite-authored illustrations, not quotations from Strunk.
- Strunk Rule 17 (tense in summaries) is omitted on purpose.
- The UC PIQ row must be checked against current official UC guidance before use.
- Changes from v2.1: Patuatuli is restored in the avoid-loose-chains example, and the version is 2.2.

```tsv
rule_id	source_id	source_book	section_ref	store_bucket	category	rule_name	rule_principle	bad_example	good_example	diagnostic_question	priority	evidence_basis	review_status	version
craft.strunk1918.participial_subject	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter II, Rule 7	public_redistributable	grammar_clarity	Make an opening participial phrase fit the subject	A phrase that opens a sentence must describe the grammatical subject that follows it, or the sentence says something you did not mean.	Covered in chalk dust, the proof finally made sense to me at the blackboard.	Covered in chalk dust at the blackboard, I finally saw why the proof worked.	Does the first phrase of each long sentence describe the noun that comes right after the comma?	2	pd_text	pending_verification	2.2
craft.strunk1918.paragraph_unit	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 8	public_redistributable	structure	Make the paragraph the unit of composition	Each paragraph should advance one distinct beat or topic; break walls of text cleanly when the thought pivots.	(One 280-word paragraph mixing childhood memory, O-Level grades, club leadership, and career goals.)	Paragraph 1: the broken generator. Paragraph 2: tracing the circuit. Paragraph 3: what troubleshooting taught me about uncertainty.	Can you give each paragraph in your draft a 3-word beat title? If a paragraph needs two titles, split it.	1	pd_text	pending_verification	2.2
craft.strunk1918.topic_sentence	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 9	public_redistributable	structure	Begin each paragraph with a topic sentence	Open each paragraph with a sentence that tells the reader what the paragraph is for, and end it in line with that opening. In a narrative essay the anchor can be an image or time marker rather than a stated thesis.	(Paragraph opens with an unrelated tangent before mentioning the debate round halfway through.)	Our quarterfinal collapse began not at the podium, but in the ten silent minutes of prep beforehand.	If a reader reads only the first sentence of every paragraph, can they follow your essay's arc?	2	pd_text	pending_verification	2.2
craft.strunk1918.active_voice	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 10	public_redistributable	voice	Use the active voice	The active voice is more direct and vigorous than the passive voice; make the actor perform the verb.	A new debate club was founded by me when it was realized that students lacked confidence.	I founded our school's debate club after watching three classmates freeze during morning assembly.	Scan for "was/were + verb": where are you hiding your own agency behind passive phrasing?	1	pd_text	pending_verification	2.2
craft.strunk1918.positive_form	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 11	public_redistributable	voice	Put statements in positive form	Make definite assertions; avoid tame, colorless, hesitating, non-committal language built around "not".	I did not think the physics lab was very useful, and I was not confident in my results.	The broken oscilloscope turned our physics lab into guesswork, and my first three readings contradicted the textbook.	Where are you saying what something was NOT instead of stating directly what it WAS?	2	pd_text	pending_verification	2.2
craft.strunk1918.specific_concrete	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 12	public_redistributable	specificity	Use definite, specific, concrete language	Prefer the specific to the general, the definite to the vague, and the concrete to the abstract.	I worked hard in a difficult community project that helped many underprivileged students learn math.	Every Friday at 6 a.m., nine of my younger cousins crowded onto a plastic mat behind our garage while I chalked fractions on the wall.	Where can you swap an abstract noun ("passion", "hard work", "impact") for one physical detail the reader can see or hear?	1	pd_text	pending_verification	2.2
craft.strunk1918.omit_needless_words	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 13	public_redistributable	grammar_clarity	Omit needless words	Vigorous writing is concise; a sentence should contain no unnecessary words and a paragraph no unnecessary sentences.	Due to the fact that I have always had a deep passion for the field of computer science, I decided to start coding.	I started coding at fourteen to fix my father's inventory spreadsheet.	Which filler phrases ("due to the fact that", "always had a passion for", "it is important to note") can you cut right now?	1	pd_text	pending_verification	2.2
craft.strunk1918.avoid_loose_chains	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 14	public_redistributable	grammar_clarity	Avoid a succession of loose sentences	Do not string together endless "and / so / but" clauses; vary sentence structure to control pace and emphasis.	I joined the robotics club, and we had no parts, so I went to the market, and I bought cheap sensors, and they failed.	When our club ran out of funding, I rode a bus to Patuatuli for discount sensors, and every one failed on the first run.	Where do three or more sentences in a row have the same "I did X, and then Y" rhythm?	2	pd_text	pending_verification	2.2
craft.strunk1918.parallel_form	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 15	public_redistributable	grammar_clarity	Express coordinate ideas in similar form	Parallel grammatical structure makes complex ideas easy to read and gives prose a clean rhythm.	I enjoy writing Python scripts, to play the tabla, and arguing about history.	I write Python scripts, practice the tabla, and argue about history.	Where do your lists or comparisons break grammatical symmetry?	2	pd_text	pending_verification	2.2
craft.strunk1918.keep_related_together	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 16	public_redistributable	grammar_clarity	Keep related words together	Place modifiers next to the words they actually limit or describe, so the sentence never misleads the reader.	I nearly spent every night that winter debugging the compiler.	I spent nearly every night that winter debugging the compiler.	Check words like only, almost, and nearly: does each sit directly before the word it limits?	2	pd_text	pending_verification	2.2
craft.strunk1918.emphatic_end	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 18	public_redistributable	structure	Place emphatic words at the end	The end of a sentence or paragraph carries the strongest weight; put your sharpest insight last, not buried in the middle.	I realized I loved untangling messy logistics more than winning medals, while sorting flood relief boxes at midnight.	Sorting flood relief boxes at midnight, I realized I cared less about winning medals than untangling messy logistics.	Does the final clause of your opening and closing paragraphs land on your strongest image, or trail off?	1	pd_text	pending_verification	2.2
craft.erudite.plain_authentic_diction	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 1	public_redistributable	voice	Write in plain, natural English and cut thesaurus inflation	Ornate, artificially formal prose sounds rehearsed and hides your actual voice; precision beats big vocabulary.	As the incandescent orb of dawn illuminated the labyrinthine corridors of my nascent intellect, I embarked upon an odyssey of erudition.	At 5 a.m., I opened the chemistry past paper on our dining table before load-shedding cut the fan.	If you read this paragraph aloud to a close friend, which words would sound fake?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.earned_scale	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 2	public_redistributable	reflection	Do not overclaim life transformation	Grand claims ("this moment permanently transformed my soul") break trust; keep the takeaway proportional to the scene you actually described.	Losing that regional debate taught me everything about humanity and changed my entire destiny forever.	Losing the quarterfinal forced me to stop rehearsing rebuttals and actually listen to what my opponent was conceding.	Where are you claiming a bigger life lesson than the scene in your essay has earned?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.cut_throat_clearing	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 3	public_redistributable	opening	Test whether your essay really starts one paragraph later	First drafts often spend the opening on generic claims; check whether deleting the first paragraph improves the essay. Use details from your own life, not borrowed ones.	Since the dawn of civilization, humans have been fascinated by numbers. Growing up in Bangladesh, I also developed a keen interest in math.	My grandfather kept his shop ledger in four colors of ballpoint pen, and at age nine I tried to audit him.	What happens if you delete your entire first paragraph and open directly on your first concrete scene?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.single_moment_zoom	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 4	public_redistributable	structure	Zoom into ten minutes, not four years	In a personal statement, one small scene usually shows how your mind works better than a multi-year summary; resume-style recaps belong in the activities section. Short activity or PIQ prompts may call for a summary.	For four years I was captain of the robotics team, where we won five trophies and learned teamwork.	Twenty minutes before judging, our chassis cracked in half, and I had to choose between rebuilding or simplifying the code.	Are you recapping your resume, or putting the reader inside one concrete moment of decision?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.reflection_space	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 5	public_redistributable	reflection	Give reflection real space, not just plot	Readers learn most from how your thinking changed, so give the shift in your mental model real room. Roughly a third to a half of the essay is a working heuristic, not a measured rule.	(550 words recounting every round of an Olympiad, followed by 2 rushed sentences saying "I learned perseverance.")	(300 words on one stuck proof + 250 words unpacking how abandoning speed-drills changed how I ask questions across subjects.)	What did you believe BEFORE this moment that you no longer believe AFTER it?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.avoid_savior_framing	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 6	public_redistributable	trap	Avoid the charity or savior cliche	Casting others as people you rescued, or as proof of your gratitude, turns them into props; show them as people who taught or challenged you.	Visiting the neighborhood workshop opened my eyes to how lucky I am and made me grateful for my education.	Working beside our local electrician showed me he diagnosed transformer faults faster by ear than I could with a multimeter.	Does your draft treat another person as a prop for your own growth, or as someone who genuinely challenged your thinking?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.lived_context_texture	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 7	public_redistributable	specificity	Show local context through scene, not encyclopedia exposition	Drop lived detail directly into the scene and add a short clause of explanation only where a US reader would be lost (for example a term like HSC or IPS). Use only details from your real life.	Bangladesh is a densely populated developing nation in South Asia where power outages and resource limits are common challenges.	When the IPS, our battery backup, beeped dead mid-compile, I carried my laptop to the rooftop stairwell for the last daylight and a neighbor's Wi-Fi.	Where are you explaining your country like a textbook instead of letting the reader step into your actual room or street?	1	erudite_heuristic	pending_verification	2.2
craft.erudite.uc_piq_directness	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 8	public_redistributable	structure	Match register to prompt type (UC PIQ vs. personal statement)	UC Personal Insight Questions are short and prompt-specific: answer the question plainly and early, then support it with specifics, rather than building suspense through extended metaphor. Verify against current official UC guidance.	(350-word abstract metaphor comparing a monsoon storm to leadership growth for a UC PIQ.)	Direct opening naming the concrete organizational bottleneck, two specific changes implemented, the measurable result, and what you would refine next.	If this is a UC PIQ or short state-school prompt, can the reader identify your concrete answer in the first two sentences?	2	erudite_heuristic	pending_verification	2.2
```

---

**Before you run it**

1. **Manifest.** Fill in `sha256`, `book_type`, `drm_free`, and `llm_processing_ok` for every book. `llm_processing_ok=yes` is your decision that you've checked the EPUB license and the API provider's data-retention terms. A blank value means the agent skips the book.
2. **G0.** After Phase 0, open `craft_rules.tsv` and change the 8 `erudite_heuristic` rows to `founder_approved` yourself, once you agree with them.
3. **One phase per session.** Paste Document 1, then say "continue with Phase N" after you've reviewed each report. Hand over Document 2 with it.
4. **Tab check.** If `craft_rules.tsv` fails the 15-column check, your editor converted the tabs. Re-save it with real tab characters.
5. **If most of your books are literary anthologies**, the agent will stop at Phase 2, because fields like `school_admitted` and `prompt_type` won't fit them. You'd then need a variant schema.
6. **Two judgment calls the prompt leaves to you.** Whether hosted-model processing of your owned books is acceptable under their licenses, and whether private-derived playbooks suit your risk tolerance. I can't settle either, and this isn't legal advice.

---

# PART II — v3.1.1 PRE-FLIGHT AMENDMENTS

_The eight in-place edits made after a pre-flight review caught a formatting break and four spec catches. Superseded by Part IV._

**Review of the pre-flight check**

The critique's four catches are real bugs in my v3.1. I'd change one of its fixes, and it missed two further problems. "Architecturally ready" is also too strong: nothing has been run, so call it "ready for Phase 0". Phase 0 exists to catch what a document review can't.

| Catch | Verdict | Notes |
|---|---|---|
| Newlines and tabs stripped in the export | **Probably right, but I can't see your file.** | Tabs often turn into spaces when pasted through chat, markdown, or a viewer, so a file saved from a copy can lose them. Phase 0 step 6 would stop the run, as designed. |
| `human_review_sample.tsv` leaks Store C rows into tracked `reports/` | **Correct.** | My bug. It violates H2 and fails Check #2. |
| `evidence_basis` has no value for CC BY rules | **Correct.** | My bug. The validator would reject legitimate Phase 1b rows. |
| `cycle_year` format is unspecified | **Correct, but the proposed definition is vague.** | I define it precisely below. |
| `leads.tsv` is not gitignored | **Correct.** | Move it to `state/`. |
| Check #15 fails on tables without provenance columns | **Right problem, wrong fix.** | See below. |

**Check #15.** The critique weakens the check so it validates "whichever columns exist". But `ao_insights` rows are LLM-summarized and tagged, so they need provenance. Add the columns instead, and exempt only `craft_rules`, which is founder-authored.

**Two more problems the critique missed**

1. **Per-book stats in tracked reports.** `coverage_audit.md` is Git-tracked and reports dropped-essay rates "per book". That puts private book identities and counts into Git. Per-book numbers must go to a private report, with only aggregates in the tracked one.
2. **`ao_insights` has no `store_bucket`.** The composite FK `(source_id, store_bucket)` can't cover it, so its rights bucket isn't enforced. Add the column.

I also added a rule for empty array cells. A naive loader turns `""` into `{""}` instead of `{}`, which silently breaks the `&&` overlap queries.

**In-place edits to Document 1**

I'm giving find-and-replace edits instead of an appended block, for the reason I gave last time: an override at the bottom contradicts the body and the validator checks.

**E1. Section 2 layout.** Replace the `reports/{...}` line with:
```text
reports/{coverage_audit.md, human_review_sample_public.tsv, label_agreement.md, retrieval_examples.md}   # tracked: aggregates and public items only
```
Add these lines under the layout:
```text
private_extracted/human_review_sample_private.tsv   # local
private_extracted/private_report.md                 # local; per-book stats, drop rates, agreement by book
state/leads.tsv                                     # local (inside gitignored state/)
db/retrieval.sql                                    # saved by the human from Document 2, with real newlines
```

**E2. Phase 2 step 6.** Replace it with:
```text
6. Write a random 10% sample of Store B maps to reports/human_review_sample_public.tsv and a random 10% of Store C maps to private_extracted/human_review_sample_private.tsv, each with blank columns for human verdicts. HALT for human review (G1). Never print private text, book titles, or book IDs in tracked files or logs.
```

**E3. Reporting rules.** Add to Section 6, after the n-gram guard bullets:
```text
- Per-book statistics (drop rates, agreement, guard failures) go ONLY to private_extracted/private_report.md. Tracked reports (coverage_audit.md, label_agreement.md, run_log.tsv) contain aggregates across all private books combined, with no book IDs or titles. The >15% per-book stop rule is evaluated locally, and the agent reports "a book exceeded the threshold" to the human without naming it in tracked files.
```

**E4. Section 4.** Replace the `evidence_basis` line with:
```text
evidence_basis: pd_text | oer_cc_by | erudite_heuristic
```
Phase 1b step 4 stays as is. Rows with `oer_cc_by` must also have `attribution_text` filled in `sources.tsv`.

**E5. Section 3, add this paragraph:**
```text
TYPES: cycle_year = 4-digit integer, the fall year of intended matriculation the page applies to (e.g. 2026); never "2026-27". as_of_date = YYYY-MM-DD. retrieved_at, accessed, labeled_at = ISO 8601 UTC. http_status, priority, sample_size_* = integers. weight = decimal. display_to_user, robots_ok = true|false (lowercase). Pipe-separated cells load as text[]; an EMPTY cell loads as '{}', never '{""}'. Empty JSON cells load as NULL. seed_neon.py must cast and fail on any value that does not parse.
```

**E6. Section 5, replace the two headers.** Everything else under each stays.
```text
data/essays/ao_insights.tsv
 insight_id source_id store_bucket school school_bucket cycle_year as_of_date intl_aid_note authority_tier speaker_name speaker_role topic_tag applies_to_subjects applies_to_contexts claim_type claim_summary short_quote quote_locator catalyst_rationale original_url accessed verification_level labeler_model prompt_version labeled_at confidence human_reviewed

data/essays/pattern_playbooks.tsv
 playbook_id source_id store_bucket title target_subjects target_contexts arc_archetype sample_size_total sample_size_link_examples stats_json core_pattern_summary recommended_beat_skeleton_json top_cliches_to_cut linked_craft_rule_ids linked_public_example_ids advisor_note_regional labeler_model prompt_version labeled_at confidence human_reviewed
```
Add `ao_insights` to the list of tables with the composite FK and the `store_bucket <> 'private_reasoning_map'` CHECK in Phase 4 step 2. Q3 only reads columns that still exist, so Document 2 is unchanged.

**E7. Phase 0 step 5.** Change `a local leads.tsv (gitignored)` to `state/leads.tsv (gitignored)`.

**E8. Phase 5 check #15.** Replace it with:
```text
15 provenance: ao_insights, essay_maps, pattern_playbooks have labeler_model, prompt_version, labeled_at, confidence, human_reviewed filled. map_edges has labeler_model (use "rule_based" for rule-based edges) and prompt_version filled. craft_rules is exempt (founder-authored; governed by review_status).
```

**Two file-handling checks**

**1. Document 3 (the TSV).** The v2.2 block in my last message is unchanged by these edits, so you don't need to take a copy from the critique. Save it in a real editor, not through a chat window or a markdown viewer. Then run this before launching the agent:
```bash
awk -F'\t' '{print NF}' data/essays/craft_rules.tsv | sort | uniq -c
```
You should see exactly one line, `20 15` (1 header plus 19 rows, all with 15 fields). Anything else means the tabs were lost, so re-save the file.

**2. Document 2 (the SQL).** Save it as `db/retrieval.sql` from a source that has real line breaks. If the whole file sits on one line, every `--` comment swallows the rest of it, as the critique said. Confirm with `wc -l db/retrieval.sql`; it should show well over 40 lines.

**What still isn't verified**

- The Gutenberg #37134 ID, the CSU Pueblo authors and license, and the OpenStax terms.
- Whether Patuatuli and Elephant Road are the right markets for those examples, which is your call.
- `llm_processing_ok` for each book, which depends on your EPUB licenses and the API provider's retention terms.

If you'd rather have one clean file than eight edits, I can reissue the full v3.1.1 Document 1 with all of this applied. It will be long.

---

# PART III — CONSOLIDATED ISSUE REGISTER

_Defects found by **executing** v3.1's DDL and retrieval SQL on PostgreSQL 16 and by segmenting all 8 owned EPUBs. Every bug here was reproduced, not inferred. Note the two corrections above._

## Erudite Essays — Consolidated Issue Register

`date=2026-12-01` · `scope=the v3.1 plan in "Any improvements _ ERUDITE ESSAYS — DEEPSEEK V4.1 MAX CLI EX 2.md"`
`evidence=8 owned EPUBs (measured) + live PostgreSQL 16 execution of the plan's own DDL and SQL`
`status=NOT legal advice. Every claim below is either measured from the books or reproduced by running the plan's SQL.`

#### Corpus count convention (read this before quoting any number)

Essay counts depend on the minimum-length threshold, so state the threshold whenever you cite a count:

| threshold | canonical essays | note |
|---|---|---|
| ≥120 words | 324 | includes 31 short-form pieces |
| **≥150 words** | **316** | **the working number used throughout this document** |
| ≥200 words | 306 | |
| ≥250 words | 293 | |

Works are constant: **6 distinct works from 8 files** (Ivy 3rd≡4th, Accepted 2nd≈3rd).
Median length 522–528w depending on threshold; p05 184w; p95 888w; max 1,770w.

This document supersedes my earlier chat commentary. It merges (a) what I found by actually reading the
private books, (b) what I found by actually executing the plan's SQL against a real Postgres instance, and
(c) what the rights-first audit and the resource-bank verification changed. Issues are ordered by whether
they will silently corrupt data, break at runtime, or merely mislead.

Line numbers refer to the plan file as of 2026-12-01 (1,679 lines).

---

### Part 1 — Runtime bugs, proven by execution

I built the plan's schema (Document 1 §7 Phase 4) in Postgres 16, seeded it with 6 realistic essay maps,
2 AO insights, 3 craft rules, 1 playbook and 5 edges, then ran Document 2's Q1 / Q1b / Q2 / Q3 verbatim.
These four failures are not theoretical.

#### BUG-1 · Q1's structural twin never fires (silent, high impact)
**Where:** Document 2, Q1 `twin` CTE.
**What happens:** Q1 joins `e.from_id = p.essay_id` and `e.to_id = m.essay_id`. That assumes the twin edge
points *away from* the primary essay. Edge-building in Phase 4 §1 has no rule about direction, so the agent
will write edges whichever way it happens to iterate. When an edge points the other way (twin → primary),
Q1 finds nothing and returns only the 2 primaries.
**Proof:** I seeded `e5: ess.ham.002 -> ess.jhu.001` (`structural_twin_of`). Q1 returned 2 rows, no `twin` row.
Reverse lookup for a twin of `ess.ham.001` returned 0 rows.
**Fix:** make the twin self-joining and direction-agnostic:
```sql
twin AS (
  SELECT m.*, 0 AS score
  FROM primary_matches p
  JOIN map_edges e
    ON e.relation='structural_twin_of' AND e.from_type='essay_map' AND e.to_type='essay_map'
   AND (e.from_id = p.essay_id OR e.to_id = p.essay_id)
  JOIN essay_maps m ON m.essay_id = CASE WHEN e.from_id = p.essay_id THEN e.to_id ELSE e.from_id END
  WHERE m.display_to_user AND NOT (m.subject_tags && $1)
    AND m.essay_id NOT IN (SELECT essay_id FROM primary_matches)
  ORDER BY e.weight DESC, m.essay_id
  LIMIT 1
)
```
Also add a Phase 4 §1 rule: **one edge per twin pair**, canonical direction `from_id = lower(essay_id)`, and a
validator check that no pair appears twice in both directions.

#### BUG-2 · Q1b's fallback is dead code with `none_disclosed` (silent, high impact)
**Where:** Document 2, Q1b.
**What happens:** Five of six essays in my realistic seed have `context_tags = {none_disclosed}`, because
that is what §6 mandates when the author discloses nothing. Q1b filters `context_tags && $2` where `$2` is
a student's real tags like `{low_income,non_native_english}`. `none_disclosed` never overlaps those, so
**Q1b returns zero rows** for exactly the essays it exists to rescue. If the student's own profile is empty,
`context_tags && '{}'` also matches nothing.
**Proof:** `q1b_matches_low_income = 0`; `q1b_with_empty_student_contexts = 0`, against 6 public essays.
**Fix:** either
(a) expand the fallback:
```sql
WHERE display_to_user
  AND ( context_tags && $2
        OR 'none_disclosed' = ANY(context_tags)
        OR cardinality($2) = 0 )
ORDER BY (context_tags && $2) DESC, overlap_n(context_tags,$2) DESC, essay_id
```
or (b) keep a parallel **`topic_tags`** array (`family`, `identity`, `stem`, `service`, `athletics`, …) that is
populated for every essay from its subject matter, and let Q1b fall back on that. (b) is better for advising
recall and is cheap: the books' own chapter taxonomy already gives it to you for free — 15 shared chapters
across the three Tanabe volumes.

#### BUG-3 · `public_redistributable` essays reach users with no content (breaks UI)
**Where:** Document 2 Q1/Q1b `SELECT`, interacting with Document 1 §7 Phase 4's CHECK
`CHECK (store_bucket <> 'public_link_only' OR original_url <> '')`.
**What happens:** The CHECK only constrains `public_link_only`. A `public_redistributable` essay (class C
consented essay, or Erudite-original) is allowed to have `original_url = ''`. Q1 returns it with
`store_bucket='public_redistributable'` and an empty URL. The retrieval spec (line 1410) says "the app must
handle rows where original_url = '' by showing hosted content" — but **there is no hosted-content column
anywhere in the schema**, no `body_ref`, no storage bucket, no `consent_ref`. The app receives an essay row
with nothing to show.
**Proof:** `ess.csu.001` and `ess.erudite.001` are returned by a `display_to_user AND original_url=''` query.
**Fix:** pick one and write it into the schema now, because it changes the table:
- v1: add `CHECK (NOT display_to_user OR original_url <> '')` and a `content_ref text DEFAULT ''` column; the app
  renders `original_url` if non-empty, else `content_ref`, else hides the card.
- Until hosting exists: **do not create class-C rows with `display_to_user=true`**. Add that to the validator.

#### VERIFIED-OK · The composite FK design is sound
I tested it rather than trusting it. `essay_maps` and `ao_insights` correctly reject a row whose
`store_bucket` differs from its source's bucket, and reject a nonexistent `source_id`. When I added the
composite FK to `craft_rules` and `pattern_playbooks` (which the plan specifies at Phase 4 §2 but my first
harness pass had omitted), they reject drift too, while legitimate rows still load.
**No change needed** — but the validator must assert that *every* table with both columns actually has the
constraint, because forgetting one is silent. That is check #1 below.

#### BUG-4 · Q3 silently mixes two different `weight` scales (misleading output)
**Where:** Document 2 Q3, the `UNION ALL` of rules and AO insights.
**What happens:** Both branches emit a single `weight` column, but the two weights mean different things
(rule-match confidence vs insight-match confidence) and are ordered independently, then concatenated. The
consumer cannot tell which row is a stronger signal, and `ORDER BY` at the app layer will interleave them
meaninglessly. Minor, but it makes any "top 3 recommendations" UI dishonest.
**Fix:** emit `kind` (already present) plus a normalised `rank_within_kind` (`row_number() OVER (ORDER BY
weight DESC)`) and sort the UI by kind first.

---

### Part 2 — Data-corruption bugs in the EPUB phase (measured on the actual books)

These are the ones that will quietly shrink or skew the corpus. Measured on all 8 owned EPUBs.

#### BUG-5 · The 200–1,600-word spine filter deletes 100 of 124 essays in two books
**Where:** line 1344 (Phase 2 §2), and its v2 twin at line 271.
**What happens:** "Parse the spine … split into candidate essays (200–1,600 words)" treats one spine file as
one essay. True for Harvard and 50 Ivy; false for the Tanabe Stanford and UC volumes, which bundle 5–8
essays per chapter file.

| book | spine items | essays | essays inside a >1,600w spine |
|---|---|---|---|
| 100 Harvard | 22 | 96 | 0 |
| 50 Ivy (3rd) | 84 | 63 | 0 |
| **50 Stanford** | 29 | 63 | **52** |
| **50 UC** | 27 | 61 | **48** |
| Accepted (3rd) | 24 | 10 | 1 |

Failure is silent: the file just fails the size gate. Phase 3 then computes playbook statistics on a corpus
that excludes most UC and Stanford essays.
**Fix:** split on each book's own boundary convention *before* the word filter:

| book | boundary marker | end marker |
|---|---|---|
| 100 Harvard Independent | `^Name College: School$` | `COMMENT:` |
| 50 Ivy / Stanford / UC | `^“Title”$` then author then college | `ANALYSIS` |
| Accepted 50 | title / `Name` / `City, ST` / bio / `College` | `Why This Essay Succeeded` |
| Princeton Review | applicant `Name` + `Stats` | `where this student got in` |

Then apply a `150–1,800` filter to the segmented essays. Measured canonical length: median 528w,
p05 185w, p95 891w, max 1,770w.

#### BUG-6 · Exact-hash dedupe misses 40 of 53 duplicate essays in Accepted 2nd vs 3rd
**Where:** line 1344, "dedupe by sha256 of normalized word slices".
**What happens:** `sha256` of normalized words catches identical reprints (Ivy 3rd vs 4th: 53/53 hit) but
not light re-edits. Accepted 2nd vs 3rd: only **13 of 53** hit on exact hash; `difflib` similarity on one pair
was **0.998** — a single inserted section heading ("The Slice of Life") defeats the hash. 40 duplicate essays
survive and enter Phase 3 as independent evidence. If both Accepted editions are processed, that book's
effective contribution is inflated from ~55 to ~118 essays before dedupe.
**Fix:** keep the exact hash as a fast path, then a shingle near-dup pass:
```python
# 10-gram shingles, Jaccard >= 0.60 => duplicate
```
That caught 53/53 on Accepted and 0 false positives across the other 5 works.

#### BUG-7 · `no single book >50%` is unsatisfiable against 6 works
**Where:** lines 659 / 1190 (public/private boundary), and 752 / 1285 (`sample_size_total >= 5`).
**What happens:** There are **6 distinct works**, not 15: sizes 96 / 63 / 54 / 54 / 52 / 5 essays
(≥120w threshold; 96 / 55 / 54 / 54 / 52 / 5 at ≥150w). A playbook needs ≥5 maps with no work >50% of the
cluster. Any single-book cluster is forbidden, and so is any cluster that leans on the 5-essay Accepted-3rd
append. The rule was written for "15 books."
**Fix:** set the dominance cap to **65%** (still prevents a single book from dictating a pattern) or demote it
to a reported warning with a hard floor of "no single work >80%". Also record `work_count` in `stats_json`.

#### BUG-8 · The 8 books are 6 works; "15-book" language leaks into design assumptions
**Where:** scattered; e.g. line 334's comment "backed by the private 15-book EPUB stats".
**What happens:** It is a comment, so it will not leak to users — but `sample_size_mapped` and any
"n books" phrasing will be wrong, and the plan's risk model assumes a bigger corpus than exists.
**Fix:** hard-code the truth: **6 works, 316 unique essays, ~292 in the 250–1,600w band**. Say "6 works"
everywhere. Keep the number out of user-facing copy entirely (the plan already requires this at line 1191).

---

### Part 3 — Labeling-model gaps (measured against the books)

#### GAP-1 · No slot for argument-form essays (~15% of the corpus)
`arc_archetype` (line 1234) and `pivot_mechanism` (line 1236) assume narrative. Measured in 421 segmented
essays: **14** are career-aspiration arguments ("my reasons for wanting to be a doctor"), **37** are identity
statements, **9** object-lens, **50** place-lens, **3** are cartoons with no prose at all. An argument essay
has a thesis and supports, not a pivot. Forcing `pivot_mechanism` produces fabricated labels.
**Fix:** add
- `essay_form`: `narrative_scene | thematic_montage | argument_thesis | portrait_of_other | object_or_place_lens | identity_statement | letter_to_reader | comic_absurdist | visual_nontext`
- `grain`: `single_moment | short_span | multi_year_span | conceptual`
- `length_band`: `brief_<300 | standard_300_650 | long_650_900 | extended_>900`
and make `pivot_mechanism` **nullable** with `pivot_basis`.

#### GAP-2 · `ao_commentary_summary` flattens the best asset
**Where:** line 1273 `essay_maps` schema, and `ao_insights` generally.
**Measured:** 284 of 316 canonical essays carry editorial analysis. **67–100%** of those analyses contain
explicit criticism (Harvard 67%, Ivy 94%, Stanford 96%, UC 100%, Accepted 90%). That criticism is the most
valuable thing in these books for a coaching bot, and one `*_summary` column destroys it.
Also: Harvard's 123 comments are signed by **21 people** whose roles are listed on page viii — a mix of
former admissions directors (Wellesley, Princeton) and high-school counselors. Labelling all of it
`T1_AO_PRIMARY` is factually wrong.
**Fix:** replace `ao_commentary_summary` with:
`commentary_present bool`, `commentator_tier (ao_primary|counselor_expert|editor_analysis|peer_student)`,
`commentator_role_stated text`, `praise_points text[]`, `critique_points text[]`,
`verdict (endorsed|endorsed_with_reservations|mixed|critical)`.
Controlled vocabulary for points: `voice, specificity, structure, humor, risk_taking, reflection, authenticity, topic_choice`.

#### GAP-3 · `school_admitted` and `prompt_type` are treated as universal; they are not
**Where:** lines 1230, 1233, 1273.
**Measured:** 177 of 316 essays state an admitted school. **56** print the prompt. **0** have school + prompt +
commentary together. Princeton Review states outcomes for ~89 applicants but prints only 62 essays, so school
and essay do not always co-occur; Stanford and UC print "Accepted by …" on 54 UC essays but the Ivy volume
prints none.
**Fix:** `school_admitted`, `prompt_type`, `school_bucket` are **nullable**, each with a `*_basis`
(`stated_in_source|unknown`). Add `prompt_family` alongside `prompt_type`, because the books contain real
families your enum lacks: `roommate_letter` (7 essays), `intellectual_experience` (9), `meaningful_thing` (7),
`uc_piq_world_you_come_from` (14), `uc_piq_personal_quality` (18).

#### GAP-4 · `context_basis` is per row but must be per tag
**Where:** lines 1251, 1273.
**What happens:** One row can have `first_gen` stated and `low_income` inferred; a single `context_basis` can
express neither. The plan's own anti-inference rule (§6) requires per-attribute honesty.
**Fix:** `context_basis` becomes a parallel array aligned to `context_tags`, or a JSONB
`context_evidence: {"first_gen":"stated_in_source","low_income":"unknown"}`. Validator enforces
`len(context_tags)==len(context_basis)` and that no `unknown` tag is used for retrieval ranking.

#### GAP-5 · `reflection_level` is fine; `span` is not used consistently
`reflection_level` (line 1238) is good. But `beat.span` (1248) is used in Q-side code and in
`recommended_beat_skeleton_json` while `stats_json` (line 1285) still talks about `pct`. Make sure no residual
`pct` survives anywhere: the plan's own critique at line 1049 removed it. Grep for `"pct"` before build.

---

### Part 4 — Things the plan says that are now known to be wrong or stale

| # | Claim in plan | Reality | Action |
|---|---|---|---|
| S-1 | `book_type` may be `literary_essay_anthology` and the agent must stop (line 1159) | All 8 files are `admissions_essay_collection`. The stop condition will not fire. | Keep the guard; update the comment so nobody designs a variant schema "just in case". |
| S-2 | "15 commercial books" / "15-book EPUB stats" (line 334) | 6 distinct works (2 pairs are duplicate editions). | Fix the number in comments and any `sample_size` narration. |
| S-3 | `arc_archetype` covers the corpus (1234) | Covers ~85%. Argument/portrait/comic forms have no slot. | See GAP-1. |
| S-4 | `ao_commentary_summary` captures AO commentary | Commentary is mostly counselors/editors, not AOs, and mostly critical. | See GAP-2. |
| S-5 | Starter profile `{debate_mun,engineering} × {low_income,non_native_english}` will return results | 2 essays corpus-wide match both axes. Subject-only matches 52. | Change Definition of Done (line 1401) to subject-only, or add consented essays. |
| S-6 | OpenStax is a candidate Store A ingestion source (line 791) | **CC BY-NC-SA 4.0** + explicit anti-AI-ingestion clause. Already corrected in the Rights-First audit. | Ensure Phase 1 §1 text is updated to match the audit, not the older draft. |

#### VERIFIED-OK · Things I tried to break and could not

Recording these matters as much as the bugs, so the fix list stays focused:

| design element | test | result |
|---|---|---|
| Composite FK `(source_id, store_bucket)` | insert an essay claiming `public_redistributable` under a class-D source | **blocked** |
| Composite FK, unknown source | insert an essay citing `SRC_DOES_NOT_EXIST` | **blocked** |
| `pattern_playbooks.sample_size_total >= 5` | insert n=4 | **blocked** |
| `pattern_playbooks.sample_size_link_examples >= 2` | insert n=1 linked example | **blocked** |
| `map_edges.weight BETWEEN 0.5 AND 1.0` | insert weight 0.2 | **blocked** |
| `essay_maps` private-bucket CHECK | insert `store_bucket='private_reasoning_map'` | **blocked** |
| `sources` redistributable invariant | class E + `commercial_ok=yes` in redistributable | **blocked** |

The rights architecture and its DB enforcement are genuinely solid. The bugs are in retrieval and extraction,
not in the rights model.

---

### Part 5 — Resource bank consequences (what the agents are establishing)

Live checks already done by me before dispatch: JHU, Hamilton, Conn College, Yale essay topics, MIT
admissions, Common App, Purdue OWL, OpenStax Writing Guide, Milne/Geneseo Strunk all return 200;
`gutenberg.org/ebooks/37134` returned **503** from this host (likely bot-blocking, not a dead work — needs a
retry with a different UA or the `gutenberg.org/cache/epub/37134/` path).

The bank enforces what the plan only states in prose:
1. `public_redistributable` requires class A/B/C **and** `commercial_ok=yes` **and** `ai_ingestion_ok=yes` —
   same invariant as the plan's CHECK, enforced in Python before it ever reaches `data/sources.tsv`.
2. `X_reject` rows (unauthorized reposts) are captured but never projected into the plan's sources file.
3. Columns 1–19 of `resource_bank/sources.tsv` are byte-identical to the plan's `data/sources.tsv`, so the bank
   is a drop-in, not a parallel format.

One correction to the plan this implies: the plan's `sources.tsv` has **no `quality_tier`**, so it cannot
express "official page, but only a lead" vs "official page, cite freely". That distinction matters and exists
only in the bank. If you want it in Neon, add `quality_tier` to the schema as a 20th column.

---

### Part 6 — Fix list, in build order

**Must fix before Phase 2 (EPUB)**
1. BUG-5 — per-book segmentation, then the word filter.
2. BUG-6 — shingle near-dup pass.
3. BUG-7 — dominance cap 50% → 65%, plus `work_count` in stats.

**Must fix before Phase 4 (DB)**
4. BUG-1 — direction-agnostic twin join + canonical edge direction.
5. BUG-2 — Q1b `none_disclosed` / empty-profile fallback (+ optional `topic_tags`).
6. BUG-3 — decide `content_ref` vs "no hosted rows in v1", add the matching CHECK.
7. BUG-4 — `rank_within_kind` in Q3.

**Must fix before Phase 1b / labeling**
8. GAP-1 — `essay_form`, `grain`, `length_band`; nullable `pivot_mechanism`.
9. GAP-2 — split commentary fields + `commentator_tier`.
10. GAP-3 — nullable `school_admitted`/`prompt_type` with `*_basis`; add `prompt_family`.
11. GAP-4 — per-tag `context_basis`.

**Copy edits**
12. S-2 (6 works), S-5 (Definition of Done), S-6 (OpenStax), and grep for residual `pct`.

**Optional but recommended**
13. Add `quality_tier` to `sources` so Neon can distinguish lead from citable.
14. Add `topic_tags text[]` for Q1b recall.

---

### What I did not change

The rights architecture (A–F, three buckets, private-never-in-Neon, n-gram guard, `map_edges` having no FKs and
being validator-enforced) is sound and I am not proposing edits. The craft-rules companion (Document 3) is
internally consistent. The decision to keep private essays out of Git *and* Neon is right and the schema
supports it.

---

# PART IV — FINAL RECONCILED BUILD SPEC v3.3

_The spec after Sonnet's adjudication of Part III. This is the version Sonnet and Neon were asked to confirm in Parts V–VI._

## Final Reconciliation: Sonnet Adjudication + v3.2 → v3.3 Lock

### 1. Verdict: Adopt Sonnet's Adjudication Almost Verbatim

Sonnet caught **four genuine improvements** over my v3.2 patch that you should take immediately:

1. **BUG-4 (`Q3` duplicate rows):** I missed that `e.from_id = ANY($3)` returns the same `craft_rule` or `ao_insight` multiple times if 2+ retrieved essays link to it. Splitting into `Q3a`/`Q3b` with `GROUP BY` + `count(*) AS supporting_essays, max(weight) AS max_weight` fixes a real runtime bug.
2. **BUG-2 (`Q1b` honest ranked fallback):** Dropping `topic_tags` and returning `'fallback_unmatched' AS match_tier` ordered by `overlap_n(context_tags,$2) DESC, overlap_n(subject_tags,$1) DESC` is strictly cleaner and avoids a duplicate taxonomy.
3. **BUG-3 (Revert `content_ref` for v1):** Sonnet is right—don't ship a dead `content_ref` column before hosting exists. Keep `CHECK (NOT display_to_user OR original_url <> '')` and forbid displayed class-C rows until hosting is built.
4. **D1 / D2 / D3 schema tightening:**
   - Adding `work_id` + `lineage_id` (grouping the 3 Tanabe volumes as one lineage) is a major statistical catch.
   - Using `pivot_mechanism = 'none_applicable'` + `arc_archetype = 'thesis_and_supports'` beats nullable enums; dropping `grain`, `length_band`, `pivot_basis`, `commentator_role_stated`, and `commentary_verdict` cuts bloat and leakage risk.
   - Raising the word cap to `150–2,000` (giving headroom above the 1,770w max) and flagging `<70%` agreement instead of auto-dropping fields are both strictly better.

---

### 2. Two Tiny Edge Cases to Tighten in Sonnet's Rules

1. **D1 Tanabe lineage loophole:** Sonnet's rule (`n_unique >= 6, work_count >= 3, lineage_count >= 2, largest_work_share <= 0.60`) still lets the 3 Tanabe volumes supply **5 of 6 essays (83% single-lineage)** (`2 + 2 + 1` Tanabe + `1` Harvard → `work_count=4, lineage_count=2, largest_work_share=0.33`).
   - **Fix:** Add `largest_lineage_share <= 0.75` (or report `largest_lineage_share` in `stats_json` and halt if `> 0.75`).
2. **Jaccard dedupe threshold (`0.50` vs. `0.60`):** Your agent *measured* 10-gram Jaccard `>= 0.60` on the actual 8 files and got **53/53 Accepted duplicates and 0 false positives**. Keep `0.60` as the auto-collapse cutoff, and log borderline pairs in `[0.45, 0.60)` to `private_extracted/dedupe_borderline.tsv` rather than lowering blindly to `0.50`.

*(Also keep the four v3.2 items that weren't in the shortened register you sent Sonnet: stated-only `context_tags` with no parallel array, `quality_tier` as column 20 on `sources.tsv`, composite FK validation across all 4 tables, and the Gutenberg `cache/epub/37134/pg37134.txt` fallback.)*

---

### 3. Single Source of Truth — Copy-Paste v3.3 Patch Block for Your CLI Agent

Paste this verbatim to your CLI agent. It supersedes both v3.2 and the raw issue register:

```text
FINAL LOCKED PATCH SPEC (v3.3 — APPLY AND BUILD)

Apply these exact decisions across config/vocab.json, db/schema.sql, scripts/*, and the retrieval SQL. This supersedes prior issue-register proposals:

1. EDGES & SYMMETRY (BUG-1):
   - Symmetric relations (`structural_twin_of`, `contrasts_with`): store one canonical edge per pair with byte-wise `from_id < to_id`, no self-loops (`from_id <> to_id`), and `UNIQUE (from_type, from_id, relation, to_type, to_id)`.
   - Keep the direction-agnostic JOIN in Q1 as defense in depth.
   - Directional relations (`demonstrates_rule`, `validates_ao_insight`, `feeds_playbook`, `recommended_read_for`) stay as written.

2. RETRIEVAL SQL (BUG-2, BUG-3, BUG-4, Q2):
   - BUG-2 (Q1b): Do NOT add `topic_tags`. Replace Q1b with a ranked fallback returning `'fallback_unmatched' AS match_tier`:
       SELECT essay_id, store_bucket, school_admitted, original_url, essay_form, arc_archetype,
              beat_graph_json, 'fallback_unmatched' AS match_tier
       FROM essay_maps
       WHERE display_to_user
       ORDER BY overlap_n(context_tags,$2) DESC, overlap_n(subject_tags,$1) DESC, essay_id
       LIMIT 2;
     (Handles empty $1/$2 cleanly; app surfaces `match_tier` to user.)
   - BUG-3 (v1 link-only enforcement): Enforce `CHECK (NOT display_to_user OR original_url <> '')` on `essay_maps` across ALL buckets. Do NOT add `content_ref`/`consent_ref` yet; forbid displayed class-C rows in `validate_kb.py` until hosting is built.
   - BUG-4 (Split Q3 + deduplicate): Split Q3 into `Q3a` (craft rules) and `Q3b` (AO insights), removing the UNION and shared weight column. Aggregate per target so shared edges don't duplicate rows:
       -- Q3a (rules):
       SELECT c.rule_id, c.rule_name, c.rule_principle, c.diagnostic_question,
              count(*)::int AS supporting_essays, max(e.weight) AS max_weight
       FROM map_edges e JOIN craft_rules c ON c.rule_id = e.to_id
       WHERE e.relation='demonstrates_rule' AND e.to_type='craft_rule'
         AND e.from_id = ANY($3)
         AND c.review_status IN ('verified_against_source','founder_approved')
       GROUP BY c.rule_id
       ORDER BY supporting_essays DESC, max_weight DESC, c.rule_id
       LIMIT 3;
       -- Q3b (AO insights): same GROUP BY a.insight_id pattern, filtering a.cycle_year >= $4 AND a.verification_level='primary_page_verified'.
   - Q2: Remove the hardcoded `sample_size_total >= 5` filter from Q2 SQL (emission gate + DB CHECK `>= 6` enforces it).

3. EPUB SEGMENTATION, DEDUPE & MANIFEST (BUG-5, BUG-6, BUG-8):
   - Add `work_id` and `lineage_id` columns to `private_books/manifest.tsv` (the 3 Tanabe volumes share one `lineage_id`; duplicate editions like Ivy 3rd/4th and Accepted 2nd/3rd share one `work_id`).
   - Run per-book boundary segmentation BEFORE length filtering; use length band `150–2,000` words and report drops by length band. Skip visual/non-text cartoons and log `SKIP_NONTEXT` in `private_extracted/private_run_log.tsv`.
   - Dedupe via exact normalized SHA-256 fast path + 10-gram shingle Jaccard `>= 0.60` (log borderline `[0.45, 0.60)` pairs to `private_extracted/dedupe_borderline.tsv`).
   - Update corpus references from "15 books" to the measured 6 distinct works (316 canonical essays at >=150w).

4. PLAYBOOK EMISSION GATE (D1):
   - Cluster by `essay_form` first, then `subject_tags`/`arc_archetype` (do NOT target playbooks on sparse `school_bucket` or `prompt_type`).
   - Emit ONLY when: `n_unique >= 6`, `work_count >= 3` (by `work_id`), `lineage_count >= 2` (by `lineage_id`), `largest_work_share <= 0.60`, `largest_lineage_share <= 0.75`, and `>= 2` `display_to_user=true` examples.
   - Store `n`, `work_count`, `lineage_count`, `largest_work_share`, `largest_lineage_share`, and an exemplar-vs-population caveat in `stats_json`.
   - If these thresholds yield 0 playbooks, report near-misses and STOP—do NOT silently loosen.

5. LABELING SCHEMA (D2, D3, GAP-3, GAP-4, GAP-5):
   - D2 (Forms): Add `essay_form` (`narrative_scene|thematic_montage|argument_thesis|portrait_of_other|object_or_place_lens|identity_statement|other`), add `none_applicable` to `pivot_mechanism` (NO NULLs), add `thesis_and_supports` to `arc_archetype`. Do NOT add `grain`, `length_band`, `pivot_basis`, or `visual_nontext`.
   - D3 (Commentary — Store C local ONLY): Keep all book commentary strictly in `private_extracted/private_maps.tsv` (NEVER in `ao_insights.tsv`). Columns: `commentary_present (bool)`, `commentator_tier (ao_primary|counselor_expert|editor_analysis|peer_student|none)` assigned per commenter (not per book), `commentary_praise` and `commentary_critique` from a 10-value controlled `craft_point` vocab (no free-text arrays). Drop `commentator_role_stated` and `commentary_verdict`. Surface in public playbooks ONLY as aggregate counts (`n=...`).
   - GAP-3: Make `school_admitted`, `school_bucket`, `prompt_type` nullable (or `'unknown'`) with `*_basis (stated_in_source|unknown)`; add `prompt_family` enum (`roommate_letter`, `intellectual_experience`, `meaningful_thing`, `uc_piq_world_you_come_from`, `uc_piq_personal_quality`, `other`).
   - GAP-4: Do NOT add a parallel `context_basis` array. Only explicitly stated tags enter `context_tags`; inferred tags are omitted. Keep row-level `context_basis (stated_in_source|none_stated)` where `none_stated` iff `context_tags == ['none_disclosed']`.
   - GAP-5: Remove all residual `pct` references; use `beat.span (brief|medium|extended)` consistently.
   - Double-labeling (20% sample): report per-field confidence intervals in `reports/label_agreement.md`; treat `<70%` agreement as a human-review flag, not automatic silent exclusion.

6. SOURCES, DB & VALIDATION HYGIENE:
   - Add `quality_tier` as column 20 on `data/sources.tsv` and `sources` table (matching `resource_bank/sources.tsv`), enum frozen in `config/vocab.json`.
   - Assert in `validate_kb.py` that ALL tables with `(source_id, store_bucket)` (`essay_maps`, `ao_insights`, `craft_rules`, `pattern_playbooks`) enforce the composite FK to `sources(source_id, store_bucket)`.
   - Update DoD starter-profile check (S-5) to subject-match + context-boost (not strict AND on both axes).
   - For Strunk 1918 verification, retry Gutenberg via `https://www.gutenberg.org/cache/epub/37134/pg37134.txt` (or verify against Milne/Geneseo 1918 mirror and log Gutenberg 503).

STOP revising the spec after applying v3.3 and execute the build phase by phase.
```

---

# PART V — PROMPT A: SPEC CONFIRMATION

_Sent to Sonnet 5.5 and Google Neon. Five questions on the outstanding spec defects._

## PROMPT A — send to Sonnet 5.5 and Google Neon

`purpose=close out spec review and get one adjudication each`
`state=v3.3 is written, not built. Two measured corrections are outstanding.`
`rule=attach no files. Everything they need is below.`

Copy everything between the ==== markers into the chat.

====================================================================

ERUDITE ESSAYS — FINAL SPEC CONFIRMATION (v3.3.1)

You are reviewing a build spec you have already seen (v3.3). You cannot fetch, browse, or verify anything.
Everything below is measured fact. Do not restate the spec, do not reissue documents, do not propose a
rewrite. Answer the numbered questions only.

CONTEXT

The spec covers: a rights-graded resource registry, a Postgres/Neon schema, a private-EPUB labeling
pipeline, and tag-based retrieval for a college-essay advising chatbot.

Corpus measured from 8 owned EPUBs: 6 distinct works (two pairs are duplicate editions), 316 canonical
essays at >=150 words (324 at >=120w), median 523w, p05 185, p95 891, max 1,770. Coverage: 284 have
editorial commentary, 177 state an admitted school, 56 print a prompt, 0 have all three.

The schema and all retrieval queries have been executed on PostgreSQL 16 against this data shape.
Contract FKs have been loaded with the plan's real `sources.tsv` and the real 19-row `craft_rules.tsv`.

TWO CORRECTIONS TO v3.3, BOTH MEASURED

C1. The dedupe threshold in v3.3 is wrong.

v3.3 states: "10-gram shingle Jaccard >= 0.60 ... got 53/53 Accepted duplicates and 0 false positives."

Measured on the actual Accepted 2nd vs 3rd editions (55 vs 55 essays):

    0.50  -> 53/53 true duplicates, 0 false positives
    0.55  -> 52/53
    0.60  -> 50/53

The three essays 0.60 misses score 0.516 (627w), 0.567 (581w), 0.578 (708w). The two edition-only
essays score 0.000 at every threshold, so a low cutoff produces no false positives here. The gap
between the lowest true duplicate (0.516) and the highest non-duplicate (0.000) is large.

Proposed: auto-collapse at 0.50; log [0.30, 0.50) to a borderline file for human review.

Q1. Is 0.50 correct here, or is the decisive issue something other than the threshold value — e.g. that
    a single corpus-specific gap should not be encoded as a global constant?

C2. The lineage cap in v3.3 does not separate the cases it was written for.

v3.3 proposed `largest_lineage_share <= 0.75` to block a cluster of 2+2+1 Tanabe essays plus 1 Harvard
(work_count=4, lineage_count=2, largest_work_share=33%, largest_lineage_share=83%).

But measured chapter clusters show a legitimate cluster at the same ratio:

    challenges: n=18, works=4, work_share=39%, lineage_share=83%

Both cases are 83%. No flat cap separates them. A share floor does:

    v3.3's bad case: second lineage supplies 1/6  = 17%  -> blocked at >=25%
    challenges:      second lineage supplies 11/18 = 61% -> passes

Proposed: `lineage_count >= 2` AND second-largest lineage supplies >= 25% of members. Store
`lineage_shares` as a dict in stats_json rather than a single float.

Q2. Is the 25% floor the right shape, or is there a better formulation for "this cluster is not
    actually drawing on independent sources"?

NEW MATERIAL — three failures found only at load time

L1. Craft-rule foreign keys do not resolve.

The resource registry produced descriptive ids. The craft rules require three specific ids:

    required by craft_rules.tsv:  SRC_PD_STRUNK1918 · SRC_ERUDITE_ORIG · SRC_CCBY_WRH
    produced by the registry:     SRC_STRUNK1918_GUTENBERG · SRC_CSUP_WRITING_RHETORIC · (none)

Loading the real 19-row craft_rules.tsv against the projected sources file: all 19 rows fail the
composite FK. After an alias map (rename Strunk, alias CCBY, inject the founder-owned row):
11 Strunk + 8 Erudite load with 0 errors.

Two judgement calls are embedded in that map and both are contestable:
  (a) SRC_ERUDITE_ORIG is founder-authored content. It cannot be produced by any fetch agent, so it is
      injected as class C with verification_level=book_local_owned and a note that ownership is
      asserted, not verified. It is the FK for 8 heuristic craft rules.
  (b) SRC_CCBY_WRH is aliased, not renamed, to the *Writing and Rhetoric* row, because that row is
      pending_review — the canonical CSU Pueblo host is NXDOMAIN and only a self-described clone
      survives. Renaming would launder an unverified row into the plan's primary CC BY source.

Q3. Is injecting a non-fetchable class-C source row into a rights registry acceptable, or should the 8
    heuristic rules instead be re-homed to a separate non-source table?

L2. Q3 returns zero rows at seed time, and this is a gate, not a bug.

With all 19 craft rules at review_status=pending_verification:

    SELECT count(*) FROM craft_rules
    WHERE review_status IN ('verified_against_source','founder_approved');   -- 0

Phase 1b sets Strunk rows to verified_against_source, so Strunk populates. The 8 Erudite rows never
populate unless a human edits them at gate G0, because the agent is forbidden from setting
founder_approved.

Q4. Should G0 be a blocking gate before any demo, or should the retrieval layer fall back to
    pending_verification rules with an explicit "unreviewed" label?

L3. The starter profile has n=2.

Subjects {debate_mun, engineering} x contexts {low_income, non_native_english} matches 2 essays
corpus-wide. Subject-only matches 52. First-generation appears in 6 essays, low-income in 6,
non-native-English in 5, South Asia in 10.

The spec's Definition of Done says retrieval "returns non-empty results on the starter profile."

Q5. Is a subject-only DoD honest, or does a demo at n=2 pass the test while failing the user?

OUTPUT
- Answer Q1-Q5, one short paragraph each. State a default in case there is no reply.
- One sentence per issue: accept, modify, or reject.
- Under 700 words. No document reissue.

====================================================================

### Notes for you (not part of the prompt)

- **Send the same text to both.** Do not send `SONNET_ADJUDICATION_APPLIED.md` or
  `CONSOLIDATED_ISSUE_REGISTER.md` — they are superseded by this and will invite a rewrite.
- **Do not attach `REVIEW_v3.3.md`.** It is written for you, not for them; it argues positions rather than
  asking questions, which is what produced five rounds of documents.
- Sonnet and Neon will likely agree on Q1 and differ on Q3 and Q5. That difference is the useful signal.

---

# PART VI — PROMPT B: RESOURCE BANK

_Sent to Sonnet 5.5 and Google Neon. Six questions on the resource-bank findings._

## PROMPT B — send to Sonnet 5.5 and Google Neon

`purpose=adjudicate the resource bank's findings before any of it enters the schema`
`state=4 agents + 1 adversarial verifier complete. 85 canonical rows, 65 projected to data/sources.tsv.`
`rule=attach no files. The bank is summarised below.`

Copy everything between the ==== markers into the chat.

====================================================================

ERUDITE ESSAYS — RESOURCE BANK FINDINGS: ADJUDICATION

You cannot fetch or verify anything. Everything below was measured today by live fetch plus an
independent adversarial re-check. Where two checks disagreed, the disagreement is shown.

Do not restate findings. Do not propose a research plan. Answer the numbered questions.

WHAT WAS BUILT

A registry of every external resource named by three research documents, plus what live verification
found. 44 usable URLs were harvestable (the documents claim 50+; 46 strings yield 44 usable after one
unparseable and one chat-CDN image). 85 canonical rows after dedupe, graded:

    A_primary 24 · B_strong 13 · C_useful 26 · D_lead_only 15 · X_reject 6

Every row carries rights_class A-F, exact_license, commercial_ok, ai_ingestion_ok and a store bucket.
Rights invariants are enforced in code, not prose: a class-E row cannot claim redistribution; a
rights_class F row with unresolved rights cannot be redistributable. Six unauthorized reposts are
recorded as X_reject so they are never re-added; the projector refuses to emit them.

FIVE FINDINGS THAT CHANGE THE SPEC

F1. The only commercially-cleared textbook is a clone of a dead host.

The audit says *Writing and Rhetoric* is "CC BY 4.0, live-verified today" and it is the single
commercial-friendly ingestion candidate.

Measured: csupueblo.pressbooks.pub is NXDOMAIN. The only live copy is pressbooks.packsites.net/rhetoric/,
which self-describes: "This book is a cloned version ... It may differ from the original."

The licence is genuinely CC BY 4.0 — confirmed in the clone's licence line and JSON-LD. That is why the
error survived review: the licence is real, but the artifact is an unverified clone carrying the original
authors' attribution. A clone can omit or alter content while retaining the notice.

Action taken: demoted to C_useful / pending_review, still CC BY, still commercial_ok=yes.

Q1. Is provenance enough to disqualify an otherwise CC BY 4.0 text from the commercial bucket, or is
    attribution fidelity a component-audit problem rather than a rights-class problem?

F2. Tufts publishes admitted essays and every research document says it does not.

All three documents: "Yale and Tufts are admissions guidance & prompts, not admitted-essay archives.
Only 3 verified university archives exist."

Measured: admissions.tufts.edu/blogs/inside-admissions/post/essays-that-worked/ is live with five
complete named admitted essays and commentary — including Celeste Teng '19 of Singapore, the only named
South-East Asian author in the entire verified corpus.

A final discovery pass then found a second, from a source no research document mentions: Smith College's
2018 "gifts" feature publishes six complete admitted essays with the live prompt, including Ayumi
Akiyama '18 of Tokyo, Japan. Also missed by every document: St. John's College publishes full successful
essays with the prompt attached.

So the real count is six verified archives, not three: JHU, Hamilton, Conn College, Tufts, Smith,
St. John's. Hamilton alone has five class-year collections (2007, 2012, 2018, 2022, 2026) that no document
lists.

Q2. Given a Bangladesh-first product with zero indigenous exemplars, how much weight should one
    Singaporean and one Japanese author carry — and does two East Asian exemplars change the
    store-bucket decision for Tufts or Smith?

F3. OpenStax is settled, and one document was right for the wrong reason.

Confirmed four ways including the CMS API: license_name "Creative Commons
Attribution-NonCommercial-ShareAlike", version 4.0. Chapter 1 carries a verbatim prohibition on LLM
ingestion; robots.txt disallows GPTBot on /books/.

One document claimed CC BY 4.0 and made it the primary ingestion pick. Another claimed the book's own
pages contradict each other; fetching all named pages showed they all say CC BY-NC-SA. The apparent
conflict was stale.

Q3. When a publisher migrates its whole catalogue's licence, what is the correct registry field to capture
    "this source's licence changed and older citations may be stale"?

F4. Three quotations in the research documents are fabricated.

  Hamilton: essays shared "with their permission, of course" — the live page contains zero occurrences of
  "permission". Archived pages say "(reprinted with their permission)". The quoted phrase appears nowhere.

  Conn College: commentary from "named admissions officers like Susanna Matthews and Andrew Strickler" —
  neither name appears anywhere on conncoll.edu; commentary is unattributed on every page fetched.

  The LibreTexts "detailed licensing" page cited as proving page-level CC BY labels has no licence table.

The substance of the Hamilton claim is true (they did obtain student permission for Hamilton). The
quotations are not. Hamilton is ranked the #1 permission-outreach target partly on that disclosure.

Q4. Does a fabricated supporting quotation invalidate a source ranking that is otherwise substantively
    correct, or should the ranking survive with the evidence downgraded?

F5. Every access organisation in scope is closed to the actual audience.

Verified on live pages:

  QuestBridge — "International students living outside the U.S. are not eligible."
  Scholastic — US, US territories, Canada only.
  YoungArts — requires US citizenship, permanent residence, or US taxable-income capacity.
  Teen Ink — terms assign all submitted material to Teen Ink.

These are recorded as disqualification records rather than deleted, because they are widely marketed to
international students.

Q5. Should a product surface "this programme does not accept you" as a first-class answer, or is that
    outside an essay-advising chatbot's remit?

STRUCTURAL ISSUES

S1. The plan document contains 20 U+2060 WORD JOINER characters where hyperlinks should be. "Explore
    Essays That Worked", "Read or download the original edition" and 18 more are invisible, unclickable,
    carry no href. Any agent told to harvest URLs from that document gets nothing from those anchors.

S2. The adversarial pass retracted two of its own findings after re-checking (JHU's multi-year archive is
    real; the crochet essay exists) and left both retractions in the file.

Q6. Is a review pass that publishes its own retractions more or less trustworthy than one that does not —
    and should that practice be mandated in the build spec?

OUTPUT
- Answer Q1-Q6, one short paragraph each. State a default in case there is no reply.
- Flag any finding above that you believe is wrong or overstated.
- Under 700 words. No research plan. No document reissue.

====================================================================

### Notes for you (not part of the prompt)

- **Send the same text to both.**
- Do **not** attach `VERIFIED_FINDINGS.md`, `agent2_notes.md`, or `agent3_gap_analysis.md`. They are the
  long-form evidence; the prompt is the distilled version and attaching both invites the models to
  re-litigate rather than adjudicate.
- Q1, Q2 and Q5 are the ones where Sonnet and Neon are most likely to diverge, and where the answer
  actually changes what you build.
- Q6 is a soft question. If a model treats it as filler, ignore its answer; the other five carry the value.

---

_End of master working document. Neon and Sonnet replies to Parts V–VI are recorded separately and folded into `BUILD_SPEC_v4.0_CONSOLIDATED.md`._
