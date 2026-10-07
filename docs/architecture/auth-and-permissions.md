# Auth and Permissions
Session auth starts in `src/services/authService.ts` and is verified on every protected request in `src/lib/middleware/withAuth.ts`. Role capability checks happen in `src/lib/middleware/withRole.ts` and are backed by the role-to-capability map in `src/lib/auth/permissions.ts`.

## Session Flow
- `src/app/api/auth/login/route.ts` calls `loginSchema.safeParse()` from `src/lib/validation/authSchemas.ts`, then `AuthService.login()` in `src/services/authService.ts`.
- `AuthService.login()` verifies the password in `src/lib/auth/password.ts`, creates a raw session token, hashes it with `hashSessionToken()`, and stores the hash through `src/repositories/sessionRepository.ts`.
- The login route writes the raw token into the `ticket_session` cookie with `serializeSessionCookie()` from `src/lib/auth/session.ts`.
- `src/lib/middleware/withAuth.ts` reads the cookie, hashes it, looks up the session row, verifies expiry, then loads the user row.

## Permission Flow
- `src/lib/auth/permissions.ts` maps `Role.ADMIN`, `Role.MANAGER`, `Role.AGENT`, and `Role.CUSTOMER` to capabilities like `ticket:assign`, `rule:write`, and `sla:write`.
- `src/lib/middleware/withRole.ts` calls `withAuth()` first, then returns a `403` response if `hasCapability()` returns false. **Correction:** every caller checks that result with `if ("error" in auth)`, which is false for a `Response`, so neither the 401 nor the 403 actually reaches the client (see "Verified corrections" below).
- `src/app/api/tickets/[ticketId]/assign/route.ts` uses `withRole(..., "ticket:assign")` before it ever reaches `TicketService.assignTicket()`.
- `src/app/api/rules/assignment/route.ts` and `src/app/api/slas/route.ts` use `withRole(..., "rule:write" | "sla:write")` so only operations roles (`ADMIN`, `MANAGER`) can change routing or SLA policy. Note that the check is role-only: a `MANAGER` of one group can create rules and SLAs for any other group.

## Ticket Visibility
- `src/domain/ticketVisibility.ts` builds the Prisma `where` clause for list queries.
- `src/repositories/ticketRepository.ts` calls `buildVisibleTicketWhere()` inside `listVisible()` so the scope decision stays centralized.
- `src/services/ticketService.ts` calls `mayReadTicket()` inside `getTicket()` before returning a single ticket.

## Multi-Tenancy
Multi-tenancy is not included. The app is scoped by support group and ownership, not by tenant.

If we added multi-tenancy later, the minimum changes would be:
- add `tenantId` to the Prisma models in `prisma/schema.prisma`
- carry `tenantId` through `AuthContext` in `src/lib/middleware/withAuth.ts`
- include `tenantId` in `buildVisibleTicketWhere()` and every repository query that touches tenant-owned data
- separate platform-level roles from tenant-level roles, rather than reusing the current role map as-is


## Verified corrections

1. **The middleware's 401/403 never reaches the client (Reproduced).** `withAuth()` and `withRole()` return `apiError(...)`, which is `NextResponse.json(...)` (`src/lib/http/apiError.ts:17-22`). All 13 checks of the form `if ("error" in auth)` (`grep -rn '"error" in auth' src`: 12 routes plus `src/lib/middleware/withRole.ts:23`) test for an `error` *property on the Response object*. There is none; `error` exists only inside the JSON body. A `node --test` check printed `"error" in Response: false`. The full impact is finding F1 in `docs/architecture/README.md`. The short version: unauthenticated and under-privileged calls get `500` (or `200 {}` on `/api/auth/me`), and no data is changed, because every service dereferences the user before writing.
2. **`AGENT` also holds `ticket:assign`** (`src/lib/auth/permissions.ts:47`). Assignment is not a manager-only action; `TicketService.assignTicket()` adds the group restriction (`src/services/ticketService.ts:187-191,212-214,220-222`).
3. **Rule and SLA writes are scoped by role, not by group.** `RuleService` never compares `auth.supportGroupId` with `input.groupId` (`src/services/ruleService.ts:69-76,121-128,153-160`), so a Platform manager can rewrite Billing's routing.
4. **Customer direct reads also require group equality** (`permissions.ts:74`), which the list filter does not (`src/domain/ticketVisibility.ts:24`). This produces F6: tickets that show up in a customer's list but return 403 when opened.
5. **Six of the eleven capabilities are never checked.** Only `ticket:create`, `ticket:update:any`, `ticket:assign`, `rule:write` and `sla:write` appear in a `withRole(...)` or `hasCapability(...)` call. Comment and read authorisation is done by hand in `mayReadTicket()` and `addComment()` (`ticketService.ts:256-264`), not through capabilities. `ticket:update:own` is granted to customers but there is no customer update path: a customer cannot close their own ticket.

## Session facts (verified)

