# Changelog

Shape borrowed from gstack: a bolded headline sentence, then what actually
happened, then the numbers that back it. Every claim here is a measurement — if a
number cannot be reproduced it is deleted rather than repeated.

## [0.4.0] - 2026-08-29 — the message tells the fixer HOW, and says only what is true

**Every defect in a counted fix-review-fix session came from a fix whose test was written after
the code — born green, never once seen red.** The Stop moment is the fix-a-finding moment, so the
message's "Just completed a review?" part now says it at the moment it applies: write the fix's
failing test first, watch it fail. One rewritten line; the <13-line cap held (worst case still 12);
the line is mutation-proven (reverting it fails its test).

The message also stopped saying things that were not true: the single "code OR a plan" line split
into a code line and a plan line, each asserted only when its condition holds (the code line needs
a dirty tree AND a moved key — a plan-only turn no longer re-asserts an already-reviewed diff).
The /plan-eng-review pointer became the built-in /code-review (measured 2026-08-24: most readers
do not have the gstack skill). 236 tests; the fleet-facing baseline this targets, measured across
three live liveapp instances the same day: mean 3.02 reviews per PR, p90=6, single PRs at 15 and 22.

## [0.3.0] - 2026-08-24 — `setup` ported to Node

**All five bar-clearing defects in v0.2.2 were `setup`'s path handling.** Measured
across that release: `setup` took +356/-20 lines and every one of the five; the
hook took +6 (a comment) and none. It was never bash that was fragile — it was
what `setup` did in bash: path resolution, symlink following, install
destinations, and string surgery on shell command strings.

`setup` is now a ~90-line bash wrapper that finds node and execs `lib/setup.mjs`.
The wrapper stays bash deliberately: node comes from nvm on the machine this was
written on, is missing under a bare PATH, and `claude` is a native binary that
does not provide it — so `#!/usr/bin/env node` would fail with `env: node: No
such file or directory`, no prefix and no instructions. Node problems exit **6**,
its own code, because 2/3/4/5 are refusal, lock, parse and write.

**What the port actually bought, honestly:** it DELETES the CDPATH class and the
hand-rolled symlink walk; it RELOCATES one-rule-N-call-sites into JSON
type-guarding; and it INTRODUCED two silent-success primitives bash did not have
— `copyFileSync` truncates in place where `install(1)` renames, and `existsSync`
swallows EACCES. Both are guarded, and the guards are the reason invariants 9 and
10 are now written down.

**`settings.json` is verified, not trusted.** `JSON.parse`/`stringify`
canonicalises number literals (`1.50`→`1.5`, integers above 2^53 lose precision)
and reorders integer-like keys, where jq preserved both. In a committed, contested
file whose first rule is *preserve every item we did not write*, that would appear
in the user's `git diff` as our change. Rather than hand-roll a literal-preserving
parser, setup now REFUSES when a rewrite would alter anything it did not write.

Also: `jq`, `cat`, `cp`, `mkdir`, `install`, `rmdir` and `sed` are gone from the
preflight kill switch; `lib/` is in `files[]` and asserted by the release test;
and `npm test` now runs `tsc --strict --checkJs` over `lib/` and `test/` first —
which immediately found that `die()` was not typed `never`, so nothing could
prove the guards above every use actually stopped execution.

232 tests (99 hook, 83 setup, 28 differential, 9 shim, 4 wrapper, 9 release). The
28 differential tests compare bash against Node on stdout, stderr, exit code and
filesystem state; they are temporary and retire with `.baseline/setup-bash`.

## [0.2.2] - 2026-08-23

**`setup` said "installed." and then nothing fired, for the rest of your session.**

Claude Code reads hooks at startup, so installing mid-session registers nothing
that runs. `setup` printed a success summary and exited 0, and the user got zero
nudges with no way to tell that from a broken tool — silence that looks like
health, which is the exact failure this project exists to prevent.

It happened here. This repo installed the hook on itself, declared it working on
the strength of the files existing, and it had not fired once. The miss surfaced
only when someone asked why no prompt had appeared after a plan was written, and
after that plan was reviewed.

