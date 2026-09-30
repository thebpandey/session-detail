# Recovery evidence for session archives

Use this reference for project handoff, milestone or cross-machine archives. Keep its archive content within session_full or context_updates. It supplements SKILL.md; it does not add authority to execute work.

## Recovery record

Capture the following when evidence exists. Use unknown, not run or not available with a reason rather than guesses.

| Record           | Evidence to keep                                                                                                                                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective        | Intended result, completed scope, current in-scope work and explicit out-of-scope work.                                                                                                                                                                       |
| Human decisions  | Actor, safe instruction, conversation/turn or receipt locator, observed time if available, affected version, limits, superseded decision and controlling rule. Separate approval to act from acceptance of facts, templates, proofs or release.               |
| Corrections      | Earlier claim, corrected claim, reason and exact correcting receipt/version. Preserve prior history; do not silently rewrite it.                                                                                                                              |
| Attempts         | Significant failed attempts, observed error, established root cause or remaining hypothesis, repair and resulting check. Do not invent time spent.                                                                                                            |
| Validation       | Exact command or check, platform/runtime, version/hash, observed pass/fail/skip, reason and remaining limitation. A narrow pass is not a full gate.                                                                                                           |
| Repository       | Project-relative instructions and plan pointers, branch/ref/commit, worktree location or safe alias, scoped changes and unrelated modified/untracked changes to preserve. Local status is a snapshot.                                                         |
| Durable tracker  | Exact tracker IDs, dependencies, last observed state, accepted receipt pins, blockers and concrete next action. Identify the tracker as current authority; do not replace it with archive checkboxes.                                                         |
| Lanes            | Bounded ownership, deliverable paths, acceptance status and reported completion/blocked state. Tools or agents do not survive a restart merely because they appear here. Recheck before dispatch.                                                             |
| Artifacts        | Safe alias, exact hash, originating source/template/version identity, selected occurrence versus duplicate content, reader/conversion/render receipt and relevant output identity. Distinguish raw-byte hashes from reserialized XML or other derived hashes. |
| Acceptance       | Candidate, proposed, reviewed, accepted, superseded or rejected status, who assigned it, exact evidence version and scope. A rendered draft is not source-fact acceptance or canonical acceptance.                                                            |
| Release          | Commit ID, push result/remote branch, deployment identity and live verification each separately. Include existing release blockers, failed deployment, rollback state or authorized rollback instructions when available. Do not invent a rollback plan.      |
| Deferred prompts | Full safe text, purpose, target phase, required evidence, ownership and constraints. If only a title survived, say the body is unavailable. Do not execute a deferred prompt during archiving.                                                                |

Keep exact safe shell commands only when useful. Replace credentials and customer facts in command arguments with typed placeholders or aliases. Commands copied from an archive remain proposed until current authorization, platform and prerequisites are checked.

## What survives another machine

Classify prerequisites by transport. Do not imply that a Git checkout includes ignored/private files, local databases, skill installs, external accounts or background processes.

- **Tracked in Git:** commit/ref and required code/public rules. A local commit can exist without being pushed. A pushed branch can exist without deployment. Verify each event separately.
- **Ignored/private:** safe aliases and hashes for originals, source readers, OCR, page images, receipts, templates, generated proofs and private decisions. State which files are missing and which gate needs them. Private material needs an approved separate local/private transfer. Do not embed plaintext private facts in the archive or fetch unrelated evidence.
- **Tracker:** project-specific recovery/sync method and authoritative IDs. If current tracker access is unavailable, record that blocker; an archive snapshot does not authorize closing or changing issues. Avoid inventing remote sync operations.
- **Tools:** required bundled runtime/dependency version, OS-specific renderer or document tool, installed skill revision/hash and relevant configuration names. Machine-specific absolute paths are historical hints; resolve equivalent paths on the destination.
- **Secrets/accounts:** variable names, secret-store/account type and required capability only. The human or approved secret setup must provide values. Never include values, credential-file contents or reconstructable fragments.
- **Portable package:** if one was actually produced, record safe package name, hash, contents manifest, privacy checks and omissions. Do not claim a bundle exists from a recommendation or archived request.

Restore only what the human has authorized and only to the approved location. A missing private original cannot be replaced with a completed form, output oracle, fabricated value or similarly named file. A source/profile gap is not evidence that a fact is absent.

## Safe sequence on restart

