# Load-Bearing Files

## `prisma/schema.prisma`
- What it does: defines the persistent data model and the enum boundaries for roles, statuses, priorities, and rule types.
- What calls it: Prisma Client generated code, `prisma/seed.ts`, and every repository in `src/repositories/`.
- What it calls: nothing directly, but it defines the relationship graph the repositories rely on.
- What would break or become insecure if wrong: wrong relations or uniqueness constraints would let the app leak data, misroute tickets, or accept impossible SLA/rule combinations.
- What a junior engineer would likely miswrite here: forgetting a unique compound key for `SlaPolicy` or confusing one-to-many and one-to-one relations.

## `src/lib/middleware/withAuth.ts`
- What it does: verifies the session cookie, session hash, expiry, and loaded user before protected routes run.
- What calls it: `src/app/api/auth/me/route.ts`, `src/app/api/tickets/*/route.ts`, and `src/lib/middleware/withRole.ts`.
- What it calls: `src/repositories/sessionRepository.ts`, `src/repositories/userRepository.ts`, and `src/lib/auth/session.ts`.
- What would break or become insecure if wrong: expired or forged sessions could access the app, and every protected endpoint would trust the wrong identity.
- What a junior engineer would likely miswrite here: checking only for a cookie without hitting the database.

## `src/lib/middleware/withRole.ts`
- What it does: applies capability checks after authentication succeeds.
- What calls it: route handlers for ticket creation, ticket updates, assignment, SLAs, and rules (8 call sites; `grep -rn "withRole(request" src/app`).
- What it calls: `withAuth()` and `hasCapability()` from `src/lib/auth/permissions.ts`.
- What would break or become insecure if wrong: customers could reach admin actions or staff could mutate data outside their role.
- What a junior engineer would likely miswrite here: checking role after the handler already started its work.

## `src/domain/ticketVisibility.ts`
- What it does: converts support-group and ownership rules into a Prisma `where` filter.
- What calls it: `src/repositories/ticketRepository.ts` and `src/tests/dataIsolation.test.ts`.
- What it calls: only shared enums and the `VisibleTicketScope` type.
- What would break or become insecure if wrong: list endpoints could leak another group’s or another customer’s tickets.
- What a junior engineer would likely miswrite here: returning a broad filter for all authenticated users.

## `src/repositories/supportGroupRepository.ts`
- What it does: verifies that a support group exists before tickets or rules route against it.
- What calls it: `src/services/ticketService.ts`, `src/services/ruleService.ts`, and `src/services/escalationService.ts`.
- What it calls: Prisma support-group queries.
- What would break or become insecure if wrong: rules and tickets could point at phantom groups, which would make routing and authorization inconsistent.
- What a junior engineer would likely miswrite here: treating group ids like opaque strings and skipping existence checks.

## `src/services/ticketService.ts`
- What it does: owns create, read, update, assign, and comment business rules for tickets.
- What calls it: ticket API routes and tests.
- What it calls: repositories for tickets, rules, SLAs, comments, users, and audit logs, plus `assertValidTransition()` from `src/domain/ticketDomain.ts`.
- What would break or become insecure if wrong: status transitions could be invalid, assignment could jump groups, or SLA timestamps could be wrong.
- What a junior engineer would likely miswrite here: putting lifecycle logic into route handlers or forgetting the audit log write.

## `src/repositories/ticketRepository.ts`
- What it does: issues the actual Prisma queries for ticket reads and writes.
- What calls it: `TicketService` and `EscalationService`. No test calls this class; `src/tests/dataIsolation.test.ts` tests the pure `buildVisibleTicketWhere()` helper it uses, and `src/tests/status-transition.test.ts` replaces it with an in-memory fake.
- What it calls: Prisma Client and `buildVisibleTicketWhere()` from `src/domain/ticketVisibility.ts`.
- What would break or become insecure if wrong: data isolation would fail, and timing mutations could accidentally masquerade as status changes.
- What a junior engineer would likely miswrite here: filtering by the wrong ownership column or mixing ticket comments into ticket lifecycle writes.

## `src/services/ruleService.ts`
- What it does: creates assignment, SLA, and escalation rules with explicit permission checks.
- What calls it: rule and SLA API routes.
- What it calls: rule repositories, user repository, and audit logs.
- What would break or become insecure if wrong: future tickets would route incorrectly or operations users could create invalid automation targets.
- What a junior engineer would likely miswrite here: validating only the shape of a rule and not the target user or group.

## `src/services/escalationService.ts`
- What it does: scans overdue tickets and applies escalation rules in a background workflow.
- What calls it: `src/app/api/cron/escalations/route.ts`.
- What it calls: `TicketRepository.listOverdueForEscalation()`, `EscalationRuleRepository.findApplicable()`, and `AuditLogRepository.create()`.
- What would break or become insecure if wrong: escalations would miss breached tickets, or worse, route them without an audit trail.
- What a junior engineer would likely miswrite here: using the wrong due-date field or forgetting to record the routing change.

