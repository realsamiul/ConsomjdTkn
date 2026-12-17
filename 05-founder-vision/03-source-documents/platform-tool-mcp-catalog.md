# Platform, Tool and MCP Catalog for the Advisor Build

*Best-in-class options per role, with several alternatives each, because we do not yet know what the corpus will demand. Organized around what you actually need: reading and inducing from the corpus, running the endpoint model and its mannerisms, evaluating it, and shipping it.*

**Legend.** **V** = checked in search this session (roundups dated May-Nov 2026). **K** = from my knowledge through mid-2026, so verify current terms before relying on it. Free-tier and credit terms change often and the roundups disagree with each other in places; treat every free-trial note as a lead, not a promise.

---

## 1. What your existing platforms are best for

| Platform | Best use in this build | Avoid using it for |
| --- | --- | --- |
| **Neon** | Main Postgres: evidence ledger, cards, drafts, logs, pgvector, branching for experiments | Raw files and blobs |
| **Modal** | Batch induction jobs (embeddings, BERTopic, re-extraction), ASR, open-weight model bake-offs, scale-to-zero endpoints | Always-on web servers |
| **Vultr** | Optional always-on VPS and GPU bake-offs. Its own docs say new-account free credits last up to 30 days (V) | Anything you need after the credit window without a plan |
| **LlamaIndex / LlamaParse** | Messy PDFs, tables, later Track C documents; also LlamaIndex workflows as an alternative orchestrator | Clean Markdown you already have |
| **Kamatera** | Cheap flexible VPS for self-hosting tools (Langfuse, Argilla, Open WebUI, Plausible) or a staging box | GPU work |
| **Lightning AI** | Interactive notebooks and studios for exploring RAPTOR/LLooM/BERTopic visually; occasional GPU jobs | Production serving |
| **Beam Cloud** | Serverless GPU or CPU endpoints and task queues, an alternative to Modal; good for a scale-to-zero ASR or reranker service | Duplicating Modal for the same job |
| **Alibaba Cloud** | OSS vault, backups, and DashScope access to Qwen models and embeddings (K); good latency to South Asia | Complex enterprise services |

Rule: one platform per job. Use Modal as default for burst compute, Beam or Lightning as backup, Vultr or Kamatera only for always-on pieces you actually need.

---

## 2. Model providers and where free access exists

### 2.1 Frontier and strong general models (candidates for the coach and for reading)

| Provider | Why consider | Free or trial access |
| --- | --- | --- |
| Anthropic (Claude) | Strong writing, instruction-following and persona consistency; prompt caching; batch API (K) | Roundups disagree: some say small trial credits, another says no free tier; startup program exists (K). Verify |
| OpenAI | Strong reasoning, structured outputs, batch, fine-tuning | Small trial credits or none; startup program is funding-gated (V, Aug 2026) |
| Google Gemini | Very long context, native audio and PDF, cheap Flash tiers | **Free API tier on certain models (e.g., Gemini 3 Flash and 3.1 Flash-Lite) with rate limits; the Pro preview was not free (V, May 2026)** |
| xAI Grok | Long context; useful as a different-family reviewer | Some sign-up credit (K) |
| Moonshot Kimi | Long-context reader; the one you plan to use for implementation | Check platform credits (K) |
| DeepSeek | Cheap, strong, automatic prefix caching; good for bulk reading | Low-cost rather than free (K) |
| Mistral | Large, Small, OCR, Codestral; EU terms | **Free Experiment tier and a free plan with monthly credits (V, Aug 2026)** |
| Qwen (Alibaba DashScope) | Strong open-weight family; embeddings and rerankers; you already have Alibaba | Free quota for new accounts is common (K) |
| Cohere | Command models, Rerank, Embed | Trial key (V, 2026 roundups) |

### 2.2 Aggregators and fast open-model hosts (cheap experiments, many models, one key)

| Service | Use | Free or trial |
| --- | --- | --- |
| OpenRouter | One key for many providers, free open models with limits, easy bake-offs | Free models available (V) |
| Groq | Very fast open-model inference | Rate-limited free tier (V) |
| Cerebras | Fast inference, free tier (V) | Yes, limited |
| Together AI | Open-weight hosting and fine-tuning | **No free trial; $5 minimum purchase (V)** |
| Fireworks | Open-weight hosting, fine-tuning | **$1 signup credit (V)** |
| Hugging Face Inference Providers | Many hosts through one API | Small free credits (V) |
| Cloudflare Workers AI | Edge inference for small models, embeddings | Free allowance (K) |
| DeepInfra, Novita, Nebius | Cheap open-weight hosting | Small credits (K) |
| Vercel AI Gateway | Provider routing and spend control if you stay on Vercel | Credits vary (K) |

