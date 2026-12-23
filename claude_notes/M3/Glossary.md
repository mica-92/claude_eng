# Glossary — Agent Evaluation and Observability with Claude

*Plain-language definitions written from the course content. Tags: **M##** = module · theme: **SO** Structured outputs · **EV** Evaluation · **OB** Observability · **RS** Resilience/reliability · **ENV** Environment/tooling.*

| Term | Definition | Modules | Theme |
|---|---|---|---|
| **`$refStrategy: "root"`** | `zodToJsonSchema` option that flattens nested schemas into one complete JSON Schema. | M03 | SO |
| **Agent trace (`AgentTrace`)** | A record of what an agent did on a run (its tool calls with inputs, plus the final result), used as the input to evaluators. | M06 | EV/OB |
| **Annotate, don't arbitrate** | The M08 rule: when sources disagree, keep every value with its source and date and show the conflict, rather than averaging or picking a winner. | M08 | RS |
| **`any` (tool choice)** | `tool_choice={"type":"any"}`: the model must call *some* tool and picks which. It is only meaningful with two or more tools. | M04 | SO |
| **`auto` (tool choice)** | The model decides whether to call a tool or answer in text. Fine for chat, wrong for pipeline steps. | M04, M07 | SO |
| **`auto_approve`** | Routing decision when all three signals are clean. | M07 | EV |
| **Base URL** | The API endpoint the client calls. Vocareum keys require `https://claude.vocareum.com`. | M01 | ENV |
| **Batch (Message Batches API)** | Submit many requests as one asynchronous job: results within 24h at 50% of the real-time price. No multi-turn inside a request. | M07 | RS |
| **`BatchItemResult`** | The course's normalized shape for each batch result (succeeded, errored, expired, or canceled). | M07 | RS |
| **Bigram overlap** | Matching texts by shared adjacent pairs of content words (stopwords removed). Used to detect endorsement/exclusion contradictions. | M07 | EV |
| **Brier score** | Mean squared error between predicted confidence and the 0/1 correct outcome. Lower is better. Used for calibration. | M07, M09 | EV/OB |
| **Calibration** | Whether stated confidence matches observed accuracy (does "0.95" mean right 95% of the time?). | M07, M09 | OB |
| **Calibration report (sliced)** | A per-`(policy_type, field)` table of samples, mean confidence, accuracy, and Brier, plus an overall Brier. Slicing reveals bad cells an overall number hides. | M07, M09 | OB |
| **`cache_control`** | Prompt-caching setting. Top-level `{"type":"ephemeral"}` caches the last cacheable block. | M01 | ENV |
| **Checkpoint/quiz** | In-lesson question; answers are in each module's Answer Key. | all | — |
| **Claim** | M08's provenance-carrying unit: claim text, evidence, source, required date, confidence (0–1), `metric_id`, optional value/unit, ambiguity flag. | M08 | RS |
| **Classify-then-extract** | Two-pass pattern: a forced classification call routes the document to a type-specific extractor. | M04 | SO |
| **Consistency (error)** | Values that are individually valid but contradict each other (e.g. a stated premium that doesn't match its components). Retryable. | M07 | EV |
| **Contested** | Briefing section for metrics where 2+ sources disagree beyond tolerance. All values are shown with attribution. | M08 | RS |
| **Context contamination** | When a reviewer sees the author's reasoning or history and stops being independent. | M07 | EV |
| **Contrastive few-shot examples** | Examples chosen to contrast decisions (clean, missing, informal, mismatch), each with `<reasoning>`, so the model learns the rule, not just the format. | M04 | SO |
| **Coverage badge ("single source only")** | Marker on a Well-Established finding that only one source supports. | M08 | RS |
| **`custom_id`** | A per-request ID in a batch. Results must be correlated by it, never by position. | M07 | RS |
| **Derived answer** | (Study-kit label) A model answer I wrote; not from course answer data. | — | — |
| **`detected_pattern`** | A validator tag naming the specific failure (e.g. `negative_premium`, `endorsements_absent`). | M07 | OB |
| **Deterministic routing** | Routing that is a pure function of explicit signals, so the same inputs always give the same decision. | M07 | EV |
| **Discrepancy** | A record of `field`, `calculated`, `stated`, `delta` when line items and a stated total disagree beyond tolerance. | M04 | EV |
| **Drift** | Gradual degradation of model output quality over time, possibly hidden inside the auto-approve band. | M07 | OB |
| **Enum + "other" + `*_detail`** | Schema idiom for growing categories: unknown values become `"other"` and the real value goes in the detail field. | M04 | SO |
| **Errors as values** | Returning failure information (`ok=False` + context) instead of raising, so the caller can recover locally. | M08 | RS |
| **Escalation (M07)** | Handing a document to a human (`RetryFutileEscalation`) when retry can't help or the budget is used up. | M07 | RS |
| **Escalation (M08)** | Flagging a finding for review on explicit criteria: `needs_identifier`, high-impact Contested, high-impact Incomplete. | M08 | RS |
| **Evaluator** | A function that scores one aspect of agent behavior and returns `{name, passed, score, details}`. | M05, M06 | EV |
| **Evidence pack** | The project's folder of captured test output, runs, and artifacts. | M09 | EV |
| **`FailureContext`** | Structured failure details: type, what was attempted, partial results, alternatives. | M08 | RS |
| **Final-response evaluation** | Judging only the end result (black box; can use LLM-as-judge). | M05 | EV |
| **`flag_for_review`** | Escape-hatch tool that lets the extractor bail out on unreadable or off-topic input. | M04 | SO |
| **Forced tool choice** | `tool_choice={"type":"tool","name":…}`: the model must call that tool. Both keys are needed. | M04, M07 | SO |
| **Format (error)** | A structurally wrong value (e.g. a negative premium). Retryable. | M07 | EV |
| **Futile retry** | A retry that can't succeed because the source lacks the data (`missing_source`), so you escalate instead. | M07 | RS |
| **Head room** | `sla_hours − batch_eta_hours`: how long a request can wait before submission and still meet its SLA. | M07 | RS |
| **HITL (human-in-the-loop)** | Routing uncertain items to people. | M07 | EV |
| **`human_review`** | Routing decision when any signal fires. | M07 | EV |
| **Incomplete** | Briefing section for tracked metrics with no usable source (including gaps from failed sources). | M08 | RS |
| **Independent reviewer** | A second (stronger) model that sees only the source and the proposed extraction. | M07 | EV |
| **Integration pass** | Pure cross-field checks within one record (coverage vs. endorsements, endorsements vs. exclusions, premium vs. components). | M07 | EV |
| **JSON Schema** | Standard format describing JSON structure. Zod and Pydantic translate to it. | M02, M03 | SO |
| **LLM-as-judge** | Using a model to evaluate outputs (mentioned for final-response evaluation). | M05 | EV |
| **`live` test** | A test marked `@pytest.mark.live` that needs a real API key. It skips otherwise; skipped is not failed. | M07, M09 | ENV |
| **`metric_id`** | The claim field that groups claims about the same quantity across sources. | M08 | RS |
| **`missing_source`** | Validator category: the document doesn't contain the field. Escalate without retrying. | M07 | EV |
| **`needs_identifier`** | Claim flag for an ambiguous entity match. Carries `candidates`; the reader never guesses. | M08 | RS |
| **`None`-not-`0.0` invariant** | Return `None` when there is nothing to sum, so the validator skips the check instead of falsely confirming $0 = $0. | M04 | EV |
| **`NORMALIZATION_RULES`** | One shared prompt constant: sq ft → int, currency → number, percent → decimal. | M04 | SO |
| **Nullable union** | `type: ["string","null"]`: the field exists but its value may be unstated. | M04 | SO |
| **Observability** | Recording what an agent does on each run so you can find and fix problems in production. | M01, M07 | OB |
| **`outputFormat`** | Agent SDK option `{type:"json_schema", schema}` that enforces structured output. | M03 | SO |
| **Perturbation** | A deliberate change to an input or configuration to trigger and observe a safeguard. | M09 | EV |
| **Plain optional** | A field left out of `required` with a plain type; it may be omitted. | M04 | SO |
| **`prior_attempts` / `<prior_attempt>`** | Retry feedback containing the raw previous extraction and the validator error. | M07 | RS |
| **Prompt caching** | Reusing a cached prompt prefix across calls to cut cost; check the `usage` cache fields. | M01 | ENV |
| **Provenance** | Where a value came from and as of when (source + date), carried with the value. | M08 | RS |
| **`ReaderResult`** | A reader's return value: `source`, `ok`, `claims`, optional `error` (`FailureContext`). | M08 | RS |
| **RecordingClient** | Client wrapper that records API exchanges and replays them so tests run offline. | M04 | ENV |
| **Redundant-field validation** | Deriving the same number two ways (model-stated vs. Python-calculated) and comparing. | M04 | EV |
| **Reference data** | Ground truth or expected actions to evaluate against. | M05 | EV |
| **Reflection brief** | The project write-up; every answer must cite your own artifact. | M09 | EV |
| **`REL_TOL`** | Relative tolerance (0.10) under which values are treated as agreeing. | M08 | RS |
| **`required`** | Schema list of fields the model must fill: "a license to fabricate" when the document is silent. | M04 | SO |
| **Resilient schema** | A schema built with the three idioms and per-document-type `required` lists so it doesn't force fabrication. | M04 | SO |
| **Retry with error feedback** | Retrying with the offending value and the error shown verbatim so the model can correct the specific field. | M07 | RS |
| **`retries_exhausted__`** | Prefix on `detected_pattern` when the retry budget runs out. | M07 | OB |
| **Schema** | A contract defining fields, types, and constraints for output. | M02, M03, M06 | SO |
| **Shared memory / vector store** | Chroma-backed store of embedded claims for semantic cross-source retrieval. | M08 | RS |
| **Single-step evaluation** | Judging one decision (e.g. a tool selection). Fast, good for debugging. | M05 | EV |
| **SLA helper (`submission_frequency`)** | Computes minimum batches per day from the SLA and batch ETA, or raises `SLATooTightError`. | M07 | RS |
| **`SLATooTightError`** | Raised when SLA < batch ETA. Use the real-time API instead. | M07 | RS |
| **Spot check (stratified)** | Promoting a sample of auto-approves per `policy_type` to review, at least one per stratum. | M07 | OB |
| **Stratum** | A bucket of decisions sharing a `policy_type`. | M07 | OB |
| **`structured_output`** | The field holding schema-conforming data on a successful Agent SDK result. | M03 | SO |
| **Structured outputs** | Forcing a model to return data in a predefined, validated format. | M02, M03 | SO |
| **Synthesis** | Turning grouped claims into the three-section briefing. | M08 | RS |
| **Test case** | A specific input with its expected output. | M06 | EV |
| **Tolerance** | Allowed difference before values count as mismatched ($1.00 in M04; 0.01 in M07; 10% relative in M08). | M04, M07, M08 | EV |
| **`tool_use` block** | The response block containing a tool call. The structured output lives in `block.input`. | M04, M07 | SO |
| **Trajectory evaluation** | Judging the full execution path: tools, order, arguments, results. | M05, M06 | EV |
| **Two-pass tool choice** | Forced classify, then `any`-mode extract with an escape hatch. | M04 | SO |
| **`validation_history`** | List of rejected attempts with their patterns, carried on the success record. | M07 | OB |
| **Verbatim null rule** | "Return null for any field not explicitly stated in the document. Do not infer, default, or fabricate." Item 1 of the criteria. | M04 | SO |
| **Vocareum** | The course's hosted proxy and workspace provider. Keys start with `voc-`. | M01 | ENV |
| **Well-Established** | Briefing section for metrics where sources agree within tolerance (or a single uncontested source, with a badge). | M08 | RS |
| **Zod** | TypeScript schema library. `.describe()` adds field guidance; `.parse()` / `.safeParse()` validate. | M03, M06 | SO |

## Quick reference: numbers and facts

| Fact | Value |
|---|---|
| Parse-failure illustration | 95% success = 1 in 20 failing |
| Vocareum base URL | `https://claude.vocareum.com` |
| Caching costs | write ~1.25×, read ~0.1×, ~90% savings; TTL 5 min default (`"ttl":"1h"` option); prefix ≥ ~1024 tokens *(verify against current docs)* |
| Course model defaults | extractor `claude-haiku-4-5-20251001`; reviewer `claude-sonnet-4-6`; general `claude-opus-4-7` *(verify against current docs)* |
| Mortgage tolerance | $1.00, strict `>`, `round(Δ, 2)` |
| Mortgage mismatch fixture | Σ line items $9,642.17 vs. stated $10,892.17; CLI exit 1 |
| Normalization examples | "about 2,400 sq ft" → 2400 · "$485,000" → 485000.0 · "6.5%" → 0.065 |
| Policy validation order | required → ranges → consistency (tol 0.01) |
| Retry budget | `max_retries = 3` |
| Batch | 50% price, ≤ 24h, one resubmission round |
| SLA formula | `max(1, ceil(24/(sla−eta)))`; sla < eta → error; sla = eta → `ceil(24/eta)` |
| Routing threshold | confidence < 0.90 → signal |
| Spot-check size | `max(1, ceil(pct × n))` per policy type |
| Policy test progression | 13 → 24 → 36 → 45 passing |
| Agreement tolerance | `REL_TOL = 0.10` |
| Conflict example | audit 95% vs. logistics 78% on-time (not 86.5%) |
| Embedding model | `all-MiniLM-L6-v2`, ~90 MB first run |
| Project environment | Python 3.11+, ~300 MB disk, one venv per system |
| Submission | zip ≤ 500 MB (uncompressed) or public GitHub repo |
