# Request Lifecycle

Request: Create a new ticket from the dashboard
1. `src/components/dashboard/Dashboard.tsx` - the create form submits to the `useCreateTicket()` mutation.
2. `src/hooks/useTickets.ts` - `useCreateTicket()` sends `POST /api/tickets` with the form body.
3. `src/app/api/tickets/route.ts` - `POST()` calls `withRole()` and parses the body with `createTicketSchema.safeParse()`.
4. `src/lib/middleware/withRole.ts` - `withAuth()` verifies the session, then `hasCapability()` checks `ticket:create`.
5. `src/lib/validation/ticketSchemas.ts` - `createTicketSchema` validates subject, description, email, priority, and support-group id.
6. `src/services/ticketService.ts` - `TicketService.createTicket()` resolves the assignment rule, chooses the final group, loads the SLA policy, and creates the ticket.
7. `src/repositories/assignmentRuleRepository.ts` and `src/repositories/slaPolicyRepository.ts` - `findBestMatch()` and `findByGroupAndPriority()` resolve routing and timing inputs.
8. `src/repositories/ticketRepository.ts` and `src/repositories/auditLogRepository.ts` - `create()` persists the ticket and `create()` persists the audit event.
9. Returns `201` with `{ ticket }`

Request: Resolve a ticket from the detail view
1. `src/components/dashboard/TicketCard.tsx` - clicking Resolve calls `useUpdateTicketStatus(ticket.id)`.
2. `src/hooks/useTickets.ts` - `useUpdateTicketStatus()` sends `PATCH /api/tickets/:ticketId`.
3. `src/app/api/tickets/[ticketId]/route.ts` - `PATCH()` calls `withRole(..., "ticket:update:any")` and parses the body with `updateTicketStatusSchema`.
4. `src/lib/validation/ticketSchemas.ts` - the schema checks only that the status is a valid enum value (`z.nativeEnum(TicketStatus)`, `ticketSchemas.ts:20-24`). It does **not** check reachability; the comment at `ticketSchemas.ts:22` says so, and the transition is checked in step 6.
5. `src/services/ticketService.ts` - `TicketService.updateTicketStatus()` calls `assertValidTransition()`, stamps timestamps, and writes an audit row.
6. `src/domain/ticketDomain.ts` - `assertValidTransition()` rejects invalid lifecycle jumps.
7. `src/repositories/ticketRepository.ts` - `updateStatus()` persists the new state.
8. Returns `200` with `{ ticket }`

Request: Customer tries to assign a ticket
1. `src/components/dashboard/TicketCard.tsx` - the Assign button calls `useAssignTicket(ticket.id)`.
2. `src/hooks/useTickets.ts` - `useAssignTicket()` sends `POST /api/tickets/:ticketId/assign`.
3. `src/app/api/tickets/[ticketId]/assign/route.ts` - `POST()` calls `withRole(..., "ticket:assign")` before reading the body.
4. `src/lib/middleware/withRole.ts` - `hasCapability()` fails for `Role.CUSTOMER`, so `withRole()` *returns* a 403 response (`withRole.ts:27-29`).
5. **Correction:** the route does not deliver that 403. Its guard `if ("error" in auth)` (`assign/route.ts:20`) is false for a `Response` object (finding F1 in `docs/architecture/README.md`), so the handler carries on with `auth.user === undefined`. With the dashboard's valid body it reaches `assignTicket()`, whose first line `hasCapability(auth, ...)` (`ticketService.ts:182`) throws a `TypeError`, and `handleServiceError()` turns that into `500 { error: { code: "INTERNAL_ERROR", message: "Cannot read properties of undefined (reading 'role')" } }`. An invalid body gives `400 INVALID_INPUT` instead. No row is written either way. The documented intent was `403 FORBIDDEN`.

