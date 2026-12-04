# Playbook flows

A visual map of every playbook's actual process — the shape of what happens, not the detailed rules and anti-patterns behind each step (those are delivered on install; see the main [README](README.md)). Each diagram mirrors the real numbered process in that playbook, not a simplified stand-in.

## Core

### `core/engineering-loop.md`

Router + independent-verification rule — start every task here

```mermaid
flowchart TD
    A[Request comes in] --> B{Classify against\nplaybook triggers}
    B -->|Ambiguous| C[clarify-before-building.md]
    B -->|Unsorted report| D[issue-triage.md]
    B -->|Work done, wrap up| W[finish-work.md]
    B -->|Matches a playbook| E[Plan the approach]
    B -->|Nothing matches| N[Use judgment,\nnote the gap]
    N --> E
    C --> E
    D --> E
    W --> W2[finish-work.md runs its own\nchecks, asks, and adds a fresh\npass for risky changes]
    W2 --> J
    E --> E2[Present the plan; wait\nunless told to skip it]
    E2 --> F[Implement via\nthe routed playbook]
    F --> G[Verify independently:\nfresh, evidence-based pass]
    G -.->|Implementer is the risk| BV[blind-build-verify.md]
    BV --> H
    G -->|Fails, new info| F
    G -->|Fails, no progress\nafter repeated tries| K[Stop: report what's\nruled out, ask]
    G -->|Cannot re-run here| R2[Report the gap explicitly]
    R2 --> H
    G -->|Passes| H{Matches AGENTS.md\nrule 5?}
    H -->|Yes| I[Stop, ask\nfor confirmation]
    H -->|Yes, named in a\nstanding-permission grant| J
    F -.->|rule 5 applies at the\nmoment of the action| I
    H -->|No| J[Report]
    I -->|Approved| J
    I -->|Declined| J2[Report: action not taken]
```

### `core/bug-fix.md`

Reproduce-before-fix workflow

```mermaid
flowchart TD
    A[Bug reported] --> B[Reproduce it]
    B -->|Dependency will not\ninstall or build| Z[Stop: report failing\ncommand and error]
    B -->|Can't reproduce| C[Ask for more detail]
    B -->|Reproduced| D[Isolate smallest\nfailing case]
    D --> E[Fix the root cause only,\nno bundled changes]
    E --> F[Re-run repro +\nfull test suite]
    F -->|Still fails, new info| D
    F -->|Still fails, no progress\nafter repeated tries| H[Stop: report what's\nruled out, ask]
    F -->|Passes| I[Independent re-check,\nstep 5]
    I -->|Fails| D
    I -->|Passes| G[Report]
```

### `core/feature-development.md`

Test-first feature workflow

```mermaid
flowchart TD
    A[Feature request] --> B{Spec ambiguous\nin a way that\nchanges the design?}
    B -->|Yes| C[Ask, don't guess]
    C -->|Answered| D
    B -->|No / resolved| D[Write failing test]
    D --> E[Confirm it fails\nfor the right reason]
    E --> E2{Does this already\nexist to reuse?}
    E2 -->|Yes: reuse it| F[Implement minimum code,\nin the right layer, to the\nproject's architecture]
    E2 -->|No: build it| F
    F --> G[Run full suite,\nconfirm new test passes]
    G -->|New test or existing test fails| F
    G -->|Fails 3 times, no progress| X[Stop: report\nwhat is ruled out, ask]
    G -->|Suite cannot run| X2[Stop: report\nwhat is blocked]
    G -->|Passes, no regressions| G2{UI-visible\nchange?}
    G2 -->|Yes| G3[design-review.md]
    G2 -->|No| V[Independent check, step 8,\nincluding one case the\nimplementation never saw]
    G3 --> V
    V -->|Fails, new information| F
    V -->|Fails 3 times\nwith no progress| X
    V -->|Passes| H[Report]
```

### `core/clarify-before-building.md`

Resolve a genuinely ambiguous request before implementation starts

```mermaid
flowchart TD
    A[Request has\napparent ambiguity] --> B{Would two reasonable\nanswers change\nwhat gets built?}
    B -->|No| C[Not a real fork:\npick one, proceed]
    C --> G
    B -->|Yes| D[Ask specific,\nanswerable questions]
    D --> E[Batch all blocking\nquestions, at most 5]
    E -->|Answered| F[Write the resolved\ndecision down]
    E -->|No one can answer,\nor more than 5 needed| F2[Pick the lowest-risk reading,\nrecord it as an assumption,\nno destructive or outward action]
    F --> G[Proceed to\nfeature-development.md\nor bug-fix.md]
    F2 --> G
```

### `core/issue-triage.md`

Sort a new bug/enhancement report into a category and status

```mermaid
flowchart TD
    A[New report arrives] --> B[Assign category:\nDefect or Enhancement]
    B --> C{Duplicate of an\nopen report?}
    C -->|Yes| F2
    C -->|No| C2{Actionable as-is?}
    C2 -->|No| G0{Ambiguous rather than\nunder-specified?}
    G0 -->|Yes| CL[clarify-before-building.md]
    G0 -->|No| D[Incomplete:\nask for the specific gap]
    C2 -->|Yes| E{Priority:\nnow, later or never?}
    E -->|Later| F[Deferred\n+ written reason]
    F -->|Revisit condition met| G
    E -->|Never| F2[Declined or duplicate,\nwritten reason,\nmaintainer confirms]
    F2 -->|Maintainer confirms| X[Closed]
    F2 -->|Maintainer disagrees| E
    E -->|Now or queued| G[Ready for\nengineering-loop.md]
    G --> H[Resolved, once\nindependently verified]
    D -->|Info arrives, back to Untriaged| B
    CL -->|Answered| C2
```

### `core/finish-work.md`

Take finished work to "checked, documented, committed, pushed, in review", with a yes before each step that changes history or leaves the machine

```mermaid
flowchart TD
    A[Work is done] --> B[Read the real repo state:\nbranch, remote, changes]
    B --> C{Safe to finish?}
    C -->|Nothing changed, rebase or merge\nin progress, on default branch,\nwrong remote| Z[Stop, say why]
    C -->|Yes| D[Run the project's own checks,\nshow real output]
    D -->|Failed or not run| Y[Stop: not a pass,\noffer to fix]
    Y -->|Person says go on, in words| E
    D -->|Passed| E[Update changelog and\ndocs the change made untrue]
    E --> E2[Re-run the checks]
    E2 --> F[Scan every commit on the\nbranch for secrets]
    F -->|Secret found| X[Stop: never commit,\nrotate if it was pushed]
    F -->|Clean| F2{Money, identity, personal data,\nmigration or deploy?}
    F2 -->|Yes| F3[Fresh pass given only\nthe claim and the diff]
    F2 -->|No| G
    F3 --> G{Ask: commit?}
    G -->|Yes| H[Stage by name,\nsubject + body]
    G -->|No| N
    H -->|Hook fails| H2[Fix the cause,\nnew commit]
    H2 --> H
    H --> I{Ask: push?}
    I -->|Yes| J[Push the branch,\nnever forced]
    I -->|No| N
    J -->|Rejected| J2[Read why, offer\nanother branch name]
    J2 --> I
    J --> K{Ask: raise request,\nmerge, or stop?}
    K -->|Stop| N
    K -->|Raise| L[Fill every field,\nread it back]
    K -->|Merge| K2{Ask: merge now?}
    K2 -->|No| N
    K2 -->|Yes| M0{Protected branch or\nrules disallow?}
    M0 -->|Yes| L
    M0 -->|No| M[Merge; full suite\non the result]
    M --> K3{Ask separately:\npush default branch,\ndelete merged branch}
    L --> N[Report what was checked,\nwhat was not]
    K3 --> N
```

