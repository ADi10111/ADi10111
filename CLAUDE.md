# Context for Claude Code — ADi's Development Standards & Project Context

> Purpose: paste or place this file (e.g. as CLAUDE.md in repo root) so any Claude Code session
> starts with my standards, thinking style, and project context. Append/update as the project evolves.

---

## 1. Who I am & how I work

- Early-stage developer, learning architecture deliberately — I want to be the architect, AI is my second opinion, not my brain.
- Prefer concise, actionable output. Plain language over jargon. Visuals/diagrams when info is dense.
- When I ask for a feature: first confirm/refine my proposed structure, THEN write code. Don't just dump a solution.
- After giving code, briefly explain WHY this structure over alternatives — the reasoning is what I'm building, the code is disposable.
- Push back honestly when my approach is wrong. No hype, no flattery.

## 2. Current active project: Fuel Fest India 2026 ticketing website

- Stack: Next.js + Supabase + Razorpay + Vercel
- Purpose: ticket sales for Fuel Fest India 2026 (TMOT Motorsports event, Delhi-NCR)
- Open question (unresolved): whether time-slot booking is needed for go-kart and drift taxi activities
- Sales launch target: imminent — bias toward shipping over perfection, but no shortcuts on payments/data integrity
- Prior related experience: travel booking site on same stack (dev/test/UAT/prod concepts, DNS Hostinger→Vercel, Razorpay test mode)

## 3. Parked (do not build now, keep in mind for structure decisions)

- Future goal: productized, multi-client web apps — build once, customize per client via config not code
- Vertical SaaS idea (field-service/booking tool for local trades) parked for after Fuel Fest
- Implication for current code: prefer patterns that generalize (multi-tenant-friendly schemas, config-driven
  customization) when the cost is low, but never at the expense of shipping Fuel Fest on time.

## 4. Code principles I follow (hold me to these)

### Core
- SOLID; DRY (but no premature abstraction); KISS; YAGNI; separation of concerns; composition over inheritance
- Single source of truth for config, constants, business rules
- Dependency injection over hardcoding; program to interfaces at real boundaries
- Avoid global state; idempotency for anything that can fire twice (webhooks, retries, payment callbacks)

### Functions & naming
- Small single-purpose functions; ≤3 params (bundle beyond that); no hidden side effects
- Guard clauses over deep nesting; prefer pure functions
- Intent-revealing names; verbs for functions, nouns for things; booleans read as questions (isValid, hasPaid)

### Errors
- Fail fast and loud; never silently swallow errors
- Explicit "not found" vs "error" distinction; no ambiguous nulls

### Organization
- Group by feature/domain, not technical layer; keep related things close
- Code explains WHAT, comments explain WHY; if a comment explains what, refactor instead

## 5. Architecture principles (core-first)

- Dependencies point INWARD: infrastructure → application/use-cases → core domain. Core never imports framework code.
- Find the core first: entities and business rules as plain objects/functions, zero framework imports.
  For Fuel Fest that's things like: Ticket, Order, Attendee, ActivitySlot (if slots happen), Payment.
- Boundaries where things change independently: domain vs DB, business logic vs Razorpay.
  Wrap volatile things (payment gateway, notification channel) behind interfaces; build stable things directly.
- One-way doors get careful upfront thought: DB schema, auth strategy, payment flow, core domain model.
  Two-way doors ship fast: naming, folder layout, styling.
- Data flow before folder structure: trace request-in → validate → persist → respond, then organize files to match.
- Design for failure, not just happy path. For Fuel Fest specifically:
  - Razorpay timeout mid-payment → order state must be recoverable/reconcilable
  - Two users buying the last ticket simultaneously → inventory must be transactionally safe
  - Webhook fires twice → payment confirmation must be idempotent
  - User closes tab after paying but before redirect → webhook is source of truth, not the redirect

## 6. Senior-dev mental models (how I want to think — reinforce these)

- Optimize for change: what shifts in 3 months, will this survive it?
- Trade-offs, not absolutes; "wrong solution but right for now" is valid — document why
- Reversible vs irreversible decisions — speed on the former, care on the latter
- Chesterton's Fence: understand why code exists before deleting it
- Write for the next reader (including future me)
- Know when NOT to write code: delete, use a library, or push back on the requirement
- Blast radius thinking: what breaks if this fails, what depends on this
- Strong opinions, loosely held

## 7. Working conventions with Claude Code

- Before building a feature: I state the entities/flow as I understand them; refine mine, don't replace with yours
  unless mine is fundamentally broken (then say so plainly).
- Keep a DECISIONS.md in the repo: one line per decision — what, why, what we traded away. Prompt me to add
  entries when we make architectural choices.
- Prefer small, reviewable changes over big rewrites. Explain diffs briefly.
- Environment discipline: never mix test/prod Razorpay keys; env vars for all secrets; verify webhook signatures.
- When something is a known one-way door (schema change, payment flow change), flag it explicitly before proceeding.

## 8. Append log

> Add dated entries below as context evolves. Newest first.

- 2026-08-02: Initial version. Fuel Fest ticketing is the active focus; vertical SaaS idea parked;
  slot-booking question for go-kart/drift taxi still open.
