# Guided Reading Path

## Step 1 — `prisma/schema.prisma`
**Why read this:** This is the contract between the domain and the database, so it explains the whole shape of the system.
**What to look for:** The `Role`, `TicketPriority`, and `TicketStatus` enums plus the relationships among `User`, `SupportGroup`, `Ticket`, and the rule tables.
**What to trace:** `src/repositories/*Repository.ts` reads and writes these models; `src/services/ticketService.ts` and `src/services/ruleService.ts` consume them.
**What a junior would likely miss:** Compound uniqueness on `SlaPolicy` and the support-group relationships that make the app scope-aware.

## Step 2 — `src/lib/auth/permissions.ts`
**Why read this:** It is the central permission vocabulary for the app.
**What to look for:** The `roleCapabilities` map and the `hasCapability()` / `mayReadTicket()` helpers.
**What to trace:** `src/lib/middleware/withRole.ts` calls `hasCapability()`, and `src/services/ticketService.ts` calls `mayReadTicket()`.
**What a junior would likely miss:** Role checks are not enough by themselves; some data reads still need ownership or group checks.

## Step 3 — `src/lib/middleware/withAuth.ts`
**Why read this:** It is the session boundary for every protected route.
**What to look for:** Cookie extraction, session hash lookup, expiry verification, and user loading.
**What to trace:** `src/app/api/auth/me/route.ts`, `src/app/api/tickets/*/route.ts`, and `src/lib/middleware/withRole.ts` all depend on it.
**What a junior would likely miss:** The raw cookie value never becomes the database key; only the hash does.

## Step 4 — `src/domain/ticketVisibility.ts`
**Why read this:** It shows how a visibility rule becomes a Prisma filter.
**What to look for:** The branch that returns `{}` for admins, `supportGroupId` for staff, and `createdById` for customers.
**What to trace:** `src/repositories/ticketRepository.ts` calls `buildVisibleTicketWhere()`, and `src/tests/dataIsolation.test.ts` asserts it.
**What a junior would likely miss:** A query helper is often the real security boundary, not just a service method.

## Step 5 — `src/repositories/contracts.ts`
**Why read this:** It explains the service/repository boundary and the minimum surface each layer is allowed to use.
**What to look for:** The repository interfaces, especially `TicketRepository`, `SlaPolicyRepository`, and `AssignmentRuleRepository`.
**What to trace:** `src/services/*` depend on these interfaces, while `src/repositories/*` implements them.
**What a junior would likely miss:** The interface is part of the architecture, not just TypeScript plumbing.

## Step 6 — `src/repositories/supportGroupRepository.ts`
**Why read this:** It is the simplest example of a repository that exists purely to validate a trust boundary.
**What to look for:** `findById()` and `listAll()` and why the service layer insists on a real group row.
**What to trace:** `src/services/ticketService.ts`, `src/services/ruleService.ts`, and `src/services/escalationService.ts` call it.
**What a junior would likely miss:** Group ids are not just strings; they are a routing boundary.

## Step 7 — `src/repositories/ticketRepository.ts`
**Why read this:** It is the main data access layer for tickets.
**What to look for:** `listVisible()`, `updateStatus()`, `markFirstResponse()`, and `markEscalated()`.
**What to trace:** `src/services/ticketService.ts` and `src/services/escalationService.ts` call these methods.
**What a junior would likely miss:** Using the wrong repository method can accidentally mix lifecycle writes with timing writes.

## Step 8 — `src/services/authService.ts`
**Why read this:** It owns login and logout behavior without leaking session mechanics into routes.
**What to look for:** `login()` and `logout()`, especially how session tokens are hashed before persistence.
**What to trace:** `src/app/api/auth/login/route.ts` and `src/app/api/auth/logout/route.ts` call this service.
**What a junior would likely miss:** Returning a user object is not enough if you forget to create the session row.

## Step 9 — `src/services/ticketService.ts`
**Why read this:** It is the core product logic for create, read, update, assign, and comment flows.
**What to look for:** `createTicket()`, `updateTicketStatus()`, `assignTicket()`, and `addComment()`.
**What to trace:** `src/app/api/tickets/route.ts`, `src/app/api/tickets/[ticketId]/route.ts`, `src/app/api/tickets/[ticketId]/assign/route.ts`, and `src/app/api/tickets/[ticketId]/comments/route.ts`.
**What a junior would likely miss:** SLA timing, assignment routing, and permissions all interact here.

## Step 10 — `src/services/ruleService.ts`
**Why read this:** It owns the admin-level rules used to route and time future tickets.
**What to look for:** `createAssignmentRule()`, `createSlaPolicy()`, and `createEscalationRule()`.
**What to trace:** `src/app/api/rules/assignment/route.ts`, `src/app/api/slas/route.ts`, and `src/app/api/rules/escalation/route.ts`.
**What a junior would likely miss:** Rule creation needs target validation, not just shape validation.

## Step 11 — `src/services/escalationService.ts`
**Why read this:** It shows how a background workflow uses the same domain and repository boundaries as a request handler.
**What to look for:** `runSweep()` and the escalation decision loop.
**What to trace:** `src/app/api/cron/escalations/route.ts` calls it; it then calls `src/repositories/ticketRepository.ts`, `src/repositories/escalationRuleRepository.ts`, and `src/repositories/auditLogRepository.ts`.
**What a junior would likely miss:** Background work still needs auditability and scoping, even when no user is waiting on the response.

## Step 12 — `src/app/api/tickets/route.ts`
**Why read this:** It is the clearest example of the request pipeline from HTTP to service to persistence.
**What to look for:** The `GET()` and `POST()` handlers and the way they delegate everything important.
**What to trace:** `src/lib/middleware/withAuth.ts`, `src/lib/middleware/withRole.ts`, `src/lib/validation/ticketSchemas.ts`, and `src/services/ticketService.ts`.
**What a junior would likely miss:** The route handler should be thin enough that you can explain it in one sentence.

