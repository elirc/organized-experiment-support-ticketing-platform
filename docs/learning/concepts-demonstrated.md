# Concepts Demonstrated

## Service layer
Where to look: `src/services/ticketService.ts` - `createTicket()`, `updateTicketStatus()`, `assignTicket()`, and `addComment()` own the ticket business rules.
Also see: `src/services/ruleService.ts` for rule creation and `src/services/escalationService.ts` for background escalation work.
Risk if wrong: business logic leaks into handlers or components and becomes unreviewable.

## Repository pattern
Where to look: `src/repositories/ticketRepository.ts` - `listVisible()`, `create()`, `updateStatus()`, and `markEscalated()` issue Prisma queries.
Also see: `src/repositories/contracts.ts` for the interface boundary the services depend on.
Risk if wrong: the service layer becomes coupled to Prisma and becomes hard to unit test.

## Zod validation boundary
Where to look: `src/lib/validation/ticketSchemas.ts` - `createTicketSchema`, `updateTicketStatusSchema`, and `assignTicketSchema` parse request bodies.
Also see: `src/lib/validation/slaSchemas.ts` and `src/lib/validation/ruleSchemas.ts` for rule-specific payload checks.
Risk if wrong: malformed payloads reach the service layer and create confusing production errors.

## Auth/session flow
Where to look: `src/services/authService.ts` - `login()` and `logout()` issue and revoke opaque sessions.
Also see: `src/lib/auth/session.ts` and `src/lib/middleware/withAuth.ts` for cookie hashing and session verification.
Risk if wrong: expired or forged sessions can reach protected routes.

## Role-based access control
Where to look: `src/lib/auth/permissions.ts` - `roleCapabilities` and `hasCapability()` define what each role may do.
Also see: `src/lib/middleware/withRole.ts` for the enforcement point before the handler runs.
Risk if wrong: the wrong role can hit assignment, SLA, or rule endpoints.

## Status or state transitions
Where to look: `src/domain/ticketDomain.ts` - `VALID_TICKET_TRANSITIONS` and `assertValidTransition()` define legal ticket lifecycle moves.
Also see: `src/services/ticketService.ts` for where the transition is enforced before the repository write.
Risk if wrong: tickets can jump into impossible lifecycle states and pollute reporting.

## Audit logging
Where to look: `src/services/ticketService.ts` - audit writes happen after create/status/assignment/comment changes.
Also see: `src/services/ruleService.ts` and `src/services/escalationService.ts` for rule and escalation audit trails.
Risk if wrong: operators lose the breadcrumb trail needed for debugging and compliance.

## Background job design
Where to look: `src/services/escalationService.ts` - `runSweep()` processes overdue tickets in a cron-style workflow.
Also see: `src/app/api/cron/escalations/route.ts` for the secret-protected entrypoint.
Risk if wrong: overdue tickets never escalate, or they escalate without an audit trail.

## Multi-tenancy
Where to look: `src/lib/middleware/withAuth.ts` and `src/domain/ticketVisibility.ts` for the current support-group scoping model.
Also see: `docs/architecture/auth-and-permissions.md` for the explicit note on what would need to change to add tenant boundaries.
Risk if wrong: the team could assume tenant isolation exists when the code only enforces support-group scope.


---

# Mechanism, limit, and a Check for each concept

The sections above say *where* each concept lives. This part says *how* it works, where it stops working (verified against the code), and gives a question you can answer from the source.

### Service layer
**Mechanism:** services take their repositories through the constructor (`src/services/ticketService.ts:25-36`), and `src/server/container.ts:21-66` wires the Prisma implementations once per module load.
**Limit:** services also own the HTTP-adjacent decisions through typed errors (`src/lib/errors/domainErrors.ts`), which is good. But nothing in a service guards against being called with an undefined user, so F1 surfaces as `TypeError`s inside them.
**Check:** which service method is the only one that writes without first loading a ticket or checking a capability? *Answer:* `createTicket()` checks only `auth.role` for customers (`ticketService.ts:71`). Staff can create in any existing group.

### Repository pattern
**Mechanism:** interfaces in `src/repositories/contracts.ts:55-121`, and Prisma classes that `implements` them.
**Limit:** the contracts leak persistence concerns. `SlaPolicyRepository.findByGroupAndPriority()` returns `isActive` but the service never looks at it (F8). Four contract methods have no production caller (`updateDueDates`, `listAssignableAgentsByGroup`, `listAll`, `listForTicket`), but every fake in `src/tests/status-transition.test.ts` must still stub them.
**Check:** count the methods on `TicketRepository` and how many the status-transition test actually uses. *Answer:* 9 methods (`contracts.ts:73-94`). The test exercises `findById()` only; the other eight are stubs, some throwing "not used" (`status-transition.test.ts:39-67`).

