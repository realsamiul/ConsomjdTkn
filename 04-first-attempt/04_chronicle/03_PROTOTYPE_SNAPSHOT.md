# EruditeWriter: what the supplied ZIP contains

The supplied ZIP was expanded without deleting or modifying any entry. It has 195 entries totaling 19,627,262 uncompressed bytes, and its CRC check passed. The original ZIP and expanded tree are both included. A ZIP entry is not necessarily a separate regular file; consult the manifest for exact paths and sizes.

| Component | Present in this snapshot | Evidential significance |
|---|---|---|
| Product/readiness docs | Root README and five docs for implementation status, compliance, evaluation, frontier-agent tools and ship gates. | They explicitly describe a scaffold and unfinished approvals, independent review, data, evaluation and pilot. |
| Essays | 150 numbered Markdown files under `corpus/essays/`; `corpus/INDEX.json`. | A clean local corpus is physically present. Its README says source/author/commentary were excluded. This alone does not establish anonymity or independence. |
| Batches | Five `private_work/clean_batches/batch_0*.md`, plus `source_map.json`. | Inputs to the proposed reading process. The historical reviewer reported that source-sorted order and sequential IDs compromised blindness; the current script sorts each bucket, and source_map contains essay-to-batch mapping. |
| Research and books | Selected admissions research and eight source chapters under `corpus/research/`; three craft-book Markdown files under `private_work/`. | Sensitive and potentially restricted source material is present. A filename or excerpt does not establish rights or completeness. |
| Python | `00_prepare_clean_inputs.py`, `01_leak_guard.py`. | Preparation and six-gram/proper-name hash checks exist as code. They do not establish semantic faithfulness, privacy, or readiness. The prep script seeks an original source corpus for stratification, which is not included as the original directory here. |
| Model outputs | One Qwen dry-run batch 01, four `pass_qwen_raw` batches 02–05, two Qwen38 files batches 01 and 05, and `qwen_corpus_ledger.json`. | Evidence of saved records and candidate outputs. The dry-run metadata explicitly says unapproved/unverified. We have not independently verified all outputs, their model identity, completeness, provider, terms or successful blind cross-family review. Do not infer missing numbered outputs never existed elsewhere. |
| Web app | `apps/web/README.md` only. | The folder describes a runtime boundary and endpoint behavior but contains no implemented application. A separate supplied React text file is a different artifact. |
| Runtime artifacts | `artifacts/README.md` only. | The named AO lens, craft lens, diagnostics, voice spec and exemplars are described as expected files; they are not present here as approved deliverables. |
| Tests | `tests/README.md` only. | This is a list of tests to add, not an executable passing suite. |
| Git | No `.git` directory in the expanded ZIP. `.gitignore` is present. | The snapshot is not evidence of the historical repository having or lacking Git elsewhere, nor of an actual deployment. |

## Reported scaffold review versus current observations

The December 3 reviewer reported byte equality between clean essay bodies and originals, five batches of 30, stratification, and no front matter/commentary surviving; the original source tree needed to reproduce that comparison is not included as such. The same reviewer flagged source cues in order/IDs, a noisy proper-noun list, a missing source audit map and a large hash file. These are historical findings, not claims that all remained unchanged after the review. [S12:L300–330]

The snapshot's README says the application is intentionally not implemented and its compliance checklist is blank. The mere presence of Qwen-named outputs should not be used to assert that the documented checklist was followed, ignored, or violated: records of all calls and terms are not present. The ledger and raw files remain in `private_work` for future inspection. No source text was deliberately altered or removed in this archive.