## Quality

### `quality/code-review.md`

Diff review checklist

```mermaid
flowchart TD
    A[Diff/PR to review] --> B[Get the real diff]
    B --> C[Check correctness\n+ edge cases]
    C --> D[Check security:\nsecurity-review.md]
    D --> D2{UI-visible\ndiff?}
    D2 -->|Yes| D3{design-review.md\nran?}
    D3 -->|Yes| E
    D3 -->|No| D4[Record as a finding]
    D4 --> E
    D2 -->|No| E[Check convention\nadherence]
    E --> F{Tests actually ran,\nand can you run them?}
    F -->|Cannot run| R2[State in report: not\nindependently verified]
    F -->|Yes| R[Re-verify each\nBlocking finding]
    R2 --> R
    R --> S{High-stakes diff?}
    S -->|Yes| S2[Second pass:\nquality only]
    S -->|No| L
    S2 --> L[Label check +\npointer for every dismissal]
    L --> G[Report: Blocking /\nSuggestions / Confirmed good]
    G --> H[Independent recheck\n+ fix handoff,\nengineering-loop.md step 4]
```

### `quality/receiving-code-review.md`

How the person being reviewed responds

```mermaid
flowchart TD
    A[Feedback received] --> B[Read all of it\nbefore reacting]
    B --> C{Every item\nclear?}
    C -->|No| D[Ask about all unclear\nitems before implementing any]
    C -->|Yes| E[Verify each item\nagainst real code]
    D --> E
    E --> F{Verification\nsupports it?}
        F -->|No| G[Push back with\nspecific reasoning]
    G --> K
        F -->|Can't verify| H[Say so explicitly,\nask how to proceed]
    H --> K
    F -->|Yes| I[Implement one at a time:\nblocking, then simple, then complex]
    I --> J[Test each\nbefore the next]
    J --> K[Report what changed,\nnot performed agreement]
    K --> V[Hand back: reviewer re-runs\ntests, confirms each finding]
```

### `quality/security-review.md`

Language-agnostic security checklist

```mermaid
flowchart TD
    A[Diff to review] --> B[Get the real diff]
    B --> B2{Untrusted author?}
    B2 -->|Yes| B3[Ask first; run scanners\nonly in a sandbox]
    B2 -->|No| S
    B3 --> S[Run the project's real\nscanners, if it has any]
    S --> C[Walk every changed file\nagainst the checklist]
    C --> D{Concrete exploitable\nscenario exists?}
    D -->|No| E[Not a finding:\nnote as investigated]
    E --> H
    D -->|Yes| F[Record: file, line,\nscenario, severity]
    F --> P{Critical/high: safe to\nprove with a test or local PoC?}
    P -->|Yes| G[Rank by severity]
    P -->|Unsafe or impossible| P2[Mark: reasoned,\nnot demonstrated]
    P2 --> G
    G --> H[Report: proven vs.\nreasoned-only, per finding]
    H --> V[After a fix: re-run the proof,\nconfirm it now fails]
    V --> I[Verify independently,\nengineering-loop.md step 4]
```

### `quality/architecture-review.md`

Design-level review: visibility, failure containment, access boundaries, operational control

```mermaid
flowchart TD
    A[Design to review] --> B[Add system-specific\nitems to the base checklist]
    B --> R[Scale review depth to\nhow far the change reaches]
    R --> P[Check for a recorded\npast decision on this area]
    P --> C[Walk checklist against\nthe actual design]
    C --> D[Name where each item\nis actually satisfied]
    D --> E{Item unsatisfied?}
    E -->|Yes| F[Real gap, or a\ndeliberate tradeoff?]
    E -->|No| G[Next item]
    F --> G
    G -->|More items| C
    G -->|Checklist done| H[Report gaps ranked by\nwhat breaks first]
    H --> V[Verify independently—\nre-check every 'satisfied' pointer]
```

### `quality/frontend-testing.md`

Test layering for UI code

```mermaid
flowchart TD
    A[UI code to test] --> A2{Every spec case\naccounted for?}
    A2 -->|Yes| B{Pick the layer}
    A2 -->|No| B
    B --> C[Component/unit]
    B --> D[Integration]
    B --> E[End-to-end/browser]
    C --> F[Assert on behavior,\nnot implementation]
    D --> F
    E --> F
    F --> G[Wait for the real state,\nnot just present]
    G --> G2[Stable locator,\nnot positional]
    G2 --> G3[Verify current state\nrather than assume it]
    G3 --> G4[One action per step:\nwatch for duplicates]
    G4 --> H[Check accessibility]
    H --> H5[Responsive: breakpoints,\ni18n/RTL, CWV budget]
    H5 --> I[Run suite: fails without\nchange, passes with it]
    I --> J[Capture video/screenshot\nevidence for E2E]
    J --> K{No automated layer?}
    K -->|Yes| K2[Manual/exploratory pass]
    K -->|No, layer exists| N
    K2 --> L[Capture network/API\nrequest+response evidence]
    L --> M[Write evidence-backed\nreport: steps, API calls,\nbugs, suggestions]
    M --> N{Worth automating?}
    N -->|Yes| O[Codify into real test code,\ngrounded in actual source]
    N -->|No, one-off check| P[Report is the\ndeliverable]
    O --> Q[Run for real,\ncapture pass/fail output]
    Q --> V[Independent check,\ntest-code-standard.md section 8]
    V --> R[If it fails later:\ndiagnose vs behavior,\nfix, re-verify, revert if not fixed]
```

### `quality/backend-testing.md`

Test layering for server code

```mermaid
flowchart TD
    A[API/logic to test] --> A2{REST + OpenAPI,\nor GraphQL?}
    A2 --> B[Derive test matrix\nfrom real schema]
    B --> C{Pick the layer}
    C --> D[Unit]
    C --> E[Integration:\nreal dependency]
    C --> F[Contract]
    D --> G[Cover auth, deadlocks,\nidempotency]
    E --> G
    F --> G
    G --> G4{Test env\nconfirmed?}
    G4 -->|No| G6[Ask approval]
    G4 -->|Yes| G5[Load + data-volume\ntest before release]
    G6 --> G5
    G5 --> H[Manage test\ndata]
    H --> H2[Poll async\ncompletion, no sleep]
    H2 --> H3[Mock only\nwhat can't run]
    H3 --> H4{No automated\nsuite yet?}
    H4 -->|Yes| H5[Hit the real endpoint,\ncapture request+response]
    H5 --> H6[Evidence-backed report]
    H6 --> H7{Worth automating?}
    H7 -->|Yes| H8[Codify into real\ntest code]
    H7 -->|No, one-off| END[Report is the deliverable]
    H4 -->|No, suite exists| H8
    H8 --> I[Run suite: new test\nfails, then passes]
    I --> V[Independent check,\nstandard section 8]
    V --> J[If it fails later:\ndiagnose, fix,\nre-verify, or revert]
```

### `quality/exploratory-qa.md`

Given a URL with no other direction: discover journeys, then test them