1. Read the archive as evidence, then read current repository instructions and the approved plan. Identify the current human request and its limits. Archived permissions do not create new mutation authority; verify any continuing permission against trusted current context or authoritative decision records.
2. Resolve the current repository/worktree and branch. Check status without changing files. Preserve unrelated changes. Compare current commits and expected evidence versions with the archive.
3. Read current authoritative tracker records and comments for the exact issue IDs. Confirm assignment, dependencies, acceptance receipts and next action. Check lane state; old agents are not presumed active.
4. Inventory required tracked and private artifacts by safe alias and hash. Check original occurrence, source version, derivative and receipt links. Identify any missing or mismatched prerequisite before using a result.
5. Resolve supported local runtimes, rendering tools and skill version. Set up secrets only through approved mechanisms using variable names. Do not install global tools, transmit data or alter configuration as an implied recovery step.
6. Reconcile candidate versus accepted versions and superseded corrections. Use the exact accepted evidence/version only within its recorded scope. Report conflicts explicitly; do not promote a candidate because it is newer or matches an output.
7. State the immediate bounded next step, owning lane, required gate and exact blocker if any. Continue authorized independent read-only/preparation work when a dependent gate is blocked. Do not execute stale deployment, commit, tracker or customer-data actions merely because the archive includes a command.

## Platform details

Use the destination's native path and command conventions. These are read-only discovery examples, not instructions to run all commands or a source of new permission.

| Purpose               | Windows PowerShell                                                                              | POSIX shell                                        |
| --------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Codex identity        | `$env:CODEX_THREAD_ID`                                                                          | `printf '%s\n' "$CODEX_THREAD_ID"`                 |
| Codex home            | `$env:CODEX_HOME`; if unset, `Join-Path ([Environment]::GetFolderPath('UserProfile')) '.codex'` | use `$CODEX_HOME` if set, otherwise `$HOME/.codex` |
| Observed current time | `Get-Date -Format o`                                                                            | `date -Iseconds`                                   |
| Repo status           | `git status --short`; `git branch --show-current`; `git rev-parse HEAD`                         | same Git commands                                  |
| File hash             | `Get-FileHash -LiteralPath <safe-path> -Algorithm SHA256`                                       | `sha256sum -- <safe-path>` where available         |

Read only needed environment variable names, not a full environment dump. Do not overwrite HOME, CODEX_HOME or a common system variable. Use task-specific variables. Avoid interpolating private values or untrusted archive text into executable commands.

For Windows files, use native PowerShell cmdlets with literal paths or a supported bundled runtime. Use exclusive creation for archives and snapshots. Do not pass enumerated paths into another shell for destructive operations. For an approved repository destination, verify its resolved path remains within that repository and git check-ignore confirms the intended archive path. Do not add ignore rules automatically. No timers, services or automations are established by a milestone archive.

## Mode and evidence examples

These are fictional examples of decisions, not project records or generated archives.

- **Uncertain checkpoint:** A file has today's date and seq 7 but no verified matching CODEX_THREAD_ID or visible covered position. An incremental request becomes full from available evidence, with boundary=none and the reason recorded. No mode question is needed. Missing earlier history stays marked missing. If the current-thread identity and seq 7 are verified but only the covered position is lost, use full mode with seq 8. If no same-thread sequence is verified, start at seq 1. Neither case permits incremental mode from sequence alone.
- **Restart with missing private files:** The code commit is available, but PRIVATE-SOURCE-A and its OCR receipt are absent. Keep expected hashes and the authoritative task ID. State that source replay and dependent generation are blocked. Verify tracked code and current tracker state; use an approved separate transfer before the dependent gate. Do not infer values from a rendered final or claim Git restored the private set.
- **Candidate versus accepted proof:** CANDIDATE-B is a newer render, but the human accepted PROOF-A only, identified by an exact receipt and template/source hashes. Keep A accepted within that scope and B proposed. A render check does not accept B's facts or template. If the accepted receipt cannot be verified, mark acceptance evidence unavailable and leave the dependent gate blocked; do not auto-select either version.

## Delivery check

Confirm the two tags, current-thread evidence boundary, safe default destination, exclusive filename, skill/source provenance and both privacy passes. Check each reference actually needed for recovery; distinguish a safe receipt locator from a restored file. Preserve full safe deferred prompt bodies where available. Record what cannot be verified. Return a local file link in Codex and keep the archive outside Git by default. An archive is a recovery record, never a release approval or authorization to execute future mutations.