### 2.3 Credit programs worth applying for

Google for Startups (Cloud and AI tiers), AWS Activate, Microsoft for Startups Founders Hub, NVIDIA Inception, Anthropic and OpenAI startup programs (gated or unpublished amounts), Together and Fireworks accelerators (funding-gated), Sarvam startup program for Indian-language AI (V), AssemblyAI startup program for speech (V), university and hackathon sponsorships. Check eligibility honestly; many require funding.

**Warning.** Some resellers sell AI or cloud credits below list price. Provider terms often forbid reselling credits, and accounts can be shut off. For a product serving minors, do not build on credits you cannot trust to persist.

---

## 3. Enhancing the frontier model's reading and induction

This is what makes the artifacts good. The model is only as useful as the structure around it.

### 3.1 Grounded extraction (every claim anchored to text)

| Tool | Role |
| --- | --- |
| **LangExtract** (Google) | Span-grounded extraction with offsets; verified this session |
| Instructor, Pydantic AI | Typed outputs with validation retries |
| BAML | Schema-first prompting with a typed DSL |
| Outlines, XGrammar, vLLM guided decoding | Constrained decoding for self-hosted models |
| Provider structured outputs (OpenAI, Anthropic, Gemini) | Native JSON-schema mode |

### 3.2 Concept and taxonomy induction

| Tool | Role |
| --- | --- |
| **LLooM** (Stanford, text\_lloom) | Interpretable concepts with inclusion criteria; verified this session |
| TopicGPT, TnT-LLM patterns | Prompt-based topic and taxonomy induction (repositories not verified) |
| BERTopic, HDBSCAN, UMAP | Embedding-based cross-check |
| Top2Vec, Cluster-then-label with LLM | Alternatives |
| DeTAILS, AutoTraceGT, KJ-Ho (methods) | Qualitative-coding discipline, saturation stopping |

### 3.3 Reliability tricks for readers

- **Two-reader agreement:** extract with two different families and compute agreement per tag.
- **Self-consistency:** run the same extraction 3-5 times and keep stable items.
- **Cross-family judge** for claim support (does commentary really support this tag).
- **Batch APIs** (Anthropic, OpenAI, Gemini, Mistral have discounted batch modes, K) for the full-corpus passes.
- **Prompt caching** for repeated corpus prefixes.
- **Long-context reading:** Gemini and Kimi for reading many essays at once; Claude or GPT for careful single-document analysis.
- **Agentic readers:** Claude Code or the Claude Agent SDK, OpenAI Agents SDK, or Kimi agents working over a filesystem MCP, useful for exploratory corpus analysis and for building tooling quickly.

### 3.4 Document readers (when new sources arrive)

Docling, Marker, MinerU, Unstructured, LlamaParse, Mistral OCR, Reducto, Azure Document Intelligence, Google Document AI, Gemini native PDF reading. Benchmark on your exact files.

### 3.5 Embeddings and rerankers

Embeddings: BGE-M3, Qwen3-Embedding, Nomic Embed, Jina embeddings, Voyage, Cohere Embed, OpenAI text-embedding-3, Gemini embeddings. Rerankers: bge-reranker-v2-m3, Cohere Rerank, Jina reranker, Voyage rerank, Qwen reranker. Pick by a small blind test on your own retrieval cases, not by leaderboard.

---

## 4. The endpoint model: taking on the persona and mannerisms

Ordered from cheapest and most reversible to most invasive. Do not skip ahead.

### 4.1 Prompt-level persona (start here)

- Persona constitution with hard and soft constraints (LearnLM pattern) and gold exemplars written in the target voice.
- Hidden diagnostic step, then a visible reply.
- Few-shot exemplars for each situation (fishing for praise, phoning it in, distressed, asks to ghostwrite).
- Constitutional-style self-critique pass for tone, if validators show drift.

### 4.2 Prompt optimization (offline)

| Tool | Role |
| --- | --- |
| **DSPy** (GEPA, MIPROv2) | Compile critiques and examples into sharper prompts |
| TextGrad | Gradient-like textual feedback optimization |
| PromptWizard, OPRO-style loops | Alternatives |
| Langfuse, PromptLayer, Braintrust, LangSmith | Prompt versioning with labels and experiment comparison |

### 4.3 Retrieval of voice, not facts

- Dynamic few-shot: select the closest gold exemplars to the situation instead of a fixed set.
- Small voice-exemplar index (pgvector) of your own written responses, kept separate from corpus data.