```mermaid
flowchart TD
    A[Given: a URL or\nrunning app, no other spec] --> B{Scope and access granted:\nauth, destructive-action limits?}
    B -->|No| ST[Stop and ask]
    B -->|Yes| B2[Pace requests; stop on a\nrepeated 429 or 403, report blocked]
    B2 --> C[Map the app:\nnav, routes, distinct states]
    C --> D{Source access\navailable too?}
    D -->|Yes| E[Cross-check discovered\npages against real routes]
    D -->|No| F[Black-box map only]
    E --> G[Build a coverage map:\nfound / prioritized / out of scope]
    F --> G
    G --> G2{Active security probing\nallowed?}
    G2 -->|No| H0[Skip probing, note it\nin the report]
    G2 -->|Yes| H
    H0 --> H
    H[For each prioritized journey:\nfrontend/backend-testing.md +\nsecurity-review.md + a11y/perf/SEO checks]
    H --> I[Capture evidence the\nsame way those playbooks do]
    I --> R[Re-reproduce each finding\nfrom a clean start]
    R --> J[One site-wide report:\ncoverage map + findings]
    J --> V[Second pass follows the\nrepro steps for critical/high]
    V --> K{Worth automating\nwhat was found?}
    K -->|Yes| K2[Ask the user; say where\nthe new tests will live]
    K2 -->|Approved| L[frontend-testing.md step 14 /\nbackend-testing.md step 8]
    K2 -->|Declined| M
    L --> M2[Report the result of\nthe automated tests]
    K -->|No| M[Report is the deliverable]
```

### `quality/docs-sync.md`

Verify doc claims against real code, run the project's real linter

```mermaid
flowchart TD
    A[Docs may be stale] --> B[Inventory\ndoc claims]
    B --> C[Verify each claim\nagainst real code]
    C --> D[Run the real linter,\ncheck-only mode]
    D --> S
    C --> E{Classify the claim}
    E -->|Accurate| F[Leave alone]
    E -->|Drifted| G[Update to\nmatch code]
        E -->|Security or validation\nclaim| X[Route to bug-fix or\nsecurity-review; wait for\nthe human]
    X --> S
    E -->|Orphaned| H[Remove]
    C --> I{Real capability with\nno doc coverage?}
    I -->|Yes| J[Flag—ask before\nwriting new docs]
    G --> R[Re-check corrected claims,\nrun doc examples, re-lint]
    R --> S[Report]
    F --> S
    H --> S
    J --> S
    S --> V[Verify independently—\nengineering-loop.md step 4]
```

### `quality/observability.md`

Instrument a feature so its failures surface before a user reports them

```mermaid
flowchart TD
    A[Feature going to prod] --> B[Name 1-2 signals\nthat reveal failure]
    B --> C[Log at decision\n+ failure points]
    C --> D{Page someone,\nor just record?}
    D -->|Alert-worthy| D2[Ask the owner for the\nminutes threshold]
    D2 --> E[Wire to a\nreal alert]
    D -->|Diagnostic only| F[Log/dashboard only]
    E --> G{Signal reaches a real\ndashboard or alert?}
    F --> G
    G -->|No dashboard or cannot open| N[Mark not confirmed,\nflag the gap]
    G -->|Yes| T{Safe way to trigger the failure\noutside prod?}
    T -->|No| N
    T -->|Yes| T2[Trigger it, watch the\nsignal actually fire]
    T2 --> V
    N --> V[Verify independently,\nengineering-loop.md step 4]
```

### `quality/writing-style.md`

Prose that reads like someone who understands the change

```mermaid
flowchart TD
    A[Prose to write] --> B[Cut padding,\nhedges, stock phrases]
    B --> C[Concrete nouns;\nname the actor when it matters]
    C --> D[Bullet only genuine lists;\nvary sentence length]
    D --> E[Back claims with what\nwas actually checked]
    E --> F[Reread it—cut what you\nwouldn't say to a colleague]
```

### `quality/marketing-content-audit.md`

SEO, technical SEO, schema, copywriting, and GEO audit, each backed by a real fetch or tool output

```mermaid
flowchart TD
    A[Audit requested] --> A1{Site is the user's, or\ntesting allowed? Approval to send\nURLs to outside tools?}
    A1 -->|No| ST[Stop and ask]
    A1 -->|Yes| B{Which audit types?}
    B -->|Unstated| C[Ask, or default to\nthe full set for one page]
    B -->|Named| D[Fetch the real pages]
    C -->|Declined or no answer| D
    C --> D
    D -->|A tool cannot run| D2[Mark that check\nnot verified]
    D --> E[Section 1: SEO:\non-page + indexability]
    D --> F[Section 2: Technical SEO:\ncrawl, speed, CWV, mobile]
    D --> G[Section 3: Schema:\nvalidate structured data]
    D --> H[Section 4: Copywriting:\nclarity, tone, AI-tell check]
    D --> I[Section 5: GEO:\nextractability, citations]
    D2 --> J
    E --> J[Consolidate one report:\nfinding, evidence, fix]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> V[Second pass re-fetches each\ncited URL and re-runs the named\ntool for every critical finding]
    V --> K{Fixes are code/content\nchanges in this repo?}
    K -->|Yes| L[Route each through\n../core/engineering-loop.md]
    K -->|No, external only| M[Report as-is:\nnothing to implement here]
```

### `quality/design-review.md`

Check a visual UI change looks deliberate, with real multi-viewport screenshots

```mermaid
flowchart TD
    A[UI built or changed] --> B{Project has a\nDESIGN.md / design system?}
        B -->|No| C[Propose a DESIGN.md; write it\nonce the user agrees,\nskip for a trivial change]
    B -->|Yes| D[Build/review against it]
    C --> D
    D --> E[Run the deterministic\nAI-design-tell detector]
        E -->|Findings| F[Fix, re-run]
    F --> E
    E -->|Clean| G[Screenshot at 3 widths:\nmobile/tablet/desktop]
    G --> H[Self-review screenshots,\nfix real issues, bounded rounds]
    H --> I[Report: detector result +\nscreenshots + rationale]
    I --> V[Independent recheck—\nengineering-loop.md step 4]
```

### `quality/token-efficiency.md`

Read narrow, reuse before regenerating, shrink long sessions safely

```mermaid
flowchart TD
    A[Task needs info\nor is running long] --> B{Need the whole\nfile/output, or\njust a part?}
    B -->|Part| C[Grep/search for the\nexact section first]
    B -->|Whole, or\nit IS the evidence| D[Read/keep it in full]
    C --> E{Already written\nthis session?}
    D --> E
    E -->|Yes, reusable| F[Reuse it]
    E -->|No| G[Do the work]
    F --> H[Carry forward a\nsummary, not the raw blob,\nunless it's the evidence itself]
    G --> H
    H --> I{Session running long,\nneeds to shrink?}
    I -->|No| J[Continue]
    I -->|Yes| K[Apply compaction\ninvariants below]
    K --> J
```

### `quality/vulnerability-watch.md`

Sweep real dependencies for known exposed CVEs

```mermaid
flowchart TD
    A[New disclosure, or\na scheduled sweep] --> B[Read the real dependency\nmanifest/lockfile]
    B --> C{Repo hosted on GitHub\nwith alerts enabled?}
    C -->|Yes| D[Pull open Dependabot/\nsecurity alerts via gh api]
    C -->|No| E[Run the project's own\naudit command]
    D --> F0{Disclosure already\nsurfaced by alerts\nor audit?}
    E --> F0
    F0 -->|Yes| G
    F0 -->|No| F1{Private project?}
    F1 -->|Yes| F2[Ask before sending\nthe package list]
    F2 -->|Approved| F[Query OSV.dev / GHSA for\nthe specific disclosure]
    F2 -->|Declined| G2[Record: not checked against OSV or\nGHSA; local audit only]
    G2 --> J
    F1 -->|No| F
    F --> G{Installed version inside\nthe affected range?}
    G -->|No| H[Not a finding:\nnote as checked]
    H --> J
    G -->|Yes| M{Grep: is the vulnerable\ncode path actually called?}
    M -->|No| N[Record as low real-world\nexploitability, with why;\ntransitive: unknown, not low]
    M -->|Yes| I[Record: package, installed\nversion, range, CVSS, fix version]
    N --> I
    I --> J[Report, per\nqa-report-format.md]
    J --> K[Hand fixes to\ndependency-upgrades.md]
    K --> L[Verify independently,\nengineering-loop.md step 4]
```

