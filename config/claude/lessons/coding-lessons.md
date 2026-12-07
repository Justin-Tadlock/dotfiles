# Coding Lessons Learned

Generic, root-cause lessons from reviews of code Claude wrote. Managed by the
capture-lesson skill.

PUBLIC FILE: it is synced to a public repo. Every entry must pass the
Sanitization Rules in the capture-lesson skill. No project, company, client, product, people,
paths, schema, endpoints, or copied code.

Entry format:

### L-NNN: <generic one-line title>
- **Area:** <e.g. authorization, validation, async, React hooks, testing, types>
- **Pattern:** <the generic mistake, described in neutral terms>
- **Root cause:** <the faulty assumption or skipped step that produced it>
- **Rule:** <what to do instead, stated as an imperative>
- **Check:** <a concrete way to detect it in a diff>
- **Seen:** <count> (<source: pr-review | self-review | user-feedback>, <YYYY-MM>; ...)

---

<!-- Promoted (removed from this file): L-007 → CLAUDE.md "Git & Branching"; L-008 → CLAUDE.md "Authorization & Data Access"; L-006 → CLAUDE.md "Correctness & Resilience Checklist: Defensive boundaries"; L-009 → CLAUDE.md "Authorization & Data Access"; L-013 → CLAUDE.md "Correctness & Resilience Checklist: Every writer"; L-003 → CLAUDE.md "Correctness & Resilience Checklist: Unknown is not negative"; L-011 → CLAUDE.md "Authorization & Data Access"; L-018 → CLAUDE.md "Correctness & Resilience Checklist: Testability"; L-014 → CLAUDE.md "Correctness & Resilience Checklist: Defensive boundaries"; L-027 → CLAUDE.md "Correctness & Resilience Checklist: Defensive boundaries"; L-028 → CLAUDE.md "Correctness & Resilience Checklist: Matching pipelines"; L-004 → CLAUDE.md "Correctness & Resilience Checklist: New states reach every consumer"; L-020 → CLAUDE.md "Correctness & Resilience Checklist: Async work outlives its UI"; L-049 → CLAUDE.md "Authorization & Data Access"; L-048 → CLAUDE.md "Correctness & Resilience Checklist: Outcomes from what was confirmed"; L-016 → CLAUDE.md "Correctness & Resilience Checklist: Same equality on both sides"; L-021 → CLAUDE.md "Correctness & Resilience Checklist: Contract changes reach every client"; L-035 → CLAUDE.md "Correctness & Resilience Checklist: Lock order"; L-041 → CLAUDE.md "Correctness & Resilience Checklist: Every variant of an action"; L-046 → CLAUDE.md "Correctness & Resilience Checklist: Test isolation"; L-064 → CLAUDE.md "Correctness & Resilience Checklist: Changes across two systems"; L-068 → CLAUDE.md "Authorization & Data Access"; L-010 → CLAUDE.md "Correctness & Resilience Checklist: Guarantees held by configuration"; L-050 → CLAUDE.md "Correctness & Resilience Checklist: Operator scripts"; L-023 → reference/correctness.md "Unknown is not negative"; L-067 → reference/security.md "Rate Limiting & Abuse"; L-047 → reference/correctness.md "Errors through every hop"; L-036 → reference/correctness.md "Transaction guarantees"; L-087 → reference/correctness.md "Lock order"; L-083 → reference/correctness.md "New states reach every consumer"; L-037 → reference/correctness.md "NULL and hidden rows in conditions"; L-095 → reference/correctness.md "Bulk actions match what the UI shows"; L-096 → reference/correctness.md "Bulk actions match what the UI shows"; L-038 → reference/security.md "Authorization & Data Access"; L-079 → reference/correctness.md "Testability"; L-103 → reference/correctness.md "Testability" -->
<!-- Merged: L-058 → L-010 (promoted); L-042 → L-036; L-056 → L-053; L-060 → L-050 (promoted); L-066 → L-023; L-034 → CLAUDE.md "Correctness & Resilience Checklist: Testability"; L-052 → correctness.md "Every writer" (promoted); L-080 → correctness.md "Lock order" (promoted) -->
<!-- Lessons start below. Next ID: L-105 -->

### L-001: Added a parallel async path instead of reusing the existing one
- **Area:** async, data fetching/caching
- **Pattern:** Added a new refresh/revalidation call for a resource that an existing callback already revalidated, causing duplicate concurrent requests for the same cache key.
- **Root cause:** Fixed the symptom locally without tracing existing call sites that already handled the same resource.
- **Rule:** Before adding a new fetch, mutate, or revalidate call, search for existing call sites touching the same key/resource and extend or reuse them.
- **Check:** For each new fetch/mutate/revalidate call in the diff, search for other calls on the same key or resource; flag duplicates triggered by the same event.
- **Seen:** 1 (pr-review, 2026-10)

### L-002: Made an event handler async without a failure path
- **Area:** async, error handling, UX
- **Pattern:** Converted a handler to `async` and awaited `Promise.all(...)` with no try/catch, so a rejection became a silent unhandled rejection with no user feedback or retry.
- **Root cause:** Verified only the success path of the change.
- **Rule:** Every new or changed async handler needs an explicit catch that surfaces the failure (error state/toast, or typed error response) and, where sensible, a retry.
- **Check:** For each `async` function or new `await` in the diff, confirm a try/catch or an explicit caller-side catch exists and that the catch produces visible feedback.
- **Seen:** 1 (pr-review, 2026-10)

### L-005: Conditionally unmounting content leaked side effects it registered
- **Area:** React lifecycle, global state
- **Pattern:** Gated a subtree (error/not-found/forbidden state) so it unmounted mid-load. The unmounted subtree had registered a pending event in a global provider (a blocking loading overlay) with no cleanup, so the overlay kept swallowing clicks on the replacement UI.
- **Root cause:** Reviewed only what renders in the new state, not side effects owned by the subtree being removed.
- **Rule:** When adding a gate that unmounts content, list what that subtree registers in shared/global state (loading trackers, subscriptions, timers, listeners) and ensure it is cleared on every terminal path. Test that the cleanup fires exactly once per transition.
- **Check:** For each new conditional render that hides existing children, look for start/register/subscribe calls inside those children without a matching cleanup on that path.
- **Seen:** 1 (pr-review, 2026-10)

