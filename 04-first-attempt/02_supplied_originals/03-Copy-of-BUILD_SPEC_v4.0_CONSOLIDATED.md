# ERUDITE ESSAYS — BUILD SPEC v4.0 (CONSOLIDATED)

`date=2026-12-01` · `supersedes=Any improvements… v3.1 (all 1,679 lines) · v3.2 · Final_Reconciled_Build_Spec v3.3 · PAT-01…04 · CONSOLIDATED_ISSUE_REGISTER · SONNET_ADJUDICATION_APPLIED`
`status=this is the only spec to build from. Everything earlier is history.`
`basis=v3.1 DDL + retrieval SQL executed on PostgreSQL 16 · 8 owned EPUBs segmented and measured · 120-row rights registry built from live fetches`

This file exists because the decisions were spread across nine documents and four of them now contradict
the final answers. Read this. Ignore the rest.

---

## 0. What changed since v3.1, in one table

| area | v3.1 said | final answer | why |
|---|---|---|---|
| twin join | `e.from_id = primary` | direction-agnostic + canonical edge | proven: twin silently dropped |
| Q1b fallback | `context_tags && $2` | ranked `match_tier` fallback, no `topic_tags` | proven: returns 0 rows |
| `content_ref` | implied for hosted rows | **not in v1**; `CHECK (NOT display_to_user OR original_url <> '')` | no hosting exists |
| Q3 | UNION with shared weight | split Q3a/Q3b, `GROUP BY`, `supporting_essays` | duplicate rows per target |
| spine split | one spine = one essay | per-book boundary segmentation first | loses 100 of 124 essays in 2 books |
| dedupe | exact sha256 | exact + shingle Jaccard **0.50** | 0.60 misses 3/53 |
| word band | 200–1,600 | **150–2,000** | keeps 313 of 321 vs 302 |
| playbook gate | n≥5, book≤50% | n≥6, works≥3, lineages≥2, work≤60%, 2nd lineage≥25% | 50% unsatisfiable at 6 works |
| `essay_form` | absent | 7 values + `thesis_and_supports` | 15% of corpus is not narrative |
| commentary | one summary column | private-only, controlled arrays, per-commenter tier | rights leak + lost signal |
| book count | "15 books" | **6 works**, 316 essays ≥150w | measured |
| starter profile | must return results | subject-match + context-boost | n=2 on strict AND |

---

## 1. Corpus facts (measured — quote these, not older numbers)

```
files                 8
distinct works        6   (Ivy 3rd≡4th by exact hash; Accepted 2nd≈3rd at Jaccard 0.50)
canonical essays      316 at >=150w   (324 at >=120w, 293 at >=250w)
length                median 523w · p05 185 · p95 891 · max 1,770
in 150-2000 band      313
have commentary       284
state admitted school 177
print a prompt        56
have all three        0
work sizes            96 / 63 / 54 / 54 / 52 / 5
```

`work_id` maps many files to one work. `lineage_id` groups the three Tanabe volumes as one authorial
lineage. Dominance and `n` are computed on `work_id`; source-independence on `lineage_id`.

---

## 2. Rights architecture (unchanged from v3.1 — this part was correct)

```
A = public domain          -> public_redistributable  (requires commercial_ok=yes AND ai_ingestion_ok=yes)
B = CC0 / CC BY 4.0        -> public_redistributable  (same requirement)
C = Erudite-original/consent -> public_redistributable (same requirement)
D = official page, link-only -> public_link_only
E = media / NC-ND-SA OER     -> public_link_only
F = owned book, or unresolved -> private_reasoning_map, or exclude
```

Three buckets: `public_redistributable`, `public_link_only`, `private_reasoning_map`.
Private maps never enter Git and never enter Neon. Only aggregate playbooks surface.

**Verified working** (attempted violations, all blocked): composite FK `(source_id, store_bucket)`,
redistributable invariant, `sample_size_total >= 6`, `weight BETWEEN 0.5 AND 1.0`, private-bucket
exclusion, `origin_country_basis` anti-inference. Do not weaken these.