### `quality/frontend-engineering-review.md`

Review web UI engineering: state, accessibility, speed, bundle, browser security

```mermaid
flowchart TD
    A[UI change or report] --> B[Step 1: run the app,\nlist real screens + states]
    B --> C[Step 2: per screen, automated audit\naccessibility + performance]
    C --> D[Step 3: manual pass:\nkeyboard, zoom, small viewport]
    D --> D2[Step 4: performance causes\nfrom measurement]
    D2 --> E[Step 5: read the code for\nstate, effects, structure]
    E --> E6[Step 6: browser-side\nsecurity paths]
    E6 --> F[Step 7: rank findings by user impact]
    F --> G[Step 8: fix smallest first, shared\ncomponents need approval, re-run audit]
    G --> V[Step 9: independent re-run,\nfresh profile, same throttling]
```

### `quality/api-design-review.md`

Review an API or event contract: shape, errors, pagination, versioning, breaking changes

```mermaid
flowchart TD
    A[New or changed interface] --> M{Step 0: live or\nstatic mode?}
    M -->|Live| L0{Host confirmed\nnon-production with the user?}
    M -->|Static| S0[Mark runtime claims\nUNVERIFIED]
    L0 -->|Yes| B
    L0 -->|No or unsure| S0
    S0 --> B[Step 1: find the contract,\nclients and style, sample by risk]
    B --> C[Step 2: capture real behavior live,\nor read code and tests in static mode]
    C --> D[Step 3: walk the checklist\nper endpoint]
    D --> E0[Step 4: check evolvability:\nversioning, enums, database leakage]
    E0 --> E[Step 5: classify each change:\ncompatible or breaking]
    E --> F[Step 6: smallest fix\nplus migration path]
    F --> V[Step 7: independent replay,\nor re-read in static mode]
    V -->|Claim fails| F
    V -->|Holds| R[Report]
```

### `quality/database-design-review.md`

Review schema, indexes, plans, transactions and migrations

```mermaid
flowchart TD
    A[Schema or query concern] --> A0[Name the engine\nand its kind]
    A0 --> B[Read real schema\nand real queries]
    B --> C[Check integrity:\nkeys, constraints, types]
    C --> D[Check access paths:\nplans on real volume]
    D --> E[Check transactions\nand concurrency]
    E --> F[Check lifecycle:\nretention, backup, restore]
    F --> G[Smallest fix +\nmigration plan]
    G --> M[Check migrations:\nappend-only, rebuild-safe]
    M --> V[Independent re-run\nof plans and constraints]
```

### `quality/infrastructure-review.md`

Review infrastructure from the plan, never apply to shared systems without a human

```mermaid
flowchart TD
    A[Infra change] --> B[Produce plan/diff\nread-only]
    B --> C[List destroys,\nreplacements, new exposure]
    C --> D[Walk checklist: identity, network\nand data, reproducibility,\nrecovery, pipelines, cost]
    D --> E[Check recovery:\nrollback + restore proven]
        E --> F{Environment named\nscratch by the user?}
    F -->|No or unsure| G[Stop, ask a human]
    F -->|Yes| H[Apply to scratch env]
        G --> V[Independent pass: regenerate\nthe plan, compare, re-check\nthe dangerous lines]
    H --> V
```

### `quality/resilience-review.md`

Deadlines, retries, overload and shutdown, proven by fault injection

```mermaid
flowchart TD
    A[Service or change] --> B[List every outbound\ncall and queue]
    B --> C[Per call: deadline,\nretry, fallback]
    C --> D[Check overload\nand shutdown paths]
    D --> D2[Degraded modes:\nwhat the user sees]
    D2 --> D3{Scratch env isolated,\nfault list agreed?}
    D3 -->|No| X[Stop, ask; report the\nfaults as unverified]
    D3 -->|Yes| E[Inject a fault\nin a scratch env]
    E -->|Cannot reproduce| F2[Report as unverified]
    F2 --> V
    E --> F[Observe blast radius]
    F --> G[Smallest fix,\nre-inject]
    G --> V[Independent\nfault replay]
    X --> R[Report]
    V --> R
```

### `quality/architecture-decision-record.md`

Write, review or supersede a decision record

```mermaid
flowchart TD
    A[Decision needed or found] --> A1{Step 1: hard to reverse,\nbroad, or a pattern others copy?}
    A1 -->|No| A2[Skip: no record needed]
    A1 -->|Yes| B[Step 2: check existing records\nfor a prior decision]
    B -->|Already covered| B2[Follow it, or supersede it]
    B -->|Not covered| B3{Decision folder exists?}
    B3 -->|No| B4[Ask before creating one]
    B3 -->|Yes| C
    B4 -->|Approved| C[Step 3: state the problem\nand the constraints]
    B4 -->|Declined| A2
    C --> D[Step 4: list real options\nwith evidence]
    D --> E[Step 5: present options and a\nrecommendation; the owner chooses]
    E --> F[Step 6: write the record,\nlink code and tickets]
    F --> G[Step 7: human review;\nstatus stays proposed]
    G -->|Rejected| F
    G --> V[Step 9: check the claims against\nthe repo and the sources]
    V -->|Claim fails| F
    V --> H[Accepted, once the owner approves]
    H --> I[Step 8: maintain: supersede,\nnever rewrite]
```

### `quality/change-impact-review.md`

Find who and what a shared-code edit touches before making it

```mermaid
flowchart TD
    A[Planned edit to shared code] --> B[Step 1: state the change\nas a before and after]
    B --> C[Step 2: search for callers,\nimports and references]
    C --> D[Step 3: look past the code:\ndata, config, schedules, docs]
    D --> E{Step 4: any consumer\noutside this repo?}
    E -->|Yes, found| F[Record owner and contract]
    E -->|Unknown or not reachable| G[Mark UNVERIFIED\nand name who to ask]
    E -->|None found,\nsearch recorded| H[Step 5: rank blast radius]
    F --> H
    G --> H
    H --> I{Step 6: high rank or\nirreversible effect?}
    I -->|Yes| J[Ask the user before editing:\nshow the list and the plan]
    I -->|No| K[Step 7: choose tests\nto add first]
    J -->|Approved| K
    J -->|Declined or no answer| Z[Stop and report\nthe impact list only]
    K --> L[Step 8: edit in the\nsmallest safe step]
    L -->|A test fails| L2[Revert that edit,\nreport it]
    L2 --> R
    L --> V[Step 9: independent\nre-search and test run]
    V -->|A new consumer or\nfailure turns up| H
    V -->|Holds| R[Report]
    Z --> R
```

### `quality/silent-failure-review.md`

Find swallowed errors and hidden fallbacks and prove them by forcing the fault