### 4.4 Steering and fine-tuning (only if prompts plateau)

| Option | When |
| --- | --- |
| LoRA or SFT through Together, Fireworks, OpenAI, Mistral, or Gemini tuning | You have hundreds of curated good responses |
| Unsloth, Axolotl, TRL (SFT, DPO, ORPO) on Modal, Beam or Lightning | Self-hosted open-weight coach |
| Activation or persona-vector steering (research tools; open-weight models only) | Experimental; research-grade |
| Preference data from advisor ratings | The best fuel once you have real transcripts |

Fine-tuning on a small, taste-driven set risks degrading general behavior and locking you to one model; this is the same warning as the GEPA notes. Prefer prompts, exemplars and validators first.

### 4.5 Guardrails and safety layers

| Tool | Role |
| --- | --- |
| NeMo Guardrails, Guardrails AI | Programmable input and output rails |
| Llama Guard, ShieldGemma, Granite Guardian | Open safety classifiers |
| OpenAI moderation endpoint | Free first-pass screen (K) |
| LLM Guard, Lakera, Prompt Armor style tools | Injection and leakage defense |
| Microsoft Presidio | PII detection and redaction |
| Custom validators (quote-back, 8-gram leak, frequency honesty) | Your most important checks |

### 4.6 Memory and continuity

Mem0, Letta, Zep and Graphiti, LangMem, or just Postgres tables for drafts and detections (recommended start).

### 4.7 Voice and Bangla language layer

| Need | Options |
| --- | --- |
| ASR | Whisper large-v3 or turbo, community Bangla fine-tunes, Deepgram, AssemblyAI, Google Chirp, Azure Speech, Gemini audio, Sarvam (check Bengali coverage) |
| TTS (if ever) | ElevenLabs, Azure, Google; test Bangla quality early |
| Transliteration and code-switching | Let a frontier model read Banglish directly; test against a small gold set |
| Bangla NLP models | Check Hugging Face for current Bangla encoders; verify license and quality |

All Bangla options are unverified here; measure error on real clips.

---

## 5. Evaluation and annotation

| Layer | Options |
| --- | --- |
| Test suites and red-team | Promptfoo, DeepEval, Inspect AI (UK AISI), Giskard, Ragas (Track C) |
| Tracing and datasets | Langfuse, Arize Phoenix, Braintrust, LangSmith, W&B Weave, Helicone, Opik |
| Judges | A different-family frontier model, plus calibration against your ratings |
| Simulated students | Persona-grid simulators written as prompts; tau-bench style user simulation patterns |
| Human annotation | Argilla, Label Studio, Doccano, Potato, spreadsheets for speed |
| Stats | Paired comparison, win/tie/loss counts, bootstrap confidence intervals |
| Public datasets for plumbing checks | PERSUADE, Feedback Prize, ASAP (different genres; not substitutes) |

Default: Promptfoo in CI, Langfuse for traces, a plain spreadsheet or Argilla for your ratings.

---

## 6. Application, serving and orchestration

| Layer | Options |
| --- | --- |
| Front end | Next.js with Vercel AI SDK or assistant-ui; Chainlit; Open WebUI; LibreChat |
| Fast prototypes | Lovable, v0, Bolt, Replit, Claude Code, Cursor |
| Low-code agent builders | Dify, Flowise, Langflow (only for experiments) |
| Gateways | LiteLLM, Portkey, OpenRouter, Vercel AI Gateway, Helicone |
| Orchestration | LangGraph, Pydantic AI, Mastra, OpenAI Agents SDK, Claude Agent SDK |
| Durable jobs | Inngest, Trigger.dev, Temporal, Vercel Workflows |
| Auth | Neon Auth, Better Auth, Clerk, Supabase Auth, Auth.js |
| Abuse and cost | Cloudflare Turnstile, Upstash rate limits, LiteLLM budgets |
| Analytics and errors | PostHog, Plausible, Sentry |
| Email and storage | Resend, Postmark; Cloudflare R2, Backblaze B2, Alibaba OSS |
| Payments (later) | SSLCommerz, bKash, Nagad, Stripe where available |
| IaC and ops | Terraform (Vultr, Neon providers), Docker Compose with Caddy, Tailscale, Doppler or SOPS for secrets |

Stay with one orchestrator and one gateway at a time.

---

## 7. MCP servers worth wiring up

MCP servers expand what an agentic reader or builder can do. Treat tool outputs as untrusted input, scope credentials tightly, and never expose the private corpus or write access to a server you do not control.

