# Chronology: the first attempt and its later interpretation

## How to read this

This is a reconstruction from selected end-of-attempt records and a later research repository. The user did not supply every earlier file. “Reported” means a document or session said something happened; it is not our independent reproduction. A proposal can be historically important without being adopted, correct, or the current direction. Dates use source dates, whose timezone is not always specified. Source identifiers and line anchors are in `05_SOURCE_MAP.md`.

## 1. The original product idea: a source-backed essay advisor

The early Erudite Essays work explored guiding applicants toward stories, useful examples and craft guidance while preserving their authorship. One design organized published essays and official sources as a rights-aware knowledge base: classify and describe essays, retrieve matching examples and cross-domain “twins,” supply admissions-reader observations and writing rules, and eventually surface aggregate pattern playbooks. A planner would help with angles and outlines. It considered Bangladeshi applicants, under-resourced contexts, non-native English writers, and program eligibility. It also connected the prototype to a possible paid coaching inquiry. [S09:L112; S03:L1; S05:L8]

This product vision was not simply an LLM chatbot: its differentiated asset was intended to be structured, provenance-aware knowledge and evidence-guided advice. The original sources, private book-derived analysis and student-facing material were supposed to live in distinct rights categories. These were design intentions, not a current legal determination. [S03:L51]

## 2. The v3 package and the evidence that changed it (document assembled December 1)

The master working document preserves v3.1, its pre-flight amendments, an issue register, later reconciliation and the questions sent to Sonnet and Neon. It presents the earlier materials in sequence, but itself says portions were superseded. A longer copy adds a Part 0 reporting a local database, schema tests and rights-gated source records, while noting that the main EPUB extraction and a human approval gate were unfinished. Those details are reported historical state, not evidence that the same files exist in the supplied ZIP. [S09:L6–110; S11:L1]

The issue register reports running the SQL and measuring eight EPUB files. Problems included query-direction and fallback bugs, segmentation that confused EPUB spine entries with essays, repeated editions mistaken for independent works, labels inconsistent with source evidence, and constraints that made a proposed aggregate gate unworkable. A correction acknowledges that an earlier lineage calculation was wrong. The later v4.0 build specification consolidates fixes and reports eight files, six distinct works and 316 essays at its specified threshold. Those counts describe this earlier, larger book-extraction effort; they do not equal the later 150-essay selection. [S09:L29–45, L650; S03:L12–50]

## 3. The 48-hour proposal and a concrete UI artifact

A separate sprint document proposed rapidly deploying a Next.js/Neon/DeepSeek starter-packet and planner, while running private EPUB processing in parallel. It sketched data, routes, smoke tests and a commercial lead form. `Erudite_Essays_Prototype_UI.txt` contains a React component with local packet/planner logic and an optional live API mode. Their existence shows a proposal and an interface artifact, not a verified deployed URL, completed database integration or live service. The sprint contains thresholds and assurances that must be read in their historical context; it did not settle the later clean-reset plan. [S05:L1–89; S07:L1, L469, L645, L856]

## 4. The 150-essay corpus and the more ambitious induction idea

A later corpus README describes selecting 150 essays, 101 with commentary and 49 without, extracting essays and commentary, tagging, then axial coding into a usable semantic layer. Its own limitations and evaluation sections qualify what the annotations can show. [S08:L1–29, L86–220]

The ambition shifted from retrieving apparently similar essays toward inducing transferable rhetorical mechanisms from whole essays and craft/admissions sources, then recognizing those mechanisms in a student's own draft and coaching the student to revise. A blueprint proposed multiple model families, span evidence, held-out evaluations, guardrails, synthetic assets and a distinctive reader-facing voice. The underlying blueprint is embedded in a captured tool response; a later external plan and several original files mentioned in the session are not independently present. [S10:L23–345]

## 5. Pre-mortem: plans met the actual corpus (December 3 session)

The user asked for a first-pass issue list, directing the reviewer to inspect the plans and corpus, without subagents. The detailed capture preserves file reads, shell commands and returned output; a second, later export presents the resulting issue list and subsequent discussion. The reviewer reported that the proposed holdout was already contaminated by prior tagging and aggregation; observed mismatches in counts and fields; identified one-model labels, manufactured clusters, limited negative commentary and geographically weak evidence; and challenged safety, rights, pricing, evaluation and scope assumptions. [S10:L9–22, L1730–2647; S12:L27–203]

The reviewer did not claim to have inspected everything: the response explicitly names unreviewed code and books. Its “verified” labels describe that reviewer's historical inspection, not our re-execution against the original directory. The included tool trace helps examine what was actually run and returned, but cannot prove unrecorded steps. [S12:L198–203]

## 6. Clean reset and staged frontier plan

The user then asked whether a clean reset v4 fixed the defects. The reviewer judged it a better direction but proposed further fixes: clean and genuinely blind inputs, permission checks, independent replication and semantic faithfulness review, commentary used post hoc, founder-grounded local hypotheses, author-level splits, meaningful leak checks, human/equity review, a three-arm ablation and predeclared stop criteria. These were recommended next steps, not evidence they were performed. [S12:L204–296]

The user requested a review of the EruditeWriter scaffold and explicitly allowed Bangladesh-specific and non-excellent essays to come later, provided the pipeline could accommodate them. The review gave a conditional green, identified source cues in order/IDs, overly broad proper-noun matching, and an absent Git setup/large hash file. It proposed stages from hardening and frontier induction through voice, ablation, extensions and pilot. It distinguished cheap workhorse and more capable models by role, while noting that aliases and terms needed verification. [S12:L292–410]

The separate Frontier Runbook v5 and Hydrogen five-batch prompt preserve further proposed workflows and model assignments. The latter instructs five blind readings and explicitly forbids seeing Qwen outputs. A prompt to run those jobs is not a receipt proving they ran. [S06:L1–226; S01:L1–138]

## 7. The EruditeWriter snapshot

The supplied archive contains a clean-slate scaffold, 150 essay files, five clean batches, private research and craft texts, two Python scripts, a roughly 17 MB hash index, a ledger and several Qwen-named raw outputs. The runtime web and tests directories contain README documents only; the artifacts directory contains a README rather than the proposed approved artifacts. The snapshot documents explicitly call the folder a scaffold and list unfinished compliance, review and evaluation work. See `03_PROTOTYPE_SNAPSHOT.md` for a careful inventory. This is the supplied endpoint of the record, not proof it was the last work ever done. [S04:README.md; S04:docs/IMPLEMENTATION_STATUS.md]

## 8. The later ConsomjdTkn research repository (December 16)

The later repository reports consolidation and two research passes, with a proposal for a minimal, evidence-gated advisor and strong baselines. It says its researchers did not inspect the underlying corpus or code at that time. It distinguishes reports from verified facts and marks its own stack as a candidate rather than a finished implementation. Git history has an initialization and a bulk import; it is not the earlier EruditeWriter implementation history. Its materials retain substantial prior rationale and open alternatives, not a mandate to reproduce each one. [R:README.md; R:03-project-foundations/01_KNOWLEDGE_ARCHITECTURE.md]

## Evidence limits

- The available snapshot permits inspection of its own files; it cannot prove all past commands, approvals, deployment or vendor handling.
- The 150-essay and 316-essay counts describe different historically reported populations and thresholds. Do not reconcile them by arithmetic alone.
- Dates, model nicknames, prices, provider policies and external links are historical claims until independently checked for the relevant use.
- The missing earlier source documents and incomplete session coverage are real gaps. Later analyses are valuable secondary witnesses, not replacements for material they did not actually preserve.
