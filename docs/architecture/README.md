# Architecture Overview
Atlas Support is a Next.js App Router application with a thin UI, REST API routes, a service layer for business rules, and Prisma-backed repositories for data access. The code is deliberately split so request handling, validation, permissions, and persistence are easy to trace in separate files.

## Top-Level Map
- `src/app/` holds pages and API routes.
  - Example page: `src/app/page.tsx` renders the dashboard shell.
  - Example route: `src/app/api/tickets/route.ts` handles list/create ticket requests.
- `src/components/` holds client components that only orchestrate hooks and forms.
  - Example: `src/components/dashboard/Dashboard.tsx` renders the ticket console.
  - Example: `src/components/auth/LoginPanel.tsx` renders the sign-in form.
- `src/hooks/` holds React Query wrappers over the REST API.
  - Example: `src/hooks/useTickets.ts` centralizes ticket queries and mutations.
- `src/services/` holds business logic.
  - Example: `src/services/ticketService.ts` owns ticket lifecycle, assignment, and comment rules.
  - Example: `src/services/escalationService.ts` owns the cron-style escalation sweep.
- `src/repositories/` holds Prisma adapters and query boundaries.
  - Example: `src/repositories/ticketRepository.ts` scopes ticket reads and writes.
  - Example: `src/repositories/assignmentRuleRepository.ts` resolves routing rules.
- `src/lib/` holds shared technical primitives.
  - Example: `src/lib/middleware/withAuth.ts` verifies the session cookie.
  - Example: `src/lib/validation/ticketSchemas.ts` defines request payload boundaries.
- `src/domain/` holds pure policy helpers that are easier to test than database code.
  - Example: `src/domain/ticketDomain.ts` defines valid lifecycle transitions.
  - Example: `src/domain/ticketVisibility.ts` builds the visibility filter used by ticket lists.
- `prisma/` holds schema and seed data.
  - Example: `prisma/schema.prisma` defines the data model.
  - Example: `prisma/seed.ts` seeds users, groups, SLAs, and automation rules.
- `docs/` contains the code-anchored learning material you are reading now.

## How A Request Moves
The request path is intentionally linear:
`src/app/api/.../route.ts` parses HTTP input, `src/lib/middleware/withAuth.ts` or `withRole.ts` verifies identity and capability, `src/lib/validation/*.ts` parses payloads, `src/services/*.ts` enforces business rules, and `src/repositories/*.ts` issues Prisma queries.

This separation matters because it lets you review a request in layers:
transport, auth, validation, domain rule, and persistence.


## How to run it (from `package.json`)

| Script | Command | What it does |
| --- | --- | --- |
| `dev` | `next dev` | Web app and REST API |
| `build` / `start` | `next build` / `next start` | Production build and server |
| `lint` | `next lint` | Lint |
| `test` | `vitest run` | Four test files, six `it` blocks (see `docs/learning/testing-rationale.md`) |

What `package.json` does **not** give you, and what you have to supply yourself:

- **Environment.** `DATABASE_URL` (PostgreSQL, `prisma/schema.prisma:5-8`) and `CRON_SECRET` (`src/app/api/cron/escalations/route.ts:12-15`; without it the sweep returns `500 MISCONFIGURED`). The repo has no `.env.example`.
- **Schema setup.** The repo has no `prisma/migrations/` directory, so you would need `prisma db push` or `prisma migrate dev` to create a migration first. Read finding F2 before you try: the schema as written is likely to fail Prisma validation.
- **Seeding.** `prisma/seed.ts` exists, but there is no `"prisma": { "seed": ... }` entry in `package.json` and no `tsx`/`ts-node` dependency to run it. When it does run, it creates two groups (Platform, Billing), three SLA policies, four users (`admin@`, `manager@`, `agent@`, `customer@atlas.local`, all with password `Password123!`, `prisma/seed.ts:23,57-88`), one assignment rule and one escalation rule. The login form comes pre-filled with the admin credentials (`src/components/auth/LoginPanel.tsx:16-17`).
- **A scheduler.** Nothing in the repo calls `POST /api/cron/escalations`. You have to send it yourself with the `x-cron-secret` header.

