## Metadata

-   **Mode:** `direct-chat`
-   **Models:** `claude-sonnet-5-5-high`, `deepseek-v4.1-flash-high`, `gemini-4-hydrogen-xhigh`
-   **Votes:** skip × 1
-   **Time:** 2026-12-01 16:07:26 +06:00
-   **URL:** https://arena.ai/c/01a23112-cc73-7e85-b99e-92186dd708e7

## Conversation

### 🧑‍💻 User

Any improvements ? ERUDITE ESSAYS — DEEPSEEK V4.1 MAX CLI EXECUTION PROMPT
⁠target_agent=DeepSeek V4.1 Flash (reasoning_effort="max") on CLI (filesystem + python + web fetch)⁠
⁠storage=Git-tracked flat TSVs (canon) -> Neon Postgres (runtime mirror) | local gitignored EPUBs⁠
⁠goal=capture, verify, label, and structurally map web research + private EPUB books into a future-proof, rights-safe advising knowledge graph⁠
HOW TO RUN THIS ON YOUR CLI

1. Put your owned essay book ⁠.epub⁠ files in ⁠private_books/⁠ and list them in ⁠private_books/manifest.tsv⁠.
2. Put ⁠essays_craft_seed_v2.tsv⁠ in ⁠data/essays/craft_rules.tsv⁠.
3. Put the prior research notes (⁠AlphaxivEssayResearch.txt⁠, ⁠EssayResearchPlanAndGPT6andSonnet5EssayResearch.txt⁠, ⁠rights_audit_synthesis.md⁠) in ⁠research_inputs/⁠.
4. Paste everything inside the MASTER CLI PROMPT block below into your DeepSeek V4.1 Max CLI agent.
   MASTER CLI PROMPT (COPY-PASTE VERBATIM TO DEEPSEEK 4.1 MAX)
   HOW THE FUTURE CHATBOT QUERIES THIS (PROOF OF USABILITY)
   Once DeepSeek builds and seeds Neon, any future chatbot (mentor mode, web explorer, outline planner, or capstone Rahman synthesizer) retrieves a complete, personalized advising packet in 3 deterministic SQL queries — zero vector DB, zero copyright leaks:

### 🤖 Assistant — claude-sonnet-5-5-high

**Review of your prompt**

Two of your three sections are empty. The **MASTER CLI PROMPT** block has no content, and **HOW THE FUTURE CHATBOT QUERIES THIS** has no SQL. I can only review the wrapper, so below are the problems I see in it, then a skeleton for the missing parts.

**1. Problems in the visible text**

| Issue                                                                                                                               | Fix                                                                                                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Model naming conflict.** The title says "V4.1 Max" but the target line says "V4.1 Flash (reasoning_effort="max")".                | Pick one name and confirm the exact model ID and parameter name in your CLI or API docs. Don't assume a "max" effort setting exists.                                               |
| **Overclaims.** "Zero copyright leaks," "future-proof," and "complete personalized packet" are promises the prompt can't guarantee. | Replace them with testable rules, such as "no verbatim passage over N words from private books" and "a CI check fails if any private-derived text appears in the Neon-bound TSVs." |
| **"Personalized" with no student data.** Three queries can't personalize without a profile table.                                   | Define `student_profile` (goals, essay type, weaknesses, constraints) in the schema.                                                                                               |
| **Prior research treated as input truth.** Notes from other models (GPT, Sonnet, Alphaxiv) can contain hallucinations.              | Tell the agent to treat them as unverified claims and ingest them as `claims` with `status=unverified` until a source is checked.                                                  |
| **No stop conditions.**                                                                                                             | State when the agent must halt and ask: ambiguous rights, a failed hash match, an unreachable URL, or a schema migration.                                                          |

**2. What the MASTER CLI PROMPT should contain**

1. **Role and scope.** One paragraph: what to build, what not to touch.
2. **Hard rules (rights and safety)**
    - `private_books/` and any extracted text stay gitignored and never go to Neon.
    - Store only metadata, your own paraphrased structural annotations, and short quotes under a fixed cap (for example 25 words, with a locator).
    - Read the Neon URL from `$NEON_DATABASE_URL`, never print or commit it, and never run destructive SQL (`DROP`, `TRUNCATE`, unscoped `DELETE`) without confirmation.
    - Use dry-run mode by default and commit in small steps. No `git push` unless told.
3. **Manifest schema.** `book_id, filename, sha256, title, author, edition, isbn, rights_status, allowed_use, notes`. The agent verifies each SHA-256 and refuses to process a file that isn't listed.
4. **Web capture schema.** `source_id, url, retrieved_at, content_sha256, archive_url, license/ToS note, source_type, reliability_tier`. Honor robots.txt and the site's terms.
5. **Claims and verification.**
    - Each claim gets `claim_id, text, source_id, locator, claim_type (fact/interpretation/opinion), status (verified/unverified/contradicted), confidence, verified_by`.
    - Use a two-independent-source rule for "verified."
    - Keep facts separate from interpretation.
6. **Controlled labeling taxonomy.** Give fixed enumerations for essay moves (hook, thesis, turn, concession, close), craft-rule categories, and genres. Disallow free-text labels, and record `labeler_version` and `prompt_version`.
7. **Structural map of EPUB essays.** Produce per-essay records (`essay_id, book_id, chapter_ref, move_sequence, paraphrased_summary, device_tags`). Everything in them must be the agent's own words.
8. **TSV and DB mechanics**
    - UTF-8, tab and newline escaping, header-checked files, and stable primary keys.
    - A `schema.sql` file and an idempotent loader (`INSERT ... ON CONFLICT`).
    - Row-count and checksum reconciliation between TSV and Neon.
9. **Resumability.** A `state/progress.json` checkpoint, with chunked EPUB processing so a long book doesn't overflow context.
10. **Definition of done.** A list of acceptance tests, including the three queries running against seeded data.

**3. The missing "3 queries" section**

The retrieval flow below is a suggestion:

1. **Profile → rules:** `student_profile` joined to `craft_rules` by tags, returning ranked, applicable rules.
2. **Rules → evidence:** `craft_rules` joined to `rule_evidence`, `structural_maps`, and `claims` (verified only), returning paraphrased exemplars with locators.
3. **Guardrails:** a join to `sources` and `rights_flags` that returns the license and attribution status plus any unverified claims to caveat.

Include the real SQL and expected output columns, and say plainly that "zero vector DB" means a keyword or tag-based design, so recall depends on tag quality.

**4. Other additions**

-   **Quality assurance:** a random sample (say 5%) of labels flagged for your manual review, plus a small gold set to measure labeling consistency.
-   **CI checks:** a script that scans Neon-bound TSVs for long n-gram overlap with the local EPUB text.
-   **Logging:** a `run_log.tsv` recording which prompt and model version produced each row.
-   **Legal caveat:** whether storing derived annotations from owned books is acceptable varies by jurisdiction and license, so don't present the pipeline as legally guaranteed.

If you paste the actual MASTER CLI PROMPT block and the SQL, I can mark it up line by line. I can also draft the full prompt from this skeleton, along with `schema.sql`.

### 🧑‍💻 User

ERUDITE ESSAYS — DEEPSEEK V4.1 MAX CLI EXECUTION PROMPT
`target_agent=DeepSeek V4.1 Flash (reasoning_effort="max") on CLI (filesystem + python + web fetch)`
`storage=Git-tracked flat TSVs (canon) -> Neon Postgres (runtime mirror) | local gitignored EPUBs`
`goal=capture, verify, label, and structurally map web research + private EPUB books into a future-proof, rights-safe advising knowledge graph`

---

**HOW TO RUN THIS ON YOUR CLI**

1. Put your owned essay book `.epub` files in `private_books/` and list them in `private_books/manifest.tsv`.
2. Put `essays_craft_seed_v2.tsv` in `data/essays/craft_rules.tsv`.
3. Put the prior research notes (`AlphaxivEssayResearch.txt`, `EssayResearchPlanAndGPT6andSonnet5EssayResearch.txt`, `rights_audit_synthesis.md`) in `research_inputs/`.
4. Paste everything inside the **MASTER CLI PROMPT** block below into your DeepSeek V4.1 Max CLI agent.

---

**MASTER CLI PROMPT (COPY-PASTE VERBATIM TO DEEPSEEK 4.1 MAX)**