```mermaid
flowchart TD
    A[Code, service or symptom] --> B[Step 1: hunt by pattern\nfor candidate sites]
    B --> C[Step 2: classify each site\nby what it hides]
    C --> D[Step 3: rank by what\nthe hidden failure costs]
    D -->|Low| L[List as UNVERIFIED-low,\nno fault test]
    L --> R
    D -->|Medium or high| E{Step 4: scratch env isolated\nand fault list agreed?}
    E -->|No or unsure| X[Report candidates\nas UNVERIFIED]
    E -->|Yes| F[Step 5: write a fault test\nthat forces the failure]
    F -->|Failure is visible\nalready| G[Drop the candidate,\nnote why]
    F -->|Failure stays silent| H0{Fix changes what callers get,\nrejects requests or stops a worker?}
    H0 -->|Yes| H1[Show before and after,\nwait for approval]
    H0 -->|No| H
    H1 -->|Approved| H
    H1 -->|Declined| U[Report as unfixed]
    H[Step 6: smallest fix:\nsurface it] --> I[Step 7: rerun the\nsame fault test]
    I -->|Still silent, under 3 tries| H
    I -->|3 failed attempts| U
    I -->|Now visible| V[Step 8: independent\nfault replay]
    V -->|Differs from claim| H
    V -->|Holds| R[Report]
    G --> R
    X --> R
    U --> R
```

### `quality/mcp-and-agent-review.md`

Review an MCP server or tool-calling agent: tools, auth, injection, budgets, evals

```mermaid
flowchart TD
    A[MCP server or agent] --> B[Step 1: inventory tools,\nsources, credentials, actions]
    B --> B2{Third-party server?}
    B2 -->|Yes| B3[Step 1: dependency review,\nthen ask before running it]
    B2 -->|No| C
    B3 -->|Review passed, user approves| C[Step 2: review tool design]
    B3 -->|Failed or declined| N[Report: not installed,\nnot probed]
    C --> D[Step 3: review auth\nand permissions]
    D --> E[Step 4: review injection\nand data exposure]
    E --> F[Step 5: review budgets\nand stop rules]
    F --> G{Step 6: scratch setup isolated,\nattack list agreed?}
    G -->|No or unsure| X[Report claims\nas UNVERIFIED]
    G -->|Yes| H[Run the attack and\nlimit probes]
    H -->|A limit fails| I[Smallest fix,\nre-probe]
    I --> H
    I -->|3 failed attempts| U[Report as unfixed]
    H -->|All hold| J[Step 7: check evals\nand regressions]
    J -->|No evals, or they regress| M[Record a finding,\nmedium or higher]
    M --> V
    J -->|Evals hold| V[Step 8: independent\nreplay of the probes]
    V -->|Claim fails| I
    V -->|Holds| R[Report]
    X --> R
    N --> R
    U --> R
```

## Change types

### `change-types/refactoring.md`

Behavior-preserving restructuring

```mermaid
flowchart TD
    A[Structural change,\nno behavior change] --> B{Tests already\ncover this code?}
    B -->|No| B2{Behavior can be\npinned by a test?}
    B2 -->|No| Z[Stop: say so, ask]
    B2 -->|Yes| C[Write characterization\ntests first]
    B -->|Yes| D[Confirm they pass]
    C --> X{Step renames or moves\nsomething exported or\nused outside this repo?}
    D --> X
    X -->|Yes| Q[Ask first,\nwait for approval]
    X -->|No| E[Make one small step]
    Q -->|Approved| E
    Q -->|Declined| S[Skip that step,\nreport it]
    S --> J
    E --> F[Run full suite]
    F -->|Red| R[Undo only that step,\nnever reset --hard,\nthen retry smaller]
    R --> E
    R -->|3 attempts,\nno convergence| Z2[Stop, report]
    F -->|Green| G{More steps\nneeded?}
    G -->|Yes| X
    G -->|No| H{Behavior change\nturned out necessary?}
    H -->|Yes| I[Stop, route to\nbug-fix/feature-development]
    H -->|No| J[Confirm nothing\nobservable changed]
    J --> V[Verify independently,\nengineering-loop.md step 4]
    V -->|Behavior change found| E
    V -->|Clean| K[Report]
```

### `change-types/dependency-upgrades.md`

Bumping a dependency version safely

```mermaid
flowchart TD
    A[Bump a dependency] --> B[Read changelog for\nbreaking changes]
    B --> C[Check how it's\nactually used here]
    C --> C2{Major bump, runtime or\nlockfile change, or new licence?}
    C2 -->|Yes| C3[Ask first]
    C2 -->|No| D[Upgrade one dependency\nat a time]
    C3 -->|Approved| D
    C3 -->|Declined| S[Stop, report]
    D --> E[Run full test suite]
    E -->|Red| D
    E -->|Fails 3 times,\nno progress| X[Stop, report\nwhat is ruled out]
    E -->|Green| F{Coverage incomplete\nfor this area?}
    F -->|Yes| G[Actually run the app]
    F -->|No| H{Security-driven\nupgrade?}
    G --> H
    H -->|Yes| I[Confirm CVE addressed:\nadvisory + re-run audit]
    H -->|No| J
    I --> J[Verify independently,\nengineering-loop.md step 4]
    J -->|Fails| D
    J -->|Passes| K[Report]
```

### `change-types/database-migration.md`

Safe schema changes via expand/migrate/contract

```mermaid
flowchart TD
    A[Schema change] --> B{Additive\nor breaking?}
    B -->|Additive| C[One stage]
    B -->|Breaking| D[Stages: expand →\nmigrate → contract]
    C --> G
    D --> G[Per stage: write forward +\nrollback + expected-state checks]
    G --> R[On a real data copy: run forward,\ncheck, run rollback, check, re-run]
    R --> H[Test under realistic concurrent\naccess, lock limits + isolation level]
    H --> X{Contract stage?}
    X -->|Yes| Y[Prove no caller uses old shape,\nrestored backup, human sign-off]
    X -->|No| J
    Y --> J[Confirm before\nshared/production]
    J --> K[Run it; run the expected-state\nchecks against real rows]
    K -->|Mismatch| L[Stop and report,\nask before any rollback]
    K -->|Match| V[Verify independently—\nengineering-loop.md step 4]
        V -->|More stages| G
    V -->|Last stage| Z[Report]
    V -->|Fails| G
```

### `change-types/incident-response.md`

Restore service first, root-cause after

```mermaid
flowchart TD
    A[Live outage] --> A2[Notify owner or on-call]
    A2 --> B[Assess blast radius]
    B --> C{Rollback available?}
    C -->|Yes| M1{Migration in the\nlast deploy?}
    M1 -->|No| D[Ask per rule 5,\nthen roll back]
    M1 -->|Yes| M2[Stop: confirm with\na human first]
    M2 -->|Human approves code\nand schema rollback| D
    M2 -->|Human chooses forward-fix| E
    C -->|No / equal harm| E[Ask per rule 5,\nthen forward-fix]
    D -->|Declined| S[Stop, report, escalate]
    E -->|Declined| S
    D --> F[Verify via real signal,\nnot command success]
    E --> F
    F -->|Still broken| B
    F -->|Still broken after 2\nattempts or 15 min| ES[Escalate to a human]
    F -->|Looks healthy| F2[Second responder confirms,\nor note self-confirmed]
    F2 --> W[Watch 30 min or one\nfull traffic cycle]
    W -->|Degrades again| B
    W -->|Holds| G[Root-cause properly,\nno longer under pressure]
    G --> H[Write down\nwhat happened]
```

### `change-types/release.md`

Decide blast-radius limits and rollback path before a release starts