Seed consequence worth knowing before you click around: the only `CUSTOMER` belongs to **Billing** (`seed.ts:80-86`), but the only `MANAGER` and `AGENT` belong to **Platform** (`seed.ts:66-79`). Staff list visibility is by group (`src/domain/ticketVisibility.ts:21`), so tickets the seeded customer creates are visible only to the admin.

## Implemented vs implied (verified)

The product vocabulary (SLA, escalation, assignment rules, RBAC, audit) suggests more than the code delivers. Every row below was checked against the source.

| Capability | What the docs/UI imply | What the code does | Evidence |
| --- | --- | --- | --- |
| Ticket lifecycle | A state machine | **Yes.** 11 legal moves out of 25 ordered pairs (counted by running the table, see testing-rationale C1). There are no self-transitions, and `CLOSED` can only go back to `OPEN` | `src/domain/ticketDomain.ts:10-23` |
| SLA due dates | SLA timers | **Stamped once, at creation.** `now + minutes` of wall-clock time, with no business hours. They are not recomputed on reopen, on a group move or on escalation. `updateDueDates()` exists but has no caller | `src/services/ticketService.ts:21-23,107-118`; `src/repositories/ticketRepository.ts:70-78` |
| SLA pause | "Pending" usually pauses the clock | **No.** `PENDING` tickets are swept like `NEW`/`OPEN` | `ticketRepository.ts:94` |
| SLA `isActive` | Deactivating a policy stops it applying | **No.** The lookup ignores `isActive` | `src/repositories/slaPolicyRepository.ts:12-19` |
| First-response SLA | Breach triggers escalation | **No** while the resolution deadline is still in the future (F4) | `src/services/escalationService.ts:36-38` |
| Escalation threshold | Rule fires `afterMins` minutes after breach | **No.** The first applicable rule fires on any breach (F3) | `escalationService.ts:46` |
| Escalation scheduling | Cron | **An HTTP endpoint only.** It has a shared-secret check and no scheduler in the repo | `src/app/api/cron/escalations/route.ts:11-24` |
| Assignment rules | Routing | **Yes, at creation only.** Best match is chosen by score, and ties go to the oldest rule | `src/repositories/assignmentRuleRepository.ts:12-39` |
| RBAC | 11 capabilities | **5 are checked anywhere** (`ticket:create`, `ticket:update:any`, `ticket:assign`, `rule:write`, `sla:write`). `ticket:read:any`, `ticket:read:own`, `ticket:update:own`, `ticket:comment:any`, `ticket:comment:own` and `audit:read` appear only in the map | `src/lib/auth/permissions.ts:9-51`; `grep -rn "withRole(\|hasCapability(" src` |
| 401/403 responses | Returned by middleware | **Not delivered.** The route guards never fire (F1) | `src/lib/middleware/withRole.ts:23`, 12 route files |
| Group scoping of rules | "Rules must remain group-bound" (`assignmentRuleRepository.ts:42`) | **Role-only.** Any `MANAGER` can manage any group's rules and SLAs (F7) | `src/services/ruleService.ts:31-42,69-76,121-128,153-160` |
| Audit log | Operators' breadcrumb trail | **Write-only.** `listForTicket()` has no caller, and no route reads audit rows | `src/repositories/auditLogRepository.ts:25-30` |
| Comments / internal notes | Internal notes hidden from customers | **Write-only.** No endpoint or UI reads comments back, so `isInternal` is stored but never used to filter anything. The UI always sends `isInternal: false` | `src/repositories/ticketCommentRepository.ts:11-14`; `src/components/dashboard/TicketCard.tsx:75` |
| Atomicity | Audit "after the primary mutation" | **No transactions anywhere.** `grep -rn '\$transaction' src` finds 0 matches | F10 |
| Multi-tenancy | Not claimed | **No** (stated honestly in `auth-and-permissions.md`) | |
| `RuleAction` enum | Rule types | **Unused.** No reference outside the schema | `prisma/schema.prisma:32-36` |

## Verified findings (read these before changing anything)

"Reproduced" means the logic was copied into a plain Node script and run with `node --test` (11 checks, all passing; listed in `docs/learning/testing-rationale.md`). "Traced" means it was followed through the code by hand. Running the real thing needs PostgreSQL plus installed dependencies, and neither was available for this review.