---

## 3. Schema — final column set

### `sources` (20 columns; cols 1–19 match `resource_bank/sources.tsv` exactly)
```
source_id authority_tier rights_class exact_license commercial_ok ai_ingestion_ok
store_bucket publisher title author original_url pub_date retrieved_at http_status
content_sha256 robots_ok attribution_text verification_level notes quality_tier
```
`quality_tier`: `A_primary | B_strong | C_useful | D_lead_only | X_reject`.
`X_reject` rows are **never** emitted into `data/sources.tsv`.

### `essay_maps`
```
essay_id source_id store_bucket display_to_user original_url
applicant_type school_admitted school_admitted_basis school_bucket

essay_form                      <- new, required
prompt_type prompt_family prompt_basis

origin_country origin_country_basis context_tags context_basis
subject_tags technique_tags motif_object

arc_archetype opening_move pivot_mechanism closing_move reflection_level beat_graph_json
signals_demonstrated cliche_note

commentary_present commentator_tier commentary_praise commentary_critique   <- private table only

bibliographic_ref content_sha256 labeler_model prompt_version labeled_at confidence human_reviewed
```

**`essay_form` (7 values):**
`narrative_scene | thematic_montage | argument_thesis | portrait_of_other | object_or_place_lens | identity_statement | other`

**`arc_archetype`** — add `thesis_and_supports` to the existing 8.

**`pivot_mechanism`** — add `none_applicable`. Use the sentinel; **never NULL** (NULL breaks enum
validation and `&&` array semantics).

**Do NOT add:** `grain`, `length_band`, `pivot_basis`, `visual_nontext`, `content_ref`, `consent_ref`,
parallel `context_basis` arrays, `topic_tags`. Each was proposed and rejected.