```mermaid
flowchart TD
    A[Change ready to ship] --> B{Risk level?}
    B -->|Low| C[Name the rollback,\nconfirm, deploy]
    C -->|Declined| X[Stop]
    C --> L
    B -->|Higher| D[Pick rollout mechanism:\nflag / staged / window]
    D --> E[Decide rollback\npath up front]
    E --> E1{Irreversible migration, or\nyank, deprecate, unpublish?}
    E1 -->|Yes| E3[Stop: explicit\nhuman sign-off]
    E1 -->|No| E2[Exercise the rollback\npath once, outside prod]
    E3 -->|Signed off| E2
    E3 -->|Declined| X
    E2 -->|Rollback fails| E
    E2 --> F[Name health signal +\ndegraded threshold]
    F --> F2[Confirm before the\nfirst exposure]
    F2 -->|Declined| X
    F2 --> G[Release to a small stage]
    G --> H[Watch the signal]
    H -->|Degraded| I[Roll back to\nincident-response.md]
    H -->|Healthy| J{More exposure\nto reach?}
    J -->|Yes| K[Confirm before\nwidening]
    K -->|Approved| G
    K -->|Declined| H2[Hold at current stage]
    J -->|No| L[Confirm live version + signal\nfrom the source, not the tool]
    L --> V[Verify independently,\nengineering-loop.md step 4]
    V -->|Signal outside threshold\nor version mismatch| I
    V -->|Confirmed| R[Report]
```

### `change-types/performance.md`

Profile before optimizing, measure the same way after

```mermaid
flowchart TD
    A[Reported slowdown] --> B0{Shared or production\nsystem to profile?}
    B0 -->|Yes| B1[Ask first]
    B0 -->|No| B[Profile before\ntouching anything]
    B1 -->|Approved| B
    B1 -->|Declined| S[Stop, report]
    B --> C[Reproduce under\nrealistic conditions]
    C --> D[Identify actual\nbottleneck]
    D --> E[Smallest change\nthat addresses it]
    E --> F[Measure again,\nsame way]
    F -->|No gain outside\nthe spread| E
    F -->|Gain outside spread| G[Run full test suite]
    G -->|Regressed| E
    G -->|Regressed 3 times| X[Stop, report\nwhat is ruled out]
    G -->|Faster, no regression| H[State any\ntradeoff explicitly]
    H --> V[Independent re-measure,\nsame conditions]
    V -->|Numbers do not reproduce| E
    V -->|Reproduced| K[Report]
```

## Autonomy

### `autonomy/mission-mode.md`

Standing-objective autonomous operation, with an explicit autonomy dial

```mermaid
flowchart TD
    A[Standing mission written] --> B[Pick autonomy level:\nsupervised/bounded/full-lights-out]
    B --> C0{STOPPED.md exists or\ndaily cycle cap hit?}
    C0 -->|Yes| H[Stop, write STOPPED.md,\nsurface it]
    C0 -->|No| C[Perceive real\ncurrent state]
    C --> D[Plan next\nhighest-value item]
    D --> D2{Would this hit a hard stop\nor escalation trigger?}
    D2 -->|Yes| H
    D2 -->|No| AP{Supervised, or push, merge,\ndeploy or publish?}
    AP -->|Yes| AP2[Human approves?]
    AP2 -->|No or silence| H
    AP2 -->|Yes| E
    AP -->|No| E[Act via\nengineering-loop.md]
    E --> F[Verify independently]
    F -->|Fails, under N tries| E
    F -->|Fails N times| H
    F -->|Passes| G{Hard stop or\nescalation trigger?}
    G -->|Yes| H
    G -->|No| I[Report, repeat]
    I --> C0
```

### `autonomy/roles.md`

Reusable personas, and when delegating to one is worth it

```mermaid
flowchart TD
    A{Need to delegate?} -->|Can't state the exact ask,\nor can't verify the answer| B[Do it directly]
    A -->|Can do both| C{Existing persona fits?}
    C -->|Yes| D[Use it: Bug Hunter,\nFeature Builder, Product Owner/\nBlind Tester, Code Reviewer,\nTest Writer, Manual Tester,\nProject Bootstrapper]
    C -->|No| E[Define new role: name, remit,\nplaybook, access, model tier,\nhow its work gets checked]
    E --> T[Trial on tasks with\nknown answers]
    T -->|Wrong or invented findings| E
    T -->|Matches| F
    D --> F[Follow its\nlinked playbook exactly]
    F --> V[Output carries evidence;\nchecked per engineering-loop.md step 4]
    V -->|Check fails| F
```

### `autonomy/standing-permission.md`

A written, bounded grant letting the agent skip per-action confirmation for explicitly named actions only

```mermaid
flowchart TD
    A[Human writes grant:\nactions + scope + duration] --> B[Agent hits an action]
    B --> B1{Grant revoked or\nexpired?}
    B1 -->|Yes| D
    B1 -->|No| C{Literally named\nin the grant?}
    C -->|No| D[Ungranted: normal\nconfirmation gate]
    C -->|Yes| C2{In scope and\nnot expired?}
    C2 -->|No| D
    C2 -->|Yes| E{On the permanent\nfloor list?}
    E -->|Yes: destructive or\nguardrail-blocked| D0[Refuse or hand to\nthe human; a grant\ncannot cover it]
    E -->|No| F[Proceed without asking]
    F --> G[Log action + which\ngrant line covered it]
    D --> H[Ask for confirmation]
    H -->|Yes| F
    H -->|No| Z[Do not act, report]
```

### `autonomy/blind-build-verify.md`

A builder and a tester that never see each other's work — code vs. test cases, each from the same spec only

```mermaid
flowchart TD
    A[Request arrives] --> B[Product Owner / Blind Tester:\nagree acceptance criteria]
    B --> C[Write spec to\nrequirements store]
    C --> D[Present plan to requester]
    D -->|Wants to review the plan| E[Discuss, revise,\nrecord the decision]
    D -->|Skip straight to review| F
    E --> F[Builder reads its task's\nspec only, builds on a new branch]
    F --> G[Tester writes test cases\nfrom the spec, into the tracker]
    G --> H[Tester runs tests against\nthe Builder's branch]
    H -->|Fail| I[Tester reports which checks\nfailed, not expected values]
    I -->|Round 1 or 2| F
    I -->|Third failed round| E2[Stop: report what is\nruled out, ask]
    H -->|Pass| H2{Planted marker found in\nBuilder diff or notes?}
    H2 -->|Yes| LK[Stop: report the leak]
    H2 -->|No| J{Deploy, merge or push\nto a shared branch?}
    J -->|Yes| K[Stop, ask for\nconfirmation]
    J -->|No| L[Report]
    K -->|Approved| L
    K -->|Declined| L2[Report: not shipped]
```

## Safety

### `safety/safety-guardrail.md`

A real, enforced block on destructive shell commands

```mermaid
flowchart TD
    A[Command about to run] --> B[block-dangerous.sh checks\nagainst deny_patterns]
    B -->|Matches destructive pattern| C[Exit 2: blocked,\nreason on stderr]
    B -->|Cannot parse the call, no jq or\npython, or script missing| C
    B -->|Not on the list| D[Exit 0: runs. Merge, deploy, publish,\nreset --hard, branch -D are not on it,\nso the agent still asks per rule 5]
    C --> E[Hard block\nin the tool]
```

### `safety/secret-scan.md`

A real, enforced block on committing real secrets/credentials

```mermaid
flowchart TD
    A[Content about to be\nwritten or committed] --> A2{Staged path under a\n.never-commit prefix?}
    A2 -->|Yes| C
    A2 -->|No| B[detect-secrets.sh checks\nagainst known token formats]
    B -->|Matches a known secret format| C[Exit 2: blocked,\nreason on stderr]
    B -->|Cannot parse the call| C
    B -->|No known shape| D[Exit 0: proceeds.\nNot proof there is no secret]
    C --> E[Hard block:\ncommit rejected or\nwrite refused]
```

