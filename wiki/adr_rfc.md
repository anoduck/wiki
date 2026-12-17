```text
#     _    ____  ____                    _   ____  _____ ____
#    / \  |  _ \|  _ \    __ _ _ __   __| | |  _ \|  ___/ ___|
#   / _ \ | | | | |_) |  / _` | '_ \ / _` | | |_) | |_ | |
#  / ___ \| |_| |  _ <  | (_| | | | | (_| | |  _ <|  _|| |___
# /_/   \_\____/|_| \_\  \__,_|_| |_|\__,_| |_| \_\_|   \____|
```

Architectual Decision Records and Request For Comments
=======================================================

> The most important thing about ADRs and RFCs is what makes them different, and when their use is
> appropraite. While most of us have heard of RFCs, ADRs are more commonly applicable, and do not require
> communal concensus. ADRs record a decision that was made, sets a standard, or defines a precedence. RFCs
> record communal concensus toward change.

## ADR vs. RFC — What They Are and What Distinguishes Them

> **Summary:** Architecture Decision Records (ADRs) and Requests for Comments (RFCs) are both lightweight engineering communication artifacts, but they answer different questions: an ADR captures a **decision already made** and why; an RFC is a **proposal circulated for review** before anything is decided.

---

### What is an ADR?

An **Architecture Decision Record** is a short document that records one significant architectural decision: what was decided, why, and what the consequences are. The practice was popularized by Michael Nygard in his 2011 article *"Documenting Architecture Decisions"* and is the core of practices such as the lightweight ADR method (MADR, the *Architecture Decision Records* effort of the Eindhoven group).

Key properties:

- **One decision per record.** Each ADR covers a single, discrete choice (e.g. "We will use PostgreSQL as our primary datastore").
- **Immutable by design.** Once accepted, an ADR is not edited. If the decision is later revisited, you write a *new* ADR that supersedes the old one (the old one is marked *Superseded by ADR-0017*).
- **Numbered and accumulated.** Files conventionally live in a repository (`doc/adr/0001-record-architecture-decisions.md`) so the decision history evolves alongside the code.
- **Short.** Nygard's template is famously terse: Title, Date, Status, Context, Decision, Consequences. MADR extends it with decision drivers, considered options, and links.

#### Common ADR statuses

| Status | Meaning |
|---|---|
| Proposed | Written, awaiting agreement |
| Accepted | Agreed, current guidance |
| Superseded | Replaced by a later ADR (kept for the record) |
| Deprecated / Rejected | Withdrawn before acceptance |

#### Minimal ADR template (Nygard style)

```markdown
# 7. Use Kafka for event streaming

Date: 2026-05-14

## Status
Accepted

## Context
We need to distribute domain events to multiple downstream services
with ordering guarantees and replayability. RabbitMQ streams and
Kafka were both evaluated; throughput measurements and the ecosystem
of connectors favored Kafka.

## Decision
We will use Kafka (self-hosted, 3-broker cluster) as the event bus
for all inter-service domain events.

## Consequences
+ Replayable event log; proven ecosystem.
− New operational burden (cluster ops, consumer lag monitoring).
− At-least-once delivery: all consumers must be idempotent.
```

### What is an RFC?

**Request for Comments** originally denotes the IETF's process for specifying Internet standards (the famous numbered RFC series, running since 1969), but the term is also widely used internally by companies (Google's design docs / RFC culture, Rust's now-retired RFC process, Ember RFCs, etc.) for a formal **proposal document circulated for review and discussion before a decision is made**.

Key properties of an internal RFC process:

- **Proposal, not verdict.** An RFC starts life as an *open question*: "Here is a problem, here is my suggested solution — poke holes in it."
- **Iterative.** RFCs are expected to be revised during review. Discussion is a feature, not noise.
- **Centrally collected.** RFCs typically live in a shared repo or document store and are indexed by number.
- **Explicit review/approval mechanics.** Deadlines for comments, designated reviewers or area owners, and a defined terminal state (accepted / rejected / withdrawn).
- **Broad scope.** Not just architecture: process changes, product features, API designs, standards proposals.

#### Typical internal RFC structure

```
Title, Author(s), Status, Review deadline
Summary
Problem statement / Motivation
Goals and non-goals
Detailed design
Alternatives considered
Drawbacks, risks, mitigation
Open questions
Rollout / migration plan
Appendix: prior art, benchmarks, references
```

### What distinguishes them?

| Dimension | ADR | RFC |
|---|---|---|
| **Fundamental question** | "What did we decide, and why?" | "Should we do this? What am I missing?" |
| **Point in lifecycle** | Captures the *end* of a decision process | Sits at the *beginning/middle*, driving discussion |
| **Mutability** | Effectively immutable; changes spawn a successor | Iterated and revised freely during review |
| **Scope** | Narrow: one decision | Broad: designs, processes, specs, features |
| **Audience** | Future engineers (including future you) | Current stakeholders and reviewers |
| **Authorship flow** | Usually written after alignment, recording the outcome | Written to *seek* alignment |
| **Terminology lineage** | Documented engineering practice (Nygard, 2011) | IETF standards process (since 1969), adopted into industry |
| **Typical length** | One page | Several pages to dozens |
| **Failure mode** | Loses value if kept secret from contributors; "ADRs nobody reads" | Loses value if comments are ignored and decisions happen in DMs anyway |

#### They complement, not compete

In mature organizations the two chain together:

1. A problem surfaces → someone drafts an **RFC**.
2. Review happens; alternatives are weighed; rough consensus emerges.
3. The outcome is distilled into an **ADR** ("Accepted — we chose X because Y") that becomes durable, searchable history.
4. Six months later, circumstances change → a new RFC → a superseding ADR.

Teams that conflate the two usually suffer in one of two directions: writing heavyweight "RFCs" for trivial decisions that never get reviewed (agility tax), or keeping only terse ADRs for genuinely contested designs, so the dissenting voices and open questions vanish before anyone signed off (accountability tax).

#### When to use which

- **ADR:** the decision is small enough that a comment thread would be overkill, but important enough that the rationale must survive employee turnover. "Which JSON library?", "Why do we ban wildcard imports?"
- **RFC:** the change is cross-team, reversible at real cost, or genuinely contested. "New API versioning scheme", "Deprecating the metrics pipeline."
- **Neither:** trivial, easily reversible choices — just do it and write it down in code or the PR.

### References

- Michael Nygard, *Documenting Architecture Decisions* (2011)
- MADR — Markdown Any/Architectural Decision Records: <https://adr.github.io/>
- **RFC 7916 et al.** — for the original IETF RFC process, see RFC series and <https://www.rfc-editor.org/>; the IETF process is specified in BCP 9 (RFC 2026)
- Documenting Architecture Decisions — <https://adr.github.io/madr/>

