# Flow Traces

## Flow: Create ticket with automatic routing and SLA stamping
1. `src/components/dashboard/Dashboard.tsx` - `Dashboard()` submits the create form and calls `useCreateTicket().mutate(form)`.
2. `src/hooks/useTickets.ts` - `useCreateTicket()` sends `POST /api/tickets` through `apiJson()`.
3. `src/app/api/tickets/route.ts` - `POST()` calls `withRole()` and parses the body with `createTicketSchema.safeParse()`.
4. `src/lib/middleware/withRole.ts` - `withAuth()` verifies the session, then `hasCapability()` checks `ticket:create`.
5. `src/services/ticketService.ts` - `TicketService.createTicket()` resolves the assignment rule, chooses the final group, loads the SLA policy, and creates the ticket.
6. `src/repositories/assignmentRuleRepository.ts` - `findBestMatch()` ranks active rules for the group/category/priority.
7. `src/repositories/slaPolicyRepository.ts` - `findByGroupAndPriority()` selects the timing policy for the final group.
8. `src/repositories/ticketRepository.ts` - `create()` persists the ticket row.
9. `src/repositories/auditLogRepository.ts` - `create()` records `ticket.created`.
10. Returns `201` with `{ ticket }`

## Flow: Resolve a ticket and write an audit event
1. `src/components/dashboard/TicketCard.tsx` - `TicketCard()` calls `useUpdateTicketStatus(ticket.id).mutate({ status: "RESOLVED" })`.
2. `src/hooks/useTickets.ts` - `useUpdateTicketStatus()` sends `PATCH /api/tickets/:ticketId`.
3. `src/app/api/tickets/[ticketId]/route.ts` - `PATCH()` calls `withRole(..., "ticket:update:any")` and parses `updateTicketStatusSchema`.
4. `src/lib/middleware/withRole.ts` - role authorization happens before the service call.
5. `src/services/ticketService.ts` - `TicketService.updateTicketStatus()` loads the ticket, calls `assertValidTransition()`, stamps `resolvedAt`, and emits an audit row.
6. `src/domain/ticketDomain.ts` - `assertValidTransition()` rejects invalid lifecycle jumps.
7. `src/repositories/ticketRepository.ts` - `updateStatus()` writes the new state.
8. `src/repositories/auditLogRepository.ts` - `create()` records `ticket.status_updated`.
9. Returns `200` with `{ ticket }`, but only if the ticket is `OPEN` or `PENDING`. On a `NEW` ticket the Resolve button returns `422 INVALID_STATE` ("Invalid ticket transition from NEW to RESOLVED"), because `NEW` may only move to `OPEN` or `CLOSED` (`src/domain/ticketDomain.ts:11`). Click Open first.

## Flow: Add a comment and stamp first response time
1. `src/components/dashboard/TicketCard.tsx` - `TicketCard()` calls `useAddComment(ticket.id).mutate({ body, isInternal: false })`.
2. `src/hooks/useTickets.ts` - `useAddComment()` sends `POST /api/tickets/:ticketId/comments`.
3. `src/app/api/tickets/[ticketId]/comments/route.ts` - `POST()` calls `withAuth()` and parses `addCommentSchema`.
4. `src/services/ticketService.ts` - `TicketService.addComment()` verifies visibility, stores the comment, and stamps `firstResponseAt` if this is the first public staff reply.
5. `src/repositories/ticketCommentRepository.ts` - `add()` creates the comment row with the `isInternal` flag preserved.
6. `src/repositories/ticketRepository.ts` - `markFirstResponse()` writes the SLA timestamp without pretending the ticket status changed.
7. `src/repositories/auditLogRepository.ts` - `create()` records `ticket.comment_added`.
8. Returns `201` with `{ ok: true }`

