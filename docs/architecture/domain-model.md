# Domain Model
The schema lives in `prisma/schema.prisma`, and the business rules for each entity live in the service files listed below. The model is intentionally support-group scoped rather than multi-tenant, so the authorization boundary is explicit but simpler than a full tenant model.

```mermaid
erDiagram
  User ||--o{ Session : has
  User ||--o{ Ticket : creates
  User ||--o{ Ticket : assigned_to
  User ||--o{ TicketComment : writes
  User ||--o{ AuditLog : performs

  SupportGroup ||--o{ User : contains
  SupportGroup ||--o{ Ticket : owns
  SupportGroup ||--o{ AssignmentRule : routes
  SupportGroup ||--o{ SlaPolicy : governs
  SupportGroup ||--o{ EscalationRule : escalates
  SupportGroup ||--o| SlaPolicy : default_policy

  Ticket ||--o{ TicketComment : has
  Ticket ||--o{ AuditLog : records
  Ticket }o--o| SlaPolicy : uses

  SlaPolicy ||--o{ Ticket : applies_to
  AssignmentRule }o--|| SupportGroup : source_group
  EscalationRule }o--|| SupportGroup : source_group
```

## Entities
- `User`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/authService.ts` for login/session issuance, and `src/services/ticketService.ts` for actor-aware ticket operations.
  - Notes: the `role` and `supportGroupId` fields drive permission and visibility decisions.
- `Session`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/authService.ts`
  - Notes: sessions are opaque tokens stored as hashes in `src/repositories/sessionRepository.ts`.
- `SupportGroup`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ticketService.ts` and `src/services/ruleService.ts`
  - Notes: this is the scope boundary for tickets, SLAs, and rules.
- `Ticket`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ticketService.ts`
  - Notes: lifecycle transitions, assignment, due dates, and comments all center on this model.
- `TicketComment`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ticketService.ts`
  - Notes: the `isInternal` flag is important because it separates support-only notes from customer-visible replies.
- `SlaPolicy`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ruleService.ts`
  - Notes: `src/services/ticketService.ts` consumes the policy to stamp due dates when a ticket is created.
- `AssignmentRule`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ruleService.ts`
  - Notes: `src/repositories/assignmentRuleRepository.ts` ranks rules, but the service owns the business meaning.
- `EscalationRule`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ruleService.ts` for creation and `src/services/escalationService.ts` for execution.
  - Notes: escalation is a background workflow, not a UI action.
- `AuditLog`
  - Schema/model file: `prisma/schema.prisma`
  - Primary service owner: `src/services/ticketService.ts`, `src/services/ruleService.ts`, and `src/services/escalationService.ts`
  - Notes: audit rows are written after the primary mutation so the log reflects successful business actions.


## Corrections to the diagram above

- `Ticket ||--o| SlaPolicy` has been changed to `Ticket }o--o| SlaPolicy`: many tickets point at one optional policy (`prisma/schema.prisma:85-86`).
- `SlaPolicy ||--o{ Ticket : applies_to` describes the intent, but the schema declares no `Ticket[]` field on `SlaPolicy` (`schema.prisma:114-128`). The same one-sided problem affects `AssignmentRule.targetGroup`/`targetUser` and `EscalationRule.targetGroup`/`targetUser` (`:138,140,156,158`), which the diagram does not show at all. See finding F2 in `docs/architecture/README.md`: Prisma requires both sides, so the schema is likely to fail validation as written.
- `SupportGroup ||--o| SlaPolicy : default_policy` exists in the schema (`:58-59`, `:120`) but no code reads or writes `defaultSlaPolicyId` (`grep -rn defaultSlaPolicy src prisma/seed.ts` finds nothing).

## Constraints and what they cause

| Constraint | Where | Consequence in practice |
| --- | --- | --- |
| `User.email @unique` | `schema.prisma:40` | `findByEmail()` can use `findUnique` (`src/repositories/userRepository.ts:15-17`). Emails are compared exactly as stored, with no lower-casing anywhere. |
| `SupportGroup.name @unique` | `:57` | Only the seed creates groups; there is no route for it. |
| `SupportGroup.defaultSlaPolicyId @unique` | `:58` | One-to-one default policy. Unused. |
| `Ticket.number @unique @default(autoincrement())` | `:71` | The human-facing ticket number comes from a database sequence. It is shown as `Ticket #{number}` (`src/components/dashboard/TicketCard.tsx:34`). |
| `SlaPolicy @@unique([groupId, priority])` | `:127` | At most one policy per group and priority, *including inactive ones*. You cannot create a replacement and then retire the old one; the second create fails with a 500 (F8). |
| `Session.tokenHash @unique` | `:168` | Makes `findUnique({ where: { tokenHash } })` possible (`src/repositories/sessionRepository.ts:17`). |
| `Ticket @@index([supportGroupId, status])`, `@@index([assigneeId, status])` | `:98-99` | Match the staff list filter (`supportGroupId`). There is no index on `createdById`, which is the customer list filter (`src/domain/ticketVisibility.ts:24`), and none on the due-date columns the sweep filters by (`src/repositories/ticketRepository.ts:94-98`). |
| `AuditLog @@index([ticketId, createdAt])` | `:188` | Supports `listForTicket()`, which nothing calls. |
| No `onDelete` declared anywhere | whole schema | Prisma's default referential actions apply. No application code deletes anything except sessions (`sessionRepository.ts:21`) and the seed's wipe (`prisma/seed.ts:13-21`). |
| No DB constraint on rule targets | `:137-140`, `:155-158` | "Exactly one of `targetGroupId`/`targetUserId`" is enforced only in Zod (`src/lib/validation/ruleSchemas.ts:18-23,33-38`). The seed bypasses Zod but happens to comply. |
| No DB constraint that `resolutionMins > firstResponseMins` | `:121-122` | Enforced only in Zod (`src/lib/validation/slaSchemas.ts:17-20`). |

