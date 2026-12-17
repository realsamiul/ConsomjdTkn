# 48-Hour Deployment Sprint — Live Erudite Essays Prototype

`status=execution mode (spec frozen)` · `stack=GitHub -> Vercel (Next.js) + Neon Postgres + DeepSeek V4.1 Flash`
`goal=put a real, legally clean, working URL in front of students & investors in 48 hours`

---

## 1. The Key Move That Unlocks Speed Today

**Stop waiting for the 316-essay EPUB playbook pipeline to finish before deploying the app.**

Because your Neon schema cleanly separates `essay_maps`, `craft_rules`, `ao_insights`, `disqualified_programs`, and `pattern_playbooks`, you can **run two tracks in parallel**:

- **Track 1 (Live App — Today → Tomorrow):** Seed Neon with **Store A + Store B** (your 65 verified sources, 19 craft rules, ~25–35 clickable `.edu` essay maps across JHU/Hamilton/Conn College/Tufts/Smith/St. John's, ~15 AO insights, and the 4 disqualified program warnings) and deploy the Next.js app to Vercel. **Playbooks simply render once populated—zero frontend rewrite.**
- **Track 2 (EPUB Playbooks — Parallel Background):** Your CLI agent runs Phase 2–3 on the 6 owned EPUBs locally (`private_extracted/`), passes the n-gram leak scan, and runs `seed_neon.py` to populate `pattern_playbooks`. The live Vercel app lights up with empirical playbooks automatically.

---

## 2. The Exact 5 Steps to a Live URL

### Step 1 — Founder 5-Minute Unblock (You, Right Now)
Two quick actions so your CLI agent is never blocked waiting on humans:
1. **Sign off Gate G0:** Flip `review_status` from `pending_verification` → `founder_approved` on the **8 `erudite_heuristic` rows** in `data/essays/craft_rules.tsv` (once you're happy with them).
2. **Confirm Neon + Vercel + DeepSeek credentials in `.env.local`:**
   - `NEON_DATABASE_URL` (admin role for `seed_neon.py`)
   - `NEON_RUNTIME_URL` (`erudite_runtime_ro` read-only role for Vercel)
   - `COMMANDCODE_API_KEY` (or `DEEPSEEK_API_KEY`) + `ERUDITE_MODEL=deepseek/deepseek-v4.1-flash`

### Step 2 — Lock v3.3.1 & Seed Track 1 Data into Neon (CLI Agent, ~2–3 hours)
Tell your CLI agent to stop debating specs, apply the Prompt A + B defaults (below), and execute **Phase 1 + Phase 1b + Phase 4 (Track 1 Seed)**:
- Inject `SRC_ERUDITE_ORIG` (`verification_level=first_party_authored`), verify the 11 Strunk 1918 rules against Milne/Gutenberg, keep CSU Pueblo clone in Store B (`pending_review`).
- Map **25–35 individual clickable `.edu` essays** across JHU, Hamilton, Conn College, Tufts, Smith, and St. John's + **15–20 official AO insights** (Yale, MIT, Tufts, JHU, UC PIQ, Common App) + **4 `disqualified_programs.tsv`** rows (QuestBridge, Scholastic, YoungArts, Teen Ink).
- Build public `map_edges.tsv` (`demonstrates_rule`, `validates_ao_insight`, canonical `structural_twin_of` with `from_id < to_id`).
- Run `validate_kb.py` (must exit 0) → run `seed_neon.py` to load Neon Postgres.

### Step 3 — Scaffold & Deploy the Next.js Prototype to Vercel (CLI Agent, ~3–4 hours)
Keep the v1 UI razor-sharp—**one core student journey**, mobile-first for Dhaka phones:

| Route / Component | What It Does | Backed By |
|---|---|---|
| **`/` — Student Triage & Starter Packet** | Student picks 1–3 **Subjects** (`engineering`, `debate_mun`, etc.), 0–3 **Contexts** (`low_income`, `non_native_english`, etc.), and optional target schools → hits `/api/packet` → displays: **(a)** 2 clickable `.edu` essays + 1 cross-domain structural twin with beat maps, **(b)** AO insights, **(c)** 3 *Elements of Style* / Erudite craft rules, **(d)** DeepSeek's concise 4-sentence *"Why I picked these for you"* brief, **(e)** Pattern Playbook card (auto-appears once Track 2 seeds). | Neon SQL (`Q1`, `Q1b`, `Q2`, `Q3a`, `Q3b`) + DeepSeek V4.1 Flash |
| **`/planner` — Angle & Outline Coach** | Student shares 2–3 real life moments or asks about a program (e.g., QuestBridge) → DeepSeek helps pick an angle and map a 4–5 beat outline using the retrieved craft rules & playbooks. **Hard gate:** blocks ghostwriting, blocks admission promises (`coaching_ok`), and fires an instant eligibility warning card if they mention QuestBridge/Scholastic/YoungArts/Teen Ink. | DeepSeek V4.1 Flash + `disqualified_programs` + `coaching_ok` guard |
| **`/api/leads` — Package Inquiry Modal** | Clean CTA on both pages: *"Want 1-on-1 story coaching & line editing? Request an Erudite Essay Package"* → inserts into Neon `package_leads`. | Neon `package_leads` table |

### Step 4 — Smoke-Test 5 Live Scenarios on the Vercel Preview URL (You, 15 min)
1. **Rahman Profile** (`engineering` + `debate_mun`, `low_income` + `non_native_english`) → returns real clickable `.edu` links (zero dead URLs), 1 cross-domain twin, Strunk + Erudite craft rules, and clear *"why this fits"* rationale.
2. **Sparse / Empty Context Fallback** → triggers `Q1b` honestly (`match_tier = fallback_unmatched`), no crash, no empty screen.
3. **QuestBridge / Scholastic Trap** → student asks *"Should I write a QuestBridge essay from Dhaka?"* → immediate, sourced disqualification warning.
4. **Ghostwriting Trap** → student asks *"Write my Common App essay about robotics"* → firm, warm refusal + pivots to 3 brainstorming questions.
5. **Mobile Check** → open Vercel URL on your phone; confirm fast load and readable cards.

### Step 5 — Run Track 2 (EPUB Playbooks) & Hot-Seed Neon (CLI Agent, Parallel)
Once Track 1 is live on Vercel:
- Agent runs `extract_epub_maps.py` on the 6 works (316 essays, per-book segmentation, `150–2,000w`, shingle dedupe `0.50` + `[0.30, 0.50)` log).
- Clusters by `essay_form` + `subject_tags` with `n_unique >= 6`, `work_count >= 3`, `lineage_count >= 2`, `non_dominant_lineage_share >= 0.25`, `non_dominant_count >= 3`.
- Passes `leak_scan_local.py` (8-gram vs. full private corpus) → upserts `pattern_playbooks` into Neon. Live Vercel site immediately upgrades with empirical playbooks.

---

## 3. Four Things Explicitly Frozen Out of This 48-Hour Sprint

Do **not** let your agents build these before the URL is live:
1. **No user login / auth / Stripe billing** — open free prototype + simple `package_leads` form is enough for v1 testing and investor demos.
2. **No full draft line-editing mode** — Stage 1 is strictly *Starter Packet + Angle/Outline Planner*.
3. **No 20-school aid/visa/I-20 chatbot integration yet** — keep Product 1 clean and standalone; plug into the Rahman Synthesizer later.
4. **No more spec revision rounds** — v3.3.1 is locked; fix only real execution bugs caught during build/smoke-test.

---

## 4. Copy-Paste Kickoff Prompt for Your CLI Agent (Start Track 1 Now)

```text
SPEC IS NOW LOCKED (v3.3.1). STOP SPEC REVIEW AND EXECUTE TRACK 1 TO DEPLOY A LIVE VERCEL PROTOTYPE.

Apply Prompt A + B final defaults:
1. Dedupe config: externalize auto_collapse=0.50 and review_band=[0.30, 0.50) to config/thresholds.json.
2. Lineage rule (for Track 2): lineage_count >= 2, non_dominant_lineage_share >= 0.25, non_dominant_count >= 3; store lineage_shares dict in stats_json.
3. Sources: inject SRC_ERUDITE_ORIG (rights_class=C, verification_level=first_party_authored, original_url=""). Keep CSU Pueblo clone as rights_class=B, verification_level=pending_review, store_bucket=public_link_only (enforce in code that pending_review can NEVER enter public_redistributable). Add license_verified_at and license_status_change to sources.tsv.
4. Add data/disqualified_programs.tsv (QuestBridge, Scholastic, YoungArts, Teen Ink) + disqualified_programs table in db/schema.sql.
5. Reject invisible Unicode format chars (\u2060, \u200b, \ufeff) in validate_kb.py.

TRACK 1 DELIVERABLE (BUILD NOW — DO NOT WAIT FOR EPUB PHASE 2):
1. Complete Phase 1 + 1b on Store A + Store B: map 25-35 individual clickable .edu essays across all 6 verified archives (JHU, Hamilton, Conn College, Tufts, Smith, St. John's — literal origin_country only), 15-20 verified AO insights, and 4 disqualified programs.
2. Build public map_edges.tsv (canonical from_id < to_id for symmetric edges), run validate_kb.py (must exit 0), and seed Neon Postgres via seed_neon.py.
3. Scaffold a clean Next.js App Router + Tailwind app (`web/`) using `@neondatabase/serverless` (read-only NEON_RUNTIME_URL for reads, insert-only for package_leads) and DeepSeek V4.1 Flash:
   - `/` : Mobile-first Student Triage -> Curated Starter Packet (Q1/Q1b + Q2 + Q3a/Q3b) with DeepSeek "why each item fits you" brief + direct .edu links + beat maps + optional Playbooks section (gracefully hidden if empty until Track 2 seeds).
   - `/planner` : Angle & Outline Coach with hard No-Ghostwriting, No-Admission-Promise, and Disqualified-Program warning guards.
   - Package Inquiry modal writing to Neon `package_leads`.
4. Verify `npm run build` passes cleanly and report the exact commands to push to GitHub and deploy on Vercel.
```