### L-015: Parser bound did not match the storage type
- **Area:** validation, types, persistence
- **Pattern:** A parser accepted a value as a number up to one bound but as a string only up to a smaller one, so it rejected its own output after a storage round trip. Separately, an id parser accepted any safe integer while the column was a 32-bit integer, so an out-of-range id passed validation and the database cast failed with a server error.
- **Root cause:** Picked bounds by hand (a string-length guard, the language's safe-integer limit) instead of deriving them from the column type, and didn't test the values at the edge of that type.
- **Rule:** Derive a value's bounds from the storage column's type and enforce them in one shared check used by every input representation and every endpoint that takes the value. Test the largest value the column holds (accepted, then not-found) and one past it (validation error), and that each value the writer emits is accepted again after a storage round trip.
- **Check:** For each id or numeric parser in the diff, find the column type it is compared with or cast to, and confirm the parser's maximum matches it; compare the bounds of each `typeof` branch, and look for a test at the column's maximum and one past it.
- **Seen:** 2 (pr-review, 2026-10; pr-review, 2026-10)

### L-017: A batched GraphQL access check fails entirely for a role that lacks one root field
- **Area:** authorization, GraphQL
- **Pattern:** Combined several root fields into one access-check query; for a role without select permission on one of them the whole query failed validation, turning every check for that role into a server error.
- **Root cause:** Assumed a missing permission returns empty rows instead of a validation error.
- **Rule:** In role-scoped GraphQL access checks, query only the root fields the decision needs, and treat a permission "field not found" for a root as "no visible rows" for that root. Test every role.
- **Check:** For each multi-root query run with a user's token, confirm every role that can reach it has select on every root, or that missing roots degrade to empty.
- **Seen:** 1 (pr-review, 2026-10)

### L-019: Derived role-access lists from code names instead of the authoritative role set
- **Area:** authorization
- **Pattern:** Grouped roles into access tiers by what their names suggested, and enumerated "all roles" from a code enum that was missing a role present in the database; one role got write access it shouldn't have, a deprecated role stayed fully privileged, and a new role was locked out of every guarded route.
- **Root cause:** Treated the code's role enum and role names as the specification, without reconciling them against the stored role table and the product's stated rules for each role.
- **Rule:** Before writing role tiers, list every role in the authoritative store (DB/IdP), get each role's intended read/write scope confirmed, and fail closed for any role not explicitly placed. Never use "all values of the enum" as an allow-list unless the enum is verified complete.
- **Check:** For each role list or `Object.values(<RoleEnum>)` in the diff, compare against the stored role set; confirm a test covers every role (including deprecated and newly added ones) for both read and write. Prefer an expectation table typed by the role enum (e.g. `Record<Role, { read; write }>`) so adding a role fails the typecheck until it is placed; per-record checks failing closed do not replace this test.
- **Seen:** 2 (pr-review, 2026-10; self-review, 2026-10)

### L-022: A row cap was applied before the filters that decide eligibility
- **Area:** data access, authorization
- **Pattern:** An access check fetched candidate rows with a limit and then filtered them in application code (deleted, owner, visibility), so rows that would grant access beyond the cap were never considered.
- **Root cause:** Picked the limit for the expected row count, without checking which filters ran before it and which after.
- **Rule:** Push every eligibility filter into the query before the limit. If anything still has to be filtered in code, page until found or exhausted, with a hard cap that fails closed.
- **Check:** For each limited query in the diff, check whether its results are filtered further in code. If so, flag it.
- **Seen:** 1 (pr-review, 2026-10)

### L-024: Validated a request's host but let the HTTP client follow redirects
- **Area:** security, SSRF, secrets handling
- **Pattern:** A guard checked that a URL pointed at an allowed host before sending a request that carried a secret header and a sensitive body, but the HTTP client followed redirects automatically. A redirect could send the custom header (only standard credential headers are stripped across origins) and, on 307/308, the body to a host the guard never saw.
- **Root cause:** Treated the URL passed to the client as the only destination, without checking the client's redirect behavior.
- **Rule:** When a host/URL allow-list protects a request carrying secrets or privileged payloads, disable or reject redirects (e.g. `redirect: 'error'` / `maxRedirects: 0`), or re-validate every hop manually. Keep the guard and the request in one helper so every call goes through both.
- **Check:** For each host/URL allow-list check in the diff, find the request it guards and confirm redirects are refused or each hop is re-checked.
- **Seen:** 1 (pr-review, 2026-10)

### L-025: Matched an incoming name against a cached copy instead of the live value
- **Area:** data access, caching, identity
- **Pattern:** Resolved incoming names to records by a locally cached copy of an external system's name, while another flow updated the live local record's name first, so lookups missed until the next sync and created duplicates. Later, an email change updated the user record but not the copies of the address stored in notification lists, so notifications kept going to the old address.
- **Root cause:** Listed the writers of the cache, not every writer of the value the cache mirrors.
- **Rule:** When resolving by a mirrored value, list every writer of both the mirror and the live value; match against both (treating conflicts as ambiguous) or update them together.
- **Check:** For each lookup on a synced/cached column in the diff, search for writes to the corresponding live column; flag any path that updates one without the other.
- **Seen:** 2 (pr-review, 2026-10; pr-review, 2026-11)

### L-026: Treated a test file as isolated from others sharing one test database
- **Area:** testing, integration
- **Pattern:** Each test file started its own counter at a random offset for unique-keyed fixture IDs. Files run in parallel against one database whose rows persist, so the ranges could overlap and fail on the primary key intermittently. Later, a lock-order test took whole-table locks to mimic a background job, and deadlocked other test files that were inserting into the same tables at the same time.
- **Root cause:** Reasoned about a test's state and locks as if its file ran alone, while the database is shared by files running in parallel.
- **Rule:** Allocate fixture values that must be unique across test files from the shared store (a database sequence created during test setup), not module-level counters or random values. Keep a test's locks to the rows it created; to prove lock order against a whole-table locker, take only the first table lock and assert which locks the waiting transaction holds (from the lock catalog) instead of reproducing the deadlock.
- **Check:** For each `Math.random()` or module-level counter feeding a unique column in test helpers, flag it if more than one test file can insert into that table. For each table-level lock taken in a test, flag it if other test files write that table, and run the full suite several times while watching the database log for deadlocks.
- **Seen:** 2 (pr-review, 2026-10; self-review, 2026-11)

### L-029: Hid a persistent write inside a function used as a lookup/mapper
- **Area:** separation of concerns, data access, testability
- **Pattern:** Added a database write (linking a newly resolved record) inside a function named and called as a pure resolver. It ran once per batch from several call sites, so callers could not see the side effect, and the resolve logic could not be tested without the write.
- **Root cause:** Put the write where the resolved value first became available, without checking how many callers invoke that function or whether they expect it to be read-only.
- **Rule:** Keep resolve/map functions free of writes. Return what needs persisting (e.g. `{ items, toLink }`) and let the orchestrating caller do the write once, or name the function after the write it performs.
- **Check:** For each new insert/update/upsert in the diff, look at the enclosing function's name and callers; flag it if the name reads as a lookup/map/get or if it is called per page or batch from more than one site.
- **Seen:** 1 (pr-review, 2026-10)

### L-030: Treated knowledge of an object key as a barrier without checking how keys were generated
- **Area:** authorization, storage
- **Pattern:** An access rule granted a download when any row the caller could see referenced the object's URL. The caller could write that column on their own row, so the rule reduced to "knows the key", and older keys were the client-supplied file name, so they were guessable. Later, a scope rule required every membership of the target to be one of the caller's, to defeat a caller adding the target to its own group; a target with no other memberships still passed after the caller added the one forged row.
- **Root cause:** Checked forgeability for one table the rule read but not the others, and assumed keys were unguessable from the current generator without checking every earlier generator. Treated a stricter condition over forgeable rows as fixing forgeability, without testing the case where the forged row is the only row.
- **Rule:** For each row an access rule relies on, confirm the caller can't write the referencing column on any row they can see. Bind the key to the specific record it belongs to and check that record only. Never treat a key as secret unless every generator, current and past, produced unguessable keys. A rule over rows the caller can create ("all of the target's links are mine") is still forgeable when the caller can create the only link; remove the write permission instead and test the zero-row case.
- **Check:** For each "a visible row references this URL/key" grant in the diff, list which roles can write that column on rows they can see, and how every historical key format was produced.
- **Seen:** 2 (pr-review, 2026-10; pr-review, 2026-11)

### L-031: Designed a data flow between "related" records without checking the uniqueness that defines them
- **Area:** data modeling, persistence
- **Pattern:** Planned to copy data from a "previous" record matched by a natural key to the current one, but a unique constraint on that key meant the match was always the same row, so the copy was a no-op and the design added dead code.
- **Root cause:** Reasoned from field names and query shape without reading the table's unique constraints.
- **Rule:** Before designing a lookup or copy between records matched by a natural key, check the unique constraints and indexes on that key; if it is unique, the "related" record is the record itself.
- **Check:** For each query in the diff that finds "other" rows by a set of columns, confirm whether those columns are unique together, and that a test seeds two rows that share them.
- **Seen:** 1 (self-review, 2026-10)

### L-032: Insert-if-absent treated a soft-deleted row as "already present"
- **Area:** persistence, data access
- **Pattern:** Used an insert with a conflict clause that does nothing on a duplicate key, but the unique key also covered soft-deleted rows, so a deleted row with the same key silently blocked the insert and the operation reported success with the data still hidden.
- **Root cause:** Assumed a key conflict meant a live duplicate, without checking whether the constraint covers tombstoned rows.
- **Rule:** For any conflict-tolerant insert on a table with soft deletes, check whether the unique key includes deleted rows; if it does, restore the conflicting deleted row (update only where it is deleted) or use a partial unique index on live rows. Test a conflict with a live row and with a deleted row.
- **Check:** For each `ON CONFLICT ... DO NOTHING` (or equivalent upsert/ignore) in the diff, find the conflict target's constraint and whether the table has a soft-delete column; if it does, confirm the deleted-row case is handled and tested.
- **Seen:** 1 (pr-review, 2026-10)

### L-033: A handler's narrower role rule lived only in the route wiring
- **Area:** authorization
- **Pattern:** An endpoint allowed fewer roles than the shared access helper it called (the helper also let a broader admin role write). Only the route's role guard enforced the narrower set, so the handler itself would have let that broader role act if it were mounted elsewhere or the guard changed.
- **Root cause:** Treated the route guard as the authoritative role check, while the per-record helper decided scope but not that narrower role set.
- **Rule:** When an operation's allowed roles are narrower than what the access helper it uses permits, check the role inside the handler as well, before any data access, and test the handler directly with a role the helper would allow.
- **Check:** For each handler in the diff, compare the route's allowed roles with the roles its access helper accepts for the same access level; if the route is narrower, confirm the handler re-checks the role and a direct test covers it.
- **Seen:** 1 (pr-review, 2026-10)

### L-039: Treated a status column as the whole lifecycle state
- **Area:** data modeling, validation
- **Pattern:** A guard treated any child row with an "in progress" status as active and blocked new ones. A background job ended rows by setting a separate expiry flag, leaving the status unchanged, and reopened the parent, so expired rows still blocked new submissions.
- **Root cause:** Inferred what "active" means from the status values, without reading every writer that ends a row's lifecycle.
- **Rule:** Before writing an "active/open/live" predicate, list every writer that moves rows out of that state (jobs, admin actions, soft deletes, expiry flags) and include each one's marker. Test a row ended by each writer.
- **Check:** For each status-based filter in the diff, including subqueries that pick "the current" child row (`... LIMIT 1`), look for other columns written alongside status changes (expired/deleted/closed flags or timestamps), and confirm the filter accounts for them and the pick has a deterministic order.
- **Seen:** 2 (pr-review, 2026-10; self-review, 2026-10)

### L-040: Bulk update set a single-valued parent field from several children in one batch
- **Area:** persistence, data integrity
- **Pattern:** A bulk action marked a batch of child rows accepted and set each parent's "accepted child" pointer from them with an `UPDATE ... FROM (VALUES ...)`. When two children of one parent were in the batch, both were marked accepted and the database picked an arbitrary row for the pointer.
- **Root cause:** Assumed each parent had at most one qualifying child, without checking which writers (resets, reopen jobs, resubmissions) can leave several.
- **Rule:** When a bulk write derives a single-valued parent field from child rows, choose one child per parent deterministically (or reject the batch) before writing, and list every writer that can create several qualifying children. Test a batch with two children of one parent, in both orders.
- **Check:** For each `UPDATE ... FROM` / join-driven update in the diff, ask whether the source can contain several rows for one target row; if so, confirm the source is deduplicated with a stated rule and a test covers it.
- **Seen:** 1 (self-review, 2026-10)

### L-043: Put a test file inside a directory the framework serves as routes
- **Area:** testing, deployment
- **Pattern:** Added tests next to API route handlers in a file-system-routed framework. The build config didn't exclude test files, so each would have been built and served as an endpoint.
- **Root cause:** Followed the existing "test next to source" layout without checking how the framework treats every file in that directory.
- **Rule:** In file-system-routed frameworks, keep tests outside the routes directory unless the config limits route files to specific extensions. Import the handler from the test.
- **Check:** For each new test file in the diff, check whether it sits under a routes directory, and whether the router config excludes `*.test.*`.
- **Seen:** 1 (self-review, 2026-10)

### L-044: An effect that starts a request depended on a callback recreated every render
- **Area:** React hooks, async
- **Pattern:** A child started an upload in an effect when its status became "start", with the parent's upload callback in the dependency array. The parent recreated that callback on every render, so any parent re-render during the upload started it again and saved a duplicate record. The first fix kept the guard in the child, which resets when list keys shift (index keys, prepended items) and remount it, so dropping another file still restarted the upload.
- **Root cause:** Rewrote the callback's body without checking how its consumer invokes it, and treated the effect's status condition as a once-only trigger.
- **Rule:** An effect that starts a non-idempotent request must fire once per input: record the input it started for in the component that owns the list (keyed by the input, so it survives child remounts), or make every dependency stable. Test a re-render and a remount while the request is pending.
- **Check:** For each effect in the diff that calls a request or mutation, list its dependencies and confirm each is stable (memoized or from state) or that a ref guards the start; look for a test that re-renders mid-request. If the guard lives in a list item, check whether its key can change while the request runs.
- **Seen:** 2 (pr-review, 2026-10; pr-review, 2026-10)

### L-045: A resume or "finish" action skipped the step that established its precondition
- **Area:** state transitions, data integrity
- **Pattern:** A multi-step status change could resume at a failed step or "finish" without its first step (setting the status). The later steps (closing items, blocking accounts) trusted the page's copy of the status, so a stale page could run them against a record whose status had since been changed back.
- **Root cause:** Treated the first step's success as permanent for the rest of the run, without considering that resuming skips it and that the record can change between runs.
- **Rule:** When steps depend on a state an earlier step set, re-read the stored state before each irreversible step (or atomically on the server) and stop if it no longer holds; treat an unreadable state as a stop. Test a resume after the state was changed elsewhere.
- **Check:** For each resumable or partial-rerun flow in the diff, find what the skipped steps established, and confirm the remaining steps verify it from storage rather than from client state.
- **Seen:** 1 (pr-review, 2026-10)

### L-051: Checked an allowlist object with `in`
- **Area:** validation, JavaScript
- **Pattern:** Checked an input string against an object-literal allowlist with `in`, which also matches inherited properties (`constructor`, `__proto__`). Crafted input passed the check, and the lookup returned a function instead of a value. Later, a test fixture looked up a per-role table with a bare index, so an unplaced role id such as `constructor` got an inherited function as its value and a denial test failed for the wrong reason.
- **Root cause:** Treated the object literal as a set without considering its prototype chain.
- **Rule:** Check untrusted keys against a `Set`, a `Map`, or an own-property test (`Object.hasOwn` / `hasOwnProperty.call`), never `in` or a bare index. Test with `constructor` and `__proto__`. This applies to test fixtures and expectation tables too.
- **Check:** For each `x in OBJ` or `OBJ[input]` in the diff where the input is untrusted, confirm it uses an own-property or Map/Set lookup.
- **Seen:** 2 (pr-review, 2026-11; self-review, 2026-11)

### L-053: Result types drifted from what the code actually receives
- **Area:** types, API contracts
- **Pattern:** An unvalidated response generic was replaced with `Record<string, unknown>`, erasing the only in-code description of the response so property typos compiled. Separately, a query stopped selecting a field but its result type (a broad entity type intersected with extras) still declared it, so readers compiled and got `undefined`.
- **Root cause:** Treated types as either a claim to remove or something that tracks the query by itself, instead of the contract to keep in step with what's fetched.
- **Rule:** For unvalidated data, keep the field names and drop only the value types (`{ [K in keyof T]?: unknown }`) derived from the validated type. When a selection changes, rebuild the result type from it (`Omit<Entity, 'field'> & {...}`) and retype callbacks that use the broad entity type.
- **Check:** For each `unknown`/`any`/`Record<string, unknown>` response type, confirm the fields are still named; for each field removed from a selection, confirm the result type no longer declares it.
- **Seen:** 2 (user-feedback, 2026-11; pr-review, 2026-11)

### L-054: Cherry-picked a string key without checking what it matches on the target branch
- **Area:** git, configuration, cross-branch ports
- **Pattern:** Ported a config entry whose keys are matched by string against definitions elsewhere (column ids, field paths). The cherry-pick applied cleanly, but the target branch still used the older definitions, so nothing matched and the feature silently disappeared for every user.
- **Root cause:** Treated a clean apply as proof the change fit the target, without looking at the code the values are matched against, which was outside the diff.
- **Rule:** When porting a value that is looked up by string (ids, keys, paths, event names), find what it is compared with on the target branch and confirm it still matches; if the two sides drifted, keep the target's value. Add a test that runs the real matching rule over the real definitions so a mismatch fails.
- **Check:** For each cherry-picked change to a config map, registry or key-to-handler table, search the target branch for the consumer that matches those keys and compare both sides; look for a test that feeds the actual definitions through the lookup.
- **Seen:** 1 (self-review, 2026-11)

### L-057: Appended default sort keys without checking overlap with the user's sort
- **Area:** data access, pagination
- **Pattern:** Added fixed tiebreakers (name, then id) after the user's sort to make pagination stable. When the user sorted by one of the tiebreaker fields, the order list named that field twice with opposite directions, relying on unverified server behavior for duplicates.
- **Root cause:** Built the list as "user input + defaults" without considering inputs that overlap the defaults.
- **Rule:** When appending default keys (sort tiebreakers, default filters, default fields) to user-supplied ones, skip defaults that name a field the user already set, and test with a user value equal to each default.
- **Check:** For each `[userValue, ...defaults]` composition in the diff, ask what happens when the user's value uses a default's key; confirm a test covers it.
- **Seen:** 1 (pr-review, 2026-11)

### L-059: Used an object's last-modified time as the time its content was written
- **Area:** storage, data migration
- **Pattern:** A migration decided which objects an old code version wrote by comparing their last-modified time with the date that version was replaced. An earlier bulk job had changed access settings on most objects, which reset that timestamp, so every object looked new and the migration refused all of them.
- **Root cause:** Treated a storage-set timestamp as evidence of when the content was written, without listing past operations that update it (ACL changes, metadata rewrites, in-place copies).
- **Rule:** Before deciding by an object's last-modified time, search history for bulk jobs that touched the objects, and check real objects' dates for clusters. Treat dates inside such a job's window as unknown, not as dates.
- **Check:** For each comparison of an object's last-modified time in the diff, look for a dry run showing the real date distribution and for bulk object-rewrite scripts in history.
- **Seen:** 1 (self-review, 2026-11)

### L-061: Logged caller-chosen object keys as if they were safe metadata
- **Area:** logging, validation
- **Pattern:** To avoid logging sensitive values from a request body, logged the body's key names instead. The keys are caller input too: a request could put arbitrary text (including someone else's personal data) or megabytes of characters into a key, and it went straight into the logs. Capping the number of keys didn't bound their length.
- **Root cause:** Treated "names, not values" as inherently safe without asking who controls the names.
- **Rule:** Log only allow-listed key names that are present, plus a count of the rest. Never log raw keys, header names, or other caller-chosen identifiers without an allow-list or a length bound.
- **Check:** For each log call in the diff that includes `Object.keys(...)`, header names, or other request-derived identifiers, confirm the values are filtered through an allow-list; look for a test with a very long key and a key containing personal data.
- **Seen:** 1 (pr-review, 2026-11)

