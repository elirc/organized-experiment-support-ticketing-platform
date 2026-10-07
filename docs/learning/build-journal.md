# Build Journal

## Stage Log
1. Project summary and architecture decision: built a support ticketing platform with explicit roles, SLAs, escalation, and assignment rules because those are the real backend patterns a junior-to-mid engineer needs to practice.
2. Stack choice: used Next.js App Router, TypeScript, Prisma, Zod, Tailwind, and React Query because they support a realistic CRUD product without hiding the backend boundary.
3. Domain model design: modeled users, support groups, tickets, comments, SLA policies, assignment rules, escalation rules, sessions, and audit logs because those entities explain the product and the learning flow.
4. Auth and permissions design: chose opaque cookie sessions plus capability-based RBAC because that makes the auth boundary explicit and testable.
5. API and validation design: used REST route handlers plus Zod schemas because it keeps request parsing, permission checks, and business logic reviewable.
6. Core workflows and background sweep: built ticket lifecycle, assignment, SLA stamping, escalation, and cron-style sweep logic because those are the load-bearing behaviors in a support product.
7. UI shell and query layer: added a small dashboard and login form with React Query so the front end demonstrates the flows without hosting business rules.
8. Tests and docs: added targeted tests for auth, validation, state transitions, and data isolation, then wrote code-anchored docs to make the codebase teachable.

## PR Slices

### Slice 1 - Scaffold and domain foundation
Purpose: establish the TypeScript/Next/Prisma skeleton and the core domain rules before any request handler exists.
Files with novel logic:
- `prisma/schema.prisma`
- `src/domain/ticketDomain.ts`
- `src/domain/ticketVisibility.ts`
- `src/lib/prisma.ts`
Reviewer focus:
- `prisma/schema.prisma`: verify the support-group relationships and the compound SLA key near the model definitions.
- `src/domain/ticketDomain.ts`: verify the transition map and the exception path around `assertValidTransition()`.
- `src/domain/ticketVisibility.ts`: verify the fail-closed branch for missing support-group context.
Junior reviewer blind spot: approving the schema without checking how the visibility helper turns ownership into a query filter.

### Slice 2 - Auth and permission boundary
Purpose: build session login/logout plus capability enforcement before the rest of the app can trust identity.
Files with novel logic:
- `src/lib/auth/session.ts`
- `src/lib/auth/password.ts`
- `src/lib/auth/permissions.ts`
- `src/lib/middleware/withAuth.ts`
- `src/lib/middleware/withRole.ts`
- `src/services/authService.ts`
- `src/repositories/sessionRepository.ts`
- `src/repositories/userRepository.ts`
Reviewer focus:
- `src/services/authService.ts`: verify the raw token is created once and only the hash is persisted.
- `src/lib/middleware/withAuth.ts`: verify the session expiry check and the DB-backed lookup happen before the request is trusted.
- `src/lib/auth/permissions.ts`: verify the role-capability map matches the product roles.
Junior reviewer blind spot: approving the login flow because the cookie exists, without verifying the hashed session lookup.

### Slice 3 - Ticket lifecycle and request handlers
Purpose: implement create/read/update/assign/comment flows for tickets and keep business rules in the service layer.
Files with novel logic:
- `src/services/ticketService.ts`
- `src/repositories/ticketRepository.ts`
- `src/repositories/ticketCommentRepository.ts`
- `src/repositories/supportGroupRepository.ts`
- `src/app/api/tickets/route.ts`
- `src/app/api/tickets/[ticketId]/route.ts`
- `src/app/api/tickets/[ticketId]/assign/route.ts`
- `src/app/api/tickets/[ticketId]/comments/route.ts`
Reviewer focus:
- `src/services/ticketService.ts`: verify status transitions, assignment checks, and the first-response timestamp branch.
- `src/repositories/ticketRepository.ts`: verify visibility scoping and the separate timing write helper.
- `src/repositories/supportGroupRepository.ts`: verify the repository is used to fail closed on invalid group ids.
- `src/app/api/tickets/[ticketId]/assign/route.ts`: verify the permission gate fires before the payload is handed to the service.
Junior reviewer blind spot: approving the UI and route handlers while missing the ownership filter in the repository.

### Slice 4 - Rules, SLA, and escalation automation
Purpose: add the operational controls that change future ticket routing and process overdue work.
Files with novel logic:
- `src/services/ruleService.ts`
- `src/services/escalationService.ts`
- `src/repositories/assignmentRuleRepository.ts`
- `src/repositories/slaPolicyRepository.ts`
- `src/repositories/escalationRuleRepository.ts`
- `src/app/api/rules/assignment/route.ts`
- `src/app/api/rules/escalation/route.ts`
- `src/app/api/slas/route.ts`
- `src/app/api/cron/escalations/route.ts`
Reviewer focus:
- `src/services/ruleService.ts`: verify target-user validation and the permission gates on rule creation.
- `src/repositories/assignmentRuleRepository.ts`: verify the explicit scoring logic instead of enum-order guessing.
- `src/services/escalationService.ts`: verify the breach-time calculation and audit logging.
Junior reviewer blind spot: approving the automation endpoints without checking that rule creation cannot target invalid users or groups.