- **F1: no route ever returns the middleware's 401 or 403 (Reproduced).** `apiError()` returns `NextResponse.json(...)` (`src/lib/http/apiError.ts:17-22`), which is a `Response`. Every caller tests the result with `if ("error" in auth)` (`withRole.ts:23` and all 12 route guards, for example `src/app/api/tickets/route.ts:19,34`). `"error" in <Response>` is `false`: the JSON body has an `error` key, but the object doesn't. Running it gave `"error" in Response: false | in subclass: false | status: 401`. Consequences:
  - Unauthenticated call to a `withRole` route: `withRole.ts:27` calls `hasCapability(undefined, ...)`, which throws `TypeError: Cannot read properties of undefined (reading 'role')` (reproduced) outside any `try`. The framework turns that into a generic 500.
  - Customer calling `PATCH /api/tickets/:id` or `POST .../assign`: `withRole` returns a 403 that the route ignores. The service then throws on the undefined user inside the route's `try`, and `handleServiceError()` returns `500 INTERNAL_ERROR` carrying the raw `TypeError` message (`src/lib/http/handleServiceError.ts:31-32`).
  - Unauthenticated `GET /api/auth/me`: returns `200 {}`, because `{ user: auth.user }` serialises to `{}` (reproduced; `src/app/api/auth/me/route.ts:14-18`). The dashboard happens to render "Not signed in" because `me.data.user` is falsy.
  - Unauthenticated `GET /api/tickets/:id`: `findById()` runs *before* the user is touched (`src/services/ticketService.ts:47-52`). A missing id gives `404` and an existing id gives `500`, which makes the endpoint an existence oracle (low impact: ids are cuids).
  - **It fails closed by accident.** Every service method touches `auth` before its first write (`ticketService.ts:39-41,71,141,182,251`; `ruleService.ts:32,45,69,121,153`), so no row is written. The fix is a type-safe guard such as `if (auth instanceof Response) return auth;`. TypeScript may already flag `auth.user` on the un-narrowed union; `tsc` was not run because dependencies are not installed.