## Unused enum values and write-only fields

Counted with `grep -rn` across `src/` and `prisma/seed.ts`.

| Item | Status | Evidence |
| --- | --- | --- |
| `enum RuleAction { ASSIGN_GROUP, ASSIGN_USER, ESCALATE_GROUP }` | **Unused.** No model field uses it and no code references it | `schema.prisma:32-36` |
| `TicketStatus.PENDING` | Reachable through the API (`OPEN → PENDING`) but there is no UI button. `TicketCard` offers only Open, Resolve and Close | `TicketCard.tsx:46-63` |
| `Ticket.escalatedAt` | **Write-only.** Set by `markEscalated()`, never read (this is why F5 re-escalation is possible) | `ticketRepository.ts:111` |
| `Ticket.resolvedAt`, `Ticket.closedAt` | **Write-only** apart from being carried forward on the next status change | `src/services/ticketService.ts:150-151` |
| `Ticket.slaPolicyId` | **Write-only.** Set at creation, never read | `ticketService.ts:115` |
| `Ticket.requesterName`, `requesterEmail` | Written and returned by the API, but not rendered by `TicketCard` | `TicketCard.tsx:12-21` |
| `SlaPolicy.isActive` | **Written, never used for selection** (F8) | `src/repositories/slaPolicyRepository.ts:14-18` |
| `TicketComment` (whole model) | **Write-only.** No read path exists | `src/repositories/ticketCommentRepository.ts:11-14` |
| `AuditLog` (whole model) | **Write-only** from the app's point of view. `listForTicket()` has no caller | `src/repositories/auditLogRepository.ts:25-30` |
| `TicketRepository.updateDueDates()`, `UserRepository.listAssignableAgentsByGroup()`, `SupportGroupRepository.listAll()`, `priorityWeight()` | **Dead code.** Implemented (and stubbed in tests) but never called | `ticketRepository.ts:70`, `userRepository.ts:19`, `supportGroupRepository.ts:19`, `src/domain/ticketDomain.ts:25` |

## Lifecycle at a glance

```
NEW ──► OPEN ◄──► PENDING
 │       │  ▲        │
 │       ▼  │        ▼
 │    RESOLVED ◄─────┘
 │       │
 ▼       ▼
CLOSED ◄─┘   (OPEN and PENDING can also go straight to CLOSED; CLOSED → OPEN reopens)
```

Source: `src/domain/ticketDomain.ts:10-16`. Eleven legal edges, verified by enumerating all 25 ordered pairs with `node --test` (C1 in `docs/learning/testing-rationale.md`).

Side effects of each move live in `updateTicketStatus()` (`ticketService.ts:148-151`), not in the table:

- leaving `NEW` for any status sets `firstResponseAt` if it is empty
- entering `RESOLVED` sets `resolvedAt`
- entering `CLOSED` sets `closedAt`
- nothing is ever cleared

## Exercise

**Goal:** a customer opens an `URGENT` ticket in the Platform group. Predict every column of the new `Ticket` row that is not user input.
**Check:** with the seed data, the assignment rule "Urgent platform tickets to agent" matches (`prisma/seed.ts:90-100`; priority match scores 2 in `src/repositories/assignmentRuleRepository.ts:33`). So `assigneeId` is the Platform agent and `supportGroupId` stays Platform (`ticketService.ts:89-102`). The "Platform Urgent" SLA gives `firstResponseDueAt = now + 30 min` and `resolutionDueAt = now + 240 min` (`seed.ts:38-45`). `status` defaults to `NEW` and `number` comes from the sequence. One catch: the seeded customer is in **Billing**, so for them the request fails first with `403` "Customers can only create tickets in their own support group" (`ticketService.ts:71-73`).

**Goal:** find two ways to produce a ticket with no due dates at all.
**Check:** (a) no `SlaPolicy` for the final group and priority (for example a Billing `URGENT` ticket; the seed has only Billing `NORMAL`, `seed.ts:46-53`), so `slaPolicy` is `null` and both dates are `null` (`ticketService.ts:116-117`); (b) an assignment rule that moves the ticket to a group with no matching policy (`:103-107`). Tickets without due dates are never picked up by the sweep (`ticketRepository.ts:95-98`).
