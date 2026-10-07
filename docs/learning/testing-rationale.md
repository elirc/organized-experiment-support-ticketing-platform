# Testing Rationale

## `src/tests/permissions.test.ts` - `withRole rejects a customer before they reach the assignment handler`
This test matters because the assignment endpoint is a high-risk mutation path, and a missing role gate would let the wrong actor re-route work. The test exercises the middleware boundary, which is exactly where a production auth bug should be stopped. Note what it does not cover: it calls `withRole()` directly and checks its return value, so it never exercises the route-level `if ("error" in auth)` check that ignores that 403 (finding F1 in `docs/architecture/README.md`).

What a more thorough production suite would add:
- an integration test that hits the real `POST /api/tickets/:ticketId/assign` route with seeded auth cookies
- a second case for a manager or admin role to prove the positive path still works
- a check that the response body shape stays stable when the middleware rejects

## `src/tests/validation.test.ts` - `rejects an SLA payload whose resolution window is shorter than first response`
This test matters because a bad SLA definition would poison every ticket created after it. Catching the invariant in Zod prevents the service layer from receiving a policy that cannot possibly be correct.

What a more thorough production suite would add:
- route-level tests for `POST /api/slas` and `POST /api/rules/*`
- a matrix of good and bad SLA inputs around boundary values
- persistence tests to ensure the created policy is stored with the same values that were validated

## `src/tests/status-transition.test.ts` - `rejects an invalid closed-to-pending transition`
This test matters because lifecycle bugs are expensive to repair once they are in production data, reporting, and audit history. The service path is the right place to enforce this because the database will otherwise accept the update happily.

What a more thorough production suite would add:
- tests for every allowed transition, not just the invalid one
- a route test for `PATCH /api/tickets/:ticketId`
- an audit log assertion that the rejected transition does not create a success event

## `src/tests/dataIsolation.test.ts` - `scopes agent visibility to the agent's support group instead of all tickets`
This test matters because support systems leak data most often through list endpoints, not just by letting someone open one record directly. The helper-level test is valuable because it locks the actual query shape that the repository depends on.

What a more thorough production suite would add:
- a Prisma-backed integration test that seeds two groups and verifies only the scoped rows come back
- a direct assertion on the repository method, not just the helper, once a test database exists
- a customer case that proves ownership filtering does not regress when new ticket states are added

## `src/tests/dataIsolation.test.ts` - `scopes customer visibility to tickets they created`
This test matters because a customer should never see another customer’s case history, and a support dashboard often reuses the same list endpoint for both staff and customers. The ownership filter is the security boundary here.

What a more thorough production suite would add:
- a route test for `GET /api/tickets` with a customer session cookie
- assertions for pagination and search terms so filtering cannot bypass the ownership clause
- a case that proves internal notes still stay hidden even when the ticket itself is visible

## `src/tests/dataIsolation.test.ts` - `blocks direct reads when a staff member is outside the ticket's support group`
This test matters because direct record reads are the usual bypass after list-view filters look correct. The direct-read helper is the last line of defense for one-ticket lookups, so it deserves its own assertion.

What a more thorough production suite would add:
- an integration test for `GET /api/tickets/:ticketId` using two seeded support groups
- a manager case and an admin case so the team can see the intended exception paths
- coverage for the case where a ticket is reassigned into a different support group mid-lifecycle

---

## Inventory (counted)

The tests described above do exist. `git ls-files 'src/tests/*'` lists four files containing six `it(...)` blocks in total:

| File | `it` blocks | What it really exercises | Mocks / fakes | Imports `@prisma/client`? |
| --- | --- | --- | --- | --- |
| `src/tests/permissions.test.ts` | 1 | `withRole()` with a customer session, asserting a 403 `Response` | Hand-written `FakeSessionRepository`, `FakeUserRepository` | Indirectly, via `withRole` → `permissions.ts:7` (also imports `next/server`) |
| `src/tests/validation.test.ts` | 1 | `slaPolicySchema` refine (`resolutionMins > firstResponseMins`) | none | Indirectly, via `slaSchemas.ts:7` |
| `src/tests/status-transition.test.ts` | 1 | `TicketService.updateTicketStatus()` rejecting `CLOSED → PENDING` | Seven object-literal fakes (`:39-132`) | Yes (`:2`) |
| `src/tests/dataIsolation.test.ts` | 3 | `buildVisibleTicketWhere()` (agent, customer) and `mayReadTicket()` (agent, other group) | none | Yes (`:2`) |

What is not tested at all:

- any route handler, so the F1 guard defect is invisible to the suite
- `createTicket()` and its assignment/SLA logic
- `assignTicket()`
- `addComment()`
- `EscalationService.runSweep()`, where F3, F4 and F5 live
- `RuleService`
- `AuthService`
- every Prisma repository, including `findBestMatch()` scoring

## Can the suite run as committed? (Traced, not executed)

Probably not, without changes. Nothing below was executed, because dependencies are not installed in this checkout and installing them was out of scope for this review.

1. **Path alias.** Every test imports from `@/...`. That alias is defined only in `tsconfig.json` (`"paths": { "@/*": ["src/*"] }`). The repo has no `vitest.config.*` or `vite.config.*` (`git ls-files | grep -i vitest` finds nothing), and Vitest does not apply `tsconfig` paths without a plugin or an explicit `resolve.alias`. Expect "Failed to resolve import" errors.
2. **Prisma client.** All four test files import `@prisma/client` enums, two directly and two through source files,, which needs `prisma generate`, and the schema is likely to fail validation (F2 in `docs/architecture/README.md`).