## Step 13 — `src/components/dashboard/Dashboard.tsx`
**Why read this:** It shows how the UI stays dumb and just wires hooks to forms.
**What to look for:** The `useMe()`, `useTickets()`, and `useCreateTicket()` hooks plus the form prefill effect.
**What to trace:** It calls `src/components/dashboard/TicketCard.tsx`, `src/hooks/useAuth.ts`, and `src/hooks/useTickets.ts`.
**What a junior would likely miss:** Front-end state should not duplicate server-side business rules.

---

# Goal and Check ladder for the reading path

The thirteen steps above tell you *what* to read. This ladder gives each stage a goal and a check you can verify from the code alone, without a database. Answers cite exact lines so you can confirm them rather than trust them.

### After step 1 (schema)
**Goal:** find the enum that nothing uses, and the five relation fields with no opposite side.
**Check:** `RuleAction` (`prisma/schema.prisma:32-36`). The relation fields are `Ticket.slaPolicy` (`:86`), `AssignmentRule.targetGroup`/`targetUser` (`:138,140`) and `EscalationRule.targetGroup`/`targetUser` (`:156,158`). Then read finding F2 in `docs/architecture/README.md`.

### After step 2 (permissions)
**Goal:** list the capabilities that appear in a `withRole(...)` or `hasCapability(...)` call.
**Check:** `grep -rn "withRole(request\|hasCapability(" src` gives five: `ticket:create`, `ticket:update:any`, `ticket:assign`, `rule:write`, `sla:write`. The other six are declared and granted but never checked.

**Goal:** construct a user for whom `buildVisibleTicketWhere()` includes a ticket but `mayReadTicket()` refuses it.
**Check:** a `CUSTOMER` whose ticket's `supportGroupId` differs from their own (`src/domain/ticketVisibility.ts:24` vs `src/lib/auth/permissions.ts:74`). Reproduced as C3 in `testing-rationale.md`.

### After step 3 (withAuth)
**Goal:** say what `withAuth()` returns on failure, and whether `"error" in <that value>` is true.
**Check:** a `NextResponse` from `apiError()` (`src/lib/http/apiError.ts:17-22`). `"error" in` it is `false`, because the `error` key lives in the JSON body, not on the object. This is finding F1.

### After steps 4-7 (visibility, contracts, repositories)
**Goal:** find which ticket query has no visibility scoping, and decide whether that is a bug.
**Check:** `findById()` (`src/repositories/ticketRepository.ts:30-32`) and `listOverdueForEscalation()` (`:90-102`). The first is scoped afterwards by `mayReadTicket()` in `getTicket()`. The second is system work behind `CRON_SECRET`. Neither is a bug as such, but `findById()` running *before* the user check makes F1's existence oracle possible.

**Goal:** explain why the `-1` branches in `src/repositories/assignmentRuleRepository.ts:32-33` can never fire.
**Check:** the Prisma `where` (`:18-25`) already excludes rules whose non-null category or priority differs, so every row reaching the `map` scores 0, 2 or 4. The `.filter(score >= 0)` is dead in practice. C8 also shows that ties keep the `createdAt asc` order.

### After step 8 (auth service)
**Goal:** state two observable differences between "unknown email" and "wrong password".
**Check:** none in the response: both give `401 UNAUTHORIZED` "Invalid credentials" (`src/services/authService.ts:23,28`). The timing differs, because bcrypt runs only for known emails (`:26`).

### After step 9 (ticket service)
**Goal:** for `createTicket()`, list every way the final `supportGroupId` can differ from the one in the request.
**Check:** an assignment rule with a `targetUserId` whose user has a group (`src/services/ticketService.ts:102`; in practice the same group, because `:97-99` enforces it), or a rule with a `targetGroupId` (`:103-104`), which is unrestricted.

**Goal:** find the line that makes "close a brand-new ticket" count as a first response.
**Check:** `ticketService.ts:149`. Reproduced as C9.

### After step 10 (rule service)
**Goal:** find the asymmetry between assignment-rule and escalation-rule target validation.
**Check:** only assignment rules require the target user to be in the rule's group (`src/services/ruleService.ts:87-89`). Escalation rules check only "exists and not customer" (`:162-170`).

### After step 11 (escalation service)
**Goal:** given rules with `afterMins` 30 and 120 for a group, predict which fires for a ticket 5 minutes past its resolution deadline.
**Check:** the 30-minute rule. `find` returns `undefined` (5 < 30), and `?? rules[0]` picks it anyway (`src/services/escalationService.ts:46`). Reproduced as C5.

### After steps 12-13 (route and dashboard)
**Goal:** name the dashboard actions that cannot succeed for a seeded `customer@atlas.local`.
**Check:** Open, Resolve, Close and Assign on every ticket (`src/components/dashboard/TicketCard.tsx:46-98`), since they need staff capabilities. They currently fail as 500, not 403 (F1), and the card shows no error. Creating a ticket with the pre-filled group works, because the form pre-fills `supportGroupId` from `/api/auth/me` (`src/components/dashboard/Dashboard.tsx:42`).

### Capstone
**Goal:** write a three-line runbook for "customers say their urgent tickets disappeared."
**Check:** (1) check for an assignment rule with a `targetGroupId` on the customer's group (`ticketService.ts:103-104`) or an escalation (`ticket.escalated` audit rows), either of which changes the group; (2) the ticket is still in their list but `GET /api/tickets/:id` is 403 because of `permissions.ts:74`; (3) fix by relaxing the customer branch to `user.id === ownerId`, or by not moving customer tickets across groups.