**`setup` overwrote the machine-global hook on paths that printed "nothing was
changed".** `$IMPL` — the single copy at `~/.claude/hooks/review-loop.sh` that
every shimmed repo on the machine executes — was installed before the settings
merge was known to succeed. A stale `REVIEW_LOOP_SRC` therefore downgraded the
hook for *every* consuming repo on any run that then hit a held lock or an
unparseable `settings.json`, while the summary said nothing had changed. The
merge now runs first, and the no-op path reports the refresh instead of denying
it. **Upgrade for this one if you have run `setup` from more than one checkout.**

**`setup` reported "installed." over three destinations it had not actually
written.** `mv -f` and `install(1)` share a behaviour: when the destination is a
*directory* they put the file inside it and return 0. All three of setup's
destinations were exposed, and setup printed its success summary and the restart
notice over every one:

- `settings.json` — a registration Claude Code cannot parse
- the **committed shim** — every turn then exits 126 leaking bare stderr, which
  on `UserPromptSubmit` lands in the user's face mid-sentence
- `$IMPL`, the machine-global copy — and `[ -x ]` is true for a searchable
  directory, so the v0.2.1 shim guard did not catch this shape either

The symlinked variant of the shim case wrote **outside the target repo**.
Installed-looking and permanently silent, produced by the installer of a tool
whose entire purpose is to prevent silence. One predicate now covers all three,
checked before the lock, the backup, both installs and the creation of
`.claude/` itself, so a refusal leaves the repo exactly as it found it.

`$IMPL` and the committed shim could also be **the same file**. With
`--target $HOME` they are; with `.claude/hooks` symlinked to `~/.claude/hooks` —
the ordinary "share one hooks dir across repos" arrangement — they are too. Both
destinations passed their check, the implementation was installed, and then the
shim was installed over it. The shim became its own `$IMPL`, `[ -x ]` was true
because it *was* itself, and it exec'd itself until the turn timed out. In the
symlinked case that overwrote the **machine-global implementation every shimmed
repo on the machine executes**, and the `.claude` variant rewrote the user's
global `~/.claude/settings.json` while reporting only the repo path. Both
operands of the comparison are resolved now — resolving one of them is not
resolving it.

**A re-run stopped discarding the repo's other committed settings.** The env
prefix on a registration is the repo's standard — `REVIEW_LOOP_PATHS`, and any
`REVIEW_LOOP_PLANS_DIR` or `REVIEW_LOOP_STATE_DIR` beside it. Three separate
paths dropped some of it and still printed "installed.": a plain re-run, a
re-run where another assignment came first, and `--paths` itself. Dropping the
plans dir silences the plan trigger specifically — and on a clean tree only a
plan produces an ask, so those nudges go missing while the git trigger masks it.
Extraction happens once now, above every branch, and a replaced or cleared
pathspec is reported instead of vanishing.

**`setup` installed into the wrong directory when `CDPATH` was set.** `cd`
echoes the resolved path when it resolves via `CDPATH`, and command substitution
concatenated that with `pwd`, so the target became a two-line string.
Reproduced: the shim and `settings.json` landed in a *different* repo while the
named one stayed empty, and setup exited 0 saying "installed." A `cd` that
failed outright left the target empty and operated on `/`.

**A plain `./setup` re-run stripped the repo's `REVIEW_LOOP_PATHS`** — the exact
invocation the README prescribes for updating — reverting a committed standard
without mentioning it. The existing pathspec is now carried forward.

`setup` now ends with a runnable command rather than a diagnosis. It cannot know
which project the calling session is in — `CLAUDE_PROJECT_DIR` is not exported
into a spawned shell — so it names the directory it installed into and lets you
match it, rather than asserting anything about "this session":

```
in a session:      to pick it up in '<target>', exit and run:
                       claude --continue     # keeps the same conversation
                       claude --resume       # pick a different session
no session:        cd '<target>' && claude
```

An earlier draft compared `$TARGET` to `$PWD` and claimed to know. It was wrong
three ways, the worst being `cd /B && setup` from a session whose project is /A:
the paths match, so it said "restart this session", and `claude --continue`
reopens /A, whose settings were never touched. Told the install is active, gets
silence — the exact failure this notice was added to prevent, produced by the
notice.

It states the mechanism rather than a diagnosis — "Claude Code reads hooks at
startup, so a session already running does not have this registration yet" —
because someone who installed yesterday and restarted already has them firing.