## `src/lib/auth/session.ts`
- What it does: creates opaque session tokens, hashes them, and formats the cookie.
- What calls it: `src/services/authService.ts`, `src/lib/middleware/withAuth.ts`, and the auth routes.
- What it calls: Node crypto helpers and Next.js request cookie APIs.
- What would break or become insecure if wrong: raw token leakage would let a DB snapshot mint live sessions.
- What a junior engineer would likely miswrite here: storing the cookie value directly in the database.

## `src/components/dashboard/Dashboard.tsx`
- What it does: renders the operational dashboard and wires create-ticket form state to the API.
- What calls it: `src/app/page.tsx`.
- What it calls: `useMe()`, `useTickets()`, `useCreateTicket()`, and `TicketCard`.
- What would break or become insecure if wrong: the UI could become the place where business rules are duplicated or faked.
- What a junior engineer would likely miswrite here: making the component decide authorization or data-scoping rules instead of just calling hooks.

---

# Senior review table

One row per load-bearing file: what a senior reviewer would flag today, with evidence. Finding IDs (F1-F11) refer to `docs/architecture/README.md`.

| File | Lines | Verdict | What to flag | Evidence |
| --- | --- | --- | --- | --- |
| `prisma/schema.prisma` | 189 | **Blocker** | Five one-sided relations and two ambiguous double relations to `SupportGroup` (F2). `RuleAction` unused. No index on `Ticket.createdById` or the due-date columns | `:86,134-140,152-158,32-36,98-99` |
| `src/lib/middleware/withAuth.ts` | 58 | Sound logic, unusable contract | Returns `NextResponse \| AuthContext`; callers cannot reliably tell them apart (F1) | `:24-57`, `:33,39,44` |
| `src/lib/middleware/withRole.ts` | 34 | **Blocker** | `"error" in auth` never true, so line 27 throws on a 401 (F1) | `:23,27` |
| All 12 route guards | – | **Blocker** | The same `"error" in auth` pattern | `grep -rn '"error" in auth' src/app` |
| `src/domain/ticketVisibility.ts` | 25 | Good | Fails closed for groupless staff. Its customer branch disagrees with `mayReadTicket()` (F6) | `:16-18,24` |
| `src/lib/auth/permissions.ts` | 75 | Needs work | 6 of 11 capabilities unused; `ADMIN` and `MANAGER` lists identical; customer direct read requires group equality | `:22-51,74` |
| `src/repositories/supportGroupRepository.ts` | 25 | Fine | `listAll()` unused | `:19` |
| `src/services/ticketService.ts` | 292 | Needs work | No transactions (F10); lossy timestamps (F11); staff can file into any group; group-only assign clears the assignee; no status guard on assign | `:71,110-131,149-151,200,224-228` |
| `src/repositories/ticketRepository.ts` | 115 | Needs work | `updateStatus` has no status predicate (F10); the overdue query ignores `escalatedAt` and `firstResponseAt` (F4, F5); `updateDueDates` unused | `:49-57,92-101,70-78` |
| `src/services/ruleService.ts` | 191 | **Security** | No group scoping for managers (F7); escalation targets not group-checked; no list/update/deactivate for escalation rules | `:69-76,153-170` |
| `src/services/escalationService.ts` | 94 | **Correctness** | Threshold ignored (F3), first-response breach skipped (F4), not idempotent (F5), silent skips, no `try` per ticket | `:36-37,46,54-65` |
| `src/lib/auth/session.ts` | 37 | Good | `Secure` only in production is a deliberate dev convenience | `:26` |
| `src/lib/http/handleServiceError.ts` | 36 | Needs work | Leaks raw `Error.message` with 500 (F9); Prisma `P2002` not mapped to 409 | `:31-32` |
| `src/repositories/slaPolicyRepository.ts` | 39 | Needs work | `isActive` ignored on lookup (F8) | `:12-19` |
| `src/components/dashboard/Dashboard.tsx` | 169 | Fine for a demo | The group is a free-text "Support group ID" field; there are no group or user pickers | `:109` |
| `src/components/dashboard/TicketCard.tsx` | 102 | Needs work | Shows staff-only actions to customers; never renders mutation errors; Resolve is offered on `NEW` tickets, where it always fails | `:46-63,91-94` |

Line counts come from `wc -l`. To reproduce them: `git ls-files <file> | xargs wc -l`.

## If you could fix only three things

1. **F1:** replace every `"error" in auth` with `auth instanceof Response`, or return a tagged union. This is mechanical, touches 13 lines, and restores correct 401/403 everywhere.
2. **F2:** add the missing back-relations with named `@relation`s so the schema validates. Nothing else can be tested end to end until this is done.
3. **F3 + F5:** pick the most severe rule already due, and skip tickets whose `escalatedAt` is after the deadline that triggered them. That turns the sweep into something you can safely run on a schedule.
