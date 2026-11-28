# Revision — Topic 063: Event-Driven Architecture

**Format:** Active recall — answer before reading the answer.
**Completed:** 2026-11-29

---

## Q1. Event or command: (a) `PaymentCaptured`, (b) `SendWelcomeEmail`? Why does it matter that a producer doesn't know its consumers?

<details>
<summary>Answer</summary>

(a) Event — an immutable past-tense fact others may react to. (b) Command — an imperative request addressed to one service that is expected to carry it out. The producer not knowing consumers is loose coupling: consumers can be added, removed or changed without touching the producer.

</details>

---

## Q2. Analytics is down for two hours. What happens to the post flow, other consumers, and Analytics on return?

<details>
<summary>Answer</summary>

Posting and the other consumers are unaffected. Lag builds for Analytics; when it returns it resumes from its committed offset and catches up (retention must outlast the outage; the consumer should be idempotent).

</details>

---

## Q3. Name two costs of event-driven design vs direct calls and a mitigation for each.

<details>
<summary>Answer</summary>

Hard to trace the flow → pass a correlation ID through events and use distributed tracing (not the dedup ID). Duplicates (at-least-once delivery) → idempotent consumers keyed on a dedup/event ID. Others: eventual consistency, schema evolution, harder debugging.

</details>

---

## Q4. Choreography or orchestration for order → payment → inventory → shipping? Weakness of your choice?

<details>
<summary>Answer</summary>

Either can be defended if justified; for a money-moving multi-step flow, orchestration (or a Saga) is usually preferred because failure handling (e.g. refund after inventory fails) needs an owner. Choreography's weakness: the flow is implicit, hard to trace and change, and nobody owns compensation. Orchestration's weakness: the coordinator is a central dependency.

</details>

---

## Q5. The service writes to the DB, publishes the event, and crashes between the two. What goes wrong and what fixes it?

<details>
<summary>Answer</summary>

The data is saved but the event is never published (dual-write problem), so consumers never see it. Fix: outbox pattern (066) — write the event into an outbox table in the same DB transaction and publish from there via a relay.

</details>

---

## Q6. Event notification vs event-carried state transfer?

<details>
<summary>Answer</summary>

Notification: a thin event, consumers call back for details (small, but re-coupled to the producer's API). State transfer: the event carries the needed data, so no call-back (more decoupling, bigger events, consumers keep copies).

</details>

---

## 30-Second Elevator Pitch

> Event-driven architecture has producers publish immutable past-tense events and consumers subscribe independently, so you can add consumers without touching the producer, a slow consumer doesn't hurt the producer, and new services can replay history. Commands are different: imperative requests to one service. The costs are eventual consistency, tracing (use correlation IDs), duplicates (idempotent consumers), and schema evolution. For multi-step flows choose choreography (implicit, loose) or orchestration (explicit coordinator), justifying the choice by who owns failure handling. Publish reliably with the outbox pattern, not two separate writes.

---

## Weak Areas to Watch

- Don't confuse the dedup ID (duplicates) with the correlation ID (tracing).
- Define a command as imperative and addressed to one service, not "nobody needs to react."
- Justify choreography vs orchestration, including who owns failure handling.