**Commentary columns exist only in `private_extracted/private_maps.tsv`.** Row-level commentary is the
books' editorial content. It reaches public output only as aggregate counts inside playbooks
(*"critics most often flag X, n=…"*). `commentator_tier` is assigned **per commenter, never per book**
(Harvard's 123 comments come from 21 people with different roles).

---

## 4. Retrieval SQL (replaces Document 2 entirely)

`$1`=subjects `text[]` · `$2`=contexts `text[]` · `$3`=essay_ids from Q1 · `$4`=min `cycle_year`

```sql
CREATE OR REPLACE FUNCTION overlap_n(a text[], b text[]) RETURNS int
LANGUAGE sql IMMUTABLE AS
$$ SELECT count(*)::int FROM unnest(a) x WHERE x = ANY(b) $$;
```

### Q1 — 2 matches + 1 cross-domain twin

Direction-agnostic join is a **defence-in-depth**, not the primary fix. Edges must also be canonicalised:
one row per symmetric pair, byte-wise `from_id < to_id`.

```sql
WITH primary_matches AS (
  SELECT essay_id, store_bucket, school_admitted, original_url, essay_form,
         arc_archetype, pivot_mechanism, subject_tags, beat_graph_json,
         2*overlap_n(subject_tags,$1) + overlap_n(context_tags,$2) AS score
  FROM essay_maps
  WHERE display_to_user AND subject_tags && $1
  ORDER BY score DESC, essay_id
  LIMIT 2
),
twin AS (
  SELECT m.essay_id, m.store_bucket, m.school_admitted, m.original_url, m.essay_form,
         m.arc_archetype, m.pivot_mechanism, m.subject_tags, m.beat_graph_json, 0 AS score
  FROM primary_matches p
  JOIN map_edges e
    ON e.relation='structural_twin_of' AND e.from_type='essay_map' AND e.to_type='essay_map'
   AND (e.from_id = p.essay_id OR e.to_id = p.essay_id)
  JOIN essay_maps m
    ON m.essay_id = CASE WHEN e.from_id = p.essay_id THEN e.to_id ELSE e.from_id END
  WHERE m.display_to_user
    AND NOT (m.subject_tags && $1)
    AND m.essay_id NOT IN (SELECT essay_id FROM primary_matches)
  ORDER BY e.weight DESC, m.essay_id
  LIMIT 1
)
SELECT 'primary' AS role, * FROM primary_matches
UNION ALL
SELECT 'twin' AS role, * FROM twin;
```

### Q1b — honest ranked fallback

Never returns zero. `match_tier` tells the app the picks are generic, so the UI can say so.

```sql
SELECT essay_id, store_bucket, school_admitted, original_url, essay_form,
       arc_archetype, beat_graph_json, 'fallback_unmatched' AS match_tier
FROM essay_maps
WHERE display_to_user
ORDER BY overlap_n(context_tags,$2) DESC, overlap_n(subject_tags,$1) DESC, essay_id
LIMIT 2;
```

### Q2 — playbooks

No `sample_size_total` filter. The emission gate (§6) enforces it; a second filter silently disagrees.

```sql
SELECT playbook_id, title, sample_size_total, stats_json,
       core_pattern_summary, recommended_beat_skeleton_json,
       top_cliches_to_cut, advisor_note_regional
FROM pattern_playbooks
WHERE target_subjects && $1
ORDER BY 2*overlap_n(target_subjects,$1) + overlap_n(target_contexts,$2) DESC,
         sample_size_total DESC, playbook_id
LIMIT 2;
```

### Q3a — craft rules (deduplicated)

`e.from_id = ANY($3)` matches a rule once per supporting essay. Without `GROUP BY` a rule supported by
3 essays consumes all 3 rows of `LIMIT 3`.

```sql
SELECT c.rule_id, c.rule_name, c.rule_principle, c.diagnostic_question,
       count(*)::int AS supporting_essays, max(e.weight) AS max_weight
FROM map_edges e JOIN craft_rules c ON c.rule_id = e.to_id
WHERE e.relation='demonstrates_rule' AND e.to_type='craft_rule'
  AND e.from_id = ANY($3)
  AND c.review_status IN ('verified_against_source','founder_approved')
GROUP BY c.rule_id, c.rule_name, c.rule_principle, c.diagnostic_question
ORDER BY supporting_essays DESC, max_weight DESC, c.rule_id
LIMIT 3;
```

### Q3b — AO insights

```sql
SELECT a.insight_id, a.school, a.claim_summary, a.original_url,
       count(*)::int AS supporting_essays, max(e.weight) AS max_weight
FROM map_edges e JOIN ao_insights a ON a.insight_id = e.to_id
WHERE e.relation='validates_ao_insight' AND e.to_type='ao_insight'
  AND e.from_id = ANY($3)
  AND a.cycle_year >= $4 AND a.verification_level='primary_page_verified'
GROUP BY a.insight_id, a.school, a.claim_summary, a.original_url
ORDER BY supporting_essays DESC, max_weight DESC, a.insight_id
LIMIT 3;
```

### Q3c — backfill when Q3a yields <3

```sql
SELECT rule_id, rule_name, rule_principle, diagnostic_question
FROM craft_rules
WHERE priority=1 AND review_status IN ('verified_against_source','founder_approved')
ORDER BY rule_id LIMIT 3;
```

**Starter-profile DoD:** subject-match with context-boost, not strict AND on both axes. Strict AND
matches 2 essays corpus-wide.

---

## 5. EPUB extraction (replaces Phase 2 steps 1–3)

### 5.1 Split on each book's own boundary, THEN filter length

| family | start | end |
|---|---|---|
| `harvard100` | `^Name College: School$` | `COMMENT:` |
| `tanabe_quoted` | `^“Title”$` | `ANALYSIS` |
| `tanabe_accepted` | title → Name → City, ST → bio | `Why This Essay Succeeded` |
| `princeton` | applicant name in Part 3 | `where this student got in` |

A spine file is **not** an essay. Stanford and UC pack 5–8 essays per chapter file; a spine-level
1,600-word gate silently deletes 52 and 48 of them.

Then filter: **150 ≤ words ≤ 2,000**. Log drops by length band.
Skip visual/non-text cartoons; log `SKIP_NONTEXT` to `private_run_log.tsv`.

### 5.2 Dedupe in two passes

```python
# pass 1: exact sha256 of normalized words   -> catches Ivy 3rd/4th (53/53)
# pass 2: 10-gram shingle Jaccard >= 0.50    -> catches Accepted 2nd/3rd (53/53)
#         log [0.30, 0.50) to private_extracted/dedupe_borderline.tsv
```

Measured on the real files:

| threshold | caught | false positives |
|---|---|---|
| **0.50** | **53/53** | **0** |
| 0.55 | 52/53 | 0 |
| 0.60 | 50/53 | 0 |

0.60 misses Alyssa Hochman (0.516), Jonathan Bloom (0.567), Meena Anand (0.578). Do not use 0.60.

### 5.3 Count works, not files

Write `private_extracted/works.json` with `works=6, files=8, essays_unique=316`. Phase 3 reads `works`.
Never write "15 books" anywhere.

---

## 6. Playbook emission gate

Cluster by `essay_form` **first**, then `subject_tags` / `arc_archetype`. Do **not** cluster on
`school_bucket` or `prompt_type` — 0 of 316 essays have school + prompt + commentary together.

Emit only when **all** hold:

```
n_unique        >= 6
work_count      >= 3
lineage_count   >= 2
largest_work_share    <= 0.60
second_lineage_share  >= 0.25
linked display_to_user examples >= 2
```

**Why not a lineage cap.** A flat cap cannot separate the two cases it must separate:

```
bad cluster (v3.3's example)   83% one lineage, 2nd lineage = 17%  -> blocked by 25% floor
good cluster (challenges)      83% one lineage, 2nd lineage = 61%  -> passes
```

Both are 83%. The share floor distinguishes them; a cap does not.

Store in `stats_json`: `n`, `work_count`, `lineage_count`, `largest_work_share`, `lineage_shares` (dict),
and a caveat that these stats describe **published exemplars, not the admitted population**.

Measured feasibility: 7 clusters pass (academic 43, family 34, talent 27, ideas 19, career 18, books 9,
travel 7). If zero pass, report near-misses and STOP. Do not silently loosen.

---

## 7. Phases

**Phase 0 — preflight.** `.gitignore` first, verified with `git check-ignore`. `config/vocab.json`
(single source of truth). Env vars present (names only). Manifest with `work_id`, `lineage_id`, `sha256`,
`book_type`, `drm_free`, `llm_processing_ok`. Load `craft_rules.tsv`, assert 15 columns per row.

**Gate G0 — BLOCKING.** Present the 8 `erudite_heuristic` craft rules for founder approval. The agent may
never set `founder_approved`. **Without this, Q3a returns zero Erudite rules** — proven:

```
all 19 rules at pending_verification -> Q3a returns 0 rows for both sources
```

Strunk populates after Phase 1b (`verified_against_source`). Erudite never does without G0.

**Phase 1 — sources.** Run `resource_bank/scripts/apply_plan_ids.py` **before seeding**.
Document 3's craft rules reference `SRC_PD_STRUNK1918`, `SRC_ERUDITE_ORIG`, `SRC_CCBY_WRH`; the registry
does not produce those ids. Without the alias map, all 19 rules fail their composite FK.
Then `to_plan_sources.py --in sources.tsv --out data/sources.tsv --check`.

**Phase 1b — craft rules.** Verify Strunk rows against Gutenberg #37134. The digitised file is the **1920**
printing of the 1918 text (colophon: 1918, 1919, 1920); it contains no White material. Retry via
`aleph.gutenberg.org/cache/epub/37134/pg37134.txt` (www.gutenberg.org was 503 during verification).

**Phase 2 — private EPUB maps.** Per §5. Local only. Output to `private_extracted/` only.

**Phase 3 — playbooks.** Per §6. Run `leak_scan_local.py` (8-gram vs entire private corpus) before any
commit. Report per-work drop rates to `private_extracted/private_report.md` only.

**Phase 4 — graph + DB.** Canonicalise symmetric edges. Composite FK on **all four** tables with
`(source_id, store_bucket)`. `erudite_runtime_ro` read-only role. Dry-run seed by default.

**Phase 5 — validate + report.**

---

## 8. Validator invariants

```
1  every FK resolves; row bucket == source bucket
2  no tracked file contains private_reasoning_map, class F, or private_extracted paths
3  redistributable => class A/B/C AND commercial_ok=yes AND ai_ingestion_ok=yes
4  public_link_only => class D/E; display_to_user => original_url <> ''
5  every enum from vocab.json; pivot_mechanism uses none_applicable, never NULL
6  beat_graph_json: 4-6 beats, span in brief|medium|extended, function lowercase <=12 words, no digits
7  origin_country=unknown when basis=unknown; none_disclosed never combined
8  playbooks: n>=6, works>=3, lineages>=2, work<=60%, 2nd lineage>=25%, >=2 linked examples, stats_json complete
9  edges: endpoints resolve by type, weight>=0.5, rationale non-empty
10 symmetric relations: one edge per pair, from_id<to_id, no self-loops, UNIQUE tuple
11 no duplicate twin pairs in both directions
12 ao_insights: short_quote<=25 words, cycle_year and as_of_date present
13 craft_rules: Strunk only from SRC_PD_STRUNK1918; section_ref matches Chapter (II|III), Rule N
14 run_log has ngram_web PASS per public essay and ngram_playbook PASS per playbook
15 provenance columns filled (craft_rules exempt, governed by review_status)
16 TSV hygiene: exact header, column counts, UTF-8, LF, no tabs/newlines in cells
17 composite FK present on essay_maps, ao_insights, craft_rules, pattern_playbooks
18 no row with quality_tier=X_reject in data/sources.tsv
19 no residual "pct" anywhere; span used consistently
```

---

## 9. Resource bank (built, verified, ready)

120 canonical rows → 96 projected into `data/sources.tsv`.

```
A_primary 54 · B_strong 13 · C_useful 28 · D_lead_only 18 · X_reject 7
```

**Six verified essay archives** — JHU (12 pages), Hamilton (5 class-year collections), Conn College,
**Tufts** (5 essays incl. Celeste Teng '19, Singapore), **Smith** (6 essays incl. Ayumi Akiyama '18, Tokyo),
**St. John's**. Tufts/Smith/St. John's are named by **no** research document.

**Rights findings that change the build:**
- OpenStax = CC BY-NC-SA 4.0 + anti-AI clause (settled via CMS API). Class E.
- *Writing and Rhetoric* = genuinely CC BY 4.0, but the CSU Pueblo host is NXDOMAIN and only a
  self-described clone survives. `pending_review`, not "live-verified".
- Every access organisation (QuestBridge, Scholastic, YoungArts, Teen Ink) is closed to a Bangladesh-based
  student. Recorded as disqualification rows, not deleted.
- 7 unauthorized reposts blacklisted and blocked from projection.

---

## 10. Definition of done

`validate_kb.py` exits 0 · seed dry-run reconciles · Q1/Q1b/Q2/Q3a/Q3b return non-empty for the starter
profile using **subject-match + context-boost** · no private text in any tracked file (leak scan attached)
· `run_log.tsv` complete · G0 approved.

---

## 11. Open decisions (do not block the build)

1. **G0 timing** — blocking before any demo, or fall back to `pending_verification` rules with an
   "unreviewed" label? Default: blocking.
2. **Store bucket for Tufts/Smith** — both are class D link-only. Two East Asian exemplars may justify a
   permission approach. Default: leave as D, send the permission emails.
3. **`quality_tier` in Neon** — column 20 on `sources`, or registry-only? Default: column 20.

---

## 12. What NOT to redo

The rights model, the three buckets, the private-never-in-Neon boundary, the n-gram guard, the
`map_edges`-has-no-FKs decision, and the craft-rules content are all correct. They were tested by
attempted violation and held. Build on them.

**Stop revising. Execute phase by phase and report at each gate.**