```text
You are the Lead Data Architect & Research Engineer for Erudite Essays.
Your mission is to build a rights-safe, structurally mapped, future-proof knowledge base for US undergraduate admissions essay advising (initially serving Bangladeshi & South/Southeast Asian applicants, designed to scale globally and plug into any future chatbot runtime or web UI).
OPERATING MODE:
- Reasoning effort: MAX.
- Never guess URLs, licenses, speaker names, or author nationalities. Inspect actual pages/headers.
- Never commit copyrighted text, raw EPUBs, or scraped webpages to Git or runtime databases.
- Every output file must be strict UTF-8 TSV (no tabs or raw newlines inside cells) validated by a Python script you write and execute before finishing.
===============================================================================
1. THREE-TIER VISIBILITY & RIGHTS ARCHITECTURE (NON-NEGOTIABLE)
===============================================================================
Every record in `data/sources.tsv` and downstream tables MUST belong to one of three buckets:
1. `public_redistributable` (Store A — allowed in app display AND LLM prompts):
   - Rights Class A: Public domain (e.g., William Strunk Jr. 1918/1920 *The Elements of Style*, Project Gutenberg #37134 ONLY — NEVER 1959+ Strunk & White).
   - Rights Class B (commercial-safe): CC0 or CC BY 4.0 ONLY (e.g., CSU Pueblo *Writing and Rhetoric* after chapter-level exception audit).
   - Rights Class C: Explicitly consented student essays or original Erudite-authored craft rules & aggregated pattern playbooks.
   - HARD RULE: `CC BY-NC`, `CC BY-NC-SA`, `CC BY-ND`, `CC BY-NC-ND`, and OpenStax (anti-AI-product clause) are FORBIDDEN in Store A. Put them in Store B.
2. `public_link_only` (Store B — metadata, structural Essay Map, original rationale, and outbound URL ONLY; ZERO stored full text, ZERO page scrapes):
   - Rights Class D/E: Official university "Essays That Worked" pages (Johns Hopkins, Hamilton, Connecticut College, plus any newly verified .edu archives), official AO blogs/podcasts (Yale, MIT, Tufts, UVA, Georgia Tech, Common App), Purdue OWL, OpenStax Writing Guide, NYT/Atlantic features.
   - Users click the verified `original_url` to read full text legally.
3. `private_reasoning_map` (Store C — distilled from founder-owned EPUBs in `private_books/`):
   - Purpose: Power Erudite's structural reasoning, pattern statistics, and outline coaching WITHOUT ever displaying, quoting, or serving the source essays to users.
   - Raw EPUBs and extracted text stay strictly inside `private_books/` and `private_extracted/` (added to `.gitignore` FIRST).
   - Every extracted Essay Map MUST pass a programmatic 8-word consecutive n-gram overlap check against the source essay (0 overlap allowed, 0 verbatim quotes).
   - `display_to_user` MUST be `false`. Only the **structural mechanics** and **aggregated Erudite Pattern Playbooks** (synthesized across >=3 essays in original language) may be surfaced in advising.
===============================================================================
2. REPOSITORY LAYOUT TO CREATE FIRST
===============================================================================
erudite-essays/
  .gitignore                          # MUST ignore: private_books/, private_extracted/, *.epub, *.pdf, .env*
  private_books/                      # Founder's local EPUBs + manifest.tsv (NEVER committed)
  private_extracted/                  # Resumable JSONL checkpoints (NEVER committed)
  research_inputs/                    # Prior research transcripts for reference
  data/
    sources.tsv                       # Global rights & provenance registry (canonical)
    essays/
      essay_maps.tsv                  # Technical structural maps (Store B .edu links + Store C private EPUB maps)
      ao_insights.tsv                 # Verified AO commentary + heralded catalyst advice
      craft_rules.tsv                 # Store A writing rules (Strunk 1918 + CC BY 4.0 + Erudite original)
      pattern_playbooks.tsv           # Store A original playbooks synthesized across clusters of Essay Maps
      map_edges.tsv                   # Typed knowledge graph edges connecting maps <-> rules <-> AO insights <-> twins
  db/
    schema.sql                        # Neon Postgres DDL (with GIN + JSONB indexes & rights CHECK constraints)
  scripts/
    extract_epub_maps.py              # Local EPUB parser + DeepSeek mapper + 8-word n-gram guard + resume checkpoint
    validate_kb.py                    # Deterministic data-integrity & rights gate (must exit 0)
    seed_neon.py                      # Idempotent TSV -> Neon Postgres loader
  reports/
    coverage_audit.md                 # Final counts, gap report, license flags, and sample SQL retrieval queries
===============================================================================
3. TECHNICAL DESIGN OF "ESSAY MAPS" (HOW WE MODEL ESSAYS FOR REASONING)
===============================================================================
Do NOT model an essay as a blob of text or a flat tag list. Model every essay as a 5-axis **Structural & Rhetorical Map** so any future runtime can retrieve by context, subject, craft technique, or beat skeleton without vector RAG.
AXIS 1 — IDENTITY & RIGHTS:
  essay_id, source_id, store_bucket, display_to_user, original_url,
  applicant_type (first_year|transfer|unknown), school_admitted, school_bucket,
  bibliographic_ref, fingerprint
AXIS 2 — CONTEXT & GEOGRAPHY (STRICT ANTI-INFERENCE RULE):
  origin_country: ISO-2 or country slug ONLY if explicitly stated in source; otherwise "unknown". NEVER infer country from name or topic.
  context_tags: pipe-separated controlled tags describing structural constraints (not stereotypes).
AXIS 3 — SUBJECT & DOMAIN:
  prompt_type: controlled enum.
  subject_tags: pipe-separated controlled tags (activities, academic fields, themes).
AXIS 4 — RHETORICAL & STRUCTURAL MAP (THE REASONING CORE):
  arc_archetype: overall structural skeleton (enum).
  opening_move: how the first 10-15% hooks the reader (enum).
  pivot_mechanism: what turns the essay from narrative into insight (enum).
  closing_move: how the final 10-15% lands (enum).
  reflection_ratio_pct: integer 0-100 estimating % of essay spent on reflection/meaning vs. plot.
  technique_tags: pipe-separated craft devices used.
  beat_graph_json: compact single-line JSON array of 4 to 6 typed structural beats:
    [
      {"idx":1,"phase":"hook","pct":15,"move":"in_medias_res","tension":"high","function":"Drop reader into sensory mistake"},
      {"idx":2,"phase":"grounding","pct":20,"move":"constraint_texture","tension":"rising","function":"Establish stakes without self-pity"},
      {"idx":3,"phase":"pivot","pct":25,"move":"assumption_broken","tension":"turn","function":"Show moment thinking shifted"},
      {"idx":4,"phase":"reflection","pct":30,"move":"intellectual_transfer","tension":"deepening","function":"Connect habit to future curiosity"},
      {"idx":5,"phase":"close","pct":10,"move":"callback_image","tension":"open","function":"Land on quiet forward image"}
    ]
  NOTE: Every `function` string in `beat_graph_json` MUST be abstract & <= 12 words (zero plot specifics or copied phrases from copyrighted books).
AXIS 5 — ADVISING SIGNALS & TRANSFERABILITY:
  signals_proven: pipe-separated admissions traits demonstrated (enum).
  cliches_avoided: 1 original sentence naming the cliché this structure dodged.
  ao_commentary_summary: 1-2 original sentences summarizing official AO commentary (only if source has AO comments, else "").
  bd_transfer_pattern: 1 concrete original sentence explaining how a Bangladeshi applicant can reuse this exact beat skeleton with local life material.
===============================================================================
4. FROZEN CONTROLLED VOCABULARIES (STRICTLY ENFORCED BY validate_kb.py)
===============================================================================
- `rights_class`: A | B | C | D | E | F
- `store_bucket`: public_redistributable | public_link_only | private_reasoning_map
- `school_bucket`: ivy_plus | top_lac | womens_lac | state_flagship | uc_system | stem_specialist | general
- `prompt_type`: personal_statement | why_us | why_major | community | intellectual_vitality | uc_piq | activity_elaboration | challenge_failure | creative_uncommon
- `context_tags` (14):
  low_income | first_gen | non_native_english | under_resourced_school | immigrant_bicultural |
  south_southeast_asia | global_south | rural_or_non_metro | family_caregiving |
  working_student | curriculum_constraint | single_parent_or_loss | gender_barrier | none_disclosed
- `subject_tags` (20):
  engineering | coding_cs | robotics | math_olympiad | science_research | debate_mun |
  writing_journalism | arts_music | sports_athletics | entrepreneurship | family_business |
  community_service | civic_advocacy | leadership | teaching_mentoring | language_culture |
  food_craft_ritual | nature_environment | unconventional_hobby | failure_recovery
- `technique_tags` (12):
  sensory_opening | dialogue_snippet | object_anchor | place_anchor | quiet_restraint |
  humor_self_deprecation | contrast_juxtaposition | dual_thread_braid | zoomed_single_scene |
  montage_motif | intellectual_questioning | callback_ending
- `arc_archetype` (8):
  single_moment_zoom | thematic_montage | intellectual_evolution | braided_dual_thread |
  object_or_place_anchor | quiet_daily_ritual | failure_to_method_pivot | perspective_inversion
- `opening_move` (7):
  in_medias_res_action | sensory_detail | surprising_claim | dialogue_line |
  small_object_focus | quiet_observation | direct_answer_piq
- `pivot_mechanism` (7):
  assumption_broken | failure_forces_rethink | mentor_or_peer_friction |
  pattern_noticed_across_domains | role_reversal | constraint_becomes_method | quiet_realization
- `closing_move` (6):
  callback_image | open_question | subtle_behavior_change | return_to_present_action |
  widened_lens | direct_future_vector
- `beat.phase` (6): hook | grounding | complication | pivot | reflection | close
- `signals_proven` (10):
  intellectual_curiosity | resourcefulness | self_awareness | intellectual_humility |
  community_empathy | initiative_agency | resilience_without_pity | collaborative_maturity |
  craft_discipline | moral_clarity
- `intl_aid_note` (for `ao_insights.tsv`):
  full_need_intl | limited_intl_aid | craft_only_no_intl_aid | general_applicable
===============================================================================
5. EXACT TSV SCHEMAS
===============================================================================
FILE 1: `data/sources.tsv`
source_id | authority_tier | rights_class | exact_license | commercial_ok | ai_ingestion_ok | store_bucket | publisher | title | original_url | pub_date | retrieved_at | attribution_text | verification_level | notes
  - `authority_tier`: T1_AO_PRIMARY | T1_UNIVERSITY_ARCHIVE | T2_OER_OR_PD_TEXT | T2_OWNED_BOOK_PRIVATE | T2_HERALDED_MEDIA | T3_COMMUNITY_CURATED
  - `commercial_ok`, `ai_ingestion_ok`: yes | no | unclear
  - `verification_level`: primary_page_verified | extract_verified | book_local_owned | pending_review
FILE 2: `data/essays/essay_maps.tsv`
essay_id | source_id | store_bucket | display_to_user | original_url | applicant_type | school_admitted | school_bucket | origin_country | prompt_type | context_tags | subject_tags | technique_tags | arc_archetype | opening_move | pivot_mechanism | closing_move | reflection_ratio_pct | beat_graph_json | signals_proven | cliches_avoided | ao_commentary_summary | bd_transfer_pattern | bibliographic_ref | fingerprint
FILE 3: `data/essays/ao_insights.tsv`
insight_id | school | school_bucket | intl_aid_note | authority_tier | source_id | speaker_name | speaker_role | topic_tag | applies_to_subjects | applies_to_contexts | claim_summary | catalyst_rationale | original_url | accessed
  - ZERO verbatim quotes > 25 words; prefer clean original summaries linked to `original_url`.
  - `topic_tag`: opening | structure | topic_selection | red_flags | why_us | why_major | uc_piq_style | stem_vs_humanities | international_context | voice_authenticity | committee_reading | extracurricular_framing
FILE 4: `data/essays/craft_rules.tsv`
rule_id | source_id | source_book | section_ref | store_bucket | category | rule_name | rule_principle | bad_example | good_example | diagnostic_question | priority
FILE 5: `data/essays/pattern_playbooks.tsv` (Store A — 100% original Erudite IP distilled from >=3 Essay Maps)
playbook_id | title | target_subjects | target_contexts | arc_archetype | sample_size_mapped | core_pattern_summary | recommended_beat_skeleton_json | top_cliches_to_cut | linked_craft_rule_ids | linked_public_example_ids | bd_advisor_note
  - Example `playbook_id`: `pb.stem.method_over_medals`, `pb.debate.listening_pivot`, `pb.hardship.agency_over_pity`, `pb.arts.ordinary_craft_lens`.
  - Every playbook MUST cite `sample_size_mapped >= 3` and list `linked_public_example_ids` (only `display_to_user=true` Store B `.edu` essays that a student can actually click and read!).
FILE 6: `data/essays/map_edges.tsv` (The Cross-Resource Knowledge Graph)
edge_id | from_type | from_id | relation | to_type | to_id | weight | rationale
  - `from_type`, `to_type`: essay_map | ao_insight | craft_rule | playbook
  - `relation`: demonstrates_rule | validates_ao_insight | structural_twin_of | contrasts_with | feeds_playbook | recommended_read_for
  - `weight`: float 0.0–1.0 (e.g., 1.0 = primary match, 0.7 = cross-domain technique match).
===============================================================================
6. FOUR-PHASE EXECUTION PLAN
===============================================================================
PHASE 1 — BOOTSTRAP & VERIFY WEB CORPUS (Store A + Store B)
1. Initialize directory layout and `.gitignore` FIRST. Verify `git status` ignores `private_books/` and `private_extracted/`.
2. Populate `data/sources.tsv` from the already-verified findings in `research_inputs/`:
   - Store A (`public_redistributable`):
     * `SRC_PD_STRUNK1918`: William Strunk Jr., *The Elements of Style* (1918/1920, Gutenberg #37134) — Class A.
     * `SRC_CCBY_WRH`: Bowers, Ruggiero, Saphara, *Writing and Rhetoric* (CSU Pueblo Pressbooks) — Class B, CC BY 4.0 (verify chapter-level exceptions before extracting any rule).
     * `SRC_ERUDITE_ORIG`: Original Erudite Admissions Narrative Craft — Class C.
   - Store B (`public_link_only`):
     * Johns Hopkins *Essays That Worked* (first-year + transfer, individual essay URLs) — Class D.
     * Hamilton College *Essays That Worked* (individual essay URLs across cycles) — Class D.
     * Connecticut College *Essays That Worked* (individual essay URLs + named AO comments) — Class D.
     * Yale *Essay Topics* + *Inside the Yale Admissions Office* podcast — Class D.
     * Tufts Admissions blog (*5 Essay Writing Tips*, *Why Tufts* advice) — Class D.
     * Common App *Telling Your Story* PDF, Purdue OWL Application Essays, OpenStax *Writing Guide with Handbook* (CC BY-NC-SA + AI restriction -> STRICTLY Store B link-only).
3. Run a targeted web verification pass to fill the verified gaps (max 30–50 total Store B essay links + 25–40 AO insights):
   - Verify & map 15–20 individual JHU essays, 10–15 Hamilton essays, 10–15 Conn College essays (strictly reading for structural mapping + outbound URL; NEVER saving essay text).
   - Verify & capture AO insights from: MIT Admissions (`mitadmissions.org`), Amherst/Williams/Swarthmore/Smith/Mount Holyoke admissions pages, UVA (*Notes from Peabody*), Georgia Tech (*Admission Blog*), UC PIQ official guide, and 3–5 heralded media pieces (e.g. NYT college essay features).
   - Reject all third-party scraper/consultancy listicles (CollegeAdvisor, PrepScholar, essaysthatworked.com, scraped PDFs). Follow citations back to primary `.edu` sources only.
PHASE 2 — PRIVATE EPUB REASONING BANK (Store C -> Store A Playbooks)
1. Write `scripts/extract_epub_maps.py`:
   - Reads `private_books/manifest.tsv` (`book_id, source_id, title, author, year, default_bucket, epub_path`).
   - Registers each book in `data/sources.tsv` as `authority_tier=T2_OWNED_BOOK_PRIVATE`, `rights_class=D`, `store_bucket=private_reasoning_map`, `commercial_ok=no`, `ai_ingestion_ok=no`.
   - Parses EPUB spine items with `ebooklib` + `BeautifulSoup`, splits into candidate essays (200–1,600 words), deduplicates via content fingerprint (`sha256` of normalized word slices), and checkpoints every mapped essay to `private_extracted/epub_maps.jsonl`.
   - Calls DeepSeek V4.1 Flash (`reasoning_effort="max"`) to produce the 5-axis Essay Map JSON.
   - Runs the **8-word consecutive n-gram overlap guard** across ALL generated text fields (`cliches_avoided`, `bd_transfer_pattern`, every `beat.function`). Any hit forces a rewrite retry; after 2 failures, drops the essay and logs it.
   - Writes passing rows into `data/essays/essay_maps.tsv` with `store_bucket=private_reasoning_map`, `display_to_user=false`, `original_url=""`.
2. Synthesize **10–15 original `pattern_playbooks.tsv`** rows (`store_bucket=public_redistributable`) by clustering the combined Store B + Store C Essay Maps by `(subject_tags, context_tags, arc_archetype)`:
   - Compute real empirical stats (e.g., median `reflection_ratio_pct`, top 2 `opening_move`s, top 2 `pivot_mechanism`s across the cluster).
   - Attach 2–4 `linked_public_example_ids` (ONLY `display_to_user=true` Store B `.edu` links!) so students get book-backed pattern intelligence paired with real clickable `.edu` essays.
PHASE 3 — BUILD THE CROSS-RESOURCE GRAPH & NEON STORAGE
1. Populate `data/essays/map_edges.tsv`:
   - For every Store B (`display_to_user=true`) essay map, create at least:
     * 2 `demonstrates_rule` edges -> `craft_rules.tsv`
     * 1 `validates_ao_insight` edge -> `ao_insights.tsv`
     * 1 `feeds_playbook` edge -> `pattern_playbooks.tsv`
     * 1 `structural_twin_of` edge -> another essay map with a DIFFERENT `subject_tag` but the SAME `arc_archetype` or `pivot_mechanism` (this directly enables cross-domain advising: e.g., recommending a music essay to an engineering student for its narrative structure).
2. Write `db/schema.sql` for Neon Postgres with:
   - Tables mirroring all 6 TSVs (`sources`, `essay_maps`, `ao_insights`, `craft_rules`, `pattern_playbooks`, `map_edges`).
   - `TEXT[]` + `GIN` indexes on `context_tags`, `subject_tags`, `technique_tags`, `signals_proven`.
   - `JSONB` column for `beat_graph_json` and `recommended_beat_skeleton_json`.
   - Hard SQL `CHECK` constraints:
     * `store_bucket = 'public_redistributable' -> rights_class IN ('A','B','C') AND commercial_ok = 'yes' AND ai_ingestion_ok = 'yes'`
     * `store_bucket = 'private_reasoning_map' -> display_to_user = FALSE AND original_url = ''`
     * `display_to_user = TRUE -> store_bucket != 'private_reasoning_map'`
3. Write `scripts/seed_neon.py` (idempotent `ON CONFLICT DO UPDATE` loader from TSVs -> Neon).
PHASE 4 — DETERMINISTIC VALIDATION & COVERAGE REPORT
1. Write and execute `scripts/validate_kb.py` asserting ALL 10 invariants (must exit 0):
   1) Every `source_id` FK in every TSV resolves in `data/sources.tsv`.
   2) Zero `public_redistributable` sources with `rights_class NOT IN (A,B,C)` or `commercial_ok != yes` or `ai_ingestion_ok != yes`.
   3) Zero `private_reasoning_map` rows with `display_to_user=true`.
   4) Zero `public_link_only` essay maps with empty `original_url`.
   5) 100% of tag/enum fields belong strictly to the Section 4 controlled vocabularies.
   6) 100% of `beat_graph_json` cells parse as valid JSON arrays of 4–6 beats whose `pct` values sum to 95–105 and whose `function` strings are <= 12 words.
   7) Zero `origin_country` values inferred without explicit source note; default is `"unknown"`.
   8) Every `playbook.linked_public_example_ids` points ONLY to `display_to_user=true` rows.
   9) Zero Strunk & White 1959 (`Approach V.*`) citations in `craft_rules.tsv`.
   10) `.gitignore` blocks `private_books/`, `private_extracted/`, `*.epub`, `*.pdf`.
2. Write `reports/coverage_audit.md` reporting:
   - Row counts by `store_bucket`, `school_bucket`, `subject_tags`, `context_tags`, and `arc_archetype`.
   - The 3 starter SQL retrieval queries demonstrating a **Curated Starter Packet** for a Bangladeshi student (`subject=debate|engineering`, `context=low_income|non_native_english`): pulling (a) 2 Store B clickable `.edu` essays + 1 cross-domain `structural_twin_of`, (b) 2 matching `pattern_playbooks` informed by the private EPUB bank, (c) 2–3 `ao_insights`, and (d) 3 `craft_rules`.
   - Any blocked/unclear URLs or EPUB extraction failures requiring human follow-up.
Begin with Phase 1 now. Show your validation output at the end of each phase before moving to the next.
```

