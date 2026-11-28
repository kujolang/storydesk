# Publishing House hardening, 2026-11-28

Repository `kujolang/storydesk`, branch `main`. Baseline `2f022df7c93ac16dd8a127923ef6627c814042b0`.
Verified implementation `cd7084043965ee48e6350bd77f7a3b6f87407c80`.

Editorial state, commissioning, and resumable packet generation for the Publishing House.

## Findings

| ID | Priority | Area | Finding | Action | Status |
|---|---|---|---|---|---|
| SD-01 | P0 | Checkpoint reliability | The 64 MiB checkpoint contract used a generic atomic writer capped at 8 MiB. A valid multi-page fixture failed before reaching the documented limit. | Use bounded native JSON serialization, first-write no-replace behavior, and an atomic same-directory rename for later pages. | Fixed |

## Behavior and verification

A ten-record, 900,000-character-per-record fixture reproduces the old failure and now writes a checkpoint larger than 8 MiB. A completed checkpoint resumes with all ten records. Resume totals are counted per record, so StoryDesk avoids creating an extra full checkpoint string before serialization. Checkpoint fields, trust model, CLI export limit, and runtime dependencies are preserved. The intended workload has one writer per checkpoint. No time, RSS, or model-token improvement was measured.

Baseline passed the full existing gate. The new large-packet check failed on baseline and passed on the candidate. Candidate `KUJO_BIN=<released Kujo 1.10.0> bash scripts/validate.sh` passed, including 35 hardening assertions, 28 paging checks, 24 projection checks, signature tests and CLI checks. `git diff --check` passed.

## Scope

The review followed the CLI and library interfaces, input and output limits,
immutable local storage, concurrency and recovery, fixtures, package and CI
configuration, API compatibility, and the factory's offline dependency graph.
The tool invokes no model. The CLI keeps its bounded JSON result and existing
evidence files. No dependency change or live publishing was required. The
Publishing House Factory fixture was run in an isolated checkout against the
current tools. Its installation lock still controls which revisions are
deployed.
