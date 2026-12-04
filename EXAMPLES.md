# Usage examples

One realistic, worked example per playbook — a scenario, what you'd
actually say, and what happens. Not a full transcript, enough to see the
discipline play out in practice. You never need to name a playbook
directly; describe the situation the way you normally would and
`core/engineering-loop.md` routes it for you — the "you say" lines below
are just realistic phrasing, not required syntax.

## Core

### `core/engineering-loop.md`
**Scenario:** any task at all — this is the front door.
**You say:** "Fix this bug where the checkout button does nothing on mobile."
**What happens:** classified as a bug fix, routed to `core/bug-fix.md`. Once
implemented, a fresh evidence-based pass verifies it independently before
anything is reported done.

### `core/bug-fix.md`
**Scenario:** a report that a signup form silently fails for some users.
**You say:** "Users say signup sometimes fails with no error message."
**What happens:** first reproduces the failure with a real test/script
before touching any code — turns out empty `phone` values crash a
downstream validator. Fixes the root cause, re-runs the exact repro to
confirm it now passes, and only then reports it fixed.

### `core/feature-development.md`
**Scenario:** adding CSV export to an admin dashboard.
**You say:** "Add a button to export the users table as CSV."
**What happens:** writes a failing test from the spec first (including
an empty-table edge case), confirms it fails for the right reason, then
implements the minimum to pass — no speculative "export as JSON too"
option nobody asked for. It first finds how the project is laid out (where
the closest existing export lives, which layer owns file generation) and
puts the code in that layer rather than in the button's click handler,
without adding a new library or folder structure unasked.

### `core/clarify-before-building.md`
**Scenario:** a request that could mean two different things.
**You say:** "Add pagination to the orders list."
**What happens:** asks one concrete question — "should page size be
fixed or user-configurable?" — because that changes the actual
implementation, rather than guessing and building the wrong one. Doesn't
ask about styling details that don't change what gets built.

### `core/issue-triage.md`
**Scenario:** a pile of unsorted bug reports in a tracker.
**You say:** "Triage these five new reports."
**What happens:** each gets a category (Defect/Enhancement) and a status
— one report with no repro steps becomes Incomplete with a specific ask
for what's missing, not silently left untouched.

### `core/finish-work.md`
**Scenario:** a bug fix is done in the working tree and the person wants it in review.
**You say:** "Finish this and raise a PR."
**What happens:** reads the real repo state, runs the project's own build and tests and shows the actual output, writes the missing changelog entry, scans every commit on the branch for secrets, then stops to ask before committing, again before pushing, and again before opening the pull request, which it fills in completely and reads back. A test run it could not do is reported as unverified, not as passed.

## Quality

### `quality/code-review.md`
**Scenario:** a teammate's PR adding a new payment endpoint.
**You say:** "Review this PR."
**What happens:** pulls the real diff (not the PR description), checks
it against a security pass, confirms the tests actually ran rather than
trusting "tests pass" as a claim, and reports findings split into
Blocking / Suggestions / Confirmed good.

### `quality/receiving-code-review.md`
**Scenario:** review feedback comes back with three items, one of them
worded vaguely ("needs proper validation").
**You say:** nothing — this triggers as soon as feedback arrives, on
either side of a review.
**What happens:** reads all three items first, asks one specific
question about the vague one instead of guessing at scope, then checks
the other two against the actual code — one turns out to conflict with a
comment explaining why the current behavior is intentional, so it's
pushed back on with the specific line that shows why, instead of
implemented on agreement alone.

### `quality/security-review.md`
**Scenario:** a diff adding a search-by-username API.
**You say:** "Security review this change."
**What happens:** walks the checklist, finds the query string is
interpolated directly into SQL, and proves it with a failing test that
sends `username=' OR '1'='1` against a local instance and gets every
user's row back, rather than just flagging "looks risky." Once it's
fixed, the same test is re-run and now fails to leak anything, then a
second pass re-runs it independently.