---

**HOW THE FUTURE CHATBOT QUERIES THIS (PROOF OF USABILITY)**
Once DeepSeek builds and seeds Neon, _any_ future chatbot (mentor mode, web explorer, outline planner, or capstone Rahman synthesizer) retrieves a complete, personalized advising packet in **3 deterministic SQL queries** — zero vector DB, zero copyright leaks:

```sql
-- 1. Pull 2 clickable .edu essays matching student subject/context + 1 cross-domain structural twin
WITH primary_matches AS (
  SELECT essay_id, school_admitted, original_url, arc_archetype, beat_graph_json, bd_transfer_pattern
  FROM essay_maps
  WHERE display_to_user = TRUE
    AND (subject_tags && ARRAY['debate_mun','engineering'] OR context_tags && ARRAY['low_income','first_gen'])
  ORDER BY cardinality(subject_tags & ARRAY['debate_mun','engineering']) DESC
  LIMIT 2
)
SELECT * FROM primary_matches
UNION ALL
SELECT m.essay_id, m.school_admitted, m.original_url, m.arc_archetype, m.beat_graph_json, m.bd_transfer_pattern
FROM map_edges e
JOIN essay_maps m ON m.essay_id = e.to_id
WHERE e.from_id IN (SELECT essay_id FROM primary_matches)
  AND e.relation = 'structural_twin_of'
  AND m.display_to_user = TRUE
LIMIT 3;
-- 2. Pull the original Erudite Pattern Playbook (backed by the private 15-book EPUB stats!)
SELECT playbook_id, title, sample_size_mapped, core_pattern_summary,
       recommended_beat_skeleton_json, top_cliches_to_cut, bd_advisor_note
FROM pattern_playbooks
WHERE target_subjects && ARRAY['debate_mun','engineering']
ORDER BY sample_size_mapped DESC
LIMIT 2;
-- 3. Pull linked Craft Rules + AO Insights via the graph
SELECT c.rule_name, c.rule_principle, c.bad_example, c.good_example, c.diagnostic_question
FROM map_edges e
JOIN craft_rules c ON c.rule_id = e.to_id
WHERE e.relation = 'demonstrates_rule'
LIMIT 3;
```

### 🤖 Assistant — claude-sonnet-5-5-high

**Review of the full prompt**

The design is strong: the three-tier rights model, the 5-axis map, the n-gram guard, and the DB-level CHECKs are all good ideas. I found bugs that will break it, contradictions in the rights logic, and gaps the validator won't catch. They're ordered by severity.

**A. Bugs that will break or mislead**

**1. The SQL has four errors.**

-   `subject_tags & ARRAY[...]` is not a Postgres operator, so Query 1 errors out. Use `&&` for a boolean overlap, or a helper function for a count.
-   `... UNION ALL SELECT ... LIMIT 3` applies the limit to the whole union, so you don't get 2 essays plus 1 twin.
-   The twin join checks only `e.to_id`. It never checks `from_type`/`to_type`, and it doesn't enforce "different subject." So the twin can be a same-subject essay.
-   Query 3 isn't scoped to anything. It returns 3 arbitrary `demonstrates_rule` edges for every student, and it never touches `ao_insights` even though the comment says it does.