Request: Background escalation sweep
1. `src/app/api/cron/escalations/route.ts` - `POST()` checks `x-cron-secret` and calls `createEscalationService().runSweep()`.
2. `src/services/escalationService.ts` - `EscalationService.runSweep()` loads overdue tickets and evaluates escalation rules.
3. `src/repositories/ticketRepository.ts` - `listOverdueForEscalation()` fetches active tickets with breached due dates.
4. `src/repositories/escalationRuleRepository.ts` - `findApplicable()` returns the candidate rules for the ticket's group and priority.
5. `src/repositories/ticketRepository.ts` - `markEscalated()` moves the ticket and stores the escalation timestamp.
6. `src/repositories/auditLogRepository.ts` - `create()` records the escalation event for operators.
7. Returns `200` with `{ checked, escalated }`


## Line-numbered trace: `POST /api/tickets`

Every line number below was checked with `cat -n` on the named file. There are **no explicit transactions** in this codebase (`grep -rn '\$transaction' src` finds 0 matches), so each database call marked **[DB]** auto-commits on its own.

| # | Where | What happens | On failure |
| --- | --- | --- | --- |
| 1 | `src/app/api/tickets/route.ts:32` | `createRepositories()` returns module-level singletons (`src/server/container.ts:21-29,68-80`) | n/a |
| 2 | `route.ts:33` → `src/lib/middleware/withRole.ts:22` → `withAuth.ts:31` | Read the `ticket_session` cookie | No cookie: `withAuth` returns a 401 `Response`, which `withRole.ts:23` fails to recognise (F1). `withRole.ts:27` then throws a `TypeError`, and the client gets a framework 500 |
| 3 | `withAuth.ts:36` **[DB]** | `findByTokenHash(sha256(cookie))` | As in row 2 |
| 4 | `withAuth.ts:37` | `expiresAt <= now` means expired | As in row 2 |
| 5 | `withAuth.ts:42` **[DB]** | Load the user by `session.userId` | As in row 2 |
| 6 | `withRole.ts:27` | `hasCapability(user, "ticket:create")`. All four roles have it (`permissions.ts:25,35,45,50`) | n/a |
| 7 | `route.ts:38-42` | `readJsonBody()` swallows JSON errors to `null` (`src/lib/http/requestBody.ts:1-7`), then `createTicketSchema.safeParse()` | `400 INVALID_INPUT` with `parsed.error.flatten()` as `details` |
| 8 | `src/services/ticketService.ts:71-73` | A customer may only file into their own group | `403 FORBIDDEN` (thrown inside the route's `try`, so it *is* delivered) |
| 9 | `ticketService.ts:75-78` **[DB]** | The group must exist | `422 INVALID_STATE` "Support group does not exist" |
| 10 | `ticketService.ts:80-84` **[DB]** | `findBestMatch()` loads candidate rules ordered by `createdAt asc`, scores them, and picks the highest score (`assignmentRuleRepository.ts:14-38`) | n/a |
| 11 | `ticketService.ts:89-105` **[DB]** | User target: validate the user and keep the group. Group target: switch `finalGroupId` *without checking that the group still exists* | `404` if the rule's user is gone; `422` if the target is a customer or in another group. **Every ticket matching that rule then fails** until the rule is fixed; rules cannot be edited or deactivated through the API |
| 12 | `ticketService.ts:107` **[DB]** | SLA lookup by `(finalGroupId, priority)`, ignoring `isActive` | `null` means no due dates |
| 13 | `ticketService.ts:110-118` **[DB] commit #1** | Insert the ticket with computed due dates | Prisma error: `500` with the raw message (`handleServiceError.ts:31-32`). If `finalGroupId` came from a stale rule, the foreign key fails here |
| 14 | `ticketService.ts:120-131` **[DB] commit #2** | Insert the `ticket.created` audit row | **Leftover:** the ticket from commit #1 exists with no audit row, and the client gets 500 for a ticket that was in fact created. A retry creates a duplicate (there is no idempotency key) |
| 15 | `route.ts:46` | `201 { ticket }` | |

## Line-numbered trace: `PATCH /api/tickets/:ticketId`

| # | Where | What happens | On failure |
| --- | --- | --- | --- |
| 1 | `src/app/api/tickets/[ticketId]/route.ts:35` | `withRole(..., "ticket:update:any")` | Customer: `withRole` returns 403, the route ignores it, and the service throws on the undefined user, giving `500` (F1) |
| 2 | `route.ts:40-44` | Zod checks the enum only, plus an optional `note` of 1-2000 characters | `400 INVALID_INPUT` |
| 3 | `ticketService.ts:141-143` | Second capability check (defence in depth) | `403` (would be delivered, but F1 crashes before it) |
| 4 | `ticketService.ts:145` → `:47-56` **[DB]** | `findById()`, then `mayReadTicket()` | `404 NOT_FOUND` / `403 FORBIDDEN` |
| 5 | `ticketService.ts:146` → `ticketDomain.ts:18-23` | Transition check against the status *as read in step 4* | `422 INVALID_STATE` "Invalid ticket transition from X to Y" |
| 6 | `ticketService.ts:148-151` | Compute `firstResponseAt` / `resolvedAt` / `closedAt` | n/a |
| 7 | `ticketService.ts:153-159` → `ticketRepository.ts:49-57` **[DB] commit #1** | `update where { id }`, with no `status` predicate | **Race:** two requests that both read `OPEN` can both pass step 5 (F10) |
| 8 | `ticketService.ts:161-172` **[DB] commit #2** | `ticket.status_updated` audit row with `{from, to, note}` | **Leftover:** the status changed but there is no audit row, and the client sees 500 |
| 9 | `route.ts:48` | `200 { ticket }` | |

## Line-numbered trace: `POST /api/tickets/:ticketId/comments`

| # | Where | What happens | On failure |
| --- | --- | --- | --- |
| 1 | `comments/route.ts:19` | `withAuth()` only; there is no capability check, so `ticket:comment:*` is never consulted | Unauthenticated: guard ignored (F1), then `getTicket()` runs a query and crashes, giving `500` |
| 2 | `comments/route.ts:24-28` | `body` of 1-4000 characters, `isInternal` defaulting to `false` | `400` |
| 3 | `ticketService.ts:251` **[DB]** | `getTicket()`, which does the visibility check | `404` / `403` (also hits customers whose ticket changed group, F6) |
| 4 | `ticketService.ts:252-254` | Customers cannot post internal notes | `403` |
| 5 | `ticketService.ts:256-264` | Own ticket (customer), same group (staff), or admin | `403` |
| 6 | `ticketService.ts:266-271` **[DB] commit #1** | Insert the comment | |
| 7 | `ticketService.ts:273-279` **[DB] commit #2** | First public staff reply on a ticket with no `firstResponseAt` sets it | **Leftover:** comment saved, SLA timestamp missing, 500 |
| 8 | `ticketService.ts:281-288` **[DB] commit #3** | `ticket.comment_added` audit row (`entityId` is the *ticket* id, not the comment id) | **Leftover:** comment saved without an audit row |
| 9 | `comments/route.ts:32` | `201 { ok: true }`. The new comment is not returned | |

## Line-numbered trace: `POST /api/tickets/:ticketId/assign`

| # | Where | What happens | On failure |
| --- | --- | --- | --- |
| 1 | `assign/route.ts:19` | `withRole(..., "ticket:assign")`. `ADMIN`, `MANAGER` **and `AGENT`** hold it (`permissions.ts:27,37,47`) | Customer: `500` (F1), not `403` |
| 2 | `assign/route.ts:24-28` | At least one of `assigneeId`/`supportGroupId`, plus a required `reason` | `400` "Provide either an assignee or a target group." The dashboard's Assign button with an empty input sends `assigneeId: null` and lands here (`TicketCard.tsx:91-94`) |
| 3 | `ticketService.ts:186-191` **[DB]** | Readable, *and* (admin or same group) | `403` |
| 4 | `ticketService.ts:193-198` **[DB]** | Target group must exist | `422` |
| 5 | `ticketService.ts:200-201` | Defaults: `assigneeId ?? null`, so **a group-only request also clears the current assignee** | n/a |
| 6 | `ticketService.ts:203-218` **[DB]** | Assignee must exist and not be a customer. Non-admins must stay in the ticket's group. The ticket follows the assignee's group | `404` / `422` / `403` |
| 7 | `ticketService.ts:220-222` | Only admins may move a ticket to another group | `403` |
| 8 | `ticketService.ts:224-228` **[DB] commit #1** | `assign()`. There is no status check, so `CLOSED` tickets can be reassigned | |
| 9 | `ticketService.ts:230-241` **[DB] commit #2** | `ticket.assigned` audit row with `reason` | Leftover as in the other flows |

## Line-numbered trace: `POST /api/cron/escalations`

| # | Where | What happens | On failure |
| --- | --- | --- | --- |
| 1 | `cron/escalations/route.ts:12-15` | `CRON_SECRET` unset | `500 MISCONFIGURED` |
| 2 | `route.ts:17-20` | Header compared with `!==`, which is not constant-time | `401 UNAUTHORIZED` (this one *is* delivered: a direct `return`, not a guard check) |
| 3 | `escalationService.ts:32` → `ticketRepository.ts:92-101` **[DB]** | Status in `NEW`/`OPEN`/`PENDING` and either deadline past. No `escalatedAt` filter | |
| 4 | `escalationService.ts:36-39` | `dueAt = resolutionDueAt ?? firstResponseDueAt`; skip if `dueAt > now` | First-response breaches skipped (F4) |
| 5 | `escalationService.ts:41-49` **[DB]** | Rules for the group and priority, `afterMins asc`; pick (always `rules[0]`, F3) | No rule: skip |
| 6 | `escalationService.ts:51-65` **[DB]** | Resolve the target. A user target moves the ticket to *the user's* group | Missing or customer user, or missing group: skip silently (no log, no audit) |
| 7 | `escalationService.ts:67-72` **[DB] commit per ticket** | `markEscalated()` sets group and assignee (a group-only rule sets `assigneeId` to `null`) and `escalatedAt` | **The route has no `try`.** A throw here aborts the sweep with a framework 500; tickets already escalated in this run stay escalated |
| 8 | `escalationService.ts:75-86` **[DB] commit per ticket** | `ticket.escalated` audit row with `actorId: null` | Leftover: escalated with no audit |
| 9 | `route.ts:23` | `200 { checked, escalated: [{ticketId, target}] }`. `checked` counts loaded rows, including those skipped in step 4 | |

## Real HTTP status codes, by source

| Status | `code` | Produced by | Delivered? |
| --- | --- | --- | --- |
| 200 | – | `GET /api/tickets`, `GET/PATCH /api/tickets/:id`, `POST .../assign`, login, logout, `GET /api/auth/me` (also when *un*authenticated: `200 {}`), `GET` rules/SLAs, cron | yes |
| 201 | – | `POST /api/tickets`, comments, rules, SLAs | yes |
| 400 | `INVALID_INPUT` | Any `safeParse` failure; missing `groupId` query on `GET` rules/SLAs (`rules/assignment/route.ts:22-25`, `slas/route.ts:22-25`) | yes |
| 401 | `UNAUTHORIZED` | `AuthenticationError` from login (`handleServiceError.ts:15-16`); bad cron secret | yes |
| 401 | `UNAUTHORIZED` | `withAuth()` (missing, invalid or expired session) | **no**: becomes 500 or `200 {}` (F1) |
| 403 | `FORBIDDEN` | `ForbiddenError` thrown in services (`handleServiceError.ts:19-20`) | yes |
| 403 | `FORBIDDEN` | `withRole()` capability failure | **no**: becomes 500 or 400 (F1) |
| 404 | `NOT_FOUND` | `NotFoundError` (`handleServiceError.ts:23-24`) | yes |
| 422 | `INVALID_STATE` | `ValidationDomainError`: illegal transition, missing group, bad rule target (`handleServiceError.ts:27-28`) | yes |
| 500 | `INTERNAL_ERROR` | Any other `Error`, with the raw message (`handleServiceError.ts:31-32`) | yes |
| 500 | `MISCONFIGURED` | `CRON_SECRET` unset | yes |
| 500 | (framework) | Exceptions outside a `try`: `withRole.ts:27` on a 401, anything thrown in the cron sweep | yes |

Note that "missing group" is `422` on ticket creation (`ticketService.ts:77`) but `404` for a rule's *target* group (`ruleService.ts:95`). The same condition gets different status codes.