Measured, not reasoned: this repo had no state files for its own session before a
`--continue`, and a turn file immediately after one.

### The review of this change found the same bug one level up

**The activation tests passed only because they ran inside Claude Code.** The test
helper inherited `CLAUDECODE` from the parent process, and the assertions matched
words that exist only in the in-session branch. `env -u CLAUDECODE npm test` went
red — so a plain terminal, or the first CI job on the new public remote, would have
failed on a release that was green here. **The branch a non-Claude user sees had no
test at all**: mutating its message survived all 19.

Fixed at the root — the helper now strips the ambient session and each test
declares the context it means. There is one test per context, because the branch
nobody tested is reliably the one that is wrong.

Also: `--target` with no value died with `bash: $2: unbound variable` and exit 1
instead of a `setup:` message and exit 2.

## [0.2.1] - 2026-08-23

**The shim treated a non-executable implementation as runnable, and leaked
`Permission denied` to stderr — which breaks the turn.**

`[ -x "$IMPL" ]` was correct; nothing tested it. A copy that dropped the mode bit
(a zip, a checkout without the exec bit, `cp` without `-p`) leaves a file that
exists and cannot run. Mutating `-x` to `-e` passed the entire suite while making
the shim write to stderr — the one thing a hook must never do. The jq-missing exit
code was unpinned the same way.

Both are now pinned, each by a test that kills exactly its own mutant.

### How they were found

Not by reading the code. By enumerating mutation targets **from the diff** rather
than choosing them by hand, which is the difference this release exists to
demonstrate:

| | |
| --- | --- |
| Targets enumerated from a 40-line file | 5 |
| Survivors | 3 |
| Verified real gaps | **2** |
| Equivalent mutants | 1 |

The file had been written test-first and hand-mutated the same day, with five
mutants chosen by attention. Attention missed both. Enumeration found them in five
seconds.

## [0.2.0] - 2026-08-23

**The nudge now asks about what THIS turn changed, instead of every dirty file in
the checkout — and there is a `setup` script, a licence and a version.**

The hook told a session to run `/code-review` on 17 files another session had
written. It now samples the state of the tree when your prompt arrives and asks
only when that state has moved by the time the turn ends. Three registrations,
one script: `UserPromptSubmit` takes the baseline, `Stop` compares and consumes
it, `SessionStart` forgets it so a restarted session asks once before settling.

Installing is now one command. `./setup` puts the implementation on your machine
and commits a five-line shim plus three registrations into the repo — the standard
lives in the repo, the implementation lives on the machine, so upstream fixes cost
no commits in consuming repos.

### The numbers that matter

Source: the measurements in `TODO.md` and the 129-test suite, which fails on the
previous release.

| Property | Before | After |
| --- | --- | --- |
| Another session's dirt, present before your prompt | asked about it | silent |
| Work you did this turn | asked | asked |
| `git mv`, `chmod +x`, new symlink, nested repo | (mtime filter dropped all four) | asked |
| A session opening on an already-dirty tree | — | asks once, then settles |
| Work written after a blocked Stop | — | still asked about |
| Attribution by transcript `Write`/`Edit` paths | 3 of 17 files | not used; refuted by measurement |
| Tests | 65 | 129 |

Seven review rounds found seven ways this went silent on unreviewed work, four of
them introduced by the fix for the round before. The governing rule that came out
of it is now the first thing `AGENTS.md` says: a wrong ASK costs one line of
output, a wrong SILENCE loses the work.

### Also

- The message no longer claims you wrote the code.
- The state key carries file mode, so `chmod` on an already-dirty file re-arms.
- `git status` waives the optional index lock where git supports it, and falls
  back where it does not — git before 2.15 rejects the flag outright and the tree
  would read as clean forever.
- `LICENSE` (MIT) now exists. `package.json` had claimed MIT since the first
  commit with no licence file behind it.
- `VERSION` is the single source of truth; `bin/review-loop-version-bump` writes
  both it and `package.json`, and a test asserts they agree.

## [0.1.0] - 2026-08-22

First extraction from a prototype in a private app repo after four adversarial review
rounds. A `Stop` hook that asks whether the uncommitted code has been reviewed,
and asks again after anything changes. 65 tests.