## Flow: Permission rejection on ticket assignment
1. `src/components/dashboard/TicketCard.tsx` - `TicketCard()` calls `useAssignTicket(ticket.id).mutate(...)`.
2. `src/hooks/useTickets.ts` - `useAssignTicket()` sends `POST /api/tickets/:ticketId/assign`.
3. `src/app/api/tickets/[ticketId]/assign/route.ts` - `POST()` calls `withRole(..., "ticket:assign")`.
4. `src/lib/middleware/withAuth.ts` - the session is verified first.
5. `src/lib/middleware/withRole.ts` - `hasCapability()` fails for `Role.CUSTOMER`, so `withRole()` returns a `403` response (`withRole.ts:27-29`).
6. Intended result: `403` with `{ error: { code: "FORBIDDEN", ... } }`. **Actual result: `500 INTERNAL_ERROR`** (or `400` for a bad body), because the route's `"error" in auth` guard (`assign/route.ts:20`) is false for a `Response` and the service then dereferences an undefined user. See "Failure flows" below and finding F1 in `docs/architecture/README.md`.

## Flow: Cron escalation sweep
1. `src/app/api/cron/escalations/route.ts` - `POST()` checks `x-cron-secret` and calls `createEscalationService().runSweep()`.
2. `src/services/escalationService.ts` - `EscalationService.runSweep()` fetches overdue tickets and evaluates escalation rules.
3. `src/repositories/ticketRepository.ts` - `listOverdueForEscalation()` returns only active, breached tickets.
4. `src/repositories/escalationRuleRepository.ts` - `findApplicable()` returns the candidate rules for the group and priority.
5. `src/repositories/ticketRepository.ts` - `markEscalated()` moves routing and stamps `escalatedAt`.
6. `src/repositories/auditLogRepository.ts` - `create()` records the escalation breadcrumb.
7. Returns `200` with `{ checked, escalated }`


---

# Failure flows

The flows above are the happy paths. These are the same entry points when something goes wrong, traced line by line. Line numbers were checked with `cat -n`.

## Failure flow: unauthenticated request to a `withRole` route
1. `src/app/api/tickets/[ticketId]/route.ts:35`: `withRole(request, repos, "ticket:update:any")`.
2. `src/lib/middleware/withAuth.ts:31-34`: no cookie, so it returns `apiError("UNAUTHORIZED", ..., 401)`, a `NextResponse`.
3. `src/lib/middleware/withRole.ts:23`: `"error" in auth` is `false` for a `Response` (Reproduced).
4. `withRole.ts:27`: `hasCapability(auth.user, ...)` with `auth.user === undefined`, so `roleCapabilities[user.role]` throws `TypeError: Cannot read properties of undefined (reading 'role')` (Reproduced).
5. The throw is outside any `try` in the route, so the client receives the framework's generic 500 instead of the intended `401 UNAUTHORIZED`.

## Failure flow: customer presses Close on their own ticket
1. `src/components/dashboard/TicketCard.tsx:60` renders the Close button for every role.
2. `[ticketId]/route.ts:35`: `withRole` finds that `CUSTOMER` lacks `ticket:update:any` and returns a 403 `Response` (`withRole.ts:27-29`).
3. `route.ts:36`: the guard misses it. `route.ts:40-44`: the body `{ status: "CLOSED" }` parses.
4. `src/services/ticketService.ts:141`: `hasCapability(undefined, ...)` throws *inside* the route's `try`.
5. `src/lib/http/handleServiceError.ts:31-32`: `500 INTERNAL_ERROR` with the raw `TypeError` message. The customer never sees it: `TicketCard` does not render mutation errors, so the click appears to do nothing. Only `Dashboard`'s create form and `LoginPanel` display `error.message` (`src/components/dashboard/Dashboard.tsx:140`, `src/components/auth/LoginPanel.tsx:67`).

## Failure flow: escalation target misconfigured
1. `src/services/escalationService.ts:54-58`: the rule's `targetUserId` no longer resolves, or resolves to a customer, so `continue`.
2. `escalationService.ts:62-65`: the target group is missing, so `continue`.
3. Nothing is logged or audited for the skip, and the ticket is reloaded and skipped again on every sweep. The response's `checked` count includes it, but `escalated` does not.