### `safety/config-protection.md`

A real, enforced block on editing an existing linter/formatter config to

```mermaid
flowchart TD
    A[File about to be\nwritten, or staged for commit] --> B[block-config-edit.sh checks basename against\nprotected_files and .protected-configs]
    B -->|Not a protected name| D[Exit 0: proceeds normally]
    B -->|Protected name| C{Already existed\nbefore this change?}
    C -->|No: first-time creation| D
    C -->|Yes| E[Exit 2: blocked,\nreason on stderr]
    E --> F1[Claude Code:\nhard block pre-write]
    E --> F2[git pre-commit:\ncommit rejected]
    F1 --> G[Fix the flagged code,\nnot the config]
    F2 --> G
```

### `safety/memory-hygiene.md`

Don't trust a remembered fact once its source code has changed

```mermaid
flowchart TD
    A[Recalled memory\nabout code] --> B{References code, a file, a symbol,\nor outside-system state?}
    B -->|No: a preference\nor decision| C[Label as stated intent,\nnot a code fact]
    B -->|Yes| D[Re-check the source or\nre-query the system]
    D --> E{Still matches?}
    E -->|Yes| F[Treat as valid]
    E -->|No / gone| G[Treat as unverified,\nre-derive from current code]
    G --> G2[Update or discard\nthe stale memory]
```

### `safety/sensitive-data.md`

Classify data before deciding how strictly to handle it

```mermaid
flowchart TD
    A[Feature touches personal/\nsensitive data] --> B[Classify on the ladder:\ncredentials, special-category,\ndirect, indirect, none]
    B -->|None| Z[Stop: no handling needed]
    B -->|Unsure| C[Treat as more sensitive\nuntil confirmed]
    C --> D
    B -->|Sure| D[Minimize what's\ncollected/stored]
    D --> E[Encrypt at rest\n+ in transit]
    E --> E2[Verify region of storage,\nbackups and pipelines]
    E2 --> F[Keep out of logs,\nerrors, analytics]
    F --> G[Define retention\n+ deletion story]
    G --> H[Restrict access\nto minimum needed]
    H --> T[Verify on the running system:\nsearch logs, run a deletion,\nread encryption, try access]
    T -->|Value in logs, copy left after\ndeletion, or access allowed| E
    T -->|System unreachable| U[List as unverified in report]
    U --> V
    T -->|Clean| V[Verify independently,\nengineering-loop.md step 4]
    V -->|Fails| T
```

## Top level

### `project/project-bootstrap.md`

Onboard an agent to an unfamiliar repo, and wire the guardrail + personas into it

```mermaid
flowchart TD
    A[Unfamiliar repo] --> A0{Step 0: list the files you will\ncreate or change; human approves?}
    A0 -->|No| ST[Stop, change nothing]
    A0 -->|Yes| B[Step 1: detect real stack\nfrom actual files]
    B --> C[Step 2: write grounded AGENTS.md]
    C --> C2["Step 3: copy all hook scripts to one place,\nwire the command guardrail,\nlink git-pre-commit.sh"]
    C2 --> D{Tool supports\na hook mechanism?}
    D -->|Yes| E[Step 4: wire the write guards\nsecret-scan.md and\nconfig-protection.md]
    D -->|No| F[Say so explicitly,\ndon't fake it]
    E --> E5[Step 5: install the git pre-commit hook;\nconfirm any .protected-configs entries]
    F --> E5
    E5 --> G{Tool supports\nsub-agents?}
    G -->|Yes| H[Step 6: 6a base personas, 6b area,\n6c parent, 6d ownership check]
    G -->|No| I[Skip honestly]
    H --> J[Step 7: offer standing-permission\ngrant, don't assume one]
    I --> J
    J --> K[Step 8: 8a run commands, 8b baseline,\n8c ask before installs, 8d prove guards,\n8e prove personas, 8f independent check]
    K -->|Install declined| K2[Report that check UNVERIFIED]
    K --> L[Step 9: report summary]
    K2 --> L
```

### `mapping/codebase-mapping.md`

Document a codebase module by module from real dependency structure

```mermaid
flowchart TD
    A[Document a codebase] --> B[Find real module boundaries:\nreal dep tool first, not by hand]
    B --> S{Doc from a prior\npass already exists?}
    S -->|Yes| S2[Cheap check: git log\nsince recorded commit:\nmodule path + its deps' paths]
    S2 -->|Nothing changed| F
    S2 -->|Real changes| C
    S -->|No| C[Read module's\ninterface + tests]
    C --> D[Write doc,\nrecord commit verified against]
    D --> D2[Separate pass spot-checks\na sample of citations]
    D2 --> M[Mention skill/agent\ngeneration as available]
    M --> E{Human wants\nit generated?}
    E -->|No| F[Done: docs are\nthe deliverable]
    E -->|Yes| G[Generate in tool's format,\ngrounded in verified doc]
    G --> H[Verify generated skill with\na real question, by a different pass]
    H --> R[Report]
    F --> R
```

### `mapping/database-mapping.md`

Document a database table by table from the real schema and code usage

```mermaid
flowchart TD
    A[Document a database] --> A0{Query live data\nneeded? Human agrees?}
    A0 -->|No| A1[Schema and migrations only;\nmark data claims unverified]
    A0 -->|Yes| S
    A1 --> S{Doc from a prior\npass already exists?}
    S -->|Yes| S2[Cheap check: migration\nhistory since recorded point]
    S2 -->|Nothing changed| K2[Reuse doc as-is]
    S2 -->|Real changes| B
    S -->|No| B[Read real schema /\nmigration history]
    B --> C[Capture constraints\nper column]
    C --> D[Record relationships,\nenforced or not]
    D --> E[Cross-reference against\nreal code usage]
    E --> E2{Meaning still\nambiguous?}
    E2 -->|Yes| E3[Sample real\nstored values]
    E2 -->|No| F
    E3 --> F{Name matches\nreal meaning?}
    F -->|No| G[Flag naming mismatch]
    F -->|Yes| H[Write table doc]
    G --> H
    H --> H2[Separate pass spot-checks\na sample of citations]
    H2 --> M[Mention skill/agent\ngeneration as available]
    M --> I{Human wants\nit generated?}
    I -->|Yes| J[Generate, grounded in verified\ndoc; verify with a real question]
    I -->|No| K[Done]
    J --> R[Report per table]
    K --> R
    K2 --> R
```

### `mapping/third-party-api-integration.md`

Analyze and test a third-party API for real, credentials never handled or logged