If both are fixed, the six assertions themselves look correct against the code. For example, `CLOSED → PENDING` is indeed absent from `ticketDomain.ts:15`, and the customer fake really lacks `ticket:assign`.

## A dependency-free Check ladder (run with `node --test`)

Because the real suite cannot run here, the pure logic was copied **verbatim** (with string stand-ins for the Prisma enums) into a scratch `.mjs` file and run with Node 22's built-in runner: `node --test`, with 11 tests, 11 passing and 0 failing. You can rebuild it from the line ranges given. Real outputs:

| # | What was copied | Output (quoted) | Shows |
| --- | --- | --- | --- |
| C1 | `ticketDomain.ts:10-23`, all 25 ordered pairs | `legal: 11 NEW->OPEN NEW->CLOSED OPEN->PENDING OPEN->RESOLVED OPEN->CLOSED PENDING->OPEN PENDING->RESOLVED PENDING->CLOSED RESOLVED->OPEN RESOLVED->CLOSED CLOSED->OPEN` | The full lifecycle graph; no self-transitions |
| C2 | same | throws `Invalid ticket transition from NEW to RESOLVED` | The dashboard's Resolve button fails on new tickets |
| C3 | `ticketVisibility.ts:10-25`, `permissions.ts:65-75` | `list filter: {"createdById":"c1"}`, `in list: true direct read allowed: false` | F6 |
| C4 | same | staff with `supportGroupId: null` gets `{ id: { equals: "__no_access__" } }` and `mayReadTicket` returns `false` | Fail-closed works for both paths |
| C5 | `escalationService.ts:46` | `breached 0 min -> r60` … `breached 10000 min -> r60` (7 inputs, always `r60`) | F3 |
| C6 | `escalationService.ts:16-18` | 59 s gives `0`, 1 h gives `60`, a future due date gives `0` | Flooring and clamping |
| C7 | `escalationService.ts:36-37` | `first response 60 min late, skipped: true` | F4 |
| C8 | `assignmentRuleRepository.ts:30-38` | category-only vs priority-only tie: the first rule in the input order wins; reversing the order flips the winner | Ties go to the oldest rule (`orderBy createdAt asc`, `:27`) |
| C9 | `ticketService.ts:148-151` | `NEW->CLOSED: {"firstResponseAt":"2026-01-01T00:00:00.000Z",...,"closedAt":"2026-01-01T00:00:00.000Z"}`; `RESOLVED->OPEN` keeps `resolvedAt` `2025-12-01…` | F11 |
| C10 | `permissions.ts:22-63` | `ADMIN Y Y Y Y Y`, `MANAGER Y Y Y Y Y`, `AGENT Y Y Y - -`, `CUSTOMER Y - - - -` | The role matrix in `auth-and-permissions.md` |
| C11 | Node's built-in `Response` and a subclass with a `cookies` getter | `"error" in Response: false \| in subclass: false \| status: 401`; `withRole on 401 -> TypeError: Cannot read properties of undefined (reading 'role')`; `me body: {}` | F1. Caveat: `NextResponse` itself is not installed here. It extends `Response` and adds no `error` instance member, so the subclass stands in for it |

### Goal / Check ladder

**Goal 1:** predict C1's count before running it.
**Check:** add up the array lengths in `ticketDomain.ts:11-15`: 2 + 3 + 3 + 2 + 1 = 11.

**Goal 2:** write a test that would have caught F1.
**Check:** call the real `POST()` from `src/app/api/tickets/[ticketId]/assign/route.ts` with a `NextRequest` carrying a customer cookie, and assert `response.status === 403`. The repositories come from `createRepositories()`, so you need either a test database or a module mock of `@/server/container`.

**Goal 3:** turn C5 into a regression test for a fix.
**Check:** after changing `:46` to `rules.filter(r => r.afterMins <= breached).at(-1)` (the most severe rule already due) and removing the `?? rules[0]` fallback, the cases for 0 and 59 minutes should return `undefined`.

**Goal 4:** explain why `status-transition.test.ts` cannot detect F10.
**Check:** its fake `findById()` always returns the same object (`:43-45`) and `updateStatus()` throws "not used" (`:49-51`). The test proves the guard runs *before* the write, but it says nothing about concurrency or the audit write.

## Tests worth adding (in priority order)

1. **Route-level auth tests** for one `withAuth` route and one `withRole` route, asserting 401/403 bodies. These would catch F1.
2. **`EscalationService.runSweep()` with fakes:** two rules (`afterMins` 60 and 240) and tickets breached by 10, 90 and 300 minutes, asserting which rule fires (F3); a ticket with only a first-response breach (F4); and a second sweep on an already-escalated ticket (F5).
3. **`createTicket()` with fakes:** a rule targeting another group moves the ticket, and the customer can then no longer read it (F6). A missing SLA gives null due dates.
4. **`RuleService.createAssignmentRule()` by a manager of another group** (F7).
5. **`findBestMatch()` scoring**, once a test database exists: tie-breaking and wildcard rules.
6. **Concurrency** (needs PostgreSQL): two parallel `PATCH` calls from `OPEN`, one to `RESOLVED` and one to `PENDING`, should not both succeed.
