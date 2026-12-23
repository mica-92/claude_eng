# Module 08 — Investigate Supply Chain Risk with Multi-Source Synthesis

*Course: Agent Evaluation and Observability with Claude · Program: AI Engineering with Claude*

**At a glance:** 12 pages · 0 videos (0 with transcripts) · 3 exercises · 10 checkpoints · 5 reflections · answers: all Official

> **Project system 3** in the final project ("multi-source synthesis"). Python repo, folders `01-claim-readers/`, `02-memory-briefing/`, `03-resilient-coordinator/`. This lesson has no videos in the export. Everything runs offline with recorded news fixtures.

## Contents

- [8.1 Introduction to Investigating Supply Chain Risk](#81-introduction-to-investigating-supply-chain-risk)
- [8.2 Developing Your Intuition About Conflicting Evidence](#82-developing-your-intuition-about-conflicting-evidence)
- [8.3 One Claim Format for Every Source](#83-one-claim-format-for-every-source)
- [8.4 Exercise: One Claim Format for Every Source](#84-exercise-one-claim-format-for-every-source)
- [8.5 Solution: One Claim Format for Every Source](#85-solution-one-claim-format-for-every-source)
- [8.6 From Claims to an Honest Briefing](#86-from-claims-to-an-honest-briefing)
- [8.7 Exercise: From Claims to an Honest Briefing](#87-exercise-from-claims-to-an-honest-briefing)
- [8.8 Solution: From Claims to an Honest Briefing](#88-solution-from-claims-to-an-honest-briefing)
- [8.9 When a Source Goes Dark](#89-when-a-source-goes-dark)
- [8.10 Exercise: When a Source Goes Dark](#810-exercise-when-a-source-goes-dark)
- [8.11 Solution: When a Source Goes Dark](#811-solution-when-a-source-goes-dark)
- [8.12 Supply Chain Risk Investigation Review](#812-supply-chain-risk-investigation-review)
- [Exercise & Reflection Review](#exercise--reflection-review)
- [Answer Key](#answer-key)

---

## 8.1 Introduction to Investigating Supply Chain Risk

### Your Job

A procurement lead at Meridian Components asks you a simple question:
is our key supplier slipping? You go looking and find a
mess. The supplier's own audit report says on-time delivery is 95%. Your
shipping logistics extract says 78% for the same quarter. Internal
quality records show a defect spike, and a news article
mentions a port strike.

Your job as the platform engineer is not to pick a number. It is to hand
the procurement lead a briefing they can act on: what the evidence agrees
on, where it disagrees, and what is missing. In this project you build
that system. You walk away with a working
evidence-synthesis tool, the kind data and platform teams reach
for whenever they have to combine vendor self-reports, internal
telemetry, and outside news into one decision-ready document.

In this project, you'll learn how to:

- Capture every source, whatever its format, as a dated claim that carries
  where it came from.
- Turn a pile of claims into an honest briefing that retrieves related
  evidence, annotates conflicts without picking a winner, and escalates
  on explicit criteria.
- Keep the investigation running when a source fails by propagating
  structured errors and annotating the gap instead of aborting.

By the end, you'll be able to build a production-ready multi-source
synthesis pipeline, and carry the same habits into any setting where
evidence disagrees and a wrong call does real damage: vendor risk, fraud
review, incident triage, market intelligence.

> 💭 **Reflection R8.1**
>
> Think about a decision you have seen made from more than one source of evidence, where the sources did not fully agree. A vendor's own report against your internal numbers, say, or two dashboards that told different stories.
>
> What did the people involved actually do with the disagreement? Did anyone resolve it into a single number, and what got lost when they did?
>
> *Model answer (derived) in the review section at the end of this file.*

### What You'll Build

A Python command-line tool, `supply-chain-investigate`, that reads four
differently-formatted evidence sources about a supplier, stores every
finding with its provenance, and produces an executive briefing split
into three honest sections: Well-Established, Contested, and Incomplete.
When a source is unavailable, the tool degrades gracefully and flags
high-impact gaps for a human to look at.

### How the Project Unfolds

You build the system across three exercises. Each exercise picks up where the
exercise before it left off, and each leaves the project runnable with its
tests passing.

| Exercise | What you add |
|---|---|
| 1. One Claim Format for Every Source | The `Claim` model and the four readers that turn JSON, CSV, SQLite, and news prose into one dated, provenance-carrying format. |
| 2. From Claims to an Honest Briefing | The shared vector store and the synthesis step: cross-source retrieval, conflict annotation, coverage sections, and explicit escalation. |
| 3. When a Source Goes Dark | The structured-failure path and the coordinator that recovers locally, so one unreachable source degrades the briefing instead of aborting it. |

By the end of Exercise 3 you have the full project: the same system you
saw in the video.

### What You'll Have at the End

- A runnable `supply-chain-investigate` CLI that prints a briefing for a
  supplier.
- A provenance-preserving claim model and four source readers that all
  converge on it.
- A shared vector store, a conflict-annotating synthesis step, and a
  resilient coordinator, all covered by passing tests.

### Resources

- Starter code for Exercise 1: `01-claim-readers/starter/`
- The Meridian source corpus and recorded news fixtures ship with the
  starter, so everything runs offline with no API key.

---

## 8.2 Developing Your Intuition About Conflicting Evidence

Start with the moment that makes this project interesting.

You have two credible sources reporting the same thing. The supplier's
audit says 95% on-time delivery. The shipping logistics say 78%. Same
supplier, same quarter. What should your system do?

The tempting move is to resolve it. Average the two into 86.5%. Or decide
the logistics data is "more objective" and throw the audit away. Both
moves feel like progress, because they hand back a single clean number.
But both moves quietly destroy information. The procurement lead never
learns that the supplier's self-reported number is rosier than the
shipping record. That gap is often the most useful thing in the room.

So the rule this project is built on is: **annotate, don't arbitrate.**
When sources disagree, you keep every value, attach its source and its
date, and present the disagreement plainly. You are not the judge. You
are the analyst who lays the evidence out so a human can judge well.

The same rule shows up everywhere in the system. When a news article
mentions a supplier name that could match two different companies, you do
not guess which one. You flag it and ask for an identifier. When a source
is unreachable, you do not pretend it returned nothing. You say it was
unavailable. Honest about agreement, honest about disagreement, honest
about gaps.

> 💭 **Reflection R8.2**
>
> Your system reports a metric that only a single source mentions. No other source corroborates it, but nothing contradicts it either.
>
> Where does that finding belong: with the well-established findings, with the contested ones, or with the gaps? What would you want a procurement lead to understand about it at a glance?
>
> *Model answer (derived) in the review section at the end of this file.*

---

## 8.3 One Claim Format for Every Source

Your evidence arrives in four different formats. The audit is structured
JSON. The logistics extract is a CSV of shipment rows. The quality
records live in a small SQLite table. The news is plain prose. If you let
each format flow downstream as-is, every later step has to know
about every source format, and provenance gets lost in the handoffs.

The fix is one shared format that every source converges on. Here that
format is a `Claim`: a single finding that carries its own provenance. A
claim knows what it says, what evidence backs it, which source it came
from, what date that source is good as of, and how confident the reader
was. A claim also carries a `metric_id` so that claims about the same quantity
can be grouped later, even when they come from different sources.

Two design choices make this format trustworthy:

- **Provenance is required, not optional.** A claim cannot exist without a
  `source` and a valid `source_date`. If you make the date optional, an
  undated claim eventually slips through and the briefing loses its
  temporal context. So the model enforces it: construct a claim without a
  real date and it raises before it can do any damage.
- **The reader reports outcomes as values, not exceptions.** Each reader
  returns a `ReaderResult` that says whether the read succeeded. A
  readable source that simply had nothing to report returns `ok=True`
  with an empty claim list. That is different from a source you could not
  open at all, which you'll handle later. An empty result is not a
  failure.

One more habit to name early: when a source is ambiguous, the reader
does not guess. If a news article names a supplier that could be two
different companies, the reader flags the claim with a `needs_identifier`
marker and lists the candidates, rather than silently picking one.

> 💭 **Reflection R8.3**
>
> Think about the last time you pulled data from several differently-formatted sources at once: a spreadsheet, an API response, a PDF, a database.
>
> Where did you lose track of which value came from which source, and when did that bite you later? What would have had to travel with each value to prevent it?
>
> *Model answer (derived) in the review section at the end of this file.*

### The Claim Model

Here is the format every reader produces. Notice that `source_date` is a
real date type with no default, so it is mandatory, and `confidence` is
constrained to the range 0.0 to 1.0.

```python
class Claim(BaseModel):
    model_config = ConfigDict(frozen=True)

    claim: str
    evidence: str
    source: str
    source_date: date
    confidence: float = Field(ge=0.0, le=1.0)
    metric_id: str
    value: float | None = None
    unit: str | None = None
    needs_identifier: bool = False
    candidates: tuple[str, ...] = ()
```

And here is the pattern a reader follows: open the source, map its
contents into `Claim`s, and wrap them in a `ReaderResult`. This is the
JSON audit reader, the simplest of the four.

```python
def read_audit(path: str | Path) -> ReaderResult:
    doc = json.loads(Path(path).read_text())
    report_date = date.fromisoformat(doc["report_date"])
    claims = [
        Claim(
            claim=m["statement"],
            evidence=f"{m['label']}: {m['value']} {m['unit']} ({doc['period']})",
            source="supplier_audit",
            source_date=report_date,
            confidence=0.9,
            metric_id=m["metric_id"],
            value=float(m["value"]),
            unit=m["unit"],
        )
        for m in doc["metrics"]
    ]
    return ReaderResult(source="supplier_audit", ok=True, claims=claims)
```

The CSV, SQLite, and news readers do the same job over different inputs.
The news reader is the only one that calls a language model: it hands the
article prose to an extractor that returns structured claim dicts, using
a prompt that states the goal and the output format rather than
step-by-step parsing rules.

#### ✅ Checkpoint Q8.1 (single answer)

A teammate suggests making `source_date` optional on the `Claim` model,
"so readers that can't find a date can still produce a claim." Why does
this project make `source_date` a required, validated field instead?

- **A.** So that every finding carries the temporal context the briefing depends on, and undated claims fail at construction instead of silently flowing through.
- **B.** Because Pydantic models cannot have optional fields.
- **C.** Because the date is used as the primary key in the vector store.
- **D.** To make the model run faster.

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q8.2 (single answer)

A news reader opens an article that turns out to be about
macroeconomics, with nothing relevant to your supplier. What should the
reader return?

- **A.** A successful result with an empty claim list (ok=True, claims=[]).
- **B.** A failure result, because it produced no claims.
- **C.** A claim with confidence 0.0 to represent "nothing found".
- **D.** Raise an exception so the coordinator stops.

*Answer in the Answer Key at the end of this file.*

---

## 8.4 Exercise: One Claim Format for Every Source

> Starting point: the bootstrap scaffold gives you the project skeleton,
> the Meridian source files under `data/meridian/`, the recorded news
> fixtures so you can run offline, and the CSV, JSON, and SQLite parsing
> helpers. You write the claim model and the readers.

You are the platform engineer at Meridian Components. Before you can
compare or synthesize anything, every source has to speak the same
language. In this exercise you build that language: the `Claim` model and
the four readers that turn the audit JSON, the logistics CSV, the quality
SQLite table, and the news prose into claims.

### What You'll Build

A `Claim` model that carries its own provenance, and four readers
(`read_audit`, `read_logistics`, `read_quality`, `read_news`) that all
return `ReaderResult`s of those claims.

### Requirements

- A `Claim` carries `claim`, `evidence`, `source`, `source_date` (a
  required, valid date), `confidence` (validated to the range 0.0–1.0),
  and a `metric_id`. Constructing a claim without a valid date or with an
  out-of-range confidence raises.
- All four readers return a `ReaderResult` and converge on `list[Claim]`.
  The audit reader carries the report date, the logistics reader derives
  its metrics and date from the shipment rows, the quality reader reads
  the SQLite table, and the news reader extracts claims from prose via the
  provided extractor.
- A source that is readable but has no relevant content returns `ok=True`
  with `claims == []`. This valid empty result is not an error.
- When the news extraction surfaces an ambiguous supplier match, the
  resulting claim is flagged with `needs_identifier=True` and carries the
  candidate names. The reader does not pick one.

### What This Proves

Meeting these requirements proves you can design one provenance-carrying
intermediate representation that decouples every downstream step from the
format of the original source.

### Resources

- Starter code: `01-claim-readers/starter/`
- The `# TODO:` markers in `models.py`, `readers.py`, and
  `news_extraction.py` show you every place to write code.

#### 📋 Task checklist

Work through these in order. The starter's `# TODO:` comments point you to each spot.

- [ ] Define the Claim model with required provenance and a validated confidence range.
- [ ] Implement read_audit and read_quality over the structured JSON and SQLite sources.
- [ ] Implement read_logistics, deriving the delivery metrics and date from the CSV rows.
- [ ] Implement read_news, calling the extractor and flagging ambiguous matches instead of guessing.
- [ ] Return ReaderResults that distinguish a valid empty read from a populated one.

*On completion:* Every source now speaks the same language. Run the reader tests to confirm provenance survives from each source into a uniform claim.

### Verify

From the project root:

```bash
.venv/bin/pytest tests/test_readers.py -q
```

All reader tests should pass, including the checks that every claim
carries a source and a valid date, and that the ambiguous article sets
`needs_identifier`.

### Troubleshooting

- **A `Claim` you expected to build raises a validation error.** Check the
  `source_date`. The reader must parse the source's raw date string into a
  real `date` (for example with `date.fromisoformat(...)`) before passing
  it in. A missing or malformed date is meant to raise.
- **The news reader returns nothing for the unrelated article.** That is
  correct. The extractor returns an empty list for an off-topic article,
  and the reader passes that through as a valid empty `ReaderResult`.

### Going further (optional)

The four readers repeat a similar try-to-read-then-wrap pattern. Without
breaking the tests, see if you can factor the shared "file not found"
handling so each reader focuses only on mapping its own source into claims.

---

## 8.5 Solution: One Claim Format for Every Source

### Step-by-Step Solution

**Start with the model, because everything converges on it.** The `Claim`
is a frozen Pydantic model. Two fields do the load-bearing work:
`source_date` is typed as a `date` with no default, so it is required, and
`confidence` is constrained with `Field(ge=0.0, le=1.0)`. Together they
guarantee that an undated or impossibly-confident claim cannot exist. The
`candidates` field is a tuple rather than a list, because a frozen model
has to be hashable and a list is not.

```python
class Claim(BaseModel):
    model_config = ConfigDict(frozen=True)
    claim: str
    evidence: str
    source: str
    source_date: date
    confidence: float = Field(ge=0.0, le=1.0)
    metric_id: str
    value: float | None = None
    unit: str | None = None
    needs_identifier: bool = False
    candidates: tuple[str, ...] = ()
```

**Then the readers, one per source format.** Each reader parses its input and
maps it into claims. The logistics reader is the interesting one: it does
not have pre-computed metrics, it derives them from the shipment rows.

```python
on_time = sum(1 for r in rows if r["on_time"].strip().lower() == "true")
on_time_rate = round(100.0 * on_time / len(rows), 1)
```

This is where the 78% comes from, and it is why it can honestly disagree
with the audit's self-reported 95% later.

**The news reader flags ambiguity instead of resolving it.** It calls the
extractor, then builds claims that carry the extractor's
`needs_identifier` flag and candidate list straight through:

```python
needs_identifier=bool(d.get("needs_identifier", False)),
candidates=tuple(d.get("candidates", []) or ()),
```

**And every reader returns a `ReaderResult`.** A readable-but-empty source
returns `ok=True, claims=[]`. The reader never raises to signal "nothing
found".

Compare your work to the full solution in
`01-claim-readers/solution/`.

### What You Just Proved

You built one intermediate representation every later step can rely on: whether a fact started as JSON, CSV, a database row, or a sentence in an article, it now carries its own source, date, and groupable metric. Because provenance is attached at the reader boundary and enforced by the model, provenance cannot get lost downstream — the same move you make any time you combine messy real-world sources.

#### ✅ Checkpoint Q8.3 (select all that apply)

You just built the claim model and the four readers. Which of the
following are true about the design? (Select all that apply.)

- **A.** A claim cannot be constructed without a valid source_date.
- **B.** A readable source with no relevant findings returns a successful, empty result rather than an error.
- **C.** The news reader picks the most likely supplier when a name is ambiguous.
- **D.** All four readers converge on the same Claim format.

*Answer in the Answer Key at the end of this file.*

---

## 8.6 From Claims to an Honest Briefing

You now have a pile of claims from four sources. A briefing turns that
pile into something a procurement lead can act on. It does three jobs:
find claims that are about the same thing, classify how well-supported
each one is, and present conflicts honestly.

**Finding related claims needs more than string matching.** One source
calls a metric `defect_rate` and another calls it `defect_rate_ppm`. A
plain dictionary keyed on the exact string would file those as two
unrelated metrics. So claims go into a shared vector store first. A vector
store holds each claim as a list of numbers that stands for its meaning. Each
claim is embedded from its text, and semantic search retrieves
near-neighbours across sources. Semantic search finds claims with similar
meaning, not just matching words. That is how the grouping step catches
near-duplicate metric names that mean the same thing.

**Classifying is where you hold the line on annotate, don't arbitrate.**
Group the claims by metric, then look at the values:

- Two or more sources that agree within a tolerance: **Well-Established**.
- Two or more sources that disagree: **Contested**, and you keep every
  value with its source and date. No average, no preferred source.
- A metric you expected to assess but no usable source covers:
  **Incomplete**.

Here is the case from your earlier reflection. A metric that only one
source reports is **not** Incomplete and **not** Contested. Nothing
contradicts it, so it lands in Well-Established, but it carries a "single
source only" coverage badge so the reader sees at a glance that it is not
backed up. A lone source is not a
gap. It is a finding with thin support, and the badge is how you say that
honestly.

**Escalation runs on explicit rules, never on a vibe.** A finding gets
flagged for human review when a high-impact metric is Contested, when a
high-impact metric is Incomplete, or when a claim has the
`needs_identifier` flag from an ambiguous match. Notice what is not on
that list: the model's confidence score and the sentiment of the news. A
low-confidence single-source finding does not escalate. Escalation is a
policy decision you can defend, so you write it as criteria, not read
from a number.

> 💭 **Reflection R8.4**
>
> You are about to set the rule for when two numbers "disagree." The audit says 95% and logistics says 78%, but two sources reporting 180 and 190 defects per million are probably the same finding.
>
> How would you decide where agreement ends and conflict begins? What goes wrong if your threshold is too strict, or too loose?
>
> *Model answer (derived) in the review section at the end of this file.*

### Annotate, Don't Arbitrate, in Code

Conflict detection is a simple relative-tolerance check. Values within
10% of each other are treated as agreeing; beyond that, the metric is
contested.

```python
REL_TOL = 0.10  # values within 10% are treated as agreeing

def _disagree(values: list[float]) -> bool:
    lo, hi = min(values), max(values)
    denom = max(abs(lo), abs(hi), 1e-9)
    return (hi - lo) / denom > REL_TOL
```

When a group is contested, the renderer lists every value with its
source. It never collapses the values.

```python
out.append("- Reported values by source:")
for c in numeric:
    unit = f" {c.unit}" if c.unit else ""
    out.append(f"    - {c.value}{unit} — {c.source} (as of {c.source_date})")
```

That is how both 95% and 78% end up in the briefing, each dated and
attributed, and 86.5% never appears.

#### ✅ Checkpoint Q8.4 (single answer)

The audit reports on-time delivery at 95% and the logistics extract
reports 78% for the same quarter. How should the briefing present this?

- **A.** Keep both values under Contested, each with its source and date.
- **B.** Report the average, 86.5%, as the on-time delivery rate.
- **C.** Keep only the logistics value, since shipping records are more objective than a self-report.
- **D.** Drop the metric entirely because the sources disagree.

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q8.5 (matching)

Match each metric situation to the section it belongs in.

**Section options:** `Contested` · `Incomplete` · `Well-Established`

| # | Situation | Section |
|---|---|---|
| 1 | Two sources report the metric and their values disagree well beyond the tolerance. | ______ |
| 2 | Two sources report the metric and their values agree within the tolerance. | ______ |
| 3 | A tracked metric that no available source reports. | ______ |
| 4 | Only one source reports the metric and nothing contradicts it. | ______ |

*Answer in the Answer Key at the end of this file.*

---

## 8.7 Exercise: From Claims to an Honest Briefing

> Picking up from Exercise 1: your four readers now produce uniform,
> provenance-carrying claims. This exercise turns that pile of claims into
> the briefing itself.

The procurement lead does not want a list of claims. They want a briefing
that separates what is solid from what is contested from what is missing,
and that tells them where to look first. In this exercise you build the
shared memory and the synthesis step that produce the briefing.

### What You'll Build

A `SharedMemory` vector store with semantic retrieval, and the synthesis
functions that group claims by metric, classify each group, annotate
conflicts, and assemble a three-section `Briefing` with escalation flags.

### Requirements

- `SharedMemory.add_claims` embeds each claim and stores its full
  provenance, so a retrieved claim round-trips back with its source, date,
  and confidence intact. `search` and `related_to` return claims ranked by
  semantic similarity.
- `group_by_metric` clusters claims that share a metric, and uses
  retrieval to merge near-duplicate metric names that mean the same thing.
- Classification produces exactly three sections. A contested group keeps
  **every** conflicting value with its source and date and emits no
  averaged or single resolved value. A single-source finding is
  Well-Established with a "single source only" badge.
- Content renders appropriately: logistics as a Markdown table, news as
  prose, metric comparisons as a structured list.
- Escalation fires only on the explicit criteria (high-impact Contested,
  high-impact Incomplete, or `needs_identifier`), never on confidence or
  sentiment.

### What This Proves

Meeting these requirements proves you can synthesize disagreeing evidence
into a coverage-honest briefing without ever crossing the line into
arbitrating the answer.

### Resources

- Starter code: `02-memory-briefing/starter/`
- The `# TODO:` markers in `memory.py` and `synthesis.py` mark every spot
  to write code.

#### 📋 Task checklist

Build the store first, then the synthesis that reads from it.

- [ ] Implement add_claims so each claim is embedded and its provenance stored as metadata.
- [ ] Implement search and related_to for semantic cross-source retrieval.
- [ ] Group claims by metric, merging near-duplicate metric names via retrieval.
- [ ] Classify each group into Well-Established, Contested, or Incomplete, keeping every conflicting value.
- [ ] Render each content type appropriately and flag escalations by the explicit criteria.

*On completion:* You now produce the briefing the procurement lead actually asked for. Run the memory and synthesis tests to confirm provenance round-trips and conflicts stay annotated.

### Verify

From the project root:

```bash
.venv/bin/pytest tests/test_memory.py tests/test_synthesis.py -q
```

These confirm that retrieval surfaces cross-source claims, that both 95%
and 78% appear under Contested with no average, and that escalation
ignores the confidence score.

### Troubleshooting

- **The first run hangs for a while before any test passes.** The first
  time you construct a `SharedMemory`, the local embedding model
  (`all-MiniLM-L6-v2`, about 90 MB) downloads to your machine. "Local"
  does not mean instant on the first run. It is cached afterward, so later
  runs are fast. Let the first one finish.
- **A second `SharedMemory` raises "Collection already exists".** The
  in-process Chroma client keeps one system per process, so two stores
  that share a fixed collection name collide. Give each store instance a
  unique collection name.
- **A retrieved claim comes back missing its date or confidence.** Store
  the full claim in metadata as JSON and rehydrate it on retrieval. Chroma
  metadata values can only be simple scalars, so the date has to be stored
  as a string, not a `date` object.

### Going further (optional)

The 10% relative tolerance for "agreement" is a policy choice. Try a
stricter and a looser tolerance and watch which metrics move between
Well-Established and Contested. Where would you set it for a real
procurement decision, and why?

---

## 8.8 Solution: From Claims to an Honest Briefing

### Step-by-Step Solution

**Shared memory stores provenance, not just text.** `add_claims` embeds
each claim's text for semantic search, but it also serializes the whole
claim into metadata as JSON. Chroma metadata only accepts simple scalars,
so the date is stored as an ISO string. On retrieval the claim is
rehydrated from that JSON, so source, date, and confidence come back
intact.

```python
metas.append({
    "source": c.source,
    "metric_id": c.metric_id,
    "source_date": c.source_date.isoformat(),
    "confidence": c.confidence,
    "claim_json": c.model_dump_json(),
})
```

Each store also uses a unique collection name per instance, because the
in-process client keeps one system per process and a fixed name would
collide.

**Grouping leans on retrieval for the hard cases.** Exact metric matches
always group. Then, for each claim, `related_to` pulls its semantic
neighbours, and two claims merge when their metric names share at least
two tokens. That is what unifies `defect_rate` and `defect_rate_ppm`
without hard-coding either name.

**Classification keeps disagreement visible.** A group with two or more
disagreeing numeric values is Contested and every value is rendered with
its attribution. A single source is Well-Established with a "single source
only" badge. Tracked metrics with no source become Incomplete.

**Escalation is a short, explicit rule set:**

```python
if any(c.needs_identifier for c in claims):
    return True, "ambiguous supplier identity — request an identifier"
if metric_id in HIGH_IMPACT and classification == CONTESTED:
    return True, "high-impact metric is contested across sources"
if metric_id in HIGH_IMPACT and classification == INCOMPLETE:
    return True, "high-impact metric has no usable source"
return False, ""
```

Nowhere does it read `confidence`. Compare your work to the full solution
in `02-memory-briefing/solution/`.

### What You Just Proved

You turned disagreeing evidence into a briefing that is honest three ways at once: it corroborates with semantic retrieval rather than string matching, keeps every conflicting value instead of resolving it, and escalates on rules a human can audit instead of a model's confidence. That is what makes the output decision-ready — a procurement lead can trust both what the briefing asserts and what it admits it does not know.

#### ✅ Checkpoint Q8.6 (select all that apply)

Which design decisions keep this briefing honest? (Select all that apply.)

- **A.** Storing the full claim as JSON metadata so provenance round-trips on retrieval.
- **B.** Escalating whenever a claim's confidence score is low.
- **C.** Preserving every conflicting value with its source and date.
- **D.** Using semantic retrieval so near-duplicate metric names group together.

*Answer in the Answer Key at the end of this file.*

---

## 8.9 When a Source Goes Dark

Real investigations run on imperfect inputs. The logistics extract times
out. The quality database is locked. A news URL stops resolving. The
question is what your system does when that happens. The wrong answer is
to let one unreachable source throw an exception that aborts the whole
run, so the procurement lead gets nothing instead of a partial picture.

The principle here is **errors are values, not exceptions** at the source
boundary. A reader that hits trouble does not raise. It returns a
`ReaderResult` with `ok=False` and a structured `FailureContext` that
records the failure type, what was attempted, any partial results gathered
before the failure, and alternative approaches. The coordinator reads that
result and recovers locally: it proceeds on the sources that did work,
annotates the gap in the briefing, and only ever vectorizes successful
claims so the store never fills with non-findings.

One point surprises people. When
the logistics source times out, not every logistics metric vanishes from
the briefing. A metric that **only** logistics reports, like the late
shipment count, becomes an Incomplete gap that cites the timeout. But a
metric that the audit also reports, like on-time delivery, does not
disappear. It simply degrades to single-source coverage. The gap is
scoped to what the failed source alone provided, not to everything it
touched.

This is also where the empty-versus-failure distinction from Exercise 1
pays off. A source that was readable but had nothing to say does
not create a gap. A source that could not be read does. Treating those two
the same would either invent gaps that are not real or hide gaps that
are.

> 💭 **Reflection R8.5**
>
> Think about a pipeline you have used that reads from several sources at once. The last time one of those sources was down, what did the whole pipeline do: hand you partial results, crash, or go silent?
>
> Which of those would you have wanted as the consumer, and what would the pipeline have needed to tell you to make a partial result trustworthy?
>
> *Model answer (derived) in the review section at the end of this file.*

### Recovery in Code

The logistics reader simulates a timeout by returning partial results
inside a `FailureContext`, rather than raising.

```python
if fail_after is not None and fail_after < len(rows):
    partial = _logistics_claims(rows[:fail_after]) if fail_after > 0 else []
    return ReaderResult(
        source=LOGISTICS,
        ok=False,
        error=FailureContext(
            failure_type="timeout",
            attempted=f"read {len(rows)} shipment rows from {path}",
            partial_results=partial,
            alternatives=["retry the 3PL extract",
                          "proceed with available sources and annotate the gap"],
        ),
    )
```

The coordinator then keeps only successful claims, records which sources
were unavailable, and maps a failed source's exclusive metrics to gaps:

```python
ok_claims = [c for r in results if r.ok for c in r.claims]
for r in results:
    if r.ok or r.error is None:
        continue
    unavailable_sources.append(f"{r.source} unavailable ({r.error.failure_type})")
    for metric_id in EXCLUSIVE_METRICS.get(r.source, ()):
        if metric_id not in present:
            unavailable[metric_id] = f"{r.error.failure_type} reading {r.source}"
```

#### ✅ Checkpoint Q8.7 (single answer)

The logistics source times out mid-read. The audit also reports on-time
delivery, but only logistics reports the late shipment count. After
recovery, what does the briefing show?

- **A.** Late shipment count becomes an Incomplete gap; on-time delivery survives on the audit as single-source coverage.
- **B.** Every metric logistics touched is dropped from the briefing.
- **C.** The whole investigation aborts because a source failed.
- **D.** The partial logistics results are vectorized and used anyway.

*Answer in the Answer Key at the end of this file.*

---

## 8.10 Exercise: When a Source Goes Dark

> Picking up from Exercise 2: you can build the briefing when every source
> cooperates. This exercise makes the investigation survive a source that
> does not, and wires the whole pipeline together.

A source will fail in production. Your final job is to make that a managed
event instead of a crash. In this exercise you give the logistics reader a
structured failure path and write the coordinator that runs every reader,
recovers from failures locally, and builds the briefing either way.

### What You'll Build

The timeout path in `read_logistics` that returns partial results inside a
`FailureContext`, and the `investigate` coordinator that sequences the
readers, recovers from failures, annotates gaps, and writes only
successful claims to shared memory.

### Requirements

- When the logistics source times out, the reader returns `ok=False` with
  a populated `FailureContext` (failure type, what was attempted, partial
  results, alternatives). It does not raise.
- A single source failure never aborts the run. The coordinator still
  executes the other readers and produces a briefing.
- A failed source's exclusive metric is reported under Incomplete, citing
  the failure. A metric another source also reports degrades to
  single-source instead of vanishing.
- Only successful claims are written to shared memory. Partial results from
  a failed read are not vectorized.
- The briefing states which sources were unavailable.

### What This Proves

Meeting these requirements proves you can propagate structured errors and
recover locally, so one unreachable source degrades the briefing instead
of destroying it.

### Resources

- Starter code: `03-resilient-coordinator/starter/`
- The `# TODO:` markers in `readers.py` (the timeout path) and
  `coordinator.py` mark every spot to write code.

#### 📋 Task checklist

Give the reader a failure path, then write the coordinator that handles it.

- [ ] Add the timeout path to read_logistics that returns partial results in a FailureContext.
- [ ] Write investigate to run every reader in sequence and collect successful claims.
- [ ] Build the unavailable-source annotations from any failed reader results.
- [ ] Write only successful claims to shared memory, then assemble the briefing with gap annotations.

*On completion:* The investigation now survives a failing source. Run the full test suite to confirm the whole pipeline holds together, with a timeout and without.

### Verify

From the project root, run the full suite, since this exercise completes
the project:

```bash
.venv/bin/pytest tests/ -q
```

Then watch the recovery happen end to end:

```bash
.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout
```

The briefing should still print, with the logistics-only metric under
Incomplete and a note that logistics was unavailable.

### Troubleshooting

- **A timeout aborts the run instead of degrading it.** The reader must
  return a `ReaderResult` with `ok=False`, not raise. The coordinator
  recovers from a value it receives, not from an exception it has to
  catch.
- **A metric you expected to keep disappears after the timeout.** Only
  metrics the failed source alone provides should become gaps. Check that
  you build the gap set from the source's exclusive metrics, and only for
  metrics no surviving source reported.

### Going further (optional)

The coordinator runs the readers in sequence. If these were real network
sources, which parts could run concurrently, and what would you have to be
careful about when writing their results into the one shared store?

---

## 8.11 Solution: When a Source Goes Dark

### Step-by-Step Solution

**The reader returns its failure as a value.** When `fail_after` is set
and the row count exceeds it, `read_logistics` computes whatever partial
results it managed to gather and packs them into a `FailureContext`
alongside the failure type and alternatives. It returns `ok=False`. It
never raises, so nothing upstream has to wrap it in a try/except.

**The coordinator recovers locally.** It runs all four readers, then keeps
only the claims from successful reads:

```python
ok_claims = [c for r in results if r.ok for c in r.claims]
```

For each failed reader it records an "unavailable" note, and it maps the
source's exclusive metrics to gaps, but only for metrics no surviving
source reported. That is the rule that keeps on-time delivery alive (the
audit still has it) while turning the late shipment count into an
Incomplete gap.

```python
for metric_id in EXCLUSIVE_METRICS.get(r.source, ()):
    if metric_id not in present:
        unavailable[metric_id] = f"{r.error.failure_type} reading {r.source}"
```

**Only successful claims reach the store.** `mem.add_claims(ok_claims)`
runs on the filtered list, so partial results from a failed read are never
vectorized and the store stays clean.

Compare your work to the full solution in
`03-resilient-coordinator/solution/`. This is the complete
project: running `pytest tests/` should now pass the whole suite.

### What You Just Proved

You made failure a structured value instead of a crash: a source can go dark and the procurement lead still gets a briefing, one explicit about what it could not reach and careful not to invent gaps that are not real. Treating errors as values, recovering locally, and scoping gaps to exactly what was lost is what separates a demo from a tool people can rely on when the inputs break.

#### ✅ Checkpoint Q8.8 (select all that apply)

Your finished coordinator handles a logistics timeout. Which behaviors
are correct? (Select all that apply.)

- **A.** The reader returns ok=False with a FailureContext rather than raising.
- **B.** The run continues and still produces a briefing.
- **C.** Partial results from the failed read are added to the vector store.
- **D.** A metric the audit also reports survives as single-source rather than becoming a gap.

*Answer in the Answer Key at the end of this file.*

---

## 8.12 Supply Chain Risk Investigation Review

You started with four sources that disagreed and a procurement lead who
needed an answer. You finished with a working system that gives them an
honest one. Look back at what you built and proved you can do:

- **One claim format for every source.** You designed a provenance-carrying
  claim with a required date, and wrote four readers that converge on it,
  so no source-specific format leaks downstream and an empty read is never
  confused with a failure.
- **An honest briefing from a pile of claims.** You stood up a vector
  store for cross-source retrieval, then synthesized a three-section
  briefing that annotates conflicts instead of arbitrating them and
  escalates on explicit criteria rather than a confidence score.
- **Resilience when a source goes dark.** You made failure a structured
  value and wrote a coordinator that recovers locally, scoping each gap to
  exactly what was lost so one unreachable source degrades the briefing
  instead of destroying it.

The through-line is restraint. The system is most useful exactly where
it refuses to overstep: it does not average away a disagreement, it does
not guess an ambiguous identity, and it does not hide a gap. That is the
habit to carry into any system that has to act on messy, partial,
real-world evidence.

#### ✅ Checkpoint Q8.9 (single answer)

Across the whole project, what is the single principle that decides how
the system handles disagreement, ambiguity, and missing data?

- **A.** Lay the evidence out honestly and leave the judgment to a human, rather than resolving it automatically.
- **B.** Always choose the source with the highest confidence score.
- **C.** Average conflicting values to produce a single clean number.
- **D.** Drop any metric that is uncertain or contested.

*Answer in the Answer Key at the end of this file.*

#### ✅ Checkpoint Q8.10 (single answer)

You are extending the system with a fifth source whose API is flaky. To
stay consistent with the architecture you built, how should its reader
report a connection failure?

- **A.** Return a ReaderResult with ok=False and a structured FailureContext.
- **B.** Raise an exception so the coordinator knows something went wrong.
- **C.** Return an empty successful result (ok=True, claims=[]).
- **D.** Retry silently forever until it connects.

*Answer in the Answer Key at the end of this file.*

---

## Exercise & Reflection Review

Three exercises build `supply-chain-investigate`. The export doesn't give exact test counts for this system; the pages only say all tests should pass.

### Exercise 1 — One Claim Format for Every Source (`01-claim-readers/starter/`)

**Goal.** Build the `Claim` model plus `read_audit`, `read_logistics`, `read_quality`, and `read_news`, each returning a `ReaderResult`.

**Steps and why:**

1. **`Claim` is a frozen Pydantic model:**
   - `source_date: date` has no default, so it is required;
   - `confidence: float = Field(ge=0.0, le=1.0)`;
   - `candidates` is a tuple, because frozen models must be hashable.
   - *Why:* an undated or impossible claim cannot exist, so provenance can't get lost downstream.
2. **Each reader maps its own format** into claims:
   - audit JSON uses the report date;
   - logistics CSV *derives* on-time rate and date from the rows (that is where 78% comes from);
   - quality reads SQLite;
   - news calls the provided extractor.
3. **An empty but readable source returns `ok=True, claims=[]`.**
   - *Why:* "nothing to report" is not a failure, and Exercise 3 depends on that distinction.
4. **Ambiguous supplier matches** pass `needs_identifier=True` and the `candidates` through. The reader never picks one.

**Verify.** `.venv/bin/pytest tests/test_readers.py -q` → all reader tests pass.

**Common bugs:**

- Validation error building a `Claim` → parse dates with `date.fromisoformat(...)` first.
- News returns nothing for the off-topic article → that is correct.

### Exercise 2 — From Claims to an Honest Briefing (`02-memory-briefing/starter/`)

**Goal.** Build the `SharedMemory` vector store (`add_claims`, `search`, `related_to`) and the synthesis step (group → classify → render → escalate).

**Steps and why:**

1. **Embed each claim and store the full claim as JSON metadata**, with the date as an ISO string (Chroma metadata accepts only scalars). Rehydrate on retrieval so provenance round-trips.
2. **Group by exact metric, then merge semantic neighbours** whose metric names share at least two tokens (`defect_rate` ≈ `defect_rate_ppm`).
   - *Why:* string matching alone misses near-duplicate names.
3. **Classify:**
   - 2+ sources agree within `REL_TOL = 0.10` → Well-Established;
   - they disagree → Contested, **keeping every value with source and date**, with no average;
   - a single source → Well-Established with a "single source only" badge;
   - a tracked metric with no source → Incomplete.
4. **Render:** logistics as a Markdown table, news as prose, comparisons as a list.
5. **Escalate only on:** `needs_identifier`, a high-impact Contested metric, or a high-impact Incomplete metric. **Never** on confidence or sentiment.

**Verify.** `.venv/bin/pytest tests/test_memory.py tests/test_synthesis.py -q`. The tests check that 95% and 78% both appear under Contested with no average.

**Common bugs:**

| Symptom | Fix |
|---|---|
| First run "hangs" | The ~90 MB `all-MiniLM-L6-v2` model is downloading. Let it finish. |
| "Collection already exists" | Use a unique collection name per instance. |
| Claim comes back without date/confidence | Store the whole claim as JSON metadata. |

### Exercise 3 — When a Source Goes Dark (`03-resilient-coordinator/starter/`)

**Goal.** Add the timeout path to `read_logistics` and write the `investigate` coordinator.

**Steps and why:**

1. **On timeout, return `ok=False`** with a `FailureContext` containing: failure type, what was attempted, partial results, and alternatives.
   - *Why:* errors are values. The coordinator recovers from what it receives, so no try/except is needed.
2. **The coordinator runs all four readers**, then keeps only successful claims: `ok_claims = [c for r in results if r.ok for c in r.claims]`. Only these are written to memory, so partial results are never vectorized.
3. **For each failed source:**
   - record "`<source>` unavailable (`<type>`)";
   - turn its **exclusive** metrics into Incomplete gaps, but only where no surviving source reports the metric.
   - Result: late-shipment count → Incomplete; on-time delivery → single-source (audit).

**Verify.**

```bash
.venv/bin/pytest tests/ -q
.venv/bin/supply-chain-investigate meridian --offline --simulate-timeout
```

The briefing should still print, with logistics marked unavailable.

**Common bugs:**

- The run aborts → the reader raised instead of returning a value.
- A metric vanishes → you built gaps from all of the source's metrics instead of its exclusive ones.

**Connection to the final project.** This is **System 3**. You'll run `--offline` and `--offline --simulate-timeout`. Your brief must quote one conflicting pair from **your** briefing (the course expects the on-time conflict, about 95% vs. about 78%) and explain "annotate, don't arbitrate." The perturbation starter is to compare the Incomplete section with and without the timeout.

### Reflection prompts — model answers

**R8.1** (page 8.1): *Think about a decision you have seen made from more than one source of evidence, where the sources did not fully agree. A vendor's own report against your internal numbers, say, or two dashboards that told different stories. What did the people involved actually do with the disagreement? Did anyone resolve it into a single number, and what got lost when they did?*

**Derived answer:** Often people collapse the disagreement: they average the numbers or pick the source they trust more, so the decision-maker sees one clean figure. What gets lost is the disagreement itself, and that is often the most useful signal. In the course's example, a supplier's self-reported 95% against shipping data showing 78% suggests the supplier's report is optimistic. The lesson's alternative is "annotate, don't arbitrate": keep both values, each with its source and date, and let the human judge.

**R8.2** (page 8.2): *Your system reports a metric that only a single source mentions. No other source corroborates it, but nothing contradicts it either. Where does that finding belong: with the well-established findings, with the contested ones, or with the gaps? What would you want a procurement lead to understand about it at a glance?*

**Derived answer:** In Well-Established, but with a visible "single source only" badge. Nothing contradicts it, so it isn't Contested, and a source does cover it, so it isn't Incomplete (a gap). The procurement lead should understand at a glance that the finding is uncontested but has thin support: it rests on one source and hasn't been corroborated.

**R8.3** (page 8.3): *Think about the last time you pulled data from several differently-formatted sources at once: a spreadsheet, an API response, a PDF, a database. Where did you lose track of which value came from which source, and when did that bite you later? What would have had to travel with each value to prevent it?*

**Derived answer:** Provenance usually gets lost at the handoffs, when values from a spreadsheet, an API, and a PDF are copied into one table or merged by name, and the "where from / as of when" columns are dropped. It bites later, when two numbers disagree and nobody can say which came from where or how current each was. To prevent that, each value has to carry its source, its as-of date, a confidence, and a shared metric identifier for grouping. That is exactly the `Claim` model, with the date made mandatory.

**R8.4** (page 8.6): *You are about to set the rule for when two numbers "disagree." The audit says 95% and logistics says 78%, but two sources reporting 180 and 190 defects per million are probably the same finding. How would you decide where agreement ends and conflict begins? What goes wrong if your threshold is too strict, or too loose?*

**Derived answer:** Use a relative tolerance: compare the spread to the size of the values. The course uses 10% (`REL_TOL = 0.10`). By that rule, 180 vs. 190 ppm agrees (about a 5% spread), while 95% vs. 78% conflicts (about an 18% spread).

- **Too strict:** normal noise and rounding make most metrics look Contested, escalations multiply, and real conflicts get lost in the noise.
- **Too loose:** real disagreements are reported as Well-Established, and the briefing hides exactly the gaps a decision-maker needs to see.

The threshold is a policy choice. It should be set per decision context and stated openly.

**R8.5** (page 8.9): *Think about a pipeline you have used that reads from several sources at once. The last time one of those sources was down, what did the whole pipeline do: hand you partial results, crash, or go silent? Which of those would you have wanted as the consumer, and what would the pipeline have needed to tell you to make a partial result trustworthy?*

**Derived answer:** Many pipelines either crash on the first failed source or silently treat it as "no data," which looks like an empty result. As a consumer, partial results are usually most useful, but only if the pipeline says plainly:

- which source was unavailable, and why;
- which findings are affected (gaps limited to what only that source provided);
- which findings rest on fewer sources than usual.

That is the course's design: failures are returned as structured values with context, the coordinator recovers locally, and the briefing annotates the gap instead of aborting or pretending.

---

## Answer Key

All answers below are **Official**: they come from the answer flags (`is_correct` / `correct_answer`) in the quiz data of the export.

| # | Page | Type | Question (short) | Answer | Status |
|---|---|---|---|---|---|
| Q8.1 | 8.3 | Single | Why is `source_date` a required, validated field instead of optional? | A | Official |
| Q8.2 | 8.3 | Single | What should the reader return? | A | Official |
| Q8.3 | 8.5 | Multi | You just built the claim model and the four readers. Which of the following are true about the design? | A, B, D | Official |
| Q8.4 | 8.6 | Single | How should the briefing present this? | A | Official |
| Q8.5 | 8.6 | Matching | Match each metric situation to the section it belongs in. | 1→Contested; 2→Well-Established; 3→Incomplete; 4→Well-Established | Official |
| Q8.6 | 8.8 | Multi | Which design decisions keep this briefing honest? | A, C, D | Official |
| Q8.7 | 8.9 | Single | After recovery, what does the briefing show? | A | Official |
| Q8.8 | 8.11 | Multi | Your finished coordinator handles a logistics timeout. Which behaviors are correct? | A, B, D | Official |
| Q8.9 | 8.12 | Single | Across the whole project, what is the single principle that decides how the system handles disagreement, ambiguity, and missing data? | A | Official |
| Q8.10 | 8.12 | Single | To stay consistent with the architecture you built, how should its reader report a connection failure? | A | Official |

### Official feedback for every option

**Q8.1** — A teammate suggests making `source_date` optional on the `Claim` model, "so readers that can't find a date can still produce a claim." Why does this project make `source_date` a required, validated field instead?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | So that every finding carries the temporal context the briefing depends on, and undated claims fail at construction instead of silently flowing through. | ✅ | *(no feedback text in quiz data)* |
| B | Because Pydantic models cannot have optional fields. | — | Pydantic supports optional fields fine. The reason is about data integrity, not a framework limitation. |
| C | Because the date is used as the primary key in the vector store. | — | The claim id is derived from source, metric, and text, not the date. The date matters for temporal context in the briefing. |
| D | To make the model run faster. | — | Required fields are about correctness, not performance. |

**Q8.2** — A news reader opens an article that turns out to be about macroeconomics, with nothing relevant to your supplier. What should the reader return?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | A successful result with an empty claim list (ok=True, claims=[]). | ✅ | *(no feedback text in quiz data)* |
| B | A failure result, because it produced no claims. | — | Producing no claims is not a failure. The reader read the source fine; it just found nothing relevant. Reserve failure for a source you cannot access. |
| C | A claim with confidence 0.0 to represent "nothing found". | — | Fabricating a zero-confidence claim invents a finding that does not exist. Return an empty, successful result instead. |
| D | Raise an exception so the coordinator stops. | — | Readers report outcomes as values, not exceptions, and an empty read is a perfectly normal outcome. |

**Q8.3** — You just built the claim model and the four readers. Which of the following are true about the design? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | A claim cannot be constructed without a valid source_date. | ✅ | Correct. The source_date field is required and validated. |
| B | A readable source with no relevant findings returns a successful, empty result rather than an error. | ✅ | Correct. That is the valid empty result, distinct from an access failure. |
| C | The news reader picks the most likely supplier when a name is ambiguous. | — | It does the opposite. It flags the ambiguity with needs_identifier and lists candidates instead of guessing. |
| D | All four readers converge on the same Claim format. | ✅ | Correct. That convergence is the whole point of the intermediate representation. |

**Q8.4** — The audit reports on-time delivery at 95% and the logistics extract reports 78% for the same quarter. How should the briefing present this?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Keep both values under Contested, each with its source and date. | ✅ | *(no feedback text in quiz data)* |
| B | Report the average, 86.5%, as the on-time delivery rate. | — | Averaging destroys the disagreement, which is often the most useful signal. The system annotates, it does not arbitrate. |
| C | Keep only the logistics value, since shipping records are more objective than a self-report. | — | Picking a "preferred source" is still arbitrating. Keep both and let the human weigh them. |
| D | Drop the metric entirely because the sources disagree. | — | A disagreement is a finding, not a reason to hide the metric. Surface it as Contested. |

**Q8.5** — Match each metric situation to the section it belongs in.

| # | Item | Correct match | Official feedback |
|---|---|---|---|
| 1 | Two sources report the metric and their values disagree well beyond the tolerance. | **Contested** | Disagreeing sources make a metric Contested. |
| 2 | Two sources report the metric and their values agree within the tolerance. | **Well-Established** | Agreement across sources makes a metric Well-Established. |
| 3 | A tracked metric that no available source reports. | **Incomplete** | A metric with no usable source is an Incomplete gap. |
| 4 | Only one source reports the metric and nothing contradicts it. | **Well-Established** | A single uncorroborated source is Well-Established with a "single source only" badge, not a gap. |

**Q8.6** — Which design decisions keep this briefing honest? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Storing the full claim as JSON metadata so provenance round-trips on retrieval. | ✅ | Correct. That is how source, date, and confidence survive the trip through the vector store. |
| B | Escalating whenever a claim's confidence score is low. | — | Escalation never reads confidence. It fires on explicit criteria like a high-impact contested metric. |
| C | Preserving every conflicting value with its source and date. | ✅ | Correct. Annotate, don't arbitrate. |
| D | Using semantic retrieval so near-duplicate metric names group together. | ✅ | Correct. That is what catches defect_rate versus defect_rate_ppm. |

**Q8.7** — The logistics source times out mid-read. The audit also reports on-time delivery, but only logistics reports the late shipment count. After recovery, what does the briefing show?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Late shipment count becomes an Incomplete gap; on-time delivery survives on the audit as single-source coverage. | ✅ | *(no feedback text in quiz data)* |
| B | Every metric logistics touched is dropped from the briefing. | — | Only the metrics logistics alone provided become gaps. Metrics another source also reports just degrade to single-source. |
| C | The whole investigation aborts because a source failed. | — | Local recovery means one source failing never aborts the run. The coordinator proceeds and annotates the gap. |
| D | The partial logistics results are vectorized and used anyway. | — | Only successful claims are vectorized. Partial results from a failed read are not added to the store. |

**Q8.8** — Your finished coordinator handles a logistics timeout. Which behaviors are correct? (Select all that apply.)

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | The reader returns ok=False with a FailureContext rather than raising. | ✅ | Correct. Errors are values at the source boundary. |
| B | The run continues and still produces a briefing. | ✅ | Correct. Local recovery means one failure never aborts the investigation. |
| C | Partial results from the failed read are added to the vector store. | — | Only successful claims are vectorized. Partial results are not added. |
| D | A metric the audit also reports survives as single-source rather than becoming a gap. | ✅ | Correct. Only the failed source's exclusive metrics become gaps. |

**Q8.9** — Across the whole project, what is the single principle that decides how the system handles disagreement, ambiguity, and missing data?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Lay the evidence out honestly and leave the judgment to a human, rather than resolving it automatically. | ✅ | *(no feedback text in quiz data)* |
| B | Always choose the source with the highest confidence score. | — | The system never resolves disagreements by confidence. It annotates them and escalates on explicit criteria. |
| C | Average conflicting values to produce a single clean number. | — | Averaging is exactly what the system refuses to do, because it destroys the disagreement. |
| D | Drop any metric that is uncertain or contested. | — | Uncertain and contested findings are surfaced with badges and sections, not dropped. |

**Q8.10** — You are extending the system with a fifth source whose API is flaky. To stay consistent with the architecture you built, how should its reader report a connection failure?

| Opt | Option | Correct? | Official feedback |
|---|---|---|---|
| A | Return a ReaderResult with ok=False and a structured FailureContext. | ✅ | *(no feedback text in quiz data)* |
| B | Raise an exception so the coordinator knows something went wrong. | — | Raising breaks the errors-as-values contract and risks aborting the run. Return a failure result instead. |
| C | Return an empty successful result (ok=True, claims=[]). | — | That is a valid empty result, which means "readable but nothing to report". A connection failure is an access failure, not an empty read. |
| D | Retry silently forever until it connects. | — | Blocking the whole investigation on one flaky source is the fragility the architecture is designed to avoid. |