```mermaid
flowchart TD
    A[Integrate external API] --> Z{Docs gated behind\nan unknown login/auth wall?}
    Z -->|Yes| Z2[Inspect the real gate's\nHTML/response first]
    Z -->|No| Y
    Z2 --> Y{Given source is a\ncatalog of many interfaces?}
    Y -->|Yes| Y2[Surface full scope,\nlet human decide coverage]
    Y -->|No| B
    Y2 --> B[Phase 1: read the\ndocs in batches]
    B --> C[Extract endpoints,\nauth, response shapes]
    C --> D[Phase 2: name env vars\nfor the real credentials]
    D --> E{Human pastes\nraw key/password anyway?}
    E -->|Yes| F[Treat as compromised,\nrequire rotation]
    E -->|No| G[Write script reading\nfrom env vars, masked output]
    F --> G
    G --> S[Sort ALL endpoints:\nread-only vs side-effecting]
    S --> S0{State environment, cost and rate limit;\nhuman gives one yes for the read-only batch?}
    S0 -->|Declined or no credential| X[Step 10: report as documentation-derived,\nunverified]
    S0 -->|Yes| S1[Batch-test every\nread-only endpoint,\nno per-endpoint ask]
    S1 -->|A call has side effects| S2
    S --> S2{Ask ONCE about the whole\nside-effecting set}
    S2 -->|Confirmed subset| S3[Test only\nthat subset]
    S2 -->|None| X
    S1 --> H
    S3 --> H
    X --> H2
    H[Call real API,\ncompare vs docs] --> H2[Write ONE consolidated doc\nfor everything tested]
    H2 --> H2v[Separate pass re-runs the read-only\ncalls, downgrades mismatches]
    H2v --> H2b[Offer OpenAPI/Postman export:\nsame verified-vs-doc distinction]
    H2b --> H3[Offer Phase 3:\nask, don't assume]
    H3 --> I{Human wants\nschema linking?}
    I -->|No| J[Done: tested,\ndocumented, understood]
    I -->|Yes| K[Phase 3: map fields\nvs database-mapping.md]
    K --> L[Propose migration,\nnever apply directly]
```

### `mapping/game-dev-ai-tooling-reference.md`

Evaluate AI-assisted game-dev tooling before installing it, credited to each upstream project

```mermaid
flowchart TD
    A[Game-dev AI tooling requested] --> B{Which tool/engine?}
    B -->|Engine bridge\nGodot/Unreal| C[Find current MCP server\nfor that engine]
    B -->|Full agent-studio setup| F[Claude Code Game Studios template]
    C --> G[Read the real repo:\nlicense, last commit,\nwhat it actually executes;\nno commit in 12 months: say so]
    F --> G
    G --> H{Safe to run locally\nand license fits the project?}
    H -->|No| I[Say why, stop here]
    H -->|Yes| J0{Show URL, licence, last commit,\ncommands; human says yes?}
    J0 -->|Declined| I
    J0 -->|Yes| J[Install per that project's\nown current instructions]
    J --> K[Bind any local server\nto localhost; keep its\nconfig out of version control]
    K --> L[Credit the upstream project\nin THIRD_PARTY.md / README]
```

### `mapping/website-ui-replication.md`

Extract a site's UI to verified specs first, build only after approval

```mermaid
flowchart TD
    A[Clone/replicate/merge\na website's UI] --> B{Phase 0: scope\nand permissions settled?}
    B -->|Credential-collecting page,\nor another organisation's brand| STOP0[Stop: do not replicate it]
    B -->|Not yet| B2[Resolve from the request/\nAGENTS.md, or ask once]
    B2 --> C
    B -->|Settled| C[Phase 1: map every\nroute and page]
    C --> D[Phase 2: extract content,\ntokens, fonts, assets,\n3D models, interactions,\nmotion, responsive, to specs]
    D --> E[Phase 3: track every\nunknown as a tracked gap]
    E --> F[Phase 4: independent\nspec verification]
    F -->|FAIL: fixable gaps| D
    F -->|FAIL: blockers| F2[Stop and report]
    F -->|PASS| G{AGENTS.md enables\nautonomous implementation?}
    G -->|Yes| H[Phase 5: build in your\nown stack/theme, section\nby section, from the specs]
    G -->|No| G2[Stop: present specs,\ngaps, ask for approval]
    G2 -->|Approved| H
    G2 -->|Not yet| STOP[Stop here:\nextraction-only is a\nvalid deliverable]
    H --> I[Phase 6: verify the build\nagainst the reference]
    I -->|Unexplained diff| H
    I -->|Blocker documented| J
    I -->|Clean or explained, several sources| I7[Phase 7: merge]
    I -->|Clean or explained, single source| J
    I7 --> J[Phase 8: final report]
```

### `project/project-audit.md`

Audit a whole project, then fix only what's explicitly approved

```mermaid
flowchart TD
    A[Audit a project] --> B[Run existing checklists\nat project scope]
    B --> C[Record findings:\nwhere, why, severity]
    C --> D[Report, ranked\nby impact]
    D --> E[Stop: wait for\nexplicit approval]
    E -->|Approved subset| F[Route each fix through\nengineering-loop.md]
    E -->|Nothing approved, or silence| H
    F --> G[Independently\nreverify each fix]
    G --> H[Report fixed /\ndeferred / open]
```

### `media/demo-video.md`

Generate a narrated screen-recording demo from a script

```mermaid
flowchart TD
    A[Write script:\nSAY/SHOW lines] --> B[Generate voice-over\nnarrate.sh]
    B --> C[Generate captions\ncaptions.sh]
    C --> D0{Human closed private windows\nand confirmed the region?}
    D0 -->|No| ST[Do not record; stop]
    D0 -->|Yes| D[Record screen\nrecord-screen.sh]
    D --> E[Assemble video + narration\n+ captions assemble.sh]
    E --> F{Watch it: timing\nwithin 1 second?}
    F -->|Yes| END[Done]
    F -->|No| D
    F -->|Cannot watch it| R[Report: not verified]
```

### `media/video-review.md`

Turn an existing recording into a verified report, then optionally route it into the engineering loop

```mermaid
flowchart TD
    A[Video or audio file] --> A0{Step 0: may it be\nprocessed?}
    A0 -->|No or unclear| ST[Stop]
    A0 -->|Yes| B[Extract audio + frames\nextract-media.sh]
    B --> C{Transcription engine\navailable?}
    C -->|Yes| C2[Transcribe audio\ntranscribe.sh]
    C -->|No| C3[Frames only; say so\nin the report]
    C2 --> D[Read transcript + frames\ndirectly]
    C3 --> D
    D --> E[Draft findings:\nsummary, key points,\nbugs/gaps, asks]
    E --> E2{Ambiguous, or a query\nraised?}
    E2 -->|Yes| CB[core/clarify-before-building.md]
    CB --> F
    E2 -->|No| F[Re-verify each finding\nagainst the actual evidence]
    F --> G[Report to user,\nevidence cited inline]
    G --> H{Codebase present\nand user wants to act?}
    H -->|Yes, one ask at a time| I[Hand off to\ncore/engineering-loop.md]
    H -->|No| J[Done: findings\nare the deliverable]
```

### `media/doc-review.md`

Turn a document into a verified report, then optionally route it into the engineering loop

```mermaid
flowchart TD
    A[Document: PDF/DOCX/etc] --> A0{Step 0: may it be\nprocessed?}
    A0 -->|No or unclear| ST[Stop]
    A0 -->|Yes| A1{PDF?}
    A1 -->|No| A2[Convert to PDF first]
    A1 -->|Yes| B
    A2 --> B[Extract text\nextract-doc-text.sh]
    B --> C{Text came back\nsparse? scanned/image PDF}
    C -->|Yes| D[Render pages as images\nrender-doc-pages.sh]
    C -->|No| E[Read text in\nbounded chunks]
    D --> E
    E --> F[Draft findings:\nsummary, key points,\nqueries raised, action items]
    F --> F2{Ambiguous, or a query\nraised?}
    F2 -->|Yes| CB[core/clarify-before-building.md]
    CB --> G
    F2 -->|No| G[Re-verify each finding\nagainst the actual evidence]
    G --> H[Report to user,\nevidence cited inline]
    H --> I{Codebase present\nand user wants to act?}
    I -->|Yes, one item at a time| J[Hand off to\ncore/engineering-loop.md]
    I -->|No| K[Done: findings\nare the deliverable]
```