Other SQL problems: all three queries hard-code arrays instead of bind parameters, there are no `ORDER BY` tie-breakers (results aren't deterministic), and Query 2 ignores context. A corrected version is in section F.

**2. The model name is still inconsistent.** The title says "V4.1 Max" and the target line says "V4.1 Flash (reasoning_effort=max)". "MAX" written inside the prompt text does nothing, because it's an API or CLI parameter. Have the script read `DEEPSEEK_MODEL` and the effort setting from env/config, and have it fail loudly if the setting isn't accepted.

**3. The Store C rule contradicts the pipeline.** You set `ai_ingestion_ok=no` for the owned books, then send their text to a hosted DeepSeek API to map them. Decide explicitly:

-   Check your EPUB licenses and the API provider's data-retention terms, or
-   Run a local model for the Store C step.

Don't build until this is settled. Also add a rule not to process DRM-protected files and not to circumvent DRM.

**4. Private-derived rows still go into Git and Neon.** Store C rows (`bibliographic_ref`, `fingerprint`, `school_admitted`, `beat_graph_json`) are written to the Git-tracked `essay_maps.tsv`, and `seed_neon.py` loads them. A row-level map with a bibliographic reference is a close abstraction of one specific essay. That conflicts with the "private" label. Safer design:

-   Write Store C maps to a gitignored `private_extracted/private_maps.tsv`.
-   Seed them only into a separate Neon schema with a restricted role, or not at all.
-   Let only playbooks, which are aggregates, reach the public tables.
-   Keep the playbook → book lineage in a local gitignored file.
-   Never create `map_edges` rows that point at private essay IDs.

**B. Rights and logic contradictions**

-   **Class D means two things.** It's used for `.edu` link-only pages and for owned books. `F` is in the enum but never defined. Define A–F in one table, for example A=PD, B=CC0/BY, C=Erudite-owned or consented, D=link-only web, E=link-only media, F=private owned.
-   **"Already-verified findings" contradicts "never guess."** The research notes come from other models. Call them leads, require live re-verification, and set `verification_level=pending_review` until checked. Don't assert author names (the CSU Pueblo text) or the OpenStax license terms in the prompt as facts. Say "candidate, verify."
-   **Composite FK for bucket consistency.** Postgres CHECKs can't read other tables, so an `essay_maps` row can claim `public_redistributable` while its source is `public_link_only`. Fix with `UNIQUE (source_id, store_bucket)` on `sources` and a composite FK from `essay_maps`.
-   **Polymorphic edges.** `map_edges.from_id` and `to_id` can't have real FKs. Either use a trigger, or have `validate_kb.py` resolve every edge by type. As written, the validator doesn't check this.
-   **The Store B guard is missing.** Store C gets an n-gram guard, but Store B maps are generated from pages the agent read, with no guard. Run the same check against the in-memory fetched text, and don't store that text.
-   **Web compliance is missing.** Add robots.txt and ToS checks, a fetch rate limit, and a domain allowlist and denylist enforced in code (the listicle ban is currently only prose).
-   **Playbook lineage and n.** `sample_size_mapped >= 3` makes "median" and "top 2" statistics meaningless. Require n≥5 for any stat, and store the n alongside each stat.

**C. Schema and validator gaps**

-   **`beat.move` has no vocabulary.** The example uses `constraint_texture`, `intellectual_transfer`, and `in_medias_res`, none of which appear in Section 4. `tension` is also unconstrained, and `in_medias_res` doesn't match `opening_move=in_medias_res_action`. Add `beat.move` and `beat.tension` enums.
-   **Anti-inference only covers `origin_country`.** Apply it to all `context_tags` too. `low_income`, `gender_barrier`, and `single_parent_or_loss` are sensitive attributes about real people, so tag them only when the author states them. Invariant 7 can't be checked as written, so add an `origin_country_basis` column (`stated_in_source|unknown`) and enforce `unknown ⇒ origin_country='unknown'`.
-   **`signals_proven` overclaims.** A published admitted essay doesn't prove it caused admission. Rename it `signals_demonstrated`.
-   **`reflection_ratio_pct` is a false-precision LLM estimate.** Use `low|medium|high`, or compute it from a second labeling pass.
-   **`bd_transfer_pattern` per row invites stereotyping and templated essays.** Move it to playbook level, and add a rule that the advice never suggests inventing life material.
-   **Add provenance columns** to every labeled table: `labeler_model`, `prompt_version`, `labeled_at`, `confidence`, `human_reviewed`. Add a 10% human spot-check and a small gold set.
-   **Add freshness fields** to `ao_insights`: `cycle_year` and `as_of_date`. International aid policies change yearly.
-   **More validator invariants:**
    -   Edge endpoints resolve and edges reference only `display_to_user=true` nodes.
    -   Edge counts per essay are met.
    -   URLs return HTTP 200 and the domain is on the allowlist.
    -   AO quotes are ≤25 words.
    -   Multi-value fields don't mix `none_disclosed` with other tags.
    -   The 8-gram check runs as a required local step, with its result logged.
    -   Reject Strunk & White 1959/1979/2000 by `source_id`, not by a vague `Approach V.*` pattern.
-   **The CHECK implications need valid SQL**, because Postgres has no `->`:
    ```sql
    CHECK (store_bucket <> 'public_redistributable'
           OR (rights_class IN ('A','B','C') AND commercial_ok='yes' AND ai_ingestion_ok='yes'))
    ```
    The `display_to_user ⇒ not private` rule is already implied by the private rule, so drop it.

**D. Process gaps**

-   **Craft rules have no phase.** Nothing converts `essays_craft_seed_v2.tsv` to the 12-column schema, audits its per-rule rights, or extracts Strunk and CC BY rules. Add a Phase 1b.
-   **Single source of truth for vocabularies.** The enums appear in the prompt, the validator, and the schema. Put them in `vocab.json` and generate the validator checks and the DDL from it.
-   **Book type is unknown.** The map assumes admissions essays (`school_admitted`, `prompt_type`). If your EPUBs are literary essay anthologies, those fields are meaningless. Add `book_type` and `essay_genre` to the manifest, add `sha256`, and have the agent stop and ask if the book isn't an admissions-essay collection.
-   **Forced edges create junk.** "At least 2 rules + 1 AO insight + 1 playbook + 1 twin per essay" will make the agent fabricate weak links. Allow zero edges below a minimum weight, and require each rationale to be non-empty. Define twin as "disjoint `subject_tags`."
-   **Dropping essays after two failed rewrites** biases the corpus. Log the drops and report the rate by book.
-   **Add run controls:** `state/progress.json` for the web phase too, token and cost budgets, retry and backoff, temperature 0, JSON-schema-constrained output with a repair loop, and a `run_log.tsv`.
-   **Stop-and-ask conditions:** ambiguous license, unreachable URL, a DRM file, a schema migration, or an n-gram failure rate above X%.
-   **Neon safety:**
    -   Read the connection string from `$NEON_DATABASE_URL`.
    -   Load into a Neon branch first, in a transaction, using a staging table.
    -   Reconcile row counts and checksums.
    -   `ON CONFLICT DO UPDATE` never removes stale rows, so add a scoped prune step that requires confirmation.
    -   Give the runtime a read-only role.
-   **Git:** one commit per phase, no push, and `validate_kb.py` runs as a pre-commit hook.
-   **The 15-book playbook claim** ("backed by the private 15-book EPUB stats") shouldn't appear in anything user-facing.

**E. Wording**

"Future-proof," "zero copyright leaks," and "complete, personalized" are claims, not guarantees. Replace them with the tests that back them. "Zero vector DB" is fine, but state that recall depends on tag quality. Also note that legality of derived annotations varies by jurisdiction and license, and that this isn't legal advice.

**F. Corrected retrieval queries**

`$1`=subjects, `$2`=contexts (both `text[]`).

```sql
CREATE OR REPLACE FUNCTION overlap_n(a text[], b text[]) RETURNS int
LANGUAGE sql IMMUTABLE AS
$$ SELECT count(*)::int FROM unnest(a) x WHERE x = ANY(b) $$;

-- Q1: 2 clickable essays + 1 cross-domain twin
WITH primary_matches AS (
  SELECT essay_id, school_admitted, original_url, arc_archetype,
         pivot_mechanism, subject_tags, beat_graph_json,
         2*overlap_n(subject_tags,$1) + overlap_n(context_tags,$2) AS score
  FROM essay_maps
  WHERE display_to_user AND store_bucket='public_link_only'
    AND original_url <> '' AND subject_tags && $1
  ORDER BY score DESC, essay_id
  LIMIT 2
),
twin AS (
  SELECT m.essay_id, m.school_admitted, m.original_url, m.arc_archetype,
         m.pivot_mechanism, m.subject_tags, m.beat_graph_json, 0 AS score
  FROM primary_matches p
  JOIN map_edges e ON e.from_type='essay_map' AND e.from_id=p.essay_id
                  AND e.relation='structural_twin_of' AND e.to_type='essay_map'
  JOIN essay_maps m ON m.essay_id=e.to_id
  WHERE m.display_to_user AND NOT (m.subject_tags && $1)
  ORDER BY e.weight DESC, m.essay_id
  LIMIT 1
)
SELECT 'primary' AS role, * FROM primary_matches
UNION ALL
SELECT 'twin', * FROM twin;

-- Q2: playbooks (context-aware, minimum sample size)
SELECT playbook_id, title, sample_size_mapped, core_pattern_summary,
       recommended_beat_skeleton_json, top_cliches_to_cut, bd_advisor_note
FROM pattern_playbooks
WHERE target_subjects && $1 AND sample_size_mapped >= 5
ORDER BY 2*overlap_n(target_subjects,$1) + overlap_n(target_contexts,$2) DESC,
         sample_size_mapped DESC, playbook_id
LIMIT 2;

-- Q3: rules + AO insights, scoped to Q1's essay_ids ($3 text[])
(SELECT 'rule' AS kind, c.rule_id AS id, c.rule_name AS title,
        c.rule_principle AS body, c.diagnostic_question AS extra, e.weight
 FROM map_edges e JOIN craft_rules c ON c.rule_id=e.to_id
 WHERE e.relation='demonstrates_rule' AND e.to_type='craft_rule'
   AND e.from_id = ANY($3)
 ORDER BY e.weight DESC, c.rule_id LIMIT 3)
UNION ALL
(SELECT 'ao_insight', a.insight_id, a.school, a.claim_summary, a.original_url, e.weight
 FROM map_edges e JOIN ao_insights a ON a.insight_id=e.to_id
 WHERE e.relation='validates_ao_insight' AND e.to_type='ao_insight'
   AND e.from_id = ANY($3)
 ORDER BY e.weight DESC, a.insight_id LIMIT 3);
```

If Q1 returns nothing, the app should relax to a context-only match, so say so in the spec.

**G. Paste-in patch for the top of the prompt**

```text
PRE-FLIGHT (stop and ask the human if any item fails):
- Confirm book_type and licenses per manifest row; refuse DRM files; verify sha256.
- Confirm whether Store C text may go to a hosted API; otherwise use a local model.
- Treat research_inputs/ as unverified leads; re-verify every license/URL live.
- Read secrets only from env. Never print them. No git push. No destructive SQL
  without confirmation. Load Neon via a branch + transaction + staging table.
- vocab.json is the single source of truth for all enums; generate validator and DDL from it.
- Stop for human review after each phase; do not auto-advance.
```

I can produce the full revised prompt with `vocab.json`, `schema.sql`, and the validator skeleton, but the decisions in A3 and A4 (hosted vs. local for Store C, and whether private maps reach Neon) change the design, so tell me your answers first.

### 🧑‍💻 User

Please also read the companion piece pasted below. these two prompts will be given to my ai agent who will have the research done + private books folder. so give me both corrected. here is the companion piece: Essays Craft Rules v2 — Verified & Copyright-Cleaned
`canon_target=data/essays/craft_rules.tsv` · `store_bucket=public_redistributable`
`sources=SRC_PD_STRUNK1918 (Gutenberg #37134, 1918/1920 Public Domain) + SRC_ERUDITE_ORIG (Original Erudite Craft)`
**Fixes applied in this revision:**

-   Fixed off-by-one rule numbers against Project Gutenberg `#37134` (Section III Rules 8–11).
-   Restored **Rule 12 (_Use definite, specific, concrete language_)** to `SRC_PD_STRUNK1918` (verified present in the 1918/1920 public-domain text).
-   Confirmed zero 1959 Strunk & White (`Approach V.*`) references remain.
-   Formatted as a readable Markdown table below, followed by the exact raw 12-column TSV block ready to save as `data/essays/craft_rules.tsv`.

---

**1. Readable Table (18 Rules)**
| `rule_id` | `source_id` | `section_ref` | `category` | `rule_name` | `rule_principle` | `bad_example` | `good_example` | `diagnostic_question` | `priority` |
|---|---|---|---|---|---|---|---|---|---|
| `craft.strunk1918.paragraph_unit` | `SRC_PD_STRUNK1918` | Section III, Rule 8 | `structure` | Make the paragraph the unit of composition | Each paragraph should advance one distinct beat or topic; break walls of text cleanly when the thought pivots. | (One 280-word paragraph mixing childhood memory, O-Level grades, club leadership, and career goals.) | Paragraph 1: the broken generator. Paragraph 2: tracing the circuit. Paragraph 3: what troubleshooting taught me about uncertainty. | Can you give each paragraph in your draft a 3-word beat title? If a paragraph needs two titles, split it. | 1 |
| `craft.strunk1918.topic_sentence` | `SRC_PD_STRUNK1918` | Section III, Rule 9 | `structure` | Begin each paragraph with a clear anchor | Guide the reader cleanly from paragraph to paragraph so the opening sentence orients the beat that follows. | (Paragraph opens with an unrelated tangent before mentioning the debate round halfway through.) | Our quarterfinal collapse began not at the podium, but in the ten silent minutes of prep beforehand. | If a reader reads only the first sentence of every paragraph, can they follow your essay's arc? | 2 |
| `craft.strunk1918.active_voice` | `SRC_PD_STRUNK1918` | Section III, Rule 10 | `voice` | Use the active voice | The active voice is more direct and vigorous than the passive voice; make the actor perform the verb. | A new debate club was founded by me when it was realized that students lacked confidence. | I founded our school's debate club after watching three classmates freeze during morning assembly. | Scan for "was/were + verb": where are you hiding your own agency behind passive phrasing? | 1 |
| `craft.strunk1918.positive_form` | `SRC_PD_STRUNK1918` | Section III, Rule 11 | `voice` | Put statements in positive form | Make definite assertions; avoid tame, colorless, hesitating, non-committal language built around "not". | I did not think the physics lab was very useful, and I was not confident in my results. | The broken oscilloscope turned our physics lab into guesswork, and my first three readings contradicted the textbook. | Where are you saying what something was NOT instead of stating directly what it WAS? | 2 |
| `craft.strunk1918.specific_concrete` | `SRC_PD_STRUNK1918` | Section III, Rule 12 | `specificity` | Use definite, specific, concrete language | Prefer the specific to the general, the definite to the vague, and the concrete to the abstract. | I worked hard in a difficult community project that helped many underprivileged students learn math. | Every Friday at 6 a.m., I taught fractions to nine rickshaw-pullers' children on a plastic mat behind our garage. | Where can you swap an abstract noun ("passion", "hard work", "impact") for one physical detail the reader can see or hear? | 1 |
| `craft.strunk1918.omit_needless_words` | `SRC_PD_STRUNK1918` | Section III, Rule 13 | `grammar_clarity` | Omit needless words | Vigorous writing is concise; a sentence should contain no unnecessary words and a paragraph no unnecessary sentences. | Due to the fact that I have always had a deep passion for the field of computer science, I decided to start coding. | I started coding at fourteen to fix my father's inventory spreadsheet. | Which filler phrases ("due to the fact that", "always had a passion for", "it is important to note") can you cut right now? | 1 |
| `craft.strunk1918.avoid_loose_chains` | `SRC_PD_STRUNK1918` | Section III, Rule 14 | `grammar_clarity` | Avoid a succession of loose sentences | Do not string together endless "and / so / but" clauses; vary sentence structure to control pace and emphasis. | I joined the robotics club, and we had no parts, so I went to Patuatuli, and I bought cheap sensors, and they failed. | When our club ran out of funding, I rode a bus to Patuatuli for discount sensors—every single one failed on the first run. | Where do three or more sentences in a row have the exact same "I did X, and then Y" rhythm? | 2 |
| `craft.strunk1918.parallel_form` | `SRC_PD_STRUNK1918` | Section III, Rule 15 | `grammar_clarity` | Express coordinate ideas in similar form | Parallel grammatical structure makes complex ideas effortless to read and gives prose clean rhythm. | I enjoy writing Python scripts, to play the tabla, and arguing about history. | I write Python scripts, practice the tabla, and argue about history. | Where do your lists or comparisons break grammatical symmetry? | 2 |
| `craft.strunk1918.keep_related_together` | `SRC_PD_STRUNK1918` | Section III, Rule 16 | `grammar_clarity` | Keep related words together | Place modifiers next to the words they actually describe so sentences never snag or mislead the reader. | Covered in chalk dust, the math proof finally made sense to me at the blackboard. | Covered in chalk dust at the blackboard, I finally saw why the proof worked. | Read your longest sentences slowly: does any opening phrase accidentally modify the wrong noun? | 2 |
| `craft.strunk1918.emphatic_end` | `SRC_PD_STRUNK1918` | Section III, Rule 18 | `structure` | Place emphatic words at the end | The end of a sentence or paragraph carries the strongest punch; put your sharpest insight last, not buried in the middle. | I realized I loved untangling messy logistics more than winning medals, while sorting flood relief boxes at midnight. | Sorting flood relief boxes at midnight, I realized I cared less about winning medals than untangling messy logistics. | Does the final clause of your opening and closing paragraphs land on your strongest image or trail off? | 1 |
| `craft.erudite.plain_authentic_diction` | `SRC_ERUDITE_ORIG` | Core 1 | `voice` | Write in plain, natural English—cut thesaurus inflation | Ornate, artificially formal prose sounds rehearsed and obscures your actual voice; precision beats big vocabulary. | As the incandescent orb of dawn illuminated the labyrinthine corridors of my nascent intellect, I embarked upon an odyssey of erudition. | At 5 a.m., I opened the chemistry past paper on our dining table before load-shedding cut the fan. | If you read this paragraph aloud to a close friend, which words would sound fake? | 1 |
| `craft.erudite.earned_scale` | `SRC_ERUDITE_ORIG` | Core 2 | `reflection` | Do not overclaim life transformation | Grand claims ("this moment permanently transformed my soul") break trust; keep the takeaway proportional to the actual scene. | Losing that regional debate taught me everything about humanity and changed my entire destiny forever. | Losing the quarterfinal forced me to stop rehearsing rebuttals and actually listen to what my opponent was conceding. | Where are you claiming a bigger life lesson than the scene in your essay has actually earned? | 1 |
| `craft.erudite.cut_throat_clearing` | `SRC_ERUDITE_ORIG` | Core 3 | `opening` | Delete the warm-up paragraph | First drafts almost always waste the opening paragraph on generic philosophy; the real essay usually starts at paragraph two. | Since the dawn of civilization, humans have been fascinated by numbers. Growing up in Bangladesh, I also developed a keen interest in math. | My grandfather kept his shop ledger in four colors of ballpoint pen, and at age nine I tried to audit him. | What happens if you delete your entire first paragraph and open directly on your first concrete scene? | 1 |
| `craft.erudite.single_moment_zoom` | `SRC_ERUDITE_ORIG` | Core 4 | `structure` | Zoom into ten minutes, not four years | Summaries of multi-year activities belong in the Activities List; essays work best when they enter one small scene that shows how your mind works. | For four years I was captain of the robotics team, where we won five trophies and learned teamwork. | Twenty minutes before judging, our chassis cracked in half, and I had to choose between rebuilding or simplifying the code. | Are you recapping your resume, or putting the reader inside one concrete moment of decision? | 1 |
| `craft.erudite.reflection_budget` | `SRC_ERUDITE_ORIG` | Core 5 | `reflection` | Budget 35–45% for reflection, not just plot | Admissions officers admit the thinking mind behind the event; spend real word count showing how your mental model shifted. | (550 words recounting every round of an Olympiad, followed by 2 rushed sentences saying "I learned perseverance.") | (320 words on one stuck proof + 280 words unpacking how abandoning speed-drills changed how I ask questions across subjects.) | What did you believe BEFORE this moment that you no longer believe AFTER it? | 1 |
| `craft.erudite.avoid_savior_framing` | `SRC_ERUDITE_ORIG` | Core 6 | `trap` | Avoid the charity/savior cliché | Writing about helping "the less fortunate" from above signals privilege rather than maturity; write as an equal collaborator or learner. | Visiting the neighborhood workshop opened my eyes to how lucky I am and made me grateful for my education. | Working beside our local electrician showed me he diagnosed transformer faults faster by ear than I could with a multimeter. | Does your draft treat another person as a prop for your own growth, or as someone who genuinely challenged your thinking? | 1 |
| `craft.erudite.bd_lived_texture` | `SRC_ERUDITE_ORIG` | Core 7 | `specificity` | Show Bangladeshi context through action, not Wikipedia exposition | Do not waste 100 words explaining traffic, load-shedding, or HSC; drop lived detail directly into the scene so any reader feels it immediately. | Bangladesh is a densely populated developing nation in South Asia where power outages and resource limits are common challenges. | When the IPS beeped dead mid-compile, I carried my laptop to the rooftop stairwell for the last daylight and my neighbor's Wi-Fi. | Where are you explaining Bangladesh like a textbook instead of letting the reader step into your actual room or street? | 1 |
| `craft.erudite.uc_piq_directness` | `SRC_ERUDITE_ORIG` | Core 8 | `structure` | Match register to prompt type (UC PIQ vs. Personal Statement) | UC Personal Insight Questions reward clear, direct, structured answers ("interview on paper") rather than poetic metaphors or suspense. | (350-word abstract metaphor comparing a monsoon storm to leadership growth for a UC PIQ.) | Direct opening naming the concrete organizational bottleneck, 2 specific changes implemented, measurable result, and what you would refine next. | If this is a UC PIQ or short state-school prompt, can the reader identify your concrete answer in the first two sentences? | 2 |

---

**2. Raw TSV Block (Copy Directly to `data/essays/craft_rules.tsv`)**

```tsv
rule_id	source_id	source_book	section_ref	store_bucket	category	rule_name	rule_principle	bad_example	good_example	diagnostic_question	priority
craft.strunk1918.paragraph_unit	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 8	public_redistributable	structure	Make the paragraph the unit of composition	Each paragraph should advance one distinct beat or topic; break walls of text cleanly when the thought pivots.	(One 280-word paragraph mixing childhood memory, O-Level grades, club leadership, and career goals.)	Paragraph 1: the broken generator. Paragraph 2: tracing the circuit. Paragraph 3: what troubleshooting taught me about uncertainty.	Can you give each paragraph in your draft a 3-word beat title? If a paragraph needs two titles, split it.	1
craft.strunk1918.topic_sentence	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 9	public_redistributable	structure	Begin each paragraph with a clear anchor	Guide the reader cleanly from paragraph to paragraph so the opening sentence orients the beat that follows.	(Paragraph opens with an unrelated tangent before mentioning the debate round halfway through.)	Our quarterfinal collapse began not at the podium, but in the ten silent minutes of prep beforehand.	If a reader reads only the first sentence of every paragraph, can they follow your essay's arc?	2
craft.strunk1918.active_voice	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 10	public_redistributable	voice	Use the active voice	The active voice is more direct and vigorous than the passive voice; make the actor perform the verb.	A new debate club was founded by me when it was realized that students lacked confidence.	I founded our school's debate club after watching three classmates freeze during morning assembly.	Scan for "was/were + verb": where are you hiding your own agency behind passive phrasing?	1
craft.strunk1918.positive_form	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 11	public_redistributable	voice	Put statements in positive form	Make definite assertions; avoid tame, colorless, hesitating, non-committal language built around "not".	I did not think the physics lab was very useful, and I was not confident in my results.	The broken oscilloscope turned our physics lab into guesswork, and my first three readings contradicted the textbook.	Where are you saying what something was NOT instead of stating directly what it WAS?	2
craft.strunk1918.specific_concrete	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 12	public_redistributable	specificity	Use definite, specific, concrete language	Prefer the specific to the general, the definite to the vague, and the concrete to the abstract.	I worked hard in a difficult community project that helped many underprivileged students learn math.	Every Friday at 6 a.m., I taught fractions to nine rickshaw-pullers' children on a plastic mat behind our garage.	Where can you swap an abstract noun ("passion", "hard work", "impact") for one physical detail the reader can see or hear?	1
craft.strunk1918.omit_needless_words	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 13	public_redistributable	grammar_clarity	Omit needless words	Vigorous writing is concise; a sentence should contain no unnecessary words and a paragraph no unnecessary sentences.	Due to the fact that I have always had a deep passion for the field of computer science, I decided to start coding.	I started coding at fourteen to fix my father's inventory spreadsheet.	Which filler phrases ("due to the fact that", "always had a passion for", "it is important to note") can you cut right now?	1
craft.strunk1918.avoid_loose_chains	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 14	public_redistributable	grammar_clarity	Avoid a succession of loose sentences	Do not string together endless "and / so / but" clauses; vary sentence structure to control pace and emphasis.	I joined the robotics club, and we had no parts, so I went to Patuatuli, and I bought cheap sensors, and they failed.	When our club ran out of funding, I rode a bus to Patuatuli for discount sensors—every single one failed on the first run.	Where do three or more sentences in a row have the exact same "I did X, and then Y" rhythm?	2
craft.strunk1918.parallel_form	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 15	public_redistributable	grammar_clarity	Express coordinate ideas in similar form	Parallel grammatical structure makes complex ideas effortless to read and gives prose clean rhythm.	I enjoy writing Python scripts, to play the tabla, and arguing about history.	I write Python scripts, practice the tabla, and argue about history.	Where do your lists or comparisons break grammatical symmetry?	2
craft.strunk1918.keep_related_together	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 16	public_redistributable	grammar_clarity	Keep related words together	Place modifiers next to the words they actually describe so sentences never snag or mislead the reader.	Covered in chalk dust, the math proof finally made sense to me at the blackboard.	Covered in chalk dust at the blackboard, I finally saw why the proof worked.	Read your longest sentences slowly: does any opening phrase accidentally modify the wrong noun?	2
craft.strunk1918.emphatic_end	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918/1920)	Section III, Rule 18	public_redistributable	structure	Place emphatic words at the end	The end of a sentence or paragraph carries the strongest punch; put your sharpest insight last, not buried in the middle.	I realized I loved untangling messy logistics more than winning medals, while sorting flood relief boxes at midnight.	Sorting flood relief boxes at midnight, I realized I cared less about winning medals than untangling messy logistics.	Does the final clause of your opening and closing paragraphs land on your strongest image or trail off?	1
craft.erudite.plain_authentic_diction	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 1	public_redistributable	voice	Write in plain, natural English—cut thesaurus inflation	Ornate, artificially formal prose sounds rehearsed and obscures your actual voice; precision beats big vocabulary.	As the incandescent orb of dawn illuminated the labyrinthine corridors of my nascent intellect, I embarked upon an odyssey of erudition.	At 5 a.m., I opened the chemistry past paper on our dining table before load-shedding cut the fan.	If you read this paragraph aloud to a close friend, which words would sound fake?	1
craft.erudite.earned_scale	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 2	public_redistributable	reflection	Do not overclaim life transformation	Grand claims ("this moment permanently transformed my soul") break trust; keep the takeaway proportional to the actual scene.	Losing that regional debate taught me everything about humanity and changed my entire destiny forever.	Losing the quarterfinal forced me to stop rehearsing rebuttals and actually listen to what my opponent was conceding.	Where are you claiming a bigger life lesson than the scene in your essay has actually earned?	1
craft.erudite.cut_throat_clearing	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 3	public_redistributable	opening	Delete the warm-up paragraph	First drafts almost always waste the opening paragraph on generic philosophy; the real essay usually starts at paragraph two.	Since the dawn of civilization, humans have been fascinated by numbers. Growing up in Bangladesh, I also developed a keen interest in math.	My grandfather kept his shop ledger in four colors of ballpoint pen, and at age nine I tried to audit him.	What happens if you delete your entire first paragraph and open directly on your first concrete scene?	1
craft.erudite.single_moment_zoom	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 4	public_redistributable	structure	Zoom into ten minutes, not four years	Summaries of multi-year activities belong in the Activities List; essays work best when they enter one small scene that shows how your mind works.	For four years I was captain of the robotics team, where we won five trophies and learned teamwork.	Twenty minutes before judging, our chassis cracked in half, and I had to choose between rebuilding or simplifying the code.	Are you recapping your resume, or putting the reader inside one concrete moment of decision?	1
craft.erudite.reflection_budget	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 5	public_redistributable	reflection	Budget 35–45% for reflection, not just plot	Admissions officers admit the thinking mind behind the event; spend real word count showing how your mental model shifted.	(550 words recounting every round of an Olympiad, followed by 2 rushed sentences saying "I learned perseverance.")	(320 words on one stuck proof + 280 words unpacking how abandoning speed-drills changed how I ask questions across subjects.)	What did you believe BEFORE this moment that you no longer believe AFTER it?	1
craft.erudite.avoid_savior_framing	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 6	public_redistributable	trap	Avoid the charity/savior cliché	Writing about helping "the less fortunate" from above signals privilege rather than maturity; write as an equal collaborator or learner.	Visiting the neighborhood workshop opened my eyes to how lucky I am and made me grateful for my education.	Working beside our local electrician showed me he diagnosed transformer faults faster by ear than I could with a multimeter.	Does your draft treat another person as a prop for your own growth, or as someone who genuinely challenged your thinking?	1
craft.erudite.bd_lived_texture	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 7	public_redistributable	specificity	Show Bangladeshi context through action, not Wikipedia exposition	Do not waste 100 words explaining traffic, load-shedding, or HSC; drop lived detail directly into the scene so any reader feels it immediately.	Bangladesh is a densely populated developing nation in South Asia where power outages and resource limits are common challenges.	When the IPS beeped dead mid-compile, I carried my laptop to the rooftop stairwell for the last daylight and my neighbor's Wi-Fi.	Where are you explaining Bangladesh like a textbook instead of letting the reader step into your actual room or street?	1
craft.erudite.uc_piq_directness	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 8	public_redistributable	structure	Match register to prompt type (UC PIQ vs. Personal Statement)	UC Personal Insight Questions reward clear, direct, structured answers ("interview on paper") rather than poetic metaphors or suspense.	(350-word abstract metaphor comparing a monsoon storm to leadership growth for a UC PIQ.)	Direct opening naming the concrete organizational bottleneck, 2 specific changes implemented, measurable result, and what you would refine next.	If this is a UC PIQ or short state-school prompt, can the reader identify your concrete answer in the first two sentences?	2
```

### 🤖 Assistant — claude-sonnet-5-5-high

**Corrected prompts for Erudite Essays**

I can't browse, so I couldn't verify these myself: Gutenberg #37134 being the 1918 Strunk text, the CSU Pueblo authors and license, and the OpenStax terms. Both documents tell the agent to treat them as leads and verify them live.

**Defaults I chose for the decisions you didn't answer.** Change them if you disagree.

| Decision                                  | Default                                                                                                                                                                           |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Send private-book text to a hosted model? | Only for books where **you** set `llm_processing_ok=yes` in the manifest, after checking the EPUB license and the provider's retention terms. Otherwise the agent skips the book. |
| Do private essay maps reach Git or Neon?  | **No.** They live in gitignored local files. Only aggregated playbooks (n≥5, no book names) go public.                                                                            |
| Research notes                            | Treated as unverified leads and re-verified live.                                                                                                                                 |
| Strunk and Erudite rules                  | Start as `pending_verification` until checked against the source or approved by you.                                                                                              |

**Fixes in the craft rules companion**

-   **Rule numbers.** Your numbering (8–16, 18) matches my recollection of Strunk 1918. The book calls them "Chapter II/III", not "Section III".
-   **Rule 7 was missing.** Your rule 16 example ("Covered in chalk dust…") is actually a dangling participle, which is Rule 7. I added Rule 7 with that example and gave Rule 16 a real misplaced-modifier example.
-   **Contradictory example.** The Rule 12 good example (teaching rickshaw-pullers' children) violated your own savior-framing rule. It's replaced.
-   **Place name.** "Patuatuli" is changed to Elephant Road. Please confirm it.
-   **Unmeasured numbers.** "35–45% reflection" and "interview on paper" were presented as facts. They're now labeled `erudite_heuristic` and softened.
-   **Local context rule.** The Bangladesh rule now allows one clause of explanation for US readers and says to use only details from the student's real life.
-   **New columns.** `evidence_basis`, `review_status`, and `version`.
-   **TSV parsing.** The validator must read with `csv.QUOTE_NONE`, because the cells contain double quotes.
-   **Duplicate table.** I dropped the Markdown table because a duplicate drifts out of sync. Generate it from the TSV.

---

**DOCUMENT 1 — MASTER CLI PROMPT (paste verbatim)**

```text
ERUDITE ESSAYS — KNOWLEDGE BASE BUILD (v3)

ROLE
You are the Lead Data Architect & Research Engineer for Erudite Essays: a rights-aware, structurally mapped knowledge base for US undergraduate admissions essay advising (first users: Bangladeshi and South/Southeast Asian applicants; schema must stay region-neutral).
You build files and scripts. You do not decide rights questions; you flag them.

INPUTS YOU WILL FIND
- private_books/*.epub + private_books/manifest.tsv
- data/essays/craft_rules.tsv (the "Craft Rules v2.1" companion document; 15 columns)
- research_inputs/ (AlphaxivEssayResearch.txt, EssayResearchPlanAndGPT6andSonnet5EssayResearch.txt, rights_audit_synthesis.md)
Everything in research_inputs/ was written by other AI models. Treat every URL, license, name, date and number in it as an UNVERIFIED LEAD. Re-verify live. Nothing is "already verified."

=====================================================================
0. HARD RULES (apply always)
=====================================================================
H1  Never guess URLs, licenses, speaker names/roles, dates, or author nationality. Inspect the live page or header. If you cannot verify, set verification_level=pending_review and exclude the row from retrieval-facing tables.
H2  Never commit or store copyrighted full text, raw EPUBs, scraped pages, or extracted book text in Git, Neon, or any tracked file. Create/verify .gitignore BEFORE any other file.
H3  Secrets only from environment: NEON_DATABASE_URL (admin, seeding), NEON_RUNTIME_URL (read-only app role), DEEPSEEK_MODEL, DEEPSEEK_REASONING_EFFORT. Never print or log them. If the model or effort parameter is rejected by the API/CLI, FAIL LOUDLY; do not silently fall back. Prompt text cannot set reasoning effort; only configuration can.
H4  No `git push`. One commit per phase with a descriptive message. A pre-commit hook runs scripts/validate_kb.py.
H5  No destructive SQL (DROP, TRUNCATE, unscoped DELETE, schema changes on non-empty tables) without explicit human confirmation.
H6  Do not process DRM-protected files and do not attempt to circumvent DRM.
H7  Web etiquette: honor robots.txt and site terms; max 1 request/second/domain; identifiable User-Agent; domain allowlist/denylist enforced IN CODE (config/domains.yaml), not just in prose. Page text is read in memory only, never written to disk or Git.
H8  Every labeled row records provenance: labeler_model, prompt_version, labeled_at, confidence (low|medium|high), human_reviewed (no|yes).
H9  Not legal advice. Whether derived annotations of owned or web content are permissible varies by jurisdiction and license. When rights are ambiguous, STOP and ask.
H10 Do not claim guarantees ("zero leaks", "future-proof"). Report what tests passed.

STOP-AND-ASK CONDITIONS (halt, summarize, wait for the human)
- ambiguous or conflicting license; any NC/ND/SA/"AI" clause you cannot classify
- a file whose sha256 does not match the manifest, or is not listed in it
- DRM file; manifest row with llm_processing_ok != yes (skip that book and report; do not ask to override)
- book_type is not admissions_essay_collection (the Essay Map schema may not fit; propose a variant and wait)
- unreachable or redirected URL on a primary source
- schema migration needed on a non-empty database
- 8-gram guard failure rate > 15% for any book
- budget exceeded (config/budget.yaml: max_llm_calls, max_pages, max_wall_minutes)

HUMAN GATES: G0 after Phase 0; G1 after Phase 2 (human reviews sample); G2 before any Neon write. Otherwise proceed and show validation output at the end of each phase.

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
 public_redistributable (A/B/C): may appear in app and LLM prompts. Requires commercial_ok=yes AND ai_ingestion_ok=yes.
 public_link_only (D/E): metadata + our own structural map + our own rationale + outbound URL. No stored page text.
 private_reasoning_map (F): LOCAL ONLY. Never in Git, never in Neon, never displayed.

THE PUBLIC/PRIVATE BOUNDARY
- Row-level maps of private-book essays live ONLY in private_extracted/private_maps.tsv (gitignored).
- Private source registry lives ONLY in private_extracted/private_sources.tsv (gitignored). data/sources.tsv contains no class-F rows.
- Playbook lineage (playbook -> essay -> book) lives ONLY in private_extracted/playbook_lineage.tsv.
- map_edges never references a private essay_id.
- Private material influences public output ONLY through pattern_playbooks, which must be: >=5 maps in cluster, no single book >50% of a cluster, no book titles/authors/essay plot details, original wording, and pass the n-gram guard against the full private corpus.
- Nothing user-facing may mention the number or identity of private books.

=====================================================================
2. REPOSITORY LAYOUT (create in this order)
=====================================================================
.gitignore            # first. Must ignore: private_books/ private_extracted/ state/ *.epub *.pdf .env* __pycache__/
config/vocab.json     # SINGLE SOURCE OF TRUTH for every enum below. validator + DDL are generated from it.
config/domains.yaml   # allowlist (e.g. .edu, commonapp.org, owl.purdue.edu, specific media) and denylist (consultancy/listicle/scraper sites)
config/budget.yaml
private_books/        # manifest.tsv + EPUBs (local)
private_extracted/    # jsonl checkpoints, private_maps.tsv, private_sources.tsv, playbook_lineage.tsv (local)
research_inputs/
state/progress.json   # resumability for ALL phases
run_log.tsv           # model, prompt_version, phase, item, status, timestamp (no secrets)
data/sources.tsv
data/essays/{craft_rules,essay_maps,ao_insights,pattern_playbooks,map_edges}.tsv
db/schema.sql         # generated from vocab.json + hand-written constraints
scripts/{gen_from_vocab.py, fetch_and_map_web.py, extract_epub_maps.py, build_playbooks.py, build_edges.py, validate_kb.py, leak_scan_local.py, seed_neon.py}
reports/{coverage_audit.md, human_review_sample.tsv, label_agreement.md, retrieval_examples.md}

manifest.tsv columns (stop if any are missing):
book_id source_id title author year epub_path sha256 book_type drm_free llm_processing_ok license_note
book_type: admissions_essay_collection | literary_essay_anthology | craft_guide | other

=====================================================================
3. FILE FORMAT RULES
=====================================================================
UTF-8, LF line endings, tab-delimited, header row exactly as specified, no tabs/newlines inside cells (replace with spaces). Read AND write with Python csv using quoting=csv.QUOTE_NONE (cells contain literal double quotes). Multi-value cells are pipe-separated. Empty = "". Stable primary keys. Validator must reject any row whose column count differs from the header.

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
 source_id authority_tier rights_class exact_license commercial_ok ai_ingestion_ok store_bucket publisher title author original_url archive_url pub_date retrieved_at http_status content_sha256 robots_ok attribution_text verification_level notes

data/essays/craft_rules.tsv (Git; Store A)
 rule_id source_id source_book section_ref store_bucket category rule_name rule_principle bad_example good_example diagnostic_question priority evidence_basis review_status version

data/essays/essay_maps.tsv (Git; public_link_only, plus public_redistributable if consented/original; NEVER class F)
 essay_id source_id store_bucket display_to_user original_url applicant_type school_admitted school_bucket origin_country origin_country_basis prompt_type context_tags context_basis subject_tags technique_tags arc_archetype opening_move pivot_mechanism closing_move reflection_level beat_graph_json signals_demonstrated cliche_note ao_commentary_summary bibliographic_ref content_sha256 labeler_model prompt_version labeled_at confidence human_reviewed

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
 - weight 0.0–1.0; do NOT create edges below 0.5; rationale must be non-empty; method = rule_based | llm_judged.

=====================================================================
6. ESSAY MAP MODEL (labeling rules)
=====================================================================
- Model each essay as: identity/rights; context; subject; rhetorical structure; advising signals. Not a text blob.
- STRICT ANTI-INFERENCE: origin_country, applicant_type, school_admitted, and every context_tag are filled ONLY if the source itself states them. Never infer from a name, topic, or school. If not stated: origin_country="unknown" with origin_country_basis=unknown; context_tags=none_disclosed with context_basis=none_stated. none_disclosed may not be combined with other tags. Several context tags are sensitive personal attributes: tag only what the author or the page explicitly states.
- reflection_level (low|medium|high) replaces numeric percentages (an LLM cannot measure them reliably).
- beat_graph_json: single-line JSON array of 4–6 beats {"idx","phase","pct","move","tension","function"}. phase/move/tension from vocab; move must be allowed for its phase; pct values sum to 95–105; function <=12 words, abstract, no names, places, numbers, or plot specifics.
- signals_demonstrated means "traits visible in the essay," not "reasons the applicant was admitted." Never state or imply causation.
- cliche_note: <=1 sentence, abstract, optional.
- ao_commentary_summary: only when the official page contains admissions-officer commentary; own words.
- Per-essay "Bangladeshi transfer" text is NOT stored. Regional advice lives only in playbooks (advisor_note_regional).
- Output generation: temperature 0, JSON-schema-constrained output, repair loop max 2 attempts, then log and drop.

N-GRAM GUARD (two modes, same function)
 - Web (Store B): compare ALL generated text fields against the in-memory fetched page text before discarding it. Any 8-consecutive-word match -> rewrite (max 2) -> else drop and log.
 - Private (Store C): compare against the extracted book text, locally.
 - Playbooks: compare against the ENTIRE private corpus, locally (scripts/leak_scan_local.py), before any commit.
 - The guard is a weak proxy; the real defense is abstraction. Also reject function strings containing digits or capitalized proper nouns.
 - Report dropped-essay rates per book (dropping biases the corpus; the rate must be visible).

=====================================================================
7. PHASES
=====================================================================
PHASE 0 — PRE-FLIGHT  (then GATE G0)
 1. Create .gitignore and verify with `git check-ignore` that private_books/, private_extracted/, state/, *.epub, *.pdf are ignored.
 2. Write config/vocab.json; generate validator vocab checks and the DDL enum CHECKs from it.
 3. Verify env vars exist (names only, never values). Test the model parameter. Fail loudly on rejection.
 4. Read manifest.tsv: confirm sha256 of each EPUB, drm_free, llm_processing_ok, book_type. Report a table of which books are eligible, skipped, or need a human decision.
 5. Inventory research_inputs/: list every URL/license claim as an unverified lead (leads.tsv, local).

PHASE 1 — WEB CORPUS (Store A + B)
 1. Candidate Store A (verify live; do not assume):
    - Strunk, The Elements of Style, 1918 edition, Project Gutenberg #37134: confirm title page, edition year, and public-domain notice. NEVER any 1959+ Strunk & White edition.
    - CSU Pueblo "Writing and Rhetoric" (Pressbooks): confirm authors, exact license, and chapter-level exceptions; third-party-licensed chapters are excluded. If anything other than CC BY 4.0/CC0 -> reclassify to Store B or exclude.
    - SRC_ERUDITE_ORIG: Class C, founder-authored. Founder confirms ownership.
 2. Candidate Store B (verify live): JHU, Hamilton, Connecticut College "Essays That Worked" individual pages; Yale, MIT, Tufts, UVA, Georgia Tech, Amherst/Williams/Swarthmore/Smith/Mount Holyoke admissions pages; UC PIQ official guide; Common App guidance; Purdue OWL; OpenStax (CC BY-NC-SA + AI-use terms: link-only); 3–5 heralded media pieces. Follow citations to primary .edu pages; reject consultancy, listicle, and scraper sites via config/domains.yaml.
 3. For each URL: fetch, record http_status, final URL (flag redirects), robots_ok, retrieved_at, content_sha256, archive_url (via Internet Archive availability lookup, if present). Read text in memory only.
 4. Produce essay_maps rows (Store B) and ao_insights rows. Targets (not quotas; quality over count; never pad): ~30–50 essay maps, ~25–40 AO insights. Run the web n-gram guard.
 5. Write data/sources.tsv. Anything that cannot be verified -> verification_level=pending_review and EXCLUDED from retrieval-facing outputs.

PHASE 1b — CRAFT RULES
 1. Load data/essays/craft_rules.tsv (companion document). Do not silently edit rows.
 2. For each SRC_PD_STRUNK1918 row, open the Gutenberg text and confirm the chapter, rule number, and rule title (Chapter II rules 1–7; Chapter III rules 8–18). Match -> review_status=verified_against_source. Mismatch -> review_status=needs_fix and report; do not auto-correct.
 3. Strunk bad/good examples are Erudite-authored illustrations, not quotations; keep them that way.
 4. CC BY rules from CSU Pueblo may be added only after the exact-license check, with attribution_text, as new rows (review_status=pending_verification). Do not paraphrase from any NC/SA/OpenStax source into Store A.
 5. Report gaps (e.g., why_us, activity_elaboration rules) as proposals only. Do not add them unasked.

PHASE 2 — PRIVATE EPUB MAPS (local only)  (then GATE G1)
 1. scripts/extract_epub_maps.py: only manifest-listed files whose sha256 matches AND llm_processing_ok=yes AND book_type=admissions_essay_collection.
 2. Parse spine (ebooklib + BeautifulSoup) in chunks; split into candidate essays (200–1,600 words); dedupe by sha256 of normalized word slices; checkpoint every item to private_extracted/*.jsonl and state/progress.json (resumable).
 3. Generate maps per Section 6 (same model/prompt versioning, temperature 0, schema-constrained). Run the private n-gram guard.
 4. Write ONLY to private_extracted/private_maps.tsv and private_extracted/private_sources.tsv.
 5. Double-label a random 20% with a differently worded prompt; report per-field agreement in reports/label_agreement.md. Fields with <70% agreement are marked low-reliability and excluded from playbook statistics and retrieval ranking.
 6. Write reports/human_review_sample.tsv: a random 10% of all maps (Store B and C) with blank columns for human verdicts. HALT for human review (G1). Never print private text in logs or reports.

PHASE 3 — PLAYBOOKS
 1. Cluster Store B + Store C maps (local) by arc_archetype, then subject_tags/context_tags overlap. Emit a playbook only if the cluster has >=5 maps, no book >50%, and >=2 display_to_user=true examples. Emit as many as the data supports; do not pad to hit a number.
 2. Compute stats with n shown. Describe patterns in original language; no book names, authors, plots.
 3. Write the lineage file locally. Run leak_scan_local.py (8-gram vs all private text). Failures -> rewrite or drop.
 4. Link linked_craft_rule_ids to existing rule_ids.

PHASE 4 — GRAPH + DATABASE  (then GATE G2 before any Neon write)
 1. build_edges.py: public nodes only (display_to_user=true essay maps, ao_insights, craft_rules, playbooks).
    - demonstrates_rule / validates_ao_insight: rule_based matching on tags first; llm_judged only to break ties; require non-empty rationale; weight >=0.5.
    - structural_twin_of: same arc_archetype OR pivot_mechanism, AND disjoint subject_tags.
    - No quotas. Some essays may legitimately have zero edges. Report coverage per essay.
 2. db/schema.sql (Neon Postgres):
    - Tables: sources, essay_maps, ao_insights, craft_rules, pattern_playbooks, map_edges. NO tables for private data.
    - UNIQUE (source_id, store_bucket) on sources; composite FK (source_id, store_bucket) from every table that has both columns, so row bucket must equal source bucket.
    - TEXT[] + GIN on context_tags, subject_tags, technique_tags, signals_demonstrated, target_subjects, target_contexts. JSONB for beat_graph_json, recommended_beat_skeleton_json, stats_json.
    - Valid-SQL CHECKs (Postgres has no "->"):
        CHECK (store_bucket <> 'public_redistributable' OR (rights_class IN ('A','B','C') AND commercial_ok='yes' AND ai_ingestion_ok='yes'))
        CHECK (store_bucket <> 'public_link_only' OR rights_class IN ('D','E'))
        CHECK (store_bucket <> 'private_reasoning_map')   -- on every Neon table: private rows can never be loaded
        CHECK (NOT display_to_user OR original_url <> '')
        CHECK (weight BETWEEN 0.5 AND 1.0)
        CHECK (origin_country_basis='stated_in_source' OR origin_country='unknown')
    - Helper function overlap_n(text[], text[]) used by retrieval queries.
    - Roles: erudite_runtime_ro (SELECT only) for the app.
    - Polymorphic edge endpoints cannot have FKs: enforce in validate_kb.py and with a deferred constraint trigger.
 3. seed_neon.py: reads NEON_DATABASE_URL; loads into a Neon branch if tooling is available, otherwise a staging schema in one transaction; idempotent INSERT ... ON CONFLICT DO UPDATE; reconciles row counts and checksums (hash of sorted PKs) TSV vs DB; promote only after human confirmation. Stale rows are removed only by a separate prune step that lists them and requires --confirm-prune. Dry-run by default.

PHASE 5 — VALIDATION + REPORT
 validate_kb.py must exit 0, asserting:
  1  every source_id/FK resolves; rows' store_bucket equals their source's store_bucket
  2  no Git-tracked file contains store_bucket=private_reasoning_map, rights_class F, or private_extracted paths
  3  public_redistributable sources: class in A/B/C and commercial_ok=yes and ai_ingestion_ok=yes
  4  public_link_only: class D/E; essay_maps with display_to_user=true have a non-empty original_url on an allowlisted domain
  5  every enum/tag cell belongs to vocab.json (including beat.move allowed for its phase, beat.tension)
  6  beat_graph_json: valid JSON, 4–6 beats, pct sum 95–105, function <=12 words, no digits or proper nouns
  7  origin_country=unknown whenever origin_country_basis=unknown; context_tags/context_basis consistent; none_disclosed never combined
  8  playbooks: sample_size_total>=5; linked_public_example_ids all resolve to display_to_user=true rows (>=2); stats_json contains n
  9  edges: both endpoints resolve by type; only public nodes; weight>=0.5; rationale non-empty
  10 twin edges have disjoint subject_tags and matching arc_archetype or pivot_mechanism
  11 ao_insights: short_quote <=25 words; cycle_year and as_of_date present
  12 craft_rules: Strunk rows have source_id SRC_PD_STRUNK1918 only; section_ref matches ^Chapter (II|III), Rule N$ with N in 1–7 for II and 8–18 for III; no source_id for any Strunk & White 1959/1979/2000 edition; no row sourced from NC/ND/SA/OpenStax
  13 .gitignore blocks the required paths (verified with git check-ignore)
  14 the web n-gram guard log shows PASS for every Store B row; the local leak_scan_local.py log shows PASS for every playbook
  15 every labeled row has provenance columns filled
  16 TSV hygiene: header exact, column counts, UTF-8, no tabs/newlines in cells
 Also run a URL re-check (HTTP 200, allowlisted domain) and report failures.

 reports/coverage_audit.md: row counts by store_bucket, school_bucket, subject_tags, context_tags, arc_archetype; dropped-essay rates; agreement rates; low-reliability fields; blocked/unclear URLs; pending_review items; skipped books; license flags; all human-follow-up items. State plainly that recall depends on tag quality, and that no legal guarantee is made.
 reports/retrieval_examples.md: run the three parameterized queries (see the retrieval spec given by the founder) against the seeded data for the starter profile subjects={debate_mun,engineering}, contexts={low_income,non_native_english}, and show results, including the fallback when Q1 is empty.

DEFINITION OF DONE
validate_kb.py exits 0; seed dry-run reconciles; three retrieval queries return non-empty results on the starter profile (or the report explains the gap); no private text appears in any tracked file (leak scan log attached); run_log.tsv complete; all gates passed.

BEGIN WITH PHASE 0 NOW. Show validation output at the end of each phase.
```

---

**DOCUMENT 2 — RETRIEVAL SPEC (give to the agent alongside Document 1, and keep for your chatbot)**

Parameters: `$1` = subjects `text[]`, `$2` = contexts `text[]`, `$3` = essay_ids returned by Q1 `text[]`, `$4` = minimum `cycle_year` `int`. This is tag-based retrieval, so recall depends on tag quality.

```sql
CREATE OR REPLACE FUNCTION overlap_n(a text[], b text[]) RETURNS int
LANGUAGE sql IMMUTABLE AS
$$ SELECT count(*)::int FROM unnest(a) x WHERE x = ANY(b) $$;

-- Q1: 2 clickable essays + 1 cross-domain structural twin
WITH primary_matches AS (
  SELECT essay_id, school_admitted, original_url, arc_archetype,
         pivot_mechanism, subject_tags, beat_graph_json,
         2*overlap_n(subject_tags,$1) + overlap_n(context_tags,$2) AS score
  FROM essay_maps
  WHERE display_to_user AND store_bucket='public_link_only'
    AND original_url <> '' AND subject_tags && $1
  ORDER BY score DESC, essay_id
  LIMIT 2
),
twin AS (
  SELECT m.essay_id, m.school_admitted, m.original_url, m.arc_archetype,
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
SELECT essay_id, school_admitted, original_url, arc_archetype, beat_graph_json
FROM essay_maps
WHERE display_to_user AND store_bucket='public_link_only' AND original_url <> ''
  AND context_tags && $2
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

If Q3 returns fewer than 3 rules, the app backfills with `SELECT ... FROM craft_rules WHERE priority=1 AND review_status IN (...) ORDER BY rule_id LIMIT 3`.

---

**DOCUMENT 3 — CRAFT RULES v2.1 (`data/essays/craft_rules.tsv`)**

**Instructions for the agent (put this note above the TSV when handing it over):**

-   Save the block below as `data/essays/craft_rules.tsv`. It has 15 columns and 19 data rows.
-   **Check the columns first.** If any line does not have exactly 14 tab characters (the paste may have converted tabs to spaces), STOP and ask. Do not reconstruct the rows.
-   Every row starts as `pending_verification`. Phase 1b verifies the Strunk rows against Gutenberg #37134 and sets `verified_against_source`, or `needs_fix`.
-   Bad/good examples are Erudite-authored illustrations, not quotations from Strunk.
-   Rows with `evidence_basis=erudite_heuristic` are Erudite opinion. They are not research findings, and the founder approves them (`founder_approved`).
-   The UC PIQ row must be checked against current official UC guidance before use.
-   Strunk Rule 17 (tense in summaries) is omitted on purpose.
-   Confirm the place name "Elephant Road" with the founder.

```tsv
rule_id	source_id	source_book	section_ref	store_bucket	category	rule_name	rule_principle	bad_example	good_example	diagnostic_question	priority	evidence_basis	review_status	version
craft.strunk1918.participial_subject	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter II, Rule 7	public_redistributable	grammar_clarity	Make an opening participial phrase fit the subject	A phrase that opens a sentence must describe the grammatical subject that follows it, or the sentence says something you did not mean.	Covered in chalk dust, the proof finally made sense to me at the blackboard.	Covered in chalk dust at the blackboard, I finally saw why the proof worked.	Does the first phrase of each long sentence describe the noun that comes right after the comma?	2	pd_text	pending_verification	2.1
craft.strunk1918.paragraph_unit	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 8	public_redistributable	structure	Make the paragraph the unit of composition	Each paragraph should advance one distinct beat or topic; break walls of text cleanly when the thought pivots.	(One 280-word paragraph mixing childhood memory, O-Level grades, club leadership, and career goals.)	Paragraph 1: the broken generator. Paragraph 2: tracing the circuit. Paragraph 3: what troubleshooting taught me about uncertainty.	Can you give each paragraph in your draft a 3-word beat title? If a paragraph needs two titles, split it.	1	pd_text	pending_verification	2.1
craft.strunk1918.topic_sentence	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 9	public_redistributable	structure	Begin each paragraph with a topic sentence	Open each paragraph with a sentence that tells the reader what the paragraph is for, and end it in line with that opening. In a narrative essay the anchor can be an image or time marker rather than a stated thesis.	(Paragraph opens with an unrelated tangent before mentioning the debate round halfway through.)	Our quarterfinal collapse began not at the podium, but in the ten silent minutes of prep beforehand.	If a reader reads only the first sentence of every paragraph, can they follow your essay's arc?	2	pd_text	pending_verification	2.1
craft.strunk1918.active_voice	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 10	public_redistributable	voice	Use the active voice	The active voice is more direct and vigorous than the passive voice; make the actor perform the verb.	A new debate club was founded by me when it was realized that students lacked confidence.	I founded our school's debate club after watching three classmates freeze during morning assembly.	Scan for "was/were + verb": where are you hiding your own agency behind passive phrasing?	1	pd_text	pending_verification	2.1
craft.strunk1918.positive_form	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 11	public_redistributable	voice	Put statements in positive form	Make definite assertions; avoid tame, colorless, hesitating, non-committal language built around "not".	I did not think the physics lab was very useful, and I was not confident in my results.	The broken oscilloscope turned our physics lab into guesswork, and my first three readings contradicted the textbook.	Where are you saying what something was NOT instead of stating directly what it WAS?	2	pd_text	pending_verification	2.1
craft.strunk1918.specific_concrete	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 12	public_redistributable	specificity	Use definite, specific, concrete language	Prefer the specific to the general, the definite to the vague, and the concrete to the abstract.	I worked hard in a difficult community project that helped many underprivileged students learn math.	Every Friday at 6 a.m., nine of my younger cousins crowded onto a plastic mat behind our garage while I chalked fractions on the wall.	Where can you swap an abstract noun ("passion", "hard work", "impact") for one physical detail the reader can see or hear?	1	pd_text	pending_verification	2.1
craft.strunk1918.omit_needless_words	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 13	public_redistributable	grammar_clarity	Omit needless words	Vigorous writing is concise; a sentence should contain no unnecessary words and a paragraph no unnecessary sentences.	Due to the fact that I have always had a deep passion for the field of computer science, I decided to start coding.	I started coding at fourteen to fix my father's inventory spreadsheet.	Which filler phrases ("due to the fact that", "always had a passion for", "it is important to note") can you cut right now?	1	pd_text	pending_verification	2.1
craft.strunk1918.avoid_loose_chains	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 14	public_redistributable	grammar_clarity	Avoid a succession of loose sentences	Do not string together endless "and / so / but" clauses; vary sentence structure to control pace and emphasis.	I joined the robotics club, and we had no parts, so I went to the market, and I bought cheap sensors, and they failed.	When our club ran out of funding, I rode a bus to the Elephant Road electronics market for discount sensors, and every one failed on the first run.	Where do three or more sentences in a row have the same "I did X, and then Y" rhythm?	2	pd_text	pending_verification	2.1
craft.strunk1918.parallel_form	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 15	public_redistributable	grammar_clarity	Express coordinate ideas in similar form	Parallel grammatical structure makes complex ideas easy to read and gives prose a clean rhythm.	I enjoy writing Python scripts, to play the tabla, and arguing about history.	I write Python scripts, practice the tabla, and argue about history.	Where do your lists or comparisons break grammatical symmetry?	2	pd_text	pending_verification	2.1
craft.strunk1918.keep_related_together	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 16	public_redistributable	grammar_clarity	Keep related words together	Place modifiers next to the words they actually limit or describe, so the sentence never misleads the reader.	I nearly spent every night that winter debugging the compiler.	I spent nearly every night that winter debugging the compiler.	Check words like only, almost, and nearly: does each sit directly before the word it limits?	2	pd_text	pending_verification	2.1
craft.strunk1918.emphatic_end	SRC_PD_STRUNK1918	The Elements of Style (William Strunk Jr., 1918 ed.)	Chapter III, Rule 18	public_redistributable	structure	Place emphatic words at the end	The end of a sentence or paragraph carries the strongest weight; put your sharpest insight last, not buried in the middle.	I realized I loved untangling messy logistics more than winning medals, while sorting flood relief boxes at midnight.	Sorting flood relief boxes at midnight, I realized I cared less about winning medals than untangling messy logistics.	Does the final clause of your opening and closing paragraphs land on your strongest image, or trail off?	1	pd_text	pending_verification	2.1
craft.erudite.plain_authentic_diction	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 1	public_redistributable	voice	Write in plain, natural English and cut thesaurus inflation	Ornate, artificially formal prose sounds rehearsed and hides your actual voice; precision beats big vocabulary.	As the incandescent orb of dawn illuminated the labyrinthine corridors of my nascent intellect, I embarked upon an odyssey of erudition.	At 5 a.m., I opened the chemistry past paper on our dining table before load-shedding cut the fan.	If you read this paragraph aloud to a close friend, which words would sound fake?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.earned_scale	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 2	public_redistributable	reflection	Do not overclaim life transformation	Grand claims ("this moment permanently transformed my soul") break trust; keep the takeaway proportional to the scene you actually described.	Losing that regional debate taught me everything about humanity and changed my entire destiny forever.	Losing the quarterfinal forced me to stop rehearsing rebuttals and actually listen to what my opponent was conceding.	Where are you claiming a bigger life lesson than the scene in your essay has earned?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.cut_throat_clearing	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 3	public_redistributable	opening	Test whether your essay really starts one paragraph later	First drafts often spend the opening on generic claims; check whether deleting the first paragraph improves the essay. Use details from your own life, not borrowed ones.	Since the dawn of civilization, humans have been fascinated by numbers. Growing up in Bangladesh, I also developed a keen interest in math.	My grandfather kept his shop ledger in four colors of ballpoint pen, and at age nine I tried to audit him.	What happens if you delete your entire first paragraph and open directly on your first concrete scene?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.single_moment_zoom	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 4	public_redistributable	structure	Zoom into ten minutes, not four years	In a personal statement, one small scene usually shows how your mind works better than a multi-year summary; resume-style recaps belong in the activities section. Short activity or PIQ prompts may call for a summary.	For four years I was captain of the robotics team, where we won five trophies and learned teamwork.	Twenty minutes before judging, our chassis cracked in half, and I had to choose between rebuilding or simplifying the code.	Are you recapping your resume, or putting the reader inside one concrete moment of decision?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.reflection_space	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 5	public_redistributable	reflection	Give reflection real space, not just plot	Readers learn most from how your thinking changed, so give the shift in your mental model real room. Roughly a third to a half of the essay is a working heuristic, not a measured rule.	(550 words recounting every round of an Olympiad, followed by 2 rushed sentences saying "I learned perseverance.")	(300 words on one stuck proof + 250 words unpacking how abandoning speed-drills changed how I ask questions across subjects.)	What did you believe BEFORE this moment that you no longer believe AFTER it?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.avoid_savior_framing	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 6	public_redistributable	trap	Avoid the charity or savior cliche	Casting others as people you rescued, or as proof of your gratitude, turns them into props; show them as people who taught or challenged you.	Visiting the neighborhood workshop opened my eyes to how lucky I am and made me grateful for my education.	Working beside our local electrician showed me he diagnosed transformer faults faster by ear than I could with a multimeter.	Does your draft treat another person as a prop for your own growth, or as someone who genuinely challenged your thinking?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.lived_context_texture	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 7	public_redistributable	specificity	Show local context through scene, not encyclopedia exposition	Drop lived detail directly into the scene and add a short clause of explanation only where a US reader would be lost (for example a term like HSC or IPS). Use only details from your real life.	Bangladesh is a densely populated developing nation in South Asia where power outages and resource limits are common challenges.	When the IPS, our battery backup, beeped dead mid-compile, I carried my laptop to the rooftop stairwell for the last daylight and a neighbor's Wi-Fi.	Where are you explaining your country like a textbook instead of letting the reader step into your actual room or street?	1	erudite_heuristic	pending_verification	2.1
craft.erudite.uc_piq_directness	SRC_ERUDITE_ORIG	Erudite Narrative Craft	Core 8	public_redistributable	structure	Match register to prompt type (UC PIQ vs. personal statement)	UC Personal Insight Questions are short and prompt-specific: answer the question plainly and early, then support it with specifics, rather than building suspense through extended metaphor. Verify against current official UC guidance.	(350-word abstract metaphor comparing a monsoon storm to leadership growth for a UC PIQ.)	Direct opening naming the concrete organizational bottleneck, two specific changes implemented, the measurable result, and what you would refine next.	If this is a UC PIQ or short state-school prompt, can the reader identify your concrete answer in the first two sentences?	2	erudite_heuristic	pending_verification	2.1
```

---

**Before you run it**

1. **Manifest.** Fill the new columns: `sha256`, `book_type`, `drm_free`, and `llm_processing_ok`. `llm_processing_ok=yes` is your explicit decision that you've checked the EPUB license and the provider's data-retention terms. If you leave it blank, the agent will skip the book.
2. **Rename.** The IDs `craft.erudite.bd_lived_texture` and `craft.erudite.reflection_budget` became `lived_context_texture` and `reflection_space`. Nothing else references the old IDs yet.
3. **Your call after Phase 2.** If most of your books turn out to be literary anthologies rather than admissions-essay collections, the agent will stop. The Essay Map fields (`school_admitted`, `prompt_type`) don't fit those books, so you'd need a variant schema.

### 🧑‍💻 User

thoughts on this : Critique of Sonnet's v3 Essay Prompt (SonnetEssayV1.txt)
Verdict: Adopt It — It Is Materially Better Than My v2
Sonnet's revision is a real upgrade in legal hygiene, SQL correctness, and data quality. Use Sonnet's Documents 1–3 as your base, then apply five small fixes and three boilerplate trims below so DeepSeek V4.1 Max executes cleanly instead of getting bogged down.

1. Where Sonnet Beat My Draft (Keep All 5)
1. Strict Public/Private Boundary: Keeping Store C (private_maps.tsv, private_sources.tsv, playbook_lineage.tsv) completely out of Git and Neon—with CHECK (store_bucket <> 'private_reasoning_map') on every Neon table, sample_size_total >= 5, and <= 50% single-book dominance per playbook—is much safer than my display_to_user=false rows inside tracked files.
1. Real Postgres SQL & Composite FKs: Sonnet caught my pseudocode -> arrows, replaced them with valid SQL CHECK expressions, added a composite FK (source_id, store_bucket) so rows can never drift from their source's rights bucket, added a read-only erudite_runtime_ro role, and wrote parameterized retrieval queries (Q1, Q1b, Q2, Q3) with overlap_n().
1. Craft Rules Catches (Huge Win):
   Bullet Caught that "Covered in chalk dust, the proof..." is Rule 7 (dangling participle), not Rule 16 (misplaced modifier), and supplied a real Rule 16 example (nearly spent vs. spent nearly).
   Bullet Caught that my Rule 12 good example (teaching rickshaw-pullers' children) quietly contradicted our own anti-savior rule.
   Bullet Caught that csv.QUOTE_NONE is mandatory because cells contain literal double quotes.
   Bullet Added evidence_basis (pd_text vs. erudite_heuristic) and review_status so Strunk rules aren't conflated with Erudite opinions.
1. Honest Modeling & Reliability Checks: Replacing fake-precision reflection_ratio_pct with reflection_level (low|medium|high), enforcing origin_country_basis / context_basis, requiring cycle_year on ao_insights, and running a 20% double-labeling agreement check (<70% excluded) are all strong data-engineering upgrades.
1. CLI Safety (H3, H5, H7): Failing loudly if the API rejects reasoning_effort, enforcing config/domains.yaml in code, and making seed_neon.py dry-run by default with staging promotion.
1. Five Real Bugs / Oversights in Sonnet's v3 to Fix Before Running
   Bug 1 — Q1 SQL & original_url CHECK Lock Out Future Consented Bangladeshi Essays
   Bullet Where: Document 1 Phase 4 (CHECK (NOT display_to_user OR original_url <> '')) and Document 2 Q1 (WHERE display_to_user AND store_bucket='public_link_only').
   Bullet Why it breaks: The moment you add your first consented Bangladeshi admitted essay (rights_class=C, store_bucket='public_redistributable', hosted on Erudite with no external .edu URL), both the DB CHECK and Q1 silently block it.
   Bullet Fix:
   Bullet Change the DB CHECK to: CHECK (store_bucket <> 'public_link_only' OR original_url <> '').
   Bullet Change Q1 and Q1b to filter on WHERE display_to_user = TRUE (remove AND store_bucket='public_link_only' AND original_url <> '').
   Bug 2 — beat.function "No Capitalized Proper Nouns" Will False-Fail Sentence Case
   Bullet Where: Phase 5 Check #6 (function <= 12 words, no digits or proper nouns).
   Bullet Why it breaks: Any naive proper-noun regex (\b[A-Z][a-z]+\b) rejects the capitalized first word of a sentence-case phrase like "Drop reader into sensory mistake".
   Bullet Fix: Require beat.function to be all lowercase (function == function.lower(), zero digits, <= 12 words). Simple, deterministic, zero false positives.
   Bug 3 — beat.pct Contradicts Dropping reflection_ratio_pct
   Bullet Where: Section 6 drops reflection_ratio_pct because "an LLM cannot measure percentages reliably", yet keeps pct (summing to 95–105) inside every beat of beat_graph_json.
   Bullet Fix: Either drop pct from beats (and use span: brief|medium|extended), or explicitly label pct as a rough visual proportion only—never used for playbook statistics.
   Bug 4 — Missing Log Path in Check #14 & Empty Q3 Erudite Rules at Phase 5
   Bullet Where: Check #14 asserts "the web n-gram guard log shows PASS for every Store B row", but Section 2's directory layout never names that file (only run_log.tsv).
   Bullet Where: Q3 filters c.review_status IN ('verified_against_source','founder_approved'). Because all 8 erudite_heuristic rows start as pending_verification, Phase 5's retrieval_examples.md will return 0 Erudite craft rules unless you sign them off at Gate G0 or G1.
   Bullet Fix: Store web n-gram verdicts directly in run_log.tsv (phase=ngram_web), and have Gate G0 explicitly ask you to approve the 8 erudite_heuristic rows in craft_rules.tsv right away.
   Bug 5 — Dhaka Place Name Confirmation (Patuatuli vs. Elephant Road)
   Bullet Sonnet asked you to confirm changing Patuatuli to Elephant Road in Rule 14.
   Bullet Keep Patuatuli (or Nawabpur / Stadium Market). In Dhaka, Patuatuli (Old Dhaka) is specifically where robotics/engineering students buy cheap raw electronics components (sensors, voltage regulators, soldering parts), whereas Elephant Road (Multiplan) is mostly laptops/PC peripherals. Patuatuli was more accurate for that robotics example.
1. Three Pieces of Boilerplate to Trim (So DeepSeek CLI Doesn't Stall)
   Sonnet's v3 asks one CLI build to create 8 scripts + codegen + Wayback API lookups + a Postgres deferred constraint trigger + pre-commit hooks before mapping essays. On DeepSeek V4.1 Flash, heavy infra scaffolding increases the chance of looping on plumbing instead of finishing the data. Trim these three without losing any safety:
1. Delete gen_from_vocab.py codegen: Just have validate_kb.py read config/vocab.json directly at runtime in Python. Keep db/schema.sql clean and hand-written (you aren't changing enums every week).
1. Drop archive_url (Internet Archive availability API) from Phase 1: Wayback's API rate-limits aggressively and hangs automated fetches. original_url + retrieved_at + http_status + content_sha256 is plenty for v1.
1. Drop the Postgres deferred constraint trigger for polymorphic map_edges: validate_kb.py already verifies 100% of edge endpoints before seed_neon.py runs. Writing and debugging deferred PL/pgSQL triggers on Neon is pure v1 overhead.
1. Drop-In Patch Block (Append to Sonnet's Prompt Before Pasting)
   You don't need to rewrite Sonnet's 400-line prompt. Just paste Sonnet's Document 1 + Document 2 and append this short override block at the bottom:

### 🤖 Assistant — claude-sonnet-5-5-high

**Review of the critique**

Most of it holds up. Four of the five bugs are real, the fifth is a local-knowledge question, and the three trims are fine with small caveats. The "Drop-In Patch Block" at the end is empty in what you pasted, so I can't review it.

I'd also apply these edits in place rather than append an override block. When the body says one thing and a later block says another, a model has to guess which wins, and validator checks #4 and #6 would still contradict the override. A consolidated v3.1 is safer.

**The five bugs**

| #                                                     | Verdict        | Notes                                                                                                                                                                      |
| ----------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. `original_url` CHECK and Q1 block consented essays | **Correct.**   | The CHECK I wrote would reject a Class C essay hosted on your own site. Fix below.                                                                                         |
| 2. Proper-noun regex false-fails sentence case        | **Correct.**   | Requiring all-lowercase with no digits is deterministic and simple. It can't catch a lowercased proper noun, so the 8-gram guard still has to do that job.                 |
| 3. `pct` contradicts dropping `reflection_ratio_pct`  | **Correct.**   | I'd drop `pct` rather than relabel it as rough. The 95–105 sum check will also fail often on LLM output, which triggers repair loops and drops, and drops bias the corpus. |
| 4. Missing log path, and Q3 returns no Erudite rules  | **Correct.**   | The agent must never set `founder_approved` itself. You approve the 8 heuristic rows at G0 by editing `review_status` yourself.                                            |
| 5. Patuatuli vs. Elephant Road                        | **Your call.** | I changed it on a guess and flagged it for you. I can't verify either market, so your local knowledge outranks mine. Revert to Patuatuli if you're confident.              |

**Exact edits**

**Bug 1.** Replace the DB CHECK, Q1, Q1b, and validator check #4:

```sql
CHECK (store_bucket <> 'public_link_only' OR original_url <> '')
```

```sql
-- Q1:  WHERE display_to_user AND subject_tags && $1
-- Q1b: WHERE display_to_user AND context_tags && $2
-- (private rows can't exist in Neon, so no bucket filter is needed)
```

-   Add `store_bucket` to the Q1 SELECT, because the app must handle `original_url = ''` for hosted rows.
-   Validator #4 becomes: every `public_link_only` row has a non-empty `original_url` on an allowlisted domain.
-   Don't build consented-essay hosting yet. When you do, add a `consent_ref` column.

**Bug 2.** Validator #6: `function == function.lower()`, no digits, 12 words or fewer.

**Bug 3.** Beats become `{"idx","phase","span","move","tension","function"}` with `span` in `brief|medium|extended`. Add `span` to `vocab.json` and delete the pct-sum check.

**Bug 4.**

-   Web n-gram verdicts go to `run_log.tsv` with `phase=ngram_web`, `item=essay_id`, `status=PASS|FAIL`. Validator #14 reads that.
-   G0 now ends with: "Present the 8 `erudite_heuristic` rows for the founder to approve. The agent may not change `review_status` to `founder_approved`."

**Bug 5.** In rule `craft.strunk1918.avoid_loose_chains`, the good example becomes: "When our club ran out of funding, I rode a bus to Patuatuli for discount sensors, and every one failed on the first run."

**The three trims**

1. **Drop `gen_from_vocab.py`: agree, with one caveat.** Hand-written DDL enums can drift from `vocab.json`. Have the DB enforce only the rights-critical constraints (bucket, class, commercial/AI flags, original_url, weight), and have the validator enforce tag vocabularies from `vocab.json` at runtime. That leaves one source of truth for tags and no duplicate.
2. **Drop `archive_url` and the Wayback step: agree.** Remove the column too, since an always-empty column invites confusion. The URL re-check in Phase 5 covers link rot for v1.
3. **Drop the deferred edge trigger: agree.** Seeding is admin-only and the runtime role is read-only, so a pre-seed validator is enough. Add one sentence saying so, so a later maintainer doesn't assume the DB enforces edge integrity.

The claim that DeepSeek will stall on scaffolding is plausible, but I can't verify it. The stronger fix is to run one phase per session and resume from `state/progress.json`. Add this line to the prompt: **"Do only the current phase, then stop and report. Do not start the next phase until told."**

**Still open, and not covered by the critique**

-   **`llm_processing_ok` per book.** Whether book text may go to a hosted API is your decision, based on the EPUB license and the provider's retention terms.
-   **Unverified leads.** The Gutenberg #37134 ID, the CSU Pueblo authors and license, and the OpenStax terms are still unconfirmed until the agent checks them live.

I can paste a consolidated v3.1 with all of the above applied, plus the revised craft-rules TSV with Patuatuli restored. Tell me whether to revert Patuatuli.

### 🧑‍💻 User

Yes give me final version of all

### 🤖 Assistant — claude-sonnet-5-5-high

**Final consolidated package (v3.1)**

I applied every accepted fix from the critique inside the documents instead of in an override block, so nothing contradicts anything else. I haven't browsed or run anything, so the Gutenberg ID, CSU Pueblo authors and license, OpenStax terms, and both Dhaka market names are still unverified. The prompt tells the agent to treat them as leads.

**What changed from v3**

| Change                                                                                                                                                  | Where                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| Consented/hosted essays are no longer blocked: the `original_url` CHECK applies only to `public_link_only`, and Q1/Q1b filter on `display_to_user` only | Doc 1 §7 Phase 4 and Phase 5 #4, Doc 2 |
| `beat.function` must be all lowercase, with no digits and at most 12 words                                                                              | Doc 1 §6, Phase 5 #6                   |
| `pct` is replaced by `span` (`brief\|medium\|extended`), and the pct-sum check is deleted                                                               | Doc 1 §4, §6, Phase 5 #6               |
| N-gram verdicts go to `run_log.tsv`. Private-item verdicts go to a gitignored private log, so private IDs never reach Git                               | Doc 1 §2, §6, Phase 5 #14              |
| G0 now requires you to approve the 8 `erudite_heuristic` rows, and the agent may never set `founder_approved`                                           | Doc 1 H11, Phase 0                     |
| Patuatuli is restored in the avoid-loose-chains example, following your local-knowledge note                                                            | Doc 3                                  |
| Dropped `gen_from_vocab.py`, the `archive_url` column and Wayback step, and the deferred edge trigger                                                   | Doc 1                                  |
| The DB enforces only rights-critical constraints. The validator reads `vocab.json` at runtime for tag vocabularies                                      | Doc 1 §7 Phase 4                       |
| New control line: do only the current phase, then stop and report                                                                                       | Doc 1 header and end                   |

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

-   Save the block as `data/essays/craft_rules.tsv`. It has 15 columns (14 tab characters per line) and 19 data rows.
-   **If any line has a different number of tabs** (a paste can turn tabs into spaces), STOP and ask. Do not reconstruct rows.
-   Every row starts as `pending_verification`. Phase 1b checks the 11 Strunk rows against Gutenberg #37134 and sets `verified_against_source` or `needs_fix`.
-   The 8 `erudite_heuristic` rows are Erudite opinion, not research findings. You approve them at G0 by editing `review_status` to `founder_approved`. The agent must not.
-   Bad and good examples are Erudite-authored illustrations, not quotations from Strunk.
-   Strunk Rule 17 (tense in summaries) is omitted on purpose.
-   The UC PIQ row must be checked against current official UC guidance before use.
-   Changes from v2.1: Patuatuli is restored in the avoid-loose-chains example, and the version is 2.2.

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