### Zod validation boundary
**Mechanism:** every mutating route calls `schema.safeParse()` and returns `400 INVALID_INPUT` with `error.flatten()` on failure (for example `src/app/api/tickets/route.ts:39-42`). `readJsonBody()` turns malformed JSON into `null`, which then fails the schema (`src/lib/http/requestBody.ts:1-7`).
**Limit:** cross-record invariants (does the transition make sense, does the group exist, is the target a customer) cannot live in Zod and correctly sit in the services. Cross-*field* invariants on rules and SLAs exist only in Zod, not in the database (see `domain-model.md`, "Constraints").
**Check:** does `updateTicketStatusSchema` reject `{ status: "RESOLVED" }` for a `NEW` ticket? *Answer:* no. It only checks the enum (`src/lib/validation/ticketSchemas.ts:20-24`). The rejection is `422` from `assertValidTransition()`.

### Auth/session flow
**Mechanism:** an opaque random token goes in the cookie, its SHA-256 goes in the DB, and every request does two DB reads (session, then user) (`src/lib/middleware/withAuth.ts:36-42`).
**Limit:** the failure branch is not delivered (F1). There is no expired-session cleanup and no rate limiting.
**Check:** what does a DB dump of `Session` let an attacker do? *Answer:* nothing directly. They hold hashes, and `withAuth` hashes the presented cookie before lookup (`withAuth.ts:36`), so a hash pasted into a cookie is hashed again and misses.

### Role-based access control
**Mechanism:** a static `Record<Role, Capability[]>` (`src/lib/auth/permissions.ts:22-51`) plus `withRole()`.
**Limit:** only 5 of the 11 capabilities are ever checked. Group scoping is ad hoc per method, and missing in `RuleService` (F7).
**Check:** name the capability that customers hold but that no code path honours. *Answer:* `ticket:update:own` (`permissions.ts:50`). `PATCH /api/tickets/:id` requires `ticket:update:any`.

### Status or state transitions
**Mechanism:** an adjacency list in `VALID_TICKET_TRANSITIONS` (`src/domain/ticketDomain.ts:10-16`), checked before the write.
**Limit:** the check uses the status read earlier, and the update is `where { id }` with no status predicate (`src/repositories/ticketRepository.ts:49-57`), so concurrent transitions are not serialised (F10). Side-effect timestamps are never cleared on reopen (F11).
**Check:** how many legal transitions are there, and is `OPEN → OPEN` one of them? *Answer:* 11; no (Reproduced, C1 in `testing-rationale.md`).

### Audit logging
**Mechanism:** one `auditLog.create` after each successful mutation, with `entityType`, `action` and JSON `metadata`.
**Limit:** it is not in the same transaction as the mutation (F10), so a crash leaves "changed but not audited", which is the opposite of the trap the repository comment warns about (`src/repositories/auditLogRepository.ts:12`). Nothing reads it back. Escalations write `actorId: null` (`src/services/escalationService.ts:76`). Comment audits use the ticket id as `entityId` (`ticketService.ts:284`).
**Check:** list every `action` string the app can write. *Answer:* `ticket.created`, `ticket.status_updated`, `ticket.assigned`, `ticket.comment_added`, `ticket.escalated`, `rule.created`, `sla.created`, `escalation.created` (8, from `grep -rn 'action: "' src/services`).

### Background job design
**Mechanism:** a secret-protected HTTP endpoint runs one synchronous sweep over every overdue active ticket (`src/app/api/cron/escalations/route.ts:11-24`).
**Limit:** no scheduler, no locking against concurrent sweeps, and no batching (one `findMany` loads every overdue ticket). It is not idempotent (F5), the threshold is ignored (F3), and first-response breaches are skipped (F4). One thrown error aborts the rest of the sweep.
**Check:** if two schedulers call the endpoint at the same moment, what happens to an overdue ticket with one applicable rule? *Answer:* both sweeps load it, both call `markEscalated()`, and two `ticket.escalated` audit rows are written. Nothing coordinates the two (Traced).

### Multi-tenancy
**Mechanism:** none; support groups are the only boundary.
**Limit:** the group boundary is itself bypassable for rule management (F7), and staff can file tickets into other groups.
**Check:** which single column would a tenant id most naturally sit beside in `buildVisibleTicketWhere()`? *Answer:* every branch, including the admin `{}` branch (`src/domain/ticketVisibility.ts:11-24`). Today's admin is effectively a platform super-user.
