# The Stack

## Purpose

This project exists to give individuals, startups, and small teams **institutional-grade tools without rent-seeking**.

Everything is:
- Open source
- Free to self-host
- Simple by default
- Composable by design
- Durable even if this project stops

This is not a product suite.  
It is **infrastructure for competent people**.

---

## Core Philosophy

1. **Primitives over products**  
   Each tool solves one coordination problem cleanly.

2. **Append-only truth**  
   History matters. Mutability is the source of confusion and blame.

3. **Local-first, export-always**  
   Data must survive platforms, companies, and maintainers.

4. **No artificial scarcity**  
   Skill is rewarded. Convenience is optional. Access is never gated.

5. **Composability over cohesion**  
   Tools snap together through shared models, not tight coupling.

---

## The Spine

### OrgCore (Foundation)

The shared identity, authority, and scoping layer.

Provides:
- Organizations
- Memberships
- Roles (OWNER / ADMIN / MEMBER / VIEWER)
- Active organization resolution
- Server-side authorization primitives
- Audit identity standard (Actor)

Everything else depends on OrgCore.  
OrgCore depends on nothing.

---

## Financial Layer

### LedgrStack

Ledger-backed expense and financial event system.

Purpose:
- Immutable financial history
- Deterministic reporting
- Audit-ready by default

Characteristics:
- Append-only ledger
- Expense-first UX, ledger-first core
- Reversals instead of edits
- Exportable CSV / JSON
- No vendor lock-in

This is the financial source of truth for the stack.

---

## Decision Layer

### DecideLog

Records *why* decisions were made, not just what happened.

Tracks:
- Decision
- Context
- Assumptions
- Alternatives rejected
- Owner
- Date

Characteristics:
- Markdown + JSON
- Git-friendly
- Linkable to expenses, tasks, and documents
- Zero workflow enforcement

Prevents institutional amnesia.

---

## Execution Layer

### TaskFlow

Event-based task execution without project-management theater.

Principles:
- Tasks are append-only events
- State transitions are explicit
- Ownership is mandatory
- Deadlines are data, not reminders

Not Jira.  
Not Notion.  
A system of record for commitments.

---

## Agreement Layer

### PlainAgreement

Human-readable agreements without legal-tech nonsense.

Supports:
- Founder agreements
- Revenue splits
- Contractor scopes
- IOUs

Characteristics:
- Versioned
- Diffable
- Hash-signed
- Stored as plain text

Clarity over performative compliance.

---

## Documentation Layer

### DocStack

Structured documents that remain readable forever.

Features:
- Markdown-first
- Typed frontmatter
- Deterministic builds
- Export to PDF / HTML

Used for:
- Business plans
- Internal docs
- Specs
- Investor memos

No WYSIWYG.  
No black boxes.

---

## Automation Layer

### FlowHooks

Minimal automation without platform tax.

Capabilities:
- Webhook intake
- Validation
- Transformation
- Emission or persistence

Characteristics:
- Config-as-code
- Local-first
- Runs anywhere

Glue between systems without SaaS dependence.

---

## How It Fits Together

Shared across all modules:
- OrgCore
- Append-only data models
- Exportable formats
- Minimal assumptions

Each module:
- Works alone
- Improves when combined
- Never traps data

---

## Explicit Non-Goals

This stack will not include:
- AI copilots
- Chat interfaces
- Social feeds
- Engagement mechanics
- Dark patterns
- Paywalls

Those decay trust and age poorly.

---

## Intended Outcome

A person with competence can:
- Run a company
- Track money
- Record decisions
- Execute work
- Document reality

Without paying rent.  
Without losing data.  
Without begging platforms.

That is the point.