| Purpose | MCP candidates |
| --- | --- |
| Database | Neon MCP, generic Postgres MCP (read-only role for exploration) |
| Hosting and deploys | Vercel MCP, GitHub MCP |
| Files | Filesystem MCP scoped to a working folder |
| Docs lookup | Context7 and similar documentation MCPs |
| Web research and crawling | Tavily MCP, Brave Search MCP, Exa MCP, Firecrawl MCP, Playwright MCP, Browserbase |
| Corpus tooling | Docling MCP, MarkIndex MCP, HippoRAG MCP, Graphiti MCP |
| Observability | Langfuse MCP, Sentry MCP, PostHog MCP |
| Planning and design | Linear, Notion, Canva, Lovable connectors |
| Annotation | Label Studio or Argilla APIs wrapped as MCP if needed |

Safety rules: use read-only credentials by default, separate dev and prod, log tool calls, and never let a tool-using agent see class-G text unless it runs in an environment you control and the provider terms allow it.

---

## 8. Data and compute infrastructure options

| Role | Options |
| --- | --- |
| Relational and vectors | Neon, Supabase, pgvector, Qdrant, LanceDB, Turso |
| Object storage and versioning | Alibaba OSS, Cloudflare R2, Backblaze B2, DVC, lakeFS |
| Pipelines | CocoIndex, Prefect, Dagster, plain scripts with make |
| GPU and serverless | Modal, Beam, Lightning AI, RunPod, Vast.ai, Vultr GPU, Replicate |
| Always-on VPS | Vultr, Kamatera, Hetzner, DigitalOcean, Akamai/Linode |

---

## 9. Recommended picks by role (with alternates)

| Role | First pick | Alternates | Why |
| --- | --- | --- | --- |
| Corpus reader A | A long-context frontier model you trust (Claude, Kimi or Gemini) | GPT | Careful reading and rich analysis |
| Corpus reader B (audit) | Different family from A | DeepSeek, Mistral Large | Agreement and bias check |
| Grounded extraction | LangExtract | Instructor, Pydantic AI, BAML | Exact spans, ungrounded flagged |
| Taxonomy induction | LLooM | TopicGPT, BERTopic | Interpretable criteria |
| Coach model | Chosen by bake-off among 3-4 families | Add open-weight option | Persona fit, cost, validator pass rate |
| Judge | Different family from coach | A second judge for disputes | Avoid self-preference |
| Prompt optimization | Hand edits first, then DSPy GEPA | TextGrad | Cheap, reversible |
| Eval CI | Promptfoo | DeepEval, Inspect AI | Local, declarative, red-team support |
| Observability | Langfuse | Phoenix, Braintrust, LangSmith | Prompt versions and traces |
| Annotation | Spreadsheet, then Argilla | Label Studio | Fastest start |
| Guardrails | Custom validators plus a safety classifier | NeMo, Guardrails AI | Task-specific checks matter most |
| App | Next.js PWA with Vercel AI SDK | assistant-ui, Chainlit for pilot | Control and speed |
| Database | Neon | Supabase | You already have it |
| Batch compute | Modal | Beam, Lightning, Vultr bursts | Per-second billing |
| Always-on | One small VPS (Kamatera or Vultr) or none | Vercel only | Only if a tool requires it |
| ASR | Whisper large-v3 baseline, tested against two alternates | Deepgram, AssemblyAI, Sarvam, Gemini | Measure on real clips |
| Memory | Postgres tables | Mem0, Zep/Graphiti | Simplicity first |

---

## 10. Free-trial acquisition checklist

1. Create keys now for Google AI Studio (Gemini free tier), Mistral (Experiment or free plan), OpenRouter, Groq, Cerebras, Cohere trial, Hugging Face, Fireworks ($1). These cost nothing and enable broad bake-offs.
2. Apply for programs with no funding requirement first: Google for Startups, AWS Activate (tiers), Microsoft for Startups, NVIDIA Inception, Sarvam and AssemblyAI startup programs, Anthropic startup program.
3. Use trial credits for evaluation, not for production dependence. Record expiry dates in a calendar.
4. Set per-provider budget caps from day one.
5. Keep a one-page note of data-retention and training terms for each provider before sending any student text.

---

## 11. Still to verify before committing

- Each provider's current free-tier limits and terms (the 2026 roundups disagree on Anthropic and others).
- Current model names and availability for the coach and reader slots.
- Bangla ASR and transliteration quality on your audio.
- MCP server maintenance status and security posture before connecting any to production data.
- Data-retention, residency and minors policies for every provider that will see student text.