## Failure flow: audit write fails after a successful mutation
1. `ticketService.ts:153-159`: `updateStatus()` commits.
2. `ticketService.ts:161-172`: `auditLogRepository.create()` throws (for example on a connection drop).
3. `[ticketId]/route.ts:49-50`: `handleServiceError()` returns 500.
4. **Leftover:** the ticket is in its new status with no `ticket.status_updated` row. If the client retries the same transition it may now be illegal (for example `RESOLVED → RESOLVED`), giving `422`. The same shape applies to create, assign, comment and escalate (F10 in `docs/architecture/README.md`).

## Failure flow: assignment rule points at a user who moved groups
1. A manager created "Billing urgent → user X" while X was in Billing (allowed by `src/services/ruleService.ts:87-89`).
2. X is later moved to Platform (directly in the DB; no route manages users).
3. Every new Billing `URGENT` ticket now hits `ticketService.ts:97-99`, which throws `ValidationDomainError`, giving `422` "Assignment target user must belong to the ticket's support group".
4. **Ticket intake for that group and priority is blocked** until the rule is removed, and no route can update or deactivate a rule.

# Debugging scenarios: symptom → line

| # | Symptom | First line to read | Why |
| --- | --- | --- | --- |
| D1 | API returns `500` with "Cannot read properties of undefined (reading 'role')" or "(reading 'id')" | `src/lib/middleware/withRole.ts:23` and the route's own `if ("error" in auth)` | The 401/403 `Response` was not recognised (F1). The real cause is a missing or expired session, or a missing capability |
| D2 | `GET /api/auth/me` returns `200 {}` | `src/app/api/auth/me/route.ts:14-18` | Same as D1: there is no session |
| D3 | Resolve shows "Invalid ticket transition from NEW to RESOLVED" | `src/domain/ticketDomain.ts:11` | `NEW` may only go to `OPEN` or `CLOSED` |
| D4 | Ticket escalated minutes after breach, although the rule says `afterMins: 60` | `src/services/escalationService.ts:46` | `?? rules[0]` makes the threshold meaningless (F3) |
| D5 | First-response SLA missed but no escalation | `escalationService.ts:36-37` | Only the resolution deadline is compared (F4) |
| D6 | The same ticket shows `ticket.escalated` on every cron run | `src/repositories/ticketRepository.ts:92-101` | `escalatedAt` is not filtered (F5) |
| D7 | Customer sees a ticket in the list but gets "You cannot read this ticket" | `src/lib/auth/permissions.ts:74` vs `src/domain/ticketVisibility.ts:24` | Direct read requires group equality; the list does not (F6) |
| D8 | Deactivated SLA still stamps due dates | `src/repositories/slaPolicyRepository.ts:14-18` | `isActive` is ignored (F8) |
| D9 | Creating an SLA returns `500` with a Prisma "Unique constraint failed" message | `prisma/schema.prisma:127` + `src/lib/http/handleServiceError.ts:31-32` | One policy per group and priority, and the Prisma error is not mapped |
| D10 | Seeded manager or agent sees none of the seeded customer's tickets | `prisma/seed.ts:80-86` + `ticketVisibility.ts:21` | The customer is in Billing, all staff except admin are in Platform |
| D11 | Assigning with only a group clears the assignee | `src/services/ticketService.ts:200` | `input.assigneeId ?? null` |
| D12 | Ticket reopened from `RESOLVED` escalates on the next sweep | `ticketService.ts:107-118` (dates set once), `ticketRepository.ts:70-78` (`updateDueDates()` unused) | Old, past deadlines are kept |
| D13 | Agent creates a ticket for another group and it vanishes from their list | `ticketService.ts:71` | Only customers are restricted to their own group on create |
| D14 | `npm test` fails to resolve `@/...` imports | repository root: there is no `vitest.config.*` | Vitest does not read `tsconfig.json` `paths` by itself (see `testing-rationale.md`) |
