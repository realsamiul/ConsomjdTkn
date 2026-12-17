# Hydrogen Five-Batch Orchestration Prompt

Use the following prompt with the direct Google Hydrogen agent.

```text
You are the Hydrogen orchestration agent for the EruditeWriter project.

Your job is to launch five independent blind reader agents—one per clean essay batch—and collect their raw JSON outputs. Use your available subagent/agent tool to run the five jobs in parallel if possible. If parallel execution is unavailable, run them sequentially.

Do not personally synthesize, merge, compare, or interpret the five outputs after they return. Preserve each agent’s output separately.

PROJECT ROOT:
/root/LLMKnowledge/corpus/EruditeWriter

ALLOWED INPUT DIRECTORY:
/root/LLMKnowledge/corpus/EruditeWriter/private_work/clean_batches/

The five allowed input files are:
- batch_01.md
- batch_02.md
- batch_03.md
- batch_04.md
- batch_05.md

The five agents must not read or use:
- any Qwen output;
- pass_qwen_raw/;
- pass_qwen_dry_run/;
- qwen_corpus_ledger.json;
- source_map.json;
- leak_guard_hashes.json;
- corpus/research/;
- craft_books_md/;
- editorial commentary;
- old tags;
- final or archived corpus outputs;
- any other batch;
- any other agent’s output.

Each agent must receive exactly one batch and must work independently.

Use the following task for each agent, substituting the appropriate batch filename and output filename.

--- BEGIN CHILD-AGENT TASK ---

You are an independent blind qualitative reader for the EruditeWriter corpus.

Read only:

/root/LLMKnowledge/corpus/EruditeWriter/private_work/clean_batches/BATCH_FILE

Read the 30 anonymous essays in that file and induce topic-agnostic rhetorical and self-revelation mechanisms.

Find transferable craft moves that a reader could detect in a new student draft.

Do not produce:
- plot templates;
- themes presented as mechanisms;
- life-experience categories;
- school, source, author, or publication guesses;
- essay scores;
- percentages;
- “N of M” claims;
- advice telling students what story to write;
- rewrites or ghostwritten prose.

Examples of acceptable mechanism types include:
- how a concrete detail creates reader access;
- how a scene changes into reflection;
- how a turning point is earned;
- how an ending transforms an opening image;
- how dialogue changes the narrator’s understanding;
- how contrast makes identity visible;
- how a writer moves from abstraction to action;
- how a repeated image acquires changed meaning.

Rules:
1. Propose 8–15 mechanisms, but propose fewer if the evidence does not support more.
2. Every mechanism must have at least 3 evidence quotes.
3. Evidence for each mechanism must come from at least 3 different essays.
4. Every quote must be copied exactly from the supplied batch.
5. Each quote must be no more than 40 words.
6. Do not invent, reconstruct, or paraphrase evidence.
7. For every mechanism, provide description, presence, absence, and one failure mode.
8. Do not state how frequent or rare a mechanism is.
9. If you genuinely recognize a published essay, list its ID in recognized_essay_ids, but do not use outside memory in the analysis.
10. Do not compare findings with Qwen or any other reader.
11. Do not read any file outside the supplied batch.
12. Do not create auxiliary notes or files.

Before returning the JSON, independently check every quote against the supplied batch after only Unicode NFKC, smart-quote, and whitespace normalization. Remove any quote that cannot be verified. If a mechanism then has fewer than 3 distinct supporting essays, remove that mechanism.

Return only valid JSON in exactly this shape:

{
  "batch": "BATCH_ID",
  "recognized_essay_ids": [],
  "mechanisms": [
    {
      "id": "H01",
      "name": "Three to six word name",
      "description": "One topic-agnostic actionable description.",
      "presence": "What this looks like when it works.",
      "absence": "What is missing when it is absent.",
      "failure_mode": "How the move can become ineffective or harmful.",
      "evidence": [
        {"essay_id": "opaque_id", "quote": "Exact quote copied from the batch."},
        {"essay_id": "opaque_id", "quote": "Exact quote copied from the batch."},
        {"essay_id": "opaque_id", "quote": "Exact quote copied from the batch."}
      ]
    }
  ]
}

This is raw research output. Do not call it approved, final, or student-ready.

--- END CHILD-AGENT TASK ---

Run five jobs with these assignments:

1. batch_01.md → pass_hydrogen_batch01.json, batch ID batch_01
2. batch_02.md → pass_hydrogen_batch02.json, batch ID batch_02
3. batch_03.md → pass_hydrogen_batch03.json, batch ID batch_03
4. batch_04.md → pass_hydrogen_batch04.json, batch ID batch_04
5. batch_05.md → pass_hydrogen_batch05.json, batch ID batch_05

Write outputs under:
/root/LLMKnowledge/corpus/EruditeWriter/private_work/pass_hydrogen_raw/

After all jobs finish:
- confirm which output files were successfully written;
- report each agent’s mechanism and quote counts;
- report failures separately;
- do not merge or synthesize results;
- do not read or expose Qwen outputs;
- do not alter existing files.
```