### `quality/vulnerability-watch.md`
**Scenario:** a new CVE for a PHP library just made the news.
**You say:** "Are we affected by this?"
**What happens:** reads the lockfile's actually-resolved version of the
library (not the manifest's loose range), checks the repo's own
Dependabot alerts first, then queries OSV.dev directly for the specific
advisory since it's too new to be indexed yet — finds the installed
version is one patch behind the fixed release, reports it with the
exact upgrade target, and hands the fix to `dependency-upgrades.md`.

### `quality/architecture-review.md`
**Scenario:** a new shared event that three teams will consume.
**You say:** "Review this design before we ship it."
**What happens:** scales scrutiny to the fact that three teams depend on
it — checks who can publish to the topic, whether one stuck consumer
backs up the others, and whether the payload carries data one consumer
shouldn't see by default.

### `quality/frontend-testing.md`
**Scenario:** a new modal component.
**You say:** "Write tests for this modal."
**What happens:** tests by role/label the way a user would find things
(not internal class names), checks keyboard/focus behavior on open and
close, and confirms a new test actually fails before the fix and passes
after. Tests are tagged (smoke, regression, and where they may run), and a
paginated table is walked to its real last page instead of clicking "next"
twice.

### `quality/backend-testing.md`
**Scenario:** a new `/orders` POST endpoint.
**You say:** "Write tests for the new orders endpoint."
**What happens:** reads the real request schema first — every
`required: true` field becomes a missing-field test case straight off
the spec, not from memory — plus a concurrency case and an
idempotency check for retried requests. Seeding and cleanup go through a
named data-layer function rather than SQL typed inside the test, and each
test carries a suite tag so smoke can be run on its own.

### `quality/exploratory-qa.md`
**Scenario:** a client hands over a staging URL with no test plan.
**You say:** "Here's the staging link, tell me what's wrong with it
before we ship."
**What happens:** maps every page and state the app actually offers
first (not a guessed list), cross-checks that map against the real
routes in source if available, prioritizes toward checkout/auth/
destructive flows over static pages, then hands each prioritized flow to
`frontend-testing.md`/`backend-testing.md`'s own edge-case checklists —
producing one report with a coverage map (tested / tested-lightly /
explicitly skipped, with a reason) plus findings, not a bare bug list.

### `quality/design-review.md`
**Scenario:** a new marketing landing page built from a brief, no
existing design system in the repo.
**You say:** "Build the new landing page from this brief."
**What happens:** writes a short `DESIGN.md` from the brief before
building, runs a deterministic check for generic-looking layout tells
(purple gradients, bounce easing, near-zero border-radius variety) and
fixes what it finds, then screenshots the result at 375px/768px/1280px,
fixes the top issues from a real look at those screenshots (capped at
three rounds, not open-ended polishing), and reports the detector result
plus the screenshots rather than just saying "it looks good."

### `quality/docs-sync.md`
**Scenario:** a README that hasn't been touched in a year.
**You say:** "Check if the README is still accurate."
**What happens:** verifies each documented command actually runs,
finds one flag that was removed two versions ago, updates that one
line, and leaves the rest of the accurate prose untouched rather than
rewriting it for style.

### `quality/observability.md`
**Scenario:** a new background job syncing data every 5 minutes.
**You say:** "Build this sync job."
**What happens:** names the signal that would catch it silently failing
for hours (seconds-since-last-success, emitted every run, not just on
success), logs at the actual failure points, and sets the alert
threshold well before "quietly broken all day" territory.

### `quality/writing-style.md`
**Scenario:** writing the PR description for a moderately involved change.
**You say:** "Write the PR description for this."
**What happens:** cuts the sentence that just restates the diff, names the
actual thing that was checked instead of "this should work now," and
turns three disconnected one-line bullets into the two connected
sentences they actually were. For a harder case (writing meant for a wider
audience, where subtler AI-sounding patterns matter more), a follow-up
pass through [github.com/blader/humanizer](https://github.com/blader/humanizer)
catches what this playbook's own checklist doesn't name explicitly — used
after, not instead of, the checks above.

### `quality/token-efficiency.md`
**Scenario:** a long-running debugging session that's read several large
log files and is about to need its context compacted.
**You say:** "Keep going — fix the actual issue."
**What happens:** before reading on, greps each log for the specific
error rather than re-reading the whole file; when context needs to
shrink, the user's own earlier statement of what "fixed" means stays
pinned along with the most recent turns, only the superseded tool output
gets pruned, and a tool result never ends up separated from the call
that produced it — if something genuinely can't be kept, that's said
explicitly rather than silently dropped.

### `quality/frontend-engineering-review.md`
**Scenario:** a checkout page a customer says is unusable with a keyboard and slow on a phone.
**You say:** "Review the checkout page's frontend engineering."
**What happens:** lists the real states (empty cart, error, long address), runs an accessibility and a throttled performance audit on each and saves the output, then tabs through by hand and finds a modal that traps focus, which the automated run missed. Reports it above a small render cost, fixes it, and has a separate pass re-run the audits on a fresh browser profile.

### `quality/api-design-review.md`
**Scenario:** a partner API about to get a second client.
**You say:** "Review our orders API before the partner integrates."
**What happens:** calls each endpoint with good, bad, unauthenticated and someone-else's-id requests, finds a 200 response carrying an error body and a get-by-id route with no ownership check, and marks the proposed rename of one field as breaking with the affected clients found by searching the repo.

### `quality/database-design-review.md`
**Scenario:** a report query that got slow as the table grew.
**You say:** "Why is the monthly report slow, and is the schema sound?"
**What happens:** dumps the real schema, runs the engine's plan on production-like volume, finds a function wrapped around an indexed column forcing a full scan, adds the narrow fix, and notes that the backup has never been restored.

### `quality/infrastructure-review.md`
**Scenario:** a Terraform change that "just resizes a database."
**You say:** "Review this infra change."
**What happens:** reads the plan, not the source, sees the resize is a replacement of a stateful resource with no deletion protection, stops there and asks a human before anything is applied outside a scratch environment.

### `quality/resilience-review.md`
**Scenario:** a service that went down when a payment provider got slow.
**You say:** "Make sure a slow dependency can't take this service down again."
**What happens:** inventories every outbound call, finds an HTTP client with no timeout and retries in two layers, fixes both, then blocks the provider in a scratch environment and confirms checkout degrades to a clear message while the rest of the site keeps working.

### `quality/change-impact-review.md`
**Scenario:** a developer wants to change a shared date-formatting helper to drop seconds.
**You say:** "Change formatTimestamp to omit seconds."
**What happens:** searches the repo for the name, its re-exports and the string form, finds 14 callers plus a nightly export job that parses the output and a dashboard alert that matches the old format. Ranks the export job high because the failure would be silent, stops and asks before editing, then pins current behavior with a characterization test, adds the new format beside the old one, and has a separate pass repeat the search from scratch.

### `quality/silent-failure-review.md`
**Scenario:** a nightly import reports success but some customers are missing.
**You say:** "Find where this import can fail without telling anyone."
**What happens:** sweeps for empty catches, discarded results and fire-and-forget tasks, finds a broad catch that returns an empty list when the CRM call fails. In a scratch environment it makes the stub CRM return 500 and confirms the job still exits 0 and logs nothing. It then lets the error propagate with context and confirms the run now fails with a clear log line. A separate pass replays the fault and re-searches for the same pattern.

### `quality/mcp-and-agent-review.md`
**Scenario:** a team wants to give an agent a community MCP server that reads their tracker and posts comments.
**You say:** "Review this MCP server and our agent before we connect it to the tracker."
**What happens:** inventories the tools, finds the server uses one admin token for every user and that the agent reads public issues while holding private data and a comment-posting tool. In a scratch project it plants a marker instruction in an issue and watches the agent act on it. It recommends a scoped token, a confirmation on posting, a step and cost limit and a pinned server version, then asks before anything is connected and has a separate pass replay the probes.

### `quality/marketing-content-audit.md`
**Scenario:** a founder asking for "an SEO audit" before a content push.
**You say:** "Run an SEO audit on our marketing site."
**What happens:** confirms it means all five sections (SEO, technical
SEO, schema, copywriting, GEO) rather than guessing, fetches the real
page with a plain HTTP client (catching, for example, a page that
renders fine in a browser but returns an empty shell to a non-JS
crawler), validates every structured-data block against both Google's
Rich Results Test and the Schema.org Validator rather than eyeballing
the JSON-LD, and flags a GEO benchmark one of the sources cited as an
unverified vendor claim instead of recommending it as settled fact.

### `quality/architecture-decision-record.md`
**Scenario:** a team picked a message broker six months ago and nobody remembers why.
**You say:** "Write down why we chose this broker, and check it still holds."
**What happens:** searches the repo, docs and tickets for an earlier record, finds none, drafts one with the real options (the one chosen, a managed alternative, doing nothing), checks the license and the measured throughput from the source, states the downsides accepted and a revisit trigger, and has a separate pass confirm every claim and link.

### Reference files (`quality/reference/`)
Not playbooks, so no routing of their own; they are read by the playbook that cites them.

**Scenario:** an intermittent "deadlock detected" error in production.
**You say:** "Orders sometimes fail with a deadlock error, find out why."
**What happens:** `core/bug-fix.md` reproduces it first by running two transactions that update the same rows in opposite order, reads `reference/concurrency-and-transactions-standards.md` section 2 only, fixes the update order and adds a bounded retry for the deadlock error, then a separate pass reruns the two-transaction test.

**Scenario:** a question about a technology nobody wrote a file for.
**You say:** "Add Bluetooth pairing to the device app."
**What happens:** the loop reads `reference/technology-index.md`, finds `wireless-iot-standards.md`, reads its BLE section (MTU, pairing, platform differences), and builds with a real-device test plan. For a topic the index lists as not covered, the agent says so, reads the official documentation for the exact version, and proves the claim on the running system instead of answering from memory.

**Scenario:** reviewing a cloud change.
**You say:** "Is this AWS setup production ready?"
**What happens:** `quality/infrastructure-review.md` reads the plan, then holds it against `reference/cloud-standards.md` pillar by pillar (identity, network, recovery, cost) and reports each gap with the evidence.

**Scenario:** a code review of a Flutter pull request.
**You say:** "Review this Dart change."
**What happens:** `quality/code-review.md` reads the diff, holds it against `reference/dart-flutter-standards.md` (a `BuildContext` used after an await, an undisposed controller, state created inside `build`), runs the analyzer and tests, and reports each finding with the line and the failing check.

**Scenario:** setting up a new project's configuration and structure.
**You say:** "Set up env config, constants and translations for the new Expo app."
**What happens:** `core/feature-development.md` reads `reference/code-organization-standards.md` and `reference/react-native-expo-standards.md`, creates one typed config module validated at start with build profiles per environment and an example env file with no real values, moves literals into named constants, routes every visible word through the message catalog with a pseudo-locale check, wires dependencies in one composition root, and a separate pass confirms nothing private reaches the app bundle.

## Change types

### `change-types/refactoring.md`
**Scenario:** an untested 200-line function that needs breaking up.
**You say:** "Refactor this function into smaller pieces, same behavior."
**What happens:** writes characterization tests capturing today's actual
output first (since none exist), then extracts functions in small steps,
running the suite after each one — not one big rewrite checked only at
the end.

### `change-types/dependency-upgrades.md`
**Scenario:** bumping a major version of an HTTP client library.
**You say:** "Upgrade axios to the latest major version."
**What happens:** reads the changelog for breaking changes first, greps
the codebase for the specific API it flags as changed, upgrades that one
dependency alone (not bundled with unrelated bumps), and runs the full
suite before calling it done.

### `change-types/database-migration.md`
**Scenario:** renaming a column used across several services.
**You say:** "Rename the `user_id` column to `customer_id`."
**What happens:** refuses to do it as one step — expands (adds the new
column), migrates (dual-writes and backfills), and only contracts (drops
the old one) once a search of every consumer and real query traffic
show nothing still reads it and a fresh backup has been restored
successfully, each stage its own deploy. Every stage's rollback is run
on a copy of real data before it ships, and after each stage the checks
written beforehand are run against the real rows.

### `change-types/incident-response.md`
**Scenario:** the API is returning 500s for all users right now.
**You say:** "Production is down, API is 500ing for everyone."
**What happens:** assesses blast radius, defaults to rolling back the
last deploy rather than debugging live in production, confirms the
rollback against the real error-rate signal, and only root-causes
properly once service is actually restored.

### `change-types/release.md`
**Scenario:** shipping a fix to how discount codes are validated at checkout.
**You say:** "Ship this checkout fix."
**What happens:** classifies it as higher-risk despite looking simple,
puts it behind a flag at 5% of traffic first, names the real health
signal (checkout completion rate, not "no complaints yet"), and confirms
before widening — not a straight deploy to everyone.

### `change-types/performance.md`
**Scenario:** a reported slow search endpoint.
**You say:** "The search endpoint feels slow with lots of results."
**What happens:** profiles before touching anything rather than guessing
at "the slow part" — finds an unused debug-string computation running on
every row, removes just that, and measures before/after with real
numbers instead of "feels faster."

## Autonomy

### `autonomy/mission-mode.md`
**Scenario:** wanting an agent to keep the test suite green continuously.
**You say:** "Take ownership of keeping CI green on this repo."
**What happens:** runs on a written mission file with an explicit
autonomy level (starting `bounded`, not the riskiest option by default),
loops perceive→plan→act→verify→report, and stops immediately at any
listed hard stop rather than improvising past it.

### `autonomy/roles.md`
**Scenario:** wanting a recurring dependency-vulnerability check.
**You say:** "I want something that regularly checks for vulnerable
dependencies."
**What happens:** rather than one of the seven built-in personas, a new
one gets defined in four lines (name, remit, which playbook it follows,
access level) — a "Dependency Auditor" that's read-only for the audit
itself, matching the existing template rather than inventing a new format.

**Scenario (Claude Code only):** wanting to spend less on routine
build/fix work without dulling review.
**You say:** "Use a cheaper model for anything that just builds or fixes,
keep review on the strongest one" — or nothing at all, since that's
already the installed default.
**What happens:** each persona is tagged *verify* or *implement* — Code
Reviewer, Manual/Exploratory Tester, Product Owner / Blind Tester, and Bug
Hunter (it also fixes, but it's the persona named for independently
re-confirming someone else's fix) default to the strongest model; Feature
Builder, Test Writer, and Project Bootstrapper default to a lighter one,
since a verify-tagged pass independently re-checks their work anyway.
Override one persona
(`AGENT_PLAYBOOKS_MODEL_CODE_REVIEWER=haiku`), a whole tier
(`AGENT_PLAYBOOKS_MODEL_VERIFY`/`AGENT_PLAYBOOKS_MODEL_IMPLEMENT`), or set
both tier variables to the same value for one model everywhere — set at
install time, not something to configure after the fact.

### `autonomy/standing-permission.md`
**Scenario:** tired of re-approving test runs and feature-branch commits.
**You say:** "I'm fine with you running tests and committing to feature
branches without asking each time."
**What happens:** a written, scoped grant covers exactly those two
action types — a later request to merge to `main` or deploy still gates
normally, since it was never named in the grant, no matter how related
it seems.

### `autonomy/blind-build-verify.md`
**Scenario:** want a test suite that can't quietly pass because the
tester saw how the code actually works.
**You say:** "Set up a builder and a tester for this feature who don't
see each other's work."
**What happens:** a Product Owner / Blind Tester agrees the requirement
and writes the spec to the requirements store; a Builder reads only that
spec and builds on a new branch; the tester writes and runs tests from
the same spec alone, never the Builder's diff, and reports only which
checks failed — never the expected values — back to the Builder on a
fail.

### `autonomy/requirements-store.md`
**Scenario:** the blind-tester flow above needs one place to hold the
spec, readable by the tester and the builder but writable only by the
tester.
**You say:** nothing extra — this is the shared store
`blind-build-verify.md` already reads from and writes to.
**What happens:** a local, git-tracked file per requirement by default
(no database, no server) — or, if the project already runs one, the same
four operations (`read`/`list`/`query`/`write`/`link`) point at a real
database instead, without changing how either role uses it.

### `autonomy/test-case-tracker.md`
**Scenario:** a tester and a human reviewer both need to track the same
set of test cases over time, without one overwriting the other's calls.
**You say:** "Track these test cases somewhere we can both update."
**What happens:** a CSV with two independent status columns (the
tester's own, and the reviewer's), notes and a solution field, always
downloadable — and, in Claude Code, optionally rendered as a friendly
editable table that syncs back to the same file.

## Safety

### `safety/safety-guardrail.md`
**Scenario:** wiring up a hard block against destructive commands.
**You say:** "Set up the safety guardrail for this project."
**What happens:** wires the deny-pattern check into the tool's
pre-execution hook, then actually tests it — one known-safe command runs
normally, one known-dangerous one (like `git push --force`) gets hard
blocked, not just logged.

### `safety/secret-scan.md`
**Scenario:** wiring up a hard block against committing real credentials.
**You say:** "Set up the secret-scan guardrail for this project."
**What happens:** installs the git pre-commit hook (works regardless of
which tool is used, since it fires on the commit itself), then actually
tests it — a fake-but-real-shaped secret gets a commit genuinely
rejected, and an ordinary code change still commits normally afterward.

### `safety/config-protection.md`
**Scenario:** an agent facing a failing lint check tries to edit
`.eslintrc.js` to turn the failing rule off, instead of fixing the code.
**You say:** "Set up config-protection for this project."
**What happens:** installs the git pre-commit hook (works regardless of
which tool is used, same reasoning as secret-scan.md — most AI coding
tools have no pre-write hook to block this with at all), then actually
tests it — committing a fresh `.eslintrc.js` for the first time succeeds,
modifying that same tracked file and recommitting is genuinely rejected,
and an ordinary source-file change still commits normally afterward.

### `safety/memory-hygiene.md`
**Scenario:** an agent recalls "this function handles retries" from an
earlier session.
**You say:** (no special phrasing needed — this applies automatically
whenever a stored memory is about to be acted on)
**What happens:** before trusting that recalled fact, it re-checks the
actual function — if it's been rewritten since, the memory is treated as
unverified and re-derived from the current code, not acted on as-is.

### `safety/sensitive-data.md`
**Scenario:** a "download my data" account-settings feature.
**You say:** "Build a feature letting users export all their account data."
**What happens:** classifies fields (name/email as directly identifying,
support-ticket text as high-sensitivity by default), rejects a plan to
log the full export payload for debugging, and defines a retention
window before shipping instead of "we'll figure out deletion later."

## Project

### `project/project-bootstrap.md`
**Scenario:** pointing an agent at a repo it's never seen before.
**You say:** "Onboard yourself to this codebase."
**What happens:** detects the real test/lint commands from the actual
config (never invents one that "should" work), writes a grounded
`AGENTS.md`, wires the safety guardrail if the tool supports it, and
actually runs the detected commands to confirm they work before
reporting done.

### `project/project-audit.md`
**Scenario:** inheriting a project with an unknown amount of technical debt.
**You say:** "Audit this project and tell me what's wrong."
**What happens:** runs the existing quality checklists across the whole
project, reports findings ranked by real impact, and stops to wait for
explicit approval on what to fix — it doesn't start changing code just
because it found something.

## Mapping

### `mapping/codebase-mapping.md`
**Scenario:** inheriting a codebase with zero documentation.
**You say:** "Document this codebase module by module."
**What happens:** finds real module boundaries from the dependency
graph rather than folder names (catching, for example, two folders that
freely import each other's internals and are really one coupled unit),
writes a verified doc per module, and only generates a matching skill
per module if you ask for it afterward.

### `mapping/database-mapping.md`
**Scenario:** a schema with no reliable documentation.
**You say:** "Document the database."
**What happens:** documents each column from its real constraints and
how code actually uses it — catching, for instance, an `is_active`
column that the app only ever uses to mean "email confirmed," not
"account enabled" — and flags a foreign key that was dropped in a past
migration but is still relied on by a live query.

### `mapping/third-party-api-integration.md`
**Scenario:** integrating with a partner API whose docs are behind a login.
**You say:** "Analyze this partner API and help us integrate with it."
**What happens:** inspects the actual login form to find the real auth
mechanism rather than asking you to guess, tests read-only endpoints in
one batch, asks once (not per-endpoint) before touching anything that
creates or charges something real, and writes the verified findings to
a doc you can actually implement against.

### `mapping/game-dev-ai-tooling-reference.md`
**Scenario:** wiring Claude into a Godot project before the team starts
using it day to day.
**You say:** "Set up an MCP server so Claude can drive the Godot editor."
**What happens:** names the real, currently-maintained options (not one
remembered from training data) with their actual licenses and
maintenance state, flags that the fastest-looking option's
code-execution tools are gated behind an environment variable that
shouldn't be left on by default, and leaves out two tools originally
considered for a different ask (AI-generated game music and facial
animation) because their license status couldn't be confirmed from
their own sources — a caveat wasn't treated as good enough to include
them anyway.

### `mapping/website-ui-replication.md`
**Scenario:** a team wants a public site's layout and components rebuilt in their own stack and theme.
**You say:** "Rebuild this page's UI in our design system, from this URL."
**What happens:** extracts the page's real structure, tokens and assets into verified Markdown specs first (checking each against the live page), stops for your approval of the specs, then implements only the approved parts in your stack and theme, and has a separate pass compare screenshots at several viewports before anything is called done. Content and brand assets you do not own are flagged rather than copied.

## Media

### `media/demo-video.md`
**Scenario:** wanting a narrated walkthrough of a new feature.
**You say:** "Make a demo video showing off the new export feature."
**What happens:** turns a plain-text script (`SAY:`/`SHOW:` lines) into
narrated audio and a screen recording using free local tools, then
actually plays back the result to confirm timing lines up before calling
it done — not just assembling files and assuming it works.

### `media/video-review.md`
**Scenario:** a stakeholder sends a screen recording of a bug instead of
writing a ticket.
**You say:** "Here's a recording of the bug — tell me what's wrong."
**What happens:** extracts the audio and key frames, transcribes locally,
drafts findings (summary, key points, bugs/gaps, fix-vs-build asks), then
re-verifies each one against the actual frames/transcript before
reporting — and can hand any one "fix" ask to `../core/engineering-loop.md`
if you want it turned into an implementation plan.

### `media/doc-review.md`
**Scenario:** a stakeholder emails a requirements doc instead of filing a
ticket.
**You say:** "Here's the spec — review it and tell me what needs to
happen."
**What happens:** extracts the text (page images too, for a scanned or
image-heavy PDF), reads it in bounded chunks regardless of length, drafts
a summary/key-points/queries-raised/action-items report, re-verifies each
finding against the actual extracted text before reporting — and can hand
any one "fix" or "build" action item to `../core/engineering-loop.md` if
you want it acted on.