### L-062: Restored an environment variable by assigning a possibly-undefined value
- **Area:** testing, Node.js
- **Pattern:** A test saved an environment variable, overwrote it, and restored it in teardown with `process.env.X = saved`. When the variable was originally unset, the assignment stored the string `"undefined"`, which leaked into later test files because the runner shared one process without isolation.
- **Root cause:** Assumed assigning `undefined` to `process.env` removes the key; Node coerces every assigned value to a string.
- **Rule:** When restoring an environment variable, `delete process.env.X` if the saved value is `undefined`, otherwise assign it; or use the test runner's env stubbing with automatic restore (e.g. `vi.stubEnv` + `vi.unstubAllEnvs`).
- **Check:** For each `process.env.X = <saved>` in test teardown in the diff, confirm the undefined case deletes the key or that the runner's env stub/restore is used.
- **Seen:** 1 (pr-review, 2026-11)

### L-063: Passed already-formatted SQL to a helper that formats its input again
- **Area:** SQL, data access, injection
- **Pattern:** Built a dynamic query by formatting values into its text, then passed that string to a database helper that runs the same printf-style formatter on every query it receives. A placeholder sequence inside a stored value (for example `%L` or `%s` in free text) would have been expanded again on the second pass.
- **Root cause:** Assumed the helper formats only when it is given arguments, without reading it.
- **Rule:** Before passing SQL to a query helper, read whether it formats its input. Build dynamic templates only from fixed identifiers (quoted once) and placeholders, and pass every value as an argument in a single formatting pass. Test with a value that contains the formatter's placeholder syntax.
- **Check:** For each query call in the diff, confirm the template contains no substituted values (no nested format call or interpolated value in the string), and look for a test value such as `100%L %s`.
- **Seen:** 1 (self-review, 2026-11)