### Slice 5 - UI and React Query wiring
Purpose: present the flows in a minimal dashboard without pushing business rules into React.
Files with novel logic:
- `src/hooks/apiClient.ts`
- `src/hooks/useAuth.ts`
- `src/hooks/useTickets.ts`
- `src/components/auth/LoginPanel.tsx`
- `src/components/dashboard/Dashboard.tsx`
- `src/components/dashboard/TicketCard.tsx`
- `src/app/providers.tsx`
- `src/app/layout.tsx`
- `src/app/page.tsx`
- `src/app/login/page.tsx`
Reviewer focus:
- `src/hooks/useTickets.ts`: verify the query key and mutation URLs line up with the API routes.
- `src/components/dashboard/TicketCard.tsx`: verify hooks are isolated per ticket row, not created in a loop.
- `src/components/dashboard/Dashboard.tsx`: verify the form only pre-fills from session data and does not duplicate backend rules.
Junior reviewer blind spot: approving a UI that looks right while letting it silently call the wrong endpoint shape.

### Slice 6 - Tests and documentation
Purpose: codify the highest-risk behaviors and then document the code paths that implement them.
Files with novel logic:
- `src/tests/permissions.test.ts`
- `src/tests/validation.test.ts`
- `src/tests/status-transition.test.ts`
- `src/tests/dataIsolation.test.ts`
- `docs/architecture/*`
- `docs/learning/*`
Reviewer focus:
- `src/tests/status-transition.test.ts`: verify the fake repository actually drives the service path that matters.
- `src/tests/dataIsolation.test.ts`: verify the visibility helper matches the repository contract.
- `docs/learning/flow-traces.md`: verify each trace matches real file/function names, not a conceptual summary.
Junior reviewer blind spot: treating the docs as a postscript instead of checking that they match the actual code.

---

## Retrospective: journal claims vs the code

The journal above records what each slice *intended*. This table checks each claim against the committed code. The repo's history is a single import commit (`git log --oneline` shows one entry), so the slices cannot be checked as separate PRs, only as end states.

| Slice / stage | Claim | Verdict | Evidence |
| --- | --- | --- | --- |
| Stage 2 | Next.js App Router, TypeScript, Prisma, Zod, Tailwind, React Query | **True** | `package.json` dependencies; `tailwind.config.ts`; `src/app/providers.tsx:10` |
| Slice 1 | "compound SLA key" | **True** | `prisma/schema.prisma:127` |
| Slice 1 | Support-group relationships are sound | **Doubtful.** Five relation fields lack opposite fields, and two pairs are ambiguous (F2). The schema has probably never passed `prisma generate` | `schema.prisma:86,138,140,156,158` |
| Slice 1 | Visibility helper fails closed for missing group | **True** | `src/domain/ticketVisibility.ts:16-18`; C4 |
| Slice 2 | Raw token created once; only the hash is persisted | **True** | `src/services/authService.ts:31-38` |
| Slice 2 | Expiry and DB lookup happen "before the request is trusted" | **Half true.** They happen, but the failure result is not recognised by callers (F1) | `src/lib/middleware/withAuth.ts:36-39`; `withRole.ts:23` |
| Slice 2 | Role map matches product roles | **Partly.** `ADMIN` and `MANAGER` are identical; 6 of 11 capabilities are never checked | `src/lib/auth/permissions.ts:22-51` |
| Slice 3 | Status transitions, assignment checks, first-response branch in the service | **True**, with caveats F10 and F11 | `src/services/ticketService.ts:136-289` |
| Slice 3 | Assign route's permission gate "fires before the payload is handed to the service" | **False in effect.** The gate returns 403 but the route proceeds (F1) | `src/app/api/tickets/[ticketId]/assign/route.ts:19-31` |
| Slice 3 | `supportGroupRepository` used to fail closed on invalid group ids | **True** for request inputs; **not** for an assignment rule's `targetGroupId` at ticket creation | `ticketService.ts:75-78` vs `:103-104` |
| Slice 4 | "target-user validation and the permission gates on rule creation" | **Partly.** Target users are validated, but managers are not limited to their own group, and escalation targets are not group-checked (F7) | `src/services/ruleService.ts:69-98,153-177` |
| Slice 4 | "explicit scoring logic instead of enum-order guessing" | **True.** Ties go to the oldest rule (C8) | `src/repositories/assignmentRuleRepository.ts:30-38` |
| Slice 4 | "breach-time calculation and audit logging" | **Calculation exists but is not used as a threshold** (F3). First-response breach is ignored (F4). Audit is not atomic (F10) | `src/services/escalationService.ts:36-46,67-86` |
| Slice 5 | Hooks isolated per ticket row | **True.** Each `TicketCard` owns its mutations | `src/components/dashboard/TicketCard.tsx:26-28` |
| Slice 5 | Query keys and mutation URLs line up with the API routes | **True**, verified for all five endpoints | `src/hooks/useTickets.ts:35,44,58,72,86` |
| Slice 5 | UI does not duplicate backend rules | **True**, but it also does not hide actions the backend will reject (Resolve on `NEW`, staff actions for customers) | `TicketCard.tsx:46-63` |
| Stage 8 / Slice 6 | Targeted tests for auth, validation, state transitions, data isolation | **True as files** (4 files, 6 `it`). **Unverified as a passing suite:** there is no Vitest alias config, and Prisma generation is likely blocked | `src/tests/*`; `testing-rationale.md` |
| Slice 6 | Docs "match the actual code" | **Mostly.** Corrected in place: the schema-reachability claim, the delivered 403s, a diagram cardinality, the `ticketRepository` callers. Added: the Resolve-on-`NEW` caveat | this revision |

### What the journal leaves out

- **No migrations, no `.env.example`, no seed wiring.** The journal describes the product, not a runnable environment (see "How to run it" in `docs/architecture/README.md`).
- **No read path for comments or audit rows.** Two of the nine models are write-only from the app's point of view.
- **No rule lifecycle.** Rules and SLAs can be created but not updated, deactivated or deleted through the API.
- **No scheduler.** "cron-style" means an HTTP endpoint that someone else has to call.
