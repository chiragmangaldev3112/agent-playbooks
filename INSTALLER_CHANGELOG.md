# Installer changelog

This tracks **`install.sh`'s own version** — a separate axis from
`CHANGELOG.md`, which tracks the *content* (`agent-playbooks/`) it fetches.
Most people never need to think about this one: `curl .../install.sh`
always fetches current `main`, and the tool just gets bug fixes forward.
If you do need the exact installer behavior from a point in time
reproducible (e.g. in CI), every tagged version here is fetchable from an
immutable URL — see README.md's "Two different version numbers" section.
This file exists mainly so the repo's Releases reflect real, distinct
states of the installer rather than being empty.

## 2.5.3 — 2026-12-04
**Fifth trusted release-signing key**, rotated in today. Releases from
1.50.3 on are signed with it. The fourth key (which signed 1.39.5 through
1.50.2) stays listed, since those releases must stay installable; its private
half is no longer available to the maintainer, which is why the key rotated.
Update the installer before fetching 1.50.3: an installer older than 2.5.3
correctly refuses a release signed by a key it does not know, with "release
manifest signature verification failed." Fingerprint:
`SHA256:dzE0EywRnQdEslJZ00ETi0H88TNm7GOwFk2jyERXe9w`.

## 2.5.2 — 2026-12-04
**No skill for the verification logs.** The generators for Claude Code
Skills, Antigravity Skills and the Cursor rules turned every playbook file
into a skill except the README, EXAMPLES, CHANGELOG and THIRD_PARTY files and
the `examples`, `evals` and `reference` folders. The two `*-verification-log.md`
files under `media/` are evidence records, not procedures, so they now stay
out of the generated skills too (two fewer generated skills). `tests/install-smoke-test.sh` passes (48 checks).

## 2.5.1 — 2026-10-14
**Fourth trusted release-signing key**, rotated in today. Releases from
1.39.5 on are signed with it; the third key (which signed 1.32.0 through
1.39.4) stays listed, since those releases must stay installable. Real
installs hit this directly: `install.sh` correctly refused the first
attempt at fetching 1.39.5 with "release manifest signature verification
failed," because the new key's public half hadn't been added to
`ALLOWED_SIGNERS` yet when that release went out — that's the
verification working as designed, not a bug, but it meant real users
got blocked until this shipped. Fingerprint:
`SHA256:+It7ItlCgVSSOIgCbIMneVnms0E3uknzeXfQIBdOv0k`.

## 2.5.0 — 2026-10-10
**Gemini CLI gets a generated pointer file, closing a real cross-tool gap.**

Before, the tool menu covered Claude Code, Cursor, Antigravity, Codex CLI,
and GitHub Copilot; everything else fell back to `AGENTS.md` alone with a
manual pointer the project's own `README.md` documents by hand. Gemini CLI
reads `GEMINI.md` by default, not `AGENTS.md` — unlike Codex CLI, it needs an
explicit `context.fileName` setting to pick up `AGENTS.md`, which this
installer has no way to edit on the user's behalf (that's a per-user, not
per-project, `settings.json`). `AGENT_PLAYBOOKS_TOOL=gemini` (menu option 6)
now generates a one-line `GEMINI.md` pointing at `AGENTS.md`, the same
minimal-pointer shape Copilot already gets — never overwriting an existing
one. Smoke tests added: the file is generated and points at `AGENTS.md`, and
a pre-existing `GEMINI.md` is left untouched. 48 checks, all passing.

## 2.4.0 — 2026-10-06
**`--update`: replace an existing install with the latest release.**

Before, an install into a folder that already had `AGENTS.md` or
`agent-playbooks/` stopped with "not overwriting it", and the only way forward
was to rename them by hand. `./install.sh --update` (or
`AGENT_PLAYBOOKS_UPDATE=1`) now does that safely: the release is fetched and
its signature and per-file hashes are verified first, then the current
`AGENTS.md` and `agent-playbooks/` are renamed to `*.bak-<timestamp>` (never
deleted) and the new ones moved in. If that move fails, the originals are put
back. A bad signature, a tampered file or an unreachable server changes
nothing. The script prints the backup location and a `diff -r` command. A plain
install still refuses, and its message now points to `--update`. Uses only
`date` and `mv`, so it runs the same on macOS, Linux, WSL and Git Bash.
Smoke tests 12-15 cover refusal without the flag, replace with backup, a bad
signature leaving everything untouched, and `--update` on an empty folder.