| Property | Value | Evidence |
| --- | --- | --- |
| Token | 32 random bytes, hex-encoded (64 characters) | `src/lib/auth/session.ts:13-15` |
| Stored as | SHA-256 hex of the token, `@unique` | `session.ts:17-19`; `prisma/schema.prisma:168` |
| Lifetime | 7 days, fixed. No sliding renewal | `src/services/authService.ts:32` |
| Cookie flags | `httpOnly`, `SameSite=Lax`, `Secure` only when `NODE_ENV === "production"`, `path=/` | `session.ts:25-35` |
| Expiry check | `expiresAt <= now` rejects | `src/lib/middleware/withAuth.ts:37` |
| Logout | `deleteMany` by hash, then clears the cookie. Always returns `200`, even without a session | `src/repositories/sessionRepository.ts:20-22`; `src/app/api/auth/logout/route.ts:11-26` |
| Expired-row cleanup | None. Rows accumulate. The only delete is `revokeByTokenHash()` | `sessionRepository.ts:20-22` |
| Password hash | bcrypt, cost 12 | `src/lib/auth/password.ts:10` |
| Login enumeration | An unknown email returns before bcrypt runs, so it is measurably faster than a wrong password | `authService.ts:21-29` |
| Rate limiting / lockout | None | |
| CSRF | No token. Relies on `SameSite=Lax` for cookie-bearing cross-site POSTs | `session.ts:31` |
| Role changes | Take effect on the next request, because `withAuth` reloads the user every time | `withAuth.ts:42` |

## Role matrix (from `roleCapabilities`, run with Node)

Printed by check C10 (`docs/learning/testing-rationale.md`) for the five capabilities that are actually enforced:

| Role | `ticket:create` | `ticket:update:any` | `ticket:assign` | `rule:write` | `sla:write` |
| --- | --- | --- | --- | --- | --- |
| ADMIN | Y | Y | Y | Y | Y |
| MANAGER | Y | Y | Y | Y | Y |
| AGENT | Y | Y | Y | - | - |
| CUSTOMER | Y | - | - | - | - |

`ADMIN` and `MANAGER` have identical capability lists (`permissions.ts:23-41`). The only differences are hard-coded role checks in services. Admins bypass the group checks in `mayReadTicket()` (`:66-68`), `assignTicket()` (`ticketService.ts:187,212,220`) and `addComment()` (`:262`), and see every ticket in lists (`ticketVisibility.ts:11-13`).

## Data scoping, route by route

| Route | Who passes the gate | Row-level scoping |
| --- | --- | --- |
| `GET /api/tickets` | Any session | `buildVisibleTicketWhere()`: admin sees all, staff see their group, customers see what they created. Staff with no group get the `__no_access__` filter |
| `POST /api/tickets` | All roles | Customers are limited to their own group (`ticketService.ts:71-73`). **Staff can file into any existing group**, including ones they then cannot read |
| `GET /api/tickets/:id` | Any session | `mayReadTicket()` |
| `PATCH /api/tickets/:id` | Staff | `mayReadTicket()` via `getTicket()` |
| `POST .../assign` | Staff | `mayReadTicket()`, plus same-group unless admin |
| `POST .../comments` | Any session | `mayReadTicket()`, plus own ticket, same group, or admin |
| `GET/POST /api/rules/assignment` | `ADMIN`, `MANAGER` | **None beyond "group exists"** |
| `POST /api/rules/escalation` | `ADMIN`, `MANAGER` | **None beyond "group exists"** (there is no `GET`) |
| `GET/POST /api/slas` | `ADMIN`, `MANAGER` | **None beyond "group exists"** |
| `POST /api/cron/escalations` | Holder of `CRON_SECRET` | Acts on all groups as system (`actorId: null`) |

## Goal / Check ladder

**Goal 1:** explain why `src/tests/permissions.test.ts` passes even though customers never receive a 403 from the assign route.
**Check:** the test asserts on `withRole()`'s *return value* (`permissions.test.ts:60-70`), and that value really is a 403 `Response`. The defect is in the caller's `if ("error" in auth)` (`assign/route.ts:20`), which the test never runs.

**Goal 2:** without running anything, list what an unauthenticated `POST /api/tickets/abc/comments` executes before it fails.
**Check:** `withAuth()` returns 401 (`withAuth.ts:32-34`). The guard misses it (`comments/route.ts:20`). The body is read and parsed (`:24-28`). `addComment()` calls `getTicket()`, which queries `findById("abc")` (`ticketService.ts:47`). If no such ticket exists you get `404`. If it does, `mayReadTicket(undefined, ...)` throws and you get `500`.

**Goal 3:** write the one-line fix for F1 and say why it is type-safe.
**Check:** `if (auth instanceof Response) return auth;` (or have `withAuth` return a discriminated union such as `{ ok: false, response }`). `instanceof` narrows the union in TypeScript, whereas `"error" in` narrows on a property neither branch declares.

**Goal 4:** a Platform `MANAGER` wants all Billing `URGENT` tickets routed to their own team. Which call stops them?
**Check:** `POST /api/rules/assignment` with `groupId: <billing>`, `targetUserId: <self>` is rejected at `ruleService.ts:87-89`, but only because the *target user* is in another group. With `targetGroupId: <platform>` instead, nothing stops it (F7), and new Billing urgent tickets are re-routed to Platform at creation (`ticketService.ts:103-104`).

**Goal 5:** find the customer-facing consequence of Goal 4.
**Check:** the customer who filed the ticket can still see it in their list but gets `403` opening or commenting on it (F6).