### L-065: Added a writer that stores an unverified value in a field consumers treat as verified
- **Area:** authorization, identity, data integrity
- **Pattern:** A field (an account's email) was trusted downstream as belonging to the user, because the only self-service path verified it first. A new administrative path set it directly, so a downstream token signer started asserting an address nobody had proven to own. Later, the new verification flag defaulted to true, so rows inserted by older writers were trusted, and the check accepted a verified flag asserted by an external identity provider the customer controls.
- **Root cause:** Checked who may call the new writer, not what every consumer assumes about values in that field.
- **Rule:** When adding a writer to a field, list its consumers and the guarantees they rely on (verified, normalized, owned). If the new writer can't provide one, store that state explicitly (e.g. a verified flag) and make each consumer check it, failing closed. Default a trust flag to the untrusted value for new rows (backfill existing rows explicitly), and accept proof only from sources the system itself controls.
- **Check:** For each new write to an identity or contact field in the diff, find every reader of that field that signs, sends to, or authorizes with it, and confirm the new value meets the reader's assumption or is marked so the reader refuses it.
- **Seen:** 2 (pr-review, 2026-11; pr-review, 2026-11)

### L-069: Edited a migration that may already have been applied instead of adding a new one
- **Area:** database, migrations, deployment
- **Pattern:** Added new columns and a table to a migration file that was already committed (and run against shared or developer databases). Migration tools track applied versions, so any database that had run that version would silently skip the additions and the code would fail at runtime.
- **Root cause:** Treated "not yet deployed to production" as "not yet applied anywhere".
- **Rule:** Once a migration is committed, put further schema changes in a new migration, unless you can confirm no database has applied it. CI deploy rules aren't the only thing that applies migrations: local and teammates' development databases that ran the branch do too, so check or ask about those before editing.
- **Check:** For each changed (not added) migration file in the diff, check whether the earlier version was committed; if so, flag it.
- **Seen:** 2 (pr-review, 2026-11; self-review, 2026-11)

### L-070: Stated a timing bound in a comment instead of deriving it from the limits
- **Area:** concurrency, external APIs
- **Pattern:** A lease that had to outlast the external calls made between renewals was set to a fixed duration, with a comment claiming it covered the worst case. Computed from the client's per-attempt timeout, retry count and maximum retry wait, the slowest sequence of calls between two renewals took longer than the lease, and some paths never renewed at all.
- **Root cause:** Wrote the bound from an estimate of typical call counts, without multiplying out the configured limits or checking where renewals actually ran.
- **Rule:** When a duration must exceed the worst case of bounded operations (leases, locks, job timeouts), compute it in code from the same constants that bound those operations, renew before every external call rather than per batch, and add a test asserting the inequality so raising a limit fails it.
- **Check:** For each lease/lock TTL or timeout in the diff, find the external calls made between renewals, multiply out attempts × timeout + retries × max wait, and compare; flag literal TTLs with comments claiming they cover the worst case.
- **Seen:** 1 (pr-review, 2026-11)

### L-071: Replaced a linear built-in with a backtracking regex on untrusted input
- **Area:** performance, security, regex (ReDoS)
- **Pattern:** To make a trim strip exactly the characters another layer strips, replaced the language's built-in trim with an alternation regex (`^[set]+|[set]+$`). The unanchored second branch is retried at every position of a long whitespace run and backtracks each time, so cost grew quadratically; the helper ran on request bodies, so one large request could block the event loop for minutes.
- **Root cause:** Checked the rewrite only for matching output (same character set as the other layer), not for its cost on hostile input, and didn't check whether any caller passed request data.
- **Rule:** When replacing a built-in string operation, keep it linear: use an explicit scan, or a fully anchored pattern whose quantified parts can't match the same text in more than one way. Before running any regex on caller-controlled input, bound the input length or confirm it has no unanchored `X+$`, nested quantifiers, or overlapping quantified alternatives. Test a very long adversarial input with a time bound.
- **Check:** For each new regex in the diff, trace whether request-derived strings reach it; flag unanchored `+$`/`*$`, nested quantifiers and overlapping quantified alternatives; look for a long-input timing test.
- **Seen:** 1 (pr-review, 2026-11)

### L-072: Let either of two unsynchronized links grant access
- **Area:** authorization, data modeling
- **Pattern:** A scope rule put a target in scope when a direct owner column on the target named one of the caller's accounts, and otherwise only when every group membership of the target belonged to the caller's accounts. Nothing kept the direct column in sync with the memberships, so a target whose column named the caller but whose groups all belonged to another account was in scope. The "every membership" rule never ran for them.
- **Root cause:** Assumed two references that should agree actually do, without checking which writers set each one, and combined them with OR, so the weaker link short-circuited the stricter check.
- **Rule:** When two independently written links relate the same records, either pick one as the source of truth for the decision or require both to agree; never let either one alone grant access. Before relying on a denormalized column, list its writers and confirm something keeps it consistent. Test a target whose links disagree, in each direction, and one with only the weaker link.
- **Check:** For each scope or access predicate in the diff, look for an early `return true` on one relationship ahead of a stricter check on another. Confirm what keeps the two consistent, and look for tests where they disagree.
- **Seen:** 1 (pr-review, 2026-11)

### L-073: A rate limit counted rows that other paths replace or delete
- **Area:** rate limiting, concurrency
- **Pattern:** Per-user and per-target limits counted the current pending-request rows. A new request replaced the user's row and completing one deleted it, so moving a request to another target gave the first target its allowance back, and completing one reset the user's counters. The per-target count-then-insert was serialized only by per-user row locks, so concurrent requests from different users both saw room. A race test sent every request as one caller, whose own row lock serialized them, so it passed without the fix.
- **Root cause:** Reused the record of current state as the history the limit needs, and assumed the locks already taken covered every request sharing the limit's key.
- **Rule:** Keep rate-limit history in an append-only log (one row per counted action, pruned by age), separate from mutable state. Serialize each limit's check and record on the limit's key (e.g. a transaction-scoped advisory lock), taken in a fixed order after other locks. Race-test with callers that share no other lock, and confirm the test fails with the key lock removed.
- **Check:** For each limit in the diff, list every path that updates or deletes the rows it counts, and find the lock that serializes two requests sharing only the limit key.
- **Seen:** 1 (pr-review, 2026-11)

### L-074: Classified an identity-provider account by its id and missed identities linked into it
- **Area:** authentication, external identity providers
- **Pattern:** A check refused provider-managed accounts by each account id's provider prefix. With account linking, the provider folds a linked login into the primary's identities list and search returns only the primary, so a password account with a linked SSO login passed.
- **Root cause:** Treated the account id as the whole description of how the user signs in, without reading the provider's model for linked identities.
- **Rule:** When a decision depends on how a user authenticates, request and check every identity on the account, fail closed when that data is missing or unrecognized, and test an account with a linked identity of each kind.
- **Check:** For each check on an account id prefix or connection type, confirm the lookup returns linked identities and the check covers all of them.
- **Seen:** 1 (pr-review, 2026-11)

### L-075: A hand-written format validator checked syntax but not the standard's limits
- **Area:** validation
- **Pattern:** An address validator checked the allowed characters per part and the overall length, but accepted parts and labels over their length limits and labels with hyphens at the edges, so it saved records that downstream mail and login systems would refuse.
- **Root cause:** Wrote the validator from the character rules alone, without listing the standard's per-part length and position limits.
- **Rule:** When hand-writing a validator for a standardized format, list the standard's per-part limits (length, first and last characters, counts) and every downstream consumer's stricter limits, then enforce all of them. Test each limit at its boundary from both sides.
- **Check:** For each new validator, find the governing standard and confirm there is a boundary test for each length and edge-character rule.
- **Seen:** 1 (pr-review, 2026-11)

### L-076: Keyed a per-recipient limit on one spelling of the recipient
- **Area:** rate limiting, abuse
- **Pattern:** A per-recipient hourly cap counted requests by the exact address string. The validator accepted sub-addressing tags (`name+tag@`), and some providers ignore dots in the local part, so one mailbox received a fresh allowance for every spelling.
- **Root cause:** Keyed the limit on the identifier as submitted instead of on the real-world thing the limit protects, and didn't list which variants of the identifier reach the same thing.
- **Rule:** Key a limit on the canonical form of the protected resource (the mailbox, not the address string), computed once by a pure, tested function and stored beside the raw value so the count can use an index. Folding too much only tightens the limit; folding too little bypasses it, so when unsure, fold. Serialize on the same folded key.
- **Check:** For each limit in the diff, name the resource it protects and list the input variants that reach that same resource (tags, dots, case, aliases, trailing dots, IDN forms); confirm each maps to one key, and look for a test with two variants sharing one bucket.
- **Seen:** 1 (pr-review, 2026-11)

### L-077: Ordered dependent writes without checking that an earlier step can revoke the caller's access for later ones

- **Pattern:** A save ran several authorized requests in sequence (attributes, role, memberships, contact). The role step could grant a level the caller is allowed to assign but not to manage afterwards, so every later step was refused, after the user had already been promoted, and the summary reported a "not found" instead of the promotion.
- **Root cause:** Chose the step order for readability and assumed each step's permission was fixed for the whole save, without checking which steps change the inputs the server's authorization reads (the target's role, scope or ownership).
- **Rule:** For a multi-step change, list which steps alter the facts the server authorizes later steps by, and run those last. If a step is also a precondition for another (e.g. a field only valid for the new role), order by both dependencies and document the exception. Test the sequence where an early step removes the caller's access.
- **Check:** For each sequence of writes to one resource in the diff, find the steps that change its role, owner, scope or status, and confirm no step that needs the caller's current access runs after them.
- **Seen:** 1 (pr-review, 2026-11)

### L-078: Looked for a new database refusal's callers by default generated names, and missed a renamed one
- **Area:** database constraints, generated APIs, consumers
- **Pattern:** Changed a foreign key from cascading to refusing deletes, then searched clients for the GraphQL engine's default delete operation names to find who deletes the parent tables. One table's operations were renamed in the engine's configuration, so a client flow that deleted those rows was missed. That flow ran several separate requests and deleted related rows before the now-refused delete, so it failed halfway and left partial changes behind.
- **Root cause:** Assumed generated API names follow the default convention instead of reading the configuration that defines them, and didn't ask what earlier steps of a multi-request flow have already committed when a later step starts failing.
- **Rule:** When a schema change makes a write fail (RESTRICT, a new check or unique constraint, a removed permission), find every path that performs that write, including cascades from parent tables. Derive the operation names from the API layer's configuration (custom root fields, aliases, permissions), not from defaults. For each client flow that reaches it, check whether earlier steps commit separately. If they do, check before the first step, or make the flow one atomic operation.
- **Check:** For each changed constraint or removed permission in the diff, list the tables whose deletes or updates reach it. Search clients for those tables' configured operation names (read the metadata for renames), and for each hit, look at the steps that run before it in the same handler.
- **Seen:** 1 (pr-review, 2026-11)

### L-081: Logged raw HTTP client errors that carry request credentials
- **Area:** security, logging, external systems
- **Pattern:** A cleanup path collected the errors thrown by an HTTP client and passed them to the logger as-is, so its leftovers could be cleaned up by hand. The client's error objects keep the request config and the raw request, and printing them wrote the API token from the `Authorization` header into the log. The code it replaced logged only the error message.
- **Root cause:** Treated an error object as a message plus a stack, without checking what printing it serializes.
- **Rule:** Never log an HTTP client's error object, or an array or wrapper containing one. Log an explicit summary instead (name, message, code, status, method, URL without query secrets). When collecting errors for later logging, convert each one at the point it is caught.
- **Check:** For each logger call in the diff that takes an error, or a collection of errors, from an HTTP client, confirm it logs a summary instead of the object, and that a test asserts a credential header value never appears in the log output.
- **Seen:** 1 (pr-review, 2026-11)

### L-082: A guard filtered a batch at the read step, but later steps used the unfiltered input
- **Area:** correctness, batch operations
- **Pattern:** A batch handler read the requested items with a new filter that skips some of them, but a later step (recompute, follow-up jobs) still took the caller's original id list, so it acted on the skipped items anyway.
- **Root cause:** Added the filter where the items are read and assumed every later step used what was read, without tracing each later use of the input list.
- **Rule:** When a filter drops items from a batch, derive every later step from the filtered set, and return early when it is empty. Test a batch made only of items the filter drops.
- **Check:** For each new filter on a batch read, list every later use of the original input ids and confirm each one uses the filtered set instead.
- **Seen:** 1 (self-review, 2026-11)

### L-084: Swapped a foreign key on a large table in one validating statement
- **Area:** database, migrations
- **Pattern:** A migration changed a foreign key's ON DELETE action by dropping and re-adding it in one statement. The drop takes the strongest table lock, and the re-add checks every existing row while holding it, inside the migration's transaction, so every read and write of the large tables waited for the whole scan.
- **Root cause:** Wrote the constraint change for correctness only, without asking which locks it takes and for how long on production-sized tables.
- **Rule:** On tables that may be large, add or re-add constraints NOT VALID (with a short lock_timeout) and validate them in a separate migration, which does not block writes. Do the same for any DDL that rewrites or scans a table.
- **Check:** For each ADD CONSTRAINT, ALTER COLUMN TYPE or index creation in a migration, name the table's likely size and the lock taken, and confirm large tables use NOT VALID + VALIDATE (or CONCURRENTLY for indexes).
- **Seen:** 1 (pr-review, 2026-11)

### L-085: Ordered explicit row locks but forgot the locks foreign-key checks take
- **Area:** database, concurrency, lock order
- **Pattern:** A writer re-checked a parent row with a shared row lock, then inserted or updated child-referencing rows. A concurrent deleter held exclusive row locks on the referenced child rows and was waiting for the parent. Each foreign-key check needs a key-share lock on the referenced row, which the deleter's exclusive lock blocks, so the two deadlocked even though every explicit lock looked ordered.
- **Root cause:** Compared only the explicit `FOR SHARE` / `FOR UPDATE` statements of the two transactions, not the implicit locks their writes take (foreign-key checks, unique checks, updated rows).
- **Rule:** When ordering locks between transactions, include the referenced rows each insert or foreign-key update locks. Take the same explicit locks in the same order as the other writer (children before parent if it does), and lock rows you only update non-key columns of with `FOR NO KEY UPDATE`, which does not block foreign-key checks.
- **Check:** For each new lock or re-check in the diff, list the later writes in that transaction and the rows their foreign keys reference; confirm no concurrent writer holds `FOR UPDATE` on those rows while waiting for a lock this transaction already holds. When fixing one such lock, grep for every other `FOR UPDATE` / `FOR SHARE` on the same rows (shared lock helpers included) and apply the same lock mode.
- **Seen:** 2 (pr-review, 2026-11; pr-review, 2026-11: fixed the deleter's lock mode but routed other writers through a helper that still used `FOR UPDATE`)

### L-086: A new early exit in a worker left the in-progress status it had set
- **Area:** queues, background jobs, state
- **Pattern:** A worker marked a record "in progress" when it started and set a final status on success or error. A new branch for a benign cancellation returned early without setting any final status, so the record showed "in progress" forever.
- **Root cause:** Added the exit by looking only at the error-handling block, not at the status writes made earlier in the same job.
- **Rule:** Every exit path of a job that set a transient status must set a final one (or explicitly restore the previous one). Test each new exit path and assert the stored status afterwards.
- **Check:** For each new `return` or skip branch in a job, find every transient status the job writes before it and confirm the branch replaces it. For a new terminal state of the record, also check statuses set by work queued before the state change whose worker now refuses the record before reaching any status write; clear them in the state change itself.
- **Seen:** 2 (pr-review, 2026-11; pr-review, 2026-11)

### L-088: Split a test command into passes without checking the arguments it forwards
- **Area:** testing, tooling
- **Pattern:** A test script was split into two runner invocations (a parallel pass and a serial pass over a fixed file list) and forwarded its arguments to both. A file filter then matched nothing in one pass, which the runner treats as a failure, so running a single file always failed; files moved to the second pass could no longer be run through the old direct command.
- **Root cause:** Checked only the full, unfiltered run and the CI invocation, not how developers call the script with filters.
- **Rule:** When splitting a test command, run it with the common argument shapes (no arguments, a single file from each pass, a name filter, the CI flags) and make an empty pass succeed (e.g. pass-with-no-tests). Document how to run a file that moved to a separate pass.
- **Check:** For each changed test script, run it once with a single-file filter for a file in each pass and confirm exit code 0 when that file passes.
- **Seen:** 1 (pr-review, 2026-11)

### L-089: Gave parallel tasks a shared resource without stopping them when one fails
- **Area:** async, concurrency, database connections
- **Pattern:** Several tasks ran under `Promise.all` and shared one borrowed resource (a dedicated database connection). When one task failed, `Promise.all` rejected immediately, the caller cleaned up and returned the resource, and the other tasks kept running and used it afterwards, including transaction control on a connection another caller had already borrowed.
- **Root cause:** Treated the rejection of `Promise.all` as the end of the work, without noticing that it does not cancel or wait for the remaining tasks.
- **Rule:** When parallel tasks share a resource whose lifetime the caller controls, wait for every task to settle (`Promise.allSettled`, then rethrow the first failure) and give the tasks an abort signal they check before each use of the resource. Test a failure in one task while another is still in flight, and assert nothing touches the resource after the caller returns.
- **Check:** For each `Promise.all` over tasks that use a borrowed connection, client, file handle or lock, confirm the caller waits for all of them to settle and that the others stop after the first failure.
- **Seen:** 1 (pr-review, 2026-11)

### L-090: One item's permanent refusal stopped a retryable batch of independent external calls
- **Area:** external APIs, error handling, batch operations
- **Pattern:** A handler called an external API once per item in a loop wrapped in a single try. The first definite refusal (a 4xx for that item) ended the loop, so later items were never attempted, and since the refused item was always first, every retry stopped at the same place and the rest could never be processed. The response told the caller to retry for every failure, including ones a retry cannot fix (missing permission, invalid credentials).
- **Root cause:** Designed "a partial failure is finished by retrying" assuming every failure is transient, without classifying each failure per item as permanent or retryable.
- **Rule:** For a loop over independent items, catch per item. After a definite refusal for one item, record it and continue; stop early only on failures that may affect every item or may succeed later (timeouts, network errors, 5xx, rate limits). Report per-outcome counts, and suggest a retry only when a retryable failure occurred. Test a permanently refused item placed before a good one.
- **Check:** For each loop of external calls inside one try/catch in the diff, ask whether the items are independent; if so, confirm a 4xx on one item doesn't skip the rest, and that any "retry" wording is limited to retryable failures and is still true when an earlier item was refused.
- **Seen:** 2 (pr-review, 2026-11; pr-review, 2026-11: the fix still told the caller a retry would finish after an item had been refused)

### L-091: An access rule's wiring had no test that fails when it is removed
- **Area:** authorization, testing, React
- **Pattern:** Access checks for some routes were attached as middleware where the routes are registered, while the tests called the handlers directly. Removing the middleware from a route still passed every test, and the handler behind it accepted any resource id. Later, a UI filter limiting which options a caller is offered was written inline in a component: the rule helper it called was tested, but reverting the component's use of it passed every test.
- **Root cause:** Tested the access helper and the handlers or components in isolation and treated the wiring between them as too simple to break, so nothing tied the check to where it applies.
- **Rule:** When a route's authorization lives in middleware rather than in the handler, test the assembled route: send a request for an unauthorized resource through the real router (or assert the middleware chain for that route) and expect the denial. Prefer checks inside the handler, which handler tests already cover. In UI code, put the filtering an access rule drives in a pure function the component calls with its own inputs, and test that function.
- **Check:** For each route in the diff whose authorization is middleware, look for a test that goes through the router and would fail if that middleware were removed from that route. For each UI list or control filtered by role, confirm the filtering is a tested function, not inline component code.
- **Seen:** 2 (pr-review, 2026-11; pr-review, 2026-11)

### L-092: After resetting the module registry, a test seeded a singleton from its original import
- **Area:** testing
- **Pattern:** A test file reset its module registry and re-imported the module under test before each test, but filled a shared singleton (a cache) through an import made at the top of the file. The module under test got a fresh singleton, so the test filled a copy the code never read, and a security test meant to cover the "data already cached" path ran the "not cached" path instead.
- **Root cause:** Assumed a top-level import and a later dynamic import return the same instance, without checking what resetting the module registry does to singletons.
- **Rule:** When a test resets modules and re-imports the code under test, also re-import every singleton the test fills or inspects, after the code under test, and assert the precondition (for example that the cache returns the seeded value) before testing the behavior.
- **Check:** For each test file that resets modules, list top-level imports of stateful modules (caches, registries, singletons) and confirm the tests use a copy imported after the reset.
- **Seen:** 1 (pr-review, 2026-11)

### L-093: Added a server-side visibility rule to one read endpoint and missed a sibling endpoint over the same data
- **Area:** authorization, data access
- **Pattern:** A rule hiding some records from most roles was enforced server-side in one export endpoint, which ANDed a filter onto the client's query and checked the role from the session. A second export endpoint over the same records (used by a different, admin-only UI action) still checked only that a token existed and passed the client's filter through, so any signed-in user could call it directly and read the hidden records.
- **Root cause:** Scoped the fix to the endpoint named in the report and the UI that calls it, instead of listing every reader of the records the rule protects. Treated "only admins see the button" as if it limited who can call the endpoint. A later sibling search covered only server routes and missed a client query (a dashboard summary card) reading the same table directly.
- **Rule:** When adding or tightening a visibility rule for a set of records, search for every reader of those records by the table or query root they use, not by the caller in the report: server entry points (list, export, count, aggregate, download, batch and admin-only variants) and client queries (summary cards, widgets, search). Make each one use the shared filter, or a stricter role gate, and test each one directly with a role the UI never shows it to.
- **Check:** For each new visibility filter or role check in the diff, grep the whole codebase (handlers and client queries) for the table or query root it protects. Each reader must apply the same shared filter or gate, or the diff must say why it is exempt.
- **Seen:** 2 (pr-review, 2026-11; pr-review, 2026-11)

### L-094: Made a dormant UI control reachable without reviewing what it does when used
- **Area:** React, UI state
- **Pattern:** A filter checkbox that had never rendered (a wiring bug) was made visible as a side fix. Its change handler updated the filter but did not reset pagination, unlike the sibling control added in the same change, so users on a later page could land on an empty page after toggling it.
- **Root cause:** Treated reviving an existing control as a pure wiring fix and assumed its behavior had already been exercised. Code that never ran in production is effectively unreviewed new code.
- **Rule:** When a change makes previously unreachable code reachable (an unrendered control, a dead branch, a disabled flag), review and test its behavior to the same standard as new code. Give sibling controls the same conventions (page reset, validation, loading state).
- **Check:** For each control or branch the diff makes reachable, confirm a test exercises its handler, and compare its side effects with the controls next to it.
- **Seen:** 1 (pr-review, 2026-11)

### L-097: Cited a private planning document in code others maintain
- **Area:** documentation, collaboration
- **Pattern:** Code comments and test names explained a rule by pointing at a decision record kept only in the author's private notes. Teammates could not open the reference, and the comment no longer stated the rule itself.
- **Root cause:** Treated personal planning documents as shared project documentation and used the reference as shorthand for the rule.
- **Rule:** In code, tests, commit messages and PR text, state the rule or reason itself. Reference only documents that live in the repository or a shared tracker every maintainer can open.
- **Check:** Grep the added lines for decision-record ids, "ADR", "amendment" or other planning-note identifiers; each must point to a file in the repository or be replaced by the rule it stands for.
- **Seen:** 2 (user-feedback, 2026-11; pr-review, 2026-11)

### L-098: Wrote fewer tests than the agreed plan listed
- **Area:** testing, process
- **Pattern:** The agreed plan listed a denial test for each endpoint a newly allowed role must still be refused on. The implementation covered most of them and silently skipped two, so a later change to the shared check could open those endpoints without a failing test.
- **Root cause:** Wrote tests from a recollection of the plan instead of working through its test list item by item.
- **Rule:** Treat the plan's test list as a checklist: add each listed case, or record why it was dropped, before calling the work done.
- **Check:** Before finishing, map every test case the plan names to a test in the diff or to a noted deviation.
- **Seen:** 1 (pr-review, 2026-11)

### L-099: Dropped a git stash by position after the positions had shifted
- **Area:** git, process
- **Pattern:** Pushed a temporary stash, popped it (a conflict left it in place), then ran a chained `git stash drop stash@{0}`. By then the temporary entry was gone and `stash@{0}` named an older, unrelated stash, which got dropped. It was recovered from the dangling commit.
- **Root cause:** Treated `stash@{n}` as a stable name. It is a position that shifts whenever an entry is added or removed, and the check before the drop compared against the position, not the entry.
- **Rule:** Prefer a temporary commit or `git worktree` to stashing in a repo that already has stashes. When a stash is unavoidable, record its commit SHA from `git stash list --format='%H %gs'` right after pushing, and before dropping confirm that `stash@{n}` still resolves to that SHA. Never chain a drop after commands whose failure or success can change the list.
- **Check:** Before any `git stash drop`/`pop`, compare `git rev-parse stash@{n}` with the SHA recorded when the entry was created.
- **Seen:** 1 (self-review, 2026-11)

### L-100: Guarded external calls with a lease but not the local write that followed them
- **Area:** concurrency, external APIs
- **Pattern:** A per-record lease was renewed before each external call, but a final local write ran after the last call without checking the lease. If the lease expired and another change took it over after that call, the final write overwrote the other change. The first takeover test simulated the takeover before an earlier external call, so the renewal before that call caught it and the test still passed with the check removed.
- **Root cause:** Treated "renew before every external call" as covering the whole operation, without checking the steps after the last call.
- **Rule:** In the transaction of every local write that belongs to a leased operation, re-check or renew the lease and abort if it was lost, not only before external calls. Test a takeover placed just before each such write, with no external call in between.
- **Check:** For each leased operation in the diff, list its steps in order and mark which verify the lease; flag any local write after the last external call that doesn't. Confirm the takeover test fails with that check removed.
- **Seen:** 1 (self-review, 2026-12)

### L-101: Reversed one source's effect on a shared flag without checking the other sources
- **Area:** authorization, state transitions
- **Pattern:** Disabling a group switched off a shared per-user flag (and blocked the user's external login) for each member. The matching restore switched the flag back on for every member who looked group-disabled, without checking whether the user also belonged to another group that was still disabled. Because access checks read only the shared flag, restoring one group re-opened every other group the user belonged to. The restore could also run on a group that had never been disabled, since its only precondition was the group's current state.
- **Root cause:** Modeled a flag that several sources can set as if one source owned it, and inferred "this source set it" from evidence any source leaves behind.
- **Rule:** When several sources (groups, holds, admins) can each switch off a shared flag, clear it only when no remaining source still requires it: check every other source inside the transaction that clears it, or store the reasons separately and derive the flag from them. Never infer which source set a flag from evidence other sources also produce. Test a subject held off by two sources, restoring each in turn.
- **Check:** For each restore or undo of a per-subject flag in the diff, list every other path that sets the same flag and confirm the restore checks that each is no longer in force; look for a test with the subject in two sources.
- **Seen:** 1 (pr-review, 2026-12)

### L-102: Checked a paired undo action's precondition over a different set than the action it undoes
- **Area:** authorization, state transitions
- **Pattern:** A bulk "switch off" and its "switch back on" each ran a per-member permission check up front, but each over its own working set: the switch-off checked only members it would change, the switch-on checked every member. A member outside the caller's reach who was already off didn't stop the switch-off, but refused every later switch-on, so the caller could do the action and never undo it.
- **Root cause:** Derived each direction's precondition from the rows that direction touches, without asking whether the pair stays reversible for the same caller.
- **Rule:** For paired do/undo actions, apply the same eligibility precondition over the same population in both directions, or make the undo skip (not refuse) what the do never touched. Test a caller who can run the do, then the undo, with an out-of-reach member that the do skipped.
- **Check:** For each pair of opposite bulk actions in the diff, compare the sets their up-front checks iterate; flag any difference and look for a do-then-undo test.
- **Seen:** 1 (pr-review, 2026-12)

### L-104: Skipped an idempotent external write because an eventually consistent read said it was already done
- **Area:** external systems, consistency
- **Pattern:** A bulk lockout read each account's state from a provider's search index and sent the "block" call only for accounts the index showed unblocked. Right after an unblock, the index could still say "blocked", so the block was skipped while the local record was marked done; later runs skipped the record as finished, leaving the account usable indefinitely. Later, after the per-account write was made unconditional, the decision whether to act on a record at all still came from the same lagging read ("no account shows blocked, so leave this member alone"), so a record changed seconds earlier was reported unchanged and never retried.
- **Root cause:** Used a lagging read as the authority for whether a write was needed, to save one idempotent call.
- **Rule:** When the write is idempotent, send it whenever the target state matters (especially for lockouts), instead of deciding from an eventually consistent read; or re-read from a strongly consistent endpoint first. Never let a step that marks the local record done depend on a lagging "already done". This covers the decision to act on a record at all, not only which of its items to write.
- **Check:** For each external write in the diff guarded by `if (!state)` where `state` came from a search, list or cache, confirm the source is strongly consistent or remove the guard. Also flag any early `return` / skip of a record decided from the same lagging read.
- **Seen:** 2 (pr-review, 2026-12; pr-review, 2026-12)
