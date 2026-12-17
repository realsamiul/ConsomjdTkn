# Reported failures, corrections and their evidential status

This file consolidates the major findings in the surviving reviews. It is a map into the complete evidence, not a fresh code audit or a verdict that every claim is correct. The underlying detailed session includes the read and shell tool calls and their outputs in S10; the reviewer’s analysis and later exchanges are in S12. The two earlier master-log versions remain in full.

| Concern | What the historical review reported | Implication for the story | Source |
|---|---|---|---|
| SQL / extraction | Directional joins and strict fallback silently lost matches; EPUB spine boundaries missed essays; duplicates spanned editions. | The first plan's confident database and corpus assumptions were revised after execution and measurement. | S09:L683–833; S03:L12–50 |
| False source independence | Eight files represented six works and three reported lineages, not eight independent sources. One lineage-share calculation was admitted to be wrong; the Jaccard threshold changed. | Aggregation rules and denominators could create false confidence. | S09:L29–44; S03:L31–49 |
| Holdout contamination | All 150 essays reportedly entered tagging and axial summaries before the proposed holdout; moving a subset later did not undo exposure through derived files. | A frozen copy after the fact did not establish an unseen test. | S12:L33–46; S10:L2584–2647 |
| Selected examples as prevalence | A capped set of model-selected instances was being used as the numerator for corpus frequencies. | Counts of selected examples are not a census; later proposals removed student-facing percentages. | S12:L47–52 |
| Contradictory corpus descriptions | Reviewer reported 101/49 commentary split, 99 in two exports, wrong assumed rights classes and missing stratification fields. | Different source subsets and intended data fields were treated as interchangeable. | S12:L53–60; S08:L10–29 |
| Weak annotation independence | Review reported 148/150 tagged by one cheap model and no independent agreement; 714 of 720 open codes appeared once; cluster size was partly imposed. | A polished taxonomy could reflect annotation process, not discovered structure. | S12:L61–92; S10:L2294–2335 |
| Context transfer and labels | Bangladesh-oriented failure labels appeared frequently in admitted essays while very few corpus essays referenced South Asia; no Bangladesh validation was identified. | Local assumptions and model labels could not substitute for local evidence or justify cultural prescriptions. | S12:L67–75, L180–196 |
| Commentary and evaluation | Commentaries were sparse and mixed in origin; the reviewer disputed treating them as admissions-officer truth or a complete precision benchmark. | Source opinions, reviewer inference and real student outcomes must remain distinct. | S12:L76–91, L183–196 |
| Memorization and genre | Published, recognizable successes may be memorized, and admitted essays do not form a balanced pool of drafts or causes of admission. | A result may show recognition or selection bias rather than transferable detection or effective coaching. | S12:L42–46, L90–92, L183–196 |
| Grounding versus interpretation | Exact matching checks that quoted text exists, not that a suggested mechanism follows from it. | Mechanical quote checks need independent semantic review and coverage checks. | S12:L116–127, L225–245 |
| Validators | The reviewer identified possible false positives, Unicode and short-draft edge cases, incomplete score detection, distress and multi-turn ghostwriting gaps. | Proposed guards are not proof of reliable safe behavior. | S12:L128–159 |
| Rights, providers and minors | Proposed use of free/unverified endpoints conflicted with asserted privacy or copyrighted-source boundaries; consent and age-related checks were deferred in some plans. | Capture the policy conflict; the records do not establish actual prohibited transmission or current vendor terms. | S12:L161–182; S04:docs/COMPLIANCE_GATE.md |
| Product / evaluation scope | A large architecture, many validators and a 48-hour goal diverged; small founder-led comparisons were not a strong measure of improvement. | The reset called for stronger matched baselines, blind review and an ablation of the induced knowledge. | S12:L183–196, L267–290 |
| Scaffold review | Historical review reports source-identifying IDs and order, proper-noun false positives, a large hash file and missing original source mapping. | Conditional approval of a scaffold was not permission to infer a complete, safe product. | S12:L300–330 |

## Two self-corrections worth keeping visible

- The master log explicitly retracts a lineage-share calculation and a 0.60 deduplication threshold; the v4 specification records a 0.50 historical result. These are results and choices for that particular extraction, not universal thresholds. [S09:L29–44]
- The later repository explicitly says its research/consolidation did not audit the underlying corpus or implementation. Its narrower baseline recommendation should therefore be read alongside the earlier direct-inspection account and this supplied snapshot, not presented as a fresh replication. [R:README.md]

## Uncertainty in the available record

The original corpus, prior execution environment, original database, source books and all previous documents are not all available. The snapshot includes some source texts and output JSON, but not every original referenced document. The current archive has not rerun old tests, adjudicated historical claim accuracy, reviewed all output semantics, checked all licensing, or evaluated the product with students. Session S10 itself ends before later conversation shown in S12. That gap is preserved.