- **F2: the Prisma schema is likely to fail validation (Traced).** Five relation fields have no opposite field: `Ticket.slaPolicy` (`prisma/schema.prisma:86`; `SlaPolicy` has no `Ticket[]`), `AssignmentRule.targetGroup` and `.targetUser` (`:138,140`), and `EscalationRule.targetGroup` and `.targetUser` (`:156,158`). In addition, `AssignmentRule` and `EscalationRule` each have two unnamed relations to `SupportGroup` (`:134,138` and `:152,156`), which Prisma rejects as ambiguous. Prisma requires both sides of every relation, so `prisma generate` would stop before producing a client, and everything that imports `@prisma/client` (all services, and all four test files, directly or through source imports) would fail with it. Not confirmed by running `prisma validate`, because the CLI is not installed. Confirm it first if you set the project up.
- **F3: `afterMins` never delays an escalation (Reproduced).** `findApplicable()` sorts rules by `afterMins` ascending (`src/repositories/escalationRuleRepository.ts:20`). `rules.find(c => c.afterMins <= breached) ?? rules[0]` (`escalationService.ts:46`) therefore always yields `rules[0]`: either it qualifies, or nothing larger does and the fallback picks it anyway. The run printed `r60` for 0, 1, 59, 60, 239, 240 and 10000 breached minutes. The seeded rule "escalates ... after 60 minutes" (`seed.ts:102-111`) really fires on the first sweep after any breach.
- **F4: a missed first response never escalates on its own (Reproduced).** `dueAt = ticket.resolutionDueAt ?? ticket.firstResponseDueAt` (`escalationService.ts:36`). Both deadlines are always set together (`ticketService.ts:116-117`), so `dueAt` is always the resolution deadline, and `dueAt > now` skips the ticket (`:37`). A ticket 60 minutes past its first-response SLA, with resolution due tomorrow, gave `skipped: true`. `firstResponseAt` is never consulted by the sweep, so answered tickets are still loaded by the query (`ticketRepository.ts:95-98`).
- **F5: escalation is not idempotent (Traced).** `listOverdueForEscalation()` does not filter on `escalatedAt` (`ticketRepository.ts:92-101`), and `grep -rn escalatedAt src` shows the field is only ever written. A ticket still overdue after escalation is re-escalated, with a new `ticket.escalated` audit row, on every sweep whenever its (new) group has an applicable rule: for example a rule with a `targetUserId` in the same group, or a `targetGroupId` equal to the source group. In the seed the target group Billing has no rules, so it stops after one hop. A reopened ticket keeps its old, past `resolutionDueAt` and is escalated on the next sweep.
- **F6: customers can see tickets they cannot open (Reproduced).** The list filter for a customer is `{ createdById }` (`src/domain/ticketVisibility.ts:24`). The direct-read check also requires `user.supportGroupId === ticketGroupId` (`src/lib/auth/permissions.ts:74`). Any group change makes the customer's own ticket appear in `GET /api/tickets` but return `403` from `GET /api/tickets/:id` and from `POST .../comments` (which calls `getTicket()` first, `ticketService.ts:251`). Group changes happen through an assignment rule with `targetGroupId` at creation (`ticketService.ts:103-104`), an admin move (`:220-228`) or escalation (`escalationService.ts:67-72`). Reproduced output: `in list: true direct read allowed: false`.
- **F7: rule and SLA management is not group-scoped (Traced).** `RuleService` checks only the capability and that the group exists (`ruleService.ts:31-42,44-55,69-76,121-128,153-160`). It never compares `auth.supportGroupId` with `input.groupId`. Escalation rules also skip the "target user must be in the same group" check that assignment rules have (`:87-89` vs `:162-170`), and the sweep then moves the ticket into that user's group (`escalationService.ts:59`).
- **F8: SLA policies cannot really be deactivated or replaced (Traced).** `findByGroupAndPriority()` is a `findUnique` on `groupId_priority` with no `isActive` filter (`slaPolicyRepository.ts:14-18`). `@@unique([groupId, priority])` (`schema.prisma:127`) blocks creating a replacement, and there is no update route. A duplicate create raises a Prisma unique-constraint error, which comes back as `500` with the raw Prisma message (`handleServiceError.ts:31-32`).
- **F9: `handleServiceError()` leaks internal messages (Traced).** Any non-domain `Error`, Prisma errors included, is returned verbatim with status 500 (`handleServiceError.ts:31-32`). Its own header calls this the junior trap (`:5`). Combined with F1, clients see JavaScript `TypeError` text.
- **F10: no transactions; check-then-write races (Traced).** Each repository call is its own auto-committed statement. `createTicket()` writes the ticket and then the audit row (`ticketService.ts:110-131`). `addComment()` makes three separate writes (`:266-288`). The sweep does `markEscalated()` and then the audit write (`escalationService.ts:67-86`). A failure between them leaves a mutation with no audit row. `updateTicketStatus()` validates against a status it read earlier and updates by `id` alone (`ticketService.ts:145-159`; `ticketRepository.ts:49-57`), so two concurrent transitions can both pass `assertValidTransition()` and the last write wins.
- **F11: timestamp stamping is lossy (Reproduced).** Any status change out of `NEW` sets `firstResponseAt` (`ticketService.ts:149`), so closing a `NEW` ticket counts as a "first response". Reopening (`RESOLVED`/`CLOSED` → `OPEN`) keeps the old `resolvedAt`/`closedAt` (`:150-151`).

## About these docs

This revision took the ten architecture and learning docs from 5,270 words to 15,522 words (about 2.9 times as many) (measured with `wc -w` over `docs/**/*.md` before and after). Everything added is limited to what the code supports: line-referenced traces, findings labelled Reproduced or Traced, and checks that were actually run with `node --test`. The application is about 3,000 lines of code (TypeScript/TSX plus the Prisma schema and seed, excluding tests; `git ls-files` + `wc -l`). Stretching that to five to seven times the original word count would have meant padding or speculation, so the expansion was deliberately capped. Nothing here was verified against a running database, because no dependencies are installed in this checkout and Docker/PostgreSQL were not used.