## 2.3.1 — 2026-10-06
**A third trusted release-signing key**, so content 1.32.0 and later can be released.

The private half of the previous signing key is no longer available to the
maintainer, so a release could not be signed. A new key was generated on
2026-10-06 and its public half is added to `ALLOWED_SIGNERS` next to the two
existing keys, so every release signed by either earlier key still installs.
Releases from 1.32.0 on are signed with the new key (fingerprint
`SHA256:0+6g7WwxRhZMx84WpICeN6d5MdtLhmowi+Fylz20bUE`).

- `install.sh` trusts three keys now; the comment above `ALLOWED_SIGNERS` says
  which key signed which releases and when a line may be dropped.
- `tests/install-smoke-test.sh` pins the trusted set (three well-formed lines, and
  the newest key's fingerprint), so a mistyped or truncated key cannot ship: it
  would make every release unverifiable. 32 checks, all passing.
- README and CONTRIBUTING describe the three keys and how to confirm the newest.

Until content 1.32.0 is published (signed with the new key), nothing a user installs
changes. An installer older than 2.3.1 cannot verify a release signed with the new
key, so install from `main` or v2.3.1 or later.

## 2.3.0 — 2026-10-06
Better generated skills, and room for supporting files in the playbook content.

- **Skill descriptions say what a playbook is, not only when to use it.** The
  model picks a skill from its description alone, and the old one was just the
  playbook's "Trigger" words. It is now `Title: why it exists (the first sentence
  of its Rule). Use when: <trigger>`, for Claude Code skills and for Cursor rules
  and Antigravity skills alike. The four playbooks that had no usable description
  (the two review playbooks under `media/`, `secret-scan`, `config-protection`)
  got hand-written ones; before, two were cut off mid-sentence and two began with a
  file path.
- **Claude Code skills carry a `name`**, matching their folder, and the playbooks
  whose job is to commit and push, release, or run unattended
  (`core/finish-work`, `change-types/release`, `autonomy/mission-mode`,
  `autonomy/standing-permission`) are marked `disable-model-invocation: true`, so
  only a person starts them with `/name`. The router still sends the model to read
  them when a request matches.
- **Files under `reference/` are supporting text, never a skill or a rule.** The
  playbook content now keeps shared detail there (for example
  `quality/reference/test-code-standard.md`); a playbook that points to one still
  brings it along under `--only`, because `--only` already follows one-hop
  references. Older installers would have turned each reference file into a skill
  of its own, which is why this ships alongside content 1.32.0.
- `tests/install-smoke-test.sh` has seven new checks for all of the above, on
  Claude Code, Cursor, Antigravity and `--only` (29 in total, all passing).

## 2.2.2 — 2026-10-05
**Install failed on Windows (Git Bash).** A user running
`bash install.sh` from PowerShell got "base64: invalid input" and "could
not decode file 'AGENTS.md'". Cause: `jq.exe` on Windows ends every output
line with CRLF, so every value read with `jq -r` carried a stray `\r`. That
broke base64 decoding first, and would equally have broken the manifest
signature check and each file's hash.

- On Git Bash, MSYS and Cygwin, `jq` is now called with `--binary` (plain LF
  output, the jq manual's advice for piping its output to other programs).
  A jq too old to know that flag has its output stripped of `\r` instead.
  macOS and Linux are untouched.
- The base64 decode also drops any `\r` as a second guard.
- `tests/install-smoke-test.sh` has two new cases that imitate Windows jq
  (CRLF output; and a jq without `--binary`), which fail without this fix.
  Not run on a real Windows machine yet: please try it and report back.

## 2.2.1 — 2026-10-02
Two fixes found by running a full install of the real content with
`AGENT_PLAYBOOKS_TOOL=claude`/`cursor`/`antigravity` and reading every
generated file, rather than only the fixture the smoke test used:

- **`THIRD_PARTY.md` was being turned into a skill.** Content 1.28.0
  added that file (a licence and data-processor list, not a playbook),
  and the generators' exclusion list didn't know about it, so every
  Claude Code, Cursor, and Antigravity install since then got a 38th
  "skill" called `third_party` that just said to follow the licence list.
  Excluded by name now, along with anything under `evals/`.
- **Every generated Claude Code sub-agent was read-only.** All six
  personas got `tools: Read, Grep, Glob, Bash`, but `autonomy/roles.md`
  says the default persona can edit files and that Bug Hunter, Feature
  Builder, and Test Writer specifically need write access. Those three
  and Project Bootstrapper now get `Edit, Write` too; Code Reviewer and
  Manual/Exploratory Tester, the two roles marked read/run only, keep
  the read-only set.

`tests/install-smoke-test.sh` has a new case covering both. It fails 3
checks against the 2.2.0 installer and passes against this one.

## 2.2.0 — 2026-09-16
Three fixes from a fresh-eyes runtime-behavior audit that actually ran
the installer under adversarial conditions rather than just reading it,
plus one release-process gap the same audit round caught from the docs
side:

- **P1, real, silent data corruption**: two installs started at nearly
  the same moment into the same empty target both passed the pre-flight
  existence checks (neither had written anything yet), then both raced
  to `mv` their fully-staged `agent-playbooks/` into place. Since `mv`
  moves *into* an existing directory rather than erroring, the loser's
  entire staged tree silently nested inside the winner's as
  `.agent-playbooks.staging.<pid>/` debris -- and **both processes
  printed "Installed..." and exited 0**, no error either side. Confirmed
  by actually running two installs concurrently against a local mock
  server before fixing, and again after. Fixed with an atomic `mkdir`
  lock (`.agent-playbooks.install-lock`, cleaned up in the exit trap) --
  `mkdir` is POSIX-guaranteed atomic everywhere this script runs, unlike
  the existence checks that raced before. The loser now gets a clear,
  immediate error instead of silent corruption.
- **A read-only target directory produced a raw, unscripted `cp:
  Permission denied`** several steps into the install instead of one of
  this script's own hand-written error messages, even though it already
  failed safely (no partial state left behind). Now checked upfront,
  before any network round trip.
- **An explicitly-passed-but-empty target-directory argument** (e.g. a
  caller's own wrapper script passing an unexpectedly-unset variable)
  silently defaulted to installing into the current directory with zero
  warning -- confirmed as a real footgun by the auditor hitting it by
  accident mid-audit. Now warns explicitly before proceeding.
- **Release-process gap**: `VERSION`/`INSTALLER_CHANGELOG.md` had already
  been bumped to 2.0.1 and 2.1.0 in prior commits, but neither was ever
  actually tagged or published as a GitHub Release -- the "Latest"
  release and the `README.md` release badge both still pointed at
  `v2.0.0`, 11 commits and two version bumps stale. Nothing enforces
  that a version bump gets tagged (the pre-commit hook only checks
  `VERSION`+this file move together in the same commit, not that a tag
  follows), which is exactly how this drifted. Tagged and released as
  `v2.1.0` retroactively before this entry, so the badge is caught up as
  of that point; this entry itself ships correctly tagged as part of
  `v2.2.0`.

## 2.1.0 — 2026-09-16
Removed `hash_stripping_watermark` and its call site. The check-in
backend used to weave a per-install tracking token into `AGENTS.md`
before returning it, so `install.sh` had to strip that exact, fixed-shape
suffix back off before comparing against the signed manifest's
pre-watermark hash. Once the playbook content was relicensed MIT
(`agent-playbooks/CHANGELOG.md` 1.18.0), tracing an "unauthorized" copy
back to its install stopped making sense -- redistribution is explicitly
licensed now -- so the backend was simplified to a pure passthrough with
zero content mutation (1.19.0), and every file, `AGENTS.md` included,
now hashes directly against its manifest entry with no special-casing.
Also updated the header comment's tool-requirements line, which never
mentioned `ssh-keygen` despite it being a hard requirement since 1.4.0.

## 2.0.1 — 2026-09-16
Four fixes from a second-pass audit, three confirmed real and one
confirmed false by actually testing rather than assuming:

- **Real, cross-platform-tested**: the `uuidgen`-missing fallback for
  generating a local install ID hardcoded `shasum`, which isn't installed
  on a lot of minimal Linux -- confirmed by hitting exactly this on a
  bare `ubuntu:24.04` container (no `uuidgen`, no `shasum`, only
  `sha256sum`). Now reuses the existing `sha256_stdin` helper, which
  already prefers `sha256sum` before falling back to `shasum`. Verified
  the full smoke test suite passes in that same clean container
  afterward, plus a real install against production from inside it.
- **Real**: the Claude Skill / Cursor rule / Antigravity Skill generators
  derived each artifact's slug from the playbook's basename only -- two
  playbooks with the same filename in different directories (a case the
  README already anticipates for `--only`) would silently overwrite each
  other's generated artifact. Slugs are now derived from the full
  relative path.
- **Real**: a model value from `AGENT_PLAYBOOKS_MODEL_*` was written
  straight into generated YAML frontmatter with no validation -- a
  newline in the value could inject an arbitrary extra frontmatter field
  (tested with a value containing `\ntools: Read,Write,Bash,Edit`; before
  this fix it landed in the generated file verbatim). Now restricted to
  the charset every real model identifier uses; an invalid value warns
  and falls back to the tier default instead of corrupting the file.
- **Real**: `AGENTS.md` and `agent-playbooks/` were copied directly into
  the target directory in two separate steps -- a failure partway through
  (disk full, permission error) could leave a half-installed project that
  a retry would then refuse to fix, since the existence checks at the top
  treat "exists at all" as "already installed." Both are now built in a
  staging path inside the target directory first and moved into place
  with `mv` (atomic on the same filesystem) as the last two steps.
- **False, checked and rejected**: a claim that macOS's `base64` doesn't
  support `-d` (only BSD's `-D`) and would break every macOS install.
  Tested directly: `echo aGVsbG8= | base64 -d` works fine on real macOS
  (FreeBSD base64 has supported `-d` for a long time). No fix made --
  worth recording so this doesn't get "fixed" again on a future pass
  without the same check.

Tried adding `macos-latest` to CI's install smoke test matrix; reverted
it -- GitHub's hosted macOS runner consistently timed out connecting to
the test's local mock server on `127.0.0.1`, even with the Application
Firewall disabled, which isn't a real install.sh problem (the identical
test passes on real macOS every time). macOS stays covered by manual
verification before each release instead.

## 2.0.0 — 2026-09-16
Bumped straight from 1.4.0 to 2.0.0 (no 1.5–1.x releases skipped, nothing
else changed) purely to get a tag this repo can actually cut: `v1.4.0`
was already taken by a *content* release from 2026-09-04 (git tags here
are shared between this axis and `CHANGELOG.md`'s, confirmed by checking
`git tag -l` before attempting to tag 1.4.0 and finding the collision).
Content versions climb roughly weekly; jumping to a clean `2.x` line
avoids re-colliding again soon the way another `1.x` bump would.

## 1.4.0 — 2026-09-16
Every release is now signed, and `install.sh` verifies it before writing
anything to disk. `maintainer/package-release.sh` (private source) builds
a manifest of each file's sha256, signs it with an Ed25519 key that never
leaves the maintainer's machine, and the check-in backend now returns
`manifest_json`/`manifest_signature` alongside the release. `install.sh`
verifies the signature against a fixed public key with `ssh-keygen -Y
verify`, then re-hashes every fetched file against the manifest, before
any file touches the target project — a release missing either, or that
fails either check, is refused outright, nothing written. `ssh-keygen`,
not `openssl`: confirmed on a real Mac that stock macOS's LibreSSL
`pkeyutl` cannot sign or verify Ed25519 at all, so a portability check
before writing this ruled that path out in favor of OpenSSH's `-Y
sign`/`-Y verify`, present on macOS and virtually every Linux box already.
`AGENTS.md` specifically needed its own handling since the backend
watermarks it per-install (see README.md) — the manifest signs the
pre-watermark hash, and `install.sh` strips the known-shape watermark
comment back off (verified byte-exact via `cmp` on raw streams, not a
`$(...)` capture, which silently strips the trailing newline that exact
byte comparison depends on) before comparing. New required tool:
`ssh-keygen` (OpenSSH). Added `tests/install-smoke-test.sh` (run in CI)
covering a clean install, tampered content, a legitimately watermarked
file, a missing manifest, and a release signed with the wrong key — each
verified to actually fail (or succeed) as expected, not just written and
assumed correct.

## 1.3.1 — 2026-09-14
Closed a path-traversal gap in the file-write loop that reconstructs the
fetched release: a relpath key from the archive JSON (an absolute path, or
one containing a `..` segment) was written to disk with no validation,
so a compromised or misconfigured backend could write outside the
temporary staging directory to anywhere the installing user has
permission — confirmed with a crafted key before this fix, not just by
inspection. Not exploitable today given the backend's locked-down RLS
setup (see `supabase/schema.sql`), but the installer itself shouldn't
depend entirely on that never slipping. Also synced `supabase/schema.sql`
and added `supabase/functions/check-in/index.ts` to this repo — both had
drifted out of date/missing here, which meant the README's "read it
yourself" / "run your own backend against the same schema" claims didn't
actually hold up against what was really shipped.

## 1.3.0 — 2026-09-11
New `--only <name>[,<name>...]` / `AGENT_PLAYBOOKS_ONLY` flag: install one
playbook (or a few) instead of the full 34-file set, plus whatever it
actually needs — a playbook's own direct references to another playbook
(one hop only, not followed further: `core/engineering-loop.md` links to
nearly every other playbook by design as the router, so a full transitive
follow explodes to almost the whole repo the moment anything references
it — confirmed by hitting exactly that explosion before bounding it), and
any script reference followed fully (a genuine functional need, not a "see
also" pointer — `--only safety-guardrail` correctly pulls in
`scripts/block-dangerous.sh`). `AGENTS.md`/`VERSION`/`LICENSE` always
included. The existing tool-artifact generators (Claude Skills, Cursor
rules) needed no changes — they already scan whatever's actually on disk,
so a reduced install produces a correctly-reduced set of generated
artifacts for free.

Three real bugs found building this, all by actually running it rather
than reading the code:
- macOS ships bash 3.2 by default (associative arrays need bash 4+) —
  `declare -A` crashed immediately on a real Mac. Rewritten with a plain
  array and a linear-search `contains()` helper.
- bash before 4.4 treats `"${arr[@]}"` on a truly empty array as an
  unbound variable under `set -u`, not an empty expansion — hit twice
  (once inside `contains()`, once building the phase-2 queue via
  `"${a[@]}" "${b[@]}"` concatenation) before guarding both.
- The actual blocker: `mktemp -d`'s path (under `/var/folders/...`) and
  the same directory resolved via `cd .. && pwd -P` (`/private/var/
  folders/...`, since `/var` is itself a symlink) never string-matched,
  so every "is this still inside the tree" check silently failed and
  nothing was ever pulled in as a dependency. Fixed by canonicalizing the
  playbooks root once via `pwd -P` before any comparison, found by adding
  real trace output and watching the exact path mismatch, not by
  inspection.

**Verified for real:** `--only bug-fix` (pulls in `writing-style.md` +
`engineering-loop.md`, stops there), `--only safety-guardrail` (pulls in
its script plus a cascaded dependency's scripts), multiple comma-separated
names, a nonexistent name (errors, doesn't silently succeed), the
full-path disambiguation form, Claude Code Skill generation against the
reduced set (exactly 3 Skills for a 3-file install, not 34), and the
default full install (still exactly 34 files, unaffected) — all run
against the live endpoint, not simulated.

## 1.2.2 — 2026-09-11
`install.sh`'s own header comment and `README.md`'s model-tiering section
still described Bug Hunter as "implement" tier — stale prose left behind
when 1.2.1 fixed the actual generation code to tag it "verify." The code
was already correct (confirmed again: `bug-hunter.md` resolves to `opus`
with no overrides), only the documentation around it wasn't. Fixed both.

## 1.2.1 — 2026-09-11
Bug Hunter's generated Claude Code sub-agent now defaults to `opus`
instead of `sonnet`, matching content v1.14.1's model-tier correction:
`core/engineering-loop.md` names "Bug Hunter re-running the repro" as
the independent-verification pass for a bug fix, so it needed the
*verify* tier's default, not *implement*'s — a fresh audit caught this
persona had been tagged the wrong tier when 1.2.0 first wired the
tagging through. Re-tested the generation logic standalone after the
change: `bug-hunter.md` now resolves to `opus` with no overrides set.

## 1.2.0 — 2026-09-11
Claude Code's generated sub-agents (`.claude/agents/*.md`) now get a real
`model:` field per persona instead of an unset/default one, matching
content v1.14.0's new verify/implement tagging in `autonomy/roles.md`:
Code Reviewer and Manual/Exploratory Tester (roles that catch someone
else's mistakes) default to `opus`; Bug Hunter, Feature Builder, Test
Writer, and Project Bootstrapper (roles whose output gets independently
re-checked anyway) default to `sonnet`. Overridable three ways, checked
most-specific first: `AGENT_PLAYBOOKS_MODEL_<PERSONA>` for one persona,
`AGENT_PLAYBOOKS_MODEL_VERIFY`/`AGENT_PLAYBOOKS_MODEL_IMPLEMENT` for a
whole tier (set both the same for "one model for everything"), or leave
both unset for the default split. README.md now documents concrete
install commands for each supported tool plus this override, non-
interactively.

**Verified for real:** the generation logic was extracted into a
standalone harness and run with no overrides (confirmed opus/sonnet
split), both tier vars set to the same value (confirmed uniform), and one
persona-specific override (confirmed it wins over the tier default) —
not assumed correct from reading the script. `bash -n install.sh` also
confirms no syntax errors from the edit.

## 1.1.1 — 2026-09-11
Fixed the script's own final "Next step" message (plus two maintainer-
facing comments near the top) still pointing at
`agent-playbooks/project-bootstrap.md` — the flat, pre-v1.12.0 content
path. The content itself moved to `agent-playbooks/project/project-
bootstrap.md` back in content v1.12.0, and `README.md`/`FLOWS.md`/
`EXAMPLES.md` were corrected for it already, but `install.sh` wasn't
part of that grep (it's a script, not a `.md` cross-reference) and got
missed. Caught by actually running the real installer end to end against
the live v1.13.1 content release, not by re-reading the script — every
real install since v1.12.0's content release until now printed a next
step pointing at a path that no longer exists.

## 1.1.0 — 2026-09-04
Fixed a real bug in all three per-tool artifact generators (Claude Code
Skills, Cursor rules, Antigravity Skills): `CHANGELOG.md` was being picked
up as if it were a playbook, producing a nonsensical extra Skill/rule
telling the agent to "follow CHANGELOG.md exactly." Found while recording
a demo of a fresh install — the printed count (33) didn't match the real
playbook count (32), so it was checked rather than assumed correct.
`CHANGELOG.md` is now excluded the same way `README.md` and `EXAMPLES.md`
already were; verified against all three generators after the fix, each
now produces exactly 32.

## 1.0.0 — 2026-09-04
Start of version tracking for the installer itself. Everything before this
point is real commit history (see `git log`), but wasn't tracked against a
distinct installer version number at the time — assigning version numbers
to it retroactively would be a guess, not a record, so this starts a clean
count from here rather than inventing one. As of this point, `install.sh`
supports: per-tool native artifact generation (Claude Code Skills/agents,
Cursor rules, Antigravity Skills, Copilot pointer), a `CLAUDE.md` auto-link,
and `--version`/`AGENT_PLAYBOOKS_VERSION` to install a specific past content
release instead of always latest.
