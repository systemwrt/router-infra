# systemwrt-bot policy

Status: Phase 1 (manual execution only). This document fixes the safety
boundary for the `systemwrt-bot[bot]` GitHub App identity. The full design
rationale is maintained by the maintainers; this is the normative summary
that implementations must follow.

## Purpose and non-goals

`systemwrt-bot` is an identity for presenting change candidates as draft
pull requests with limited permissions. It is not a verifier and never an
approval, adoption, or deployment decision.

The bot must never: merge or approve PRs, push to `main`, create tags or
releases, modify workflow files, build/sign/distribute firmware, flash
devices, change RF settings, decide regulatory/certification questions,
add a `Reviewed-By` trailer, execute upstream code/patches/archive
scripts, or carry a private source cache into GitHub Actions.

## Identity

- Private GitHub App owned by the `systemwrt` organization, slug
  `systemwrt-bot`, webhook inactive, no resident server.
- Repository permissions only: Metadata read, Contents write,
  Pull requests write. No Workflows, Actions, Administration, Checks,
  Issues, or organization/account permissions.
- Phase 1 installation: `router-upstream` only.
- Tokens are minted per run, scoped to one repository and the two write
  permissions (`permission-contents: write`,
  `permission-pull-requests: write`).

## Execution boundary

- Prepare/detect jobs run read-only (`contents: read`) without the App
  private key and never execute upstream data.
- The create-PR job is the only job with the private key, supplied via
  the `systemwrt-bot-pr` environment secret (deployment branches limited
  to `main`, required reviewer in Phase 1). It treats the proposal
  artifact as data only: it verifies the hash-bound manifest, base
  commit, and allowed/protected paths before acting.
- Commits are created through the GitHub GraphQL API
  (`createCommitOnBranch` with `expectedHeadOid`), so they are signed by
  GitHub and no git credential is persisted.
- Branch names are deterministic:
  `bot/upstream/<component>/<revision>`. An existing branch/PR for the
  same candidate is a no-op; human commits on a bot branch are never
  overwritten.

## Candidate records

- Candidates are proposed as `status: "pending-verification"` source-lock
  records with `sha256: "unset"` and signature `not-verified` until a
  human retrieves the exact archive, measures SHA-256, verifies the
  signature, and promotes the record to `locked` in a separate change.
  This matches the manual intake flow used for the initial nine locks.
- `provenance.retrieved_by` records who actually retrieved what; the bot
  must not claim an archive was retrieved when only metadata was checked.
- Allowed change paths in Phase 1: `sources/*.json` only. Protected:
  `.github/**`, `policies/**`, `schemas/**`, `sync/**`, `cross/**`,
  `targets/**`, `bot/**`, `Makefile`.
- Commit trailers: `Automation-Actor: systemwrt-bot[bot]` always;
  `Reviewed-By` never; `AI-Assisted-By` only when an AI actually
  assisted, never naming the bot as the AI.

## Detection

- Detection targets are reviewed configuration (`bot/components.json` in
  the consumer repository), not code constants. Changing the target set
  requires a human PR.
- Only canonical HTTPS hosts on the component allowlist are contacted;
  redirects are revalidated, response size and timeout are capped, HTML
  is parsed strictly and never executed, and mirrors or moving refs are
  never auto-selected.
- Phase 1 is `workflow_dispatch` only. Scheduled detection (Phase 2,
  roughly weekly) starts only after Phase 1 acceptance tests pass and
  the required-reviewer decision is revisited.

## Repository protection

- `main`: PR-only merges, CODEOWNERS approval required, required checks
  `check` and `commit-trailer-policy`, no force push, no deletion, and
  no bypass for `systemwrt-bot`.
- `bot/*`: creation/update/deletion limited to `systemwrt-bot` and
  maintainers, in a ruleset separate from `main` protection.

## Key management and incident response

- Rotate the App private key at least yearly and whenever maintainers,
  storage, or installation scope change: generate new key, update the
  environment secret, verify with a manual run, delete the old key,
  record fingerprint and date (never the key itself).
- On suspected leakage: disable the workflow, remove the installation
  (or suspend the App), delete the leaked key, audit bot branches/PRs/
  commits, close suspicious PRs, confirm nothing reached `main`, and
  identify the cause before resuming.
- Release, signing, and regulatory identities stay separate from this
  App. Expanding to another repository requires per-repository review of
  allowed/protected paths and protection settings; regulatory
  repositories are not write targets for this App.

## Phase 1 acceptance tests

- [ ] App is private; installation is `router-upstream` only
- [ ] Permissions are Metadata read / Contents write / Pull requests write
- [ ] Prepare job cannot access the private key
- [ ] Token cannot access other repositories or modify workflow files
- [ ] Bot cannot push to `main`, approve, or merge its own PR
- [ ] Bot PR triggers CI and commit-trailer-policy without approval wait
- [ ] Commit trailers pass policy and contain no `Reviewed-By`
- [ ] Patches outside allowed paths / touching protected paths are rejected
- [ ] Patch-hash or base-commit mismatch stops the run
- [ ] Re-running the same candidate creates no duplicate PR
- [ ] Human commits on a bot branch are not overwritten
- [ ] Key rotation works; the old key can no longer mint tokens
- [ ] Disabling the workflow and removing the installation stops the bot
